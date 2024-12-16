# Functional Job System Implementation Guide

## 1. Bootstrap Job Overview

### A. Purpose and Scope

```mermaid
graph TD
    A[Bootstrap Job] --> B[Initial Data Load]
    A --> C[Data Synchronization]
    A --> D[Cache Warmup]

    subgraph Domains
        E[Teams]
        F[Events]
        G[Phases]
    end

    B --> E
    B --> F
    B --> G
```

### B. Core Responsibilities

- Fetch initial data from FPL API
- Validate and transform raw data
- Maintain data consistency across domains
- Manage cache state
- Handle errors and retries

## 2. Functional Design

### A. Effect Chain

```mermaid
graph LR
    A[FPL API] -->|TaskEither| B[Parse]
    B -->|Either| C[Validate]
    C -->|TaskEither| D[Persist]
    D -->|TaskEither| E[Cache]
```

### B. Data Dependencies and Processing Order

```mermaid
graph TD
    %% Data Dependencies
    subgraph Dependencies
        A[Teams] -->|Required for| B[Events]
        B -->|Required for| C[Phases]
    end

    %% Processing Flow
    subgraph Process
        D[Teams Processing] -->|Success| E[Events Processing]
        E -->|Success| F[Phases Processing]
    end

    %% Team Details
    subgraph TeamData
        D --> D1[Team Details]
        D --> D2[Team Stats]
    end

    %% Event Details
    subgraph EventData
        E --> E1[Event Schedule]
        E --> E2[Event Status]
    end

    %% Phase Details
    subgraph PhaseData
        F --> F1[Phase Rules]
        F --> F2[Phase Timeline]
    end

    %% Validation Chain
    subgraph Validation
        V1[Team Validation] -->|Valid| V2[Event Validation]
        V2 -->|Valid| V3[Phase Validation]
    end

    %% Recovery Flow
    subgraph Recovery
        V1 -->|Invalid| R1[Team Recovery]
        V2 -->|Invalid| R2[Event Recovery]
        V3 -->|Invalid| R3[Phase Recovery]
    end
```

#### Processing Requirements

1. **Team Processing**

   - Must complete successfully before events
   - Includes team details and statistics
   - Validates team existence and data integrity

2. **Event Processing**

   - Requires valid team data
   - Links events to participating teams
   - Validates event schedules and statuses

3. **Phase Processing**
   - Requires both team and event data
   - Establishes phase rules and timelines
   - Validates phase relationships

#### Dependency Management

```typescript
type ProcessingResult<T> = TaskEither<ProcessingError, T>;

interface ProcessingDependencies {
  teams: ProcessingResult<Team[]>;
  events: ProcessingResult<Event[]>;
  phases: ProcessingResult<Phase[]>;
}

const processInOrder = pipe(
  processTeams,
  chain((teams) => processEvents(teams)),
  chain((events) => processPhases(events)),
);
```

#### Recovery Strategy

- Each processing step has its own recovery mechanism
- Failed dependencies block dependent processing
- Partial success states are handled gracefully

## 3. Implementation Details

### A. Type Definitions

```typescript
// Domain Types
interface BaseDomainType {
  id: string;
  createdAt: Date;
  updatedAt: Date;
}

// Raw Types from API
interface RawTeam {
  readonly id: number;
  readonly name: string;
  readonly shortName: string;
  readonly strength: number;
}

interface RawEvent {
  readonly id: number;
  readonly name: string;
  readonly startTime: string;
  readonly teamIds: readonly number[];
}

interface RawPhase {
  readonly id: number;
  readonly name: string;
  readonly eventId: number;
  readonly rules: readonly string[];
}

// Validated Domain Types
interface Team extends BaseDomainType {
  readonly name: string;
  readonly shortName: string;
  readonly strength: number;
}

interface Event extends BaseDomainType {
  readonly name: string;
  readonly startTime: Date;
  readonly teams: readonly Team[];
}

interface Phase extends BaseDomainType {
  readonly name: string;
  readonly event: Event;
  readonly rules: readonly string[];
}

// Error Types
type DomainError =
  | { readonly _tag: 'ValidationError'; readonly message: string }
  | { readonly _tag: 'PersistenceError'; readonly cause: Error }
  | { readonly _tag: 'CacheError'; readonly key: string };

// Processing Types
interface ProcessingContext {
  readonly transaction: Transaction;
  readonly cache: CacheClient;
  readonly logger: Logger;
}

type ProcessFn<T> = (ctx: ProcessingContext) => TaskEither<DomainError, T>;

// Service Types
interface BootstrapService {
  readonly processTeams: ProcessFn<readonly Team[]>;
  readonly processEvents: (teams: readonly Team[]) => ProcessFn<readonly Event[]>;
  readonly processPhases: (events: readonly Event[]) => ProcessFn<readonly Phase[]>;
}

// Validation Types
type Validator<T> = (raw: unknown) => Either<ValidationError, T>;
type ValidationRule<T> = (value: T) => Either<ValidationError, T>;

const validateTeam: Validator<Team> = flow(
  validateRequired('name'),
  chain(validateString('shortName')),
  chain(validateNumber('strength')),
);

// Effect Types
type EffectResult<T> = TaskEither<DomainError, T>;
type CacheResult<T> = TaskEither<CacheError, T>;
type DBResult<T> = TaskEither<PersistenceError, T>;
```

