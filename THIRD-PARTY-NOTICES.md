# Licensing and source for DTLOS RC7

The [MIT license](LICENSE) covers original DTLOS code and artwork only. It does not replace the licenses of Debian packages, bundled software, fonts, or firmware.

## Debian packages and firmware

DTLOS RC7 includes Debian 13 packages. Each package retains its own copyright and license; on an installed system, look in `/usr/share/doc/<package>/copyright`. Firmware components retain their vendor notices and redistribution terms.

The RC7 release includes the matching Debian source files for all 638 indexed package versions. Download all four archives, then extract them into the same folder:

- [Debian sources 1/4](https://github.com/dlx-tg/dtlOS/releases/download/v0.1-beta-rc7/DTLOS-RC7-Debian-Sources-01-of-04.tar)
- [Debian sources 2/4](https://github.com/dlx-tg/dtlOS/releases/download/v0.1-beta-rc7/DTLOS-RC7-Debian-Sources-02-of-04.tar)
- [Debian sources 3/4](https://github.com/dlx-tg/dtlOS/releases/download/v0.1-beta-rc7/DTLOS-RC7-Debian-Sources-03-of-04.tar)
- [Debian sources 4/4](https://github.com/dlx-tg/dtlOS/releases/download/v0.1-beta-rc7/DTLOS-RC7-Debian-Sources-04-of-04.tar)

- [SHA-256 checksums for the source archives](https://github.com/dlx-tg/dtlOS/releases/download/v0.1-beta-rc7/SOURCE-ARCHIVE-SHA256SUMS)
- [DTLOS build inputs, exact source index, and original package and firmware notices](https://github.com/dlx-tg/dtlOS/releases/download/v0.1-beta-rc7/DTLOS-RC7-Source-and-Notices.tar.gz)

GitHub's automatic “Source code” ZIP and TAR downloads cover this Git repository, not the Debian software in the ISO.

The [ISO checksum](https://github.com/dlx-tg/dtlOS/releases/download/v0.1-beta-rc7/SHA256SUMS) checks the download. The maintainer provides an [OpenPGP signature for that checksum](https://github.com/dlx-tg/dtlOS/releases/download/v0.1-beta-rc7/SHA256SUMS.asc) and a [public key](https://github.com/dlx-tg/dtlOS/releases/download/v0.1-beta-rc7/DTLOS-release-key.asc). The public key fingerprint is `FF32E3C84CBE6F59E8A403523356A8152B59DD0D`.

```sh
gpg --import DTLOS-release-key.asc
gpg --fingerprint 'DTLOS Release Signing'
gpg --verify SHA256SUMS.asc SHA256SUMS
sha256sum --check SHA256SUMS
```

Compare the key fingerprint before trusting the signature. This is a download signature, not support for UEFI Secure Boot.
