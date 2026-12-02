# Source-only merge-conflict observer adoption

## Scope and source

This caller applies to `edithatogo/feynman` on `main`, starting from commit
`e9afba5e017c3fcb46e88e9d49671ab621566b5f` (tree `be1715d1c555884e528be1eec3de5f50aa92f103`).
This is the repositories-with-other-open-PRs rollout cohort; that retained census
classification is not a fresh assertion that every current PR is conflict-free.

This fork-specific infrastructure addition leaves the research CLI, Pi subagents, bundled prompts/skills, provider setup and releases unchanged. It does not invoke a research workflow or external model/provider. The repository agent contract permits a focused one-shot change without modifying the shared lab notebook.

Both the reusable workflow reference and `standards_revision` select
`edithatogo/repository-standards@815472862ddc38564816363f1d7d98a9a83306dd`.
The selected `.github/workflows/reusable-merge-conflict-reconcile.yml` has Git blob
`8f05c4e0f48445c1c45da0027a9f3541a2dd49f2` and SHA-256
`6d88a693cd681cbe03b426679deb68c1b780948c87e8467931eca636a46c90a4`.

The caller grants only `contents: read` and `pull-requests: read`, with no local
checkout or steps and no inherited secrets. The shared job checks out its fixed
central source with credential persistence disabled. It may acquire bounded
public Git objects and construct at most two isolated proposals per invocation;
its actual job timeout is 12 minutes. Repository/PR writes, merges, model
execution and automatic acceptance are not authorized.

PR events, pushes to the actual default branch, eligible workflow wake-ups,
daily checks and manual invocation request reconciliation. The self-loop guard
excludes the three central reconciliation workflow names. Serial GitHub
concurrency may coalesce pending events; it does not guarantee an independent
run for every event.

## Ownership and qualification

The complete current open-PR file lists were checked: #4 (`ad52afeeb099`).
Neither new path overlaps those PRs. No existing workflow, native source,
shared governance file, setting or test gate is changed.

The proposed caller passed actionlint 1.7.12 and Zizmor 1.31.1 with
`--offline --persona pedantic`. Exact canonical source/caller checks and 16
negative controls rejected altered source refs/inputs, write permissions,
inherited secrets, caller execution, unbounded timeouts, weakened serialization
or event guards, wrong branches, duplicate YAML keys and unsafe shared checkout
settings. The actual shared source bytes and 12-minute bound were verified.
The exact two-file additive diff and whitespace are checked before handoff.

The documented npm test, npm run typecheck and npm run build commands passed on Node 24.22.3 / npm 11.19.1; the test suite ran 151 cases with zero failures/skips. Dependencies were installed from the existing lockfile with lifecycle scripts disabled, and the repository preinstall version guard was run separately. Node 24 is inside the declared supported range; the preferred Node 22 environment was not exercised. Tests use a task-specific synthetic runtime home and no provider credentials. No website build or provider/model execution was performed. Final published-head checks and receiving-main observer evidence remain required.

## Integration

- [x] Prepare the reviewable caller and source qualification evidence.
- [ ] Recheck the current base, path ownership and applicable checks on the published PR.
- [ ] Integrate through the normal repository process after required checks pass.
- [ ] Observe a receiving-default-branch run before reporting deployment complete.

Rollback removes this new caller. No installation on a user computer or upstream
fork is implied. Existing application, data, release and security owners retain
their authority.

## Applicable source context

[AGENTS.md](https://github.com/edithatogo/feynman/blob/e9afba5e017c3fcb46e88e9d49671ab621566b5f/AGENTS.md)

[CONTRIBUTING.md](https://github.com/edithatogo/feynman/blob/e9afba5e017c3fcb46e88e9d49671ab621566b5f/CONTRIBUTING.md)

[README.md](https://github.com/edithatogo/feynman/blob/e9afba5e017c3fcb46e88e9d49671ab621566b5f/README.md)

[package.json](https://github.com/edithatogo/feynman/blob/e9afba5e017c3fcb46e88e9d49671ab621566b5f/package.json)

[.github/workflows/privacy-secrets.yml](https://github.com/edithatogo/feynman/blob/e9afba5e017c3fcb46e88e9d49671ab621566b5f/.github/workflows/privacy-secrets.yml)