```mermaid
graph TD
    A[Domain Types] --> B[Raw Types]
    A --> C[Validated Types]
    A --> D[Cached Types]

    subgraph Type Hierarchy
        B1[BaseDomainType]
        B1 --> C1[Team]
        B1 --> C2[Event]
        B1 --> C3[Phase]
    end

    subgraph Error Handling
        E1[DomainError]
        E1 --> E2[ValidationError]
        E1 --> E3[PersistenceError]
        E1 --> E4[CacheError]
    end
```

### B. Effect Composition

```mermaid
sequenceDiagram
    participant R as Raw Data
    participant V as Validation
    participant P as Persistence
    participant C as Cache

    Note over R,C: Effect Chain
    R->>V: TaskEither<FPLError, RawData>
    V->>V: Either<ValidationError, Domain>
    V->>P: TaskEither<DBError, Domain>
    P->>C: TaskEither<CacheError, void>
```

### C. Error Channel

```mermaid
graph LR
    subgraph Error Types
        A[FPLError] --> E[AppError]
        B[ValidationError] --> E
        C[DBError] --> E
        D[CacheError] --> E
    end

    E -->|handle| F[Recovery]
    F -->|retry| G[Operation]
    F -->|skip| H[Next]
```

## 4. Processing Strategy

### A. Domain Processing Flow

```mermaid
sequenceDiagram
    participant FPL as FPL Client
    participant BS as Bootstrap Service
    participant DOM as Domain Services
    participant DB as Database
    participant CH as Cache

    FPL->>BS: Raw Data

    par Teams Processing
        BS->>DOM: Process Teams
        DOM->>DB: Save Teams
        DOM->>CH: Cache Teams
    and Events Processing
        BS->>DOM: Process Events
        DOM->>DB: Save Events
        DOM->>CH: Cache Events
    and Phases Processing
        BS->>DOM: Process Phases
        DOM->>DB: Save Phases
        DOM->>CH: Cache Phases
    end
```

### B. Error Recovery

```mermaid
graph TD
    A[Error Detected] --> B{Error Type}
    B -->|API| C[Retry with Backoff]
    B -->|Validation| D[Skip & Log]
    B -->|DB| E[Rollback]
    B -->|Cache| F[Invalidate]
```

## 5. Implementation Components

### A. Infrastructure Layer

- FPL Client: API interaction
- Database Client: Persistence
- Cache Client: Data caching
- Error Handler: Error management

### B. Domain Layer

- Team Domain: Team validation & rules
- Event Domain: Event validation & rules
- Phase Domain: Phase validation & rules

### C. Service Layer

- Bootstrap Service: Process orchestration
- Transaction Service: Data consistency
- Cache Service: Cache management

## 6. Error Handling Strategy

### A. Error Types

- API Errors: Connection, timeout, rate limits
- Validation Errors: Invalid data, missing fields
- Persistence Errors: DB failures, constraints
- Cache Errors: Cache misses, invalidation

### B. Recovery Strategies

- Retry with exponential backoff
- Partial success handling
- Transaction rollback
- Cache invalidation

## 7. Performance Optimization

### A. Processing Optimizations

```mermaid
graph TD
    A[Optimization] --> B[Parallel Processing]
    A --> C[Batch Operations]
    A --> D[Smart Caching]
    A --> E[Connection Pooling]
```

