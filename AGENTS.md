<!-- AI workflow template: 1.1.1 -->

# Repository instructions

## Session Initialization

- Read PROJECT_STATE.md. Verify the active Git branch and working tree before changing files. Treat the checked-out source and Git history as authoritative.
- Follow branch-specific instructions and report discrepancies between documentation and implementation.

## Project and Conventions

- This is a standalone Cobalt port for LG webOS. See README.md for the runtime version, build entry points and supported devices. Native Starboard integration lives in `cobalt-platform/`, upstream patches in `cobalt-patches/`, injected JavaScript and tests in `webapp/`, and packaging helpers in `scripts/`.
- Use English for documentation, code comments, developer-facing text and commit messages. Communicate with the user in Hungarian and preserve existing UI localization.
- Hungarian caption work uses YouTube's own subtitle service. Preserve stock CC, source tracks, other languages and playback. Google Translate fallback and DeepL integration are outside the approved scope. Ask before adding a required dependency.
- Keep the original application version for Hungarian test builds and append `-hu-subs` before `.ipk` in the original filename.

## Execution Efficiency

- Inspect relevant files once, keep changes scoped, and reuse existing patterns. Avoid unsolicited refactors, dependencies and features.
- Run targeted validation and all required checks. Keep updates concise.

## Model and Reasoning Recommendations

- Assess complexity before implementation. Recommend a lighter model or lower reasoning for routine work, or stronger reasoning for complex debugging, when useful. Briefly explain the recommendation.
- Pause and report concrete blockers after repeated failures. Avoid speculative changes, unconfirmed model-switch claims, and invented usage or context statistics.

## Session Lifecycle and Completion

- Continue related work and flag stale or conflicting context. Recommend a fresh session for unrelated objectives or unreliable context.
- End implementation tasks with a concise status, changed files, validation, limitations, and a model or reasoning recommendation when useful. Include one session recommendation: CONTINUE, NEW SESSION, or CLOSE.
- Preserve the handoff in PROJECT_STATE.md. Closing a session does not authorize release.

## Testing and Release Workflow

- Before pushing a build for user testing through an existing version-based update mechanism, increment its version according to project conventions so installed copies detect the update. Documentation-only changes must not bump application versions; this does not authorize a stable release.
- If the project has designated testing and main branches, implement, validate, commit and push to testing first. If another branch is active, report it and request approval before switching. After the testing push, report the commit, checks, remaining verification and simplest existing test method, then wait for release approval.
- Without a designated testing branch, follow the established feature-branch workflow. Keep experimental changes off main. Request explicit approval for new branches, beta versioning, CI/CD changes, additional test infrastructure or opening a PR. Avoid force pushes and preserve unrelated work.
- Use `npm ci` and `npm test` in `webapp/` for web changes. Use relevant existing native and packaging tests, verify any resulting IPK, and report behavior that needs a TV test.
- Publishing to main, deploying to production or creating a stable release requires explicit approval for the completed change. An unambiguous “mehet” after handoff suffices. Manual user testing is optional and may only be reported when confirmed.
- After approval, follow the existing release, versioning, changelog and branch synchronization procedures. Preserve unrelated experiments on testing and independent branches.

## Documentation Maintenance

- Update PROJECT_STATE.md for significant decisions, milestones, blockers and handoffs. Update AGENTS.md for permanent rules.
- Keep both concise. Remove stale and duplicate content. Omit secrets, sensitive personal information and chronological logs.

## Cross-AI Compatibility

- These two files are canonical and provider-independent. Support manual initialization without external memory.
- Preserve existing AI-specific files and report conflicts. Create or maintain no separate AI memory or instructions without explicit approval. Use a minimal reference if one is needed.
