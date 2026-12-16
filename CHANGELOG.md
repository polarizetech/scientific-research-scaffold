# Changelog

## v0.20.0 (2026-12-16)

- Generated CI checks out `v0.20.0`.

- **Exploratory labels only on published work.** New pages carry no EXPLORATORY badge and new READMEs no exploratory line; `scaffold check` no longer requires one. A unit is still recorded exploratory in `SCOPE.toml`. The owner: "Anything internal does not need to have any tags or UI unless it's requested."

## v0.19.0 (2026-12-07)

- Generated CI checks out `v0.19.0`.

- **App templates from a private overlay.** `scaffold new app <slug> --template NAME` starts an app from `templates/app-NAME` in a checkout named by `$SCAFFOLD_EXTENSIONS` (or in this scaffold), so a person can keep their own templates, such as a build-based React app, outside the public scaffold. Without `--template`, apps are unchanged.

## v0.18.0 (2026-12-03)

- Generated CI checks out `v0.18.0`.

- **A public tool tracks no consumers.** The person's words (2026-12-03): "the Olimex Shield shouldn't have a tool consumers piece because it's a public repo that other people are allowed to use… that should go for other public tools as well… We can't track the consumers and or anything like personal." A tool with `visibility = "public"` gets no `[[consumers]]` example in `TOOL.toml`, its tool rule says it tracks no consumers or anything personal and that a person keeps that list in their own private overlay, and `scaffold check` fails a public tool that lists consumers. Private tools are unchanged (PROTOCOL.md § 8).

## v0.17.0 (2026-11-30)

- Generated CI checks out `v0.17.0`; the `agents` submodule moves to scientific-research-agents v0.14.0.

- **Exploratory work is MVP work.** The person's words (2026-11-30): "whittle down the scope to something that
  can be built within an hour to test and iterate on. But it's scrappy about it." The study and tool rules now
  say a first pass is whittled down to about an hour, cobbled from open-source and peer-reviewed pieces that
  already work, with every try versioned, and that preregistration starts only when the work leaves
  exploratory.

- **App version names and URLs.** A version is named `<slug> <vN>` (no separate product name) and, when
  hosted under a shared address such as a private tailnet route, is served at `/<slug>/<vN>/`; a retired
  version's route is removed. Apps use relative URLs only, and the app template redirects to the
  trailing-slash form so the same files work at that sub-path (PROTOCOL.md § 6; study agent rules).

## v0.16.0 (2026-11-30)

- Generated CI checks out `v0.16.0`; the `agents` submodule moves to scientific-research-agents v0.13.0.

- **The research folder is made when research first comes up, and nothing is saved twice.** The person's
  words (2026-11-30): "As soon as there's research ... that's when the folder gets created. So I don't have to
  ask for the folder to be created." The tool and study rules and the `AGENTS.md` section now say a repo's
  corpus project folder is opened the first time research comes up, without asking, and that what the corpus
  already holds is linked, never copied.

- **Report in three lists.** Every repo's `AGENTS.md` now tells assistants to report back in exactly three
  short bullet lists: **Results** (what is true now, not what was done: it works, it broke, a new problem came
  up), **Next (assistant)** (the work it will do next) and **Needed from you** (decisions or input the person
  must give, or "Nothing"). The person's request, 2026-10-26. Existing repos get it with `scaffold update --apply`.

## v0.15.0 (2026-11-27)

- Generated CI checks out `v0.15.0`; the `agents` submodule moves to scientific-research-agents v0.12.0.

- **Research is saved, never a blocker.** The scaffold section of `AGENTS.md` (scientific-research-agents
  v0.12.0) and the tool, study and workbench rules (#19) now say: research that comes up in a repo or session
  is saved without asking to the research corpus's project for the current study or tool (or the study's
  atlas), each observation as a ledger statement saying how it was marked, and linked from the work. No agent
  flags, refuses or holds up work because something is research. Scope files citing papers (`scope/*.md`,
  `SCOPE.toml` evidence) are scope, not research, and are allowed in tools.

## v0.14.0 (2026-11-22)

- Generated CI checks out `v0.14.0`; the `agents` submodule moves to scientific-research-agents v0.11.0.

