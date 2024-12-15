## Overview

This document outlines the job architecture for the Letletme Data Service, focusing on a hybrid approach combining database triggers, views, and job queues for optimal data processing and event handling.

## Job Categories

### 1. Meta Data Jobs (FPL API Integration)

These jobs maintain the source of truth by fetching and updating data from the FPL API.

#### A. Bootstrap Meta Data

Handles base meta data that forms the foundation of the system.

```typescript
interface BootstrapMetaJobs {
  BOOTSTRAP_META: {
    type: 'SCHEDULED';
    schedule: '@daily'; // Once a day check for changes
    data: ['teams', 'phases', 'events'];
    priority: 'high';
    // Run sequentially to maintain consistency
    sequence: ['phases', 'teams', 'events'];
    validation: true;
  };
}
```

Characteristics:

- Daily scheduled check for changes
- Sequential processing to maintain consistency
- Data validation and consistency checks
- Cache invalidation on changes

#### B. Live Update Jobs

Handles frequent updates during live game periods.

```typescript
interface LiveUpdateJobs {
  EVENT_UPDATE: {
    type: 'SCHEDULED';
    schedule: '*/5 * * * *'; // Every 5 minutes
    dependencies: ['BOOTSTRAP_META'];
    priority: 'high';
    validation: true;
  };
  EVENT_LIVE_UPDATE: {
    type: 'SCHEDULED';
    schedule: '*/2 * * * *'; // Every 2 minutes during live
    dependencies: ['EVENT_UPDATE'];
    priority: 'high';
    validation: true;
  };
}
```

Characteristics:

- High-frequency updates during live periods
- Dependency-based execution
- Real-time data validation
- Cache management

#### C. Caching Strategy

```typescript
const MetaDataConfig = {
  bootstrap: {
    schedule: '@daily',
    retryAttempts: 3,
    timeout: 30000,
    validation: true,
  },
  caching: {
    teams: { ttl: 86400 }, // 24 hours
    phases: { ttl: 86400 }, // 24 hours
    events: { ttl: 3600 }, // 1 hour
  },
  monitoring: {
    alertOnChange: true,
    trackHistory: true,
  },
} as const;
```

### 2. Event Processing (Hybrid Approach)

Event processing is handled through a combination of DB triggers, views, and BullMQ jobs based on resource intensity and timing requirements.

#### A. Database Views (Reporting Data)

```sql
-- Example: League Event Statistics View
CREATE VIEW league_event_stats_view AS
SELECT
    l.league_id,
    e.event_id,
    COUNT(DISTINCT p.entry_id) as total_entries,
    AVG(p.points) as average_points,
    MAX(p.points) as highest_points,
    MIN(p.points) as lowest_points
FROM leagues l
JOIN league_entries le ON l.id = le.league_id
JOIN event_entry_stats p ON le.entry_id = p.entry_id
JOIN events e ON p.event_id = e.id
GROUP BY l.league_id, e.event_id;

-- Example: Materialized View for Heavy Computations
CREATE MATERIALIZED VIEW league_historical_stats AS
SELECT
    l.league_id,
    e.event_id,
    -- Complex statistical calculations
    -- Historical trends
    -- Performance metrics
FROM leagues l
JOIN league_entries le ON l.id = le.league_id
-- ... other joins
GROUP BY l.league_id, e.event_id
WITH DATA;
```

Use Cases:

- League statistics reports
- Tournament standings
- Historical performance analysis
- Cross-table aggregations

Characteristics:

- Real-time data access
- No additional storage (for simple views)
- Automatic updates
- Complex query optimization

#### B. DB Trigger Events (Light-weight, Immediate)

