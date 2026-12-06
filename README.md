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
| `mprime-31.04b02.source.zip` | nixos-pkgs, `overlays/migrated.nix` | the mersenne.org download host is region-blocked |
| `sc_faust.zip` | nixos-music, `pkgs/sc-faust` | GitHub release downloads are unreliable from this host and the flake has to stay pure; a 35 MB archive carrying the 119 MB statically linked `.so` |
| `vst2sdk-3.6.10.zip` | nixos-music, `pkgs/vstplugin` | Steinberg VST2 SDK; the archive.org copy is region-blocked |

To add an asset: upload it to the `v1` release, pin `url` and `hash` in the
consumer's recipe, then add the row here. To remove one, start from the
consumers — a row is dead only once no repository pins it any more.
