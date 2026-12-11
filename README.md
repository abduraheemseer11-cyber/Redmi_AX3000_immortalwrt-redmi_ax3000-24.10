# WrtMax Firmware for Xiaomi CR8808 / Redmi AX3000

Welcome to the **WrtMax** custom firmware project. This repository builds a highly customized version of **ImmortalWrt 24.10** tailored specifically for devices based on the Qualcomm IPQ5000 platform (such as the Xiaomi CR8808, CR8806, and Redmi AX3000).

This build transforms the router into a dedicated, secure **Access Point (Dumb AP)** with custom branding and specific default configurations out-of-the-box.

---

## 🌟 Custom Features (WrtMax Edition)

Unlike the stock ImmortalWrt build, this firmware comes pre-configured with the following defaults:

- **Custom Branding:** WrtMax logo and SSH banner.
- **Language:** English (Chinese packages are removed to save space).
- **IP Address:** `192.168.1.20` (Static).
- **Credentials:** Username: `root` | Password: *None (Blank)*.
- **Network Mode:** WAN port is merged into the LAN bridge. The router acts as a wireless switch/AP. 
- **DHCP:** Disabled on the LAN interface (Your main router must provide IP addresses).
- **Firewall Security:** All incoming ports are rejected **except** Port `80` (HTTP) and Port `443` (HTTPS).
- **Wi-Fi 2.4GHz:** 
  - SSID: `AbduRaheem_2G` (Open, no password)
  - Channel: `6` | Width: `20MHz` | TX Power: `40dBm` (Hardware-limited)
- **Wi-Fi 5GHz:** 
  - SSID: `AbduRaheem_5G` (Open, no password)
  - Channel: `36` | Width: `40MHz` | TX Power: `40dBm` (Hardware-limited)

> ⚠️ **CRITICAL SECURITY WARNING:**
> 1. The Wi-Fi networks are **OPEN** by default. Anyone nearby can connect. Set a WPA2/WPA3 password immediately after the first boot.
> 2. Port 22 (SSH) is **CLOSED** for security. You can only manage the router via the Web UI (LuCI). If you break the network settings, you will need to factory reset the router.
> 3. The root password is blank. It is highly recommended to set a strong password via the Web UI immediately.

---

## 🚀 How to Build (Via GitHub Actions)

This repository uses GitHub Actions to compile the firmware automatically. 

1. Go to the **Actions** tab in this repository.
2. Select the **CI** workflow from the left sidebar.
3. Click **Run workflow** (select the `main` branch).
4. Wait for the build to finish (usually takes 1 to 3 hours).
5. Download the firmware artifact from the workflow summary page.

*(Note: The workflow uses `ubuntu-22.04` which is the officially supported environment for building ImmortalWrt 24.10).*

---

## 💾 How to Install

Flashing this firmware depends on your current device state. 

- **If you are on the stock Xiaomi/China Mobile firmware:** You will need to unlock SSH and flash the `hzyitc` U-Boot first.
- **If you are already running OpenWrt/ImmortalWrt:** You can flash the `sysupgrade.bin` directly via the LuCI Web UI (System -> Backup / Flash Firmware).

**Please refer to the official installation guide for the IPQ5000 platform:**
👉 [hzyitc/openwrt-redmi-ax3000 (How To Install)](https://github.com/hzyitc/openwrt-redmi-ax3000?tab=readme-ov-file#how-to-install)

---

## 🛠️ Manual Build (For Developers)

If you prefer to build it locally on a Linux machine (Ubuntu 22.04 recommended):

```bash
# 1. Clone this repository
git clone https://github.com/abduraheemseer11-cyber/Redmi_AX3000_immortalwrt-redmi_ax3000-24.10
cd Redmi_AX3000_immortalwrt-redmi_ax3000-24.10

# 2. Update and install feeds
./scripts/feeds update -a
./scripts/feeds install -a

# 3. Copy the CI config as a starting point
cp .github/workflows/ci.yml .config # (You may need to extract the CONFIG_ lines manually if this fails)

# 4. Build
make -j$(nproc) V=s
