# high-stakes-speed-92f1a4cc

Generated cartridge, certified by the LULZ-SENTRY pipeline and committed by
`investarch/games_publish.py`. No human touched the offsets or the tests.

| field | value |
| --- | --- |
| trend | high stakes speed |
| mechanic spec | high_stakes_speed |
| mechanism | sub-pixel acceleration coefficients + screen-shake interrupt |
| sha256 | `92f1a4cc3d8448a0a8716b2f43186370a0a99f1154076c5b96b758a0ba22f99a` |
| bytes | 65536 |
| instructions | 970 |
| victory frame | 215 |
| WORLD_FLAGS at victory | `7` |
| mechanic verdict | CERTIFIED |
| linker | 7/7 |
| sentry verdict | SHIPPABLE |

## Verification

```bash
sha256sum game.gba   # must equal the sha256 above
```

The cartridge is a 65,536 B ARM7TDMI image. Emulators and flashcart loaders that
skip the BIOS logo check will run it; the 156-byte Nintendo logo region at 0x04
is deliberately left zeroed because it is Nintendo's mark.
