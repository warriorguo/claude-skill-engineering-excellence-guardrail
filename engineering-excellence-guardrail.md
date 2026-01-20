# Engineering Excellence Guardrail

## Skill Metadata

- **Name**: Engineering Excellence Guardrail
- **Trigger**: `/guardrail`
- **Version**: 1.0.0

---

## Applicable Scenarios

This guardrail applies when working on:

- New or refactored services (HTTP/gRPC/Worker/Cron Jobs)
- APIs or externally-facing SDKs
- New dependencies, storage systems, queues, or caches
- Performance optimization, stability improvements, migrations, or refactoring
- **Anything destined to run in production**

---

## Trigger Conditions

Activate this guardrail when the task contains any of these keywords:

> deploy, service, API, endpoint, cron, queue, database, migration, alert, metrics, SLO, monitoring, stability, rollback, production, release, launch

Or when the task involves writing: **Technical Design / PRD / Design Doc / Implementation Plan**

---

## Workflow

### Step 1: Clarify System Boundary

Output the following structure:

```markdown
## System Boundary

- **What is this**: [service / job / library]
- **Upstream (callers)**: [list all callers]
- **Downstream (dependencies)**: [DB, cache, MQ, third-party services]
- **Primary failure modes**: [timeout, rate limiting, data corruption, dependency failures]
```

### Step 2: Identify Critical Paths

Answer:

- Which endpoint/flow is most critical?
- Which scenarios have P0 user impact?
- Which can tolerate eventual consistency?

### Step 3: Generate Engineering Deliverables

Produce complete checklists for sections A, B, C below.

### Step 4: Output Executable TODO

Generate a checklist suitable for Jira/Notion, prioritized by P0/P1/P2.

---

## Core Deliverables

### A. Observability (Required)

#### 1. Key Metrics (Golden Signals)

| Signal | Metrics |
|--------|---------|
| **Latency** | P50, P95, P99 response times |
| **Traffic** | QPS/RPS, concurrency, throughput |
| **Errors** | 5xx rate, business error codes, timeouts, dependency failures |
| **Saturation** | CPU/Mem/GC, thread pool/connection pool utilization, queue backlog, DB connections |

#### 2. Logging Standards

- **Format**: Structured JSON
- **Required fields**: `trace_id`, `span_id`, `request_id`, `user_id` (if applicable), `error_code`, `latency_ms`, `resource_name`
- **Error logs**: Must include context + key parameters (with PII redaction)

#### 3. Distributed Tracing

- Entry span + critical dependency call spans
- Slow request sampling strategy
- Full sampling for exceptions/errors

#### 4. Alerting

Design alerts around SLO/user impact, not raw resource metrics like "CPU 80%".

Each alert must include:
- Trigger condition and threshold
- Severity level (P0/P1/P2)
- Owner (team or individual)
- Runbook link
- Auto-mitigation actions (if applicable)

#### 5. Dashboards

| Dashboard | Contents |
|-----------|----------|
| **Main Dashboard** | Traffic / Errors / Latency / Saturation + Dependency health + Top N slow endpoints |
| **Troubleshooting Dashboard** | Breakdown by error code, dependency, region/tenant, version |

---

### B. Reliability (Required)

#### 1. SLO / SLI Definition (minimum one)

Examples:
- `Availability >= 99.9%` (measured by successful request ratio)
- `P95 latency < 200ms` (for critical APIs)

#### 2. Capacity & Degradation Strategy

| Strategy | Implementation |
|----------|----------------|
| **Rate Limiting** | Entry-point limiting, per-tenant/per-user limiting |
| **Timeout & Retry** | Retry budget with exponential backoff, prevent cascading failures |
| **Degradation** | Return cached/default values, partial functionality when dependencies fail |
| **Protection** | Circuit breaker, bulkhead isolation (thread pool/connection pool separation) |

#### 3. Release & Rollback

- **Version tracking**: Build ID / Git SHA in every deployment
- **Canary strategy**: Percentage-based rollout (if applicable)
- **Rollback conditions**: Define specific metric thresholds that trigger automatic or manual rollback

---

