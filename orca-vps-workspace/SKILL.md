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
- Image: `FROM aflume-orca:base`, which already carries Claude Code, Codex, OMP, `gh`, CodeGraph, Wrangler, the Coolify CLI, sshd and the entrypoint. Add only what this repository's manifests and CI need on top.
- Sign-ins: reuse the volumes `aflume-orca-{claude,codex,omp,gh,wrangler,coolify}` at the same mount points. Claude, Codex, Paper (remote MCP, OAuth) and the CLIs are already signed in there.

## Adapt

- Name images, containers, the auth container and the config overrides after this repository. Only the sign-in volumes keep the `aflume-orca-` prefix.
- Take the repo slug, project root, default branch, runtime versions and system packages from this repository.
- Write `scripts.setup` in `orca.yaml`, and add `.codegraph/**` to `.worktreeinclude` with `.codegraph/` ignored by git.

## Traps already paid for

- Claude Code keeps its account and user MCP servers in `~/.claude.json`, outside the volumes. Copy it from the `aflume-orca:auth` image into the auth container before committing. Codex and OMP configuration already lives in the volumes.
- Refresh tokens are single-use: a copy of a credential in an image or a second volume logs the others out.
- With the sign-ins reused, the auth phase needs no login. Ask for one only for a check that fails.

## Run it

1. Ask for OK once, covering the image build on the VPS, the authenticated image and the `--provision` loop. Done when the owner answers.
2. Work on a new branch: scripts, `orca.yaml`, docs.
3. Build, commit the authenticated image, then loop `orca vm recipe doctor <id> --repo-path . --provision --json` until no check fails or warns.
4. Ask the owner to create a workspace with **Run on** set to the recipe. The Orca CLI cannot do it, and the composer reads `orca.yaml` from the primary checkout, so that checkout must be on your branch.
5. In that workspace's environment (`orca host list --json`, then `orca terminal create --environment <id>`), run `orca vm env doctor --run-setup --json > <file>` and read the file. Done when no check fails and every warning is explained.
6. Commit and open a PR. The owner decides the merge.

Report what each doctor returned, what was skipped, and that every workspace can act with the shared GitHub, Cloudflare and Coolify sign-ins.
