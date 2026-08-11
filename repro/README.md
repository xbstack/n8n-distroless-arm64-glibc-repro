# Reproduction commands

Run on an ARM64 Docker host.

## Control

```bash
docker run --rm \
  --entrypoint /opt/runners/task-runner-python/.venv/bin/python \
  n8nio/runners:2.26.9-distroless \
  --version
```

Expected from the 2026-08-11 XBSTACK control:

```text
Python 3.13.14
```

## Regression

```bash
docker run --rm \
  --entrypoint /opt/runners/task-runner-python/.venv/bin/python \
  n8nio/runners:2.33.7-distroless \
  --version
```

Observed on the same ARM64 Docker host:

```text
/opt/runners/task-runner-python/.venv/bin/python: symbol lookup error: /lib/aarch64-linux-gnu/libc.so.6: undefined symbol: __tunable_is_initialized, version GLIBC_PRIVATE
```

The regression command exits with status 127.
