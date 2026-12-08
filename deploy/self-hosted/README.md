# Self-host Peek with Supabase and Docker Compose

One Compose project, separate application and database containers. This overlay uses the official [Supabase Docker setup](https://supabase.com/docs/guides/self-hosting/docker) rather than maintaining a second copy of its database, authentication, gateway and storage configuration. Keep a tested, pinned Supabase release. The app requires PostgreSQL 16+, Supabase Auth and PostgREST; see [deployment](../../docs/DEPLOYMENT.md) and [authentication](../../docs/AUTHENTICATION.md).

## Set up a new instance

1. Follow the official Supabase Docker guide, generate unique credentials, set its public HTTPS URL and restrict its management interfaces. Keep the Supabase project's original Compose file and private .env in a directory outside this repository. Start Supabase and verify its health. Keep its database and storage volumes on persistent storage.
2. Clone a tested Peek revision. Append the additional settings from this directory's .env.example to your Supabase .env (do not overwrite existing variables). Set PEEK_REPO_DIR to the absolute checkout path, PEEK_ORIGIN and SUPABASE_PUBLIC_URL to the actual HTTPS origins, and PEEK_SUPABASE_INTERNAL_URL to the gateway service address on the Compose network. Check the gateway name for the Supabase release in use. The default bind address is loopback; where your reverse proxy runs on a different host or Docker network, use a restricted LAN bind address and firewall it so only the trusted proxy can connect.
3. Apply Peek's SQL migrations in filename order to the new Supabase database, stopping at the first error. Follow the migration instructions in [deployment](../../docs/DEPLOYMENT.md), including the transaction and lock-timeout rules. On existing instances, apply only unapplied migrations in the documented order after backing up. Never run the test migration script on a live database.
4. Configure the chosen sign-in provider in Supabase Auth. Allow the exact Peek origin and the Supabase callback in the identity provider; configure SMTP if using email OTP. The frontend build flags must match the provider actually enabled in Auth.

From the original Supabase Compose directory, with PEEK_REPO_DIR set to the checkout path in your shell:

```sh
docker compose -f docker-compose.yml -f "$PEEK_REPO_DIR/deploy/self-hosted/compose.peek.yml" -f "$PEEK_REPO_DIR/deploy/self-hosted/compose.peek.build.yml" config --quiet
docker compose -f docker-compose.yml -f "$PEEK_REPO_DIR/deploy/self-hosted/compose.peek.yml" -f "$PEEK_REPO_DIR/deploy/self-hosted/compose.peek.build.yml" up -d --build peek
```

Include any existing Supabase override files in their original order, before the Peek overrides. Keep the original Compose project name (including an existing -p option). Point your reverse proxy at the published Peek port and the public Supabase gateway. Do not proxy the database port or expose Studio publicly without appropriate protection. Check /health and /health/live; sign in and test adding, refreshing and archiving a synthetic parcel. Never use a production tracking number in public test logs.

## Pull a prebuilt image instead

Peek currently freezes its browser-visible Supabase origin, publishable key and sign-in methods at build time. A generic image cannot be moved to a different Supabase instance just by changing environment variables. Build locally or use the opt-in Self-hosted image workflow in your own repository.

Under Settings → Secrets and variables → Actions → Variables, set PEEK_PUBLISH_IMAGE=true and NEXT_PUBLIC_SUPABASE_URL, NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY and the NEXT_PUBLIC_AUTH_* values for the instance. These values are public and embedded in the browser bundle. Never put a service-role key, database password, SMTP credentials, OIDC client secret, or other private value in a build variable. Do not use this public registry workflow if you do not want the public instance origin to be discoverable in the image.

The workflow runs tests, builds and smoke-tests the image, and publishes a commit-specific tag to ghcr.io/OWNER/REPO-selfhosted:sha-COMMIT. It runs on main or the packaging development branch after opt-in; workflow_dispatch is available once the workflow is on the default branch. It does not deploy. Package visibility is managed in GitHub; authenticate Docker with a read-only package token if the package is private. Keep normal CI as the merge gate.

Set PEEK_IMAGE to that tested tag or image digest in the private Supabase .env. Omit the build override:

```sh
docker compose -f docker-compose.yml -f "$PEEK_REPO_DIR/deploy/self-hosted/compose.peek.yml" pull peek
docker compose -f docker-compose.yml -f "$PEEK_REPO_DIR/deploy/self-hosted/compose.peek.yml" up -d --no-deps peek
```

## Existing deployments, upgrades and rollback

Do not replace a working Supabase stack with a new one. Use the same Compose directory, project name, existing override files, keys and volumes. Before adding the Peek service, back up the database and confirm the migration requirements for the selected Peek commit. An existing manually-created Peek container must be stopped before the Compose service claims its host port; keep that container and its image until the new service is healthy. Verify sign-in, existing parcel data, background tracking and the reverse proxy. Roll back the application by restoring the previously tested image tag and recreating only the Peek service. Database migrations are not undone by an application rollback; follow the compatibility rules in deployment.md.

Back up the database (including Auth users and role configuration), storage objects, the private .env, Compose files and any custom gateway/provider configuration. Use the official Supabase backup and restore guidance and test recovery into an isolated environment. Do not rely on a container image as a data backup. Do not use docker compose down -v on a live project. Keep backup files outside public repositories and encrypt them if they contain credentials or parcel information.

## Status

This package is a Compose overlay, not a bundled Supabase image. A complete first-run installer, runtime-configurable frontend and automated production migration process are deliberately out of scope. Validate on a disposable Supabase stack before using it for production.
