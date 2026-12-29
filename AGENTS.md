# AGENTS.md

## Scope / layout
- MIT 6.5840-style lab repo (Raft course). Root has only `Makefile`, minimal `README.md`, and `src/`.
- Go module is `src/go.mod` (`module course`, Go 1.15). Run Go commands from inside `src/` (or package dirs under it), not repo root.
- Main implementation target: `src/raft/raft.go` (+ `util.go`/`persister.go` as needed).
- `src/raft/test_test.go` and `src/raft/config.go` are the lab test harness; their headers note grading uses the original versions—avoid changing them unless debugging locally and keep behavior compatible.

## Build / test commands (verified)
Run from `src/raft`:
- All Raft tests: `go test`
- Single test: `go test -run TestInitialElectionPartA`
- By lab part (regex): `go test -run PartA` (also `PartB`, `PartC`, `PartD` as tests exist)
- Race detector: `go test -race -run PartA`

From `src/` you can also target packages, e.g. `go test ./raft -run TestInitialElectionPartA`.

## Tooling quirks
- `src/tools/dstest` is a Python3 test runner (uses `typer` + `rich`) for repeated/concurrent runs. Run it from the package directory under test (it invokes `go test ...` in CWD). Example: `cd src/raft && ../tools/dstest -p 4 -n 20 -r --iter 20 TestInitialElectionPartA` (see script flags: `--sequential`, `--workers/-p`, `--iter/-n`, `--race`, `--verbose/-v`, `--output`).
- `src/tools/dslogs` pretty-prints Raft debug logs (Python3, `typer` + `rich`). It expects the `util.go` log format (`time term topic ...`) and topic codes like `VOTE/LEAD/TERM/LOG1/...`.
- Logging: `src/raft/util.go` `LOG()` is controlled by env `VERBOSE` (integer level; higher prints more; default effectively off). Example: `VERBOSE=1 go test -run TestInitialElectionPartA`.

## Repo-specific constraints
- `labrpc` simulates lossy/reordered/delayed networks; RPC args/reply structs must have exported (capitalized) field names and handlers must use pointer args/replies (see `src/labrpc/labrpc.go`).
- Raft uses `labgob` for encoding persistent/RPC-related state; follow existing lab conventions when persisting state.
- Root `Makefile` packages/submits labs (`make lab2a` ... `make lab4b`) by tarring `Makefile src`; it also runs `./.check-build ...` (script not present in this checkout). Treat as course submission helper, not a local build entrypoint.
- No CI/workflow files or extra lint/format configs found in repo; follow standard `gofmt`/Go conventions used by existing code.
