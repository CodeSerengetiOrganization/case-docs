# Tech debt — Hardcoded database credentials in `application.properties`

**Type:** Tech debt (open)  
**Project:** CASE — Scored EOL cause list  
**Date:** 2026-12-18  
**Logged by:** Jonathan · Elon  
**Status:** Open — **not** a merge blocker for E3  
**File:** `case/services/case-api/src/main/resources/application.properties` (lines 4–6)

## Debt

`application.properties` hardcodes local Compose database credentials:

- `spring.datasource.url=jdbc:mysql://localhost:3306/case`
- `spring.datasource.username=case-user`
- `spring.datasource.password=case`

A committed password is a bad habit even for local Docker Compose. A developer or deployment script can carry those defaults into a shared or plant environment by mistake.

## Pay by

**Trigger:** Before `case-api` runs on any shared, staging, or plant host.

1. Remove hardcoded database credentials from `application.properties`.
2. Read `spring.datasource.url`, `spring.datasource.username`, and `spring.datasource.password` from environment variables (or move local-only defaults into `application-local.properties` under a local profile).
3. Keep production and staging credentials outside git (environment variables or secret store).
4. Never reuse `case-user` or `case` on any non-local database.

## Close when

- `application.properties` contains no hardcoded database username or password.
- Local Compose startup and integration tests still run with documented local configuration.

## Not this debt

- E3 (`06-the-api-ranks-a-spike-end-to-end.md`) — this PR does not touch `application.properties`.
- `RankControllerIT` — already uses Testcontainers ephemeral defaults with no app credentials.
