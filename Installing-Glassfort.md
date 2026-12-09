# Installing Glassfort

> This page describes the installer in the developer preview
> [v0.2](https://github.com/glassfortos/GlassfortOS/releases/tag/v0.2). It is for developers and testers, not for a computer whose
> data you need.

## What you need

- A 64-bit PC that starts in **UEFI** mode (practically every PC since 2012).
- At least **4 GB of memory** and a disk of at least **40 GB**.
- **Internet** during the installation: Glassfort's own packages come from
  the installation medium, the rest is downloaded.
- A USB stick of at least 4 GB to start the installer from.

> **The installer erases the whole disk you choose.** Installing next to an
> existing Windows (dual boot) is planned, not available yet. Back up your
> files first.

## Getting the ISO

Download both ISO parts and `SHA256SUMS` from the
[v0.2 release](https://github.com/glassfortos/GlassfortOS/releases/tag/v0.2)
into one folder (GitHub allows at most 2 GiB per file). On Linux, join and
check them:

```sh
cat glassfort-2026.12.09-x86_64.iso.part* > glassfort-2026.12.09-x86_64.iso
sha256sum -c --ignore-missing SHA256SUMS
```

Then write the ISO to the USB stick, for example with GNOME Disks
(*Restore Disk Image*), Ventoy or `dd`.

**Secure Boot:** v0.2 can set up Secure Boot with Glassfort's own keys, but
this has only been tested in virtual machines so far. On a real PC, turn
Secure Boot off in the firmware settings for now. If your firmware is in
*setup mode*, the installer enrolls Glassfort's keys and tells you so on the
last screen.

## Starting the installer

Start the computer from the USB stick. Glassfort starts a full desktop from
the stick, and the installer opens by itself after a few seconds. You can try
the desktop first and start the installer again from the dock.

## The five screens

1. **Language and keyboard.** Choose your language; keyboard layout and time
   zone follow and can be changed below. The installer switches to your
   language at once. Type into the test field to check the layout.
2. **Wi-Fi.** Choose a network and enter its password. With a cable and a
   working connection this screen is skipped.
3. **Disk.** Choose the disk and confirm that everything on it may be
   deleted. *Encrypt the disk* is on and recommended. When the computer
   has a security chip (TPM 2.0) and Secure Boot can be set up, you can also
   choose *Unlock automatically with the computer's security chip (TPM)*:
   after one more password at the first start, the disk unlocks by itself as
   long as Secure Boot stays on. Your password and the recovery key keep
   working. Tested in virtual machines only.
4. **Your account.** Your name, user name and password. By default the same
   password also unlocks the disk; you can choose a separate disk password.
5. **Look.** Light, dark, or automatic (light by day, dark at night).

Then the installation runs. How long it takes depends mostly on your
internet connection.

## The recovery key

At the end the installer shows a **recovery key** once: eight groups of
letters. If you ever forget the disk password, it is the only way to get to
your files. Write it down or take a photo and keep it somewhere safe, away
from the computer. See [Security](Security).

## The first start

After the restart you enter the disk password on the Glassfort start screen,
then log in. The boot menu (Limine) shows *Glassfort*, the spare kernel and
your [restore points](Restore-Points); normally you do not need to touch it.
