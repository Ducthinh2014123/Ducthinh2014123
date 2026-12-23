# Ducthinh2014123

Linux device bring-up tinkerer, Rust CLI builder, and multi-distro packager.

## Projects

### [apt-everywhere](https://github.com/Ducthinh2014123/apt-everywhere)
![apt-everywhere running on openSUSE Tumbleweed](https://raw.githubusercontent.com/Ducthinh2014123/apt-everywhere/main/assets/demo.gif)

A Rust CLI wrapper that translates `apt` commands and 32,500+ Debian/Ubuntu package names to native package managers (`zypper`, `pacman`, `dnf`, `apk`, `xbps`, `nix`, `brew`, `winget`, `pkg`, and more).

- **Portal:** https://apt-everywhere.cc.cd (Cloudflare Pages + Functions + GitHub OAuth)
- **Packages:** [crates.io](https://crates.io/crates/apt-everywhere) · [openSUSE OBS](https://build.opensuse.org/package/show/home:Ducthinh2014123/apt-everywhere) · [Fedora Copr](https://copr.fedorainfracloud.org/coprs/ducthinh2005/apt-everywhere/) · [Ubuntu PPA](https://launchpad.net/~ducthinh2005/+archive/ubuntu/apt-everywhere) · Nix Flakes

### Mainline Linux on Samsung Galaxy Tab A 8.0 2017 LTE (`SM-T385` / `gta2slte`)

Porting mainline Linux (`7.1.3-msm89x7+` / `msm8917`, Freedreno `FD306A`, PipeWire + ALSA UCM2 `TFA9890`, SM5703 charging, USB NCM) across multiple ARM64 distributions:

| Distribution | Variants | Repositories |
|---|---|---|
| **Ubuntu 24.04** | Phosh, LXQt, KDE Mobile | [Kernel](https://github.com/Ducthinh2014123/ubuntu_kernel_samsung_msm8937) · [Device](https://github.com/Ducthinh2014123/ubuntu_device_samsung_gta2slte) · [Vendor](https://github.com/Ducthinh2014123/ubuntu_vendor_samsung_gta2slte) · [Patches](https://github.com/Ducthinh2014123/ubuntu_patches_samsung_gta2slte) |
| **Debian 12 & 13** | GNOME 43 Wayland, XFCE, Headless Server | [Kernel](https://github.com/Ducthinh2014123/debian_kernel_samsung_msm8937) · [Device](https://github.com/Ducthinh2014123/debian_device_samsung_gta2slte) · [Vendor](https://github.com/Ducthinh2014123/debian_vendor_samsung_gta2slte) · [Patches](https://github.com/Ducthinh2014123/debian_patches_samsung_gta2slte) |
| **openSUSE Tumbleweed** | XFCE | [Kernel](https://github.com/Ducthinh2014123/opensuse_kernel_samsung_msm8937) · [Device](https://github.com/Ducthinh2014123/opensuse_device_samsung_gta2slte) · [Vendor](https://github.com/Ducthinh2014123/opensuse_vendor_samsung_gta2slte) · [Patches](https://github.com/Ducthinh2014123/opensuse_patches_samsung_gta2slte) |

## Stack

- **Systems & Kernel:** Linux (`msm8917`/`msm8937`), Rust, C, Bash, Python
- **Packaging & CI:** Debian (`dpkg`/Mentors), openSUSE (`OBS` / `dracut`), Fedora (`Copr`), Ubuntu (`PPA`), Nix (`Flakes`), GitHub Actions
- **Web & Edge:** Vanilla HTML/CSS/JS, Cloudflare Pages & Functions