### C. API Documentation (Required if API exists)

#### Minimum Deliverables

| Item | Description |
|------|-------------|
| **Schema** | OpenAPI 3.0 / Protobuf definition |
| **Interface Docs** | Purpose, authentication, idempotency, rate limiting, pagination, error codes, example request/response |
| **Change Policy** | Versioning strategy, backward compatibility, deprecation process |
| **Examples** | curl commands / code snippets (Go/Python/JS - pick primary language) |

---

## Deliverable Templates

### 1. Metrics Template

```yaml
# Request metrics
api_requests_total{route, method, status_code}
api_request_duration_seconds_bucket{route, method}  # histogram

# Dependency metrics
dependency_requests_total{dependency, method, status}
dependency_request_duration_seconds_bucket{dependency}
dependency_errors_total{dependency, error_type}

# Resource metrics
queue_depth{queue_name}
queue_oldest_message_age_seconds{queue_name}
db_pool_connections_in_use{pool_name}
db_pool_connections_idle{pool_name}
thread_pool_active_threads{pool_name}
thread_pool_queue_size{pool_name}

# Business metrics (customize per domain)
business_orders_total{status, payment_method}
business_processing_duration_seconds_bucket{operation}
business_cache_hits_total{cache_name}
business_cache_misses_total{cache_name}
```

### 2. Alert Template

```yaml
groups:
  - name: service_alerts
    rules:
      - alert: HighErrorRate
        expr: |
          sum(rate(api_requests_total{status_code=~"5.."}[5m]))
          / sum(rate(api_requests_total[5m])) > 0.01
        for: 5m
        labels:
          severity: P1
        annotations:
          summary: "Error rate exceeds 1%"
          runbook: "https://wiki.example.com/runbooks/high-error-rate"
          owner: "platform-team"

      - alert: HighLatency
        expr: |
          histogram_quantile(0.95,
            sum(rate(api_request_duration_seconds_bucket{route="critical_api"}[5m])) by (le)
          ) > 0.2
        for: 10m
        labels:
          severity: P1
        annotations:
          summary: "P95 latency exceeds 200ms for critical API"
          runbook: "https://wiki.example.com/runbooks/high-latency"

      - alert: DependencyErrors
        expr: |
          sum(rate(dependency_errors_total[5m])) by (dependency)
          / sum(rate(dependency_requests_total[5m])) by (dependency) > 0.02
        for: 5m
        labels:
          severity: P1
        annotations:
          summary: "Dependency error rate exceeds 2%"

      - alert: QueueBacklogGrowing
        expr: |
          increase(queue_depth[15m]) > 0
          and queue_depth > 1000
        for: 15m
        labels:
          severity: P2
        annotations:
          summary: "Queue backlog continuously growing"
```

### 3. Runbook Template

```markdown
# [Alert Name] Runbook

## Alert Description
- **Alert**: [Alert name and condition]
- **Severity**: P1/P2
- **Owner**: [Team name]

## Impact Assessment
- **Affected users/features**: [Description]
- **Blast radius**: [Percentage of users, specific regions, etc.]

## Quick Diagnosis

### Dashboards to Check
1. [Main service dashboard](link)
2. [Dependency health dashboard](link)
3. [Error breakdown dashboard](link)

### Key Queries
```promql
# Check error distribution
sum by (error_code) (rate(api_requests_total{status_code=~"5.."}[5m]))

# Check dependency health
sum by (dependency) (rate(dependency_errors_total[5m]))
```

## Mitigation Steps (Stop the Bleeding)

### Immediate Actions
- [ ] **Rate limit**: Enable emergency rate limiting via [config/feature flag]
- [ ] **Degrade**: Disable non-critical features via [feature flag]
- [ ] **Rollback**: Revert to previous version: `kubectl rollout undo deployment/[name]`
- [ ] **Traffic shift**: Route traffic away from affected region/instance

### Escalation
- If not resolved in 15 minutes, escalate to [on-call lead]
- Page [dependent team] if dependency is the root cause

## Root Cause Investigation

### Logs to Check
```bash
# Recent errors
kubectl logs -l app=[service] --since=30m | grep ERROR

