# delulu-realm-64a1de63

Generated cartridge, certified by the LULZ-SENTRY pipeline and committed by
`investarch/games_publish.py`. No human touched the offsets or the tests.

| field | value |
| --- | --- |
| trend | psychological horror |
| mechanic spec | psychological_horror |
| mechanism | palette-cycling flicker + randomised OBJ positions |
| sha256 | `64a1de6312cd8aa59d46f2faaf52f7bd6f874d4deea9b49f3b9cb09a943dc8cb` |
| bytes | 65536 |
| instructions | 973 |
| victory frame | 311 |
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
