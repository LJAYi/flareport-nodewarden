# NodeWarden on Cloudflare · FlarePort

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/LJAYi/flareport/tree/main/templates/nodewarden)

This standalone directory is the Cloudflare Deploy Button root for NodeWarden. It intentionally contains no copy of the upstream source: the build downloads the exact commit in `upstream.lock.json`, verifies the archive SHA-256, extracts it under ignored `.flareport/upstream`, builds it, and deploys from there.

Production deployments from `main` are built and deployed automatically by Cloudflare Workers Builds; preview builds are disabled.

## Build contract

1. FlarePort validates the central adapter manifest and the copied `upstream.lock.json` before publishing this template.
2. Run `npm run build`; `scripts/prepare-upstream.mjs` fetches the immutable archive and verifies its SHA-256 before extraction.
3. Install from the upstream lockfile and run NodeWarden's web-vault build inside `.flareport/upstream`.
4. Run `npm run deploy`; Wrangler uses the root adapter configuration while its entry point and assets point at that verified workspace.
5. Never fetch `main`, `latest`, or another floating ref during deployment.

## Scheduling

The default is native Cloudflare Cron. To share an account-local scheduler, follow the [setup and rollback guide](https://github.com/LJAYi/flareport/blob/main/docs/shared-scheduler.md). Set the Workers Builds variable `FLAREPORT_BUILD_SCHEDULE=shared:FP_JOB_VAULT` or run `npm run schedule -- shared FP_JOB_VAULT` in the deployment repository and commit the reviewed configuration. The build variable takes precedence. Use `disabled` to stop background tasks or `native` to restore the default Cron. Shared mode needs a matching Service Binding on the scheduler. Without it, background maintenance will not run.

## User-owned configuration

Use `flareport-nodewarden` for the GitHub repository. The Worker, D1 database and R2 bucket default to `nodewarden`, with URL `nodewarden.<your-subdomain>.workers.dev`. If Cloudflare offers just one project name, [create the repository separately](https://github.com/LJAYi/flareport/blob/main/docs/deployment-names.md). Choose unique names for a separate vault. When upgrading an existing deployment with an older updater, check that the proposed `wrangler.jsonc` keeps your Worker name and storage bindings before merging.

Cloudflare asks for `JWT_SECRET`; its real value belongs in Cloudflare Secrets, never in Git. D1, R2, and both Durable Objects are provisioned from `wrangler.jsonc`. Dashboard variables are retained across deployments through `keep_vars`.

## Updates

Use FlarePort Bot on the stable channel with manual review. The repository policy in `flareport.user.json` disables automatic merging. Keep the legacy weekly updater disabled to avoid competing PRs. Review `Validate deployment` and storage bindings before merging; a merge to main triggers a production build.
