I independently reproduced this on an ARM64 Docker Desktop host on 2026-08-11.

Environment:

- host architecture: `arm64`
- Docker server architecture: `arm64`
- no n8n workflow/model/API key involved; this tests the Python runner entry point directly

Measured control:

```text
n8nio/runners:2.26.9-distroless
exit 0
Python 3.13.14
```

Measured regression on the same host:

```text
n8nio/runners:2.33.7-distroless
exit 127
/opt/runners/task-runner-python/.venv/bin/python: symbol lookup error: /lib/aarch64-linux-gnu/libc.so.6: undefined symbol: __tunable_is_initialized, version GLIBC_PRIVATE
```

I also tested a narrow diagnostic control: derive from `2.33.7-distroless` and copy only Debian 13's `libc.so.6` back from `gcr.io/distroless/cc-debian13`. That still exits 127 with the same error, so replacing one libc file is not sufficient.

The current upstream Dockerfile still shows the Debian-generation boundary described here: Python builder on `slim-bookworm`, runtime-prep copying architecture-specific libraries from that builder, and final runtime on `cc-debian13`.

Verified temporary workaround in this environment: pin `n8nio/runners:2.26.9-distroless` while evaluating the compatibility/security trade-offs.

I have **not** rebuilt the full n8n runner from source with the suggested `slim-trixie` / Debian-aligned change, so I am not claiming that direction as locally verified yet.

Minimal reproduction, logs and version matrix:

https://github.com/xbstack/n8n-distroless-arm64-glibc-repro
