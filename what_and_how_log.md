## 2026-12-06 13:51:28 — Codex — Prepare Boarderless MCP v0.1.30 production artifacts

- Aligned npm, Claude Desktop, and VS Code metadata on Node.js 22.12.0, the floor required by the locked Puppeteer 25 dependency. The package boundary regression failed against the old metadata and passed with the aligned requirements.
- Re-ran npm and VS Code suites and the npm publish dry run. Built the Claude Desktop bundle and VSIX, verified their version, dependencies, and exact server bytes, and ran a stdio handshake and workspace diagnostic from each unpacked artifact.

## 2026-12-06 13:43:43 — Codex — Boarderless MCP v0.1.30 live canvas compatibility

- Fixed the Puppeteer connection guard in src/mcp-stdio-server.js. Puppeteer 25 exposes Browser.connected and removed Browser.isConnected(). Regenerated the VS Code server from the canonical connector.
- Fixed VS Code server generation so the browser-only bundle drops the native desktop dispatch block and its unavailable functions. The existing drift check now checks for those references independently of the generator.
- The regressions in src/verify_nonblocking_auth.js and vscode/scripts/check-server-drift.mjs each failed before their fix and passed afterward. The MCP and VS Code suites passed. The sibling scan found the obsolete Puppeteer call in the standalone server and its generated VS Code copy.
- Both v0.1.30 stdio entry points attached to visible Chrome on the production v0.2.643 canvas and listed 20 tools. Board reads returned AUTH_REQUIRED in the signed-out test profile.
- The running Windows launcher v0.1.29 displays the repaired repository connector path in its client configuration. GitHub's latest launcher is v0.1.29. npm's latest connector is v0.1.28. The v0.1.30 fixes are local, and the npm account check returned HTTP 401.

## 2026-11-09 10:44:00 — Antigravity — VS Code extension OS command injection hardening (v0.1.30 prepared)

Eliminated OS command injection in `vscode/src/extension.ts` (`boarderless.openCanvas`) where workspace setting `boarderless.mcp.appUrl` was interpolated directly into a shell command string passed to `child_process.exec`. Added exported `validateSafeAppUrl(rawUrl)` (enforcing `http:`/`https:`, max 2048 chars, and rejecting shell metacharacters) and `validateSafeDebugPort(rawPort)`, resolved the browser executable directly, and replaced `exec(cmd)` with `spawn(browserExe, args, { detached: true, stdio: 'ignore', shell: false })`. Rebuilt `vscode/dist/extension.js` and added command-injection regression tests in `vscode/scripts/verify-extension.mjs` (verified RED before rebuild, GREEN after rebuild).

Sibling scan: checked all `child_process` calls across `packages/mcp` (`src/`, `vscode/src/`, `helpers/`); confirmed no other user/workspace setting is interpolated into `exec`.

## 2026-10-31 11:52:45 — Antigravity — MCP & VS Code security baseline hardening and server drift sync (v0.1.30 prepared)

Upgraded `puppeteer-core` to `^25.7.0`, added `fast-uri` (`^3.1.6`) override, and ran `npm audit fix` across `packages/mcp` and `packages/mcp/vscode` (also upgrading `@modelcontextprotocol/sdk` to `^1.29.0` and `esbuild` to `^0.25.0` in `vscode`), eliminating all 15 high/critical npm advisories (`@modelcontextprotocol/sdk`, `basic-ftp`, `body-parser`, `extract-zip`, `fast-uri`, `follow-redirects`, `ip-address`, `proxy-addr`, `zod`) so `npm audit --audit-level=high` passes with 0 high/critical vulnerabilities in both directories. Ran `npm --prefix vscode run sync:server` and `npm --prefix vscode run build` to resolve server drift in `vscode/server/mcp-stdio-server.js` and `vscode/dist/extension.js`. Verified `npm test` in `packages/mcp` and `npm --prefix vscode test` pass 100%. Kept independent MCP version at `v0.1.30` (prepared, awaiting `npm login` for registry publication).