```sql
-- Example DB Trigger for immediate notifications
CREATE FUNCTION notify_event_update() RETURNS TRIGGER AS $$
BEGIN
    -- Only notify for critical changes
    IF NEW.status != OLD.status OR NEW.is_live != OLD.is_live THEN
        PERFORM pg_notify(
            'event_updates',
            json_build_object(
                'event_id', NEW.id,
                'type', 'event_update',
                'priority', CASE WHEN NEW.is_live THEN 'high' ELSE 'normal' END
            )::text
        );
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

Use Cases:

- Status changes notifications
- Live score notifications
- Simple data validations
- Event state transitions

#### C. BullMQ Jobs (Resource-Intensive)

```typescript
interface ResourceIntensiveJobs {
  MATERIALIZED_VIEW_REFRESH: {
    trigger: 'CRON';
    schedule: '0 */1 * * *'; // Every hour
    views: ['league_historical_stats'];
    priority: 'low';
  };
  TOURNAMENT_LIVE_SCORES: {
    trigger: 'CRON';
    schedule: '*/5 * * * *';
    batchSize: 100;
    priority: 'medium';
  };
  LEAGUE_EVENT_STATS: {
    trigger: 'EVENT';
    dependencies: ['event_live'];
    batchSize: 50;
    priority: 'low';
  };
}
```

Use Cases:

- Tournament score calculations
- League statistics processing
- Historical data analysis
- Batch data updates

### 3. Timing-Based Jobs

Jobs are categorized based on their execution timing patterns and real-world requirements.

#### A. Daily Meta Data Jobs (Early Morning)

```typescript
interface DailyMetaJobs {
  EVENT_DATA_UPDATE: {
    schedule: '35 6 * * *'; // 6:35 AM
    type: 'META';
    source: 'FPL_API';
    priority: 'high';
  };
  PLAYER_VALUE_UPDATE: {
    schedule: '28-35 9 * * *'; // 9:28-9:35 AM
    type: 'META';
    source: 'FPL_API';
    priority: 'high';
    concurrent: true; // Runs in separate thread pool
  };
  PLAYER_STAT_UPDATE: {
    schedule: '40 9 * * *'; // 9:40 AM
    type: 'META';
    dependencies: ['PLAYER_VALUE_UPDATE'];
  };
  ENTRY_INFO_UPDATE: {
    schedule: '30 10 * * *'; // 10:30 AM
    type: 'HYBRID';
    phases: {
      meta: ['event_data'];
      external: {
        type: 'BATCH';
        source: 'FPL_API';
        batchSize: 50;
      };
    };
  };
}
```

Characteristics:

- Early morning execution
- Sequential dependencies
- Mix of meta and batch processing
- Critical for daily data accuracy

#### B. Match Day Jobs (Time-Window Specific)

```typescript
interface MatchDayJobs {
  EVENT_LIVE_CACHE: {
    schedule: '*/1 0-7,19-23 * * *'; // Every minute during specific hours
    type: 'LIVE';
    condition: 'isMatchDayTime';
    priority: 'critical';
    cache: {
      strategy: 'write-through';
      ttl: 60; // 1 minute
    };
  };
  EVENT_LIVE_DATA: {
    schedule: '0 */1 * * *'; // Every hour
    type: 'LIVE';
    condition: 'isMatchDayTime';
    dependencies: ['EVENT_LIVE_CACHE'];
  };
  MATCH_DAY_REPORTS: {
    schedule: '0 6,8,10 * * *'; // 6 AM, 8 AM, 10 AM
    type: 'SEQUENCE';
    condition: 'isMatchDay';
    sequence: [
      'EVENT_LIVE',
      'EVENT_OVERALL_RESULT',
      'EVENT_LIVE_SUMMARY',
      'EVENT_LIVE_EXPLAIN',
      'STANDINGS',
    ];
    rollback: true;
  };
}
```

Characteristics:

- Time-window specific execution
- High-frequency updates during match times
- Sequential processing for reports
- Conditional execution based on match status

#### C. Tournament Processing Jobs (Post-Match Day)

```typescript
interface TournamentProcessingJobs {
  POINTS_RACE_UPDATE: {
    schedule: '20 6,8,10 * * *';
    type: 'PROCESSING';
    condition: 'isAfterMatchDay';
    dependencies: ['MATCH_DAY_REPORTS'];
    validation: true;
  };
  BATTLE_RACE_UPDATE: {
    schedule: '30 6,8,10 * * *';
    dependencies: ['POINTS_RACE_UPDATE'];
    validation: true;
  };
  KNOCKOUT_UPDATE: {
    schedule: '40 6,8,10 * * *';
    dependencies: ['BATTLE_RACE_UPDATE'];
    validation: true;
  };
  TOURNAMENT_CUP_UPDATE: {
    schedule: '55 6,8,10 * * *';
    dependencies: ['KNOCKOUT_UPDATE'];
    validation: true;
  };
}
```

Characteristics:

- Post-match day processing
- Strong sequential dependencies
- Data validation requirements
- Tournament-specific logic

#### D. Selection Period Jobs (Pre-Deadline)

```typescript
interface SelectionPeriodJobs {
  LEAGUE_EVENT_PICK: {
    schedule: '0/5 0-4,18-23 * * *'; // Every 5 mins during selection hours
    type: 'BATCH';
    condition: 'isSelectTime';
    priority: 'high';
    batch: {
      size: 100;
      maxConcurrent: 3;
    };
  };
  TOURNAMENT_PICKS_TRANSFERS: {
    schedule: '0/5 0-4,18-23 * * *';
    type: 'BATCH';
    condition: 'isSelectTime';
    parallel: true;
    batch: {
      size: 50;
      maxConcurrent: 5;
    };
  };
}
```

Characteristics:

- Pre-deadline period execution
- High-frequency batch processing
- Parallel execution where possible
- Time-window specific operation

#### E. Condition Management

```typescript
interface JobConditions {
  isMatchDayTime: {
    check: () => boolean;
    params: {
      eventId: number;
      timeWindows: {
        start: string[]; // ['00:00', '19:00']
        end: string[]; // ['07:00', '23:59']
      };
    };
  };
  isMatchDay: {
    check: () => boolean;
    params: {
      eventId: number;
      hasFixtures: boolean;
    };
  };
  isSelectTime: {
    check: () => boolean;
    params: {
      eventId: number;
      deadlineTime: Date;
      windowHours: number; // Hours before deadline
    };
  };
  isAfterMatchDay: {
    check: () => boolean;
    params: {
      eventId: number;
      allFixturesComplete: boolean;
    };
  };
}
```

### 4. Hybrid Jobs (Meta Data + External APIs)

Jobs that combine meta data processing with external API calls require special handling to maintain efficiency and reliability.

#### A. Job Structure

```typescript
interface HybridJobDefinition {
  TOURNAMENT_EVENT_DATA: {
    // Phase 1: Meta Data Collection
    metaPhase: {
      type: 'INTERNAL';
      dependencies: ['events', 'fixtures', 'teams'];
      priority: 'high';
      validation: true;
    };
    // Phase 2: External Data Collection
    externalPhase: {
      type: 'EXTERNAL_API';
      batchSize: 20; // Process 20 entries at a time
      rateLimit: {
        requests: 10;
        period: '1m';
      };
      retryStrategy: {
        attempts: 3;
        backoff: 'exponential';
      };
    };
    // Phase 3: Data Integration
    integrationPhase: {
      type: 'PROCESSING';
      priority: 'medium';
      consistency: true;
    };
  };
}
```

#### B. Processing Flow

```mermaid
sequenceDiagram
    participant Meta as Meta Store
    participant Queue as Job Queue
    participant Worker as Job Worker
    participant API as External API
    participant DB as Database

    Note over Queue: Start Hybrid Job

    %% Phase 1: Meta Data
    Worker->>Meta: Fetch Required Meta Data
    Meta-->>Worker: Meta Data (events, fixtures)

    %% Phase 2: Batch Processing
    loop For each batch
        Worker->>API: Fetch External Data
        API-->>Worker: External Data
        Worker->>Worker: Rate Limit Check
        Note over Worker: Process Batch
    end

    %% Phase 3: Integration
    Worker->>DB: Update Tournament Data
    DB-->>Worker: Confirmation

    Note over Queue: Complete Job
