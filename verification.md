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

## Known gaps

- No new runtime screenshot of the "Requested model" subtask row: the baseline display of the duplicated prefix is already captured in issue #30836 (screenshots attached there). The visible-string change is covered by the unit assertions on `current()` and candidate keys.
