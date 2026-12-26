# Hi, I'm Ducthinh

**Platform Engineer · Linux & Android on ARM devices**

I build cross-distro package tooling in Rust and bring up **LineageOS 24.0** and **mainline/distro Linux** (openSUSE, Debian, Ubuntu) on ARM hardware (`SM-T385` / `gta2slte`).

---

## Featured Project: `apt-everywhere`

A Rust CLI that translates standard `apt` commands into the native package manager of whatever OS or distro you are on, supporting 40+ backends (`zypper`, `dnf`, `pacman`, `yay`, `apk`, `xbps`, `nix`, `brew`, `pkg`, and more), with 27.000+ Repology-synced package mappings.

- **Repository:** [Ducthinh2014123/apt-everywhere](https://github.com/Ducthinh2014123/apt-everywhere)
- **Repository Recover:** [Ducthinh2014123/apt-everywhere-recover](https://github.com/Ducthinh2014123/apt-everywhere-recover)
- **Web & Portal:** https://apt-everywhere.cc.cd
- **Distribution:** `crates.io` · openSUSE OBS · Fedora Copr · Ubuntu PPA · Debian Mentors · Nix Flakes · Termux

![apt-everywhere demo](https://raw.githubusercontent.com/Ducthinh2014123/apt-everywhere/main/assets/demo.gif)

*`apt install build-essential` on openSUSE Tumbleweed → translated to `sudo zypper in gcc gcc-c++ make`.*

---

## Device Enablement: Samsung Galaxy Tab A 8.0 (`SM-T385` / `gta2slte`)

Multi-OS bring-up across Android and desktop Linux distributions on `msm8937` (`aarch64`):

| Platform / Distro | Scope | Repositories |
|---|---|---|
| **LineageOS 24.0** (Android) | Device bring-up, kernel, audio/A2DP & ROM patches | [Patches](https://github.com/Ducthinh2014123/android_patches_samsung_gta2slte) |
| **openSUSE** | Kernel, device tree, vendor & patches | [Kernel](https://github.com/Ducthinh2014123/opensuse_kernel_samsung_msm8937) · [Device](https://github.com/Ducthinh2014123/opensuse_device_samsung_gta2slte) · [Vendor](https://github.com/Ducthinh2014123/opensuse_vendor_samsung_gta2slte) · [Patches](https://github.com/Ducthinh2014123/opensuse_patches_samsung_gta2slte) |
| **Debian** | Kernel, device tree, vendor & patches | [Kernel](https://github.com/Ducthinh2014123/debian_kernel_samsung_msm8937) · [Device](https://github.com/Ducthinh2014123/debian_device_samsung_gta2slte) · [Vendor](https://github.com/Ducthinh2014123/debian_vendor_samsung_gta2slte) · [Patches](https://github.com/Ducthinh2014123/debian_patches_samsung_gta2slte) |
| **Ubuntu** | Rootfs, hardware integration & device enablement | `SM-T385` (`gta2slte`) |

---

## Stack

- **Systems & Tooling:** Rust (`clap`, `serde_json`), Bash, Python
- **Device & Kernel:** Linux kernel (`msm8937`), LineageOS device/vendor trees, systemd, initramfs
- **Packaging & CI:** `.deb` (`dpkg-buildpackage`, PPA, Debian Mentors), `.rpm` (OBS, Copr), Nix Flakes, Termux, GitHub Actions, Cloudflare Pages Functions

---

## Contact

- GitHub: [@Ducthinh2014123](https://github.com/Ducthinh2014123)
- Web: https://apt-everywhere.cc.cd
- Email: `admin@zenne-noitu.me` · `hihihahahaha34.2@gmail.com`
