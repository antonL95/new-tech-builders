# New Tech Builders

## Local development

The local stack runs in Docker. No PHP, Composer, Bun or Node runs on the Mac: every install, build and test runs inside a container. The app needs no secrets: the app key is generated. When it adds real secrets, `bin/dev` reads them from Bitwarden Secrets Manager and hands them only to `php`, and they never touch the disk.

### One time setup

1. Set up `antonL95/devstack` next to this checkout as its readme describes, including any setup your Docker runtime needs.
2. Copy `.env.example` to `.env`. It holds only non secret configuration. The first `bin/dev up` generates a local `APP_KEY` in it.
3. Install the dependencies and start the stack:
   ```bash
   bin/dev composer install
   bin/dev bun install
   bin/dev up
   bin/dev artisan migrate
   ```

The stack serves the application at https://new-tech-builders.test and Vite at https://vite.new-tech-builders.test. The devstack router serves these names with certificates from its local CA, which the containers trust through the `devstack-ca` volume at `/etc/devstack`.

### Daily commands

| Command | What it does |
|---------|--------------|
| `bin/dev up` | Builds the images and starts the stack, with secrets from Bitwarden when the app lists any |
| `bin/dev restart` | Recreates `php` with freshly fetched secrets when the app lists any |
| `bin/dev down` | Stops the stack and keeps the data volumes. Stacks never start on their own, so after a reboot run `bin/dev up` in the projects you work on |
| `bin/dev down --others` | Stops every other `bin/dev` stack on this machine, of any project, and leaves this one running |
| `bin/dev secrets:check` | Lists which of the expected secrets Bitwarden holds, by name only |
| `bin/dev logs [service]` | Follows the logs |
| `bin/dev compose ...` | Runs any `docker compose` command against this checkout's stack |
| `bin/dev artisan ...` | Runs Artisan in the `php` container |
| `bin/dev tinker` | Opens Tinker in the `php` container |
| `bin/dev shell` | Opens bash in the `php` container |
| `bin/dev test` | Runs `composer test:unit-local` in the `tools` container |
| `bin/dev composer ...` | Runs Composer in a one off `tools` container with a random throwaway `APP_KEY`, for example `bin/dev composer lint` |
| `bin/dev bun ...` | Runs Bun in a one off `bun` container, for example `bin/dev bun add <package>` |
| `bin/dev tools ...` | Runs a command in the `tools` container with a random throwaway `APP_KEY` |

Always go through `bin/dev`, including `bin/dev compose` instead of a plain `docker compose`. A plain `docker compose up` recreates the app containers without secrets, and only `bin/dev` checks that `.env` has not been changed to point Compose somewhere else.

Add a secret only when it works outside this machine, such as an API key. Give everything else a fixed local value in `compose.dev.yaml`.

1. Install the Bitwarden Secrets Manager CLI `bws` from the [Bitwarden SDK releases](https://github.com/bitwarden/sdk-sm/releases).
2. Store the machine account access token in the macOS Keychain, once per Mac (the command prompts for it): `security add-generic-password -a "$USER" -s bws-dev -w`.
3. Create `.dev.local` in the project root (it is gitignored) with the id of the Bitwarden project: `echo 'BWS_PROJECT_ID=<project id>' > .dev.local`.
4. Create the secret in Bitwarden. Use the plain name when several apps share it, such as `OPENAI_API_KEY`, and the `NEW_TECH_BUILDERS_` prefix when only this app uses it. The prefixed one wins when both exist.
5. Add its name without the prefix to `x-app-secrets` in `compose.dev.yaml` and run `bin/dev restart`.

### Worktrees

Every git worktree gets its own stack named after its folder, served at `https://new-tech-builders-<folder>.test`. Inside a new worktree run `bin/dev worktree:init` (it copies `.env` with the worktree's URLs, without the app key, and `.dev.local` when there is one), then the install commands above. `bin/dev worktree:list` shows the stacks, `bin/dev worktree:remove <name> [--force]` deletes a worktree together with its containers and volumes (it keeps the branch and refuses uncommitted changes without `--force`), and `bin/dev worktree:prune` deletes stacks whose worktree was removed some other way.

### Files shared between projects and worktrees

The `tools` container uses the PHP tools image that devstack builds once for every project. The Playwright version it holds is set in `bin/dev` as `playwright_version`. Composer and Bun keep their downloads in the `devstack-composer-cache` and `devstack-bun-cache` volumes, which every project uses. `bin/dev worktree:init` clones `vendor` from the main checkout, which takes almost no disk space on APFS.

`node_modules` is a volume named after the hash of `bun.lock`, so worktrees with the same lockfile share one copy. Only `bun-install` can write to it, one install at a time, and every other container mounts it read only. Vite keeps its cache in volumes of its own stack. `bin/dev up` installs what is missing. Adding or updating a package changes the lockfile and therefore fills a new volume, which leaves other worktrees alone. `bin/dev node-modules:prune` deletes the volumes no worktree uses.

### Files the containers cannot change

The project is mounted read and write, because the containers install dependencies, format code and generate files. Files that run on the Mac outside Docker are mounted read only on top of it: `.git`, `.claude`, `.agents`, `.codex`, `.github`, `AGENTS.md`, `CLAUDE.md`, `.mcp.json`, `opencode.json`, `.idea`, `bin`, `compose.dev.yaml`, `Dockerfile`. Package code running in a container can therefore not plant a git hook or change what `bin/dev` or Compose starts. A new file of that kind needs an entry in `x-project-volumes` in `compose.dev.yaml`, repeated in the services that list their volumes one by one.

Supply chain protection: `bunfig.toml` refuses npm versions younger than seven days, `trustedDependencies` lists the only packages allowed to run install scripts, and Composer's `policy` blocks packages with security advisories or a malware flag.
