# JARVIS 2.0 — Implementation Roadmap

## Phase 1 — Baseline hardening

- [x] Disable first-contact Telegram auto-pairing.
- [ ] Move API keys and bot tokens from SharedPreferences to Android Keystore-backed storage; migrate safely.
- [ ] Scope cleartext networking to explicitly configured local endpoints.
- [ ] Audit manifest permissions and remove unused privileges.
- [ ] Add strict action schemas and parameter validation before automation.
- [ ] Add confirmation gates for high-impact actions.

## Phase 2 — Architecture

- [ ] Separate UI, application orchestration, domain logic, platform adapters, and persistence.
- [ ] Introduce typed interfaces for model providers, memory, tools, and device capabilities.
- [ ] Centralize errors, cancellation, timeouts, and structured logging.

## Phase 3 — Intelligence

- [ ] Add a model router with provider capability metadata and fallback policy.
- [ ] Separate conversational memory from task/skill memory and make both inspectable/deletable.
- [ ] Add a planner that emits typed proposals; keep execution behind policy validation.

## Phase 4 — Reliability and delivery

- [ ] Add focused unit tests for policy, parsing, persistence, and recovery.
- [ ] Add CI for format, analyze, tests, and Android build.
- [ ] Produce signed APKs only through a documented, secret-safe release workflow.

## Working rules

- Keep changes small and reviewable; do not rewrite working subsystems without evidence.
- Never commit credentials, signing keys, local machine configuration, or generated build output.
- AI-generated plans are proposals, not authorization to execute device actions.
