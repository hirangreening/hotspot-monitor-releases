# Hotspot Monitor

Hotspot Monitor is a non-root Android client scanner for a phone hotspot. It
shows connected clients, retrieves local device names where the network
advertises them, infers device types with confidence and evidence, and tracks
the hotspot connection state.

This is the public **APK-only** release repository. The application source is
maintained privately. Releases here contain the signed APK and its checksum.

## Install or update with Obtainium

Obtainium can track this public repository **without a GitHub token**.

- **Repository URL:** <https://github.com/hirangreening/hotspot-monitor-releases>
  (add it as a **GitHub** source).
- **Or scan this QR code with the phone:**

  ![Scan to add this repository to Obtainium](obtainium-add.png)

- Direct one-tap link: [Open in Obtainium](https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fadd%2Fhttps%253A%252F%252Fgithub.com%252Fhirangreening%252Fhotspot-monitor-releases)

If you previously added the private source repository to Obtainium, remove that
entry and add this public one.

### First install

Builds before v1.1.1 were debug-signed with throwaway keys and cannot update each
other. **Uninstall any older Hotspot Monitor installation once**, then install
v1.1.1. This clears local app data.

From v1.1.1 onward, releases use one stable signing key, so Obtainium can
install future versions over the existing app.

## Current release

**[Hotspot Monitor 1.1.1](https://github.com/hirangreening/hotspot-monitor-releases/releases/tag/v1.1.1)**

- APK: `hotspot-monitor-1.1.1-release.apk`
- SHA-256: `1b1dffe3441ea5955fd2e5d13ec3c43230ac6d7883ea06f092fab57ec98d5911`
- Release signer SHA-256: `5DA59B05D4A59E836930971DCE890F82B15F377A9F1E1AFE3C652419C7BAAD4B`
- Persistence (Room/WorkManager history) is **OFF** by default.

## Android note

On Android 17, grant the local-network / Nearby devices prompt when the app first
runs. Without it the app only uses what the system ARP table exposes; active
probing, mDNS/SSDP, fingerprinting and name lookups are skipped.

## Updating

After the initial v1.1.1 install, add this repository to Obtainium and tap
Refresh when you want to check for a new release. Android will install the new
version directly over the existing stable-signed installation.
