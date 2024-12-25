This guide outlines the process of implementing a new domain in the application, using the `teams` domain as a reference implementation.

## 1. Domain Structure

### 1.1 Directory Structure

```
src/
├── types/
│   ├── teams.type.ts      # Domain types and transformers
│   └── [domain].type.ts   # Each domain has its own type file
├── domains/
│   └── [domain]/
│       ├── index.ts       # Domain exports
│       ├── routes.ts      # HTTP routes
│       ├── operations.ts  # Domain operations
│       ├── repository.ts  # Data access layer
│       └── cache/
│           ├── cache.ts        # Cache operations
│           └── invalidation.ts # Cache invalidation
└── services/
    └── [domain]/
        ├── index.ts    # Service exports
        ├── types.ts    # Service types
        ├── service.ts  # Core implementation
        ├── workflow.ts # Business workflows
        └── cache.ts    # Cache initialization
```

### 1.2 Layer Responsibilities

- **Types**: Domain models, transformers, and validations
- **Domain**: Core business logic and data access
- **Service**: Business workflows and orchestration
- **Cache**: Data caching and invalidation
- **Repository**: Data persistence and retrieval

## 2. Domain Implementation

### 2.1 Type Definitions

```typescript
// types/[domain].type.ts

// Branded type for ID
declare const TeamIdBrand: unique symbol;
export type TeamId = number & { readonly _brand: typeof TeamIdBrand };

// Response schema (snake_case)
const TeamResponseSchema = z.object({
  id: z.number(),
  short_name: z.string(),
  // ... other fields
});

// Domain model (camelCase)
export interface Team {
  readonly id: TeamId;
  readonly shortName: string;
  // ... other fields
}
```

### 2.2 Type Transformers

```typescript
// types/[domain].type.ts

export const toDomainTeam = (raw: TeamResponse): Either<string, Team> => {
  try {
    if (!isTeamId(raw.id)) {
      return left(`Invalid team ID: ${raw.id}`);
    }
    // ... transformation logic
  } catch (error) {
    return left(`Failed to transform team data: ${error}`);
  }
};
```

### 2.3 Repository Layer

```typescript
// domains/[domain]/repository.ts

export interface TeamRepository {
  prisma: PrismaClient;
  save: (team: PrismaTeamCreate) => TE.TaskEither<APIError, PrismaTeam>;
  findById: (id: TeamId) => TE.TaskEither<APIError, PrismaTeam | null>;
  findAll: () => TE.TaskEither<APIError, PrismaTeam[]>;
}
```

### 2.4 Cache Layer

```typescript
// domains/[domain]/cache/cache.ts

export interface TeamCache {
  getAll: () => TE.TaskEither<CacheError, readonly Team[]>;
  getOne: (id: TeamId) => TE.TaskEither<CacheError, Team | null>;
  setAll: (teams: readonly Team[]) => TE.TaskEither<CacheError, void>;
  setOne: (team: Team) => TE.TaskEither<CacheError, void>;
}
```

## 3. Service Implementation

### 3.1 Service Types

```typescript
// services/[domain]/types.ts

export interface TeamService {
  syncTeams: () => TE.TaskEither<APIError, readonly Team[]>;
  getTeams: () => TE.TaskEither<APIError, readonly Team[]>;
  getTeam: (id: TeamId) => TE.TaskEither<APIError, Team | null>;
}

export type TeamServiceDependencies = {
  bootstrapApi: BootstrapApi;
  teamCache?: TeamCache;
  teamRepository: TeamRepository;
};
```

### 3.2 Service Implementation

```typescript
// services/[domain]/service.ts

export const createTeamServiceImpl = ({
  bootstrapApi,
  teamCache,
  teamRepository,
}: TeamServiceDependencies): TeamService => {
  const syncTeams = () =>
    pipe(
      fetchBootstrapTeams(bootstrapApi),
      TE.mapLeft((error) => createError('Bootstrap data fetch failed', error)),
      TE.chain((teams) =>
        pipe(
          teams,
          TE.traverseArray((team) =>
            pipe(
              toDomainTeam(team),
              TE.fromEither,
              TE.mapLeft((error) => createError('Failed to transform team', error)),
            ),
          ),
        ),
      ),
    );

  return { syncTeams, getTeams, getTeam };
};
```

