# DTLOS

DTLOS 0.1 Beta RC6 is an amd64 desktop Linux image based on Debian 13, with Xfce and the Calamares graphical installer.

## RC6 status

RC6 is a private VM-only beta. The exact image was tested in a cloud UEFI VM: live desktop, installation to a blank virtual disk, and login with the ISO disconnected. The Afterglow icon theme stayed active after installation. Physical hardware and online upgrade testing are not verified for this image.

## Test safely

Use a new UEFI VM and a blank virtual disk. Leave Secure Boot off. The installer erases the selected disk. Keep your regular disks disconnected from the VM.

## Downloads

Download the verified ISO, SHA-256 checksum, and VMware guide from the [private RC6 pre-release](https://github.com/dlx-tg/dtlOS/releases/tag/v0.1-beta-rc6).

## Licensing

The project maintainer selected MIT for original DTLOS code and artwork. Debian and other third-party components keep their own licenses and notices.
