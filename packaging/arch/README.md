# Arch packaging for catprinterd

This directory builds the `catprinterd` Arch package from the upstream
[`Aelieth/catprinter-linux`](https://github.com/Aelieth/catprinter-linux) v0.4.0
release, plus a local patch that makes the daemon use
`org.bluez.Bearer.LE1` instead of requiring `Experimental = true`.

## Install

```sh
cd packaging/arch
makepkg -si
```

The package installs the daemon, the systemd units, the udev rule, the CUPS
queue unit and a commented configuration template at `/etc/catprinter/env`.

## Post-install setup (required once)

The package intentionally does not enable services or create the CUPS queue
during `pacman -U`. Run the helper once:

```sh
sudo catprinterd-setup
```

It is idempotent; running it again is safe.

### What the setup script does

1. Checks that it is running as root.
2. Creates `/etc/catprinter/env` from `/usr/lib/catprinterd/env.example` if it
   does not exist yet. Existing configuration is never overwritten.
3. Reloads udev rules and triggers USB devices so combo Wi-Fi/Bluetooth cards
   do not autosuspend while an LE connection is pending.
4. Runs `systemctl daemon-reload`.
5. Enables and starts `catprinter.service` (the IPP daemon).
6. Enables and starts `catprinter-queue.service` (the oneshot that creates the
   CUPS queue `CatPrinter`).
7. Prints the unit status and `lpstat -v CatPrinter`.

It does **not** modify `/etc/bluetooth/main.conf`, does not enable BlueZ
Experimental and does not restart Bluetooth. The LE-bearer patch handles the
MXW01's misleading dual-mode advertisement without that requirement.

### Manual equivalent

If you prefer not to run the helper:

```sh
sudo install -d /etc/catprinter
sudo install -m 0644 /usr/lib/catprinterd/env.example /etc/catprinter/env  # only if missing
sudo udevadm control --reload-rules
sudo udevadm trigger --action=change --subsystem-match=usb
sudo systemctl daemon-reload
sudo systemctl enable --now catprinter.service
sudo systemctl enable --now catprinter-queue.service
```

## Verify

```sh
systemctl status catprinter catprinter-queue
lpstat -v CatPrinter
lpstat -l -p CatPrinter
curl -s http://127.0.0.1:8095/health
catprinterd doctor
lp -d CatPrinter /path/to/file.pdf
```

The queue also appears in CUPS:

```
http://localhost:631/printers/CatPrinter
```

## Uninstall / revert

Remove the package normally:

```sh
sudo pacman -R catprinterd
```

What `pacman` and the package hooks do:

- `pre_remove`: disables/stops `catprinter.service` and
  `catprinter-queue.service`, and runs `catprinterd adopt --forget` to remove
  the adopted MAC and the trusted BlueZ `Device1` object.
- `post_remove`: removes the CUPS queue `CatPrinter` with `lpadmin -x`,
  reloads systemd and udev, and prints the remaining paths.
- Package files under `/usr` are removed.

What is preserved:

- `/etc/catprinter/env` is a pacman backup file. If you modified it, pacman
  keeps it as `/etc/catprinter/env.pacsave`; if it is unmodified, it is removed.
- `/var/lib/catprinter` or `/var/lib/private/catprinter` may keep the adopted
  state (systemd `StateDirectory` / DynamicUser).
- The printer may still appear in BlueZ's cache if it was seen recently.

Manual cleanup, if you want a full purge:

```sh
sudo rm -rf /etc/catprinter
sudo rm -rf /var/lib/catprinter /var/lib/private/catprinter

# If the queue is still there (e.g. cupsd was stopped during removal):
sudo lpadmin -x CatPrinter

# If the printer is still Trusted in BlueZ:
bluetoothctl untrust <MAC>
# or remove the cached device entirely:
bluetoothctl remove <MAC>
```

There is **no BlueZ `main.conf` change to revert**: this package never sets
`Experimental = true`. If you previously ran upstream `install.sh`, that script
may have changed it; that is independent of this package.

## Notes

- The daemon runs as a systemd `DynamicUser`; only the helper and the queue
  oneshot need root.
- `cups-filters` is recommended for the `driverless` PPD; the queue unit falls
  back to `lpadmin -m everywhere`.
- The MXW01 accepts one BLE central at a time. Close the phone app before
  printing.
- The printer sleeps after a few idle minutes. Jobs wait up to
  `CATPRINTER_PRINTER_WAIT` seconds (120 by default) for it to come back.
- Configuration lives in `/etc/catprinter/env` (`backup` in the package).
- `catprinterd adopt --forget` works without the printer being on; the normal
  `catprinterd adopt` command still uses BlueZ `ConnectDevice` and is optional.
  The daemon adopts the printer automatically on the first successful print.

## AUR

The same `PKGBUILD`, `catprinterd.install` and `catprinterd-setup` are intended
for an AUR `catprinterd` package. The source stays upstream v0.4.0; the patch is
applied locally. If the patch is accepted upstream, drop it and bump `pkgver`.

Generate `.SRCINFO` before publishing:

```sh
makepkg --printsrcinfo > .SRCINFO
```

Build in a clean chroot with `devtools`:

```sh
extra-x86_64-build
```
