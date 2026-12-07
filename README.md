# nixos-sources

Pinned build inputs for [neg-serg/nixos-config](https://github.com/neg-serg/nixos-config)
and the package repositories it consumes
([nixos-pkgs](https://github.com/neg-serg/nixos-pkgs),
[nixos-music](https://github.com/neg-serg/nixos-music)).

These files are release assets of [`v1`](../../releases/tag/v1), not tracked
files: they are large blobs and/or their upstream is unreachable from the build
region, and keeping them out of the tree keeps clones small. Every consumer pins
the exact bytes with a SHA-256 in its own recipe, so replacing an asset fails the
fixed-output fetch instead of silently changing a build input.

| asset | consumer | why it is hosted here |
| --- | --- | --- |
| `a2jmidid-12.tar.gz` | nixos-config, `overlays/vendored-sources.nix` | nixpkgs fetches from `gitea.ladish.org`, unresolvable from the build sandbox; this is the GitHub mirror of tag `12` |
| `a2jmidid-siginfo.tar.gz` | same | the `siginfo` submodule that build needs (`sigsegv.c`, `a2jmidid.c`) |
| `fuzzysearchdatabase-23122d1.tar.gz` | same | `bitbucket.org` is DNS-poisoned here, and vcv-rack fetches it through its own `fetchFromBitbucket` call, which no attribute override reaches |
| `pffft-74d7261.tar.gz` | same | `bitbucket.org` again: the direct `pkgs.pffft` build and vcv-rack's `dep/` fetch |
| `untangle-1.2.1.tar.gz` | nixos-config, `overlays/dev.nix` and `flake/lib.nix` | the upstream tag was re-pushed, so the nixpkgs source pin fails with a hash mismatch |
| `Alkano-aio-0.0.1.tar.gz` | nixos-config, `modules/user/nix-maid/gui/alkano-aio.nix` | the upstream `neg-serg/Alkano-aio` repository was deleted (404); this asset is what keeps the build alive |
| `malw-hosts.txt` | nixos-config, `just unbound-hosts` | snapshot of the malware/telemetry blocklist `hosts/trantor/unbound-hosts.nix` is generated from |
| `malw-hosts-allow.txt` | same | the allow list subtracted from that snapshot |
| `lsfg-vk-2.0.0-rc1.tar` | nixos-pkgs, `packages/lsfg-vk` | `builds.lsfg-vk.dev` is unreachable here: the direct pack download hangs and cgit snapshots are disabled |
| `sc_faust.zip` | nixos-music, `pkgs/sc-faust` | GitHub release downloads are unreliable from this host and the flake has to stay pure; a 35 MB archive carrying the 119 MB statically linked `.so` |
| `vst2sdk-3.6.10.zip` | nixos-music, `pkgs/vstplugin` | Steinberg VST2 SDK; the archive.org copy is region-blocked |

To add an asset: upload it to the `v1` release, pin `url` and `hash` in the
consumer's recipe, then add the row here. To remove one, start from the
consumers — a row is dead only once no repository pins it any more.

## Mirrored sources

The two directories below are the exception to the rule above: they are tracked
files, because nixos-config consumes them as flake inputs and needs a git
repository, not a tarball. Both upstreams live on `codeberg.org`, which answers
HTTP 503 from the build region for hours at a time, so a pin that follows
upstream directly breaks every evaluation without warning.

| directory | upstream | license | revision here |
| --- | --- | --- | --- |
| `bootvine/` | https://codeberg.org/wvhulle/bootvine | GPL-3.0 | `c3011df` |
| `nix-maid/` | https://codeberg.org/viperML/nix-maid | MIT | `d104b74` |

nixos-config pins both as `git+https://github.com/neg-serg/nixos-sources` with
`dir = "<directory>"`, so a commit here is what moves the pin:
`tack update bootvine nix-maid`. The trees are verbatim copies — do not edit
them here, or the copy stops being a mirror.

Sync one of them (Codeberg being up is the precondition; the copies carry no
upstream history, so a mirror clone is not an option):

```bash
git clone --depth 1 https://codeberg.org/viperML/nix-maid /tmp/nix-maid
rsync -a --delete --exclude .git /tmp/nix-maid/ nix-maid/
git add -A nix-maid && git commit -m 'sync nix-maid to <short-rev>'
```

Then update the revision in the table. `git subtree pull --squash
--prefix=<directory> <codeberg-url> main` does the same thing in one step if a
subtree merge point is created once with `git subtree add`.