- **The designer's MVP mode for exploratory work.** The person's words (2026-11-22): "If we're in
  exploratory, I want to treat exploratory like MVP mode ... If we're out of exploratory, then we would do
  that". The design rule in `AGENTS.md` and each new app's README **Design** section now say: while the work
  is exploratory (`mode = "exploratory"` in `HYPOTHESIS.toml`, `stage = "exploratory"` in `SCOPE.toml`, or
  `Tier: explore` in a scope file), the `designer` works in MVP mode, one quick pass that designs and builds
  the page, aiming for a workable page within about an hour, its numbers and methods still from established
  papers; past exploratory, the full designer pass (a Claude Design, or a mockup, handed to
  `frontend-developer`). The `designer` brief (scientific-research-agents v0.11.0) says the same.

## v0.13.0 (2026-11-21)

- Generated CI checks out `v0.13.0`; the `agents` submodule is unchanged (scientific-research-agents v0.10.0).

- **Visual work uses the profile's design system.** The person's requirement (2026-10-30): scaffolded
  projects use the polarize-ui design system whenever they build a visual or user-facing experience. The
  setting is generic: a profile's `[design]` table now takes `name`, `package`, `repo`, `ref` (a release tag),
  `rules` (the URL of its own instructions at that tag) and optional `house_rules`; `scaffold` refuses a
  profile whose `ref` is a branch or whose `rules` names another tag. When a profile names one, every repo's
  `AGENTS.md` gets `agent-rules/design.md` (and the house rules), a new repo's README gets a **Design**
  section and its manifest a `[design]` table (`theme`, the pinned `data-theme`, which a new app's
  `index.html` carries; `allow_hex`), and `scaffold check` warns when pages reference no design system, pin
  it to a branch, or hand-write hex colours outside `allow_hex`. Warnings for now, not failures. A profile
  that names none changes nothing. The polarizetech profile pins `@polarizetech/polarize-ui` at `v0.6.7` (it
  was `v0.4.2`), with house rules pointing at its `README.md`, `CLAUDE.md`, `METHOD.md` and `shadcn/SHADCN.md`.

- **A new app is wired to the design system, and says so.** The person's report (2026-10-30): new apps
  weren't using the design system "properly. Or at all." Of the eight newest app folders in the
  polarizetech repos, one used it fully; one had rewritten its page without the stylesheet and brought its
  own palette. Causes found and fixed:
  - `serve.py` served the design system's working tree, whatever branch was out, not the pin. It now reads
    each file at the pinned tag (`git show <ref>:<file>`; `DESIGN_REF` overrides).
  - The stylesheet's fonts (`fonts/*.woff2`) were outside the allow-list, so every app fell back to system
    fonts. They are now served.
  - A missing checkout meant a quietly unstyled page. The page now carries a banner with the fix
    (`git clone …`, or `git fetch --tags` when the tag is missing).
  - The app said nothing about it: its README now has a **Design** section (what the page links, how it is
    served, tokens not literals), and `app.css` holds layout only.
  - `scaffold check` asked only whether the repo as a whole referenced the design system, so one good page
    hid the rest. It now warns about each HTML page that doesn't load it or lacks the `<body>` class.

- **Pages are designed first, and carry no documentation.** The person's report (2026-10-31): new apps
  "have been looking terrible", with documentation on the page. The scaffold installed the `designer` agent
  but never told a session to use it, and the app template put the question and a paragraph of caveats on
  the page. Now:
  - the design rule in `AGENTS.md` and each app's README § Design say a page is designed before it is
    built: the `designer` agent designs it (with the Design artifact type and the design system's artifact,
    when the profile names one under `[design] artifact`) and hands it to the `frontend-developer`;
  - they say a page shows the tool, not documentation about it: instructions, explanations and version
    notes go in the README unless the person asks for them on the page;
  - a new app's page has its title and an exploratory badge (`[design] exploratory_badge`; the polarizetech
    profile uses `<ui-tier tier="EXPLORATORY">`), and nothing else; the question stays in its README;
  - `scaffold new app` says so when it creates the app.
  - The `<body>` class comes from the profile's new `[design] body_class` instead of being hard-coded.
  - The polarizetech profile moves to polarize-ui `v0.6.7`.

## v0.12.1 (2026-11-17)

- Generated CI checks out `v0.12.1`; the `agents` submodule is unchanged (scientific-research-agents v0.10.0).

- **`scaffold check` skips the scaffold's own CI checkout.** Generated CI checks the scaffold out into `.scaffold/` inside the repo, and a tool repo's check walked into it and failed on the templates' `preregistrations/` folders (first seen on polarizetech/entropy-fetch's first CI run). The tree walks now skip `.scaffold`.

