# Patch notes

Newest first. Each entry says what changed, the exact values and files it touches, and what you need
to do to pick it up (rebuild, restart, run SQL). Patches live in `tools/wotlk` and are applied to
`~/wotlk/source` in the order the guide lists them (step 3).

## 2026-11-30 (Core: solo dungeon finder)

### Core: one player can queue for a dungeon and go in
- **Asked** (Four, 2026-11-30): "does wotlk not allow solo dungeon finder queuing and entering". BFA did.
- **Cause:** stock TrinityCore 3.3.5 only forms a dungeon finder group at five players (1 tank, 1 healer, 3 DPS). `LFGQueue::CheckCompatibility` treats anything smaller as "compatible, wait for more", so a lone player sits in the queue. 3.3.5 has no config or GM toggle for it.
- **Changed** (`tools/wotlk/solo-lfg.patch`, after `personal-xp-rate.patch`; `LFGQueue.cpp`, `World.h`, `World.cpp`, `worldserver.conf.dist`): new option `DungeonFinder.Solo`. When it is 1, a queued player or partial group (2-4) matches on its own and gets "dungeon found" within seconds. Everything after the match is stock: a one-player LFG group is made, random-dungeon rewards come from the final boss, and the group is disbanded when its last member leaves the dungeon. Off when the key is missing (blizzlike); the `.dist` ships it at 1.
- **Status:** confirmed in game (Four, 2026-11-30: "that worked!"). PR #4.
- **Pick up:** apply the patch, build (`make install`), add `DungeonFinder.Solo = 1` to `worldserver.conf` (guide step 7), restart `worldserver`.

## 2026-11-30 (Core: DungeonScale and personal XP rate, ported from BFA)

### Core: `.zrxp rate` for every player
- **Found** (Four, 2026-11-30): ".zrxp rate 0 doesn't do anything... it just types it in say". The command used the `.npc info` permission (GM only, as in BFA), and 3.3.5 sends a dot command the account may not use as normal chat.
- **Changed** (`tools/wotlk/personal-xp-rate.patch`, `zr_xp_rate.cpp`): `.zrxp` now uses the permission of `.commands`, which every account has. `.dungeonscale` stays GM-only.
- **Status:** confirmed in game (Four, 2026-11-30: "confirmed working").
- **Pick up:** re-apply the patch (or change `RBAC_PERM_COMMAND_NPC_INFO` to `RBAC_PERM_COMMAND_COMMANDS` on the `"rate"` line of `zr_xp_rate.cpp`), build, restart.

### Core: `.zrxp rate` slows your own leveling
- **Asked** (Four, 2026-11-30): port zrbfacore's `.zrxp` to WotLK.
- **Changed** (`tools/wotlk/personal-xp-rate.patch`, after `dungeon-scale.patch`; new `scripts/Custom/zr_xp_rate.cpp`): `.zrxp rate <0-1>` sets the character's own XP multiplier for every XP source (kills, quests, exploration): 0.5 = half, 0 = no XP; `.zrxp rate` alone shows it. Saved per character, reported at login when below 1, removed when the character is deleted. Rested XP is based on the reduced kill XP. No weekend double XP here (3.3.5 has no `XpWeekend.cpp`).
- **Changed** (same patch, `sql/custom/characters/2026_12_01_00_character_xp_rate.sql`): table `character_xp_rate` (guid, rate). `worldserver` applies it itself on its next start. No row = rate 1.
- **Status:** confirmed in game (Four, 2026-11-30). PR #3.
- **Pick up:** apply the patch, build, restart `worldserver`.

### Core: DungeonScale, solo dungeons
- **Asked** (Four, 2026-11-30): port zrbfacore's DungeonScale to WotLK.
- **Changed** (`tools/wotlk/dungeon-scale.patch`, first patch): BFA's `dungeon-scale`, `-xp`, `-quest-xp` and `-guardians` patches as one. New `scripts/Custom/dungeon_scale.cpp`:
  - 5-man dungeon creatures scale to the players inside: solo health x0.30 (Normal, Elite), x0.35 (MiniBoss), x0.40 (EndBoss); damage x0.30 / x0.30 / x0.35 / x0.35; a straight line up to x1.0 at five players. Raids off by default (`DungeonScale.Raid.Enable`).
  - No hit from a scaled creature takes more than 35% of your max health (`DungeonScale.HitCap.Pct`) while the group isn't full.
  - Boss adds (including guardian summons) are scaled like their boss. NPC heals on scaled mobs are scaled too.
  - Kill XP stops in a dungeon once you have an achievement for completing it that counts there (`DungeonScale.XP.StopAfterCompletion`); a normal achievement counts in Heroic too, a Heroic one only in Heroic (read from `achievement_criteria_data` type 12). Quests still give XP.
  - GM commands `.dungeonscale info` and `.dungeonscale creature`.
- **Changed** (same patch, core): hooks 3.3.5 lacks: `AllCreatureScript` (creature added/removed, level stats set), `PlayerScript::OnUpdate`, `UnitScript::ModifyHealReceived` (3.3.5's `OnHeal` runs after the heal is applied). `Player::GiveXP` stops when a script takes all XP. `DUNGEON SCALE` block at the end of `worldserver.conf.dist`.
- **Not ported:** scenario and Mythic+ settings (WotLK has neither), Solocraft notes (not in 3.3.5).
- **Status:** confirmed working on the VM (Four, 2026-11-30). PR #3.
- **Pick up:** apply the patch, build, copy the `DUNGEON SCALE` block into `worldserver.conf` (guide step 7), restart `worldserver`.
