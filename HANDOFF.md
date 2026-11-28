# i18n phase B handoff

Logical project `bolt-i18n-string-reviewer`. This inner repository is the product source. The private wrapper is `C:\Users\Roy Harden\OneDrive\PJ-OD\Bolt.New\i18n-string-reviewer`. Chat exports belong there, not in this repository.

Service work `i18n-phase-b-001` depends on accepted activation `i18n-activation-001` at `1c4e3954b212396c5c4818a6f72a76fdf4998491`. That acceptance is the local activation slice only. Builder `paired-grok-20261106-gdl49-08`. Reviewer `paired-grok-20261106-grv09-08`. Integrator acceptance of this phase B commit is separate.

The carried behavior check is `npm test`. The activation checks also include `npm ci`, `npm run typecheck`, `npm run lint`, and `npm run build`. Lint still warns in `src/ui/LiveReviewPanel.tsx` on `react-hooks/exhaustive-deps` for `operation.current`. The Vite chunk-size notice remains.

Not in this slice: push, eval, held-out, live or paid model calls, Deno deploy, Supabase, browser gold, a dev server, and `bolt-content-strategy-agent`. No hook is installed in this public tree. Exact-session autosave is the `AGENTS.md` boot policy, with `--format both` and the wrapper destination above.