## v0.12.0 (2026-10-29)

- Generated CI checks out `v0.12.0`; the `agents` submodule is scientific-research-agents v0.10.0.

- **Exploratory work needs no licence yet.** The person's requirement (2026-10-29): "it's just exploratory. It shouldn't need a hypothesis or a license." `scaffold check` now warns, instead of failing, when an exploratory repo has no `LICENSE`: a study whose `HYPOTHESIS.toml` has `mode = "exploratory"`, or a tool or sim whose root `SCOPE.toml` has `stage = "exploratory"`. Claimed work still needs one. (An exploratory study already needed no hypothesis; that check shipped with the exploratory default above and is in this release too.)

- **Apps say where they are viewed beyond localhost.** The person's requirement (2026-10-29): scaffolded
  apps use one tailnet host by default, with an environment variable to change it. A profile may set
  `[serving] tailnet_url`; `scaffold new app` writes it into the app's `serve.py` as the default of
  `TAILNET_URL` (read from the environment first), and the app prints `$TAILNET_URL/<slug>/<version>/` beside its
  localhost URL, so the URL ends in the version (`$TAILNET_URL/<slug>/v1/`); a bare `/` redirects there and the
  `/<slug>` and `/<version>` prefixes are stripped. `new app` prints the same line. A profile with no `tailnet_url` prints nothing. The
  polarizetech profile names `https://joshuas-macbook-pro.tailc463ae.ts.net`. Existing apps are not
  touched: `serve.py` belongs to the repo once written.

- **Studies and tools start exploratory, from a goal and a rough approach.** The person's requirement
  (2026-10-28): studies and tools are set up as exploratory by default and need no strict claim, only "a
  general goal" and a "rough idea of how we might get there". That first conversation is "a back and forth
  to decide if the goal is too big for the scope of one study or one tool, and whether it should be broken
  up". `scaffold new study <name> --goal "..." --approach "..."` writes `HYPOTHESIS.toml` with `mode =
  "exploratory"`, the goal and approach, and one exploratory element (no counts-against needed), and labels the
  README. `scaffold new tool <name> --goal "..." --approach "..."` (or `--job`) writes an exploratory
  `SCOPE.toml` with the same fields. Both record the sizing decision as `scope = "one"` or `"split: a, b"` with
  `scope_decided`; `scaffold check` warns until it is there, and an exploratory study must stay at SKETCH.
  The claim-first start remains on request: a study's `--hypothesis`, or `--claim`. The study and tool agent
  rules, the new-study skill, the README and PROTOCOL.md describe the sizing conversation.

- **Every question starts with the retrieval tool, and the tool picks the specialist.** The person's
  requirement (2026-10-28): every question asked in these projects, by Claude, Codex or any other assistant,
  runs the retrieval tool, and specialists are brought in only where the tool's pipeline routes them. When a
  profile names a retrieval tool, the rule in `AGENTS.md` now covers every question, including questions
  about the repo's own code (retrieve, then read the checkout), instead of only science questions. A second
  rule has the assistant call `pipeline__profile_route` before bringing in a research role or specialist,
  and use only what it returns. Claude Code also gets a `UserPromptSubmit` hook, `scaffold rag-hook
  --server NAME`, installed beside the session hook. On every prompt it adds the rule to the context, and
  when `$RESEARCH_RAG_URL` and `$RESEARCH_RAG_TOKEN_FILE` point at the tool's HTTP gateway on that machine,
  it adds the route for the prompt (specialist, brief path and guidance). Nothing machine-specific is
  written into a repo. The hook never blocks a prompt and skips slash commands; without the gateway it adds
  the rule alone. `scaffold update` adds or refreshes the hook, and removes it if the profile stops naming
  a tool. Other assistants follow the rule in `AGENTS.md`, since only Claude Code runs the hook.
  The `agents` submodule moves to scientific-research-agents v0.10.0, whose block template says the same
  ("Retrieval first, for every question") in place of "Retrieval before search".

- **Bench sims in a tool.** A sim in a tool's `sims/<slug>/` whose `SCOPE.toml` says `kind = "bench"` (the
  prereg kit's `TOOL_VERSIONING.md` §1b) runs like part of the test suite against reference simulators that
  live in another repo, pinned by tag. The person's decisions (2026-10-27): keep the name sims, since "a sim
  that's in a tool is a little bit different than a sim that's in a study"; no `sims/` folder by default,
  "only if we start adding sims"; in a tool, not meeting the sim's preregistered tolerances "is essentially a
  failure"; and bench sims are not run automatically but "when tagging a new version". `scaffold new sim
  <name> -q "..." --inside <tool> --reference "NAME=OWNER/REPO@TAG[#SUBDIR],licence=L[,runs=process]"`
  resolves the tag's commit and renders the sim: `SCOPE.toml` with `[[references]]`, its own `pyproject.toml`
  pinning each imported reference as `pkg @ git+URL@TAG#subdirectory=...`, an undecided `tolerances.toml`,
  `run.py` (refuses to score before the owner's tolerances are decided and committed, or against a reference
  at another commit; fetches `runs = "process"` references, such as GPL code, into an ignored cache and never
  imports them; writes `results/<tool version>.json`) and a pytest wrapper. It is registered under
  `[[comparisons]]` with `kind = "bench"`. `scaffold check` fails a reference pinned to a branch, without a
  full commit, missing from the sim's `pyproject.toml` or pinned there at another tag, repo or subdirectory;
  a bench sim without `tolerances.toml`, with results before tolerances were decided, or whose latest result
  was scored against other tolerances; and `preregistrations/` in a bench sim. It warns on GPL code that is
  imported. The tool `Makefile` gains `make sims` (not run by CI), and `make check` now runs `pytest tests`
  so the sims' tests stay out of the tool's own run. The minimal TOML reader (Python < 3.11) now reads
  floats written with an exponent.

