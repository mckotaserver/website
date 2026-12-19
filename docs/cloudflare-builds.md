# Cloudflare Workers Builds

Workers Builds uses `mise.toml` and `mise.lock` through the build script.
Commit both lockfiles (`mise.lock` and `pnpm-lock.yaml`) along with the script.

Configure the connected Worker (`website`) in Settings → Build:

| Setting | Value |
| --- | --- |
| Build command | `bash scripts/cloudflare-build.sh` |
| Deploy command | `MISE_CONFIG_DIR="$PWD/scripts" MISE_SYSTEM_CONFIG_FILE="$PWD/scripts/mise-empty.toml" MISE_IGNORED_CONFIG_PATHS="$HOME/.tool-versions" $HOME/.local/bin/mise exec -- pnpm exec cf deploy --prebuilt` |
| Root directory | `/` |
| Build variable | `SKIP_DEPENDENCY_INSTALL=1` |

Set the build variable in both the Production and Previews Base tabs. Preview
builds do not inherit the production build variables. Without it, the build
image runs its own dependency installation before the build script can select
the locked pnpm version.

When changing Previews Base settings, use the Save menu's Apply to existing
Previews option to update already-created branch previews too.

`package.json` also pins pnpm to the version in `mise.lock`, so an automatic
dependency install uses a compatible version even if the build variable is not
applied. Keep these versions in sync when updating pnpm.

The script installs mise, trusts the checked-out project configuration, installs
tools with `mise install --locked`, then installs dependencies with
`pnpm install --frozen-lockfile` and builds the site. Both build and deploy run
through `mise exec`, so they use the locked tools. The installer currently obtains
the latest mise itself; `mise.lock` locks Node.js and pnpm, not mise.

Both commands disable global and system mise configuration so tools provided by
the build image do not become additional lockfile requirements. The build image's
`~/.tool-versions` is explicitly ignored as well; changing `MISE_CONFIG_DIR` alone
does not prevent mise from reading that file.

The connected Worker name must match `worker.name` in `cloudflare.config.ts`. Workers Builds
also needs a valid deployment API token configured in the dashboard.

For non-production branch deployments with Worker Previews enabled, configure the
Previews Base tab with:

- Build variable: `CLOUDFLARE_PREVIEW_BUILD=true` (in addition to `SKIP_DEPENDENCY_INSTALL=1`) so `@cloudflare/vite-plugin` emits Preview Build Output during the build step.
- Preview command: `MISE_CONFIG_DIR="$PWD/scripts" MISE_SYSTEM_CONFIG_FILE="$PWD/scripts/mise-empty.toml" MISE_IGNORED_CONFIG_PATHS="$HOME/.tool-versions" $HOME/.local/bin/mise exec -- pnpm exec cf previews deploy --prebuilt`.

The production Deploy command remains `cf deploy --prebuilt`. It does not create
Worker Previews (and rejects Preview Build Output when `CLOUDFLARE_PREVIEW_BUILD=true`
is set).
