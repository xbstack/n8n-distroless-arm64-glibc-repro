# Distribution plan

## Upstream issue

- Issue: `https://github.com/n8n-io/n8n/issues/35913`
- Status checked: open on 2026-08-11.
- Post only the locally measured evidence; do not claim an upstream fix is verified.

## Stable campaign

```text
utm_source=github
utm_medium=referral
utm_campaign=n8n_distroless_arm64_glibc
```

Repository README link suffix:

```text
utm_content=repository_readme
```

The upstream Issue comment intentionally links only to the public reproduction repository. It does not carry an XBSTACK UTM URL, so no `utm_content=issue_comment` placement is recorded.

## Publication order

1. Publish the evidence repository at `https://github.com/xbstack/n8n-distroless-arm64-glibc-repro`.
2. Verify its public URL and README rendering.
3. Post the evidence-first comment from `issue-comment-draft.md` to issue #35913.
4. Keep the upstream Issue comment free of unrelated promotional links; link only to the reproduction repository.
5. Add an XBSTACK article link only if a separate article passes the new-URL gate and contains a fully verified fix/workaround boundary.
6. Record the repository README's XBSTACK referral URL in `docs/utm-ledger.csv` after publication, never before.