```

#### C. Configuration

```typescript
const HybridJobConfig = {
  tournamentEventData: {
    // Meta data phase configuration
    metaData: {
      required: ['events', 'fixtures', 'teams'],
      caching: {
        enabled: true,
        ttl: 3600, // 1 hour
      },
      validation: {
        consistency: true,
        relationships: true,
      },
    },
    // External API phase configuration
    externalApi: {
      batching: {
        size: 20,
        concurrency: 3,
        timeout: 5000, // 5 seconds per request
      },
      rateLimit: {
        requests: 10,
        period: '1m',
        strategy: 'sliding-window',
      },
      retry: {
        attempts: 3,
        backoff: {
          type: 'exponential',
          initial: 1000,
        },
      },
    },
    // Integration phase configuration
    integration: {
      strategy: 'upsert',
      validation: true,
      rollback: true,
      notification: true,
    },
  },
} as const;
```

#### D. Error Handling

```typescript
interface HybridJobError {
  // Phase-specific error handling
  metaPhase: {
    type: 'META_ERROR';
    action: 'RETRY' | 'FAIL';
    maxRetries: 3;
  };
  externalPhase: {
    type: 'API_ERROR';
    action: 'CONTINUE' | 'RETRY' | 'SKIP';
    // Continue with partial data
    partialDataThreshold: 0.8; // 80% success rate acceptable
  };
  integrationPhase: {
    type: 'INTEGRATION_ERROR';
    action: 'ROLLBACK' | 'RETRY';
    notification: true;
  };
}
```

Characteristics:

- Phased execution approach
- Batch processing for external calls
- Rate limiting and retry strategies
- Partial success handling
- Data consistency validation

## Processing Flow

```mermaid
sequenceDiagram
    participant FPL as FPL API
    participant Boot as Bootstrap Job
    participant Live as Live Update Jobs
    participant PG as PostgreSQL
    participant View as DB Views
    participant Cache as Redis Cache
    participant Worker as Event Worker

    Note over Boot: Daily Check
    Boot->>FPL: Fetch Meta Data
    FPL-->>Boot: Meta Data

    alt Data Changed
        Boot->>PG: Update Meta Tables
        Boot->>Cache: Invalidate Cache
    end

    Note over Live: Regular Updates
    Live->>FPL: Fetch Event Updates
    FPL-->>Live: Event Data
    Live->>PG: Update Event Data

    alt Real-time Reporting
        PG->>View: Auto-Update Views
    else Resource-Intensive Tasks
        PG->>Worker: Process Updates
    end
```

## Implementation Strategy

### 1. Meta Data Management

- **Bootstrap Process**

  - Daily verification of base data
  - Sequential updates for consistency
  - Validation of data relationships
  - Cache invalidation management

- **Live Updates**
  - High-frequency event updates
  - Real-time data validation
  - Dependency management
  - Cache optimization

### 1. Database Views

- **Real-time Views**

  - Simple aggregations
  - Current state reporting
  - Cross-table joins
  - Performance metrics

- **Materialized Views**
  - Complex calculations
  - Historical analysis
  - Trend computation
  - Heavy aggregations

### 1. Database Triggers

- **Immediate Processing**

  - Status changes
  - Live updates
  - Simple notifications
  - State transitions

- **Characteristics**
  - Low latency
  - Transactional safety
  - Simple processing logic
  - Minimal resource usage

### 2. BullMQ Jobs

- **Batch Processing**

  - Score calculations
  - Statistics aggregation
  - Complex analytics
  - Resource-intensive operations

- **Characteristics**
  - Controlled resource usage
  - Batch optimization
  - Retry mechanisms
  - Progress tracking

## Configuration Management

### 1. Job Configurations

```typescript
const ProcessingConfig = {
  metaData: {
    bootstrap: {
      schedule: '@daily',
      sequence: ['phases', 'teams', 'events'],
      validation: {
        enabled: true,
        consistency: true,
        relationships: true,
      },
      retries: {
        attempts: 3,
        backoff: 'exponential',
      },
    },
    liveUpdates: {
      event: {
        schedule: '*/5 * * * *',
        validation: true,
        priority: 'high',
      },
      eventLive: {
        schedule: '*/2 * * * *',
        validation: true,
        priority: 'high',
      },
    },
  },
  views: {
    realTime: {
      league_event_stats: true,
      tournament_standings: true,
    },
    materialized: {
      historical_stats: {
        refreshSchedule: '0 */1 * * *', // Every hour
        refreshMethod: 'CONCURRENT',
      },
    },
  },
  triggers: {
    eventUpdates: {
      immediate: ['status', 'is_live', 'deadline'],
      batched: ['statistics', 'rankings'],
    },
    liveScores: {
      immediate: ['score_changes', 'status_changes'],
      batched: ['performance_calculations', 'tournament_updates'],
    },
  },
  queues: {
    batchProcessor: {
      name: 'batch-processor',
      concurrency: 3,
      rateLimit: { max: 5, duration: 1000 },
    },
    analyticsProcessor: {
      name: 'analytics-processor',
      concurrency: 2,
      rateLimit: { max: 2, duration: 1000 },
    },
  },
  timing: {
    daily: {
      defaultPriority: 'low',
      retryStrategy: 'exponential',
      maxRetries: 3,
    },
    matchDay: {
      defaultPriority: 'high',
      retryStrategy: 'immediate',
      maxRetries: 5,
      activeWindow: {
        pre: { hours: 3 },
        post: { hours: 3 },
      },
    },
    deadline: {
      defaultPriority: 'critical',
      retryStrategy: 'none', // Must succeed first time
      notifications: true,
      lockTimeout: 30000, // 30 seconds
    },
  },
  hybrid: {
    jobs: {
      tournamentEventData: {
        phases: ['meta', 'external', 'integration'],
        priority: 'high',
        schedule: '@hourly',
        timeout: 3600000, // 1 hour total timeout
        monitoring: {
          progress: true,
          metrics: true,
          alerts: true,
        },
      },
    },
    batching: {
      defaultSize: 20,
      maxConcurrency: 3,
      rateLimits: {
        default: { max: 10, period: '1m' },
        critical: { max: 20, period: '1m' },
      },
    },
    error: {
      retryStrategies: {
        meta: { attempts: 3, backoff: 'exponential' },
        api: { attempts: 5, backoff: 'exponential' },
        integration: { attempts: 2, backoff: 'fixed' },
      },
      thresholds: {
        partialSuccess: 0.8,
        errorRate: 0.2,
      },
    },
  },
  realWorld: {
    timeWindows: {
      matchDay: {
        morning: ['06:00', '10:00'],
        evening: ['19:00', '23:59'],
      },
      selection: {
        windows: ['00:00-04:00', '18:00-23:59'],
      },
    },
    batchProcessing: {
      league: {
        batchSize: 100,
        maxConcurrent: 3,
        timeout: 30000,
      },
      tournament: {
        batchSize: 50,
        maxConcurrent: 5,
        timeout: 45000,
      },
    },
    validation: {
      required: ['POINTS_RACE', 'BATTLE_RACE', 'KNOCKOUT'],
      optional: ['TOURNAMENT_CUP'],
    },
  },
} as const;
```

### 2. Processing Rules

- **DB Triggers**

  - Must complete under 100ms
  - No external API calls
  - No complex calculations
  - Simple data validations

- **BullMQ Jobs**
  - Batch size limits
  - Resource monitoring
  - Progress tracking
  - Error recovery

## Monitoring and Observability

### 1. DB Trigger Metrics

- Trigger execution times
- Notification success rates
- Error rates
- Transaction impacts

### 2. Job Queue Metrics

- Job completion rates
- Processing times
- Resource usage
- Queue health

### 3. Combined Monitoring

- System-wide latency
- Resource utilization
- Error patterns
- Performance bottlenecks

### Additional Monitoring Metrics

```typescript
interface TimingMetrics {
  matchDay: {
    activeJobs: number;
    windowStatus: 'pre' | 'live' | 'post';
    nextFixture: Date;
    activeFixtures: number[];
  };
  deadline: {
    nextDeadline: Date;
    timeToDeadline: number;
    pendingActions: string[];
    lastProcessed: Date;
  };
  daily: {
    lastRunTime: Date;
    successRate: number;
    averageDuration: number;
  };
}
```

### Additional Monitoring Metrics

```typescript
interface HybridJobMetrics {
  phases: {
    meta: {
      duration: number;
      successRate: number;
      lastUpdate: Date;
    };
    external: {
      batchesProcessed: number;
      successRate: number;
      apiLatency: number;
      rateLimit: {
        remaining: number;
        reset: Date;
      };
    };
    integration: {
      recordsProcessed: number;
      successRate: number;
      rollbacks: number;
    };
  };
  overall: {
    status: 'running' | 'completed' | 'failed';
    progress: number;
    startTime: Date;
    endTime?: Date;
    errors: Array<{
      phase: string;
      error: string;
      timestamp: Date;
    }>;
  };
}
```

## Maintenance Tasks

### 1. Database Maintenance

- Trigger performance review
- Notification queue cleanup
- Transaction log management
- Index optimization

### 2. Queue Maintenance

- Dead letter processing
- Queue cleanup
- Worker health checks
- Performance tuning

### 3. Health Checks

- Trigger responsiveness
- Queue processing rates
- Resource utilization
- Error rate monitoring

## Redis Caching Strategy

### 1. Access Pattern Analysis

Meta Jobs (Write-Heavy):

- Bootstrap meta data updates
- Player value/stats updates
- Live match data caching
- Event data updates

Hybrid Jobs (Read-Heavy):

- Tournament processing reading cached event data
- League standings calculations
- Selection period entry validations
- Match day report generation

```mermaid
flowchart TD
    subgraph Meta Jobs [Meta Jobs - Write Heavy]
        M1[Bootstrap Updates]
        M2[Player Updates]
        M3[Live Match Data]
        M4[Event Updates]
    end

    subgraph Hybrid Jobs [Hybrid Jobs - Read Heavy]
        H1[Tournament Processing]
        H2[League Standings]
        H3[Selection Validation]
        H4[Match Reports]
    end

    subgraph Redis [Redis Instances]
        R1[Write-Optimized Redis]
        R2[Read-Optimized Redis]
    end

    M1 --> R1
    M2 --> R1
    M3 --> R1
    M4 --> R1

    R2 --> H1
    R2 --> H2
    R2 --> H3
    R2 --> H4

    R1 -.Replication.-> R2
