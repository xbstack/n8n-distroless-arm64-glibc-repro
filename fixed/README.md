# Verified workaround and fix boundary

## Verified today

On the ARM64 environment used for this lab, pinning the task runner image to:

```text
n8nio/runners:2.26.9-distroless
```

allows the Python runner to start and print:

```text
Python 3.13.14
```

This is a **version pin workaround**, not a long-term fix. It should be evaluated against any features/security updates required by the deployment before production use.

## Not verified as a complete fix

Upstream issue #35913 suggests aligning the Python builder and final distroless runtime to the same Debian generation, either by moving the Python builder to Debian 13 (`slim-trixie`) or using a Debian 12 final runtime.

That direction is consistent with the reported Dockerfile mismatch, but this lab has not rebuilt the full n8n runner image from source with either change. Do not describe it as locally verified yet.

## Failed diagnostic control

`Dockerfile.libc-control` replaces only `libc.so.6` in the published 2.33.7 image with the Debian 13 distroless copy. The resulting image still exits 127 with the same `__tunable_is_initialized` error.

Conclusion: replacing a single libc file is not a sufficient repair for this image. Treat the ABI/library set as a unit.
