# Known issues

Problems we already know about. No need to report these again.

| Issue | Where | Workaround | Fixed in |
|---|---|---|---|
| The HOME Menu still shows the Japanese title and banner | Luma version only | Luma can't replace these. The patched CIA has them in English | |
| "The update data is corrupted, so your save data can no longer be used" | Luma version, with an old `exheader.bin` | Your save should be fine. Delete `exheader.bin` from `luma/titles/00040000001B2500` on the SD card and start the game again | |
| The game is still in Japanese | Luma version | Check that game patching is on in Luma, that the 1.1 update is installed, and that both `code.ips` and `romfs/emd2en.bin` are in `luma/titles/00040000001B2500` | |
| Other mods for this game are mostly ignored | Luma version, when they replace files in the same folder | None. The patch only looks for its own files, which keeps the game fast | |
| The electronic manual opened from the HOME Menu is Japanese | Both versions | An English manual (PDF) is in this download. | |
| The DLC's shop listing is Japanese | Both versions | None needed. The DLC needs no patching and its quests are in English in the game | |