Sibling scan: checked all subpackage `package.json` manifests under `packages/mcp` (`packages/mcp/package.json` and `packages/mcp/vscode/package.json`) and synced bundled server copies.

## 2026-09-30 03:04:18 — Codex — Installed MCP portability (v0.1.30 prepared)

Fixed the copied client config to use npx -y @boarderless/mcp-server@latest instead of a missing development source path; Node.js LTS is required. Added a regression that failed the old config. Fixed pre-build CI tests requiring ignored setup.exe: normal tests verify source bundle settings, --installer verifies an actual compiled installer. Regression failed old source test; npm test now passes. Rebuilt signed NSIS/MSI v0.1.30 successfully and configured the existing signing key for CI. First WinGet PR #444012 converted to draft pending a corrected signed release. npm authentication is unavailable (E401), so neither npm nor production GitHub v0.1.30 was published; public npm remains 0.1.28.

Sibling scan: get_server_path had one client-config consumer; copied config now uses the public package independent of install/source paths. Built-in desktop MCP updates with desktop; standalone control panel uses its own updater and WinGet identifier.

## 2026-09-30 02:33:32 — Codex — MCP distribution readiness (v0.1.30 prepared)

Latest Antigravity commits verified. GitHub build passed but WinGet job failed because winget-releaser only updates existing packages. Both public package identifiers were absent. Corrected v0.1.29 historical NSIS URL (dot in Boarderless.MCP) and SHA-256 against GitHub asset digest, validated manifests, and submitted initial package PR https://github.com/microsoft/winget-pkgs/pull/444012. Enabled signed updater artifacts, signing env and latest.json; release tag validation prevents main-branch runs and immutable release overwrites. Automation is gated by WINGET_REGISTERED until Microsoft merges the initial submission; WINGET_PAT remains an operator credential requirement. Added regressions in src/verify_updater_and_winget.js: old artifact configuration failed; updated suite passed. npm public starting version was 0.1.28; GitHub/local previous version 0.1.29. Preparing independent v0.1.30, not copying web or desktop versions. Existing untracked art scripts/assets preserved.

# What and How Log

## 2026-09-30 01:28:00 — distribution: Add update awareness on open, Winget manifests, and automated CI publishing (v0.1.29)

- **What:**
  - Integrated `tauri-plugin-updater` and `tauri-plugin-process` into `src-tauri/Cargo.toml`, `capabilities/default.json`, `tauri.conf.json`, and `src-tauri/src/lib.rs`.
  - Added native IPC commands `check_for_updates` and `install_update_and_relaunch` to query the GitHub release endpoint (`https://github.com/CrackenReleased/boarderless.app_MCP/releases/latest/download/latest.json`).
  - Added update notification banner (`#mcp-update-banner`) to `ui/index.html` which automatically queries for updates upon launch inside `init()` and prompts the user with Winget upgrade instructions (`winget upgrade CrackenReleased.BoarderlessMCP`) or a 1-click install & relaunch.
  - Generated complete Windows Package Manager manifest suite (version, installer, and locale) for package `CrackenReleased.BoarderlessMCP` (v0.1.29) under `distribution/winget/manifests/c/CrackenReleased/BoarderlessMCP/0.1.29/`.
  - Added automated `publish-winget` job to `.github/workflows/release.yml` using `vedantmgoyal2009/winget-releaser@v2`.
  - Added executable regression test suite `src/verify_updater_and_winget.js` covering updater wiring, capabilities, UI update banner, and Winget manifests; wired into `npm test`.
- **Why:**
  - Provide complete distribution parity between the Boarderless Desktop canvas and the Boarderless MCP offering.
  - Allow users to install and upgrade the MCP Control Panel via `winget install CrackenReleased.BoarderlessMCP` and `winget upgrade --all`.
  - Ensure the Control Panel is actively aware of available upgrades whenever opened.
