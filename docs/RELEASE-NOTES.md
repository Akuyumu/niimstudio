# NiimStudio v0.3.2

Stable patch release. **Vibe-coded / built with AI assistance. MIT licensed**,
preserving NiimBlue, NiimBlueLib and bundled dependency notices. The previous
stable v0.3.1 remains available and unchanged.

## Highlights

- Rediscover the saved Bluetooth LE printer on startup when Linux has cleared its
  cache. Skip the extra wait when the printer is already advertising.
- Group duplicate Bluetooth entries and keep the Connect button steady when signal
  strength changes. The reconnect setting now shows the saved printer inline.
- Find the app version next to Diagnostics in the bottom-right corner.
- Refresh dependencies and omit Fabric's unused Node-only DOM dependency.

## Install or update

New native install:

```bash
curl -fsSL https://raw.githubusercontent.com/Akuyumu/niimstudio/v0.3.2/install.sh | bash -s -- --version v0.3.2
```

Flatpak is explicit:

```bash
curl -fsSL https://raw.githubusercontent.com/Akuyumu/niimstudio/v0.3.2/install.sh | bash -s -- --version v0.3.2 --flatpak
```

Native is the default. Flatpak is never selected or installed automatically.
Native installs require the documented system GTK/WebKit dependencies, offered with
consent. The installer does not move a development checkout or replace its launcher
without separate `--replace-source` consent.

Existing managed native installs can use **Update now** or
`~/.local/bin/niimstudio --update`. Existing v0.3.1 installations can update to this
newer stable release. Flatpak users rerun the installer with `--flatpak`.
Saved labels, drafts and settings are preserved. Back up/export important labels
before major updates.

## Verification and limits

A B1 Pro user confirmed fast startup reconnect and recovery after a failed
connection attempt. Release automation tests synthetic labels without printing.

**Still not claimed:** physical printing on every newly covered model, real pairing
prompts, power-cycle recovery, mid-print radio-loss recovery, every printer/firmware
combination, or universal Linux compatibility. Inspect the first physical label
before batches. Sleep mode 4 still means **never or 60 minutes**, depending on
firmware. Checksums provide download integrity, not independent signing.
