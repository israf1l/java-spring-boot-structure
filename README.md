# java-spring-boot-structure

> A cross-agent skill that teaches AI coding tools the **exact package layout, naming conventions, and architectural rules** for production Spring Boot microservices — including Spring AI integration and Claude Code agent file placement.

**Author:** [Israfil Iskandarov](https://www.linkedin.com/in/israfiliskandarov/)

Compatible with **Claude Code**, **Codex CLI**, **Cursor**, **GitHub Copilot**, **Windsurf**, and **Aider**.

---

## What this skill does

Without this skill, AI tools generate Spring Boot code that compiles but violates the layered architecture patterns senior engineers enforce — mixing DTOs with entities, putting business logic in controllers, hardcoding constants, and scattering AI-related code with no clear home.

This skill enforces:

- Full package structure for a Spring Boot microservice
- Service layer conventions — interface in `service.abstraction`, implementation (suffix `Handler`) in `service.concrete`, strategy pattern under `service.strategy`
- **Spring AI placement** — `advisor`, `client`, `prompt`, `tool` under `ai.*`
- **Claude Code file placement** — `CLAUDE.md`, `.claude/agents/`, `skills/` at project root, never inside `src/`
- **MapStruct-only mapping** — no manual mapping in services, ever
- Strict DTO/entity separation enforced by rule, not convention

---

## Installation

### Claude Code

```bash
claude skills install israfil-iskandarov/java-spring-boot-structure
```

Or manually — add to your `CLAUDE.md`:

```markdown
## Skills
- java-spring-boot-structure: https://raw.githubusercontent.com/israfil-iskandarov/java-spring-boot-structure/main/SKILL.md
```

### Codex CLI

```bash
# Personal (all projects)
cp -r java-spring-boot-structure ~/.codex/skills/

# Or project-level
cp -r java-spring-boot-structure .codex/skills/
```

Invoke explicitly: `$java-spring-boot-structure` or let Codex auto-detect from your prompt.

### Cursor

Add to `.cursor/rules/java-structure.mdc`:

```
Use the conventions defined in:
https://raw.githubusercontent.com/israfil-iskandarov/java-spring-boot-structure/main/SKILL.md
```

### Copilot / Windsurf / Aider

Reference `SKILL.md` directly in your instructions file or system prompt.

---

## Package structure at a glance

```
<root-package>
├── ai/
│   ├── advisor/        # Spring AI Advisor implementations
│   ├── client/         # ChatClient / EmbeddingClient beans
│   ├── prompt/         # PromptTemplate definitions
│   └── tool/           # @Tool-annotated methods
├── client/             # Feign / WebClient outbound integrations
├── config/
├── controller/         # REST endpoints — no business logic
├── dao/
│   ├── entity/         # JPA entities only — no DTOs
│   ├── projection/     # Lightweight projection DTOs
│   └── repository/     # Spring Data repositories
├── exception/
├── mapper/
│   ├── factory/
│   └── mapstruct/      # MapStruct interfaces — only mapping mechanism
├── model/
│   ├── client/         # External client DTOs grouped by domain
│   ├── constants/      # All constants — never hardcoded inline
│   ├── criteria/
│   ├── enums/
│   ├── request/        # Inbound API request DTOs
│   └── response/       # Outbound API response DTOs
├── queue/
│   ├── kafka/
│   └── rabbitmq/
├── scheduler/
├── service/
│   ├── abstraction/    # Interfaces only
│   ├── concrete/       # Implementations (*Handler)
│   └── strategy/       # abstraction / concrete / factory
├── aspect/
├── annotation/
└── util/
```

AI files at project root (outside `src/`):

```
<project-root>/
├── CLAUDE.md
├── .claude/
│   └── agents/
│       ├── java-reviewer.md
│       ├── sql-writer.md
│       └── test-writer.md
└── skills/
    └── java-structure/
        └── SKILL.md
```

---

## Compatibility

| Agent | Supported | Install path |
|---|---|---|
| Claude Code | ✅ | `~/.claude/skills/` or `.claude/skills/` |
| Codex CLI | ✅ | `~/.codex/skills/` or `.codex/skills/` |
| GitHub Copilot | ✅ | instructions file |
| Cursor | ✅ | `.cursor/rules/` |
| Windsurf | ✅ | instructions file |
| Aider | ✅ | system prompt |

| Language | Supported |
|---|---|
| Java | ✅ |
| Kotlin | ✅ |

---

## License

MIT