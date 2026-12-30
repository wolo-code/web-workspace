# Agent Instructions

- Always present the brand as **Wolo Code**. Keep “Wolo” and “Code” together in text, logos, animations, and video reveals. They may be stacked, but both words must appear together because “Wolo” alone is not the intended trademark.

- In documentation and examples, put a space after the opening backslash and before the closing forward slash of a delimited Wolo Code, for example `\ Bangalore cat apple tomato /`.

- Display a full Wolo Code on two lines with the city directly above the first word. Align their left edges and place the opening backslash to the left of the city so it does not shift the text. Apply this alignment to labels, cards, examples and video reveals.

- For every UI change or question, look up each affected section, control, or modal in the relevant `APP_SECTIONS.md`. Say its exact documented name in progress updates and the final reply. If a UI element has no documented name, add it to `APP_SECTIONS.md` and use that name when reporting the work.

- When modifying or adding application behavior, UI, or user-facing flows, update `APP_FEATURES.md` and `APP_SECTIONS.md` in the same change so the app documentation stays current.
- Prefer an underline-only border for text entry fields, including search fields. Use an emphasized underline for keyboard focus.
- In multi-paragraph UI help text, end each paragraph with a full stop except the last or one followed by a visible divider. Keep full stops between sentences within a paragraph. On the Philosophy page, omit the final full stop from the introduction, each principle and the Philosophy Pledge. Preserve question marks.
- Keep video captions in external WebVTT files. Omit trailing full stops from caption cues. Keep full stops between sentences within a cue and retain question marks.
- Give corner icons equal visible padding from both adjacent edges. Account for any whitespace inside the icon artwork and center the icon in its hit area.
- Keep a tabbed modal's top edge, width, and shared controls fixed when switching tabs. Let its height adapt below the fixed top edge as content changes.
- Keep commits atomic: each commit should contain one coherent behavior or documentation change, and unrelated files should be committed separately.
- When a coherent piece of work is complete, **commit it immediately** in every affected nested repo (`app/project`, `site/project`, `site/project/root/Framework`, aggregator `D:\Wolo\Web`, and others only if they actually changed). Do not wait for the user to ask, and do not only suggest a message. First line is the summary; following lines explain why. Do not push unless asked. Skip `public/`, `interim/`, `.playwright-cli/`, and secrets.
- Before pushing `site/project` (or any repo with submodules), check whether a submodule pointer (especially `site/project/root/Framework`, which may be on a detached `HEAD`) references commits not yet on its remote. Push the submodule commits to `origin/main` first so `wolo-code/web-public`'s **Bake and publish** workflow can fetch the referenced commit.
- Update the docs/APP_FEATURES doc when applicable
- Do not edit files in `public/` and `interim/` for source changes; they are generated/rebuilt before deployment.

## macOS browser automation

Chrome launches from Codex / ChatGPT's restricted sandbox can terminate within approximately 0.4 seconds. The observed crash report identified coalition `com.openai.codex` and responsible process `ChatGPT`, with `HIServices` aborting in `TransformProcessType` → `_RegisterApplication`. This is consistent with macOS blocking sandboxed GUI application registration with LaunchServices and WindowServer. Use an already-connected browser through Computer Use or a non-GUI renderer when appropriate, and avoid repeated sandboxed Chrome launches.

## About page

- Follow [About page instructions](docs/ABOUT_PAGE.md) for changes to `/about`, including its meeting invitation, primary action and app showcase.

## About video

- Read `site/project/tools/about-demo/README.md` before rendering. Older scripts recreate earlier cuts and can erase the Creator Introduction. Probe each current master separately. At 30 fps the portrait has 1,800 frames and the wide edition has 1,801. Preserve each duration, audio sync and external WebVTT timing.
- For the Creator Introduction, track the eyes against surrounding facial features and blend in floating point before clipping to byte values. Inspect consecutive frames through the blink in both crops for jumps, frozen eyes and bright pixels.
- Listen to the encoded Demo Soundtrack across the handoff from the creator through “Meet me at the park” to the next narrator. Compare speech levels, tone, pauses and clicks. Keep processing local to the intended phrases and verify both editions share the same audio.
- Match the wide Lalbagh Hero and Airport Drop-off headings to the portrait opening’s SF Bold quotation marks. Check the Demo Thumbnail and Demo Captions Strip too. Inspect the Glass House Marker from the pillar fade through the Call Transition. It rises from the point as the dotted line extends. On the Demo End Card, keep Get it on Google Play free of sparkles throughout.
- Decode both finished videos, inspect transitions and sync the wide MP4, JPEG and WebVTT in `exports/`. After an authorized site push, check the automatic production bake before starting another. Verify the media URLs served by `https://wolo.codes/about` against the local masters.

