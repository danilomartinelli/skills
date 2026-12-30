---
name: orca-vps-workspace
description: Give a repository an Orca per-workspace environment on the owner's VPS, one Docker container per workspace, reusing the sign-ins already set up for aflume-web. Use when asked to set up, replicate or repair a VPS workspace recipe for a repository.
---

# Orca workspaces on the VPS

Adapt the working aflume-web recipe to the repository in the current directory. Load `orca skills get orca-per-workspace-env` for the recipe contract and doctor semantics; the decisions below replace its interview.

## Reference

Read the working recipe from aflume-web's `origin/main` (`git -C <path> fetch`, then `git -C <path> show origin/main:<file>`), so its checked-out branch does not matter:

- path: `/Users/danilomartinelli/Workspace/github.com/aflume-labs/aflume-web`
- files: `scripts/orca-vm/`, `orca.yaml`, `docs/codebase/STACK.md` section "Orca workspaces"

aflume-web stays unchanged.

## Decisions

- Docker host: the one in `~/.config/aflume/orca-vm.env`.
- One disposable `--privileged` container per workspace, with nested Docker, reached over SSH through the host.
- Image: `FROM aflume-orca:base`, which already carries Claude Code, Codex, OMP, `gh`, CodeGraph, Wrangler, the Coolify CLI, skillshare, Deno, the system libraries for Playwright's browsers, sshd and the entrypoint. Add only what this repository's manifests and CI need on top.
- Sign-ins: reuse the volumes `aflume-orca-{claude,codex,omp,gh,wrangler,coolify}` at the same mount points. Claude, Codex and the CLIs are already signed in there.
- Skills and MCP servers: skillshare installs both from `danilomartinelli/skills`; the servers are in its `mcp.yaml`. Copy `scripts/orca-vm/skillshare/` and the skillshare steps of `auth.sh` and `create.sh` unchanged. A new server goes into `mcp.yaml`, never into one repository's recipe.
- Env files: `create.sh` copies the ignored env files named in `AFLUME_ORCA_ENV_FILES` from the desktop checkout into the container. Set this repository's default to its local development files.
- Browsers: when the repository uses Playwright, install its browsers in `auth.sh commit` and in `scripts.setup`, at the lockfile version. Agents also have `orca browser` for page checks, which needs no setup.

## Adapt

- Name images, containers, the auth container and the config overrides after this repository. Only the sign-in volumes keep the `aflume-orca-` prefix.
- Take the repo slug, project root, default branch, runtime versions and system packages from this repository.
- Write `scripts.setup` in `orca.yaml`, and add `.codegraph/**` to `.worktreeinclude` with `.codegraph/` ignored by git.

## Traps already paid for

- Claude Code keeps its account and user MCP servers in `~/.claude.json`, outside the volumes. Copy it from the `aflume-orca:auth` image into the auth container before committing. Codex and OMP configuration already lives in the volumes.
- Refresh tokens are single-use: a copy of a credential in an image or a second volume logs the others out.
- With the sign-ins reused, the auth phase needs no login. Ask for one only for a check that fails.
- Ask the owner before adding an env file that holds production credentials to the default list. Containers are `--privileged`, and every agent in one can read its files.
- Env files never go into an image: copy them when the workspace is created, not in `auth.sh`.
- `.worktreeinclude` needs `.env*`, or the worktrees Orca creates inside the container start without the copied files.
- The pstack skills link to a library at its absolute desktop path. `create.sh` installs it there; without it `poteto-mode` loads but cannot read its runtime guide.

## Run it

1. Ask for OK once, covering the image build on the VPS, the authenticated image and the `--provision` loop. Done when the owner answers.
2. Work on a new branch: scripts, `orca.yaml`, docs.
3. Build, commit the authenticated image, then loop `orca vm recipe doctor <id> --repo-path . --provision --json` until no check fails or warns.
4. Ask the owner to create a workspace with **Run on** set to the recipe. The Orca CLI cannot do it, and the composer reads `orca.yaml` from the primary checkout, so that checkout must be on your branch.
5. In that workspace's environment (`orca host list --json`, then `orca terminal create --environment <id>`), run `orca vm env doctor --run-setup --json > <file>` and read the file. Also run `skillshare doctor`, check that the env files arrived with mode `0600`, and launch one Playwright browser if the repository uses it. Done when no check fails and every warning is explained.
6. Commit and open a PR. The owner decides the merge.

Report what each doctor returned, what was skipped, and that every workspace can act with the shared GitHub, Cloudflare and Coolify sign-ins.