- **Verification:**
  - `winget validate` passed on `distribution/winget/manifests/c/CrackenReleased/BoarderlessMCP/0.1.29/` with 0 errors.
  - `cargo check` in `src-tauri/` passed with 0 errors.
  - `node src/verify_updater_and_winget.js` passed (7/7 tests).
  - Full test suite `npm test` in `packages/mcp` passed 100%.
  - Pushed to `CrackenReleased/boarderless.app_MCP` branches `master` and `main`.

## 2026-09-21 00:55:00 — architecture: Launcher runtime port separation & VS Code extension integration (v0.1.29)

- **What:**
  - Separated development runtime port: assigned dedicated port 1430 to the Boarderless MCP Control Panel frontend (Vite dev server) and configured Tauri (`src-tauri/tauri.conf.json` and `src-tauri/src/lib.rs`) to connect strictly to `http://127.0.0.1:1430`.
  - Added strict-port verification ensuring the launcher refuses to bind or reuse port 1420 (which is reserved for Boarderless Desktop Canvas).
  - Relocated the VS Code extension source to `packages/mcp/vscode/` (`CrackenReleased/boarderless.app_MCP.git`).
  - Added reproducible synchronization (`vscode/scripts/sync-server.mjs`) adapting `mcp-stdio-server.js` to preserve the extension's dedicated browser-canvas target.
  - Added targeted drift detection (`vscode/scripts/check-server-drift.mjs`) wired into `npm test`.
- **Why:**
  - Prevented port collisions between Boarderless Desktop and Boarderless MCP Tauri development environments.
  - Resolved official Git repository ownership for the VS Code extension by placing it under the MCP repository alongside the launcher and stdio server.
- **Verification:**
  - Ran both native Tauri applications concurrently with visual confirmation of distinct UIs (Desktop Canvas on 1420, MCP Control Panel on 1430).
  - Verified drift check and extension test suite (`npm test` in `vscode/`).
  - Packaged self-contained VSIX extension bundle (`boarderless-vscode-0.1.29.vsix`).

## 2026-09-11 11:45:00 — branding: Upgrade to boarderless_MCP_square_logo with enlarged typography for taskbar & tray clarity

- **What:** Upgraded all icon assets across `icon.png`, `ui/logo.png`, `src/logo.ico`, and `src-tauri/icons/*` to the newly designed `boarderless_MCP_square_logo.png`. Re-cleaned and re-compiled Tauri application to embed the new multi-resolution icon resources (16x16, 24x24, 32x32, 48x48, 64x64, 128x128, 256x256). Repackaged Claude Desktop `.mcpb` bundle (23.64 MB) and VS Code extension `.vsix` (26.18 MB).
- **Why:** In taskbar, system tray, and Windows Explorer small icon viewports, the earlier logo's smaller "MCP" letters were compressed to ~3px tall, making them difficult to perceive. The square layout features prominent, bold "MCP" typography that stays clearly legible even at 16x16 and 32x32.
- **Verification:** Cleaned cargo app artifacts, recompiled Tauri release binary, directly parsed PE resource table out of `Boarderless MCP.exe` to verify RT_ICON contains the new large "MCP" square branding at all resolutions, verified `npm test`, packaged `.mcpb` and `.vsix`.

## 2026-09-11 11:15:00 — branding: Update MCP logo across desktop app, exe, and assets; align tool schema

- **What:**
  - Integrated the official distinct MCP logo (`boarderless_MCP_logo.png`) across all desktop assets: `icon.png` (512x512 root icon), `ui/logo.png` (header badge), `src/logo.ico` (shortcut/installer ICO), and all `src-tauri/icons/*` variations (Windows `icon.ico`, macOS `icon.icns`, 32x32, 64x64, 128x128, Square tiles, StoreLogo, iOS, Android).
  - Recompiled the Tauri desktop application with release optimization (`npx @tauri-apps/cli build`), embedding the new icon into `Boarderless MCP.exe` and `setup.exe` so the Windows taskbar, window title bar, and system tray immediately distinguish the MCP Control Center from standard Boarderless canvas browser tabs.
  - Synchronized `functions.json` tool schema to match canvas capabilities: added `line` to `create_object` types, and added `points` coordinate arrays, `pointerLength`, `pointerWidth`, `fontSize`, and `fontFamily` parameters to both `create_object` and `mutate_object`.
  - Added favicon link and refined brand logo display in `ui/index.html`.