- **Comparison units in a tool.** A tool repo may hold `sims/<slug>/` and `datasets/<slug>/` "as long as they
  are about comparing the tool's functionality against other tools (aka preregistering predictions based on
  inputs and seeing if the run is correct - essentially treating these like an extension on the test suite)"
  (the person's wording, 2026-10-24; the prereg kit's `TOOL_VERSIONING.md` §1a). `scaffold new sim <name>
  --inside <tool> --compares "<other> <version>"` and `scaffold new dataset <name> --study <tool> --compares ...`
  create one: its `SCOPE.toml` says what it `compares`, it is registered under `[[comparisons]]` in `TOOL.toml`,
  and the tool gets a root `EXPERIMENTS.md`. `scaffold check` on a tool now allows that `EXPERIMENTS.md` and
  `preregistrations/` directly inside a comparison unit, and fails a comparison unit with no `compares`, one
  missing from `[[comparisons]]`, or `preregistrations/` anywhere else. The agent rules and templates for tools
  say the same.

## v0.11.1 (2026-10-21)

- Pins scientific-research-agents v0.8.0, including the public installer for private researcher
  extensions. Future scaffolded repositories receive the current public researcher brief; private
  specialist briefs remain in a separate checkout and are installed only into selected repositories.
- Generated CI checks out `v0.11.1`.

## v0.11.0 (2026-10-18)

- **Agent-managed impact propagation.** A study records whether hypothesis impacts are `agent-managed` or
  `person-managed`. Under the default agent-managed policy, routine mapping and stale-impact queues do not ask
  the person to repeat decisions: `scaffold link-hypothesis` records an existing unit's role and accepted element
  links, and `scaffold sync-hypothesis` marks affected units `needs-review` without changing their claims.
- **Local context for every unit.** Exploratory as well as testing units carry element IDs, accepted revisions,
  fingerprints and review state in `SCOPE.toml`. Existing unit claims remain intact: association with a broader
  study element does not silently replace a narrower accepted unit claim.
- **Cross-study routing through the corpus.** The corpus project overview is the reverse impact index. An agent
  changing a corpus claim, finding or evidence link follows its study/element references, synchronizes each
  available study, and records any unavailable checkout as pending rather than asking the person to coordinate it.
- Pins scientific-research-agents v0.6.0, whose researcher, analyst and computational-engineer briefs assign
  ownership of that propagation to the agent making the evidence, finding or implementation change.
- Generated CI checks out `v0.11.0`.

## v0.10.0 (2026-10-17)

- **Study-level hypothesis maps.** New studies require `--hypothesis` and carry the person's wording verbatim
  in `HYPOTHESIS.toml`; the question is never silently substituted. Specialist agents propose falsifiable steps
  and integrations, but each remains proposed until the person accepts its exact revision. Evidence status is
  separate from established/supported/derived/gap/exploratory basis, and every non-established accepted element
  has a real goal and falsifier rather than a placeholder.