# Specific trace
grep "trace_id=[id]" /var/log/[service]/*.log
```

### Common Causes
1. **Deployment issue**: Check recent deployments, compare metrics before/after
2. **Dependency failure**: Check downstream service health
3. **Capacity exhaustion**: Check resource utilization, connection pools
4. **Bad input**: Check for unusual request patterns

## Post-Incident Actions
- [ ] Add missing monitoring/alerts
- [ ] Add missing tests for failure scenario
- [ ] Update capacity planning
- [ ] Schedule post-mortem meeting
- [ ] Update this runbook with learnings
```

### 4. API Documentation Template

```markdown
# [API Name] API Reference

## Overview
Brief description of what this API does and its primary use cases.

## Base URL
```
Production: https://api.example.com/v1
Staging: https://api-staging.example.com/v1
```

## Authentication

### Method
Bearer token authentication via OAuth 2.0

### Headers
```
Authorization: Bearer <access_token>
Content-Type: application/json
```

### Token Acquisition
See [Authentication Guide](link) for obtaining tokens.

## Rate Limiting

| Tier | Limit | Burst |
|------|-------|-------|
| Default | 100 req/s | 200 |
| Premium | 1000 req/s | 2000 |

Rate limit headers included in response:
- `X-RateLimit-Limit`: Maximum requests per window
- `X-RateLimit-Remaining`: Remaining requests in current window
- `X-RateLimit-Reset`: Unix timestamp when window resets

## Idempotency

For POST/PUT requests, include idempotency key:
```
X-Idempotency-Key: <unique-request-id>
```

Keys are valid for 24 hours. Duplicate requests within this window return cached response.

## Pagination

List endpoints support cursor-based pagination:

| Parameter | Description |
|-----------|-------------|
| `limit` | Items per page (default: 20, max: 100) |
| `cursor` | Opaque cursor from previous response |

Response includes:
```json
{
  "data": [...],
  "pagination": {
    "next_cursor": "abc123",
    "has_more": true
  }
}
```

## Error Codes

### HTTP Status Codes
| Code | Description |
|------|-------------|
| 200 | Success |
| 201 | Created |
| 400 | Bad Request - Invalid parameters |
| 401 | Unauthorized - Invalid or missing token |
| 403 | Forbidden - Insufficient permissions |
| 404 | Not Found - Resource doesn't exist |
| 409 | Conflict - Resource already exists |
| 429 | Too Many Requests - Rate limited |
| 500 | Internal Server Error |
| 503 | Service Unavailable |

### Business Error Codes
| Code | Description | Resolution |
|------|-------------|------------|
| `INVALID_INPUT` | Request validation failed | Check request parameters |
| `RESOURCE_NOT_FOUND` | Requested resource doesn't exist | Verify resource ID |
| `DUPLICATE_RESOURCE` | Resource already exists | Use existing resource or different identifier |
| `QUOTA_EXCEEDED` | Account quota exceeded | Upgrade plan or request increase |

### Error Response Format
```json
{
  "error": {
    "code": "INVALID_INPUT",
    "message": "Human-readable error description",
    "details": [
      {
        "field": "email",
        "reason": "Invalid email format"
      }
    ],
    "request_id": "req_abc123"
  }
}
```

## Endpoints

### Create Resource

```
POST /resources
```

#### Request Body
```json
{
  "name": "string (required, 1-255 chars)",
  "description": "string (optional, max 1000 chars)",
  "config": {
    "enabled": "boolean (default: true)",
    "ttl_seconds": "integer (default: 3600)"
  }
}
```

#### Response
```json
{
  "id": "res_abc123",
  "name": "My Resource",
  "description": "Description here",
  "config": {
    "enabled": true,
    "ttl_seconds": 3600
  },
  "created_at": "2024-01-15T10:30:00Z",
  "updated_at": "2024-01-15T10:30:00Z"
}
```

#### Example

```bash
curl -X POST https://api.example.com/v1/resources \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -H "X-Idempotency-Key: $(uuidgen)" \
  -d '{
    "name": "My Resource",
    "description": "Example resource"
  }'
```

## Versioning

API version is included in the URL path (`/v1/`, `/v2/`).

### Deprecation Policy
- Deprecated endpoints are announced 6 months before removal
- Deprecated endpoints return `Deprecation` header with sunset date
- See [Changelog](link) for version history

## SDKs

Official SDKs available:
- [Go SDK](link)
- [Python SDK](link)
- [JavaScript/TypeScript SDK](link)
```

---

## Layered Deliverables

### L0: Universal (All Engineering Projects)

#### Unit Testing

| Requirement | Target |
|-------------|--------|
| **Coverage** | >= 90% line coverage, >= 85% branch coverage |
| **Scope** | All new/modified logic must have corresponding tests |
| **Focus** | Core paths AND failure paths (timeout, retry, invalid input, edge cases) |

**Exemptions** (must be explicitly configured in coverage tool):
- Generated code (protobuf, mocks, etc.)
- Simple DTOs/POJOs with no logic
- Pure glue/boilerplate code

#### Test Strategy Documentation

Document for each component:
- Pure functions: directly unit testable
- External dependencies (DB/network/file): mock / fake / testcontainer strategy
- Integration points: contract tests or integration test approach

#### Static Analysis

| Check | Tool Examples |
|-------|---------------|
| **Linting** | ESLint, golangci-lint, pylint, rustfmt |
| **Formatting** | Prettier, gofmt, black |
| **Type checking** | TypeScript, mypy, go vet |

**CI must include**: lint + unit test + coverage gate (fail if below threshold)

#### Documentation

| Document | Required Sections |
|----------|-------------------|
| **README** | How to run, test, build, deploy locally |
| **CHANGELOG** | Breaking changes, migration steps (if applicable) |

---

### L1: If Contains API (Including Libraries with Public Interfaces)

- API schema documentation (OpenAPI 3.0 / Protobuf / GraphQL SDL)
- Error codes with descriptions and resolution steps
- Idempotency semantics and keys
- Rate limiting policies and headers
- Pagination approach
- Example requests and responses (success + common failures)
- Versioning strategy and deprecation policy

---

### L2: If Service or Long-Running Process (Required)

#### Containerization

| Requirement | Details |
|-------------|---------|
| **Dockerfile** | Required for all services |
| **Local dev** | docker-compose with service + dependencies (DB/Redis/Queue as optional profiles) |
| **Image standards** | Multi-stage build, minimal runtime (distroless/alpine), non-root user, HEALTHCHECK instruction |

#### Operational Requirements

| Aspect | Implementation |
|--------|----------------|
| **Configuration** | Environment variables + config file with clear precedence |
| **Health checks** | `/health/live` (liveness) + `/health/ready` (readiness) endpoints |
| **Graceful shutdown** | Handle SIGTERM: stop accepting requests -> drain in-flight -> flush buffers -> exit |
| **Resource limits** | Document recommended CPU/memory requests and limits |

#### Observability (Full Stack)

- All metrics from Section A
- Structured logging with required fields
- Distributed tracing integration
- Dashboards (main + troubleshooting)
- Alerts with runbooks
- At least one defined SLO

---

## Coverage Guidelines (Avoiding Vanity Metrics)

The goal is **risk reduction**, not hitting arbitrary numbers.

### Principles

1. **Core business logic must have branch coverage** - especially conditional paths, error handling, retry logic
2. **Test behavior, not implementation** - tests should verify outcomes, not internal details
3. **Failure paths are as important as happy paths** - timeouts, invalid input, dependency failures

### Coverage Gates

```yaml
coverage:
  overall:
    line: ">= 90%"
    branch: ">= 85%"
  changed_files:  # Stricter for new code
    line: ">= 95%"
    branch: ">= 90%"

  exclude:
    - "**/*_gen.go"
    - "**/*.pb.go"
    - "**/mocks/**"
    - "**/testdata/**"
