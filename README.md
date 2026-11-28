# Galileo Gen 1 bring-up: zram swap + Bluetooth

Missing kernel modules and boot scripts for [dmarkey/galileo-resurrection](https://github.com/dmarkey/galileo-resurrection), the Alpine + mainline 5.10.29 image that brings the Intel Galileo Gen 1 (Quark X1000) back from the dead.

The image ships without the zram or Bluetooth module sets, and its README lists module-building as an open TODO. This repo finishes that TODO: prebuilt `.ko` files for the image's own i586 Quark kernel plus the `/etc/local.d/` boot scripts that raise swap and bring the radio up. No cross-compiler needed.

## What's inside

```
etc/local.d/
  zram.start   loads the zram stack, raises /dev/zram0 (128 MiB, priority 10)
  swap.start   disk swapfile fallback (priority 5)
  bt.start     Bluetooth chain + hci0 up (see below)
modules/
  *.ko         zram, zsmalloc, lzo, lzo-rle, bluetooth, btbcm, btintel,
               btrtl, btusb, rfcomm, ecc, ecdh_generic
```

## The ordering fix

zram came up dead on the first bring-up even with the modules present: writing a nonzero value to `/sys/block/zram0/disksize` before the compression backend is registered leaves the device without a working compressor, and swapon rejects it. The load order in `zram.start` is the whole fix, and the script carries a comment saying so:

```sh
# lzo-rle backend must be registered BEFORE the disksize write
for m in zsmalloc lzo lzo-rle zram; do
  insmod /root/modules/$m.ko 2>/dev/null
done
echo 134217728 > /sys/block/zram0/disksize 2>/dev/null
mkswap /dev/zram0 2>/dev/null
swapon -p 10 /dev/zram0 2>/dev/null
```

Swap layout: zram0 at priority 10 absorbs the spikes, disk swapfile at priority 5 catches the overflow. Total on the reference board: 255 MiB.

## Bluetooth

`bt.start` loads the radio chain (ecc, ecdh_generic for the crypto the stack wants, then bluetooth, btbcm, btintel, btrtl, btusb, rfcomm) and brings hci0 up. Verified with an ASUS USB-BT500 on the USB host port: full HCI running, first probe. The script's signed comment documents the build: modules forged with gcc-13-multilib against the image's own 5.10.29 tree.

## Install

```sh
# on the Galileo, as root
cp modules/*.ko /root/modules/
cp etc/local.d/*.start /etc/local.d/
chmod +x /etc/local.d/*.start
# the image runs /etc/local.d/*.start at boot via the local service
/etc/local.d/zram.start     # or just reboot
```

## Verified on

- Intel Galileo Gen 1, dmarkey/galileo-resurrection image (kernel 5.10.29, i586 Quark)
- Live since Nov 27, 2026: both swaps up, radio up, cold boots survived with everything self-raised
- Proven board: a Gen 1 rescued from a yard sale for $20. She came from the factory with a voice and nobody ever called her. Now she has memory and a radio too.

## Credits

- [dmarkey](https://github.com/dmarkey) for galileo-resurrection, the image that resurrects this board. The module TODO in that README is what this repo finishes.
- The mainline Linux kernel team for 5.10 Quark support.

## License

GPL-2.0. The modules are kernel derivatives. See [LICENSE](LICENSE).
