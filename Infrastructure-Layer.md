The infrastructure layer is responsible for all external interactions and technical implementations in the application. This includes API integrations, database operations, caching, and data validation.

## Architecture Overview

```mermaid
graph TB
    subgraph InfrastructureLayer["Infrastructure Layer"]
        API[API Integration]
        DB[(Database)]
        Cache[(Cache)]
        Valid[Validation]

        API --> Valid
        Valid --> DB
        Valid --> Cache
        DB <--> Cache
    end

    ExternalAPI[External APIs] --> API
    DomainLayer[Domain Layer] --> InfrastructureLayer
    InfrastructureLayer --> DomainLayer
```

## Component Interaction Flow

```mermaid
sequenceDiagram
    participant Domain as Domain Layer
    participant Cache as Cache
    participant API as API Client
    participant Valid as Validation
    participant DB as Database

    Domain->>Cache: Request Data
    alt Data in Cache
        Cache->>Domain: Return Cached Data
    else Cache Miss
        Cache->>API: Fetch from API
        API->>Valid: Validate Response
        Valid->>DB: Save Valid Data
        Valid->>Cache: Update Cache
        Cache->>Domain: Return Data
    end
```

## Data Flow Example

```mermaid
flowchart TD
    Start[Start Request] --> CheckCache{Check Cache}
    CheckCache -->|Cache Hit| ReturnCache[Return Cached Data]
    CheckCache -->|Cache Miss| FetchAPI[Fetch from API]
    FetchAPI --> APICheck{API Success?}
    APICheck -->|No| LogError1[Log Error]
    LogError1 --> ReturnNone1[Return None]
    APICheck -->|Yes| ValidateData[Validate Data]
    ValidateData --> ValidCheck{Validation Success?}
    ValidCheck -->|No| LogError2[Log Error]
    LogError2 --> ReturnNone2[Return None]
    ValidCheck -->|Yes| SaveDB[Save to Database]
    SaveDB --> UpdateCache[Update Cache]
    UpdateCache --> ReturnData[Return Data]
```

## Error Handling Flow

```mermaid
flowchart LR
    subgraph ErrorHandling["Error Handling"]
        Error[Error Occurs] --> ErrorType{Error Type}
        ErrorType -->|API Error| APIErr[Return API Error]
        ErrorType -->|Validation Error| ValidErr[Return Validation Error]
        ErrorType -->|Database Error| DBErr[Return DB Error]
        ErrorType -->|Cache Error| CacheErr[Return Cache Error]

        APIErr --> LogError[Log Error]
        ValidErr --> LogError
        DBErr --> LogError
        CacheErr --> LogError

        LogError --> ReturnLeft[Return Either.left]
    end
```

## Testing Architecture

```mermaid
graph TB
    subgraph TestStrategy["Testing Strategy"]
        Unit[Unit Tests] --> Integration[Integration Tests]
        Integration --> E2E[E2E Tests]

        subgraph UnitTests["Unit Tests"]
            CompTests[Component Tests]
            MockTests[Mock Tests]
            ErrorTests[Error Cases]
        end

        subgraph IntegrationTests["Integration Tests"]
            APITests[API Integration]
            DBTests[Database Operations]
            CacheTests[Cache Operations]
        end

        subgraph E2ETests["E2E Tests"]
            BusinessTests[Business Flows]
            PerfTests[Performance Tests]
            SecTests[Security Tests]
        end
    end
```

## Key Responsibilities

1. External API Communication
2. Database Operations and Data Persistence
3. Caching Strategies
4. Data Validation and Type Safety
5. Error Handling and Logging

## Directory Structure

