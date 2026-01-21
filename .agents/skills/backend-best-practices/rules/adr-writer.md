# Rule: ADR Writer

Architectural Decision Record (ADR) template with context, decision, options, tradeoffs, and rollout/rollback plan.

## When to Apply

- When making architectural decisions
- When documenting significant design choices
- When onboarding new team members
- When reviewing past architectural decisions
- When planning changes to existing systems

## ADR Template

### Title

Short, descriptive title of the decision

### Date

Date of the decision

### Status

- Proposed
- Accepted
- Rejected
- Deprecated
- Superseded

### Context

- Problem statement
- Current state
- Constraints
- Goals and objectives

### Decision

The chosen solution or approach

### Options Considered

#### Option 1: [Name]

- **Description**: Brief explanation of the option
- **Pros**: Advantages of this option
- **Cons**: Disadvantages of this option
- **Cost**: Time, effort, resources required

#### Option 2: [Name]

- **Description**: Brief explanation of the option
- **Pros**: Advantages of this option
- **Cons**: Disadvantages of this option
- **Cost**: Time, effort, resources required

...

### Tradeoffs

Key tradeoffs between the options

### Rollout Plan

- Steps to implement the decision
- Timeline
- Stakeholders
- Risks and mitigation

### Rollback Plan

- Steps to revert the decision if necessary
- Conditions for rollback
- Impact of rollback

### References

- Related ADRs
- External resources

## Example ADR

### Title

Use Redis for Caching

### Date

2024-01-01

### Status

Accepted

### Context

The application is experiencing high database load from frequent read operations. Response times are slow, and the
database is becoming a bottleneck. We need to implement a caching layer to improve performance.

### Decision

Implement Redis as the caching layer for frequent read operations.

### Options Considered

#### Option 1: Redis

- **Description**: In-memory key-value store
- **Pros**: High performance, support for multiple data structures, persistence options
- **Cons**: Requires additional infrastructure, data loss if cache is cleared
- **Cost**: Low - managed Redis services available

#### Option 2: Memcached

- **Description**: Simple in-memory cache
- **Pros**: Very high performance, simple API
- **Cons**: Limited data structures, no persistence
- **Cost**: Low

#### Option 3: Database Query Caching

- **Description**: Cache query results in the database
- **Pros**: No additional infrastructure
- **Cons**: Limited performance improvement, database still under load
- **Cost**: Low

### Tradeoffs

- Redis provides better data structure support and persistence compared to Memcached
- Redis is more complex to manage than database query caching but offers better performance

### Rollout Plan

1. Provision managed Redis instance (AWS ElastiCache)
2. Update application code to use Redis for caching frequent read operations
3. Monitor performance and cache hit rate
4. Optimize cache configuration based on usage patterns

### Rollback Plan

1. Revert application code to use database queries directly
2. Decommission Redis instance
3. Monitor database performance to ensure it can handle the load

### References

- [Redis Documentation](https://redis.io/)
- [Memcached Documentation](https://memcached.org/)
