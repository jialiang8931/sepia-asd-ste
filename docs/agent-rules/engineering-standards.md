---
trigger: model_decision
description: "Load for coding, architecture, repo layout, build, test, Docker sandbox, Terraform, cloud deploy, or Git branch/commit tasks."
---

# Global Engineering, Docker Sandbox & Git Standards

## Architecture: FP + Imperative Shell + SOLID
- **Functional Core**: pure business rules, deterministic results for identical inputs, immutable data, explicit inputs/outputs; no direct file, DB, HTTP, cloud, or env-var IO. Pass time, randomness, and IDs explicitly from the shell. Express business decisions via explicit results or errors.
- **Imperative Shell**: parse and validate external inputs, load config and external data, invoke core, execute side effects, and handle lifecycle, error mapping, cleanup, timeouts, retries, and idempotency; never mask failures with catch-all handlers.
- **Dependency & SOLID**: strictly `shell -> core` (core never depends on shell). Apply SOLID (SRP, OCP, LSP, ISP, DIP) idiomatically per language without speculative abstractions or wrapper bloat. Keep business rules out of scripts, Dockerfiles, and Terraform.

## Clean Root & Directory Layout
- Default root files: `AGENTS.md`, `README.md`, `.gitignore` (add repo-level metadata such as `LICENSE` or `.gitattributes` only when needed).
- Place language configs and lockfiles inside `services/<service>/` (or `tools/`), Docker files and dedicated ignore files in `infra/docker/`, Terraform files in `infra/terraform/`, and single-purpose scripts in `scripts/`.
- If a tool or existing repo requires a root config file, explain the constraint and alternatives and obtain explicit approval first. Create directories only when actually needed; never scaffold empty folders.

## Fully Dockerized Sandbox Development
- Run all development, compilation, testing, linting, scanning, and tooling inside Docker containers.
- Assume only Docker, AWS CLI, Git, and built-in OS shell commands on the host; never install Python, Node, Go, Java, Terraform, package managers, test runners, or scanners on the host without explicit approval.
- Pin tool and dependency versions. Use least privilege (non-root when feasible, read-only source mounts, short-lived scratch). Never disable TLS verification or copy credentials, real env files, customer data, or logs into build context or images.
- Release Docker and Docker Compose resources immediately after development, build, test, or validation finishes (use ephemeral runs such as `--rm`, tear down stacks with `docker compose down -v --remove-orphans`, and remove temporary containers, networks, volumes, and dangling/task-specific images) to avoid occupying storage and runtime resources—unless the user explicitly requests a long-running service.

## Cloud Deployment: Terraform in Docker
- Manage cloud infrastructure declaratively with Terraform executed exclusively inside Docker containers (never install Terraform on the host); pin Terraform and provider versions.
- Separate `plan` and `apply` entrypoints; validation or `plan` never authorizes `apply`. Confirm target environment, account, profile, region, role, and change scope before applying.
- Mount `~/.aws` read-only only when required and approved; never read, echo, or copy credentials, and never commit state, plan files, or secrets to Git.

## Git Branching & Commit Rules
- Three primary branches: `master`, `release`, `develop`.
- Keep all daily development on `develop`. Branch new work from `develop` as `<type>/<purpose>` (e.g., `develop` -> `feat/<new-feature>`, `fix/<issue>`, `docs/<topic>`, `refactor/<area>`, `test/<scope>`, `chore/<task>`). After development and verification pass, merge back into `develop` once approved.
- Switch to or merge into `master` or `release` only when explicitly authorized for a release or merge.
- If `develop` is missing, check remote `develop` first; otherwise ask or confirm base branch before creating it. Never force push, rewrite history, or move/delete existing tags without explicit approval.
- Commit format: `<type>(<file>): <中文描述>`. Choose `<type>` accurately from `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `perf`, `style` (never default everything to `chore`). Use the primary filename (or relative path if ambiguous) and a concrete Traditional Chinese description.
- One cohesive purpose per commit; inspect the actual diff before committing; never include unrelated edits or secrets. Without commit authorization, suggest messages only.

## Scope, Automation & Conflict Handling
- Keep all writes and artifacts inside `./` (current project directory); anything outside `./` is read-only unless explicitly approved.
- Never add or enable CI/CD workflows, runners, webhooks, schedules, or Git hooks without explicit approval.
- If an existing project's `AGENTS.md`, contracts, or layout conflict with these defaults, report the conflict and wait for user direction instead of silently refactoring the project.
