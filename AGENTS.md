# AGENTS.md

Invariants for anyone or anything touching this repository.

1. **Only the pipeline writes here.** Cartridges arrive via
   `investarch/games_publish.py`. Do not hand-commit a `.gba` file.
2. **SHIPPABLE only.** A build that fails the linker, the mechanic audit or the
   play-through must never be committed. Withholding is correct behaviour.
3. **Never trust a write without a read-back.** `games_publish.publish()`
   re-downloads each cartridge and compares sha256. A 201 response is not proof.
4. **Do not regenerate a slug for a changed cartridge.** The slug carries the
   first 8 hex of the sha256, so a new build lands in a new directory and the
   old artifact keeps its provenance.
5. **Do not embed the Nintendo logo.** The 156 bytes at 0x04 stay zeroed.
6. **Do not rewrite history** to remove a bad cartridge. Add a new directory;
   leave the record intact.
