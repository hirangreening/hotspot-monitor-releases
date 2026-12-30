# Hotspot Monitor

Hotspot Monitor is a non-root Android client scanner for a phone hotspot. It
shows connected clients, retrieves local device names where the network
advertises them, reads HTTP/SSH banners, infers device types with confidence and
evidence, supports local manual labels, and tracks the hotspot connection
state.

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
the current release. This clears local app data.

From v1.1.1 onward, releases use one stable signing key, so Obtainium can
install future versions over the existing app. If you are already on v1.1.1 or
newer, do not uninstall — just refresh in Obtainium.

## What's new in 1.2.0

- Reads the server's **SSH identification banner** when port 22 is open and
  classifies OpenSSH/Dropbear/Windows/Linux hints with evidence.
- Uses Python/SimpleHTTP, OpenSSH and SSH-plus-HTTP combinations to raise the
  confidence of computer/server guesses.
- Sends a bounded **reverse-mDNS PTR** query to discovered devices, which can
  reveal a `.local` hostname even when the device advertises no browsable
  service.
- Adds an **Add label / Edit label** action on every device card. Labels are
  stored only on the phone, override the detected name, survive scans/restarts,
  and are removed on uninstall. They use the MAC key when one is available and
  otherwise the IP.

## Current release

**[Hotspot Monitor 1.2.0](https://github.com/hirangreening/hotspot-monitor-releases/releases/tag/v1.2.0)**

- APK: `hotspot-monitor-1.2.0-release.apk`
- SHA-256: `85a18ed2efccd3643caf72c49f699f896b31521bf1cace17302226392f23fd0a`
- Release signer SHA-256: `5DA59B05D4A59E836930971DCE890F82B15F377A9F1E1AFE3C652419C7BAAD4B`
- Persistence (Room/WorkManager history) is **OFF** by default.

## Android note

On Android 17, grant the local-network / Nearby devices prompt when the app first
runs. Without it the app only uses what the system ARP table exposes; active
probing, mDNS/SSDP, fingerprinting and name lookups are skipped.

## Updating

After the initial install, add this repository to Obtainium and tap
Refresh when you want to check for a new release. Android will install the new
version directly over the existing stable-signed installation.
