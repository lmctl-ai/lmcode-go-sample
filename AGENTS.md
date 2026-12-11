# AGENTS.md

Go shop sample host for lmcode bytecode, using the public `github.com/lmctl-ai/lmcode-go` module with CGO disabled. Entry points: `host.go` (domain objects, registry callbacks) and `main.go` (CLI protocol). The suite in `sample-suite` is pinned by `suite.lock`.

## Start here

- Read [durable-memory/index.md](durable-memory/index.md) first; it is the durable project memory (purpose, decisions, build/test, gotchas, status).
- Then read [README.md](README.md) for the usage overview and the entry points named there.

## Build and test

Tests are driven by lmscript: `./test.sh` runs `test.lms` through the compiler named by `LMSCRIPT_BIN` (default `lmscript` on PATH; install with `npm install -g @lmctl-ai/lmctl` or point at a mono-main build when the pins require it). Needs Go 1.26, Python 3, Node 24 and Bash. `go build ./...` builds the host; `scripts/sync-suite.py` refreshes the suite from lmcode-cpp.

## Rules for agents

- Pinned and vendored content (`*.lock` files, `std/`, `sample-suite/`, `vendor/`, conformance vectors) is canonical elsewhere. Do not hand-edit it; update it through the repo's sync scripts and check the lock afterwards.
- The bytecode format is DSLB v6 only; older versions are refused on purpose.
- Do not edit CI workflows (`.github/workflows/`) as a side effect of other work.
- Never commit secrets, tokens or transcripts. Keep durable-memory Markdown only, one h1 per file, no emoji.
- Keep changes small and update the matching durable-memory chapter when behavior or status changes.
