<p align="center">
  <img src="logo.png" alt="WannaFlix VPN" width="180">
</p>

<h1 align="center">WannaFlix for OpenWrt</h1>

<p align="center">
  Run <strong>WannaFlix VPN</strong> on your OpenWrt router<br>
  and cover every device on your network.
</p>

<p align="center">
  <a href="https://github.com/mrcrispychris/WannaFlix-OpenWrt/releases"><img alt="Download" src="https://img.shields.io/badge/Download-Releases-c41e3a?style=for-the-badge"></a>
  <img alt="Beta" src="https://img.shields.io/badge/Status-Public%20Beta-c41e3a?style=for-the-badge">
</p>

---

Sign in with your WannaFlix access token on the router's web page, pick a server, and everything connected to the router goes through the VPN. You can let chosen devices skip it, add your own rules, and have the server list refresh automatically.

> **This is only for routers running OpenWrt.** For Android, Windows, macOS or Linux, get the app from [WannaFlix Beta](https://github.com/mrcrispychris/WannaFlix-Beta/releases/latest). The `.apk` files here are OpenWrt packages, not Android apps.

# 🛑 STOP: turn off PassWall and OpenClash first

> [!CAUTION]
> **WannaFlix will not work while PassWall, OpenClash or a similar app is running.**
> They take over the same network traffic and ports as WannaFlix, so you may be unable to connect or lose internet completely.
>
> **安装前请先关闭 PassWall、OpenClash 等代理插件，然后重启路由器，否则 WannaFlix 无法使用，甚至会断网。**

**Do this before you install:**

1. Open PassWall, OpenClash, HomeProxy, Nikki, ShadowSocksR Plus+ or any similar app on your router's web page.
2. Turn off its **main switch**, then click **Save & Apply**. You don't have to uninstall it.
3. **Restart the router.**
4. Check that nothing is left running. Paste this into the router's terminal (SSH):

```sh
C=$( (ps w; netstat -lnp 2>/dev/null) | grep -iE 'passwall|clash|mihomo|homeproxy|xray|sing-box|v2ray|ss-redir|ssr-redir|:(7895|1053) ' | grep -vE 'grep|wannaflixd')
[ -n "$C" ] && echo "$C" && echo ">>> STOP: turn these off first" || echo ">>> OK: ready for WannaFlix"
```

- **`>>> OK: ready for WannaFlix`** means you can install.
- **`>>> STOP`** means something is still running. The lines above it show what. Turn it off, restart the router and check again.

Don't turn those apps back on while you use WannaFlix.

---

## 1. Find your version and chip

Connect to your router with `ssh root@192.168.1.1` (use your router's address if it is different) and run:

```sh
grep -E 'RELEASE|ARCH' /etc/openwrt_release
```

- `DISTRIB_RELEASE` is your OpenWrt version. Use the **`.apk`** file for 25.12 and newer, or the **`.ipk`** file for 24.10 and older.
- `DISTRIB_ARCH` is your chip. It must match the end of the file name exactly.

## 2. Pick your download

| Your device | Chip (`DISTRIB_ARCH`) | Examples |
| --- | --- | --- |
| **Most modern Wi-Fi routers** | `aarch64_cortex-a53` | GL.iNet MT2500, MT3000, MT6000, AX1800, AXT1800; Cudy TR3000, WR3000, M3000, AP3000; Xiaomi AX3000T, AX3600, AX9000; Redmi AX6, AX6S, AX6000; ASUS TUF-AX4200, TUF-AX6000; Linksys E8450, MX4200, MX5300; OpenWrt One |
| **PCs, mini PCs and virtual machines** | `x86_64` | Any 64-bit Intel or AMD computer, Proxmox, VMware |
| **NanoPi, Radxa and other Rockchip boards** | `aarch64_generic` | NanoPi R2S, R2C, R3S, R4S, R5S, R5C, R6S, R6C; Radxa ROCK and E series; Orange Pi R1 Plus |
| **Raspberry Pi 4** | `aarch64_cortex-a72` | Raspberry Pi 4, 400, Compute Module 4; MikroTik RB5009 |
| **Raspberry Pi 5** | `aarch64_cortex-a76` | Raspberry Pi 5 |
| **Older Qualcomm routers (32-bit)** | `arm_cortex-a7_neon-vfpv4` | GL.iNet B1300, S1300, AP1300, A1300, B2200; Linksys EA6350 v3, EA8300, MR8300; ASUS RT-AC58U; FRITZ!Box 4040, 7530. Check free storage first: many do not have enough. |
| **Older ASUS, Netgear and Linksys routers (Broadcom)** | `arm_cortex-a9` | ASUS RT-AC88U, RT-AC3100, RT-AC68U, RT-AC56U, RT-AC87U, RT-N18U (RT-AC5300 and RT-AC3200 on 25.12 only); Netgear R7000, R8000, R7900, R6250, R6300 v2; Linksys EA9500, EA9200; D-Link DIR-885L, DIR-890L; Phicomm K3. New and lightly tested: please report how it runs on yours. Must be running OpenWrt, not the original firmware or Merlin. |

Download the matching file from the [Releases page](https://github.com/mrcrispychris/WannaFlix-OpenWrt/releases).

### Requirements

- OpenWrt 22.03 or newer. 24.10 or 25.12 is recommended.
- Free storage: about 40 MB on Wi-Fi routers, or 60 MB on PCs, Rockchip boards and Raspberry Pi. Check with `df -h /overlay`.
- 256 MB of memory; 512 MB recommended.
- An internet connection on the router while installing, because OpenWrt downloads a few extra components.
- Two kernel modules, `kmod-nft-tproxy` and `kmod-nft-socket`. Official OpenWrt releases download them automatically; custom or snapshot firmware may need them built in.
- A WannaFlix access token.

### Not supported

- **Asus original firmware and Asuswrt-Merlin.** The router must be running OpenWrt itself.
- **OpenWrt 21.02 and older.** Some GL.iNet firmware is based on 21.02. If yours is, install GL.iNet's "op24" firmware (offered for the MT3000 and MT6000) or standard OpenWrt first.
- **Routers with MIPS chips**, such as the GL.iNet MT300N-V2, AR750 and MT1300.

## 3. Install

> [!CAUTION]
> **Turned off PassWall and OpenClash?** If not, stop here and follow the red box at the top of this page first.

1. On your computer, open a terminal in the folder with the downloaded file and copy it to the router:

   ```sh
   scp -O wannaflix_*.* root@192.168.1.1:/tmp/
   ```

2. Connect with `ssh root@192.168.1.1` and run the command for your version.

   **OpenWrt 25.12 and newer.** Use this command rather than the router's upload page, which rejects the file:

   ```sh
   apk update && apk add --allow-untrusted /tmp/wannaflix_*.apk
   ```

   **OpenWrt 24.10 and older:**

   ```sh
   opkg update && opkg install /tmp/wannaflix_*.ipk
   ```

3. Open your router's web page, go to **Services → WannaFlix VPN**, and sign in with your access token.

## Updating

Your sign-in and settings are kept.

- **OpenWrt 24.10 and older:** install the new file the same way.
- **OpenWrt 25.12 and newer:** copy the new file to the router, run `apk del wannaflix`, then install it. The VPN is off in between. Removing the old version first avoids running out of storage halfway.

## Uninstalling

- **OpenWrt 25.12 and newer:** `apk del wannaflix`
- **OpenWrt 24.10 and older:** `opkg remove wannaflix`

To delete your sign-in and settings as well, run `rm -rf /etc/wannaflix` afterwards.

## Problems installing, signing in or connecting

| What you see | What to do |
| --- | --- |
| `another proxy is running` | PassWall, OpenClash or a similar app is still on. The message names it. Turn it off, restart the router and try again. |
| Nothing loads with the VPN on, not even local sites | Turn off PassWall and OpenClash as shown at the top of this page. If your router runs Docker, install r8 or newer. |
| `can't download MMDB` when signing in | Your router can't reach GitHub. Install r7 or newer, which includes the missing file. |
| `UNTRUSTED signature` | Add `--allow-untrusted`, as in the command above. |
| `No space left on device` | Run `apk del wannaflix` (or `opkg remove wannaflix`), free up some storage, then install again. |
| An error naming `kmod-nft-tproxy` or `kmod-nft-socket` | Your firmware can't download these two parts. This mostly happens with custom or snapshot builds. Ask whoever made the firmware to include them, or use a stable OpenWrt release. |
| An error about the architecture | The file is for a different chip. Check `DISTRIB_ARCH` again. |

## Reporting a problem

Open an issue in the **Issues** tab with your router model, the output of the command in step 1, the file you installed, and what happened. Screenshots help.

**Never post your access token.** For account or subscription questions, contact WannaFlix support through your usual channel.

**WannaFlix Telegram:** [Join the channel](https://telegram.me/+8_vEJYAkTXlhYzA1)

## License and attribution

WannaFlix for OpenWrt is built on [mihomo (Clash.Meta)](https://github.com/MetaCubeX/mihomo), licensed under **GPL-3.0**. It is not affiliated with or endorsed by the OpenWrt or mihomo projects.

This repository is for distribution and feedback. Source for the modified application is provided separately under the applicable open-source licenses where required.
