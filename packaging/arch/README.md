# Arch packaging for catprinterd

This directory builds the `catprinterd` Arch package from the upstream
[`Aelieth/catprinter-linux`](https://github.com/Aelieth/catprinter-linux) v0.4.0
release, plus a local patch that makes the daemon use
`org.bluez.Bearer.LE1` instead of requiring `Experimental = true`.

## Build and install (local)

```sh
cd packaging/arch
makepkg -si
sudo catprinterd-setup
```

`catprinterd-setup` enables `catprinter.service` and `catprinter-queue.service`
and creates the CUPS queue `CatPrinter`.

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
- The LE-bearer patch does not modify `/etc/bluetooth/main.conf`.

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
