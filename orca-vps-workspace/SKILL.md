---
name: orca-vps-workspace
description: Set up, replicate or repair Orca VPS workspaces for a repository, including broken OMP MCP sign-ins, Linear access or Wrangler account selection inside a workspace.
---

# Orca workspaces on the VPS

Adapt the working aflume-web recipe to the repository in the current directory. Load `orca skills get orca-per-workspace-env` for the recipe contract and doctor semantics; the decisions below replace its interview.

## Reference

Read the working recipe from aflume-web's `origin/main` (`git -C <path> fetch`, then `git -C <path> show origin/main:<file>`), so its checked-out branch does not matter:

- path: `/Users/danilomartinelli/Workspace/github.com/aflume-labs/aflume-web`
- files: `scripts/orca-vm/`, `tests/orca-omp-auth.test.mjs`, `.worktreeinclude`, `orca.yaml`, `docs/codebase/STACK.md` section "Orca workspaces"

Check the reference with `git -C <path> show origin/main:scripts/orca-vm/omp-auth.sh`. If it is missing, look for the open aflume-web VPS authentication PR and use its head for the helper, test and worktree entries. If neither has the helper, stop rather than copying the old recipe.

aflume-web stays unchanged.

## Decisions

- Docker host: the one in `~/.config/aflume/orca-vm.env`.
- One disposable `--privileged` container per workspace, with nested Docker, reached over SSH through the host.
- Image: `FROM aflume-orca:base`, which already carries Claude Code, Codex, OMP, `gh`, CodeGraph, Wrangler, the Coolify CLI, skillshare, Deno, the system libraries for Playwright's browsers, sshd and the entrypoint. Add only what this repository's manifests and CI need on top.
- Sign-ins: reuse the volumes `aflume-orca-{claude,codex,omp,gh,wrangler,coolify}` at the same mount points. Claude, Codex and the CLIs are already signed in there.
- Daemon isolation: inside the shared `.omp` volume, mount a private anonymous volume at `/home/orca/.omp/run` with `volume-nocopy`. Set owner `orca:orca` and mode `0700` before starting OMP. Keep `docker rm -v` for cleanup. Sharing the daemon socket can start CodeGraph or Screenplay in a different container where the requested checkout does not exist.
- Skills and MCP servers: skillshare installs both from `danilomartinelli/skills`; the servers are in its `mcp.yaml`. Copy `scripts/orca-vm/skillshare/` unchanged, and the skillshare and pstack library steps of `auth.sh` and `create.sh`. Have both scripts send `skillshare/` from the desktop, as `auth.sh start` does: aflume-web's `create.sh` reads it from the container's checkout of the default branch, where a new repository does not have it until the PR merges. A new server goes into `mcp.yaml`, never into one repository's recipe.
- OMP: copy the reference's `omp-auth.sh` and its regression test. After `skillshare sync mcp` and before `recipe_result`, run `in_container "$project_root" < "$(dirname "${BASH_SOURCE[0]}")/omp-auth.sh" >&2` from the desktop. The helper binds the existing `gh` and `aflume` Coolify CLI sign-ins only to the approved endpoints. Keep the shared login names and URLs even when changing the repository slug. Never put tokens in the catalog, image, logs or project files.
- Env files: `create.sh` copies the ignored env files named in `AFLUME_ORCA_ENV_FILES` from the desktop checkout into the container. Set this repository's default to its local development files.
- Browsers: when the repository uses Playwright, install its browsers in `auth.sh commit` and in `scripts.setup`, at the lockfile version. Agents also have `orca browser` for page checks, which needs no setup.

## Adapt

- Name images, containers, the auth container and the config overrides after this repository. Only the sign-in volumes keep the `aflume-orca-` prefix.
- Take the repo slug, project root, default branch, runtime versions and system packages from this repository.
- Write `scripts.setup` in `orca.yaml`. Include `.codegraph/**`, `.omp/.mcp.json` and `.omp/APPEND_SYSTEM.md` in `.worktreeinclude`. Ignore `.codegraph/` in git. The helper excludes the two generated files via `.git/info/exclude`. Add `.env*` only when this recipe copies env files.

## Repair

Compare the target's recipe and `.worktreeinclude` with the reference. Preserve intentional differences (package manager, setup, env policy and provider settings). For a desktop-only change, skip image builds. In an existing workspace, run the desktop helper over the trusted SSH connection as `orca`, passing the absolute checkout path to `bash -s --`. Repeat for each active linked worktree in that container; never overwrite a conflicting user file. Reload MCP in the affected session when idle. Do not restart active agents.