```

### 2. Caching Strategy Flow

```mermaid
sequenceDiagram
    participant MJ as Meta Jobs
    participant WR as Write Redis
    participant RR as Read Redis
    participant HJ as Hybrid Jobs
    participant LC as Local Cache

    Note over MJ,HJ: Write Path
    MJ->>WR: Write Critical Data
    WR-->>MJ: Acknowledge
    WR->>RR: Async Replication

    Note over MJ,HJ: Read Path
    HJ->>LC: Check Local Cache
    alt Cache Hit
        LC-->>HJ: Return Data
    else Cache Miss
        HJ->>RR: Batch Read
        RR-->>HJ: Return Data
        HJ->>LC: Update Cache
    end
```

### 3. Key Design Principles

#### A. Write Strategy

1. Critical vs Non-Critical Data

   - Critical (Live Match Data): Write-Through
   - Non-Critical (Daily Updates): Write-Behind with batching

2. Data Persistence Levels
   ```
   Priority 1 (Immediate): Live match data, Player values
   Priority 2 (Batched): Statistics, Historical data
   Priority 3 (Eventual): Analytics, Reports
   ```

#### B. Read Strategy

1. Multi-Level Caching

   ```
   L1: Application Memory (Quick access, small size)
   L2: Read Redis (Main cache, optimized for reads)
   L3: Write Redis (Source of truth)
   ```

2. Cache Invalidation Flow

```mermaid
flowchart LR
    subgraph Write Path
        W1[Meta Update] --> W2[Write Redis]
        W2 --> W3[Generate Event]
    end

    subgraph Invalidation
        W3 --> I1[Notify Subscribers]
        I1 --> I2[Clear Local Cache]
        I1 --> I3[Update Read Redis]
    end

    subgraph Read Path
        R1[Request] --> R2[Check Local]
        R2 --> R3[Check Redis]
        R3 --> R4[Return Data]
    end
```

### 4. Data Organization

#### A. Key Structure

```
meta:{type}:{id}        # Meta data
live:{event}:{type}     # Live data
cache:{service}:{key}   # Application cache
temp:{job}:{id}        # Temporary data
```

#### B. TTL Strategy

```
Live Data: 5 minutes
Meta Data: 1 hour
Cache Data: 15 minutes
Temporary: Job duration
```

### 5. Optimization Strategies

```mermaid
flowchart TD
    subgraph Write Optimizations
        W1[Batch Updates]
        W2[Write-Behind Cache]
        W3[Compression]
        W4[Key Expiry]
    end

    subgraph Read Optimizations
        R1[Local Caching]
        R2[Batch Reads]
        R3[Pipeline Requests]
        R4[Read Replicas]
    end

    subgraph Memory Optimizations
        M1[Data Structure Selection]
        M2[Selective Caching]
        M3[TTL Management]
        M4[Memory Limits]
    end
