# CI Tokens: Mapping, Rotation, and Migration

This document defines the distinct GitHub Actions tokens used by the Wolo Code cloud bake-and-publish pipeline so they are never confused during setup or rotation.

## Token Mapping

| New Secret Name | Legacy Fallback Name | Scope / Repository | Consumed By | Actual Job | Minimum Fine-Grained PAT Permissions |
| --- | --- | --- | --- | --- | --- |
| `WOLO_PUBLIC_WORKFLOW_DISPATCH_TOKEN` | `WOLO_PUBLISH_TOKEN` | `wolo-code` organization secret (available to `wolo-code/web-site` and `wolo-code/web-app`) | `wolo-code/web-site/.github/workflows/trigger-publish.yml`<br>`wolo-code/web-app/.github/workflows/trigger-publish.yml` | Dispatches `bake-and-publish.yml` on `wolo-code/web-public` via the GitHub Actions REST API (`POST .../dispatches`). Does **not** check out or push code. | Repository: `wolo-code/web-public` only<br>• **Actions: Read and write** |
| `WOLO_WEB_APP_CONTENTS_TOKEN` | `WOLO_APP_PUSH_TOKEN` | `wolo-code/web-public` repository secret | `wolo-code/web-public/.github/workflows/bake-and-publish.yml` | 1. Checks out private `wolo-code/web-app`.<br>2. Pushes the bumped `Root/Config/Vars.tsv` build number back to `wolo-code/web-app`. | Repository: `wolo-code/web-app` only<br>• **Contents: Read and write** |

### Why separate names?

- `WOLO_PUBLISH_TOKEN` sounded like it published or deployed the site, when it only **dispatches a workflow** on `wolo-code/web-public`.
- `WOLO_APP_PUSH_TOKEN` sounded like it only pushed build numbers, when it is also required to **check out** private `wolo-code/web-app`.
- Keeping them as separate least-privilege tokens limits blast radius: the workflow dispatcher never needs `Contents` access on `wolo-code/web-app`, and the checkout/push token never needs `Actions` dispatch access on `wolo-code/web-public`.

## Safe Cutover (Zero-Downtime Migration)

All three workflows check the **new** secret name first and fall back to the **legacy** secret name while emitting a `::warning::` annotation naming the legacy fallback. No secret value is ever printed.

1. **Fix the immediate checkout blocker (using legacy name until workflow PRs land):**
   - Paste a valid token with **Contents: Read and write** on `wolo-code/web-app` into:
     `wolo-code/web-public` → **Settings → Secrets and variables → Actions** → **`WOLO_APP_PUSH_TOKEN`**.
2. **Create the new secret names in GitHub (keep the old ones in place):**
   - **`WOLO_WEB_APP_CONTENTS_TOKEN`** in `wolo-code/web-public` repo secrets (Contents: Read and write on `wolo-code/web-app`).
   - **`WOLO_PUBLIC_WORKFLOW_DISPATCH_TOKEN`** in `wolo-code` org secrets, granted to `wolo-code/web-site` and `wolo-code/web-app` (Actions: Read and write on `wolo-code/web-public`).
3. **Commit and push the updated workflows:**
   - `wolo-code/web-site` → `.github/workflows/trigger-publish.yml`
   - `wolo-code/web-app` → `.github/workflows/trigger-publish.yml`
   - `wolo-code/web-public` → `.github/workflows/bake-and-publish.yml`
4. **Verify each workflow uses the new name:**
   - In `wolo-code/web-site` / `wolo-code/web-app` Actions logs, confirm:
     `Using secret WOLO_PUBLIC_WORKFLOW_DISPATCH_TOKEN to dispatch bake-and-publish.yml.`
   - In `wolo-code/web-public` Actions logs, confirm:
     `Using secret WOLO_WEB_APP_CONTENTS_TOKEN for wolo-code/web-app checkout and build-number push.`
5. **Remove legacy fallbacks (separate follow-up):**
   - Delete `WOLO_PUBLISH_TOKEN` (org secret) and `WOLO_APP_PUSH_TOKEN` (`wolo-code/web-public` repo secret).
   - Remove the `|| secrets.WOLO_PUBLISH_TOKEN` and `|| secrets.WOLO_APP_PUSH_TOKEN` fallbacks from the three workflows.

## Rotation Procedure

> **Important:** Regenerating a Personal Access Token (PAT) in GitHub Developer Settings does **not** automatically update GitHub Actions secrets. You must manually copy the new token value into every Actions secret that uses it.

1. **To rotate `WOLO_WEB_APP_CONTENTS_TOKEN`** (if `Checkout wolo-code/web-app` fails with HTTP 401/403 or `could not read Username for 'https://github.com'`):
   - Regenerate or create a fine-grained PAT with **Contents: Read and write** on `wolo-code/web-app`.
   - Update `WOLO_WEB_APP_CONTENTS_TOKEN` (and `WOLO_APP_PUSH_TOKEN` if legacy fallback is still in use) in **`wolo-code/web-public` → Settings → Secrets and variables → Actions**.
2. **To rotate `WOLO_PUBLIC_WORKFLOW_DISPATCH_TOKEN`** (if `trigger-publish.yml` fails with HTTP 401/403):
   - Regenerate or create a fine-grained PAT with **Actions: Read and write** on `wolo-code/web-public`.
   - Update `WOLO_PUBLIC_WORKFLOW_DISPATCH_TOKEN` (and `WOLO_PUBLISH_TOKEN` if legacy fallback is still in use) in **`wolo-code` org → Settings → Secrets and variables → Actions**.
3. Re-run the affected workflow and confirm it logs the expected secret name with no `::warning::` annotation.
