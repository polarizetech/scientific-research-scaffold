# {{name}}

**Kind:** tool (`TOOL.toml`). {{job}}

- **No research here, except comparisons with other tools.** No questions, findings or `RESEARCH.md`, and no
  root `experiments/` or `preregistrations/`. A measurement made with this tool belongs to the study that made
  it. The exception is comparison units: `sims/<slug>/` and `datasets/<slug>/` that compare this tool's
  functionality against other tools, preregistering predictions based on inputs and checking whether the run is
  correct, as an extension of the test suite (`.agents/protocols/TOOL_VERSIONING.md` §1a). Each names what it
  `compares` in its `SCOPE.toml`, is listed under `[[comparisons]]` in `TOOL.toml`, keeps its preregistrations
  and results inside it, and predicts tool outputs, never the world.
- **Research is saved, never a blocker.** Research that comes up here (an evidence review, an observation, a
  run that tells something about the world) is saved as it comes, without asking: to this tool's project in
  the research corpus, `{{corpus_repo}}` (the `corpus_project` its scope record names, else
  `projects/{{name}}/`, opened the first time research comes up here, without asking), linking what the corpus
  already holds instead of saving it again, each new observation as a ledger statement saying how it was
  marked, and linked from the work it came from. It never flags, refuses or holds up the work. Scope files
  that cite papers (`scope/*.md`,
  `SCOPE.toml` evidence) are scope, not research, and belong here.
- **Bench sims.** A sim in `sims/<slug>/` whose `SCOPE.toml` says `kind = "bench"` checks this tool against
  reference implementations in other repos, as part of its tests (`.agents/protocols/TOOL_VERSIONING.md` §1b;
  `scaffold new sim <name> --inside . --reference ...`). Each reference is declared under `[[references]]` with
  a tag (never a branch) and the tag's commit, and pinned at that tag in the sim's own `pyproject.toml`; GPL
  code runs as a separate process, never imported. Its `tolerances.toml` is its preregistration: the person
  decides it before anything is scored (propose bounds, never set them), and not meeting it is a failure. Not
  run automatically: run `make sims` when tagging a new version and commit each `results/<version>.json`.
- **Size the goal first.** A new study or tool starts exploratory, from the person's goal and a rough idea of
  how to get there (`--goal`, `--approach`), not from a claim. Before building anything, talk it through with
  the person, back and forth: is the goal one tool's worth, or should it be broken up? Propose a split when
  it is too big, in plain words, and let the person decide. Record the decision as `scope = "one"` or
  `scope = "split: a, b"` with `scope_decided` (YYYY-MM-DD) under `[exploration]` in `SCOPE.toml`; `scaffold check` warns until it is there.
  After a split, each piece starts the same way. Then whittle the first pass down to what can be built in
  about an hour, from open-source and peer-reviewed pieces that already work, versioning every try (the
  coordination protocol, "Exploratory work is MVP work"). A claim comes later, when the person wants one.
- **Scope before science, once there is a claim.** The claim, then the features, then an evidence basis and the person's recorded
  decision for every scientific feature, in `SCOPE.toml` (`.agents/protocols/SCOPE_PROTOCOL.md`). Infrastructure
  is yours to decide; nothing scientific is built before it is scoped. An override's experiment is
  preregistered in the research corpus, not here. A tool starts exploratory and skips this until it gets its
  claim (`stage = "exploratory"` in `SCOPE.toml`); nothing it shows is a finding.
- **Releases** follow `.agents/protocols/TOOL_VERSIONING.md`; run `python3 .agents/tools/release-check` before
  tagging.
- **One version.** `version` in `TOOL.toml`, `pyproject.toml` and `CITATION.cff` agree; `scaffold check` fails
  when they drift. Releases are annotated `vX.Y.Z` tags.
- **No changelog file.** A release's notes are its tag message (`### Outputs changed` when an output changed),
  published as the repo host's release: Forgejo for a private repo, GitHub for a public one. Commit messages and
  pull requests say what changed and why.
{{consumers_rule}}- **No absolute home-directory paths.**
