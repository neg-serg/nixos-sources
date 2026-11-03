# nixos-sources

Pinned build inputs for [neg-serg/nixos-config](https://github.com/neg-serg/nixos-config).

These files are fetched by hash from the [`v1` release](https://github.com/neg-serg/nixos-sources/releases/tag/v1)
instead of living in the config repository, because they are large blobs and/or
their upstreams are unreachable from the build region:

| asset | why it is hosted here |
| --- | --- |
| `vst2sdk-3.6.10.zip` | Steinberg VST2 SDK; upstream was archive.org, unreachable |
| `mprime-31.04b02.source.zip` | mersenne.org serves a stub page in this region |
| `sc_faust.zip` | 35 MB release archive of capital-G/sc_faust v0.1.2 |
| `dpkg-1.23.7.tar.xz` | launchpad source mirror is unreachable; Debian tarball kept here |
| `lsfg-vk-2.0.0-rc1.tar` | upstream rc tarball, later replaced by a different asset |

Every file is content-pinned by SHA-256 in the config repository, so re-uploading
or replacing an asset would fail the build instead of silently changing inputs.
