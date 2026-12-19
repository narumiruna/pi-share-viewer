# pi-share-viewer

Self-hosted viewer for Pi session Gists, with responsive navigation, message links, JSONL downloads, interactive Mermaid diagrams, and KaTeX math. Rendering runs locally in the browser; no Pi extension is required.

## Usage

Requires Pi (export profiles tested for `0.85.0` and `1.5.2`), [GitHub CLI](https://cli.github.com/) authenticated with Gist access, and an HTTPS deployment of this viewer.

Set the viewer URL before starting Pi, then run `/share`:

```bash
export PI_SHARE_VIEWER_URL="https://viewer.example.com/session/"
pi
```

Keep the trailing `/`. Shared links use `/session/#<gist-id>`. This setting affects only Pi's GitHub Gist fallback; an available, authenticated Radius provider takes precedence.

> Secret Gists are unlisted, not private. Review sessions for credentials, code, and other sensitive content before sharing. Anyone with the URL can read them.

## Deploy

1. Push this repository to GitHub.
2. Under **Settings → Pages → Build and deployment**, select **GitHub Actions**.
3. Push to `main` or run the **Deploy GitHub Pages** workflow.
4. Set `PI_SHARE_VIEWER_URL` to `https://<owner>.github.io/<repository>/session/`, or your custom domain's `/session/` path.

The deployment workflow handles the GitHub Pages base path automatically.

## Development

Requires Node.js **24.15.x or later 24.x, or 26+**, and npm **11+**. Browser tests use Playwright Chromium; install it after dependencies.

```bash
npm ci                    # Install dependencies and Git hooks
npx playwright install chromium # Install the browser for E2E tests
npm run dev               # http://localhost:5173/
PATH="$PWD/node_modules/.bin:$PATH" ./scripts/pre-commit.sh
npm run check             # Check lint and formatting without changes
npm test                  # Unit tests
npm run typecheck         # TypeScript checks
npm run build             # Production build
npm run test:e2e          # Playwright browser tests
```

The pre-commit hook runs `./scripts/pre-commit.sh`. The script directly runs `biome migrate --write`, `biome check --write src`, and `biome format --write src`. Husky adds `node_modules/.bin` to `PATH`; the manual command above does the same. Review and stage any configuration changes and source fixes; the script does not stage files.

Tests, type checks, and builds run separately in CI and the deployment workflow, not in the hook. `npm run check` runs read-only Biome checks across the build code, source, tests, and listed root configuration files. `npm ci` installs dependencies; the combined `npm run ci` script was removed.

The `minimatch` and `semver` overrides in `package.json` apply security fixes without downgrading the Pi coding agent. Remove each override when the agent requires a patched version.

HTML entries are in `src/index.html` and `src/session/index.html`; static assets are in `public/`. Open `/session/#<gist-id>` to view a session locally. Production output is in `dist/`. E2E tests use a local Pi export and mocked GitHub requests, not real Gists. The test configuration passes `--ozone-platform=wayland` in WSL. Automated browser tests cover Chromium. Physical touch devices, screen readers, Firefox, and Safari remain unverified.

Optional acceptance review belongs to the project owner or tester: use the browser-test results and local captures to check those environments when needed. Record findings before claiming support; this review is not a prerequisite for the automated coding checks.

Diagram camera behavior comes from `@narumitw/diagram-viewer/core`. This viewer still owns Mermaid rendering, the sandbox and resource limits, diagram controls, styling, and SVG/PNG exports. No remote renderer or package stylesheet is loaded.

Math parsing and session styling recognize the tested export profiles in `src/math-inject.ts`. The bundled library order and all four Markdown call sites must match before the viewer installs these enhancements. Unknown profiles keep Pi's original rendering and readable formula source. The hook preserves the current export's CJK emphasis handling.

The camera adapter keeps wheel and keyboard shortcuts available on the viewer's selectable SVG nodes, while leaving nested native controls alone. Camera calculations and gesture state remain in the shared package.

## Session controls

- The session keeps Pi's original interaction model: **System Prompt** expands from its preview, **Available Tools** stays visible, and Pi's header, thinking, tool, search, branch, and navigation controls behave as they do on `pi.dev/session`.
- The viewer applies a higher-contrast palette and more readable Markdown typography without replacing Pi's controls or changing which session content is visible.
- Diagrams open fitted to the full **Overview**. Use **Use readable view** for legible label sizes; cropped diagrams remain reachable with arrow keys or fullscreen. Fullscreen supports one-finger pan and two-finger pan/zoom, while inline touch gestures continue to scroll the page. Source, copy, reset, and export controls are directly available in the toolbar; style and tracing depend on the diagram type.
- Formula source is available from the **Formula source** control. **Copy LaTeX** copies the original delimited expression. Wide display formulas show local scroll guidance and can be focused for keyboard scrolling.
- The readable base session appears before optional Mermaid and KaTeX assets finish loading. If an optional asset fails, the source remains readable and **Retry enhancements** retries it without replacing the session frame or resetting the current view.

## Security and limits

- Untrusted sessions run in a sandboxed iframe with network requests blocked. The parent normally fetches Gists through GitHub's unauthenticated API. On an API rate limit, an isolated iframe reads GitHub's JSONP embed metadata to discover the owner, then the parent downloads `session.html` from the raw Gist endpoint. The embed script cannot access the viewer or session frame. If the fallback also fails, **Retry session** remains available.
- Mermaid and KaTeX assets are bundled; diagrams, math, and SVG/PNG exports use no rendering service.
- Session downloads have no viewer-defined file-size or elapsed-time limit; GitHub's Gist and API behavior remains the upstream boundary. Fallback embed metadata discovery times out after ten seconds. Mermaid output is limited to 50 diagrams, with 100,000 source bytes and a five-second render deadline per diagram. Invalid diagrams or formulas retain their source.
- No backend, OAuth, or Gist management is included. Delete shared content with `gh gist delete <gist-id>`.

## License

AGPL-3.0-only. See [LICENSE](LICENSE).
