# Astral Updater

The AstralOS updater, including whole-OS release upgrades (for example
1 Origin to 2 Hummingbird).

## Layout

- `src/main.js` - GTK UI (hero card, release status, update button)
- `src/upgrade.js` - upgrade engine: metadata, plan detection, preflight
  checks, apt suite switch, full upgrade, os-release update, recovery marker
- `src/upgrade-cli.js` - command line front end (`astralos-upgrade`)
- `tests/upgrade-test.js` - sandbox tests (fake root, fake apt runner)
- `data/releases.json` - example upgrade metadata

## Release metadata

The release list is fetched from the network:

1. `$ASTRAL_UPGRADE_URL` when set
2. the URLs listed in `/etc/astralos/upgrade/metadata-url`
3. the built-in CDN and GitHub defaults

The last good copy is cached in `/var/cache/astralos/upgrade/releases.json`
and used when offline, with `/etc/astralos/upgrade/releases.json` as the
final fallback. Publishing a release is uploading that JSON file, nothing
needs to be repackaged or reinstalled.

The planner compares the target version with the running `VERSION_ID`
(`1` < `1 RC2` < `1.1` < `2`), so an already-updated system is not offered
the same release again. A failed upgrade leaves a marker and the plan
resumes from it, even if Debian's base-files has rewritten `os-release`.

## Release sequence

One `origin` entry advances through the pre-releases, so the upgrade
entry stays the same and only the version changes:

| When | `releases.origin.version` | `upgrades` |
|---|---|---|
| RC1 out | `1.0.0.0-rc1` | `{}` |
| RC2 out | `1.0.0.0-rc2` | `{"origin": {"to": "origin", "min_free_gb": 10}}` |
| final out | `1.0.0.0` | same entry |

A system reporting `1` (the first release) counts as older than `1.0.0.0-rc1` because it has fewer version components. `-rcN` suffixes
are treated as pre-releases, so the order is
`1` < `1.0.0.0-rc1` < `1.0.0.0-rc2` < `1.0.0.0`. Use the four-part form
for pre-releases.

When the upgrade also jumps the Debian base (for example Origin to
Hummingbird), add `"post_hooks": ["astralos-desktop"]` to the upgrade
entry. Post hooks are installed with `--reinstall`, so the desktop layer's
postinst runs last and restores the branding that Debian's packages
overwrote.

## How a release upgrade works

An upgrade moves both apt suites: the Debian base (trixie to forky) and
the AstralOS suite (origin to hummingbird). The engine:

1. Reads the running release from `/etc/os-release` and the target from
   the release metadata.
2. Runs preflight checks: dpkg consistency, free disk space, network,
   and (on a real root) refuses to run from live media or as a non-root user.
3. Writes `/etc/astralos-upgrade`, updates apt, downloads all packages
   against the old sources, switches the suites, then runs
   `apt-get dist-upgrade`.
4. Runs optional pre/post hook packages, autoremoves obsolete packages,
   updates `/etc/os-release`, flags `/run/reboot-required` and removes the
   marker.

On failure the marker and the original apt sources stay behind
(`/etc/astralos-upgrade.sources.json`) so the state is recoverable.

## Usage

```sh
./astralos-upgrade --check      # is an upgrade available?
./astralos-upgrade --dry-run    # what would be done?
sudo ./astralos-upgrade --yes   # do it
```

`--url=URI` overrides the metadata location and `--metadata=PATH` reads a
local file instead. `--fetch-iso` downloads the release image if the
metadata has one. The GUI triggers the same path through
`pkexec astralos-upgrade --yes`.

## Package and repository

The desktop layer is packaged as `astralos-desktop` and served from a
signed flat apt repository hosted in `AstralOSProject/releases` on
GitHub. The archive key is shipped at
`/usr/share/keyrings/astralos-archive-keyring.gpg` and the source is in
`/etc/apt/sources.list.d/astralos.sources`.

```sh
SIGNING_KEY=909B77D051829D7BA4D785439D1AD1239E7798B9 \
VERSION=1~rc2-4 ./system/packages/build-astralos-desktop.sh
```

Then upload the contents of `.build/astralos-desktop/out/repo` to the
`apt/` folder of the releases repository.

## Test

```sh
gjs -m tests/upgrade-test.js
```

The tests build a sandbox root and a fake command runner, so nothing on
the real system is touched.