- **Hypothesis-to-unit dependency graph.** Each app version, sim, dataset analysis and calculator maps to one
  or more accepted elements. `scaffold new ... --hypothesis-element ID` prevalidates before writing. Testing
  scopes carry accepted element provenance. Changes require a disposition bound to the exact stale revisions,
  fingerprints and corpus revision. Legacy mappings remain `unmapped` and become failures from PROBE onward.
- **Corpus project overview and local reconciliation.** `RESEARCH.md` links the canonical corpus overview and
  evidence IDs are matched exactly. The study rules use specialist profiles and the retrieval tool first.
  Offline checks compare the recorded corpus revision with a sibling corpus checkout; reconciling a new revision
  makes linked units stale for explicit review.
- Generated CI checks out `v0.10.0`.

## v0.9.2 (2026-10-14)

- **Apps are laid out as `apps/<slug>/vN/`**: one folder per app, one inside it per version, each app
  numbered from v1. `scaffold new app <slug>` gives a new slug its `v1` and an existing slug its next
  version. Before, a study had one number sequence and folders named `apps/vN-<slug>/`, which put unrelated
  apps side by side in number order and split one app's versions apart.
- **The earlier layout still passes `check`.** An `[[apps]]` entry with no `path` is looked for at
  `apps/<slug>/<version>/` and then at `apps/<version>-<slug>/`. No repo has to move anything.
- The app template's `serve.py` looks one folder further up for the design system, to match the new depth.
- Needs the preregistration kit release that reads the same layout (adaptive-preregistration, unreleased).

## v0.9.1 (2026-10-13)

