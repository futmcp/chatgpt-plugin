# futmcp browser

`plugin/browser/futmcp-browser` is the futmcp browser server. It is built from the source in https://github.com/futmcp/browser at the tag `futmcp-browser--v0.7.0`.

```
6d7a0d3bbc11ba027142c59d95a6df403a949704c162051d0f4404e479d07dc8  futmcp-browser
```

How to check the file:

1. `shasum -a 256 plugin/browser/futmcp-browser` prints the `futmcp-browser` value above.
2. Check out the tag `futmcp-browser--v0.7.0` of https://github.com/futmcp/browser and build it as its README says. The build gives the same sha256.
3. The release `futmcp-browser--v0.7.0` of https://github.com/futmcp/browser has the asset `futmcp-browser-0.7.0.sha256` with the same value.

The CI of this repository compares the shipped file with this file and with that release asset.

On first use the server downloads the futmcp browser (Chromium, about 180 MB) once. See the README of https://github.com/futmcp/browser.
