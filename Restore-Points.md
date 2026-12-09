# Restore Points

Restore Points are Glassfort's answer to "an update broke my computer".
Before and after every software change, Glassfort saves the state of the
system. If something stops working, you go back to the state from before the
change.

## What is saved, and what is not

- **Saved:** the system – programs, drivers, system settings, everything
  under `/` except the folders below.
- **Not touched:** your personal files and settings in your home folder,
  downloaded package files and system logs. Going back never deletes your
  documents, photos or browser profile.

> Restore points repair a broken system. They cannot undo things that have
> left the computer, such as an e-mail you sent.

## When restore points are made

Automatically, for every software change through the package manager: one
point **before** and one **after** (for example *"Before: System update"* and
*"After: System update"*). There are no time-based points, so the list only
grows when something changes.

Glassfort keeps the last 20 changes (40 points) and up to 10 points you
marked to **keep**. Older ones are removed after half an hour at the
earliest.

## Going back in System Settings

1. Open **System Settings → System → Restore Points**.
2. Find the change that caused the trouble and click **Restore…** on the
   point *before* it.
3. Confirm, and enter your password when asked.
4. Click **Restart now** (or *Later*). After the restart the earlier state
   is active.

The state you came from is not lost: it appears in the list as **Backup
before a restore**, so you can go back to it.

To keep a point from being removed later, click its pin (**Keep**).
After an update made with the [update app](Updating-Glassfort), Glassfort
keeps the point after the update by itself once the computer has started
normally, so the newest working state is never removed.

## When the computer does not start any more

1. Restart the computer. In the boot menu, open **Snapshots**.
2. Choose the point **before** the change that broke the system (the newest
   point is usually the *After* of the bad change – that one is broken too)
   and start it.
3. Glassfort starts in that earlier state and shows a notification:
   *"You are running an earlier state"*. Click **Open Restore Points**, then
   **Restore this state** in the banner at the top.
4. Restart. Done.

If you do not restore it, the next normal restart goes back to the broken
state – starting from a restore point is only a visit.

The boot menu shows the 8 newest points. Restore Points in System Settings
lists all of them, but can currently only restore those 8; restoring older
points is planned.

## Good to know

- While the computer runs from a restore point, the list in System Settings
  is not available; the banner to restore is.
- A spare kernel (*LTS*) is always installed and has its own boot menu
  entry, in case a new kernel does not work with your hardware.
