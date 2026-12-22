# AstralOS releases

Release metadata for the AstralOS updater.

The updater fetches this file on start:

    https://raw.githubusercontent.com/AstralOSProject/releases/main/releases.json

## Format

    {
      "releases": {
        "origin":      {"version": "1", "name": "Origin",      "debian": "trixie"},
        "hummingbird": {"version": "2", "name": "Hummingbird", "debian": "forky"}
      },
      "upgrades": {
        "origin": {
          "to": "hummingbird",
          "min_free_gb": 10,
          "iso": {"url": "https://.../astralos-2-hummingbird.iso"},
          "post_hooks": ["astralos-branding"]
        }
      }
    }

- `releases`: one entry per release. `version` and `name` are displayed,
  `debian` is the Debian suite the release is based on.
- `upgrades`: from codename to the next release. `to` names the target
  release, `min_free_gb` the disk space preflight.
- `iso`: optional. `url` for a single file (a `.sha256` sidecar next to it
  is verified automatically), or `parts` plus `sha256` for split files.
- `post_hooks` / `pre_hooks`: packages installed during the upgrade.

## Publishing

1. Upload the release packages to the AstralOS apt repository.
2. Upload the ISO (if any) and its `.sha256` to the CDN.
3. Edit `releases.json` and commit. Clients see it on their next refresh.

A release that should not be offered yet simply has no `upgrades` entry.