```

---

## P0 Gate Checklist (PR Template / CI Pipeline)

### P0: Must Have (Blocks Merge/Deploy)

- [ ] Unit tests cover core paths AND failure paths
- [ ] Coverage meets thresholds: overall >= 90% line, changed files >= 95% line
- [ ] CI pipeline includes: lint + type check + unit test + coverage gate
- [ ] README complete: run/test/build instructions present and working
- [ ] If service: Dockerfile provided and builds successfully
- [ ] If service: docker-compose provided for local development
- [ ] If API: Interface documentation with error codes and examples
- [ ] Monitoring: metrics defined + log fields specified + alerts configured + runbook linked

### P1: Recommended (Can Defer with Tech Debt Ticket)

- [ ] Contract tests / integration tests (when depending on DB/MQ/external services)
- [ ] Performance baseline established (latency percentiles under expected load)
- [ ] Canary deployment and rollback strategy documented
- [ ] Dependency degradation / circuit breaker / rate limiting implemented
- [ ] Load testing results for capacity planning

---

## Output Format

When this skill is activated, produce the following sections:

```markdown
## 1. System Boundary Analysis

### Service Definition
- **Type**: [service / job / library]
- **Purpose**: [one-line description]

### Dependencies
| Direction | Component | Protocol | Failure Mode |
|-----------|-----------|----------|--------------|
| Upstream | [caller] | [HTTP/gRPC] | [N/A] |
| Downstream | [DB/cache/service] | [protocol] | [timeout/error] |