```

### 6. Monitoring and Alerts

```mermaid
flowchart LR
    subgraph Metrics Collection
        M1[Cache Hit Rate]
        M2[Write Latency]
        M3[Memory Usage]
        M4[Error Rates]
    end

    subgraph Alert Thresholds
        A1[Memory > 80%]
        A2[Latency > 100ms]
        A3[Errors > 10%]
        A4[Miss Rate > 20%]
    end

    M1 --> A4
    M2 --> A2
    M3 --> A1
    M4 --> A3
```

### 7. Redis Configuration

```typescript
const RedisCacheConfig = {
  writeInstance: {
    host: process.env.REDIS_WRITE_HOST,
    port: parseInt(process.env.REDIS_WRITE_PORT, 10),
    db: 0,
    maxConnections: 10,
    commandTimeout: 3000,
    retryStrategy: (times: number) => Math.min(times * 50, 2000),
  },
  readInstance: {
    host: process.env.REDIS_READ_HOST,
    port: parseInt(process.env.REDIS_READ_PORT, 10),
    db: 0,
    maxConnections: 20,
    readOnly: true,
    commandTimeout: 1000,
  },
  monitoring: {
    slowLog: 100, // ms
    memoryAlerts: true,
    errorThreshold: 0.1, // 10%
    missRateThreshold: 0.2, // 20%
  },
} as const;
```

## Redis Transaction Management

### 1. Transaction Flow

```mermaid
sequenceDiagram
    participant MJ1 as Meta Job 1
    participant MJ2 as Meta Job 2
    participant TM as Transaction Manager
    participant RL as Rate Limiter
    participant R as Redis Master
    participant RC as Redis Client Pool

    Note over TM: Transaction Queue Management

    par Job 1 Write Request
        MJ1->>TM: Request Write (Priority: High)
        TM->>RL: Check Write Rate
    and Job 2 Write Request
        MJ2->>TM: Request Write (Priority: Medium)
        TM->>RL: Check Write Rate
    end

    Note over TM: Transaction Orchestration

    TM->>RC: Get Client from Pool
    RC->>R: MULTI

    alt High Priority Transaction
        R->>R: Process Job 1 Write
        Note over R: Atomic Operation
    else Queued Transaction
        R->>R: Queue Job 2 Write
        Note over R: Wait for Available Slot
    end

    RC->>R: EXEC
    R-->>TM: Transaction Result
    TM-->>MJ1: Write Complete
    TM-->>MJ2: Write Complete
```

### 2. Priority Levels

```typescript
interface RedisTransactionPriority {
  CRITICAL: {
    level: 1;
    maxWaitTime: 500; // ms
    retryAttempts: 3;
    // Live match data, player values
    operations: ['EVENT_LIVE_UPDATE', 'PLAYER_VALUE_UPDATE'];
  };
  HIGH: {
    level: 2;
    maxWaitTime: 1000; // ms
    retryAttempts: 2;
    // Bootstrap updates, event data
    operations: ['BOOTSTRAP_UPDATE', 'EVENT_DATA_UPDATE'];
  };
  MEDIUM: {
    level: 3;
    maxWaitTime: 2000; // ms
    retryAttempts: 1;
    // Stats updates, historical data
    operations: ['STATS_UPDATE', 'HISTORICAL_DATA'];
  };
  LOW: {
    level: 4;
    maxWaitTime: 5000; // ms
    retryAttempts: 0;
    // Analytics, reports
    operations: ['ANALYTICS_UPDATE', 'REPORT_GENERATION'];
  };
}
```

### 3. Queue Management

```mermaid
flowchart TD
    subgraph Queue Management
        Q1[Critical Queue]
        Q2[High Priority Queue]
        Q3[Medium Priority Queue]
        Q4[Low Priority Queue]
    end

    subgraph Transaction Processing
        T1[Transaction Manager]
        T2[Rate Limiter]
        T3[Client Pool]
    end

    subgraph Redis Master
        R1[Write Operations]
        R2[Transaction Log]
        R3[Monitoring]
    end

    Q1 --> T1
    Q2 --> T1
    Q3 --> T1
    Q4 --> T1

    T1 --> T2
    T2 --> T3
    T3 --> R1
```

### 4. Write Operation Control

```typescript
interface WriteOperationControl {
  // Transaction batching
  batchStrategy: {
    maxBatchSize: 100;
    maxWaitTime: 50; // ms
    priorityPreserving: true;
  };

  // Rate limiting
  writeRateLimit: {
    windowMs: 1000;
    maxWrites: 1000;
    overloadStrategy: 'QUEUE' | 'REJECT' | 'DOWNGRADE';
  };

  // Client pool management
  clientPool: {
    minSize: 5;
    maxSize: 20;
    idleTimeout: 30000; // ms
  };
}
```

### 5. Conflict Resolution

```typescript
interface ConflictResolution {
  // Lock management
  lockStrategy: {
    keyPrefix: 'lock:';
    timeout: 1000; // ms
    retryDelay: 100; // ms
  };

  // Deadlock prevention
  deadlockPrevention: {
    maxLockTime: 2000; // ms
    detectionInterval: 500; // ms
    resolution: 'FORCE_UNLOCK' | 'ROLLBACK';
  };

  // Version control
  versionControl: {
    enabled: true;
    strategy: 'OPTIMISTIC' | 'PESSIMISTIC';
    conflictResolution: 'LAST_WRITE_WINS' | 'MERGE';
  };
}
```

### 6. Monitoring and Recovery

```typescript
interface TransactionMonitoring {
  metrics: {
    queueLength: number;
    processingTime: number;
    conflictRate: number;
    rollbackRate: number;
  };

  alerts: {
    queueThreshold: 1000;
    latencyThreshold: 500; // ms
    errorRateThreshold: 0.1; // 10%
  };

  recovery: {
    autoRecover: boolean;
    maxRetries: 3;
    backoffStrategy: 'LINEAR' | 'EXPONENTIAL';
  };
}
```

### 7. Implementation Guidelines

```typescript
interface TransactionImplementation {
  // Pre-write checks
  preWrite: {
    validateData: boolean;
    checkLocks: boolean;
    verifyCapacity: boolean;
  };

  // Write execution
  execution: {
    useMulti: boolean;
    maxKeyCount: 10;
    timeout: 1000; // ms
  };

