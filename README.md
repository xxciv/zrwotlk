# zrwotlk

Notes and tools for running [TrinityCore](https://github.com/TrinityCore/TrinityCore) 3.3.5, a World of
Warcraft: Wrath of the Lich King 3.3.5a (build 12340) server emulator, on Debian 13.

- [`docs/trinitycore-335-debian13.md`](docs/trinitycore-335-debian13.md): building the core natively on
  Debian 13 with Clang and MySQL 8.4, creating the databases, extracting client data, configuring and
  starting `authserver` and `worldserver`, and connecting a client.
- [`tools/wotlk/dungeon-scale.patch`](tools/wotlk/dungeon-scale.patch): scales dungeon creatures to the
  number of players inside (solo dungeons), caps how hard one hit can land, and stops kill XP in a dungeon
  you have completed. Ported from zrbfacore's DungeonScale.
- [`tools/wotlk/personal-xp-rate.patch`](tools/wotlk/personal-xp-rate.patch): `.zrxp rate 0-1` sets a
  character's own XP rate. Ported from zrbfacore.
- [`tools/wotlk/solo-lfg.patch`](tools/wotlk/solo-lfg.patch): `DungeonFinder.Solo` lets one player (or a
  partial group) queue for a dungeon and go straight in.
- [`PATCHNOTES.md`](PATCHNOTES.md): every change to our patches, newest first, with what to do to pick it up.

The layout follows our BFA build, [zrbfacore](https://github.com/xxciv/zrbfacore).
