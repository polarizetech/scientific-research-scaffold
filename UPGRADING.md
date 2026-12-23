<!-- SPDX-License-Identifier: CC-BY-4.0 -->
# Upgrading a repo to a newer scaffold

Each release has a section here. **`scaffold update`** does the mechanical part: the files the scaffold
owns, the scaffold section of `AGENTS.md`, the session hook, and the CI ref. **The session** (a person, or an
agent with the person's go-ahead) does the rest, which needs judgment. A repo records the release it was
last brought to in `.scaffold.lock`; `scaffold version` says when a newer one exists and prints the
sections in between.

To upgrade a repo:

1. `scaffold update` (a dry run) and read the plan, then `scaffold update --apply`.
2. Do the session steps of every release between the repo's and the current one, oldest first.
3. `scaffold check`, then commit.

Every release adds a section here, newest first. A step a session can't do without the person's decision
says so.

## v0.21.0

**`scaffold update` does:** moves the CI ref to `v0.21.0`, and refreshes the managed tool rule (the One version bullet, and a new No changelog file bullet).

Tools keep no `CHANGELOG.md`: a release's notes are its annotated `vX.Y.Z` tag message, published as the host's release (Forgejo for a private repo, GitHub for a public one), and `scaffold check` no longer asks for the file. `kit_ap update` brings the matching `release-check`, which reads the tag message, or `--notes FILE` before tagging.

**A session does:** in a tool, move anything under the changelog's unreleased heading into a draft of the next release's notes (not committed), then delete `CHANGELOG.md`, its row in the README and its mentions in `TOOL.toml` comments. Run `kit_ap update`. Nothing needs the person's decision.

## v0.20.0

**`scaffold update` does:** moves the CI ref to `v0.20.0`.

New units get no exploratory badge on their page and no exploratory line in their README, and `scaffold check` no longer asks for one: only published work is labelled exploratory. `scaffold update` doesn't remove existing labels; remove them from an internal unit when it is next worked on.

## v0.19.0

**`scaffold update` does:** moves the CI ref to `v0.19.0`.

**A session does:** nothing. To use your own app templates, set `SCAFFOLD_EXTENSIONS` (README § Extending the scaffold).

## v0.18.0

**`scaffold update` does:** moves the CI ref to `v0.18.0`, and for a public tool refreshes the managed tool rule
(the Consumers bullet becomes "No consumers tracked").

**A session does:** in a public tool, delete every `[[consumers]]` table (and its comment) from `TOOL.toml`, and any
text that lists or promises a consumers list (a `## Consumers` section naming repos, README or docs lines);
say instead that the tool is public, doesn't track who uses it, and that users pin a `vX.Y.Z` tag. What the
person wants to keep moves to their own private records, not the repo. A private tool changes nothing. Nothing
needs the person's decision.

## v0.17.0

**`scaffold update` does:** moves the CI ref to `v0.17.0`; refreshes the scaffold section of `AGENTS.md` from
scientific-research-agents v0.14.0 (exploratory work is MVP work) and the managed study and tool rules (a first
pass sized to about an hour, no preregistration while exploratory, app versions named and served as
`<slug>/<vN>`).

**A session does:** replace each installed brief in `.claude/agents/` with the one a new repo of the same
profile gets. An app already hosted under another path moves to `/<slug>/<vN>/` the next time it is worked on.
Nothing needs the person's decision.

## v0.16.0

**`scaffold update` does:** moves the CI ref to `v0.16.0`; refreshes the scaffold section of `AGENTS.md` from
scientific-research-agents v0.13.0 (the research folder is opened when research first comes up, and what the
corpus already holds is linked, not saved again) and adds the rule to report in three lists; refreshes the
managed tool and study rules with the same research rule.

**A session does:** replace each installed brief in `.claude/agents/` with the one a new repo of the same
profile gets. Nothing needs the person's decision.

## v0.15.0

**`scaffold update` does:** moves the CI ref to `v0.15.0`, refreshes the scaffold section of `AGENTS.md` from
scientific-research-agents v0.12.0 with the new section "Research is saved, never a blocker", and refreshes
the managed tool, study and workbench rules with the same rule.

**A session does:** replace each installed brief in `.claude/agents/` with the one a new repo of the same
profile gets, so every role knows the rule. Nothing needs the person's decision.

## v0.14.0

**`scaffold update` does:** moves the CI ref to `v0.14.0`, and refreshes the scaffold section of `AGENTS.md`
from scientific-research-agents v0.11.0 with the new design-first point: exploratory work gets the designer's
MVP mode, work past exploratory the full designer pass.

**A session does:** replace `.claude/agents/designer.md` with the brief a new repo of the same profile gets,
so the installed designer knows MVP mode. For an app that is being worked on, replace the design-first bullet
in its README § Design with the one a new app of the same profile gets. Leave other apps as they are.

## v0.13.0

**`scaffold update` does:** moves the CI ref to `v0.13.0`, and when the repo's profile names a design system, adds the design rule (and the
profile's house rules) to the scaffold section of `AGENTS.md`. With a profile that names none, nothing
changes. It does not touch the README, the manifest or any page.

**A session does:** in a repo whose profile names a design system, add the README's **Design** section and
a `[design]` table to the manifest (`theme = ""`, `allow_hex = []`), as a new repo of the same kind has them.
Record the `data-theme` the pages already pin as `theme`. Then read `scaffold check`'s design warnings, which
do not fail CI: list files that must keep hand-written colours under `allow_hex` (decide that with the
person), and move other pages to the design system's tokens when they are next changed, not as a sweep. A
`package.json` that pins the design system to a branch should move to a release tag.

An app's `serve.py` belongs to the repo once written, so `scaffold update` leaves it alone. For an app that
is being worked on, a session replaces its `serve.py` with a freshly scaffolded one (it serves the pinned
tag, the stylesheet's fonts, and a banner when the design system can't be read), keeping the app's `PORT`,
`SLUG` and `VERSION`, and adds the app README's **Design** section from a new app of the same profile. The
check's new per-page warnings name the pages that don't load the design system; fix them when the page is
next changed.

`scaffold update` also brings the design rule's two new points into `AGENTS.md`: design a page with the
`designer` agent before building it, and keep documentation off the page. For an app that is being worked
on, a session adds the same two points to its README § Design, and moves any explanatory text on its page
(the question, the "Nothing shown here is a finding" paragraph, instructions) into the README, and dropping
the exploratory badge unless the page is published. Leave other apps as they are.

## v0.12.1

**`scaffold update` does:** moves the CI ref to `v0.12.1`.

**A session does:** nothing is required. `scaffold check` now skips the scaffold's own `.scaffold/` CI checkout. A repo that added a CI step moving `.scaffold` out of the repo before the check (polarize-particle and polarize-neuron did) may keep it or remove it.

## v0.12.0

**`scaffold update` does:** moves the CI ref to `v0.12.0`; refreshes the scaffold section of `AGENTS.md` from
scientific-research-agents v0.10.0 ("Retrieval first, for every question", and the rule that
`pipeline__profile_route` picks the specialist); and, when the profile names a retrieval tool, adds the
`UserPromptSubmit` hook (`scaffold rag-hook --server NAME`) beside the session hook.

**A session does:** nothing is required. `scaffold check` now passes an exploratory study with no
hypothesis, and only warns about a missing `LICENSE` in exploratory work (a study with `mode =
"exploratory"`, a tool or sim whose root `SCOPE.toml` says `stage = "exploratory"`); claimed work still
needs both. To move an existing study that has no claim yet to exploratory, set `mode = "exploratory"`, a
`goal` and an `approach` in `HYPOTHESIS.toml`, and record the sizing decision (`scope`, `scope_decided`)
with the person: that decision is theirs. Existing apps' `serve.py` is not touched; printing the tailnet
URL there is an optional hand edit.

## v0.11.1

**`scaffold update` does:** moves the CI ref to `v0.11.1` and refreshes public agent briefs from
scientific-research-agents v0.8.0. It does not copy private specialist briefs into a repository.

**A session does:** if the repository needs a private specialist, use the public
`agents/bin/install-agent-extensions` installer with a local private source and select the relevant
profiles. Re-run it after updating the public researcher or private source brief. Keep the private
checkout and its path out of public repository history.

## v0.11.0

**`scaffold update` does:** moves the CI ref to `v0.11.0` and refreshes the managed study-agent rules with
agent-managed hypothesis impact propagation. The generated specialist profiles are refreshed from
scientific-research-agents v0.6.0.

**A session does:** add `impact_management = "agent-managed"` and `impact_management_decided = "YYYY-MM-DD"`
when the person has delegated routine propagation. After accepted elements exist, associate legacy units with
`scaffold link-hypothesis <unit> --element <ID> --role "<relationship>"`; this records local provenance without
replacing an existing claim. Run `scaffold sync-hypothesis` after hypothesis, evidence, finding or corpus changes.
Update the corpus project overview as a reverse impact index, including pending affected repos that are not
available locally.

## v0.10.0

**`scaffold update` does:** moves the CI ref to `v0.10.0` and refreshes the managed `AGENTS.md` section with
the hypothesis-map, specialist-agent and corpus-overview workflow. It does not create or rewrite research
records on the person's behalf.

**A session does, with the person's go-ahead:** add `HYPOTHESIS.toml` to each existing study. Preserve the
person's hypothesis verbatim. Use the relevant specialist profiles and the profile's retrieval tool to propose
steps and integrations, then record only the decomposition and falsifiers the person accepts. Add every current
element initially as `acceptance = "proposed"`; only the person changes it to accepted with its accepted revision
and date. Add every current app version, sim, dataset analysis and calculator under `[[units]]` as
`state = "unmapped"`; do not infer links.
Resolve them with the person, snapshot element/evidence revisions, update `RESEARCH.md`, and create or reconcile
the canonical project overview in the corpus. `scaffold check` warns about unresolved mappings at SKETCH and
fails them from PROBE onward.

## v0.9.2

**`scaffold update` does:** moves the CI ref to `v0.9.2`. `check` now finds apps laid out as
`apps/<slug>/vN/` (from an entry's `path`, or at `apps/<slug>/<version>/`) as well as the earlier
`apps/vN-<slug>/`.

**The session does:**
- Nothing is required. A study that already moved its apps to `apps/<slug>/vN/` and failed `check` in CI on
  v0.9.1 passes once its CI ref is `v0.9.2`.

## v0.9.1

**`scaffold update` does:** moves the CI ref to `v0.9.1`, and refreshes the scaffold section of `AGENTS.md`:
it gains the retrieval rule when the repo's profile names a retrieval tool, and its links move to
scientific-research-agents v0.3.0.

**The session does:**
- **Make sure the retrieval tool is connected** where sessions run. The rule names an MCP server; it does not
  install one. If the server isn't in a session's tool list, tell the person; connecting it is theirs to do.

## v0.9.0

**`scaffold update` does:** moves the CI ref to `v0.9.0`, and refreshes the scaffold section of `AGENTS.md`
with the new rule: a unit starts with its claim in one question, or is marked exploratory.

**The session does:**
- **Update the preregistration kit to v0.9.0 or later** (`.agents/bin/kit_ap update`). Existing `SCOPE.toml`
  records need no edit: the stage they call `exploratory` is now shown as `testing`, because it required a
  claim.
- **A unit the person considers exploratory** can be marked so: set `format = 3` and `stage = "exploratory"` in
  its `SCOPE.toml`, add `[exploration]` with `building` and `started`, and say "exploratory" in its README.
  Ask the person which units these are; don't decide it for them, and don't remove a claim that is settled.
- **A unit with preregistered experiments is not exploratory.** `check` fails one that is marked so.

## v0.8.1

**`scaffold update` does:** replaces an unedited CI workflow with the one that reads the optional
`PRIVATE_DEPS_TOKEN` secret, and moves the CI ref to `v0.8.1`. In an edited workflow only the ref moves.

**The session does:**
- **A repo that pins private repos of its organisation by git URL** needs the secret before CI can install
  them. Creating a token and adding a secret are the person's to do: a fine-grained personal access token (or
  a GitHub App token) with read-only **Contents** access to the pinned repos, saved as the repository or
  organisation Actions secret `PRIVATE_DEPS_TOKEN` (PROTOCOL.md § 4). Until then CI warns and runs the
  scaffold check only.
- **A repo that worked around this by editing its workflow** keeps its edit; `update` shows the difference.
  `scaffold update --apply --adopt .github/workflows/check.yml` replaces it with the scaffold's.

## v0.8.0

**`scaffold update` does:** moves the CI ref to `v0.8.0`; nothing else new.

**The session does:** nothing for existing studies, sims and tools. A repo that is really a workbench (many
projects, general tools, no single question) can adopt the kind: add `WORKBENCH.toml`, list its private
folders, and create or register its studies with `scaffold new study --inside .` Units moved in from an
earlier layout can be registered with `adopted = true` until their manifests are written.

## v0.7.0

**`scaffold update` does:** moves the CI ref to `v0.7.0`; refreshes the specialist briefs from
scientific-research-agents v0.2.0; and adds the repo kind's scientific rules to the scaffold-managed section
of `AGENTS.md`, so Claude Code, ChatGPT, Codex and other repository-aware assistants receive the same rules.

**The session does:** nothing. Existing `CLAUDE.md` files remain untouched and continue to import
`AGENTS.md`; newly scaffolded repositories use a one-line `CLAUDE.md` adapter. No Claude Code agent, routing,
or session hook is removed.

## v0.6.0

**`scaffold update` does:** moves the CI ref to `v0.6.0`; nothing else new, since this release changes what new tools get.

**The session does:**
- **Update the preregistration kit to v0.7.0 or later** (`.agents/bin/kit_ap update`). `tool-scope` is merged
  into `prereg` (kit 0.6.0), so a repo that had it drops it and keeps scoping; skip v0.5.0's "add `tool-scope`"
  step. Every unit now starts with a claim (`SCOPE.toml`).
- **Tool repos add `tool-versioning`** (`.agents/bin/kit_ap add tool-versioning`) and run
  `python3 .agents/tools/release-check`. Fix what it reports with the person: a released version with no tag
  gets its tag only if the person confirms the release; research it finds in the tool moves to the research
  repo, with their go-ahead.
- **A tool's override experiments** are preregistered in the research corpus, linked from its `SCOPE.toml`.

## v0.5.1

**`scaffold update` does:** moves the CI ref to `v0.5.1`, and keeps `"adopted": true` in the lock of a repo
that adopted the scaffold.

**The session does:**
- **A repo that adopted the scaffold before this release** (its manifest was added by hand, not by
  `scaffold new`) has a lock without the flag. Add `"adopted": true` to its `.scaffold.lock`, so that `update`
  never adds the scaffold's CI or `Makefile` to it unasked.

## v0.5.0

**`scaffold update` does:** moves the CI ref to `v0.5.0`; otherwise nothing new, since this release
changes what new tools get.

**The session does:**
- **Tool repos get `tool-scope`.** Update the preregistration kit to v0.5.0 or later (`.agents/bin/kit_ap update`), then
  `.agents/bin/kit_ap add tool-scope`. Scoping then applies to the tool itself, with its record at `SCOPE.toml`
  in the root. For a tool that is already built, and especially one at SHIPPED, ask the person whether to scope
  it now or only its next scientific change; don't write its claim or decisions for them.

## v0.4.0

**`scaffold update` does:**
- adds or refreshes the agents (now from scientific-research-agents, including the new `scout` and
  `mathematician`, each with a starting model and effort), `.claude/disciplines.md`, the scaffold section of
  `AGENTS.md`, and the session hook that runs `scaffold version`. In a repo without `.scaffold.lock`, add
  them with `--adopt .claude/agents --adopt .claude/disciplines.md --adopt AGENTS.md --adopt .claude/settings.json`.
- moves the CI ref to the new release.

**The session does:**
- **`experiments/` is the old layout.** Leave existing experiment folders where they are and keep them in
  `EXPERIMENTS.md`; new preregistrations go in the unit they test, `<unit>/preregistrations/<EID>/`. Move an
  old one only if the person wants it moved, one commit per move.
- **`data/manifest.json` is the old layout.** For each dataset listed there, run `scaffold new dataset <slug>`
  and move its reference into `DATASET.toml` (provider, accession, pinned version, licence, and the selection
  criteria if they were written down). Then remove the old file. Don't select a dataset or invent criteria
  on the person's behalf.
- **Register existing units.** A dataset or calculator folder that `check` reports as unregistered gets its
  `[[datasets]]` or `[[calculators]]` entry in `STUDY.toml`.
- **Mathematics in apps or scripts** that is really a calculator (an equation with constants the research
  reuses) can move to `calculators/<slug>/` with `scaffold new calculator`; ask before moving working code.
- **The preregistration kit still guards only `experiments/`** until it is updated to find
  `preregistrations/` folders. Until then, tag each new preregistration by hand as the kit's protocol says.

## v0.3.0

**`scaffold update` does:** writes `.scaffold.lock`; moves the CI ref to `v0.3.0`; adds the agents in
`.claude/agents/` and `.claude/disciplines.md` to repos the scaffold made (adopted repos: `--adopt`).

**The session does:**
- **A repo that does a job for other repos** becomes a tool: add `TOOL.toml` (PROTOCOL.md, Tools), move any
  research out to the study that made it, and list its consumers with what they use.
- **Studies and sims that use a tool** list it under `[[tools]]` in their manifest, pinned to a tag.

## v0.2.0

**`scaffold update` does:** nothing; this release changed how new repos are made.

**The session does:**
- **Visibility.** Repos made by v0.1.0 recorded `visibility = "private"` with a date, whether or not anyone
  decided it. Ask the person to confirm the decision, and correct the manifest if it was never made.
- **Profile.** Make sure the manifest names its `profile`; there is no longer a default.