### 3.3 Workflow Implementation

```typescript
// services/[domain]/workflow.ts

export const teamWorkflows = (teamService: TeamService) => {
  const syncAndVerifyTeams = (): TE.TaskEither<APIError, readonly Team[]> =>
    pipe(
      teamService.syncTeams(),
      TE.mapLeft((error) => ({
        ...error,
        message: `Team sync failed: ${error.message}`,
      })),
      TE.chain(() =>
        pipe(
          teamService.getTeams(),
          TE.chain((teams) =>
            teams.length > 0
              ? TE.right(teams)
              : TE.left(createValidationError({ message: 'No teams found after sync' })),
          ),
        ),
      ),
    );

  return { syncAndVerifyTeams } as const;
};
```

## 4. Job Implementation

### 4.1 Job Service

```typescript
// services/queue/meta/[domain].job.ts

export class TeamJobService {
  constructor(
    private readonly metaQueue: MetaQueueService,
    private readonly teamRepo: TeamRepository,
  ) {}

  processTeamJob = (job: Job<MetaJobData>): TE.TaskEither<Error, void> => {
    const { operation, id, options } = job.data.data;
    switch (operation) {
      case JobOperation.UPDATE:
        return this.handleTeamUpdate(id, options);
      case JobOperation.SYNC:
        return this.handleTeamSync(options);
      default:
        return TE.left(createQueueProcessingError({ message: `Unknown operation: ${operation}` }));
    }
  };
}
```

### 4.2 Job Operations

```typescript
private handleTeamUpdate = (id?: number, options?: JobOptions): TE.TaskEither<Error, void> =>
  pipe(
    TE.fromEither(
      E.fromNullable(new Error('Team ID is required'))(id),
    ),
    TE.chain((teamId) =>
      pipe(
        this.teamRepo.findById(teamId as TeamId),
        TE.mapLeft((e: APIError) => new Error(e.message)),
      ),
    ),
  );
```

## 5. Implementation Review

### 5.1 File-by-File Comparison

Compare your implementation with the reference domain (e.g., phases) to ensure consistency:

```typescript
// 1. Type Definitions
// teams.type.ts vs phases.type.ts
├── types/
    ├── teams.type.ts
    └── phases.type.ts

    Check:
    - Branded types consistency
    - Schema definitions
    - Type transformers
    - Repository interfaces
    - Error handling patterns

// 2. Service Layer
// teams/service.ts vs phases/service.ts
├── services/
    ├── teams/
    │   └── service.ts
    └── phases/
        └── service.ts

    Check:
    - Service interface consistency
    - Error handling patterns
    - Dependency injection
    - TaskEither usage
    - Type transformations

// 3. Workflow Layer
// teams/workflow.ts vs phases/workflow.ts
├── services/
    ├── teams/
    │   └── workflow.ts
    └── phases/
        └── workflow.ts

    Check:
    - High-level operations
    - Validation patterns
    - Error handling
    - Business logic separation

// 4. Cache Layer
// teams/cache.ts vs phases/cache.ts
├── services/
    ├── teams/
    │   └── cache.ts
    └── phases/
        └── cache.ts

    Check:
    - Cache interface consistency
    - Initialization patterns
    - Error handling
    - Key management
```

### 5.2 Review Checklist

1. **Type Safety**

   - [ ] All IDs use branded types
   - [ ] No `any` types used
   - [ ] Proper type transformers
   - [ ] Consistent error types

2. **Error Handling**

   - [ ] TaskEither used consistently
   - [ ] Error messages are descriptive
   - [ ] Error types are consistent
   - [ ] Validation errors properly handled

3. **Functional Programming**

   - [ ] Pure functions separated
   - [ ] pipe used for composition
   - [ ] Side effects isolated
   - [ ] Immutable data structures

