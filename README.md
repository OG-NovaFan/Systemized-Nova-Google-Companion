# Systemized Nova Google Companion

A simple root module that restores Google Discover feed functionality in **Nova Launcher** on newer Google App versions.

## 📖 Overview

Recent Google App updates (`17.83.xx+`) restrict Google Discover feed access exclusively to system applications (such as stock OEM launchers), breaking third-party companion apps like **Nova Google Companion**.

This module resolves the issue by systemlessly mounting **Nova Google Companion** directly into `/system/priv-app`, granting it the privileged system permissions required for the Discover feed to work as expected.

> **Important**
> - **Root Required:** Your device must be rooted with a manager capable of flashing modules (**Magisk**, **KernelSU**, or **APatch**).
> - **KernelSU & APatch Users (Metamodule Required):** Modern versions of both KernelSU and APatch require an active mounting metamodule to mount `/system` directories. [NoMount](https://github.com) is recommended, though alternatives like `meta-overlayfs`, `meta-magic_mount`, or `Hybrid Mount` also work. On KernelSU, also open **App Profile** and disable **Umount modules** for both **Nova Launcher** and the **Google App** if the Discover feed does not appear after rebooting.
> - **Magisk Users (No Metamodule Needed):** Magisk mounts `/system` natively—just flash and reboot. However, make sure neither **Nova Launcher** nor the **Google App** (`com.google.android.googlequicksearchbox`) is added to your DenyList, or the systemized companion app will be hidden from them.
> - **Nova Launcher Only:** This module specifically fixes the Google Discover feed for **Nova Launcher**. It will not restore feed access for other third-party launchers.

## 📥 Installation

1. **Uninstall Existing App:** Uninstall the **Nova Google Companion** user app from your device if it is currently installed.
2. **Download the Module:** Go to the [Releases Page](https://github.com) and download `Systemized_NovaGoogleCompanion.zip` from the **Assets** section. *(⚠️ Do not download the **Source code** archives.)*
3. **Flash in Your Root Manager:** Open **Magisk**, **KernelSU**, or **APatch** and navigate to the **Modules** tab.
4. **Install & Reboot:** Tap **Install from storage**, select `Systemized_NovaGoogleCompanion.zip`, and **Reboot** your device.

## 💬 Questions & Support

Need help troubleshooting or have questions about Nova Launcher? Join the community on Discord:

👉 [Nova Launcher Lives! Discord Server](https://discord.com/invite/novalauncherlives)