  // Post-write actions
  postWrite: {
    validateResult: boolean;
    updateMetrics: boolean;
    cleanupLocks: boolean;
  };
}
```

### 8. Best Practices

#### A. Transaction Isolation

- Use Redis MULTI/EXEC for atomic operations
- Implement key-based locking for critical sections
- Use version control for conflict detection

#### B. Priority Management

- Maintain separate queues for different priority levels
- Implement priority inheritance to prevent starvation
- Allow priority escalation for long-waiting transactions

#### C. Resource Management

- Use connection pooling to manage Redis clients
- Implement rate limiting per job type
- Monitor and adjust resource allocation dynamically

#### D. Error Handling

- Implement automatic retry with exponential backoff
- Provide fallback mechanisms for failed transactions
- Maintain transaction logs for recovery

#### E. Performance Optimization

- Batch similar operations when possible
- Use pipelining for non-transactional operations
- Implement read-through caching for frequently accessed data

### 9. Configuration Example

```typescript
const RedisTransactionConfig = {
  priority: {
    levels: ['CRITICAL', 'HIGH', 'MEDIUM', 'LOW'],
    escalation: {
      enabled: true,
      threshold: 5000, // ms
      maxLevel: 'HIGH',
    },
  },
  queues: {
    maxSize: 10000,
    processingRate: 1000, // ops/sec
    monitoringInterval: 1000, // ms
  },
  locks: {
    strategy: 'OPTIMISTIC',
    timeout: 1000,
    retryAttempts: 3,
  },
  monitoring: {
    enabled: true,
    metrics: ['latency', 'throughput', 'errors'],
    alertThresholds: {
      queueSize: 5000,
      latency: 500, // ms
      errorRate: 0.05, // 5%
    },
  },
  recovery: {
    autoRecover: true,
    backoff: {
      initial: 100,
      multiplier: 2,
      maxDelay: 2000,
    },
  },
} as const;
```

## Concurrency Strategy for External API Calls

### 1. Batch Processing with Worker Pools

```mermaid
sequenceDiagram
    participant Q as Job Queue
    participant P as Process Manager
    participant W as Worker Pool
    participant C as Rate Limiter
    participant A as FPL API
    participant R as Redis Cache

    Note over Q: Tournament Event Update
    Q->>P: Process 100 Events

    Note over P: Initialize Workers
    P->>W: Create Worker Pool (Size: 5)

    loop For each batch of 20 events
        P->>W: Assign Batch

        par Parallel Processing
            W->>C: Check Rate Limit
            C->>A: Request 1
            A-->>R: Cache Response 1

            W->>C: Check Rate Limit
            C->>A: Request 2
            A-->>R: Cache Response 2

            W->>C: Check Rate Limit
            C->>A: Request N
            A-->>R: Cache Response N
        end

        W->>P: Batch Complete
    end

    P->>Q: All Events Processed
```

### 2. Concurrency Configuration

```typescript
interface ConcurrencyConfig {
  externalApi: {
    // Worker pool configuration
    workerPool: {
      size: 5;                    // Number of concurrent workers
      queueSize: 100;            // Maximum queue size
      idleTimeout: 60000;        // Worker idle timeout (ms)
    };
    // Batch processing settings
    batchProcessing: {
      size: 20;                  // Events per batch
      timeout: 30000;            // Batch timeout (ms)
      retries: 3;                // Retry attempts per batch
    };
    // Rate limiting
    rateLimit: {
      windowMs: 60000;           // 1 minute window
      maxRequests: 100;          // Max requests per window
      workerQuota: 20;           // Requests per worker
    };
    // Circuit breaker
    circuitBreaker: {
      failureThreshold: 0.3;     // 30% failure rate
      resetTimeout: 30000;       // Reset after 30s
      halfOpenRequests: 3;       // Test requests in half-open state
    };
  };
  // Redis caching for responses
  caching: {
    enabled: true;
    ttl: 300;                    // 5 minutes cache
    strategy: 'write-through';    // Immediate cache update
  };
} as const;
```

### 3. Implementation Strategy

#### A. Worker Pool Management

```typescript
interface WorkerPoolStrategy {
  // Worker lifecycle
  initialization: {
    mode: 'EAGER' | 'LAZY';
    warmup: boolean; // Pre-warm workers
    scaling: {
      enabled: true;
      min: 3;
      max: 5;
      scaleUpThreshold: 0.8; // 80% utilization
      scaleDownThreshold: 0.2; // 20% utilization
    };
  };
  // Task distribution
  taskAllocation: {
    strategy: 'ROUND_ROBIN' | 'LEAST_BUSY';
    prioritization: true; // Enable task priority
    affinityEnabled: true; // Worker-task affinity
  };
  // Health management
  health: {
    checkInterval: 5000; // 5s health check
    maxErrors: 3; // Max errors before restart
    restartDelay: 1000; // Delay before restart
  };
}
```

#### B. Rate Limiting Strategy

```typescript
interface RateLimitStrategy {
  global: {
    enabled: true;
    rate: 100; // Requests per window
    window: 60000; // Window size in ms
  };
  perWorker: {
    enabled: true;
    rate: 20; // Requests per worker
    window: 60000; // Window size in ms
  };
  adaptive: {
    enabled: true;
    factors: {
      errorRate: 0.3; // Reduce rate by 30% on errors
      latency: 1000; // Target latency in ms
    };
    recovery: {
      interval: 30000; // Recovery check interval
      step: 0.1; // 10% rate increase per step
    };
  };
}
```

#### C. Error Handling and Recovery

```typescript
interface ErrorHandlingStrategy {
  retry: {
    enabled: true;
    maxAttempts: 3;
    backoff: {
      type: 'EXPONENTIAL';
      initialDelay: 1000;
      maxDelay: 10000;
    };
  };
  fallback: {
    enabled: true;
    strategies: ['CACHED_DATA', 'PARTIAL_UPDATE', 'SKIP_OPTIONAL'];
  };
  circuit: {
    enabled: true;
    thresholds: {
      failure: 0.3; // 30% error rate
      latency: 2000; // 2s latency threshold
    };
    states: {
      halfOpen: {
        duration: 30000; // 30s in half-open
        maxTests: 3; // Test requests
      };
    };
  };
}
```

### 4. Processing Flow Example

```typescript
interface ProcessingFlow {
  initialization: {
    // Pre-processing checks
    checks: ['RATE_LIMIT_STATUS', 'WORKER_HEALTH', 'CACHE_STATUS'];
    // Resource preparation
    preparation: {
      cacheWarming: boolean;
      workerPreparation: boolean;
      rateLimitReset: boolean;
    };
  };
  execution: {
    // Batch processing
    batching: {
      strategy: 'DYNAMIC' | 'FIXED';
      size: number;
      overlap: boolean;
    };
    // Monitoring
    monitoring: {
      metrics: ['latency', 'errors', 'throughput'];
      alerts: {
        errorSpike: number;
        latencyThreshold: number;
      };
    };
  };
  completion: {
    // Cleanup and reporting
    cleanup: {
      invalidateCache: boolean;
      resetWorkers: boolean;
    };
    reporting: {
      metrics: boolean;
      errors: boolean;
      performance: boolean;
    };
  };
}
```

This concurrency strategy provides:

1. Efficient parallel processing with controlled worker pools
2. Smart rate limiting to prevent API throttling
3. Robust error handling and recovery mechanisms
4. Cache integration for optimal performance
5. Monitoring and scaling capabilities

The worker pool handles the concurrent API calls while ensuring:

- Resource efficiency through worker reuse
- Rate limit compliance
- Error resilience
- Optimal throughput

Key benefits of this approach:

- Controlled parallelism with 5 workers handling 20 events each
- Adaptive rate limiting to prevent API throttling
- Robust error handling with circuit breaker pattern
- Efficient caching of API responses
- Comprehensive monitoring and scaling capabilities

## Manual Job Triggers

### 1. Overview

Manual job triggers allow administrators and operators to initiate specific jobs on-demand, outside of their scheduled execution times. This is particularly useful for:

- Force updating meta data
- Recalculating tournament standings
- Refreshing cached data
- Handling exceptional scenarios

### 2. Trigger Flow

```mermaid
sequenceDiagram
    participant Admin as Admin API
    participant TM as Trigger Manager
    participant BQ as BullMQ
    participant JE as Job Executor
    participant Redis as Redis

    Note over Admin: Manual Trigger Request

    Admin->>TM: Trigger Job Request
    TM->>TM: Validate Job Config

    alt Scheduled Job Running
        TM->>BQ: Check Job Status
        BQ-->>TM: Job Already Running
        TM-->>Admin: Reject (Already Running)
    else Job Can Run
        TM->>BQ: Create Priority Job
        BQ->>JE: Execute Job
        JE->>Redis: Process Updates
        JE-->>BQ: Job Complete
        BQ-->>TM: Execution Result
        TM-->>Admin: Success Response
    end
