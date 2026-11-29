# Provenance of the four frames

Rendered from pull request #1566 at head `3e50f5ef5c58ad3fd1241bd72ddce9bd3dcb388e` (base `4fce7168`).

- **Harness.** The desktop sources are bundled with esbuild and mounted in Chromium
  (Playwright). The page renders the app's own `SettingsModal` + `ModelForm` and loads
  the app's own stylesheets (`apps/desktop/src/styles/index.css`), so the dialog, type scale
  and spacing are the component's, not a drawing.
- **What is stubbed.** Only `apps/desktop/src/api/models.ts`: `testModel` answers the way
  the API does for an unreachable endpoint - `{ ok: false, category: "network", message:
  "Could not connect to model provider; support is unknown" }`. No network is used.
- **before / after.** `after` bundles this head's sources; `before` bundles the same harness
  with `ModelForm.tsx`, `text.ts`, `text/{zh,en}.ts` and `styles/design.css` taken from the
  base commit `4fce7168`, so the only difference between the two images is this change.
- **Settings.** Viewport 1500x950, device scale factor 1, same fixture (base URL
  `https://offline.invalid/v1`, model `demo-model`), the dialog screenshotted at its own size.