- **Research questions go to the retrieval tool first.** A profile can name the organisation's literature and
  evidence search (`[retrieval]`: `server`, the MCP server's name in a session, and `repo`). When it does, the
  scaffold's section of `AGENTS.md` in every kind of repo tells every assistant to search with it before
  answering a question about science, the literature or evidence, to say so when the tool isn't available, and
  not to use it when the person says so. A profile that names none gets no such rule.
- Pins scientific-research-agents v0.3.0 (adds a local-model roles template; the coordination protocol points
  to it).
- Generated CI checks out `v0.9.1`.

## v0.9.0 (2026-10-07)

- **Exploratory units.** `scaffold new app|sim|tool|dataset|calculator ... --exploratory` creates the unit
  without a claim: it writes the unit's `SCOPE.toml` at the exploratory stage, with a build note taken from
  `--question` (or `--job`) and the date, and labels the unit's README. Sessions don't ask for a claim or an
  evidence basis in such a unit. A study or workbench can't be exploratory.
- **`check`** fails an exploratory unit that doesn't say so in its README, or that has preregistered
  experiments: it gets its claim (and `stage = "testing"`) first.
- **The claim step is one question** for every other new unit, from preregistration kit 0.9.0: the claim and
  what would count against it. The shared rules in `AGENTS.md` say so for each kind.
- Generated CI checks out `v0.9.0`.

## v0.8.1 (2026-10-06)

- **Generated CI can install private dependencies.** A repo that pins the organisation's private repos by git
  URL failed at `uv sync` in GitHub Actions (`could not read Username for 'https://github.com'`), because the
  default token reads only its own repo, and `make check` never ran. The workflow of every kind now reads an
  optional `PRIVATE_DEPS_TOKEN` secret and, when it is set, uses it for the profile's `org` on github.com.
  Without the secret, an install that fails in a repo with such pins is a warning and the scaffold check still
  runs; any other failed install still fails the job. See PROTOCOL.md § 4.
- Generated CI checks out `v0.8.1`.

## v0.8.0 (2026-10-02)

- **The workbench kind.** `WORKBENCH.toml`: one repo holding general `tools/`, `sims/` and `apps/` and one folder
  per study. `scaffold new workbench` creates one; `new study --inside <workbench>` creates a study that shares
  the repo's kit, agents, CI and licence; `new tool|sim --inside <study or workbench>` adds units to either. A
  workbench has no one stage or corpus project, may mount the corpus as a submodule, and declares its
  `private` folders, which requires a private repo. `check` on a workbench checks every study it lists.
- A study may hold its own tools (`[[tools]]` with a `path`); a tool inside a study is a unit, not a tool repo.
- A study inside a workbench carries no `visibility` of its own: the workbench decides it.
- **Adopted units.** A `[[datasets]]` or `[[calculators]]` entry with `adopted = true` predates the unit formats:
  `check` requires only that it exists, and warns that it owes its manifest when next worked on.
- Generated CI checks out `v0.8.0`.

## v0.7.0 (2026-10-01)

- Pins scientific-research-agents v0.2.0, with provider-neutral role bodies and Claude Code subagent
  frontmatter retained as an adapter.
- Makes `AGENTS.md` the shared instruction surface for Claude, ChatGPT, Codex and other repository-aware
  assistants. Per-kind scientific rules now live in its scaffold-managed block; new `CLAUDE.md` files import
  it without duplication, while existing Claude customizations remain untouched.
- Packages `new-study` as a portable ChatGPT/Codex skills-only plugin and documents Claude and Codex skill
  installation separately.
- Generated CI checks out `v0.7.0`.

## v0.6.0 (2026-10-01)

- Needs adaptive-preregistration v0.7.0 or later. Generated CI checks out `v0.6.0`.
- New tools start at `0.1.0`, in preparation (an undated changelog heading), so `release-check` and `check` agree.
- **Tools use kit v0.7.0.** `new tool` installs `tool-versioning` (releases: annotated tags, outputs changed, consumers,
  `release-check`) in place of the profile's preregistration modules; `prereg`, a kit default, now scopes the tool
  claim first (`tool-scope` was merged into it). A tool's override experiments are preregistered in the research
  corpus. `check` warns while a tool with the scope protocol has no `SCOPE.toml`.

## v0.5.1 (2026-09-30)

- **Adopted repos stay adopted.** `.scaffold.lock` records `"adopted": true` for a repo that took up the scaffold
  rather than being made by it, and `update` never adds a missing file to such a repo unasked. Before, a lock
  written by an adopting `update` made the next `update` treat the repo as scaffold-made and add its CI and
  `Makefile`.

## v0.5.0 (2026-09-30)

- Needs adaptive-preregistration v0.5.0 or later, whose `tool-scope` applies to tool repositories.
- Generated CI checks out `v0.5.0`.
- **Tools are scoped.** `new tool` installs the profile's `[prereg] tool_modules` (`tool-scope`) in place of its
  preregistration modules, so a tool's claim, features and every scientific feature's evidence and decision are
  settled with the person first (`SCOPE.toml` at the root; kit `tool-scope` now applies to tool repositories).
  `check` warns while a scoped tool has no `SCOPE.toml`.

## v0.4.0 (2026-09-30)

- Generated CI checks out `v0.4.0`; `update` moves existing repos' CI to it, and `UPGRADING.md` says what else to do.
- **Repos notice new releases.** `UPGRADING.md` says, per release, what `scaffold update` does and what a
  session does by hand. `scaffold version` compares a repo's recorded release with the current one (and with
  GitHub's latest) and prints the steps in between; a session hook in `.claude/settings.json` runs it when a
  Claude Code session starts, beside the kit's hooks, and the `AGENTS.md` section tells Codex to. `update` adds
  the hook, and prints the upgrade notes with its plan.
- **Work types replace `experiments/`.** A study is built from apps, sims, datasets, calculators and tools
  (PROTOCOL.md § 5), each with its own folder, entry requirement and way of writing back to research.
  `scaffold new dataset` creates `datasets/<slug>/` (a dataset-fetch reference pinned to a version, selection
  criteria, `analysis/`); `scaffold new calculator` creates `calculators/<slug>/` (`CALCULATOR.md`,
  `reference.csv`). Preregistrations live in the unit they test, `<unit>/preregistrations/<EID>/`, listed in
  `EXPERIMENTS.md`; sims use `preregistrations/` too. `check` enforces a selected dataset's pinned reference
  and licence, and calculator reference values from PROBE on; `experiments/`, `data/manifest.json` and
  unregistered unit folders are warnings. PROTOCOL.md sections from Apps on are renumbered.
- **The agents moved to their own repo**, [scientific-research-agents](https://github.com/polarizetech/scientific-research-agents),
  included as a submodule at `agents/` pinned to `v0.1.1`: the briefs, the coordination protocol, discipline
  briefs, prices and the usage tool. `scaffold usage` passes through to its `bin/agents usage`. The
  `new-study` skill moved to `skills/`. Clone with `--recurse-submodules`.
- **Agent coordination.** [`agents/COORDINATION.md`](agents/COORDINATION.md): one lead delegates, agents pass
  150-word handoffs instead of transcripts, parallel work only for independent tasks (at most three, each in
  its own worktree), agent teams only for tight back-and-forth, and the science gate never skipped.
- **Mathematician agent.** Equations, constants, units and valid ranges; records each piece of maths with its
  source (BioNumbers style) and specifies calculators with reference values, handing code to the engineer.
- **Model routing.** Each agent's frontmatter now sets its starting `model` and `effort` (a new `scout` on
  Haiku; the others on Sonnet), overridable in a profile's `[agents.routing]`; the lead escalates a task on a
  clear signal.
- **Codex.** A marked scaffold section in `AGENTS.md` gives every assistant the roles, the coordination rules
  and Codex routing from the profile's `[agents.codex]`. `update` maintains it and leaves the rest of the file
  alone.
- **`scaffold usage`.** Tokens and API-equivalent cost per repo and model from Claude Code's and Codex's local
  logs, a monthly projection, and Codex's plan rate-limit windows. Prices are in `agents/prices.toml`. Each
  response is counted once: Claude Code writes one response as several transcript lines.

## v0.3.0 (2026-09-30)

- **The tool kind.** A third kind of repo, for one job done for other repos with no research in it:
  `TOOL.toml` with a `job` in place of a question, a `version`, and `[[consumers]]` naming what each
  dependent repo `uses`. `scaffold new tool <name> --job "..."` creates one. `check` fails a tool that
  holds research (a question, `[corpus]`, `RESEARCH.md`, `EXPERIMENTS.md`, `experiments/`), whose version
  differs across `TOOL.toml`, `pyproject.toml`, `CITATION.cff` and `CHANGELOG.md`, or whose consumers
  don't say what they use. Modelled on the `TOOL.toml` an existing tool repo already used; PROTOCOL.md § 7.
- **`scaffold status` and `scaffold update`.** `status` gives one line per repo: kind, stage, scaffold
  release, CI ref, check result and pending update. `update` brings a repo's scaffold-owned files (the CI
  workflow, `Makefile`, `shared/workbench.py`) up to this release. It replaces only files nobody edited,
  known from the new `.scaffold.lock` that `new` writes, or by matching what an earlier release wrote. In
  an edited workflow it moves only the scaffold `ref:`; other edited files are kept unless `--adopt`ed. A
  dry run unless `--apply`; refuses to overwrite uncommitted work; never commits. PROTOCOL.md § 12.