```

### 3. Job Categories

#### A. Manually Triggerable Meta Jobs

1. **Bootstrap Update**

   - Full system meta data refresh
   - Cannot run in parallel with scheduled updates
   - High priority execution
   - 5-minute lock duration

2. **Player Value Force Update**

   - Immediate player value refresh
   - Can run in parallel
   - Critical priority
   - 1-minute lock duration

3. **Event Data Refresh**
   - Current event data update
   - Cannot run in parallel
   - High priority
   - 2-minute lock duration

#### B. Tournament Processing Jobs

1. **Points Recalculation**

   - Tournament points refresh
   - Exclusive execution (no parallel)
   - High priority
   - 10-minute lock duration

2. **Standings Refresh**
   - Tournament standings update
   - Parallel execution allowed
   - Medium priority
   - 5-minute lock duration

### 4. Access Control

```mermaid
flowchart TD
    subgraph Access Control
        A1[Admin Request] --> V1[Role Validation]
        A2[Operator Request] --> V1
        V1 --> V2[Rate Limit Check]
        V2 --> V3[Job Lock Check]
    end

    subgraph Execution
        V3 --> E1[Create Job]
        E1 --> E2[Set Priority]
        E2 --> E3[Execute]
    end

    subgraph Monitoring
        E3 --> M1[Audit Log]
        E3 --> M2[Status Tracking]
        E3 --> M3[Resource Monitor]
    end
```

#### A. Role-Based Access

- ADMIN: Full access to all manual triggers
- OPERATOR: Limited access to specific jobs
- Audit logging for all manual triggers

#### B. Rate Limiting

- Maximum 10 triggers per hour
- Cooldown period between similar job triggers
- Priority override capabilities for admins

### 5. Status Management

```mermaid
stateDiagram-v2
    [*] --> Queued
    Queued --> Running
    Running --> Completed
    Running --> Failed
    Failed --> Queued: Retry
    Completed --> [*]

    state Running {
        [*] --> Initializing
        Initializing --> Processing
        Processing --> Finalizing
        Finalizing --> [*]
    }
```

#### A. Status Tracking

- Current status (queued, running, completed, failed)
- Progress percentage
- Estimated completion time
- Error details if failed

#### B. Progress Monitoring

- Step-by-step progress updates
- Resource usage metrics
- Performance statistics
- Error logging

### 6. Integration with Scheduled Jobs

```mermaid
flowchart LR
    subgraph Scheduled Jobs
        S1[Daily Jobs]
        S2[Match Day Jobs]
        S3[Tournament Jobs]
    end

    subgraph Manual Triggers
        M1[Force Update]
        M2[Recalculation]
        M3[Refresh]
    end

    subgraph Job Queue
        Q1[High Priority Queue]
        Q2[Normal Queue]
    end

    M1 & M2 & M3 --> Q1
    S1 & S2 & S3 --> Q2
    Q1 --> E[Execution]
    Q2 --> E
```

#### A. Priority Management

- Manual triggers get higher priority
- Can preempt scheduled jobs
- Resource allocation preference

#### B. Conflict Resolution

- Lock management for parallel execution
- Job dependencies preservation
- Data consistency checks

### 7. Best Practices

#### A. When to Use Manual Triggers

- Data inconsistency resolution
- Emergency updates
- Testing and validation
- Special event handling

#### B. Execution Guidelines

- Validate data before triggering
- Monitor resource impact
- Maintain audit trail
- Handle errors gracefully

#### C. Operational Considerations

- Communication with team members
- Impact assessment
- Rollback planning
- Performance monitoring

## Job Monitoring and Alerting System

### 1. Monitoring Architecture

```mermaid
flowchart TD
    subgraph Job System
        J1[Job Execution]
        J2[Job Events]
        J3[Job Metrics]
    end

    subgraph Monitoring Service
        M1[Event Collector]
        M2[Metrics Aggregator]
        M3[Alert Manager]
    end

    subgraph Storage
        S1[Time Series DB]
        S2[Event Log]
        S3[Alert History]
    end

    subgraph Alert Channels
        A1[Telegram]
        A2[Email]
        A3[Dashboard]
    end

    J1 --> J2
    J2 --> M1
    J1 --> J3
    J3 --> M2

    M1 --> S2
    M2 --> S1
    M3 --> S3

    M1 --> M3
    M2 --> M3

    M3 --> A1
    M3 --> A2
    M3 --> A3