## Check access in a linked worktree

Run these checks inside the actual VPS worktree, not on the Mac. A successful recipe doctor, `skillshare mcp check`, or agent login does not prove MCP access.

1. Run `node --test tests/orca-omp-auth.test.mjs` on the desktop. In the workspace verify both generated files are present and ignored, and that `skillshare sync mcp -n` has no conflicts. Before the PR merges the remote default branch may lack the `.worktreeinclude` entries; check inheritance again on the merged branch.
2. In a fresh OMP session run `/mcp list`. Account for every server in the catalog. Call GitHub `get_me`, Coolify `get_current_team` and Cloudflare `whoami`; report success only, never returned identities. GitHub OAuth without a registered client can return 404. Coolify uses a bearer token. For those two, check the CLI logins and the project override, not `/mcp reauth`. Use `/mcp reauth <server>` individually for OAuth servers that need consent.
3. Read a known issue with the Linear MCP. Test `orca linear issue <identifier> --json` separately on the same host. Report `linear_not_connected` separately even when Settings says connected. Use the MCP for tickets; do not copy a desktop key or substitute stale transcripts.
4. To check the shared Wrangler login, run `wrangler r2 bucket list --env-file /dev/null` from the checkout. Report the result without bucket names. The checkout's dotenv account can differ; never silently change a write target.
5. Confirm `~/.omp/run` is a separate mount. With another repository running, verify CodeGraph and Screenplay reach connected or idle in `/mcp list`. For `spawnRaw ... No such file or directory` despite a working executable, check daemon isolation first. Existing containers need recreation to gain a mount; preserve work and ask before replacing one.

## Traps already paid for

- `aflume-orca:base` on the VPS can be older than its Dockerfile, and each repository's images keep the base they were built from. After rebuilding the base, rebuild this repository's base and authenticated images, in that order, and recreate its workspaces.
- `~/.claude/skills` is in a shared volume, but its links point to `~/.config/skillshare/skills`, which comes from each image. Without the skillshare steps, Claude Code sees only broken links. Codex and OMP read `~/.agents/skills`, also from the image, and see no shared skills.
- Claude Code keeps its account and user MCP servers in `~/.claude.json`, outside the volumes. Copy it from the `aflume-orca:auth` image into the auth container before committing. Codex and OMP configuration already lives in the volumes.
- Refresh tokens are single-use: a copy of a credential in an image or a second volume logs the others out.
- With the sign-ins reused, the auth phase needs no login. Ask for one only for a check that fails.
- Ask the owner before adding an env file that holds production credentials to the default list. Containers are `--privileged`, and every agent in one can read its files.
- Env files never go into an image: copy them when the workspace is created, not in `auth.sh`.
- The pstack skills link to a library at its absolute desktop path. `create.sh` installs it there; without it `poteto-mode` loads but cannot read its runtime guide.

## Run it

1. Ask for OK once, covering the image build on the VPS, the authenticated image and the `--provision` loop. Done when the owner answers.
2. For image changes, compare `docker image inspect -f '{{.Created}}' aflume-orca:base` on the VPS with the last commit to `scripts/orca-vm/Dockerfile` and `entrypoint.sh` on aflume-web's `origin/main`. If the image is older, run `bash scripts/orca-vm/base-image.sh` in an up-to-date aflume-web checkout. Done when the image is newer and `docker run --rm --entrypoint skillshare aflume-orca:base --version` works.
3. Work on a new branch: scripts, `orca.yaml`, docs.
4. Build and commit authenticated images only when needed. Run `orca vm recipe doctor <id> --repo-path . --json` first, then repeat with `--provision` until no check fails or warns. Verify cleanup.
5. Ask the owner to create a workspace with **Run on** set to the recipe. The Orca CLI cannot do it, and the composer reads `orca.yaml` from the primary checkout, so that checkout must be on your branch.
6. In that workspace's environment (`orca host list --json`, then `orca terminal create --environment <id>`), run `orca vm env doctor --run-setup --json > <file>` and read the file. Also run `skillshare doctor`, confirm that `find ~/.claude/skills ~/.agents/skills -xtype l` prints nothing and that both contain `poteto-mode/SKILL.md`, check that the env files arrived with mode `0600`, and launch one Playwright browser if the repository uses it. Done when no check fails and every warning is explained.
7. Complete "Check access in a linked worktree". Distinguish verified reads, blocked sign-ins and checks not run. Commit and open a PR. The owner decides the merge.

Report what each doctor returned, what was skipped, and that every workspace can act with the shared GitHub, Cloudflare and Coolify sign-ins.
