---
name: java-spring-boot-structure
description: >-
  Project structure and package layout for Java Spring Boot microservices.
  Use when creating a new Java class, package, or service; when asked where
  to put a file; when reviewing or generating any Java/Kotlin Spring Boot code.
  Covers layered architecture (controller, service abstraction/concrete/strategy,
  dao, mapper, model, client, queue, scheduler, aspect, util), Spring AI integration
  (advisor, client, prompt, tool packages), MapStruct-only mapping, strict
  DTO/entity separation, strategy pattern conventions, and Claude Code AI file
  placement (CLAUDE.md, .claude/agents/, skills/).
---

# Java Spring Boot — Project Structure

Root package pattern: `<com>.<org>.<domain>.<service>`
Replace placeholder with actual namespace before generating code.

## Package Layout

```
<root-package>
├── Application.java
├── annotation/
│   ├── Log.java
│   └── LogIgnore.java
├── aspect/
│   ├── LoggingAspect.java
│   └── LogIgnoreIntrospector.java
├── ai/
│   ├── advisor/         # Spring AI Advisor implementations
│   ├── client/          # ChatClient / EmbeddingClient beans
│   ├── prompt/          # PromptTemplate definitions
│   └── tool/            # @Tool-annotated methods
├── client/
│   ├── SampleClient.java
│   ├── decoder/
│   └── interceptor/
├── config/
├── controller/
├── dao/
│   ├── entity/          # JPA entities
│   ├── projection/      # Lightweight projection DTOs
│   └── repository/      # Spring Data repositories
├── exception/
│   ├── ExceptionHandler.java
│   ├── ExceptionResponse.java
│   ├── ExceptionMessages.java
│   └── SampleException.java
├── mapper/
│   ├── factory/
│   └── mapstruct/       # MapStruct interfaces only
├── model/
│   ├── client/          # External client DTOs grouped by domain
│   │   └── <domain>/
│   ├── constants/
│   ├── criteria/
│   ├── enums/
│   ├── request/
│   └── response/
├── queue/
│   ├── kafka/
│   └── rabbitmq/
├── scheduler/
├── service/
│   ├── abstraction/     # Interfaces only
│   ├── concrete/        # Implementations (*Handler suffix)
│   └── strategy/
│       ├── abstraction/
│       ├── concrete/    # *Handler suffix
│       └── factory/
└── util/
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

| Artifact | Name | Package |
|---|---|---|
| Service interface | `XxxService` | `service.abstraction` |
| Service impl | `XxxServiceHandler` | `service.concrete` |
| Strategy interface | `XxxStrategy` | `service.strategy.abstraction` |
| Strategy impl | `XxxConcreteStrategyHandler` | `service.strategy.concrete` |
| Repository | `XxxRepository` | `dao.repository` |
| Entity | `XxxEntity` | `dao.entity` |
| Mapper | `XxxMapper` | `mapper.mapstruct` |
| Request DTO | `XxxRequest` | `model.request` |
| Response DTO | `XxxResponse` | `model.response` |
| Client DTOs | grouped by domain | `model.client.<domain>` |
| AI advisor | `XxxAdvisor` | `ai.advisor` |
| AI tool | `XxxTool` | `ai.tool` |
| Prompt template | `XxxPromptTemplate` | `ai.prompt` |

## Rules

1. `service.abstraction` — interfaces only, never implementations
2. `controller` — delegates to service, zero business logic
3. `dao.entity` — no DTOs; entity and DTO layers strictly separate
4. External client DTOs → `model.client.<domain>/`, never in `model.request` or `model.response`
5. Entity↔DTO conversion → MapStruct only; no manual mapping in services
6. Constants → `model.constants`, never hardcoded inline
7. `ChatClient` beans → configured in `ai.client`, never instantiated ad hoc
8. Prompt strings → `ai.prompt` as `PromptTemplate`, never inline in service/controller
9. `@Tool` methods → `ai.tool` only, never mixed into service or util
10. `CLAUDE.md`, `.claude/agents/`, `skills/` → project root, never inside `src/`