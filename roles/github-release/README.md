# GitHub Release Role

Downloads one asset of a GitHub release, verified against the release's sha256 checksums file. Included by the
role that needs it.

## Required Variables

```yaml
github_release_repo: "juanfont/headscale"
github_release_version: "v0.29.8"   # or "latest"
github_release_asset: "headscale_0.29.8_linux_{{ github_release_arch }}"   # amd64/arm64
github_release_dest: "/usr/bin/headscale"
```

## Notes

- `latest` looks up the newest release tag in the GitHub API (60 unauthenticated requests per hour per IP), and
  can upgrade on any run. `github_release_tag` holds the tag, for asset names with the version in them; after
  the role, the tag is in `github_release_latest.json.tag_name`.
