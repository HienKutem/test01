# RTL8723AS SDIO driver for RK3229 / Linux 6.18

A port of the legacy Realtek RTL8723AS SDIO driver for newer Linux kernels, tested on an RK3229 TV Box.

## Tested hardware and software

- SoC: Rockchip RK3229 (ARMv7)
- Wi-Fi: Realtek RTL8723AS, SDIO ID `024c:8723`
- OS: Armbian Debian 13 (Trixie)
- Kernel: `6.18.65-current-rockchip`
- Source base: [spikerguy/rtl8723as](https://github.com/spikerguy/rtl8723as), commit `4352e27aceab4bc3de8534254cfaa04ba82086c4`

## Test result

The module was built with `make -j1`, loaded successfully, detected the RTL8723A chip, created `wlan0`, scanned access points, connected to a WPA2 network, obtained a DHCP address, and reached the Internet.

## Files

- `rtl8723as-rk3229-linux-6.18-source.tar.xz`: clean source tree with the Linux 6.18 port applied
- `port-6.18.patch`: changes relative to the upstream source commit
- `SHA256SUMS`: checksums for the release files

No SSH or Wi-Fi credentials, build objects, logs, or device-specific network profiles are included.

## Build

Install the compiler and matching kernel headers first, then:

```sh
tar -xJf rtl8723as-rk3229-linux-6.18-source.tar.xz
mkdir rtl8723as-rk3229-linux-6.18
tar -xJf rtl8723as-rk3229-linux-6.18-source.tar.xz -C rtl8723as-rk3229-linux-6.18
cd rtl8723as-rk3229-linux-6.18
make -j1 ARCH=arm CROSS_COMPILE= CC=arm-linux-gnueabihf-gcc KSRC=/lib/modules/$(uname -r)/build
```

On a native ARM system, use the compiler available on the device. The tested TV Box used a cross compiler because its kernel headers expect `arm-linux-gnueabihf-gcc`.

## Install

```sh
sudo install -D -m 0644 8723as.ko /lib/modules/$(uname -r)/updates/8723as.ko
sudo depmod -a
sudo modprobe 8723as
```

Verify with:

```sh
modinfo 8723as
ip link show wlan0
dmesg | tail -n 100
```

Rebuild the module whenever the kernel version changes. Back up the existing module and keep another network path available before replacing a network driver remotely.

## License

The driver retains the original Realtek copyright notices and GPL licensing found in the source. This repository only documents and distributes the compatibility port.
