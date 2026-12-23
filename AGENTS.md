# AGENTS.md

This is a StartOS service-package repository — it builds a `.s9pk` for StartOS.

Develop it inside a StartOS packaging workspace created by `start-cli s9pk init-workspace`,
which provides the packaging guide and agent context one level up. If you're reading this in a
bare clone with no workspace, the full guide is at <https://docs.start9.com/packaging>.

## This repo

- **Never patch `utxoracle.py`**; it is vendored unmodified from upstream (`UPDATING.md`). Fixes go in `docker_entrypoint.sh` or upstream.
- **Don't copy the RPC cookie off the dependency mount**; a copy goes stale when Bitcoin rotates it on restart.
- **The base branch is `main`, not `master`**; the workflows name `main`.
