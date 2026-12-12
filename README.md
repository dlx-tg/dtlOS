# DTLOS

I’m building DTLOS because I wanted a Linux desktop that’s easy to try and feels like my own. It’s based on Debian 13, with Xfce and a graphical installer.

## Try RC7

[Get the ISO and checksum](https://github.com/dlx-tg/dtlOS/releases/tag/v0.1-beta-rc7). RC7 is a VM preview. I tested clean installs in both legacy BIOS and UEFI virtual machines. Both booted from the virtual disk with the ISO removed and accepted the new local account. Physical hardware, Secure Boot and online upgrades haven’t been tested for RC7.

Use a new 64-bit VM with a blank virtual disk. Leave Secure Boot off if you use UEFI. The installer erases the selected disk, so don’t connect any disks you want to keep. Keep the same firmware mode for the first reboot.

## License

My original DTLOS code and artwork use the [MIT license](LICENSE). Debian and other third-party components keep [their own licenses and notices](THIRD-PARTY-NOTICES.md).
