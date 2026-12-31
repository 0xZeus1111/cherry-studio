# Verification report — pi-durable subagent model key dedup

PR: fix(pi-durable): drop duplicated provider prefix in subagent model keys
Base: CherryHQ/cherry-studio main @ 4c5e349e2ea973898d8ff6994e3c50eaf187a02c
Head: 1964d57c520e60793cc1782cc1e6bf83f1d8435d
Environment: macOS, Node v26.15.1, repo-pinned pnpm dependencies. All checks are headless; no live provider or packaged desktop was used.

## Claim 1 — new canonical key is the gateway id; legacy saved keys still bind

**Checked:** `src/main/ai/runtime/piDurable/piBehaviorHost.test.ts` (updated + one new case).
**Command:** `pnpm exec vitest run src/main/ai/runtime/piDurable/piBehaviorHost.test.ts src/main/ai/runtime/piDurable/piSubagentModelMatch.test.ts`
**Observed:** 2 files / 34 tests passed (run 2026-12-31).

Key assertions in the new case `resolves a legacy provider-repeated key from a saved ledger to the canonical gateway key`:

- `configureChild({ modelKey: "router/router:sonnet" })` (the pre-change persisted spelling) resolves the model and binds successfully.
- `host.models.current(child.id)` then reports `parentModelKey` and `defaultChildModelKey` as `router:sonnet`, so a child spawned from the restored thread does not inherit the duplicated prefix.

Existing lookup cases now pin the canonical form: copied gateway id `router:sonnet` and provider-qualified display names resolve to key `router:sonnet`; `find('')` enumerates `router:sonnet`, `anthropic:sonnet`, `router:text` across providers sharing a raw model id.

## Claim 2 — unchanged lookup aliases keep working

**Checked:** `piSubagentModelMatch.test.ts` ran in the same command above; matcher code is untouched. Gateway ids and `provider / model` retry hints (accepted by #30956) remain exact aliases because `find()` still passes `gatewayId` and `${providerId} / ${rawId}` into the matcher.

## Claim 3 — consumers of the key are format-agnostic

**Checked:** `DurableBackend.retired.test.ts`, `DurableBackend.subagentPrompt.test.ts`.
**Command:** `pnpm exec vitest run src/main/ai/runtime/piDurable/DurableBackend.retired.test.ts src/main/ai/runtime/piDurable/DurableBackend.subagentPrompt.test.ts`
**Observed:** 2 files / 23 tests passed.

Code audit: the behavior package stores `modelKey` as an opaque string (`entryCodec.ts` checks `typeof === 'string'` only); no code parses `/` or `:` in the key. The key is used solely as a map key in the host (`models`, `bindings`, `threads`) and echoed in `Unknown subagent model: <key>` as passed by the caller.

## Claim 4 — static gates on changed files

- `pnpm typecheck:node` → exit 0, no diagnostics.
- `pnpm exec oxlint src/main/ai/runtime/piDurable/{piBehaviorHost.ts,piBehaviorHost.test.ts,DurableBackend.ts}` → exit 0.
- `pnpm exec oxfmt --write` on the same files → no changes required after formatting.
- `pnpm change:scope --base 4c5e349e...` → committed paths are exactly the three files above.

## Claim 5 — runtime before/after on a live desktop instance (same scenario, same profile)

**Setup:** development Electron instances (`pnpm debug`) over one isolated `CS_DEV_PROFILE_ROOT`, driven by Playwright over CDP. A loopback OpenAI-compatible mock provider (two models: `mock-main`, `mock-child`, function-call enabled) answers the first request with a `subagent` tool call naming `mock-child`; the agent runs `pi-durable` with `bypassPermissions`. The same scenario ran on base `4c5e349e` (session "Capture Session b5") and on head `1964d57c` (session "Capture Session c3").

**Observed — spawn works on both revisions:** the mock request timeline shows `mock-main -> mock-child -> mock-main (tool result)` on each revision, and the subtask row renders identically ("greeting task / Requested model: mock-child / Completed"). Screenshot: `subagent-row-before.png` (byte-identical captures on both revisions; the row echoes the argument the model passed, so it is a regression check, not the differentiator).

**Observed — persisted canonical key differs, which is the point of the fix.** Reading the Pi Durable ledger SQLite (`entries` table, record kind `cherry.subagent-origin`):

- base `4c5e349e` (before): `modelKey = "mock31307b567698/mock31307b567698:mock-child"` — provider id repeated, the exact string class reported in #30836 and #26050.
- head `1964d57c` (after): `modelKey = "mock31307c369220:mock-child"` — the gateway id, no repetition.

The duplicated-prefix UI symptom originally reported (a model passing the key it learned from error echoes) is captured in issue #30836's own screenshots; with this change the echoed canonical key is the clean gateway id.
