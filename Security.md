# Security

Glassfort is secure by default: the safe settings are on from the first
start, and you do not have to set anything up.

## Disk encryption

The installer encrypts the disk (LUKS2) unless you switch it off. Without the
disk password, nobody can read your files – also not when the computer is
stolen or the disk is taken out. You enter the password at every start.

### The recovery key

The installer shows a recovery key once. It unlocks the disk if you forget
the password. Keep it safe and away from the computer – whoever has it can
read the disk. Nobody else can recover your files: there is no master key.

## Firewall

The firewall (firewalld) blocks incoming connections. Two zones decide how
open the computer is on a network:

| Zone | For | Others on the network can … |
|---|---|---|
| **Public network** (default) | Cafés, hotels, airports | not connect to this computer |
| **Private network** | Home or work | find it and use local sharing (network discovery, KDE Connect, printers, media and file sharing). Remote login stays blocked. |

New networks start as *Public*. To trust a network, choose the *Private
network* zone in its connection settings (**System Settings → Wi-Fi &
Internet**, then the network, *General* tab, *Firewall zone*).

## More protection under the hood

- **AppArmor** confines programs that have a profile.
- Hardened kernel settings, compressed swap in memory (zram).
- Admin actions such as restoring a restore point ask for your password.

## Secure Boot and TPM (tested in virtual machines only)

- **Secure Boot:** when the firmware is in setup mode, the installer creates
  Glassfort's own keys and enrolls them (Microsoft's keys stay, for firmware
  drivers and Windows). The boot menu checks every kernel by its hash, and
  Glassfort keeps the boot files signed after each update.
- **TPM unlock (optional):** with Secure Boot, the security chip can unlock
  the encrypted disk, so you do not type the disk password at every start.
  If the disk is taken out of the computer or Secure Boot is turned off, the
  password is needed again.
- **Signed packages:** Glassfort's own packages are signed, and the system
  installs them only with a valid signature.

These have not been tried on real firmware yet; on a real PC keep Secure
Boot off for now.

Found a security problem? Please report it privately – see
[Getting help](Getting-help).