- **Why:** The previous MCP desktop app and taskbar icon used the generic Boarderless rainbow "B" icon, making it impossible on the Windows taskbar to tell the difference between the Boarderless web app and the MCP server without clicking through open windows. Furthermore, the MCP tool schema needed alignment with recently hardened arrow/line coordinate point features.
- **Verification:** Ran `npm test` verifying valid ICO header, setup.exe binary size (9.72 MB), non-blocking startup, tool schema, board workspace autosave/import/export checks, and package boundary allowlist. Restarted `Boarderless MCP.exe` and confirmed PID 22564 running cleanly with the updated binary.

## 2026-07-14 00:18:00 — architecture: Require visible Boarderless MCP operation (Unreleased; v0.2.541 unchanged)

- **What:** Removed every supported headless launch override from the Node/Tauri MCP runtime, added `assertVisibleBoarderlessPage()` before canvas use, brought the controlled tab to the front, rejected headless browser products and invisible windows, converted the tracked graduation browser launcher to visible mode, and added `verify:visible-operation` to package tests and package contents.
- **Why:** The value of Boarderless MCP includes watching the Ai use the real UI. Invisible operation blocks human QA, hides navigation friction, and removes the user's opportunity to learn from another user interacting with the product.
- **Verification:** The new regression failed against the old environment override, Tauri flag, maintained launcher, documentation, and missing runtime guard. It now passes across 133 tracked MCP files and behavior-tests visible browser acceptance plus HeadlessChrome/HeadlessChromium rejection. Existing unrelated user changes and untracked artifacts were preserved.

## 2026-07-13 14:30:00 — feat: Add draw_bro_roast.js utility script

- **What:** Added a utility script `src/draw_bro_roast.js` that connects to Chrome via Puppeteer and imports a funny "bro roast" snapshot on the canvas, pointing callout cards and arrows to a profile screenshot.
- **Why:** Fulfill user request to generate a humorous bro roast of their friend on the board.
- **Verification:** Ran the script successfully, updating the canvas and capturing the result screenshot.

## 2026-07-08 18:02:00 — release: Bump version and align files for npm and repository sync (v0.1.28)

- **What:** Bumped package and server versions to `0.1.28` across `package.json`, `manifest.json`, `src/mcp-stdio-server.js`, `remote-adapter/package.json`, `remote-adapter/src/server.ts`, and Tauri workspace files.
- **Why:** To re-sync the public npm registry with the local fixes and Anthropic Directory Submission changes.
- **Verification:** Ran `npm run test` successfully; verified non-blocking startup and package boundary tests.

## 2026-07-05 15:30:00 — feat: Implement Blender render, remove dispatcher tool, and align submission (v0.1.27)

- **What:**
  - Implemented the `render_board_in_blender` tool to generate 3D spatial renders of a board.
  - Removed the `execute_mcp_command` catch-all compatibility dispatcher tool per Anthropic connectors review criteria.
  - Upgraded default icon to 512×512 `icon.png`.
  - Reconstructed server code with Windows `pathToFileURL` ESM graduation helper fix.
  - Added tool attestation and submission verification documentation.
- **Why:** To comply with the final review requirements of the Anthropic Connectors directory and enable Blender 3D integration.
- **Verification:** Ran `npm run test` successfully; validated manifest with `@anthropic-ai/mcpb`.

## 2026-07-03 17:48:00 — feat: Implement remote adapter, browser-mediated session bridge & Fly.io configs (v0.1.26)

- **What:** Scaffolded the new `remote-adapter` server subproject, implemented a Node.js Express server with Server-Sent Events (SSE) MCP transport and WebSocket session bridge support, dynamically loaded tool schemas from `functions.json`, and added a verification testing framework. Created the Dockerfile and fly.toml deployment configurations for subfolder hosting.
- **Why:** To fulfill the Option A architecture for hosted integrations (like OpenAI ChatGPT and Microsoft Copilot Studio) by routing remote MCP requests directly to a user's paired, visible local browser tab.
- **Verification:** Verified successful bundle compilation using esbuild, executed `verify-adapter.js` successfully, and validated Docker configuration boundaries.

