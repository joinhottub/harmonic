# Harmonic by Hottub

This is where the installers of Harmonic lie, the web browser by Hottub.

**Get Harmonic at [harmonicbrowser.com](https://harmonicbrowser.com).** The website always leads to the newest version and
says what your Mac needs.

You can also take it from [Releases](https://github.com/joinhottub/harmonic/releases). If there is nothing under Releases,
Harmonic has not come out yet.

## What is in a release

- `HarmonicByHottub-<version>-mac-arm64.dmg`, the installer for Macs with Apple silicon, signed by Hottub, Inc. and checked
  by Apple.
- The same name with `.manifest.json` behind it: the version, the size and the checksum of the installer.
- `appcast-arm64.xml`, which an installed Harmonic reads to find its updates. You don't need it.

## To be sure that a download is ours

Compare its checksum with the one in the text of the release:

```sh
shasum -a 256 ~/Downloads/HarmonicByHottub-*.dmg
```

## Questions

Write to [feedback@joinhottub.com](mailto:feedback@joinhottub.com), or use
[our contact page](https://joinhottub.com/contact). What changed in each version is at
[harmonicbrowser.com/releases](https://harmonicbrowser.com/releases).
