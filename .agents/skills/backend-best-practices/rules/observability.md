# Rule: Observability Guidelines

Logging, metrics, and tracing conventions, correlation IDs, redaction rules, and SLO signals for application
observability.

## When to Apply

- When implementing logging
- When adding metrics
- When implementing distributed tracing
- When debugging production issues
- When defining SLOs

## Logging

### Log Levels

- **DEBUG**: Detailed debugging information (disabled in production)
- **INFO**: General operational information
- **WARN**: Potential issues that don't affect functionality
- **ERROR**: Errors that affect functionality
- **FATAL**: Critical errors that cause application failure

### Log Structure

```json
{
  "timestamp": "2024-01-01T00:00:00Z",
  "level": "INFO",
  "message": "User logged in",
  "correlationId": "abc123",
  "userId": "123",
  "service": "auth-service",
  "version": "1.0.0"
}
```

### Redaction Rules

- Redact sensitive information:
  - Credit card numbers
  - Social Security numbers
  - Email addresses
  - Phone numbers
  - Passwords

### Correlation IDs

- Generate unique correlation ID for each request
- Pass correlation ID through all service calls
- Include correlation ID in all logs and traces

## Metrics

### Key Metrics

- **Request Rate**: Number of requests per second
- **Latency**: Response time distribution
- **Error Rate**: Percentage of failed requests
- **Throughput**: Data transfer rate
- **Resource Utilization**: CPU, memory, disk, network usage

### Metric Structure

```
service:auth:request_rate:1min
service:auth:latency:p95
service:auth:error_rate:5min
```

### Instrumentation

- Use Prometheus for metrics collection
- Use Grafana for visualization
- Implement health checks and readiness probes

## Tracing

### Distributed Tracing

- Use OpenTelemetry for distributed tracing
- Trace requests through all services
- Include spans for database calls, API requests, and external calls

### Span Structure

```json
{
  "traceId": "abc123",
  "spanId": "def456",
  "parentSpanId": "ghi789",
  "name": "getUser",
  "service": "auth-service",
  "startTime": "2024-01-01T00:00:00Z",
  "endTime": "2024-01-01T00:00:00.1Z",
  "attributes": {
    "userId": "123"
  }
}
```

## SLO Signals

### Service-Level Objectives

- **Availability**: Percentage of time service is available
- **Latency**: Response time for 95th percentile of requests
- **Error Rate**: Maximum percentage of failed requests
- **Throughput**: Minimum requests per second

### SLO Example

```
Service: Auth Service
Availability: 99.9% (monthly)
Latency: p95 ≤ 200ms (monthly)
Error Rate: ≤ 0.1% (daily)
Throughput: ≥ 1000 requests/sec (peak)
```

## Output Format

When reviewing observability code, check for proper logging levels, redaction, correlation IDs, metrics, and tracing.
Identify gaps in observability coverage.
