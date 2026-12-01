# For contributors

This wiki is the **user guide**. Everything about building Glassfort lives in
the repository:

| What | Where |
|---|---|
| How to contribute | [`CONTRIBUTING.md`](https://github.com/glassfortos/GlassfortOS/blob/main/CONTRIBUTING.md) |
| Specification (architecture, system, desktop, installer, …) | [`docs/`](https://github.com/glassfortos/GlassfortOS/tree/main/docs) |
| Decisions and their status | [`docs/DECISIONS.md`](https://github.com/glassfortos/GlassfortOS/blob/main/docs/DECISIONS.md) |
| Roadmap | [`docs/09-roadmap.md`](https://github.com/glassfortos/GlassfortOS/blob/main/docs/09-roadmap.md) and the [board](https://github.com/orgs/glassfortos/projects/1) |
| Packages | [`components/`](https://github.com/glassfortos/GlassfortOS/tree/main/components) – one folder per package, each with a README |
| Tests | [`tests/vm/`](https://github.com/glassfortos/GlassfortOS/tree/main/tests/vm) – automated installs and rollbacks in QEMU |

## Testing the developer preview

The most useful help right now: install [v0.1](https://github.com/glassfortos/GlassfortOS/releases/tag/v0.1) in a virtual machine
(UEFI firmware, for example GNOME Boxes or virt-manager with OVMF) or on a
spare PC, and [report what breaks](https://github.com/glassfortos/GlassfortOS/issues/new/choose).
Mention the release and whether it ran in a VM or on real hardware.

## Rules for this wiki

- Only what is built, tested and unlikely to change. Plans stay in `docs/`.
- Written for users, in plain English, without internal names where a user
  would not see them.
- When a change in the repository changes what a page says, update the page
  in the same piece of work.
