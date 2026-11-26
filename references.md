# Engineering References

This file contains deeper guidance referenced by `SKILL.md`. Load only the sections relevant to the current task.

## 1. Frontend and UI engineering

### Start with the user's flow
- Identify the primary user, task, entry point, and success state.
- Map the main path and important alternate paths before designing components.
- Keep the interface focused: primary action first, secondary actions visually quieter.
- Use clear labels and familiar interaction patterns. Avoid controls whose purpose is only conveyed by an icon unless the icon is unambiguous and has an accessible name.

### Visual quality
- Use a consistent spacing scale, type scale, color roles, radii, and elevation.
- Establish hierarchy through alignment, grouping, whitespace, and typography rather than excessive decoration.
- Ensure text/background contrast and visible focus states.
- Use responsive layouts that adapt to narrow screens; do not merely shrink desktop UI.
- Avoid arbitrary gradients, shadows, borders, and animation when they do not improve comprehension.
- Respect reduced-motion preferences where relevant.

### States and accessibility
For interactive features, consider:
- initial and loading;
- success;
- empty;
- validation error;
- network/server error;
- disabled or permission-denied;
- offline or retry state.

Use semantic elements, associated labels, logical heading order, keyboard navigation, focus management for dialogs, and meaningful alt text. Do not communicate status by color alone.

### Component design
- Search for an existing component before creating another.
- Keep components cohesive and avoid giant components with unrelated responsibilities.
- Extract shared components only when there is real reuse or a clear consistency benefit.
- Keep styling close to the project's existing conventions.
- Avoid creating a design system for a tiny feature unless the project already has one.

## 2. Backend, APIs, and data

### Boundaries
- Treat browser/client input as untrusted.
- Validate shape, type, size, and allowed values on the server.
- Authorize every protected operation server-side; hiding a button is not authorization.
- Return useful errors without leaking stack traces, secrets, internal paths, or sensitive records.

### Data and persistence
- Inspect existing schema, migrations, indexes, and access policies before changing data models.
- Prefer backward-compatible migrations when practical.
- Consider nullability, uniqueness, concurrency, pagination, sorting, and deletion behavior.
- Make writes idempotent where retries may happen.
- Avoid destructive migrations or bulk data changes without explicit approval and a recovery plan.

### API design
- Keep request/response contracts consistent.
- Use appropriate status codes and predictable error shapes.
- Add pagination and filtering for potentially large collections.
- Set timeouts and handle transient failures.
- Do not expose service-role keys, private API keys, database passwords, or privileged tokens in frontend code.

### Authentication and authorization
- Distinguish authentication (who the caller is) from authorization (what they may do).
- Apply least privilege and verify ownership/tenant boundaries.
- Never trust user IDs supplied by the client without checking them against the authenticated identity.
- Avoid logging access tokens, refresh tokens, session cookies, or credentials.

## 3. Browser runtime, modules, hosting, and media

### Inspect before assuming
Confirm:
- runtime and version;
- package manager and lockfile;
- CommonJS, ESM, or mixed module mode;
- start command and process manager;
- static root and routing fallback;
- build output and deployment directory;
- environment variable names and where they are injected.

Do not assume `index.html` must live in `/public`. Some hosts serve a root-level file; others require a configured output directory. Follow the actual host and project configuration.

### ESM and CommonJS
- Check `package.json` `"type"`, file extensions (`.js`, `.mjs`, `.cjs`), and imported dependency formats.
- Do not rename files blindly. Update import/export syntax and scripts consistently.
- Check dynamic imports, `__dirname`/`import.meta.url`, JSON imports, and test tooling when converting module formats.
- Verify the real start command after conversion.

### Static hosting and routing
- Check whether the host serves the repository root or a configured directory.
- Ensure asset paths work from nested routes and deployed base paths.
- Configure SPA fallback only when the app actually needs it.
- Check MIME types for JavaScript modules, WASM, fonts, and media.
- Confirm cache headers do not pin stale HTML or mutable assets.

### CORS, iframe, and media
- A URL opening directly does not prove it can be loaded cross-origin or inside an iframe.
- Check CORS response headers, CSP (`frame-ancestors`), `X-Frame-Options`, authentication requirements, hotlink restrictions, and content type.
- Distinguish the media file from an HTML watch/player page.
- Check browser autoplay policy: audio with sound often requires a user gesture.
- Provide graceful fallback when an external media source blocks embedding.
- Do not bypass access controls or platform restrictions.

### Three-dimensional browser applications
- Inspect the existing renderer, scene, camera, controls, asset pipeline, and render loop before changing them.
- Keep scene setup, world/game logic, input, UI overlay, and asset loading responsibilities clear.
- Consider mobile GPU limits, draw calls, texture sizes, geometry complexity, frame pacing, and device pixel ratio.
- Dispose of GPU resources when objects are removed.
- Use loading progress and graceful handling for missing assets.
- For 3D worlds, model coordinates and transforms consistently; do not mix coordinate conventions casually.

## 4. Anti-duplication and repository hygiene

Before adding a file, component, route, function, endpoint, dependency, or configuration:
1. Search the repository for equivalent names and behavior.
2. Inspect likely existing implementations and their callers.
3. Decide whether to reuse, extend, consolidate, or create new.
4. If creating new, explain why existing code is insufficient.

