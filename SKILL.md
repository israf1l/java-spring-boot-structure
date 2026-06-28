---
name: java-spring-boot-structure
description: >-
  Project structure and package layout for Java Spring Boot microservices using
  domain/feature packaging with internal layering conventions. Use when creating
  a new Java class, package, or service; when asked where to put a file; when
  reviewing or generating any Java/Kotlin Spring Boot code. Covers domain-first
  organization where each domain is self-contained (api, service, persistence,
  client, mapper, model, queue, scheduler, ai), shared cross-cutting packages
  (annotation, aspect, config, exception, util), Spring AI integration, MapStruct-only
  mapping, strict DTO/entity separation, service abstraction/concrete/strategy
  conventions, and Claude Code AI file placement.
---

# Java Spring Boot — Project Structure

Root package pattern: `<com>.<org>.<domain>.<service>`
Replace placeholder with actual namespace before generating code.

## Core Principle: Package by Domain

Each domain is **fully self-contained**. All layers for a feature live together.
Never reach across domain boundaries — use events (Kafka) or client interfaces instead.

`shared/` is the only exception — for code that genuinely has no domain owner.

## Full Package Layout

```
<root-package>
├── Application.java
│
├── shared/                         # Cross-cutting, no domain ownership
│   ├── annotation/
│   │   ├── Log.java
│   │   └── LogIgnore.java
│   ├── aspect/
│   │   ├── LoggingAspect.java
│   │   └── LogIgnoreIntrospector.java
│   ├── config/
│   ├── exception/
│   │   ├── ExceptionHandler.java
│   │   ├── ExceptionResponse.java
│   │   └── ExceptionMessages.java
│   └── util/
│
└── <domain>/                       # e.g. order/, payment/, loyalty/
    ├── api/                        # Inbound boundary — controllers + DTOs
    │   ├── SampleController.java
    │   └── dto/
    │       ├── SampleRequest.java
    │       └── SampleResponse.java
    ├── service/
    │   ├── abstraction/            # Interfaces only
    │   │   └── SampleService.java
    │   ├── concrete/               # Implementations (*Handler suffix)
    │   │   └── SampleServiceHandler.java
    │   └── strategy/
    │       ├── abstraction/
    │       │   └── SampleStrategy.java
    │       ├── concrete/           # *Handler suffix
    │       │   └── SampleConcreteStrategyHandler.java
    │       └── factory/
    │           └── SampleStrategyFactory.java
    ├── persistence/                # Replaces dao/ — scoped to this domain
    │   ├── entity/
    │   │   └── SampleEntity.java
    │   ├── projection/
    │   │   └── SampleProjection.java
    │   └── repository/
    │       └── SampleRepository.java
    ├── client/                     # Outbound integrations owned by this domain
    │   ├── SampleClient.java
    │   ├── decoder/
    │   │   └── SampleDecoder.java
    │   └── interceptor/
    │       └── SampleInterceptor.java
    ├── mapper/
    │   ├── factory/
    │   │   └── SampleMapperFactory.java
    │   └── mapstruct/
    │       └── SampleMapper.java
    ├── model/
    │   ├── enums/
    │   ├── constants/
    │   └── criteria/
    ├── queue/
    │   ├── kafka/
    │   │   ├── SampleProducer.java
    │   │   └── SampleConsumer.java
    │   └── rabbitmq/
    │       ├── SampleProducer.java
    │       └── SampleConsumer.java
    ├── scheduler/
    │   └── SampleScheduler.java
    └── ai/                         # Spring AI — scoped to this domain
        ├── advisor/                # Advisor implementations
        ├── client/                 # ChatClient / EmbeddingClient beans
        ├── prompt/                 # PromptTemplate definitions
        └── tool/                  # @Tool-annotated methods
```

## AI Files (project root, outside src/)

```
<project-root>/
├── CLAUDE.md
├── .claude/
│   ├── agents/
│   │   ├── java-reviewer.md
│   │   ├── sql-writer.md
│   │   └── test-writer.md
│   └── settings.json
└── skills/
    └── java-structure/
        └── SKILL.md
```

## Naming Conventions

| Artifact | Name | Location |
|---|---|---|
| Service interface | `XxxService` | `<domain>/service/abstraction` |
| Service impl | `XxxServiceHandler` | `<domain>/service/concrete` |
| Strategy interface | `XxxStrategy` | `<domain>/service/strategy/abstraction` |
| Strategy impl | `XxxConcreteStrategyHandler` | `<domain>/service/strategy/concrete` |
| Repository | `XxxRepository` | `<domain>/persistence/repository` |
| Entity | `XxxEntity` | `<domain>/persistence/entity` |
| Mapper | `XxxMapper` | `<domain>/mapper/mapstruct` |
| Request DTO | `XxxRequest` | `<domain>/api/dto` |
| Response DTO | `XxxResponse` | `<domain>/api/dto` |
| External client DTOs | grouped by source domain | `<domain>/client` |
| AI advisor | `XxxAdvisor` | `<domain>/ai/advisor` |
| AI tool | `XxxTool` | `<domain>/ai/tool` |
| Prompt template | `XxxPromptTemplate` | `<domain>/ai/prompt` |

## Rules

1. **Domain first** — every class belongs to a domain package, not a layer package
2. **Self-contained domains** — never import from another domain's internal packages; use events or client interfaces
3. `service/abstraction` — interfaces only, never implementations
4. `api/` — controllers and DTOs only, zero business logic
5. `persistence/entity` — no DTOs; entity and DTO layers strictly separate
6. Entity↔DTO conversion → MapStruct (`mapper/mapstruct`) only; no manual mapping in services
7. Constants → `model/constants`, never hardcoded inline
8. `shared/` — only for genuinely cross-cutting code with no domain owner
9. `ChatClient` beans → configured in `ai/client`, never instantiated ad hoc in services
10. Prompt strings → `ai/prompt` as `PromptTemplate`, never inline in service/controller
11. `@Tool` methods → `ai/tool` only, never mixed into service or util
12. `CLAUDE.md`, `.claude/agents/`, `skills/` → project root, never inside `src/`