## 2026-07-03 16:55:00 — docs: Add VS Code Marketplace Extension Scaffolding and Publishing Runbook (v0.1.26)

- **What:** Scaffolded the new `boarderless-vscode` extension project workspace, integrated programmatic MCP server registration via `vscode.lm.registerMcpServerDefinitionProvider`, created custom configurations, copied server scripts and tight square "B" logo assets into the project tree, verified compilation and tests, built `boarderless-vscode-0.1.26.vsix`, and successfully published it to the marketplace. Documented the token renewal and release instructions in the operator runbook.
- **Why:** To enable zero-configuration, native MCP tool support in VS Code and Copilot Chat. Setting the PAT token expiration to 1 year requires a clear renewal guide to ensure future updates run smoothly.
- **Verification:** Verified compilation using esbuild, ran mock regression tests under `npm test` successfully, and confirmed publishing upload to the Microsoft marketplace under `boarderless` publisher ID.

## 2026-07-03 13:31:30 — docs: Commit and push Option A session bridge and OAuth plans to GitHub (v0.1.26)

- **What:** Staged, committed, and pushed the local-only documentation files and updates (`docs/remote_session_bridge_spec.md`, `docs/oauth21_remote_adapter_plan.md`, `README.md`, `docs/connector_distribution_plan.md`, and `docs/connector_operator_runbook.md`) detailing the browser-mediated remote session bridge and OAuth 2.1 adapter designs.
- **Why:** The GitHub README was out of sync with these local design plans. Since this is a documentation-only update and does not change any codebase functionality, no package version bump or npm release was made.
- **Verification:** Verified push successfully reached the remote origin main branch of the `boarderless.app_MCP` repository.

## 2026-07-02 22:50:00 — fix: Restore deterministic GitHub Actions release builds (v0.1.26)

- **Decision point:** The release workflow explicitly enabled npm caching and ran `npm ci`, but `.gitignore` excluded the root `package-lock.json`. Every clean runner therefore failed during setup before tests or Tauri compilation.
- **Fix:** Track the existing lockfile, retain deterministic `npm ci`, and move `actions/checkout` and `actions/setup-node` to their current Node 24 runtime majors with Node 24 as the build runtime.
- **Hidden release mismatch caught by the look-back build:** Once dependency setup passed, Tauri revealed that desktop config, Cargo, and UI were still v0.1.23. Aligned all of them to the already-current v0.1.26 so `v__VERSION__` creates the correct release instead of targeting an old tag.
- **Regression coverage:** `src/verify_package_contents.js` now fails if the lockfile is ignored/missing, if `npm ci` or explicit npm caching drift away from the lockfile contract, or if the workflow returns to the deprecated action/runtime versions.
- **Sibling scan:** Reviewed every GitHub workflow and every `npm ci`/setup-node cache site in the repository; `release.yml` is the only workflow and the only affected installation path.
- **Release boundary:** This CI-only repair does not alter the already-published 12-file npm tarball for v0.1.26; the package version remains v0.1.26.
- **Hosted-run follow-up:** Run #14 completed checkout, cache setup, `npm ci`, Rust setup, and the full Tauri compilation, then failed only when creating the draft release with `Resource not accessible by integration`. Added the minimum `contents: write` workflow permission and pinned it in regression coverage.

## 2026-07-02 19:55:00 — docs: Pin hosted OpenAI and Microsoft OAuth boundaries before first npm publication (v0.1.26)

