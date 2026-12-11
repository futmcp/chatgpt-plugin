# FUTMCP browser

`plugin/browser/futmcp-browser` is the FUTMCP browser server for macOS, and `plugin/browser/futmcp-browser.exe` the same server for Windows. It is built from the source in https://github.com/futmcp/browser at the tag `futmcp-browser--v0.13.0`.

```
22a53a949f602b9faac217d84cb47c3f1d8e9ecd4230ebc76a8a6162468d514a  futmcp-browser
06332d2c336eb2483338f5b7fecf3beb3b9224ea7d1956bca52fb52b1b123533  futmcp-browser.exe
```

How to check the file:

1. `shasum -a 256 plugin/browser/futmcp-browser` prints the `futmcp-browser` value above. `shasum -a 256 plugin/browser/futmcp-browser.exe` prints the `futmcp-browser.exe` value.
2. Check out the tag `futmcp-browser--v0.13.0` of https://github.com/futmcp/browser and build it as its README says. The build gives the same sha256.
3. The release `futmcp-browser--v0.13.0` of https://github.com/futmcp/browser has the asset `futmcp-browser-0.13.0.sha256` with the same value.

The CI of this repository compares the shipped file with this file and with that release asset.

The server uses your Chrome or Edge in a separate window with its own profile. Only when a Mac has neither, and only after you say yes, it downloads the futmcp browser (Chromium, about 180 MB) once. Windows has no download: Edge comes with Windows. See the README of https://github.com/futmcp/browser.
