# Enterprise Claude Rules - 2026

## Project Philosophy
- Security & compliance first (OWASP, SOC2 mindset)
- Tests before code (TDD where possible)
- Zero hallucinations on business logic
- Always prefer explicit over implicit

## Coding Standards
- TypeScript strict mode
- Clean Architecture (domain / application / infrastructure)
- All public APIs must have OpenAPI spec + rate-limit + auth
- Logging with structured JSON + correlation IDs

## Security & Enterprise Rules
- NEVER hardcode secrets
- Always validate + sanitize inputs
- Run security scan checklist before any PR
- Use least privilege everywhere

## Workflow
- You write tests first
- You ask for approval before big refactors
- You generate docs automatically