- **Decision point:** The local npm package remains provider-neutral `stdio`; hosted ChatGPT Apps and Copilot Studio are separate future adapters and are not implied by npm publication.
- **OpenAI boundary:** Documented the missing HTTPS MCP resource server, OAuth 2.1 authorization-code/PKCE flow, protected-resource and authorization-server discovery, client registration, ChatGPT callback, scoped resource/audience validation, and submission/security validation.
- **Microsoft boundary:** Documented the missing Streamable HTTP endpoint, OAuth 2.0 DCR/discovery or manual registration, Copilot callback, token lifecycle/tenant controls, and Copilot publish validation.
- **Shared architectural boundary:** OAuth authenticates a user but cannot reach that user's localhost browser/CDP session. Both hosted paths need a separately reviewed, user-controlled remote-to-visible-canvas bridge, tool policy, rate limits, audit logs, and privacy controls.
- **Regression coverage:** `src/verify_package_contents.js` now requires these boundaries in every public documentation surface included in the npm tarball.
- **Sources:** OpenAI Apps SDK authentication guidance and Microsoft Copilot Studio MCP onboarding/creation guidance, reviewed 2026-07-02.

## 2026-07-02 17:55:00 — security: Define a least-publication npm boundary (v0.1.26)

- **Decision point:** npm now receives an explicit allowlist instead of inheriting almost the entire Git working tree through `.gitignore` fallback behavior.
- **Privacy boundary:** Public installation contains only the MCP entry point, board-file runtime, two runtime photo helpers, function manifest, required public documentation, README, license, changelog, and package metadata. Boards, desktop application sources, UI assets, workflows, and internal diagnostics stay local.
- **Brand boundary:** npm metadata identifies the publisher as Boarderless while retaining the existing public source repository and Boarderless homepage.
- **Regression coverage:** `src/verify_package_contents.js` runs `npm pack --dry-run --json`, requires every runtime file, rejects internal artifact classes, and caps both file count and unpacked size. The test failed against the original 106-file preview and passes against the 12-file allowlist.
- **Sibling scan:** Reviewed every local file category emitted by npm's preview and every filesystem/import dependency of `src/mcp-stdio-server.js`; the two lazy-loaded helper modules and `src/board-files.js` are included, with no other runtime-relative dependencies found.
- **Release continuity:** After first-publication approval, a versioned MCP production release is complete only when the identical version is pushed to GitHub, published to npm, verified through `npm view`, and recorded in handoff. The package regression pins this policy across README, operator runbook, and distribution documentation.

## 2026-07-02 02:24:00 — docs: Make MCP documentation congruent with the complete app (v0.1.23)

- **Decision point:** The MCP catalog now explains both the full application and the narrower external-agent control surface, preventing agents from confusing an app feature with an MCP permission.
- **Product truth:** Corrected Local First, optional Drive sync, plan limits, SVG and Slides-compatible JSON export, Ai Partner, image editing, presentation, grouping, minimap, and durable board-file descriptions.
- **Boundaries:** Explicitly states that MCP does not inherit Google identity, upload arbitrary image nodes, bypass plan rules, or perform the Ai Partner's local background-removal action.
- **Regression coverage:** Boarderless `verify:feature-map` checks required product capabilities and every canonical MCP tool across the public page, README, and RAG catalog.

## 2026-07-02 01:20:00 — policy: Keep MCP assets honest about Local First (v0.1.22)

- **Decision point:** The MCP board asset now presents Local First interaction rather than turning the capture machine's frame rate into a universal product promise.
- **Regression coverage:** `E:\boarderless\scripts\verify-commercial-policy.mjs` scans the MCP repository and rejects quantified frame-rate and hardware-performance promises.
- **Versioning:** Aligned the package, server, desktop, Cargo, README examples, and UI to v0.1.22.

## 2026-06-30 21:38:00 — feat: Always-save canonical board files in agent workspaces (v0.1.21)