### B. Caching Strategy

- Cache warmed after successful processing
- Hierarchical invalidation
- TTL policies per domain
- Cache dependencies management

## 8. Monitoring and Maintenance

### A. Key Metrics

- Job execution time
- Success/failure rates
- Data validation stats
- Cache hit ratios

### B. Health Checks

- API availability
- Database connectivity
- Cache status
- Domain validation status

## 9. Implementation Examples

### A. Type-Safe Job Implementation

```typescript
// Job Definition
interface BootstrapJob<T extends BaseDomainType> {
  readonly process: ProcessFn<readonly T[]>;
  readonly validate: Validator<T>;
  readonly persist: (data: readonly T[]) => DBResult<void>;
  readonly cache: (data: readonly T[]) => CacheResult<void>;
}

// Concrete Implementation
const createTeamBootstrapJob = (
  fplClient: FPLClient,
  db: Database,
  cache: CacheClient,
): BootstrapJob<Team> => ({
  process: (ctx: ProcessingContext) =>
    pipe(
      fplClient.getTeams(),
      chain(validateTeams),
      chain(persistTeams(db)),
      chain(cacheTeams(cache)),
    ),
  validate: flow(
    validateRequired('name'),
    chain(validateString('shortName')),
    chain(validateNumber('strength')),
  ),
  persist: (teams) =>
    db.transaction((tx) =>
      pipe(
        tx.teams.deleteMany({}),
        chain(() => tx.teams.createMany({ data: teams })),
      ),
    ),
  cache: (teams) =>
    pipe(
      cache.del('teams:*'),
      chain(() => cache.set('teams:all', teams)),
    ),
});

// Error Handling
const withErrorHandling = <T>(job: BootstrapJob<T>): BootstrapJob<T> => ({
  ...job,
  process: (ctx) =>
    pipe(
      job.process(ctx),
      orElse((error) =>
        pipe(
          logError(error),
          chain(retryStrategy),
          chain(() => job.process(ctx)),
        ),
      ),
    ),
});

// Composition
const createBootstrapPipeline = (
  teamJob: BootstrapJob<Team>,
  eventJob: BootstrapJob<Event>,
  phaseJob: BootstrapJob<Phase>,
) =>
  pipe(
    teamJob.process,
    chain((teams) => eventJob.process({ teams })),
    chain((events) => phaseJob.process({ events })),
  );
```

### B. Validation Implementation

```typescript
// Validation Rules
const validateTeam = (raw: unknown): Either<ValidationError, Team> =>
  pipe(
    raw,
    validateShape({
      id: validateNumber,
      name: validateString,
      shortName: validateString,
      strength: validateNumber,
    }),
    map(transformToTeam),
  );

// Smart Constructors
const createTeam = (raw: RawTeam): Either<ValidationError, Team> =>
  pipe(
    raw,
    validateTeam,
    map((validated) => ({
      ...validated,
      createdAt: new Date(),
      updatedAt: new Date(),
    })),
  );

// Validation Combinators
const validateAll =
  <T>(validators: readonly Validator<T>[]): Validator<T> =>
  (value: T) =>
    pipe(
      validators,
      A.sequence(E.Applicative),
      map(() => value),
    );
```

### C. Effect Management

```typescript
// Effect Composition
const processTeams = (ctx: ProcessingContext): TaskEither<DomainError, readonly Team[]> =>
  pipe(
    ctx.fplClient.getTeams(),
    mapLeft(toFPLError),
    chain(validateTeams),
    chainFirst(logProcessing('teams')),
    chain(persistTeams(ctx.db)),
    chain(cacheTeams(ctx.cache)),
  );

// Transaction Management
const withTransaction = <T>(
  db: Database,
  operation: (tx: Transaction) => TaskEither<DomainError, T>,
): TaskEither<DomainError, T> => pipe(db.transaction(operation), mapLeft(toPersistenceError));

// Cache Management
const withCache = <T>(
  cache: CacheClient,
  key: string,
  operation: () => TaskEither<DomainError, T>,
): TaskEither<DomainError, T> =>
  pipe(
    cache.get<T>(key),
    orElse(() =>
      pipe(
        operation(),
        chainFirst((result) => cache.set(key, result)),
      ),
    ),
  );
```