## Technical Paper PDF

- After changing the paper or any figure, rebuild the PDF, inspect the changed page, and refresh the site resource aliases and the generated outputs for each affected site or hosting build.
- Follow **Download PDF** on the **Technical Paper** page for the target environment. Fetch the linked URL with a fresh cache key and compare the response SHA-256 with the rebuilt PDF. Check the bytes at the exact URL the page uses as well, since existing links or caches may still serve an earlier revision.
- If the deployed URL serves an older PDF, report the publish step that is pending. After an authorized deployment, check the live **Download PDF** URL again. A matching local file or a new query parameter alone is insufficient to verify the live download.

## Repository structure

This is the `wolo.codes` monorepo — an aggregator of several independently-versioned repos, each checked out under its own path (some are git submodules):

| Path | Upstream repo | Role |
| --- | --- | --- |
| `project/` | wolo-code/web | Aggregator + local Nginx reverse proxy (docker, `project/nginx`). |
| `project/build/` | (build output) | Firebase Hosting project dir. `firebase.json` owns production routing; serves the merged `public/`. |
| `app/project/` | wolo-code/web-app | The web app (Firebase-hosted PHP/JS: map, encode/decode; Cloud Functions in `app/project/functions`). Owns `/` in the merged site. See `app/project/docs/PROJECT_ARCHITECTURE.md`. |
| `site/project/` | wolo-code/web-site | The marketing/content website, built on the **Cutie** framework (`site/project/root/Framework`, a submodule). Owns content pages (`/about`, `/features`, …). |
| `tiggu/` | blank-org/tiggu | Build/render toolchain (`Render → Build → Publish → API`); outputs `interim/` + `public/`. |
| `firebase/` | blank-org/firebase | Dockerized Firebase CLI for deploy / CI setup. |
| `console/` | wolo-code/console | Local OliveTin GUI to bake the merged site and deploy to `dev.wolo.codes` or `wolo.codes`. |

## Merged site & the empty root

In production, **app + site are merged into one Firebase Hosting deploy** (`project/build`). There the **app** serves `/` (root); the **site** serves its content components under their own paths. The site's own root component (`site/project/root/HTML/Component/Root.html`) is an **intentionally empty placeholder**. Locally, Caddy sends `/` to the **app** on :8085; the site on :8084 serves `/about` and other content paths. Unknown paths 404 on the site then fall back to the app (wolo codes). Do not flatten `/` onto the PHP site homepage.

## Site framework (Cutie)

- PHP server-rendered, component-based. Components are declared in `site/project/config/ID.tsv` (columns: `Status, Id, Label, Title, JS, Description, Flags`). Page assembly flows `root/Framework/HTML/Page.php` → `root/HTML/Template/Base.php` → per-component `root/HTML/Component/*`.
- Client navigation is an AJAX SPA: anchors with class **`XURL`** are intercepted (`root/Framework/JS/XURL.js` → `loadCanvasI` in `Canvas.js`) to fetch `/<id>.json` (`Framework/HTML/Component.php`) and swap `#content` in place instead of doing a full page load. Plain **`content-link`** anchors (no `XURL`) navigate normally. To make a link do a real navigation, omit `XURL`.
- Local preview is Apache + Caddy at https://wolo.local/ (not Docker compose-dev). `.htaccess` is for the PHP site on :8084 only; production routing lives in `project/build/firebase.json`.

## Generated directories — never edit for source changes

`public/` and `interim/` (in every project) are Tiggu build output. Edit the source (`root/`, `config/`, `HTML/`, etc.) and rebuild; the note above about `public/` and `interim/` applies repo-wide.

## Local Windows hosting (D:\Wolo\Web)

Local preview is Apache + Caddy at **https://wolo.local/**, not Docker `compose-dev`.

