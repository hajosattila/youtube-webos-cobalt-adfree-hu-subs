<!-- AI workflow template: 1.1.2 -->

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

- Assess task complexity. Recommend a different model or reasoning level only when materially useful; do not interrupt routine work or acknowledgements for model changes.
- Pause and report concrete blockers after repeated failures instead of making speculative changes.
- Never claim unconfirmed model switches or invent token, quota, or context statistics.

## Session Lifecycle and Completion

- Continue clearly requested work without unnecessary confirmation. Ask only about genuine blockers or consequential ambiguity; do not invent new tasks.
- At task completion, briefly report status, changed files, validation, limitations, and model/reasoning advice if useful.
- CONTINUE, NEW SESSION, and CLOSE are advisory status labels, not commands or approval requests. Do not require the user to repeat them. Recommend a fresh session for unrelated objectives or unreliable context, not length alone.
- Preserve necessary handoff state. Session closure never authorizes release.

## Testing and Release Workflow

- On the existing non-production development branch selected or designated for the task, implement, validate, commit and push in-scope changes without separate approval. Use the established development branch when appropriate; switch to a clearly designated existing branch only when safe, otherwise ask. Preserve independent tracks and unrelated work.
- Before pushing changes for user testing through an existing version-based update mechanism, increment the version according to project conventions and verify the update target. Documentation-only changes must not bump application versions.
- After a development push, report the commit, version if applicable, checks, limitations and the simplest test method. Continue remaining requested work without waiting for release approval; manual user testing is optional unless project rules require it, and must not be claimed unless confirmed.
- Publishing application changes to main, production, or a stable release requires explicit approval for that destination and change (e.g. "mehet main-be"). Plain "mehet", routine acknowledgements and session labels are not release approval. Explicitly requested documentation-only pushes do not authorize an application release.
- If only main exists, follow the established workflow: prepare and validate changes locally, and obtain release approval before publishing application changes. Do not create branches automatically.
- After release approval, follow the existing project-specific versioning, changelog, and synchronization rules. Preserve unrelated experimental changes.
- Do not introduce beta versioning, new branches, CI/CD workflows or additional testing infrastructure without explicit approval. Use existing checks and report their limitations.
- Record pending releases and relevant commits and verification limits in PROJECT_STATE.md at necessary handoffs.

- Follow the established feature-branch workflow; keep experimental changes off main. Request explicit approval before opening a PR. Avoid force pushes and preserve unrelated work.
- Use `npm ci` and `npm test` in `webapp/` for web changes. Use relevant existing native and packaging tests, verify any resulting IPK, and report behavior that needs a TV test.

## Documentation Maintenance

- Update PROJECT_STATE.md for significant decisions, milestones, blockers and handoffs. Update AGENTS.md for permanent rules.
- Keep both concise. Remove stale and duplicate content. Omit secrets, sensitive personal information and chronological logs.

## Cross-AI Compatibility

- These two files are canonical and provider-independent. Support manual initialization without external memory.
- Preserve existing AI-specific files and report conflicts. Create or maintain no separate AI memory or instructions without explicit approval. Use a minimal reference if one is needed.