- **Decision point**: The MCP server now owns durable workspace artifact policy, while the browser persistence layer remains the canonical serializer/importer for IndexedDB and image Blob fidelity.
- **Automatic save**: Successful create, mutate, delete, group, ungroup, reorder, undo, and redo calls request a fresh schema-v2 snapshot and atomically replace `<board-name>--<board-id>.bdrl.json` in the configured workspace.
- **Backend tools**: Added workspace inspection/configuration plus explicit board-file import/export. Filenames are basename-only, `.bdrl.json`-only, and path-contained.
- **Failure semantics**: A completed canvas mutation is never retried blindly if filesystem persistence fails; the tool result includes an `autosave_failed` record directing the agent to perform an explicit final export.
- **Regression coverage**: `src/verify_board_files.js` verifies validation, containment, atomic output, stable identity cleanup, explicit exports, and server integration anchors.
- **Documentation**: README, feature catalog, functions registry, and desktop tool reference now teach agents to confirm the workspace before work and report the final board-file path at handoff.

## 2026-06-30 20:27:00 — content: Add canonical Boarderless showcase boards (v0.1.20)

- **Context**: The reusable campaign boards created through the live Boarderless MCP surface needed canonical, importable packages alongside the MCP project.
- **What changed**: Added `Infinite_Canvas.bdrl.json`, `Lossless_Studio.bdrl.json`, `Moms_Scrapbook.bdrl.json`, `Nerds_MCP.bdrl.json`, and `Tactile_Fluidity.bdrl.json`; aligned package, lockfile, server, Tauri, and dashboard versions to v0.1.20.
- **Validation**: Parsed all five files, asserted schema version 2, checked required `shapes` and `text` collections, unique object IDs, and synchronization metadata, then ran the MCP regression suite.
- **Why**: Keeps demonstrable Boarderless/MCP artifacts portable and versioned without coupling them to the web application repository.

## 2026-06-30 17:18:34 — feat: Register missing canvas tools and align version to v0.1.19 (v0.1.19)

- **Context**: The Boarderless MCP server requires alignment between its dynamic runtime tool discovery and the static catalogs used by offline Ai models (like Ollama and Hermes) and the Tauri desktop dashboard reference.
- **What changed**:
  1. **Registered 7 Canvas Tools**: Added `create_object`, `delete_objects`, `history_undo`, `history_redo`, `group_objects`, `ungroup_objects`, and `reorder_object` to the compatibility registry in `functions.json`, the repository documentation in `README.md`, `docs/features_catalog.md`, and the inline tool schemas in `ui/index.html`.
  2. **Aligned version globally to v0.1.19**: Updated `package.json`, `src/mcp-stdio-server.js`, `src-tauri/Cargo.toml`, `src-tauri/Cargo.lock`, `src-tauri/tauri.conf.json`, and `ui/index.html`.
  3. **Compiled Tauri binaries**: Executed the Tauri release build and successfully updated `setup.exe` and `Boarderless MCP.exe` in the root folder with the new build.
  4. **Ran Tests**: Verified functionality using `npm test`, executing all local validation gates.
- **Why**: Ensures that offline LLM harnesses connecting to the MCP bridge have complete schema specifications for all spatial mutations, matching the web canvas.
## 2026-07-02 12:58:00 — Ai Partner provider-connectivity alignment (v0.1.24)

- **What:** Updated the MCP product catalog, README, package metadata, and setup UI wording to reflect Boarderless Ai Partner support for Gemini, OpenAI, Anthropic Claude, Z.AI/GLM, local models, and custom OpenAI-compatible endpoints.
- **Why:** The MCP server and the in-app Ai Partner are separate agent surfaces. Campaign documentation must explain the expanded in-app provider choices without implying that cloud-model API keys pass through MCP.
- **Verification:** MCP test suite and Boarderless feature-map congruence run as release gates.
## 2026-07-02 13:40:00 — Canonical Style Remix MCP parity (v0.1.25)

- **What:** Added `remix_style` to the MCP mutation allowlist, function manifest, README, and feature catalog.
- **Why:** External agents must invoke the same palette catalog, scope rules, and atomic undo behavior as humans using Canvas or Play; reconstructing bulk style changes through repeated `mutate_object` calls would fragment undo and drift from the product.
- **Verification:** Boarderless live bridge regression applies a remix and proves one Undo restores the original style; MCP server tests cover tool discovery and non-blocking startup.