- `/` is the encoder app (`D:\Wolo\Web\app\project\root`, Apache :8085).
- `/about` (and faq, features, downloads, …) is the Cutie site (`D:\Wolo\Web\site\project\root`, Apache :8084).
- Shared stack, vhosts, Caddy, hosts, and prove commands: see this file and `DOCKER.md`.
- Header: theme menu (light/dark/system). No header download button; Downloads stays in the footer and menu.
- Site Framework is a submodule (`blank-org/cutie-framework`). Do not commit site-only CSS there.
- Do not edit `public/` or `interim/` for source changes; they are Tiggu/generated. Production publish is `wolo-code/web-public` (`D:\Wolo\Web\project\build`); Firebase Hosting deploys on push to `main`.
- Site source repo: `D:\Wolo\Web\site\project` → `wolo-code/web-site`.
- Operator console: `https://console.wolo.local/` (OliveTin on `127.0.0.1:47822`). Start with `D:\Wolo\Web\console\Start-Console.ps1`. **Check tool updates** and **Update publishing tools** check and update native tools (Closure Compiler and Minify). **Render merged site** supports choosing Environment (`dev` or `prod`). **Deploy to development** verifies or bakes the dev bundle into `project\build-dev` (with dev keys: `waddress-5f30b`, `dev.wolo.codes`, dev Sentry/GA), deploys using Firebase CLI against `waddress-5f30b`, and purges Cloudflare for that origin. **Deploy to production** asserts production keys (`wolo-codes`, `wolo.codes`) in `project\build`, commits and pushes `web-public` `main`; Hosting CI deploys and purges the whole `wolo.codes` zone. Environment safety gates abort cross-deployment in both directions. Hosts: `127.0.0.1 console.wolo.local`. Reload Caddy after `C:\programs\Caddy\caddyfile` changes.

## Native Tiggu publish (Dockerless — preferred)

Site/app HTML bakes and the production/development merge should use the native Windows pipeline — **not** Docker by default.

1. **Once:** run `project\Install-NativePublishTools.ps1` (downloads minify + Closure Compiler into `D:\Wolo\Web\.native-tools`). To check or update tools to their latest releases, run `project\Update-NativePublishTools.ps1` or trigger the tool actions in the OliveTin console. Needs Java (Android Studio JBR) and `python` on PATH.
2. **Bake one project:** `. .\project\PublishRunner.ps1; Invoke-WoloNativeTiggu -Kind site -Mode prod` (or `-Kind app -Mode dev`). Origin/Host: site → `http://127.0.0.1:8084` + `wolo.local`; app → `:8085` + `wolo.local`. Tiggu passes `TIGGU_MODE` / bake mode (`dev` or `prod`), selecting `Vars_dev.tsv` / `Vars_prod.tsv` configs.
3. **Full merge:** `.\project\render-native.ps1 -Mode prod` (merges into `project\build`) or `.\project\render-native.ps1 -Mode dev` (merges into `project\build-dev`). In prod mode, bumps the app build number; in dev mode, build number increment is skipped. App + site public outputs are merged (app overwrites `/`). Runs SRI gate and asset verification.
4. Apache + Host `wolo.local` on :8084/:8085 must respond before bake (runner probes). Docker `compose-dev` remains an optional fallback only.

## Resource → URL list

**Resource → URL list:** When you add a file under `site/project/root/Resource/` that must appear in production (covers, logos, static images), also add a matching row to the site’s bake URL list (`config/Url.tsv` / `URL.tsv`, and `Url_<lang>.tsv` when language-specific). Empty Path + Name + Extension → public `/{name}.{ext}` (usual for covers like `faq.svg`). Path `resource/` → public `/resource/{name}.{ext}`. Live PHP may work from Resource alone; baked Firebase/`web-public` only gets assets Tiggu fetches from that list. Do not hand-edit `interim/`/`public/`/`web-public` for new assets—update Resource + Url list, then bake and publish.

## Image proportion / credits
Site config/Image_display.tsv overrides tile/hero fit. FAQ uses hero+cover. Base.php must call `renderComponentBody()`. See web-site AGENTS.


## Encoder publish caveat
When publishing the app/encoder bake into `web-public`, copy the full app `public/` outputs needed by `index.html` — especially hashed `root-*.min.js` (+ `.map`) — not only `index.html`. Firebase `**` rewrite falls back to `index.html` for missing paths, which surfaces as `Unexpected token '<'` in the browser.
