# n8n distroless ARM64 glibc mismatch reproduction

This lab independently reproduces n8n issue #35913 on an Apple Silicon / Docker Desktop ARM64 environment.

Upstream issue: https://github.com/n8n-io/n8n/issues/35913

## Result

On 2026-08-11, the same Python entry point was tested in two published `n8nio/runners` images:

| Image | ARM64 result |
| --- | --- |
| `n8nio/runners:2.26.9-distroless` | PASS — `Python 3.13.14` |
| `n8nio/runners:2.33.7-distroless` | FAIL — exit 127, `__tunable_is_initialized, version GLIBC_PRIVATE` |

The regression therefore reproduces locally without starting n8n itself: the Python task runner cannot start in the newer distroless image.

## Environment

- Host architecture: `arm64`
- Container runtime architecture: `arm64`
- Runtime: Docker Desktop
- Reproduction date: 2026-08-11
- Network/model/API keys: none required after image pull

## Reproduce

Working control:

```bash
docker run --rm \
  --entrypoint /opt/runners/task-runner-python/.venv/bin/python \
  n8nio/runners:2.26.9-distroless \
  --version
```

Observed:

```text
Python 3.13.14
```

Regression:

```bash
docker run --rm \
  --entrypoint /opt/runners/task-runner-python/.venv/bin/python \
  n8nio/runners:2.33.7-distroless \
  --version
```

Observed:

```text
/opt/runners/task-runner-python/.venv/bin/python: symbol lookup error: /lib/aarch64-linux-gnu/libc.so.6: undefined symbol: __tunable_is_initialized, version GLIBC_PRIVATE
```

## Upstream source boundary

At the time of this reproduction, n8n's `Dockerfile.distroless` uses a Debian 12 Python builder (`python:${PYTHON_VERSION}-slim-bookworm`) and a Debian 13 final runtime (`gcr.io/distroless/cc-debian13`). Its runtime-prep stage copies architecture-specific libraries from the Python builder into the final filesystem. That matches the boundary described in issue #35913.

This repository does **not** claim that every copied library is independently proven to be the root cause. It records the published-image regression and a diagnostic control below.

## Diagnostic control: replacing only `libc.so.6` is insufficient

`fixed/Dockerfile.libc-control` derives from the broken 2.33.7 image and copies Debian 13's `libc.so.6` from `gcr.io/distroless/cc-debian13` over the staged path. The image still fails with the same symbol lookup error.

This disproves the tempting but incomplete workaround “replace one libc file.” A production fix should align the runtime ABI as a coherent set rather than patching a single library in the final image.

## Verified workaround

For this ARM64 reproduction, pinning the task-runner sidecar to `n8nio/runners:2.26.9-distroless` restores Python startup. See `fixed/README.md` for scope and caveats.

## Files

```text
.
├── README.md
├── LICENSE
├── .gitignore
├── repro/
│   └── README.md
├── fixed/
│   ├── README.md
│   └── Dockerfile.libc-control
├── logs/
│   ├── arm64-results.txt
│   └── results.json
├── version-matrix.md
├── issue-comment-draft.md
└── distribution.md
```

## Publication rule

The evidence can be used in the upstream issue because the regression and the working control were both reproduced locally. The comment must lead with environment and measured output. Do not present the upstream suggested Dockerfile direction as locally verified until a full rebuilt n8n runner image passes the same test.

## XBSTACK deep-dive article

For the full troubleshooting write-up, affected-version boundary, failed libc-only diagnostic, rollback caveats, and permanent-fix verification checklist, see [n8n 2.33.7 Distroless ARM64 GLIBC_PRIVATE Error: Reproduction and Workaround](https://www.xbstack.com/en/ai/n8n-distroless-arm64-glibc-error/?utm_source=github&utm_medium=referral&utm_campaign=n8n_distroless_arm64_glibc&utm_content=repository_readme).
