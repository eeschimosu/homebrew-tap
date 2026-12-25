# eeschimosu/homebrew-tap

Official Homebrew tap for [iglustar.io](https://iglustar.io) open-source tools.

## Install

```bash
brew tap eeschimosu/tap
brew install sienna
```

Or in one command:

```bash
brew install eeschimosu/tap/sienna
```

## Available Formulas

| Formula | Description | Site | Source |
|---|---|---|---|
| `sienna` | Warm light theme (cream + terracotta) for 30 terminals, editors, and TUIs | [sienna.iglustar.io](https://sienna.iglustar.io) | [eeschimosu/sienna](https://github.com/eeschimosu/sienna) |

## Not in the tap yet

These tools have no GitHub Release, so there is no tarball or app to point a formula at. Install them from source until then.

| Tool | Will be | Needs first |
|---|---|---|
| [linkmedic](https://github.com/eeschimosu/linkmedic) | formula `linkmedicd` | tag `v1.0.0` |
| [lazymdm](https://github.com/eeschimosu/lazymdm) | formula `lazymdm` | tag `v2.1.0` |
| [fleethud](https://github.com/eeschimosu/fleethud) | formula `fleethud-agent`, cask `fleethud` | tag `v0.3.0` and a notarised Mac app |
| [localbrain](https://github.com/eeschimosu/localbrain) | formula `localbrain` | tag `v0.1.0` |
| [aerofractal](https://github.com/eeschimosu/aerofractal) | cask `aerofractal` | tag `v1.0.0` and a notarised Mac app |
| [FlapBoard](https://github.com/eeschimosu/FlapBoard) | cask `flapboard` | tag and a notarised Mac app |

### Release checklist

Run this on the Mac that holds the Developer ID certificate. A tag is public, so the maintainer decides when.

1. The version is the same in the package files, the Xcode project and the website. CI is green on the commit.
2. For a Mac app: build the release, sign it with Developer ID, notarise it with `xcrun notarytool submit --wait`, then staple it with `xcrun stapler staple`.
3. Tag that commit `vX.Y.Z` and push the tag.
4. `gh release create vX.Y.Z` with the notarised DMG and its SHA-256, or with source only for a command-line tool.
5. Download the published file again and take its checksum: `curl -fsSL <url> | shasum -a 256`.
6. Add `Formula/<tool>.rb` or `Casks/<tool>.rb` with that URL and checksum.
7. Before pushing: `brew audit --strict --online <tool>`, `brew install --build-from-source <tool>` and `brew test <tool>`.
8. Move the tool from this list to the table above.

## License

MIT