### Failure Modes
- [List primary ways this system can fail]

---

## 2. Critical Path Identification

### P0 Paths (User-Facing, High Impact)
1. [Path description] - [Why critical]

### P1 Paths (Important but Degradable)
1. [Path description] - [Degradation strategy]

### Eventual Consistency Acceptable
1. [Path description] - [Consistency requirements]

---

## 3. Test Plan

### Unit Test Scope
| Component | Strategy | Coverage Target |
|-----------|----------|-----------------|
| [component] | [direct/mock/fake] | [%] |

### Mock Strategy
- [What to mock and how]

### Key Test Cases
- [ ] [Happy path scenario]
- [ ] [Error handling scenario]
- [ ] [Edge case scenario]

### CI Configuration
```yaml
[Coverage gate configuration]
```

---

## 4. Packaging & Runtime

### Dockerfile
```dockerfile
[Dockerfile content or structure]
```

### Docker Compose
```yaml
[docker-compose.yml structure]
```

### Local Development
```bash
# One-command startup
[command]
```

---

## 5. Observability Plan

### Metrics
```yaml
[Metrics list with labels]
```

### Log Fields
| Field | Type | Description |
|-------|------|-------------|
| [field] | [type] | [purpose] |

### Tracing
- Entry points: [list]
- Key spans: [list]
- Sampling: [strategy]

### Alerts
| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| [name] | [condition] | [P1/P2] | [link] |

### Dashboards
1. **Main Dashboard**: [contents]
2. **Troubleshooting Dashboard**: [contents]

### Runbook
[Link or embedded runbook]

---

## 6. API Documentation

### Endpoints
| Method | Path | Description |
|--------|------|-------------|
| [method] | [path] | [description] |

### Authentication
[Auth method and headers]

### Error Codes
| Code | Description | Resolution |
|------|-------------|------------|
| [code] | [desc] | [action] |

### Examples
[Request/response examples]

---

## 7. Checklist

### P0 (Must Complete Before Merge/Deploy)
- [ ] [Item]
- [ ] [Item]

### P1 (Recommended, Track as Tech Debt if Deferred)
- [ ] [Item]
- [ ] [Item]
```

---

## Usage

Invoke this skill with:

```
/eeg [project-type] [language] [dependencies] [delivery-target]
```

**Parameters:**
- `project-type`: service | job | library
- `language`: go | python | typescript | java | rust | etc.
- `dependencies`: comma-separated list (e.g., "postgres,redis,kafka")
- `delivery-target`: brief description of what you're building

**Examples:**

```bash
# New authentication service
/eeg service go "postgres,redis" "user authentication API with OAuth2"

# Background job processor
/eeg job python "rabbitmq,postgres" "order fulfillment worker"

# Shared library
/eeg library typescript "" "date formatting utilities"
```
