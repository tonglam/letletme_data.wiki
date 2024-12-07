The infrastructure layer handles all external concerns and technical implementations.

## Directory Structure

```plaintext
src/infrastructure/
├── api/                    # External API integrations
│   ├── fpl/               # FPL API specific
│   │   ├── client.ts      # API client
│   │   ├── events.ts      # Event endpoints
│   │   └── types.ts       # API types
│   └── common/            # Shared API concerns
│       ├── client.ts      # Base HTTP client
│       └── errors.ts      # Error handling
├── db/                    # Database concerns
│   ├── prisma/           # Prisma specific
│   │   ├── schema.prisma # DB schema
│   │   └── client.ts     # Prisma client
│   └── redis/            # Redis specific
│       ├── client.ts     # Redis client
│       └── events.ts     # Event caching
└── validation/           # Data validation
    ├── schemas/          # Validation schemas
    │   └── events.ts    # Event schemas
    └── utils/           # Validation utils
```

## Layer Components

### 1. API Integration

Handles all external API communications:

```typescript
// src/infrastructure/api/fpl/events.ts
export const EventAPI = {
  getEvents: async (): Promise<Either<Error, ReadonlyArray<EventResponse>>> => {
    try {
      const response = await FPLClient.get('/events');
      return right(response.data);
    } catch (error) {
      return left(new Error('Failed to fetch events'));
    }
  },
} as const;
```

Key responsibilities:

- HTTP client configuration
- Request/response handling
- Error management
- Rate limiting
- Authentication

### 2. Database Management

Handles data persistence:

```typescript
// src/infrastructure/db/prisma/schema.prisma
model Event {
  id                Int      @id
  name             String
  deadlineTime     DateTime
  deadlineTimeEpoch Int
  // ... other fields
}
```

Key responsibilities:

- Schema management
- Connection pooling
- Query optimization
- Transaction handling
- Migration management

### 3. Cache Management

Handles data caching:

```typescript
// src/infrastructure/db/redis/events.ts
export const EventCache = {
  KEY_PREFIX: 'event:',

  set: async (event: Event): Promise<void> => {
    await RedisClient.set(`${EventCache.KEY_PREFIX}${event.id}`, JSON.stringify(event), 'EX', 3600);
  },

  get: async (id: number): Promise<Option<Event>> => {
    const cached = await RedisClient.get(`${EventCache.KEY_PREFIX}${id}`);
    return pipe(cached, O.fromNullable, O.map(JSON.parse));
  },
} as const;
```

Key responsibilities:

- Cache strategies
- Key management
- TTL policies
- Invalidation rules
- Error handling

### 4. Validation

Handles data validation:

```typescript
// src/infrastructure/validation/schemas/events.ts
export const EventValidation = {
  schema: z.object({
    id: z.number(),
    name: z.string(),
    deadlineTime: z.string(),
    // ... other validations
  }),

  validate: async (data: unknown) => EventValidation.schema.parseAsync(data),
} as const;
```

Key responsibilities:

- Schema definitions
- Custom validators
- Error messages
- Type inference
- Validation utilities

## Best Practices

1. **Type Safety**

   - Use TypeScript for all implementations
   - Avoid type assertions
   - Define clear interfaces
   - Use generics where appropriate

2. **Error Handling**

   - Use Either for error handling
   - Implement proper error types
   - Provide meaningful error messages
   - Handle edge cases

3. **Performance**

   - Implement caching strategies
   - Optimize database queries
   - Handle connection pooling
   - Monitor performance metrics

4. **Security**
   - Implement proper authentication
   - Handle sensitive data
   - Follow security best practices
   - Regular security audits

## Example: Event Infrastructure Flow

```typescript
// API Response Type
interface EventResponse {
  id: number;
  name: string;
  deadline_time: string;
  // ... other API fields
}

// Domain Type
interface Event {
  readonly id: number;
  readonly name: string;
  readonly deadlineTime: string;
  // ... other domain fields
}

// Infrastructure Flow
const flow = async (id: number): Promise<Option<Event>> => {
  // 1. Check Cache
  const cached = await EventCache.get(id);
  if (O.isSome(cached)) return cached;

  // 2. Fetch from API
  const apiResult = await EventAPI.getEvents();
  if (E.isLeft(apiResult)) return O.none;

  // 3. Validate Data
  const validated = await EventValidation.validate(apiResult.right);
  if (E.isLeft(validated)) return O.none;

  // 4. Save to Database
  await EventRepository.save(validated.right);

  // 5. Update Cache
  await EventCache.set(validated.right);

  return O.some(validated.right);
};
```

## Testing Strategy

1. **Unit Tests**

   - Test individual components
   - Mock external dependencies
   - Test error cases
   - Validate type safety

2. **Integration Tests**

   - Test component interactions
   - Test database operations
   - Test cache operations
   - Test API integrations

3. **E2E Tests**
   - Test complete flows
   - Test error recovery
   - Test performance
   - Test security