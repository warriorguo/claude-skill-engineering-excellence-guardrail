# Engineering Excellence Guardrail

A Claude Code skill that provides comprehensive engineering checklists and workflows for building production-ready software.

## Introduction

This skill helps developers and teams ensure their services, APIs, and libraries meet production standards by providing structured guidance on:

- **Observability** - Metrics, logging, tracing, alerting, and dashboards
- **Reliability** - SLOs, rate limiting, timeouts, degradation strategies, and rollback plans
- **API Documentation** - Schema definitions, error codes, examples, and versioning
- **Testing** - Coverage requirements, test strategies, and CI configuration
- **Containerization** - Dockerfile, docker-compose, and operational requirements

## How to Use

### Installation

Add the `engineering-excellence-guardrail.md` file to your Claude Code skills directory.

### Invocation

Trigger the skill using the `/guardrail` command:

```
/guardrail [project-type] [language] [dependencies] [delivery-target]
```

**Parameters:**
- `project-type`: `service` | `job` | `library`
- `language`: `go` | `python` | `typescript` | `java` | `rust` | etc.
- `dependencies`: comma-separated list (e.g., `postgres,redis,kafka`)
- `delivery-target`: brief description of what you're building

### Examples

```bash
# New authentication service
/guardrail service go "postgres,redis" "user authentication API with OAuth2"

# Background job processor
/guardrail job python "rabbitmq,postgres" "order fulfillment worker"

# Shared library
/guardrail library typescript "" "date formatting utilities"
```

### Auto-Activation

The skill automatically activates when your task contains keywords like:
> deploy, service, API, endpoint, cron, queue, database, migration, alert, metrics, SLO, monitoring, stability, rollback, production, release, launch

## Output

The skill generates a structured output covering:

1. System Boundary Analysis
2. Critical Path Identification
3. Test Plan
4. Packaging & Runtime (Dockerfile, docker-compose)
5. Observability Plan (metrics, logs, traces, alerts)
6. API Documentation
7. Prioritized Checklist (P0/P1/P2)

## License

MIT License - see [LICENSE](LICENSE) for details.
