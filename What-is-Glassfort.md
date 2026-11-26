# What is Glassfort?

Glassfort is a desktop Linux system for people who come from Windows and do
not want to tinker: the habits stay (taskbar, Start menu, floating windows),
the look is one calm glass design, and a bad update can always be undone.

## The six promises

| Promise | What it means for you |
|---|---|
| **Familiar** | A taskbar with your apps, a Start menu with search, windows that float like on Windows. |
| **Beautiful** | One frosted-glass design and one accent colour, from the boot screen to the settings. |
| **Unbreakable** | Before and after every software change Glassfort saves a [restore point](Restore-Points). A spare kernel is always installed. |
| **Secure** | The disk is encrypted, the firewall is on and AppArmor protects programs from the first start ([Security](Security)). |
| **No excuses** | Windows programs in a virtual machine, shown as normal windows. *Planned.* |
| **Open** | Open source. No bundled proprietary images, no keys, no telemetry. |

## Glassfort and Arch Linux

Glassfort is built on top of Arch Linux: it uses Arch's packages directly and
adds its own packages from the `[glassfort]` repository on top. You get
current software and Arch's huge package choice.

Glassfort is **not** an official Arch Linux project and is not supported by
the Arch community. Please ask Glassfort questions in
[Glassfort's Discussions](Getting-help), not in the Arch forums.

## What it is not

- Not a tiling or keyboard-only setup. Tiling is there if you want it, but
  windows float by default.
- Not a system to configure everything yourself. Glassfort chooses sensible
  defaults and keeps the number of options small.
