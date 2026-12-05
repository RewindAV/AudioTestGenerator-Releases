# Audio Test Generator — downloads

Signed builds of **Audio Test Generator** by RewindAV / Jip Postma: looping test audio with
spoken source announcements (built-in offline voice). The source code is private; this
repository only holds the releases. Installed copies update themselves from here via
*Settings → Check for updates*.

| Platform | File | First start |
|---|---|---|
| Windows 10/11 (64-bit) | `AudioTestGenerator-<version>-windows.exe` | Double-click; no installation. If SmartScreen appears: *More info → Run anyway*. |
| macOS 13.4+, Apple Silicon | `AudioTestGenerator-<version>-mac-arm64.zip` | Unzip, move *Audio Test Generator* to Applications, double-click. The app is not notarised: on the first launch open *System Settings → Privacy & Security* and click *Open Anyway*. |
| macOS 13.4+, Intel | `AudioTestGenerator-<version>-mac-x64.zip` | Same as above. |

Every release has a `latest.json` (version, size and SHA-256 of each file) signed with the
RewindAV release key (`latest.json.sig`, ed25519). The app installs an update only when the
signature, size and checksum match, and never on its own: it shows that an update is there
and *Install update* needs a second click.

## Third-party components

Kokoro-82M voice model (Apache-2.0, hexgrad/Kokoro-82M), kokoro-js (Apache-2.0),
espeak-ng via the phonemizer package (GPL-3.0, source: github.com/espeak-ng/espeak-ng and
npmjs.com/package/phonemizer), ONNX Runtime (MIT), lamejs (LGPL-3.0, npmjs.com/package/lamejs),
Microsoft Visual C++ runtime (redistributable, Windows).
