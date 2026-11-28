# i18n String Reviewer

Review locale JSON, inspect deterministic and optional model findings, decide what to accept, and download only explicitly approved fixes that pass a structure-preserving gate. Original files stay local and are never overwritten.

## Construction status

**Locally tested; backend and evaluation unverified.** M1–M6 deterministic checks, synthetic corpus, review UI, gated exports, live integration, reviewer contracts and evaluation source are in place. Optional tier-B and experimental measurement cuts are documented in [LIMITATIONS.md](docs/LIMITATIONS.md).

Dependencies are locked in `package-lock.json`. On 2026-11-28 `npm test` passed 536 tests across 61 files and `npm run build` (typecheck + Vite) passed. No database, provider call or evaluation has run; see [deferred validation](docs/DEFERRED-VALIDATION.md) for the remaining checks.

## Try it

```sh
npm ci
npm run dev
npm run demo
npm run eval
```

The intended default is mock mode, with synthetic fixtures and no API keys or network. A successful install/build alone does not verify the backend.

## Data and architecture

- `src/core/l10nchecks`: strict UTF-8 JSON import, segment-array paths, locale/dialect checks, metadata validation and seventeen deterministic rules.
- `src/core/maskgate`, `cited`, `context`, `rulings`, `export`, `review`: masked review, evidence validation, structural fix gate, fingerprint-bound decisions and download-only patches (statically reviewed construction).
- `fixtures`: agent-authored MIT TaskBoard translations and planted semantic labels. Seed selection and the frozen source-key split are disclosed in `fixtures/manifest.json`; this partition was selected before model/rule outputs existed, rather than drawn blindly.
- `src/core/review/{heuristic,jev,cascade}.ts`: local baseline and experimental screening contracts; Jev/cascade are disabled by default with unmeasured provisional configuration. Synthetic probability examples test composition only.
- `src/core/providers`, `src/core/callledger` and `supabase/`: provider transports, atomic SQL accounting, persistent Node eval journal and authenticated preview/review function source. See [BOLT-HANDOFF.md](BOLT-HANDOFF.md); none has been deployed or exercised.
- `src/core/evalkit` and `scripts/eval.ts`: isolated seeded mutations, scoring/Wilson intervals, computed reports, named failures, raw-proposal invariants, budgeted live context comparison and a fixed held-out run-once lock. No evaluation has run; see [EVALUATION.md](docs/EVALUATION.md).
- The backend design stores only paid-call accounting. Locale text and rulings are not persisted server-side. Provider credentials belong in server/eval environment variables, never frontend variables.

JSON only; PO and other formats, translation generation, visual overflow/RTL layout verification and translation memory are outside the MVP. Files in one comparison must use a common confirmed dialect and distinct target filenames; rename same-named target files before importing. Known parser/tokenizer approximations are described in the core README and deferred validation.

## Results and cost

**Pending — no evaluation has run.** There are no measured quality, invariant, latency or cost results. Mock replay demonstrates intended fixture/gate behavior only after it is actually executed; it cannot measure model accuracy. Live context-off/on and experimental Jev/cascade comparisons remain unmeasured.

What the table proves: structural recall shows the rules fire on known mutation shapes, not that they cover real-world files; the semantic table is on agent-written translations by a possibly related model family, so absolute recall is not comparable to human-labelled data. The `android-l10n` slice (open question 3) is the mitigation.

## Development

Commands: `npm run typecheck`, `npm run typecheck:node`, `npm run lint`, `npm test`, `npm run build`. `node scripts/syntax-check.mjs <directory>` is syntax-only and does not execute application/test modules.

Coding agents authored the source and fixtures. Independent subagents reviewed construction statically; backend and evaluation validation is deferred. See [VENDORED.md](VENDORED.md) for prior-art concepts; no third-party source was copied. MIT — [LICENSE](LICENSE).
