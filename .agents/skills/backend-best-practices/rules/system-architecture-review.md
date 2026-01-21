# Rule: System Architecture Review

System design checks for scaling, failure modes, data ownership, queues/caches, and SLOs. Provides a structured review
checklist.

## When to Apply

- When designing new systems
- When reviewing existing architecture
- When planning scalability improvements
- When addressing reliability issues
- When defining SLOs and SLAs

## Review Checklist

### Scalability

- [ ] Horizontal vs. vertical scaling strategy
- [ ] Load balancing approach
- [ ] Auto-scaling policies
- [ ] Database sharding/partitioning
- [ ] CDN and edge caching

### Failure Modes

- [ ] Redundancy and failover mechanisms
- [ ] Circuit breaker pattern
- [ ] Retry and backoff strategies
- [ ] Disaster recovery plan
- [ ] Backup and restore procedures

### Data Ownership

- [ ] Clear data ownership boundaries
- [ ] Data consistency guarantees (strong/weak/eventual)
- [ ] Change data capture (CDC)
- [ ] Data retention and archiving policies
- [ ] Data pipeline reliability

### Queues & Caches

- [ ] Queue system selection (Kafka, RabbitMQ, SQS)
- [ ] Cache layer (Redis, Memcached)
- [ ] Cache invalidation strategy
- [ ] Message processing guarantees (at-least-once, at-most-once, exactly-once)
- [ ] Dead letter queues

### SLOs & SLIs

- [ ] Service-level objectives (availability, latency, error rate, throughput)
- [ ] Service-level indicators (how SLOs are measured)
- [ ] Error budgets
- [ ] Alerting thresholds
- [ ] Incident response procedures

### Security

- [ ] Authentication and authorization
- [ ] Network security (firewalls, VPNs, TLS)
- [ ] Data encryption (at rest, in transit)
- [ ] Vulnerability management
- [ ] Compliance requirements (GDPR, HIPAA)

### Monitoring & Observability

- [ ] Logging strategy
- [ ] Metrics collection and visualization
- [ ] Distributed tracing
- [ ] Health checks and readiness probes
- [ ] Audit logging

## Output Format

### System Architecture Review Report

#### Scalability Assessment

Current approach and recommendations for scaling.

#### Failure Mode Analysis

Identified failure points and mitigation strategies.

#### Data Ownership & Consistency

Data ownership boundaries and consistency guarantees.

#### Queues & Caches

Queue and cache implementations and improvement recommendations.

#### SLO/SLI Definition

Current SLOs, SLIs, error budgets, and alerting thresholds.

#### Security & Compliance

Security measures and compliance status.

#### Monitoring & Observability

Observability coverage and improvement recommendations.

#### Overall Assessment

Risk level and recommendations for improvement.

## Example

### System Architecture Review Report

#### Scalability Assessment

- Current: Vertical scaling of API servers
- Recommendation: Implement horizontal scaling with Kubernetes and auto-scaling

#### Failure Mode Analysis

- Point of failure: Single database instance
- Mitigation: Add read replicas and failover mechanism

#### Data Ownership & Consistency

- Data ownership: Clear boundaries between services
- Consistency: Eventual consistency via Kafka events

#### Queues & Caches

- Queue: Kafka for event streaming
- Cache: Redis for frequent data
- Recommendation: Implement cache invalidation strategy

#### SLO/SLI Definition

- Availability: 99.9% monthly
- Latency: p95 ≤ 200ms monthly
- Alerting: Pagerduty alerts for 5xx errors > 0.5%

#### Security & Compliance

- Auth: JWT tokens with MFA
- Encryption: TLS 1.3 in transit, AES-256 at rest
- Compliance: HIPAA compliant

#### Monitoring & Observability

- Logging: ELK stack
- Metrics: Prometheus + Grafana
- Tracing: OpenTelemetry
- Health Checks: Kubernetes readiness/liveness probes

#### Overall Assessment

Low to medium risk. Implement horizontal scaling and database failover.
