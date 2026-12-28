# Systemized Nova Google Companion

A simple root module that restores Google Discover feed functionality in **Nova Launcher** on newer Google App versions.

## 📖 Overview
Recent Google App updates (`17.83.xx+`) restrict Google Discover feed access exclusively to system applications (such as stock OEM launchers), breaking third-party companion apps like **Nova Google Companion**.

This module bundles the official, unmodified **Nova Google Companion** APK (`com.teslacoilsw.launcherclientproxy`) and systemlessly mounts it directly into `/system/priv-app`, granting it the privileged system permissions required for the Discover feed to work as expected.

> [!IMPORTANT]
> **Requirements & Compatibility**
> - **Root Required:** Your device must be rooted with **Magisk**, **KernelSU**, or **APatch**.
> - **KernelSU & APatch Users:** Requires an active mounting metamodule such as [**NoMount**](https://github.com/maxsteeel/nomount) (or another `/system` mounting metamodule). On KernelSU, also disable **Umount modules** in **App Profile** for **Nova Launcher** and the **Google App** if the feed doesn't appear after rebooting.
> - **Magisk Users:** No metamodule is needed. Just flash and reboot. Make sure **Nova Launcher** and the **Google App** (`com.google.android.googlequicksearchbox`) are **not** on your DenyList.
> - **Nova Launcher Only:** This module only restores the Google Discover feed for **Nova Launcher**, not other third-party launchers.

## 📥 Installation

1. **Uninstall Existing App:** Uninstall the **Nova Google Companion** user app from your device if it is currently installed.
2. **Download the Module:** Go to the [Releases Page](https://github.com) and download `Systemized_NovaGoogleCompanion.zip` from the **Assets** section. *(⚠️ Do not download the **Source code** archives.)*
3. **Flash in Your Root Manager:** Open **Magisk**, **KernelSU**, or **APatch** and navigate to the **Modules** tab.
4. **Install & Reboot:** Tap **Install from storage**, select `Systemized_NovaGoogleCompanion.zip`, and **Reboot** your device.

## 💬 Questions & Support

Need help troubleshooting or have questions about Nova Launcher? Join the community on Discord:

👉 [Nova Launcher Lives! Discord Server](https://discord.com/invite/novalauncherlives)

<sub>**Disclaimer:** By downloading and installing you acknowledge and agree you are solely responsible for any changes made to your device. This independent community workaround is not affiliated with or endorsed by Google LLC or Nova Launcher (Instabridge Sweden AB), and bypassing client-side app restrictions may conflict with Google's Terms of Service.</sub>