- **Specialist agents.** Every new repo gets Claude Code subagents in `.claude/agents/`:
  `computational-engineer`, `designer`, `frontend-developer`, `researcher`, `analyst` and `science-writer`
  (a sim has no UI agents), plus `.claude/disciplines.md`. A profile's new `[agents]` table chooses the
  discipline briefs (`agents/disciplines/`) and the code conventions written into the agents. The agents
  are scaffold-owned, so `update` keeps them current; `--adopt` now takes a folder, to add them to an
  existing repo. Generated `CLAUDE.md` says which agent takes which task, and in what order.
- Studies and sims list the tools they use under `[[tools]]`, and `check` fails a tool pinned to a branch.
- PROTOCOL.md sections from Preregistration on are renumbered by one (Preregistration is now § 8).
- The built-in TOML parser (Python < 3.11) reads arrays that span lines, and decodes non-ASCII strings
  correctly; before, `"µV"` came back garbled.
- Generated CI checks out `v0.3.0`, and `update` moves existing repos' CI to it.

## v0.2.0 (2026-09-29)

- **No default profile.** `scaffold new` takes `--profile NAME` or `$SCAFFOLD_PROFILE`, and fails with the
  list of profiles if neither is set. Before, it silently used `polarizetech`.
- **Visibility is never defaulted.** New manifests say `visibility = "undecided"` unless `--visibility
  public|private` is given, and `scaffold check` fails on `undecided`. Before, the template wrote
  `"private"` with today's date, which passed `check` without anyone deciding.
- Generated study and sim CI checks out `v0.2.0`.

## v0.1.0 (2026-09-27)

First release.

- The study protocol, the adoption guide, study/sim/app templates, and `scaffold` (`new`, `promote-sim`,
  `check`, `profiles`), with the `example` and `polarizetech` profiles.
- Generated study and sim CI checks out this release (`v0.1.0`) rather than `main`.