```

### 2. Job Event Tracking

```mermaid
sequenceDiagram
    participant Job
    participant Events
    participant Monitor
    participant Alert
    participant Telegram

    Note over Job: Job Lifecycle Events

    Job->>Events: Job Started
    Events->>Monitor: Record Start Time

    alt Long Running Job
        Job->>Events: Progress Update
        Events->>Monitor: Check Duration
        Monitor->>Alert: Duration Threshold Exceeded
        Alert->>Telegram: Send Alert
    end

    alt Job Failed
        Job->>Events: Error Event
        Events->>Monitor: Process Error
        Monitor->>Alert: Generate Alert
        Alert->>Telegram: Send Error Alert
    end

    Job->>Events: Job Completed
    Events->>Monitor: Record Completion
    Monitor->>Alert: Update Status
```

### 3. Metrics Collection

#### A. Job Performance Metrics

```typescript
interface JobMetrics {
  execution: {
    startTime: Date;
    endTime: Date;
    duration: number;
    status: 'success' | 'failed' | 'running';
    retryCount: number;
  };
  resources: {
    memoryUsage: number;
    cpuUsage: number;
    redisOperations: number;
    apiCalls: number;
  };
  data: {
    recordsProcessed: number;
    batchesCompleted: number;
    errorCount: number;
    warningCount: number;
  };
}
```

#### B. System Health Metrics

```mermaid
flowchart LR
    subgraph Resource Metrics
        R1[CPU Usage]
        R2[Memory Usage]
        R3[Redis Connections]
        R4[API Rate Limits]
    end

    subgraph Performance Metrics
        P1[Job Queue Length]
        P2[Processing Time]
        P3[Error Rate]
        P4[Success Rate]
    end

    subgraph Business Metrics
        B1[Data Freshness]
        B2[Processing Lag]
        B3[Update Frequency]
        B4[Data Quality]
    end
```

### 4. Alert Configuration

#### A. Alert Levels

```typescript
interface AlertConfig {
  critical: {
    conditions: {
      jobFailure: boolean;
      executionTime: number; // ms
      errorRate: number;
      resourceExhaustion: boolean;
    };
    notification: {
      channels: ['telegram', 'email'];
      immediate: true;
      retryInterval: 300; // 5 minutes
    };
  };
  warning: {
    conditions: {
      longRunning: number; // ms
      highResourceUsage: number;
      dataQualityIssues: boolean;
    };
    notification: {
      channels: ['telegram'];
      immediate: false;
      batchInterval: 3600; // 1 hour
    };
  };
  info: {
    conditions: {
      jobStart: boolean;
      jobCompletion: boolean;
      milestones: boolean;
    };
    notification: {
      channels: ['dashboard'];
      logOnly: true;
    };
  };
}
```

### 5. Telegram Integration

```mermaid
sequenceDiagram
    participant Job as Job System
    participant Alert as Alert Manager
    participant Format as Message Formatter
    participant Telegram as Telegram API
    participant Retry as Retry Handler

    Job->>Alert: Alert Event
    Alert->>Format: Format Message

    Format->>Format: Apply Template
    Format->>Format: Add Context

    Format->>Telegram: Send Message

    alt API Error
        Telegram-->>Retry: Failed
        Retry->>Format: Retry Send
        Format->>Telegram: Retry Message
    end

    Telegram-->>Alert: Confirmation
    Alert->>Job: Alert Sent
```

#### A. Message Templates

```typescript
interface AlertTemplate {
  jobFailure: {
    title: 'Job Failure Alert';
    content: `
🔴 Job Failed: {jobName}
Time: {timestamp}
Duration: {duration}
Error: {errorMessage}
Stack: {errorStack}
Retry Count: {retryCount}
`;
  };
  longRunning: {
    title: 'Long Running Job Alert';
    content: `
⚠️ Long Running Job: {jobName}
Started: {startTime}
Current Duration: {duration}
Status: {status}
Progress: {progress}%
`;
  };
  resourceWarning: {
    title: 'Resource Warning';
    content: `
⚠️ Resource Warning
Job: {jobName}
Resource: {resourceType}
Usage: {currentUsage}
Threshold: {threshold}
`;
  };
  jobSuccess: {
    title: 'Job Completed';
    content: `
✅ Job Completed: {jobName}
Duration: {duration}
Records Processed: {recordCount}
Status: Success
`;
  };
}
```

### 6. Monitoring Dashboard

```mermaid
flowchart TD
    subgraph Real-time Monitoring
        RT1[Active Jobs]
        RT2[Queue Status]
        RT3[Resource Usage]
        RT4[Error Rate]
    end

    subgraph Historical Analysis
        H1[Job History]
        H2[Performance Trends]
        H3[Error Patterns]
        H4[Resource Trends]
    end

    subgraph Alert Management
        A1[Active Alerts]
        A2[Alert History]
        A3[Alert Configuration]
        A4[Channel Status]
    end
```

### 7. Implementation Strategy

#### A. Event Collection

- Use BullMQ events for job lifecycle
- Implement custom event emitters for detailed tracking
- Store events in time-series database
- Maintain event correlation

#### B. Metric Processing

- Collect metrics at regular intervals
- Aggregate data for trending analysis
- Calculate moving averages
- Set dynamic thresholds

#### C. Alert Handling

- Implement alert debouncing
- Support alert acknowledgment
- Maintain alert escalation rules
- Track alert resolution

### 8. Best Practices

#### A. Monitoring Guidelines

- Set appropriate thresholds based on historical data
- Implement gradual alert escalation
- Maintain alert context and correlation
- Regular review of alert patterns

#### B. Alert Management

- Define clear severity levels
- Implement alert aggregation
- Maintain on-call schedules
- Document response procedures

#### C. Performance Optimization

- Regular metric cleanup
- Efficient data aggregation
- Optimize alert processing
- Monitor monitoring system impact

Would you like me to:

1. Add more details about specific monitoring metrics?
2. Elaborate on the alert handling mechanisms?
3. Add more examples of Telegram alert templates?
4. Include additional dashboard components?
