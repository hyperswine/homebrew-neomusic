# hyperswine/neomusic Homebrew tap (moved)

**neomusic now installs from [hyperswine/tap](https://github.com/hyperswine/homebrew-tap):**

```sh
brew install hyperswine/tap/neomusic
neomusic --version
```

That formula installs a tested prebuilt binary for macOS (Apple Silicon, macOS 15
or newer), Linux x86-64 and Linux ARM64. Nothing is built from source, and GHC and
cabal aren't needed. Starting with 1.0 the command is called **`neomusic`** (it used to be
`neo-music`), and the CLI changed. See neomusic's
[CHANGELOG](https://github.com/hyperswine/neomusic/blob/main/CHANGELOG.md) for the
migration.

## Moving from this tap

```sh
brew uninstall neo-music
brew untap hyperswine/neomusic
brew install hyperswine/tap/neomusic
```

Your sample libraries stay where they are. If you used `NEOMUSIC_SAMPLES`,
neomusic 1.0 still reads it. Otherwise, `neomusic samples fetch` puts libraries in
`~/.local/share/neomusic/samples` (`neomusic samples path` shows where).

## Why it moved

This tap's `neo-music` formula builds from source with `ghc@9.8`, which Homebrew
disabled on 2026-12-08, so it no longer installs. The `neo-music` formula is kept
here, marked deprecated, so existing installs see where to go. This repository
stays up so old links and `brew tap` instructions still resolve.

## License

The formula files in this tap are MIT-licensed (see LICENSE). neomusic itself is
MIT-licensed from 1.0. Earlier versions were GPL-3.0-only.
