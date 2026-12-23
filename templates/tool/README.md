# {{name}}

**Kind:** tool · **Stage:** SKETCH

**What it does.** {{job}}

A tool in the sense of the [study protocol](https://github.com/polarizetech/scientific-research-scaffold/blob/main/PROTOCOL.md):
it does a job for the studies and sims that use it, and holds no research of its own. A number produced
with it is a finding of the repo that produced it, recorded there against the release it used. Comparisons of
this tool with other tools, if any, are units under `sims/` and `datasets/`, an extension of its tests;
its bench sims (`kind = "bench"`, run with `make sims` when tagging a version) check it against reference
implementations pinned by tag.

| | |
|---|---|
| `TOOL.toml` | the manifest: job, stage, version{{consumers_readme}} |
| releases | annotated `vX.Y.Z` tags: the tag message is the release notes (`### Outputs changed`: anything a consumer relies on), published as the host's release |
{{design_readme}}