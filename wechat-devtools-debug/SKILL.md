---
name: wechat-devtools-debug
description: Recover and debug WeChat Developer Tools for UniApp or WeChat Mini Program projects. Use when the user asks to inspect or operate 微信开发者工具, debug mini program white screens, stale compile errors, stuck hot reload, pages not registered, repeated runtime errors after recompiling, or says that closing and reopening the first mini program project fixes the issue.
---

# WeChat DevTools Debug

## Core Habit

Treat WeChat Developer Tools as stateful and occasionally stale. A white screen or repeated runtime error after recompiling is not always a code regression.

When debugging:

1. Inspect Console and Network first when the app is rendering normally.
2. If the simulator is white, the page says it is not registered, or recompiling keeps showing the same impossible error, suspect a bad DevTools session.
3. Recover the session before over-editing code.

## Recovery Workflow

Use Computer Use for app interaction when available.

1. Bring `微信开发者工具` to the front.
2. Note the visible error if useful, but do not keep chasing it if the tool is in a stale white-screen state.
3. Quit or close WeChat Developer Tools.
4. Reopen WeChat Developer Tools.
5. From the mini program project list, open the first project.
6. Let it recompile from a fresh session.
7. Re-check Console and Network after the page is actually registered and visible.

This reset is especially appropriate when you see symptoms like:

- Simulator remains blank after compile.
- `Page ".../index" has not been registered yet.`
- `Component is not found in path "wx://not-found"` after hot reload.
- Runtime stack traces point into generated `WASubContext`, `WAServiceMainContext`, or minified `app.js` without a stable source line.
- A previously fixed error keeps reappearing after a successful build.

## Debugging Discipline

Separate three classes of failure:

- **Real code or protocol error**: Reproducible after a fresh DevTools session. Fix code.
- **DevTools stale state**: Disappears after closing DevTools and opening the first project from the project list. Report it as tool state, not app behavior.
- **Build/watch issue**: Command-line build succeeds, but DevTools dev window is stale. Prefer restarting DevTools or the UniApp dev server before editing unrelated files.

For WebSocket issues:

1. Check Network WS handshake status.
2. If handshake is `101 Switching Protocols`, inspect WS messages and Console before calling it a connection failure.
3. Compare default app flow with any manual test panel flow for URL, auth, ticket, secret, and action values.

## Validation

Prefer a lightweight command-line check in parallel with DevTools:

```bash
pnpm eslint <changed-files>
pnpm build:mp-weixin
```

If `pnpm build:mp-weixin` completes but DevTools still shows a white screen, reset DevTools as above.