```plaintext
src/infrastructure/
├── api/                    # External API integrations
│   ├── fpl/               # Fantasy Premier League API
│   │   ├── client.ts      # FPL API client configuration
│   │   ├── events.ts      # Event-related endpoints
│   │   ├── teams.ts       # Team-related endpoints
│   │   ├── players.ts     # Player-related endpoints
│   │   └── phases.ts      # Phase-related endpoints
│   └── common/            # Shared API utilities
│       ├── client.ts      # Base HTTP client with shared config
│       └── errors.ts      # Centralized error handling
├── db/                    # Database implementations
│   ├── prisma/           # Prisma ORM integration
│   │   ├── schema.prisma # Database schema definitions
│   │   └── client.ts     # Prisma client configuration
│   └─�� redis/            # Redis caching layer
│       ├── client.ts     # Redis client configuration
│       ├── events.ts     # Event caching strategies
│       ├── teams.ts      # Team caching strategies
│       └── players.ts    # Player caching strategies
└── validation/           # Data validation layer
    ├── schemas/          # Zod validation schemas
    │   ├── events.ts    # Event validation rules
    │   ├── teams.ts     # Team validation rules
    │   ├── players.ts   # Player validation rules
    │   └── phases.ts    # Phase validation rules
    └── utils/           # Shared validation utilities
```

## Layer Components

### 1. API Integration

The API integration layer handles all external API communications with type-safe implementations:

```typescript
// src/infrastructure/api/fpl/events.ts
export const EventAPI = {
  getEvents: async (): Promise<Either<Error, ReadonlyArray<EventResponse>>> => {
    try {
      const response = await FPLClient.get<EventResponse[]>('/events');
      return right(response.data);
    } catch (error) {
      return left(new APIError('Failed to fetch events', { cause: error }));
    }
  },
} as const;
```

Key Features:

- Type-safe HTTP client configuration
- Structured request/response handling
- Comprehensive error management
- Rate limiting implementation
- Authentication handling
- Response transformation

### 2. Database Management

Handles data persistence with Prisma ORM:

```typescript
// src/infrastructure/db/prisma/schema.prisma
model Event {
  id                Int      @id
  name             String
  deadlineTime     DateTime
  deadlineTimeEpoch Int
  isFinished       Boolean  @default(false)

  @@index([deadlineTime])
  @@map("events")
}
```

Key Features:

- Type-safe schema management
- Optimized connection pooling
- Query performance optimization
- Transaction management
- Automated migrations
- Data integrity enforcement

### 3. Cache Management

Implements efficient caching strategies using Redis:

```typescript
// src/infrastructure/db/redis/events.ts
export const EventCache = {
  KEY_PREFIX: 'event:',

  set: async (event: Event): Promise<void> => {
    await RedisClient.set(
      `${EventCache.KEY_PREFIX}${event.id}`,
      JSON.stringify(event),
      'EX',
      3600, // 1 hour TTL
    );
  },

  get: async (id: number): Promise<Option<Event>> => {
    const cached = await RedisClient.get(`${EventCache.KEY_PREFIX}${id}`);
    return pipe(
      cached,
      O.fromNullable,
      O.map((data) => JSON.parse(data) as Event),
    );
  },
} as const;
```

Key Features:

- Efficient caching strategies
- Structured key management
- Configurable TTL policies
- Cache invalidation rules
- Error resilience

### 4. Validation

Implements strict data validation using Zod:

```typescript
// src/infrastructure/validation/schemas/events.ts
export const EventValidation = {
  schema: z
    .object({
      id: z.number().positive(),
      name: z.string().min(1),
      deadlineTime: z.string().datetime(),
      isFinished: z.boolean(),
    })
    .strict(),

  validate: async (data: unknown): Promise<Either<ValidationError, Event>> => {
    try {
      const validated = await EventValidation.schema.parseAsync(data);
      return right(validated);
    } catch (error) {
      return left(new ValidationError('Event validation failed', { cause: error }));
    }
  },
} as const;
```

Key Features:

- Type-safe schema definitions
- Custom validation rules
- Detailed error messages
- Runtime type checking
- Data transformation

## Best Practices

1. **Type Safety**

   - Use TypeScript with strict mode enabled
   - No usage of `any` type
   - Define explicit interfaces and types
   - Leverage generics for reusable code
   - Use readonly arrays and properties where applicable

2. **Error Handling**

   - Use `Either` type for error handling
   - Implement specific error classes
   - Provide detailed error context
   - Handle all edge cases
   - Implement proper error logging

3. **Performance**

   - Implement appropriate caching strategies
   - Optimize database queries and indexes
   - Configure connection pooling
   - Monitor and log performance metrics
   - Implement request batching where appropriate

4. **Security**
   - Implement proper authentication and authorization
   - Secure handling of sensitive data
   - Input validation and sanitization
   - Regular security audits
   - Rate limiting and request throttling