Watch for:
- duplicate components with slightly different names;
- repeated API calls or data transformations;
- multiple competing config files;
- duplicated event listeners and render loops;
- stale assets and unused dependencies;
- copy-pasted validation or authorization logic.

Do not merge code solely because it looks similar: preserve genuinely different domain behavior. Prefer a single source of truth for shared constants and contracts.

A safe duplicate check is a signal, not proof. Similar text can be intentional; exact duplicates can be legitimate generated/vendor files. Review candidates before deleting anything.

## 5. Debugging and testing

### Reproduce first
- Capture the exact error, command, environment, and expected versus actual behavior.
- Identify the smallest reproducible path.
- Determine whether the failure is deterministic, environment-specific, or intermittent.
- Check recent changes and logs without exposing secrets.

### Find the cause
- Follow the failing path from entry point to the failing operation.
- Separate symptoms from root causes.
- Change one relevant variable at a time when practical.
- Avoid speculative patches that suppress the error without fixing the cause.

### Verification ladder
Use the narrowest useful checks first, then broaden:
1. syntax/import check;
2. focused unit or component test;
3. integration test;
4. lint/type check;
5. production build;
6. manual browser/device smoke test;
7. deployment verification, if authorized and available.

After fixing a bug, test the original failure path and nearby regression risks. If a test cannot run, say why and what remains unverified.

### Useful final diagnosis format
- **Cause:** evidence-supported explanation.
- **Fix:** specific change.
- **Verification:** exact command/test and outcome.
- **Remaining risk:** what could not be tested.

## 6. Security and performance

### Security checklist
- No secrets committed or shipped to the browser.
- Validate and authorize server-side.
- Escape or safely render untrusted content.
- Use parameterized database queries.
- Apply CSRF protections where relevant.
- Restrict upload type, size, and storage permissions.
- Avoid unsafe deserialization and shell command construction.
- Use secure cookie flags and HTTPS in production.
- Keep dependencies maintained and review new packages.
- Do not weaken authentication, CORS, CSP, or access policies merely to make a test pass.

### Performance checklist
- Measure before optimizing when possible.
- Avoid unnecessary dependencies and large bundles.
- Lazy-load expensive routes and assets when appropriate.
- Cache only with clear invalidation rules.
- Paginate large data sets.
- Avoid repeated network calls and N+1 queries.
- Clean up listeners, timers, subscriptions, and GPU resources.
- Optimize images, fonts, and 3D assets for target devices.
- Prefer responsive feedback over blocking the entire interface.

## 7. Context, planning, and agent workflows

### Preserve useful context
For longer tasks, maintain a compact working summary:
- project goal and constraints;
- detected stack and actual run/build commands;
- important architecture and file locations;
- decisions made and why;
- changes completed;
- tests run and outcomes;
- blockers and next step.

Do not repeatedly rediscover settled facts. Re-check facts that may have changed, such as branch state, dependencies, deployment configuration, and current errors.

### Use subagents selectively
Delegate bounded tasks with explicit inputs and outputs, such as:
- review the UI against a checklist;
- inspect a suspected bug path;
- audit a diff for security risks;
- compare two architecture options.

Do not delegate vague tasks like “improve everything.” Give each reviewer the relevant files, scope, and expected report. The primary engineer remains responsible for reconciling findings and verifying changes.

### Parallel work
Parallelize independent research or review. Avoid simultaneous edits to the same files unless ownership and integration are explicit. Agree on file boundaries and interfaces before splitting implementation.

### Research quality
Prefer official documentation for APIs, runtimes, and platform behavior. Check version relevance. Use issue threads and community posts as clues, not unquestioned truth. Cite or link sources when the user asks for research or when external facts materially affect the recommendation.

## 8. Git, releases, and common gotchas

### Before changing Git state
- Check branch, working tree, remotes, and recent commits.
- Do not overwrite user changes.
- Do not force-push, reset, rebase shared history, delete branches, or change repository visibility without explicit permission.
- Stage only intended files; inspect the staged diff before committing.

### Commits and releases
- Use clear, scoped commit messages.
- Verify the commit exists before reporting its hash.
- For tags/releases, confirm versioning conventions and release notes.
- Do not claim deployment succeeded because a commit was pushed; verify the deployment separately.

### Repository/API permission errors
When an integration returns 401/403:
- distinguish account identity from app/token permissions;
- inspect the exact endpoint and operation that failed;
- check repository access, organization policy, app installation, token scopes/permissions, and branch protection;
- compare read permission with write permission instead of assuming one implies the other;
- do not repeatedly retry an unchanged authorization failure;
- report the exact failure and the permission or configuration that needs checking.

### Common gotchas
- A successful OAuth login does not guarantee every repository operation is authorized.
- A displayed repository permission is not always proof that the integration token has the same permission.
- A raw file URL does not install a multi-file skill package or load companion references automatically.
- A successful local build does not prove production hosting works.
- A file existing in a ZIP does not prove the deployed app serves it.
- A media URL opening in a browser does not prove iframe playback is allowed.
- A package manager install succeeding does not prove the app starts with the configured command.
- Never invent paths, URLs, IDs, hashes, or tool results.
