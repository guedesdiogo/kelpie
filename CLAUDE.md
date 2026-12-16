# Kelpie: instructions for coding agents

## Language

Everything in this repository is written in English: code, comments, commit messages, docs, ADRs, issues, pull requests and labels.

## Design rules

- **Pluggable connectors.** Every external service (Postgres provider, Jev access path, model provider, channel, tool source) sits behind an interface and a config value. Ship one adapter first; adding another must be one new adapter plus configuration, with the provider's specific strengths still usable. Don't build extra adapters until they are asked for.
- **Extra cost is opt-in.** A feature that generates cost beyond the Workers Paid plan ships turned off. It turns on only at the user's explicit request and with their approval. For example, no agent can code by default, not even on the Cloudflare Sandbox (owner, 2026-10-12). A feature that bills only once a free tier runs out, such as R2's 10 GB or Browser Run's 10 hours a month, stays on, guarded by the cost alert at 90% of the tier (#269).
- **The interface follows the design system.** New and redesigned pages, components and animations take their values from `docs/design-system.md` (ADR-0043).
- **What the design system doesn't define starts from award-winning work.**
  - This covers a new component, screen, state or interaction. Before designing it, research how award-winning UX and UI work solves it; the awards and the steps are in `docs/design-system.md` §8.
  - Look at how they move in interactions and how usable they are. Never settle for a library's default look.
  - Post the findings on the issue as adopt, adapt or avoid, with links. Add the result to the design system in the same pull request (owner, 2026-10-15).
- Decisions recorded in `docs/adr/` are binding; changing one takes a new ADR.

## Reference projects

Kelpie learns from these projects. They are references, not dependencies:

- [Hermes Agent](https://github.com/NousResearch/hermes-agent): the personal agent harness Kelpie is modeled on, and a client of the same vault (Decision 3.13).
- [Hermes-Bot-Mode](https://github.com/NousResearch/Hermes-Bot-Mode): archived; it now lives in `hermes-agent` under `apps/desktop/src/plugins/hermes-bots/`. The reference for the bot roster and the management UI.
- [ai-memory](https://github.com/akitaonrails/ai-memory): Markdown memory with a wiki, temporal versions and the OKF format.
- [invokta](https://github.com/vinilana/invokta): tool and capability import, and an Obsidian context engine.

At the start of every story, before writing its plan, check how these projects solve the same problem:

- Read the source, not only the docs: their docs have drifted from the code before. Mark each claim `[code]` or `[doc]`.
- Post the findings on the story's issue as **adopt**, **adapt** or **avoid**, with links pinned to a commit. If none of them covers the topic, say so in one line.
- A finding that contradicts an ADR or an approved decision goes to the owner as a question; it never changes the design silently.
- Earlier findings are in `docs/research/` (notes 01 to 03) and on the stories' issues. Re-check them against the current source instead of trusting them.

## Work tracking

- Board: [Kelpie project](https://github.com/users/guedesdiogo/projects/1) (user project `guedesdiogo/1`, linked to this repository).
- Status flow: Backlog (issue has its plan) → Ready (plan approved by the owner) → In progress (branch open) → In review (PR open and verification posted on the issue) → Done (merged: a merge deploys nothing, and production ships by release, ADR-0066). Done never authorizes a merge.
- Issue titles: `[Epic N] <theme>`, `[Story N.M] <deliverable>` as a sub-issue of its epic, `[Decision N.M] <topic>` (closed by a merged ADR in `docs/adr/`), `[Follow-up N.M] <subject>`; ad-hoc issues carry no prefix.
- Labels: one of `type:epic`, `type:story`, `type:follow-up` or `type:decision` per issue; `epic:N` on everything that belongs to an epic; `security` when the change touches authentication, authorization, secrets or personal data.
- Issue body sections: Context, Goal, Out of scope, Plan, Acceptance criteria, Planned verification, Risks and rollback.
- Pull requests: one `Closes #N` line per story and a **Verification** section: residuals first, then what ran with real numbers, then what did not run and why, then the risk and how to undo. The same verification goes as a comment on the issue.
- Turn on Claude Code's CI **Auto-fix** for every pull request as soon as you open it. Then the session that opened it is woken to fix a CI failure, a merge conflict or a review comment. The owner made this the default (#259). It never merges.
- Commits reference issues without closing keywords (`issue #N`).
- The owner may merge a pull request from the GitHub UI at any time; with `PRUMO_AUTOMERGE` at `ligado`, only after an approved Review, because `prumo/portao` waits for it. Before pushing to a branch with an open PR, check that the PR is still open (`gh pr view N --json state`). If it was merged, push to a new branch and open a follow-up PR.
- Don't stack pull requests: base every PR on a freshly fetched `main`, because the owner merges as soon as a PR looks right and `Closes` only applies to PRs into `main`. Work that depends on an open PR stays local until that PR merges.
- Never write bare `@handles` in issues, PRs or commits; put roles in backticks.

## Repository state

The viability study is `docs/viability-study.md`; research notes go in `docs/research/` and architecture decisions in `docs/adr/`.

- A pull request merges only when `CI passed` is green, its branch is up to date with `main`, and CodeQL found no new high-severity alert. `CI passed` covers lint, typecheck, the tests with each workspace's coverage thresholds, the Workers' bundles, the migration gate, workflow lint and dependency review (`docs/deploy.md`, `docs/testing.md`). A pull request runs only the gates its changes can affect, and the others show as skipped (ADR-0038).
- The merge also needs the approved Review on the issue, and every conversation resolved. With the repo variable `PRUMO_AUTOMERGE` at `ligado`, the prumo gate does this merge itself (prumo D59). A session merges by hand the PR that touches a protected path, such as a migration or a `wrangler.jsonc` (`.prumo/qualidade/portao.json`), unless the owner added `ordem-do-owner` after its last push; the PR with `merge:manual`, with the owner's order in the turn; and the PR that lost a `critico`, `seguranca` or `merge:manual` label.
- Every workspace keeps at least 80% statements, branches, functions and lines; CI fails under that (ADR-0030). Every new implementation, fix or change of behavior comes with tests that check it, in the workspace whose code it changes; a pull request without them says why in its Verification section.
- A merge into `main` runs CI and deploys nothing. Production ships only from a published release `vX.Y.Z`, when the owner asks for it (ADR-0066, `docs/deploy.md`, "Releases"):
  - run `bun run --cwd tools/release release cut <patch|minor|major> --draft` and check the notes it shows;
  - publish with `--publish` only on the owner's explicit order: it is the production deploy;
  - the Deploy workflow then checks `PRUMO_DONOS` and that every `critico` issue has the mentor's acceptance, deploys all six Workers, watches production and rolls back by itself when it is unhealthy (ADR-0029). It skips when nothing that ships changed since the builds production serves (ADR-0031).
- Never deploy production by hand, and never force a release: forcing is the owner's, through the Deploy workflow with a reason. A rollback on request goes through the Rollback workflow, with `target: vA.B.C` for a release, and needs the owner's request.
- Migrations stay add-only, so production can roll back. A migration that drops, renames or rewrites data needs a `rollback-barrier` comment and the owner's agreement.
