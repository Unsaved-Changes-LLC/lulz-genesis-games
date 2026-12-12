# lulz-genesis-games

Machine-generated, Sentry-certified GBA cartridges. One directory per alternate
meme reality under `games/`.

Every cartridge in this repository was produced by the LULZ-SENTRY pipeline:
a market trend is translated into a GBA hardware mechanism, a Virtual Linker
derives every ROM offset from asset sizes, and headless play agents must reach
the victory flag before anything is committed. No human edits offsets or tests.

## Layout

```
games/<reality-slug>-<sha8>/
  game.gba        the 65,536 B ARM7TDMI cartridge
  MANIFEST.json   trend, mechanic spec, verdict, victory frame, hashes
  README.md       per-cartridge provenance and verification command
```

## Trust rule

A directory exists here only if the pipeline returned SHIPPABLE. A rejected
build is withheld and never committed, so a listing in this repo is a claim that
the cartridge passed the linker, the mechanic audit and the play-through.

## Verification

Each cartridge README carries its sha256. Confirm any file with
`sha256sum game.gba`.

## Known limits

The 156-byte Nintendo logo region at 0x04 is deliberately zeroed: it is
Nintendo's mark and is not embedded. Emulators and flashcart loaders that skip
the BIOS logo check run these images. Audio is programmed but inaudible because
the emulation core has no synthesis stage.
