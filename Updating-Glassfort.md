# Updating Glassfort

> This page describes the update app in the developer preview
> [v0.2](https://github.com/glassfortos/GlassfortOS/releases/tag/v0.2).

Glassfort gets its updates from Arch Linux. The **Updates** app (in the start
menu) updates the whole system without a terminal:

1. **Checking for important notes.** The app reads the Arch Linux news. If a
   news item since your last update asks for manual steps, it shows it; tick
   *I have read these notes and done what they ask* to continue. If the news
   cannot be loaded, you can still update.
2. **Free space.** The update needs about 3 GB on the system disk and some
   room on the boot partition. If space is short, the app says what to do
   first.
3. **Update now.** Your password is asked once. You can keep working; do not
   turn off the computer until the update has finished. *Details* shows what
   happens.
4. **Summary.** How many packages were updated, added or removed, and the
   important ones (for example the kernel or Plasma). If new system parts
   need it, *Restart now*.

Glassfort saves a [restore point](Restore-Points) before every update. If an
update does not finish, the app says so and offers *Open Restore Points*; if
the computer no longer starts properly, choose the earlier state in the boot
menu.

You can still update in a terminal with `sudo pacman -Syu`; restore points
are saved the same way.
