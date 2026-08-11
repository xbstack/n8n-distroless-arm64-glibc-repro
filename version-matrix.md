# Version matrix

| Date | Host | Image | Python startup | Exit | Evidence |
| --- | --- | --- | --- | ---: | --- |
| 2026-08-11 | ARM64 Docker Desktop | `n8nio/runners:2.26.9-distroless` | `Python 3.13.14` | 0 | working control |
| 2026-08-11 | ARM64 Docker Desktop | `n8nio/runners:2.33.7-distroless` | symbol lookup failure | 127 | regression reproduced |
| 2026-08-11 | ARM64 Docker Desktop | derived 2.33.7 with only Debian 13 `libc.so.6` copied back | same symbol lookup failure | 127 | single-file repair disproven |

## Current conclusion

The published 2.33.7 distroless image reproduces the ARM64 startup regression while 2.26.9 works on the same host. The full upstream Dockerfile alignment proposal has not been locally rebuilt and therefore remains an upstream fix direction, not XBSTACK-verified repair evidence.
