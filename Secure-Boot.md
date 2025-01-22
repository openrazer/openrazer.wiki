Many computers today are based on [UEFI](https://en.wikipedia.org/wiki/UEFI), a successor to [BIOS](https://en.wikipedia.org/wiki/BIOS). Typically [Secure Boot](https://en.wikipedia.org/wiki/UEFI#Secure_Boot) is enabled by default, which prevents unsigned drivers from loading.

Since OpenRazer is an out-of-tree driver in the form of source code, the module is built locally for your kernel during installation (and repeats again when the kernel is upgraded). For most distros, this performed by by DKMS. Some distros and older installations don't have a mechanism to automatically sign that binary, so the kernel refuses to load OpenRazer when secure boot is enabled.

This wiki covers Ubuntu (which applies to derivatives, like Linux Mint), see [Further Reading](#further-reading) for other distros.

**Note:** If you dual boot with Windows that uses a encrypted BitLocker partition, you may need the recovery key if you tamper or disable secure boot.

### Current Status

The `mokutil` command can tell you the current status of secure boot.

You may need to install the package. e.g. in Debian/Ubuntu using `sudo apt install mokutil` or on Arch Linux: `sudo pacman -S mokutil`

    sudo mokutil --sb-state

## Ubuntu 24.04+

Assuming a typical installation with secure boot enabled:

    sudo add-apt-repository ppa:openrazer/stable
    sudo apt update
    sudo apt install openrazer-meta

You may see a screen like the following. If you installed OpenRazer before enabling secure boot, you can still get to this screen:

| Description | Screenshot |
| --- | --- |
| A dialog will prompt about requiring additional configuration.  If this does not appear automatically, try running: `sudo update-secureboot-policy --enroll-key` (If this doesn't work either, try `sudo update-secureboot-policy --new-key` first) | ![Secure boot prompt](https://github.com/user-attachments/assets/5606b034-1df1-4609-9df2-b33e34aa0583) |
| Set a password that's 8-16 characters long. [Keep a note of it](https://askubuntu.com/a/1510328) as you may need it again if you install additional third party modules. The next screen will confirm this password a second time. | ![Secure boot password input](https://github.com/user-attachments/assets/62dae443-1a83-49a6-a41e-d7b002cc7a3b)
| Installation will complete. Now's a good opportunity to add your user to the `plugdev` group. | ![apt install completed](https://github.com/user-attachments/assets/f3c5a828-35da-4d3c-b86b-c91fc6d78d59)
| Reboot the computer. Your UEFI should prompt you about MOK enrolment (or similar). This screen may vary based on the manufacturer of your computer. On this system, it looks like this. | ![MOK enrolment](https://github.com/user-attachments/assets/bd164789-13d8-452f-85a0-89c016721a8a) 
| Enter the password entered earlier and reboot. | ![MOK password input](https://github.com/user-attachments/assets/2426d8df-b790-4dec-ac98-8e4a8d133bf6)
| To confirm OpenRazer is working, it should be listed in the `lsmod` command. | ![Ubuntu with lsmod command](https://github.com/user-attachments/assets/a11ac6c4-a009-409e-a8a9-2e5ef28f1d3e)


## Why can't OpenRazer do this?

OpenRazer can't sign the module as we are not distributing a kernel or binary. The "trust" comes from you and your motherboard. Installation mediums and default bootloaders are typically signed with a key that is universally trusted from the factory (typically a Microsoft key), although some distros (such as Arch Linux) [do not have signed installation mediums](https://wiki.archlinux.org/title/Unified_Extensible_Firmware_Interface/Secure_Boot#Booting_an_installation_medium) and need secure boot disabled anyway.


## Further reading

This wiki guide just covers Ubuntu. For other distributions, please see their wiki's, forums or use a search engine for guidance.

* Arch Linux: <https://wiki.archlinux.org/title/Unified_Extensible_Firmware_Interface/Secure_Boot>
* Debian: <https://wiki.debian.org/SecureBoot>
* Ubuntu: https://wiki.ubuntu.com/UEFI/SecureBoot