4. **Code Organization**
   - [ ] Types centralized
   - [ ] Clear layer separation
   - [ ] Consistent naming
   - [ ] Proper exports

### 5.3 Common Differences to Address

1. **Type Definitions**

   ```typescript
   // Example: Different error handling patterns
   // phases.type.ts
   export type PhaseError = APIError & {
     code: 'VALIDATION_ERROR' | 'NOT_FOUND';
   };

   // teams.type.ts should follow:
   export type TeamError = APIError & {
     code: 'VALIDATION_ERROR' | 'NOT_FOUND';
   };
   ```

2. **Service Implementation**

   ```typescript
   // Example: Different validation patterns
   // phases/service.ts
   const validatePhase = (phase: Phase): TE.TaskEither<APIError, Phase> =>
     pipe(
       TE.fromPredicate(
         () => phase.startEvent <= phase.stopEvent,
         () => createValidationError('Invalid phase boundaries'),
       ),
     );

   // teams/service.ts should follow similar pattern:
   const validateTeam = (team: Team): TE.TaskEither<APIError, Team> =>
     pipe(
       TE.fromPredicate(
         () => team.id > 0,
         () => createValidationError('Invalid team ID'),
       ),
     );
   ```

### 5.4 Review Action Items

1. **Consistency Fixes**

   - Document any inconsistencies found
   - Create tasks for alignment
   - Prioritize critical differences

2. **Pattern Alignment**

   - Identify better patterns
   - Plan refactoring if needed
   - Document decisions

3. **Documentation Updates**
   - Update comments if needed
   - Add missing type documentation
   - Clarify complex logic

## 6. Testing Implementation

### 6.1 Unit Tests

```typescript
// __tests__/unit/services/teams/service.test.ts

describe('TeamService', () => {
  describe('syncTeams', () => {
    it('should sync teams successfully', async () => {
      // Arrange
      const mockTeams = [
        /* test data */
      ];
      const mockDeps = {
        /* mock dependencies */
      };

      // Act
      const result = await pipe(
        createTeamServiceImpl(mockDeps).syncTeams(),
        TE.getOrElse(() => Promise.reject('Failed')),
      )();

      // Assert
      expect(result).toEqual(mockTeams);
    });
  });
});
```

### 6.2 Integration Tests

```typescript
// __tests__/integration/services/teams/workflow.test.ts

describe('TeamWorkflow', () => {
  describe('syncAndVerifyTeams', () => {
    it('should sync and verify teams', async () => {
      // Test with real dependencies
    });
  });
});
```

## 7. Best Practices

### 7.1 Type Safety

- Use branded types for domain IDs
- Centralize type transformations
- Use zod schemas for validation
- Use const assertions

### 7.2 Error Handling

- Use TaskEither for async operations
- Provide descriptive messages
- Transform errors at boundaries
- Use validation errors

### 7.3 Functional Programming

- Use pipe for composition
- Keep transformations pure
- Separate effects
- Use TaskEither

### 7.4 Code Organization

- Centralize types
- Separate workflows
- Use dependency injection
- Follow naming patterns

## 8. Anti-patterns to Avoid

### 8.1 Domain Layer

- Don't mix concerns
- Don't bypass validation
- Don't duplicate types
- Don't expose internals

### 8.2 Service Layer

- Don't mix business logic
- Don't bypass error handling
- Don't hardcode dependencies
- Don't ignore validation

### 8.3 Job Layer

- Don't mix processing logic
- Don't ignore retries
- Don't bypass schedulers
- Don't hardcode operations

## 9. Application Operations

### 9.1 Development Setup

```bash
# Install dependencies
npm install

# Setup environment
cp .env.example .env

# Database setup
npm run prisma:migrate
```

### 9.2 Testing

```bash
# Run unit tests
npm run test:unit

# Run integration tests
npm run test:integration

# Run all tests
npm run test
```

### 9.3 Deployment

```bash
# Build application
npm run build

# Start production
npm start
```
