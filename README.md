# PlayHub Frontend

## Architecture and request flow

```mermaid
flowchart LR
N0["Browser"] --> N1["Next.js home page"] --> N2["LeeHubLayout preview"]
```

## Actual selected folder structure

```text
playhub-frontend/
src/app/{admin/,api/,layout-preview/,legacy-playhub/,utils/,page.js,layout.js,globals.css,icon.jpg,icon.png}
src/lib/{admin-auth.js,admin-backend.js,videos.ts}
public/
.env.local.example
package.json
package-lock.json
next.config.mjs
README.md
```

Paths are from inspected repository listings; braces group actual siblings. Unexpanded directories and ancillary configuration are omitted.

## Local installation

Use a maintained Node.js version compatible with the manifest. Run npm.cmd ci. Run npm.cmd run dev and open http://localhost:3000.

## Engineering review

Home delegates to layout-preview/page. Supabase dependency and admin helper files exist; actual payment and backend integration not verified. Review server-side admin authorization and environment exposure.

## Verification and release

Run npm.cmd run build and verify responsive pages and error states. Capture genuine screenshots after running. No verified public URL. Source review only: no runtime tests, screenshots or application repairs performed.
