# AGENTS.md

## Cursor Cloud specific instructions

This is the **Go programming language source repository** — the official Go compiler, runtime, standard library, and toolchain.

### Building the toolchain

Build from source by running `src/make.bash`. The bootstrap compiler is the system Go at `/usr/lib/go-1.22`; `make.bash` auto-detects it via `$PATH`. The build takes ~45 seconds and produces binaries in `/workspace/bin/` (`go`, `gofmt`).

```
cd /workspace/src && ./make.bash
```

After building, use the locally-built toolchain at `/workspace/bin/go` with `GOROOT=/workspace`:

```
GOROOT=/workspace /workspace/bin/go <command>
```

### Running tests

- **Single package**: `GOROOT=/workspace /workspace/bin/go test <package> -count=1`
  - Example: `GOROOT=/workspace /workspace/bin/go test fmt -count=1`
- **Full test suite**: `cd /workspace/src && ./run.bash` (takes a long time; prefer single-package tests during development)
- **Compiler tests**: `GOROOT=/workspace /workspace/bin/go test cmd/compile/... -count=1`

### Linting / Formatting

- **go vet** (static analysis): `GOROOT=/workspace /workspace/bin/go vet <package>`
- **gofmt** (formatting check): `/workspace/bin/gofmt -l <file_or_dir>` (lists files that differ from gofmt style; no output = correctly formatted)

### Key caveats

- Always set `GOROOT=/workspace` when invoking `/workspace/bin/go`, otherwise it may pick up the system Go's standard library.
- After modifying compiler or runtime code, you must rebuild the toolchain (`src/make.bash`) before changes take effect. Standard library changes do not require a rebuild — `go test` recompiles automatically.
- The `--no-clean` flag to `make.bash` skips full rebuild and is faster for incremental work: `cd /workspace/src && ./make.bash --no-clean`.
- Do not use the system `/usr/bin/go` for development; always use `/workspace/bin/go` with `GOROOT=/workspace`.
