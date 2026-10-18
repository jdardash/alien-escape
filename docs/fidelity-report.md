# Galaga fidelity report

Date: 2026-07-31 (audited, then revised the same day once the gaps were closed)
Scope: `alien-escape` at commit-time state of `src/` (systems, entities, scenes) versus
Namco's 1981 arcade *Galaga*, plus a comparison against public open-source Galaga clones.

**Status.** This began as a gap analysis. Every gap it identified has since been
addressed, so the table below records the *current* state and section 2 records what was
changed and what is still approximate.

Six passes have now been made. The first closed the twelve gaps in section 2; the second
and third (sections 4 and 5) closed choreography, the sound bank and the artwork; the
fourth and fifth (sections 6 and 7) brought the ROM-derived structures, the cabinet around
the game, and demo play. The sixth, recorded in section 9, replaced the authored byte
values with the ROM's own: the data the fifth pass said was never published turned out to
be published, and the caravan rows, the flight bytecode, the difficulty nibbles, the
capture machine and the starfield are now the arcade's bytes, cited line by line. What is
left under "What is still not authentic" is the deliberate originality of the art and
audio, the fact of being a browser, and a short list of labelled authored constants.

## How to read the citations

Every authentic-Galaga number below carries a URL. Two caveats on sourcing:

- **StrategyWiki blocks automated fetches.** `strategywiki.org` returns HTTP 403 behind
  Cloudflare to every tool used here (WebFetch, curl with browser user agents, the
  `action=raw` API endpoint, and a text-extraction proxy). Where StrategyWiki is cited,
  the text was recovered from search-engine result snippets rather than a direct read.
  Those citations are marked `[snippet]`. Where possible they are corroborated by a
  second, directly-fetched source.
- **Anything marked `unverified`** could not be pinned to a source and must not be
  treated as an authentic value.

Primary directly-fetched sources:

- Academic Kids encyclopedia mirror of the early Wikipedia *Galaga* article —
  https://academickids.com/encyclopedia/index.php/Galaga
- Wikipedia, *Galaga* — https://en.wikipedia.org/wiki/Galaga
- PixelatedArcade technical specs — https://pixelatedarcade.com/games/galaga/techspecs
- Set Side B, "The 'No Fire' Trick in Galaga" — https://setsideb.com/the-no-fire-trick-in-galaga/
- Computer Archeology, Galaga disassembly index — https://www.computerarcheology.com/Arcade/Galaga/
- Jason Eckert, "The Galaga no fire cheat mystery" — https://jasoneckert.github.io/myblog/the-galaga-no-fire-cheat-mystery/
- Retro Game Deconstruction Zone, "Metamorphosis: From Galaxian to Galaga" —
  https://www.retrogamedeconstructionzone.com/2020/05/metamorphosis-from-galaxian-to-galaga.html

ROM-level sources, added by the fourth and sixth passes. Where a row below says
"matches (ROM data)", the bytes came from these, with the file and line cited:

- hackbar/galaga, an annotated Z80 disassembly of the Galaga program ROMs — the
  `gg1-1.s` through `gg1-5.s`, `new_stage.s`, `game_ctrl.s` and `task_man.s` files cited
  throughout — https://github.com/hackbar/galaga
- The ZaneLogi `galaga_clone` research corpus: routine-by-routine research notes over
  that disassembly, with verbatim JS ports of the data tables it dissects —
  https://github.com/ZaneLogi/ZaneLogi.github.io/tree/main/galaga_clone
- MAME's starfield sources: the historic `src/mame/video/galaga.c` (the measured
  `star_seed_tab` of the Namco 05XX) and the modern `starfield_05xx.cpp` device

All three are mirrored locally under the gitignored `reference/` directory so the
transcriptions can be re-verified offline, and the five dissection reports distilled
from them — paths and motion, stage init, attack and difficulty, capture and
transients, starfield — live in `docs/rom-research/`.

---

## 1. Comparison table

| Mechanic | Authentic Galaga (1981) | This repo | Verdict |
|---|---|---|---|
| Formation size | 40 enemies | 40 (`FORMATION_SIZE`, `src/systems/formation.js:36`) | matches |
| Formation layout | Boss Galaga in one row of four; Goei/butterflies in two rows of eight; Zako/bees in two rows of ten ([StrategyWiki Gameplay, snippet](https://strategywiki.org/wiki/Galaga/Gameplay)) | Row 0: 4 boss (cols 3-6); rows 1-2: 8 goei each (cols 1-8); rows 3-4: 10 zako each (cols 0-9) — `src/systems/formation.js:28-34` | matches |
| Zako score, in formation / diving | 50 / 100 ([Academic Kids](https://academickids.com/encyclopedia/index.php/Galaga)) | 50 / 100 (`src/systems/scoring.js:15,22`) | matches |
| Goei score, in formation / diving | 80 / 160 ([Academic Kids](https://academickids.com/encyclopedia/index.php/Galaga)) | 80 / 160 (`src/systems/scoring.js:16,23`) | matches |
| Boss Galaga, in formation | 150 ([Academic Kids](https://academickids.com/encyclopedia/index.php/Galaga)) | 150 (`src/systems/scoring.js:17`) | matches |
| Boss Galaga diving, 0 / 1 / 2 escorts | 400 / 800 / 1600 ([Academic Kids](https://academickids.com/encyclopedia/index.php/Galaga)) | 400 / 800 / 1600 (`src/systems/scoring.js:30`) | matches |
| Escorts required to be killed first? | No — unlike Galaxian, the bonus applies without killing escorts first ([StrategyWiki Gameplay, snippet](https://strategywiki.org/wiki/Galaga/Gameplay)) | No such requirement; escort count read at kill time (`GameScene.js:363,551`) | matches |
| Boss Galaga hit points | 2 ([Wikipedia](https://en.wikipedia.org/wiki/Galaga)) | 2 (`src/config.js:67`) | matches |
| Boss damage colour | Green at full health, changes on the first hit (sources disagree: "blue" vs "purple") ([search corroboration](https://www.ssbwiki.com/Boss_Galaga)) | Two palettes over one hand-authored 16 x 16 grid: green while it has both hit points, purple after the first (`BOSS_SPRITE`, `config.js`; `BOSS` in `src/art/pixelArt.js`; `showBossDamage`, `entities/enemy.js`) | matches |
| Extra lives | 20,000, then 70,000, then every 70,000 (factory DIP default) ([Academic Kids](https://academickids.com/encyclopedia/index.php/Galaga); [Museum of the Game DIP tables](https://www.arcade-museum.com/tech-center/game-dips/galagao)) | 20,000 / 70,000 / every 70,000 (`src/systems/scoring.js:80-98`) | matches |
| Starting lives | 3 (factory DIP default) ([Museum of the Game DIP tables](https://www.arcade-museum.com/tech-center/game-dips/galagao)) | 3 (`src/config.js:20`) | matches |
| Player bullets on screen | 2, or 4 with the dual fighter ([Steam community guide](https://steamcommunity.com/sharedfiles/filedetails/?id=2926871061); [Data Driven Gamer](https://datadrivengamer.blogspot.com/2019/07/game-78-galaga.html)) | 2 / 4 (`src/systems/capture.js:115-117`) | matches |
| Fire-rate gate | None beyond the bullet limit and shot lifetime — a shot that hits frees its slot immediately ([Steam community guide](https://steamcommunity.com/sharedfiles/filedetails/?id=2926871061)) | Bullet limit only; the 180 ms cooldown was removed (`GameScene.fire`) | matches |
| When enemies fire | "Enemies only drop bombs while they arrive or while they are in a dive; they do not drop bombs while in formation." ([Academic Kids](https://academickids.com/encyclopedia/index.php/Galaga)) | Bombing gated on `DIVING`/`ENTERING` only; no formation fire timer exists (`GameScene.advanceEnemyFlight`) | matches |
| Max enemy shots on screen | 8 hardware sprites reserved for enemy shots ([Set Side B](https://setsideb.com/the-no-fire-trick-in-galaga/)) | 8 (`DIVE.maxBombs`, enforced in `GameScene.fireEnemyBullet`) | matches |
| Entry to formation | Five waves of eight, membership from `db_attk_wav_IDs` (gg1-3.s:1489): wave 1 is centre butterflies and bees, **the four bosses arrive in wave 2**. The stage's caravan row is compiled to a flat byte stream (`c_25A2`, gg1-3.s:1168-1423) that the launcher walks one byte per frame on a `frame & 7` beat under a 12-slot in-flight cap (`f_2916`, gg1-3.s:1658-1745); combat waves chain the moment the sky is clear, and only challenge waves wait the 2-tick timer (`l_2953`, gg1-3.s:1682-1709) | The same stream machine over the same bytes: `compileStream` / `stepWaveLauncher` in `src/systems/caravans.js`, the wave IDs verbatim in `caravanData.js` | matches (ROM data) |
| Entrance data | `d_combat_stg_dat`: 13 caravan rows of 18 bytes (gg1-3.s:1461) -- a bomb-mask header, five `[transient, lefty, righty]` triplets, terminator -- selected by `d_combat_stg_dat_idx[rank * 17 + row]` (gg1-3.s:1437). A path byte holds a shape index in bits 0-5 (combat rows use only shapes 0-5), the variant-pair member **and negated-rotation** flag in bit 6, and a launch gate in bit 7; the triplet's first byte loads transient fly-through enemies from stage 4's rows | All 13 rows, both index tables, the 24-entry `db_2A3C` shape index and the 12-entry `db_2A6C` spawn-variant table, byte for byte (`src/systems/caravanData.js`, `flightData.js`); `tests/caravanData.test.js` pins every table against the disassembly | matches (ROM data) |
| The first entrance pattern | Stage 1 wave 1: both pair members spawn at top centre, 32 px apart (`db_2A6C` entries 0/1, gg1-3.s:1928), and the "both sides at once" look is the **mirrored arcs** -- bit 6 negates the partner's every rotation rate (gg1-3.s:1892-1894, gg1-5.s:2014-2018) -- not opposite spawn points. Waves 2 and 3 of later variants enter from the bottom edges of the screen | Falls straight out of row 0's own bytes, `0x00 / 0xC0`: same shape, negated rotation, second member ungated so it launches one frame behind its gated leader. The pair geometry -- partners 32 px apart at top centre -- is pinned in `tests/paths.test.js` | matches (ROM data) |
| Difficulty rank | `bmbr_stg_cfg_dat`: 4 sub-tables x 26 stages x 5 packed bytes -- ten nibble parameters per stage (new_stage.s:143-198) -- reached through the rotation LUT `[1, 2, 3, 0]` (new_stage.s:124-128), while the caravan index takes the raw rank directly (gg1-3.s:1197). The factory letter A is raw value 3; stages past the table cycle by fours (`while (s >= 0x1B) s -= 4`, new_stage.s:31-35), so stages 23-26 repeat forever | The full 520-byte table and both rank mappings, verbatim, in `src/systems/difficultyData.js` / `difficulty.js`; rank set from the attract screen and stored like the machine setting it is | matches (ROM data) |
| Two-player play | Two start buttons; players alternate, each with their own score, ships, stage and accuracy, and the live one's `nUP` blinks | `src/systems/players.js` is the session: `loseShip` spends the life, retires the player and hands the machine over, and `GameScene.handOverTurn` tears the board down and restarts the incoming player's own stage. Both score columns are live and the results screen reports two runs side by side | matches |
| Attract mode | Logo, value chart, copyright, **demo play**, high-score board, round again ([StewBC/Galaga `attract.agc`](https://github.com/StewBC/Galaga/blob/master/attract.agc)) | Four panels on a six-second cycle, then the machine plays itself for 42 seconds and returns to the logo. The demo pilot is a pure function of the board in `src/systems/demo.js`; it is subject to every rule a player is, and it never touches the score table | matches |
| Credit model | `CREDIT n` at all times, `PUSH START BUTTON`, coin sound tied to the credit going up | `CREDIT 2` on the attract screen, counting down by the number of players a start button takes. A browser has no coin slot, so the machine is effectively on free play and the credits reset with the attract loop | matches, on free play |
| Divers return to formation | Survivors exit and re-enter to rejoin the grid | Same (`GameScene.js:743-750`) | matches |
| Formation motion | During fly-in, a triangle sway: 1 px per 4 frames, clamped at +/-32 px (`f_2A90`, gg1-3.s:1998-2031). When the fly-in completes the grid coasts back to centre and hands off to the `d_1E64` bitmap pulse (`f_1DE6`): per-column X *and per-row Y* offsets stepped by rotating bitmap bytes under a 0x00-0x1F / 0xA0-0x81 phase counter (gg1-2_fx.s:1721) | Both machines, the handoff, and the four 16-byte bitmaps verbatim (`src/systems/formation.js`). `FORMATION.spacingX` is the ROM's 16 px column pitch through the x3 adapter (48 screen px, corrected from an authored 57), so peak sway meets the screen edge exactly as it does on the cabinet | matches (ROM data) |
| Tractor beam trigger | Every *other* boss launch is a solo capture mission on `db_0454` (gg1-2_fx.s:1011; gg1-5.s:359-366), blocked while a ship is already held. F4 aims once at the player's column, the boss stalls on the `00 FC FF` segment, spins to face straight down, and the cone unfurls as 11 strips at `parms[6]` frames per strip -- 12 on stage 1 down to 3 late, the beam speeding up with the stage -- then holds a **fixed 64-frame grab window** in which capture is a positional test, \|beamX - shipX\| < 27 px, with no drag (gg1-3.s:458-694). Capture can happen only in that window | The same machine: launch alternation and the cflag in `attack.js`, the strip cone in `beam.js`, the F4 aim / stall / grab window driven through `capture.js` and `GameScene`; the player keeps full control until caught | matches (ROM data) |
| Capture cost | Costs the player a life ([Wikipedia](https://en.wikipedia.org/wiki/Galaga)) | `loseLife()` on capture complete (`GameScene.js:493`) | matches |
| Capture on last ship | Game over ([search corroboration](https://tvtropes.org/pmwiki/pmwiki.php/VideoGame/Galaga)) | Game over via `loseLife()` -> `endGame()` (`GameScene.js:605-612`) | matches |
| Rescue condition | A six-branch outcome table (gg1-5.s:1305-1456): rescue only by killing the blue (second-hit), flying captor while the captive dives beside it; shooting the boss **mid-pull releases the player with control back** (`l_2327`, gg1-3.s:639-649); a kill during the carry-home orphans the captive; a formation kill sends it rogue on `db_fltv_rogefgter`; shooting the captive loses it; a bomb hit is an ordinary kill | All six branches, in `capture.js`'s transition table and `GameScene`, each with its own test in `tests/capture.test.js` | matches (ROM data) |
| Captive behaviour while held | The captive is queued into the boss pool with its captor's own flight vector and flies the escort sortie as a literal squad member, bombing under the same launch-armed rules as any diver (gg1-2_fx.s:1221-1248; gg1-2.s:314-323) | Same: the held ship relaunches through the boss pool onto the escort path and bombs like an escort (`attack.js`, `GameScene`) | matches (ROM data) |
| Captive after its captor dies in formation | Goes rogue on `db_fltv_rogefgter` (gg1-5.s:356-357): a plain descent past the player's half ending in FF -- it despawns and never homes | Flies that path's own bytes through the interpreter and despawns (`flightData.js`, `GameScene`). It can still ram the player on the way down | matches (ROM data) |
| Shooting your own captive | 1,000 points, captive lost for good ([StrategyWiki Walkthrough, snippet](https://strategywiki.org/wiki/Galaga/Walkthrough)) | 1,000 and permanently lost, via a `bullets`/`captives` overlap into `GameScene.onCaptiveShot`, which drives the `CAPTIVE_DESTROYED` transition | matches |
| Dual fighter firepower | Two shots at a time, four on screen ([Data Driven Gamer](https://datadrivengamer.blogspot.com/2019/07/game-78-galaga.html)) | Two shots, limit 4 (`GameScene.js:799-802`, `capture.js:116`) | matches |
| Dual fighter drawback | "doubles your chances of getting hit" — wider target ([Data Driven Gamer](https://datadrivengamer.blogspot.com/2019/07/game-78-galaga.html)) | The second ship is a physics sprite in its own `wingman` group with its own overlaps against enemies and bombs (`GameScene.dockCaptive`, `GameScene.registerCollisions`) | matches |
| Dual fighter takes a hit | Loses one ship, reverts to single | Same (`GameScene.js:585-593`) | matches |
| Challenging stage cadence | "The third stage and every 4th thereafter" ([Wikipedia](https://en.wikipedia.org/wiki/Galaga)) — 3, 7, 11, 15, ... | `(stage - 3) % 4 === 0` for stage >= 3 (`stages.js:12-15`) | matches |
| Challenging stage enemy count | 40 ([Academic Kids](https://academickids.com/encyclopedia/index.php/Galaga)) | 40 (`GameScene.js:275`) | matches |
| Challenging stage structure | Five waves of eight from `d_challg_stg_dat` (gg1-3.s:1477-1485), flown over the sixteen token-free path shapes 6-23 by **the full 40-ID roster** -- a challenge wave 2 contains the four bosses, exactly as a combat wave 2 does. Routes end in FF: the enemies despawn and no formation assembles | The eight rows and the shapes verbatim (`caravanData.js`, `flightData.js`), launched through the same stream machine, with the challenge-only 2-tick inter-wave wait | matches (ROM data) |
| Challenging stage per-hit | 100 points ([Galaga Collection wiki, snippet](https://galaga.fandom.com/wiki/Challenging_Stage)) | 100 (`scoring.js:36`) | matches |
| Challenging stage perfect bonus | 10,000 ([Academic Kids](https://academickids.com/encyclopedia/index.php/Galaga)) | 10,000 (`scoring.js:39`) | matches |
| Challenging stage per-wave bonus | A per-wave bonus for clearing all eight of a wave is asserted by one snippet source but the value could not be confirmed | none | **unverified** |
| Challenging stage: enemies never fire, never dive | Correct — "aliens fly in a preset formation without firing at the player" ([Wikipedia](https://en.wikipedia.org/wiki/Galaga)) | Correct; player also cannot be hit by contact (`GameScene.js:202`) | matches |
| Distinct challenging stage patterns | Eight rows, selected `(stage >> 2) & 7` (gg1-3.s:1216-1222), so they repeat after stage 31 | Eight -- the ROM's own rows, wrapped identically (`caravanData.js`, `stages.js`) | matches (ROM data) |
| Transform bonus enemies | `f_1A80` (gg1-2_fx.s:671-833) arms **once per stage, when fewer than 10 enemies remain** -- an endgame set-piece, never on stages 1-3 or a bonus round. A resting bee flashes at 4 Hz for 64 frames, dives on the convoy region (gg1-5.s:370-420) and F2-splits two clones mid-dive, which F3-aim at the player and despawn; an unkilled leader flies home to the grid. Type bands step every 4 stages: Scorpion / Spy Ship / Flagship, 160 a ship plus 1,000 / 2,000 / 3,000 the set | The same trigger, flash, mid-dive split and homing leader (`attack.js`; the convoy bytes and F2/F3 tokens in `flightData.js` / `pathcode.js`); scoring in `scoring.js`. Each type is its own 16 x 16 pixel-art sprite in `src/art/pixelArt.js` | matches (ROM data; art original) |
| Stage flag denominations | 1, 5, 10, 20, 30, 50, combined greedily — stage 99 shows 50+30+10+5+four 1s ([StrategyWiki Gameplay, snippet](https://strategywiki.org/wiki/Galaga/Gameplay); independently corroborated by the `StageBadges` tuple `stage_1 stage_5 stage_10 stage_20 stage_30 stage_50` in [ihalseide/Galaga `source/constants.py`](https://github.com/ihalseide/Galaga/blob/master/source/constants.py)) | Same six values, greedy largest-first (`stages.js:70-91`) | matches |
| Stage flags drawn as flags | Yes, sprite flags | Six pixel-art pennants, one per denomination, each with its own colour *and* its own banner motif so they stay countable in greyscale (`FLAG_MOTIFS` in `src/art/pixelArt.js`, `createFlagTextures`) | matches (art original, not the ROM's) |
| Enemy hit sounds | Each rank of enemy has its own cry, and a Boss Galaga surviving its first hit sounds different from one dying | `deathSoundFor` picks per `EnemyType`, with a separate boss-stricken sound for the survived hit (`src/systems/audio.js`, `GameScene.destroyEnemy` / `onEnemyHit`) | matches |
| Player gun sound | Two alternating shot samples | `playerShotSound` alternates per trigger pull, so a dual fighter firing two at once does not lock to one sample | matches |
| Sounds in use | The cabinet is noisy: theme, coin, start jingle, dive, bomb, beam, capture, rescue, transform fanfare, extend chime, challenging-stage stings, death tune, a background pulse | All 28 sounds are wired to those events, and `SOUND_NAMES` is read off the bank so one cannot be composed and then forgotten. Before the audio pass, 7 of 28 were wired. All 28 are now synthesised rather than sampled -- the ripped mp3s are gone, and `tests/audio.test.js` fails if any audio file is committed again | matches |
| End-of-game results | Shots fired, number of hits, hit-miss ratio ([Data Driven Gamer](https://datadrivengamer.blogspot.com/2019/07/game-78-galaga.html)) | All three (`GameOverScene.js:61-68`, `stats.js`) | matches |
| Score ranking | The cabinet keeps a table of five and asks anyone who makes it for three initials, then shows the board on the attract screen | `loadScoreTable` / `scoreTableRank` / `insertScoreEntry` / `recordScore` in `persistence.js`, the entry panel in `GameOverScene`, and the board on both the results and title screens. Twenty-nine tests pin the ranking, the tie rule and the corrupt-storage fallbacks | matches |
| Name-entry music | A different tune for taking first place than for taking any other place | `highScoreEntry` for rank 0, `gameOverTune` otherwise (`GameOverScene.create`). Those are the repo's two `name_entry` files, which had been playing as a generic game-over sting | matches |
| HUD header | A blinking 1UP over the running score, HIGH SCORE over the board's best | Same (`GameScene.createHud`). The displayed high score is read from the top row of the board rather than kept beside it, so the header and the BEST 5 screen cannot disagree | matches |
| Enemy artwork | Zako a blue-and-yellow bee, Goei a red butterfly with blue wings, Boss Galaga the widest of the three | Hand-authored 16 x 16 pixel grids in `src/art/pixelArt.js`, generated NEAREST-filtered at exactly their drawn size. Original, drawn to the published descriptions, not traced from the ROM | matches (art original, not the ROM's) |
| The captured fighter | Drawn recognisably as the player's own ship | The player's grid in a different palette, so the silhouette is identical by construction and `tests/pixelArt.test.js` asserts it (`SHIP_RECOLOURS`) | matches |
| Display | 288 x 224 at 60.606 Hz, **vertical** orientation ([PixelatedArcade](https://pixelatedarcade.com/games/galaga/techspecs)) | 672 x 864 portrait (`config.js`) — exactly the cabinet's 7:9 ratio, scaled up for a browser | matches |
| Starfield | The Namco 05XX generates a **fixed table** of 252 stars -- four sets of 63, two sets lit at a time by two independent select bits -- with gun levels {0x00, 0x47, 0x97, 0xDE} and scroll speeds {-1, -2, -3, 0, 3, 2, 1, 0} (MAME historic `video/galaga.c`: `star_seed_tab`, `PALETTE_INIT`, `VIDEO_EOF`; `starfield_05xx.cpp`). Frozen in attract and with no fighter on the board, scrolling in play, **reversed during the capture pull** with an exact down-then-up position restore (task_man.s:359-375; gg1-2_fx.s:1414-1463) | The table, levels and speeds verbatim (`src/systems/starData.js`, `starfield.js`); the restore is a tested property. The 32-frame blink cadence is authored -- no source attests the period | matches (ROM data; blink cadence authored) |
| Stage 255 rollover | Next stage announced as stage zero ([Wikipedia](https://en.wikipedia.org/wiki/Galaga)) | `nextStage` wraps 255 to 0 (`stages.js`). Everything a stage decides for itself wraps with it; difficulty does not, because it is driven from a separate count of stages played | matches |
| "No-fire" bug | Bugs firing at X=0 leak the 8-entry shot buffer until enemies can never fire again ([Computer Archeology](https://www.computerarcheology.com/Arcade/Galaga/), [Set Side B](https://setsideb.com/the-no-fire-trick-in-galaga/), [Jason Eckert](https://jasoneckert.github.io/myblog/the-galaga-no-fire-cheat-mystery/)) | Reproduced as an operator switch, **off from the factory**: with it on, dodging the last two enemies for fifteen minutes locks all enemy fire until the page is reloaded, and any run finished after the trip shows NO FIRE - SCORE NOT RANKED and never reaches the board (`advanceNoFire` in `attack.js`, `dips.noFireBug`) | matches, gated. The reason it was once excluded -- an unlosable game producing ranked scores -- is handled by the disqualification rather than by pretending the bug never existed. |

**Headline:** every number in the scoring table, the extra-life ladder, the formation
layout, the challenging-stage cadence, the flag denominations and the bullet limit is
correct, and the choreography built on top of them now runs on the ROM's own data:
thirteen caravan rows launched through the arcade's byte-stream machine, 22 fly-in
blocks and the three attack-dive tables run by the segment-bytecode interpreter, the
4 x 26 x 10-nibble difficulty table with its per-frame reload lookups, the strip-built
tractor beam with its 64-frame grab window, the once-a-stage transform trio, the
capture machine's six rescue branches, and the 05XX's 252-star field. Where a byte is
the ROM's it is cited to the disassembly line; where one is authored, it says so at the
definition.

**What is still not authentic**, and is the honest remainder of this audit after the
sixth pass:

The authored-data caveat that headed this list for two revisions is gone. The caravan
rows and their index tables, the 22 fly-in blocks and their sub-paths, the three
attack-dive tables, the capture, carry-home, rogue and convoy paths, the 1,040
difficulty-table cells and the four reload tables behind them, the formation-motion
data and the starfield table are the ROM's own bytes, transcribed with citations
(section 9). What remains is different in kind -- four things, none of them a rule:

- **The artwork and audio are original, not the arcade's -- deliberately.** Every ship
  and flag is a hand-authored pixel grid in `src/art/pixelArt.js`, and the HUD text is
  an original 8 x 8 bitmap font; all 28 sounds are synthesised from
  `src/audio/soundBank.js`, with the four melodies composed for this game. Bandai
  Namco's sprites, samples and compositions stay out of a public repository with a live
  demo, and a local checkout can substitute the cabinet's own through the gitignored
  `assets/local/` overrides, which nothing can push back upstream.
- **It is a browser, not a cabinet.** The game plays on a 672 x 864 canvas -- the ROM's
  224 x 288 portrait canvas through a uniform x3 adapter -- with a keyboard, gamepad or
  touch screen where the cabinet had a leaf switch and a stick, localStorage where it
  had a coin box and a battery, and Phaser where it had two Z80s racing a raster. One
  substitution changes behaviour: the arcade's randomness comes from the Z80's R
  refresh register, which has no software counterpart, so transient placement rolls a
  seeded xorshift32 instead. Runs are therefore deterministic in a way the cabinet's
  never were; nothing else about the distributions changes.
- **A handful of authored constants remain because no source attests them**, each
  labelled as authored where it is defined: the starfield's 32-frame blink cadence (the
  corpus records no period at all), the exact post the held fighter settles on above
  its captor, the wording and placement of the orphaned-captive banner, which side the
  rescued ship docks on, and the "miss" sound placed -- by inference -- on a
  Challenging Stage that ends short of forty. Presentation choices standing where a
  fact could not be found, and nothing more.
- **The no-fire bug's provenance is outside the ROM corpus.** The fifteen-minute
  lockup behind its factory-off DIP switch is sourced from Computer Archeology and Set
  Side B; the disassembly corpus never mentions it, though it does contain the
  continuous-bombing gate on live player fire that the trick exploits. It stays behind
  its switch, and a run finished after it trips never reaches the score board.

---

## 2. Ranked gap list (historical -- every item below has been fixed)

This section is the original audit, kept as a record of what was wrong and why each fix
was made. **It describes the code as it was before the fixes, not as it is now.** The
"What is wrong" paragraphs are past tense in effect; the table in section 1 and the
remainder list above are the current state. Ranked, as originally written, by how
visible the gap was to someone watching a 30-second demo.

### 1. Entry choreography is a continuous 40-enemy stream, not five groups of eight

**What is wrong.** `GameScene.launchFormation` (`src/scenes/GameScene.js:251-262`) starts
all forty enemies on a flat 130 ms stagger and assigns each one a path by
`entryPath(index % 4, ...)`. Four different curves are therefore in the air
simultaneously and continuously for about five seconds. Galaga's opening is the exact
opposite: a tight single-file group flies one shared curve, finishes, and only then does
the next group start.

**Authentic value.** "At the beginning of each level, the enemies arrive in five groups
of eight enemies each"
(https://academickids.com/encyclopedia/index.php/Galaga). Entrance patterns are fixed per
stage, and there are three of them; the first is "the only pattern where enemies will
enter from both sides of the screen at the same time, with enemies entering single file
in short rows" ([StrategyWiki Walkthrough, snippet](https://strategywiki.org/wiki/Galaga/Walkthrough)).

**Where it changes.** `GameScene.launchFormation`, plus a new grouping helper in
`src/systems/formation.js` (an `entryGroups(stage)` returning five arrays of eight slot
indices) and a stage-indexed pattern selector in `src/systems/stages.js`. The path shapes
in `src/systems/paths.js:entryPath` stay usable; what changes is who flies which and when.

**Effort:** medium. Pure-side work is small and testable; the scene change is a loop
restructure.

### 2. Enemies shoot from inside the formation

**What is wrong.** `GameScene.scheduleDives` (`src/scenes/GameScene.js:320-324`) starts a
looping `fireTimer`, and `fireFromFormation` (`:709-718`) picks a random enemy whose mode
is `IN_FORMATION` and fires an aimed shot at the player. Galaga never does this. The
visual result is a static grid raining aimed bullets, which reads as Space Invaders or
Galaxian-with-extras rather than Galaga, and it is on screen for the whole demo.

**Authentic value.** "Enemies only drop bombs while they arrive or while they are in a
dive; they do not drop bombs while in formation."
(https://academickids.com/encyclopedia/index.php/Galaga). The entry-and-dive-only rule is
also what makes the no-fire bug possible at all, since the leaked shots come from bugs
"at the far left and right extremes of the board" while attacking
(https://setsideb.com/the-no-fire-trick-in-galaga/).

**Where it changes.** Delete `GameScene.fireFromFormation` and the `fireTimer` in
`GameScene.scheduleDives`; drop `formationFireIntervalMs` from
`stageDifficulty` in `src/systems/stages.js:62` and its test in `tests/stages.test.js`.
Compensate by raising dive frequency (`diveIntervalMs`) and dive bomb probability
(`DIVE.bombChance`, `src/config.js:41`) so the stage stays as dangerous.

**Effort:** small. This is mostly deletion.

Note that the existing timer-based design is the right *shape* — the comment at
`stages.js:53-60` correctly identifies that per-frame `Math.random()` firing ties
difficulty to refresh rate. The fix is to move that timer onto divers, not to reinstate
per-frame rolls.

### 3. Landscape display instead of Galaga's portrait screen

**What is wrong.** `SCREEN = { width: 800, height: 700 }` (`src/config.js:10`). The arcade
cabinet is a vertically-oriented monitor at 288 x 224 rotated to portrait. A near-square
landscape play field changes the entire feel: dives are short, the player has too much
horizontal room relative to vertical, and the formation looks squat.

**Authentic value.** "288 x 224 @ 60.606061 Hz", vertical orientation
(https://pixelatedarcade.com/games/galaga/techspecs).

**Where it changes.** `src/config.js:10` only, in principle — `paths.js`, `formation.js`
and `GameScene` all derive from `SCREEN` fractions. In practice `FORMATION.topY`,
`FORMATION.spacingX/spacingY`, `PLAYER.y`, the HUD text positions in
`GameScene.createHud`/`drawFlags`, and `ENTRY_FLOOR_FRACTION` in `paths.js:94` are all
absolute or tuned to the current ratio and will need re-tuning. A 3:4 field such as
576 x 768 keeps the arcade proportion while staying readable in a browser.

**Effort:** medium. One constant, then a re-tuning pass and a re-run of
`entryPathsStayAbovePlayer` in `tests/paths.test.js`.

### 4. The tractor beam opens at mid-screen instead of low on the field

**What is wrong.** `GameScene.attemptCapture` (`src/scenes/GameScene.js:398-404`) tweens
the boss to `SCREEN.height * 0.42` and opens the beam there, with the beam sprite scaled
`0.32 x 0.9` and its own hold timer. In the arcade the capture boss comes almost all the
way down, which is what makes the beam feel like a trap the player has to steer around
rather than a hazard hanging in the middle of the screen. This is the signature mechanic
and the one thing a demo viewer will be waiting for.

**Authentic value.** The Boss Galaga "peels off and dives straight down in a markedly
different pattern from the usual one-loop off the side, stops two inches above the bottom
of the screen, and a strange sound begins as a fan-shaped blue energy field emanates from
the bottom of the Boss Galaga"; if the fighter is out of range "eventually it retracts and
the Boss Galaga drops straight down to return to formation"
([StrategyWiki Walkthrough, snippet](https://strategywiki.org/wiki/Galaga/Walkthrough)).
On success, "FIGHTER CAPTURED" is displayed.

**Where it changes.** `GameScene.attemptCapture` (descent target), `GameScene.openBeam`
(beam anchor and vertical extent), `CAPTURE.descendDurationMs` / `beamWidth` in
`src/config.js:45-55`, and `GameScene.updateBeam` (`:817-833`) whose capture test
`this.player.y < this.beam.y + 140` assumes a long beam hanging from mid-screen. Add the
"FIGHTER CAPTURED" banner via the existing `showBanner`.

**Effort:** small.

### 5. Rescue does not require the captor to be diving, and the captive is inert

**What is wrong.** Two related problems in the capture cycle:

- `GameScene.onEnemyHit` (`:558-564`) rescues the captive whenever the flagged enemy dies,
  regardless of whether that boss was diving or parked in formation. The arcade rule is
  the opposite and it is the whole risk of the mechanic.
- The captive is `this.add.image(...)` (`:486-489`) with no physics body, so it cannot be
  shot. The `CAPTIVE_DESTROYED` transition in `src/systems/capture.js:68` is therefore
  dead code, and the 1,000-point payout for shooting your own fighter has nowhere to fire.
  The captive also never attacks.

**Authentic value.** "Once a Fighter is captured, rescue it (but don't shoot it) from a
diving Boss Galaga (not in formation) to have it rejoin you for double fire power." If you
shoot the captor while it is in formation, "eventually the captured Fighter will swoop
down on you... it will disappear off the bottom of the screen and go away." Shooting your
own fighter is worth 1,000 points but loses it permanently
([StrategyWiki Walkthrough, snippet](https://strategywiki.org/wiki/Galaga/Walkthrough)).

**Where it changes.** `GameScene.onEnemyHit` / `GameScene.rescueCaptive`
(`src/scenes/GameScene.js:496-513`); promote the captive to a physics sprite in a new
group and register an overlap in `GameScene.registerCollisions`; add a
`canRescue(state, captorMode)` predicate to `src/systems/capture.js` so the rule is
testable; wire `CAPTURED_FIGHTER_POINTS` (`src/systems/scoring.js:33`) to the
shot-your-own-captive path as well.

**Effort:** medium.

### 6. The dual fighter has no hitbox, so it is a pure upgrade

**What is wrong.** `GameScene.dockCaptive` (`:522-525`) creates the second ship as
`this.add.image`, and every player collider in `GameScene.registerCollisions`
(`:198-212`) tests only `this.player`. Bullets and divers pass through the right-hand
ship harmlessly. Combined with `onPlayerHit`'s dual-absorbs-a-hit branch (`:585-593`),
the dual fighter is strictly better than a single fighter with no cost at all, which
removes the risk-reward decision the mechanic exists to create.

**Authentic value.** The dual fighter "doubles your firing capacity... but also doubles
your chances of getting hit"
(https://datadrivengamer.blogspot.com/2019/07/game-78-galaga.html); it is "a much wider
target".

**Where it changes.** Make `this.dualFighter` a `this.physics.add.sprite` and add it to
the existing overlaps in `GameScene.registerCollisions`, routing a hit on it through the
same `CaptureEvent.DUAL_HIT` path.

**Effort:** small.

### 7. Transform bonus enemies are absent

**What is wrong.** From stage 4 the arcade periodically pulls a Zako out of formation,
pulsates it, and turns it into a trio of high-value bonus enemies. Nothing in this repo
does that, so stages 4 onward are visually identical to stages 1-2 apart from speed.

**Authentic value.** Yellow Scorpions worth 1,000 for the set of three (stages 4-6), green
Bosconian Spy Ships worth 2,000 (stages 8-10), Galaxian Flagships worth 3,000 (stages
12-14), then repeating in the same order
([StrategyWiki Walkthrough, snippet](https://strategywiki.org/wiki/Galaga/Walkthrough); the
3,000 flagship value is corroborated at
https://namco.fandom.com/wiki/Galaxian_Flagship). Note the scoring here is per set of
three, not per enemy — an important distinction if this is implemented.

**Where it changes.** New `transformFor(stage)` in `src/systems/stages.js` returning the
type and set value; a `TRANSFORMING` mode in `src/entities/enemy.js:13-20`; a scheduler
in `GameScene` alongside `scheduleDives`; a set-completion bonus in
`src/systems/scoring.js`. Also needs art the repo does not currently have, which conflicts
with the "no new art" non-goal in `docs/superpowers/specs/2026-07-31-galaga-rebuild-design.md:90`.

**Effort:** large (mostly because of the art and the set-tracking bonus).

### 8. Only four challenging-stage patterns, launched as one long stream

**What is wrong.** `challengingPath` in `src/systems/paths.js:237` selects with
`pattern % 4`, and `challengingPatternIndex` in `src/systems/stages.js:34` is unbounded,
so patterns 4-7 silently alias back onto 0-3. `GameScene.launchChallengingStage`
(`:275-284`) then launches all forty on a flat 110 ms stagger down a single pattern
rather than in five waves.

**Authentic value.** There are eight distinct challenging stages, repeating after stage 31
([StrategyWiki Walkthrough, snippet](https://strategywiki.org/wiki/Galaga/Walkthrough);
corroborated by
https://www.retrogamedeconstructionzone.com/2020/05/metamorphosis-from-galaxian-to-galaga.html
— "eight distinct bonus rounds, the last of which won't be seen until you pass stage 30").
Each consists of five waves of eight
([StrategyWiki Walkthrough, snippet](https://strategywiki.org/wiki/Galaga/Walkthrough)).

**Where it changes.** Add four more shapes to `challengingPath` and change `% 4` to `% 8`;
group the launch in `GameScene.launchChallengingStage` into five waves of eight.

**Effort:** medium (four new authored curves is the bulk of it).

### 9. Non-authentic 180 ms fire cooldown

**What is wrong.** `PLAYER.fireCooldownMs = 180` (`src/config.js:16`), enforced at
`GameScene.fire` (`:793`). Galaga gates the player purely on the two-shot limit and how
long each shot stays alive — a shot that connects frees its slot instantly, which is the
mechanical reason accuracy is worth tracking. A flat cooldown breaks that link and makes
close-range play feel sluggish.

**Authentic value.** "Your shot will travel to the top of the screen if it hits nothing,
and then you have to wait to shoot again. If you hit something, you can immediately fire
again. The two bullet limit is still in place"
(https://steamcommunity.com/sharedfiles/filedetails/?id=2926871061).

**Where it changes.** Remove `fireCooldownMs` from `src/config.js` and the cooldown check
in `GameScene.fire`/`GameScene.updatePlayer`. The existing `bulletLimit` from
`src/systems/capture.js:115` already does the correct gating on its own.

**Effort:** small.

### 10. No cap on enemy shots

**What is wrong.** `GameScene.fireEnemyBullet` (`:762`) creates a bullet unconditionally.
The arcade reserves exactly eight sprites for enemy shots, which is a real difficulty
ceiling at high stages.

**Authentic value.** "The game reserves exactly eight hardware sprites for enemy shots"
(https://setsideb.com/the-no-fire-trick-in-galaga/).

**Where it changes.** Early return in `GameScene.fireEnemyBullet` when
`this.enemyBullets.countActive(true) >= 8`; put the constant in `src/config.js`.

**Effort:** small.

### 11. Boss Galaga colours are inverted relative to the documented behaviour

**What is wrong.** `ENEMY_TEXTURE.boss = 'enemyBossPurple'` (`src/config.js:75`) with a
blue tint applied on damage (`GameScene.js:547`). The available sources describe a green
boss that changes colour on the first hit; they disagree on whether the damaged colour is
blue or purple, but both agree purple/blue is the *damaged* state, not the healthy one.
The repo also uses `enemyBossRed` for Goei, which is defensible — Goei are the red
butterflies.

**Authentic value.** Boss Galaga "can take two hits, turning from green to purple on the
first hit"; an alternative account says it "turn[s] blue when hit once"
(https://www.ssbwiki.com/Boss_Galaga, https://galaxian.fandom.com/wiki/Boss_Galaga).
Because the sources conflict on the damaged colour, treat only "healthy is green,
damaged is not green" as established.

**Where it changes.** `src/config.js:73-77` and the tint at `GameScene.js:547`. Needs a
green boss asset the repo does not have; a green `setTint` on the existing sprite is a
zero-asset approximation.

**Effort:** small.

### 12. Stage flags are rendered as numbers, not flags

**What is wrong.** `GameScene.drawFlags` (`:924-930`) draws the text "50", "30" and so on.
The arcade draws distinct flag sprites. The arithmetic underneath is correct — greedy
largest-first over 50/30/20/10/5/1, which reproduces stage 99 as 50+30+10+5+four 1s — so
this is purely a rendering gap.

**Where it changes.** `GameScene.drawFlags` plus six small assets. `stageFlags` in
`src/systems/stages.js:78-91` needs no change.

**Effort:** small (rendering) / medium (art).

---

## 3. What this repo already does better than typical clones

A later, wider survey — covering fidelity-focused recreations as well as casual
clones, and the feature diff against the closest competitor found — is in
[comparison-galaga-arcade.md](comparison-galaga-arcade.md).

The clones surveyed, with what was actually inspected:

| Repo | Language | Stars | Tests present? |
|---|---|---|---|
| [ihalseide/Galaga](https://github.com/ihalseide/Galaga) | Python / pygame | 16 | No — repository root contains no `tests/` directory and no `*_test.py` anywhere |
| [hoorayimhelping/Galaga5](https://github.com/hoorayimhelping/Galaga5) | JavaScript / canvas | 18 | No — ten `.js` files at repo root, no test file, no package manifest |
| [whoisryosuke/bevy-galaga](https://github.com/whoisryosuke/bevy-galaga) | Rust / Bevy | 20 | No — the entire game is one 21,053-byte `src/main.rs`, no `#[cfg(test)]` module, no `tests/` |
| [PatrickKalkman/python-pygame-galaga](https://github.com/PatrickKalkman/python-pygame-galaga) | Python / pygame | 8 | Barely — `tests/` holds `__init__.py` (0 bytes) and `splash_test.py` (880 bytes). One screen-state test; zero gameplay-rule tests |
| [goswami-rahul/alien-invasion-game](https://github.com/goswami-rahul/alien-invasion-game) | Python / pygame | 35 | No — no `tests/` directory |

Against that field, three things here are genuinely unusual.

**1. Game rules are a pure, dependency-free layer with real coverage.**
`src/systems/` plus `src/art/pixelArt.js` is ten modules that import nothing from Phaser,
and `tests/` is 244 `it()` cases across ten files (`audio` 12, `capture` 29, `flight` 11,
`formation` 31, `paths` 26, `persistence` 46, `pixelArt` 24, `scoring` 19, `stages` 39,
`stats` 7). Four of the five clones above have no tests at all; the fifth has one. This is
not a marginal difference in degree. It extends to the artwork: because every ship is data
rather than a PNG, "is this ship symmetric about its centre line" and "does the damaged
boss still have the healthy boss's silhouette" are unit tests rather than a squint.

**2. The scoring table is actually correct.** This matters more than it sounds. The most
complete pygame clone in the list, `ihalseide/Galaga`, awards a flat 400 for both Bee and
Butterfly and 800 for the boss
([`source/play.py`](https://github.com/ihalseide/Galaga/blob/master/source/play.py)) — a
table that matches no authentic value in the game, with no in-formation/diving split and
no escort tiers. This repo reproduces all eleven authentic scoring values plus the
20k/70k/70k extra-life ladder, and pins them in `tests/scoring.test.js`.

**3. Capture is a state machine, not a pile of booleans.** `src/systems/capture.js`
models the whole capture/rescue cycle as an explicit seven-state transition table with an
ignore-unknown-event rule, so an orphaned timer callback cannot corrupt it. None of the
surveyed clones implement capture at all — `Galaga5` has no capture, no formation grid and
an entirely empty `secondWave()` body; `bevy-galaga` has none; `ihalseide/Galaga` has none
and in fact never spawns enemies at all, with `next_stage()` carrying a literal
`# TODO: add enemies`. `PatrickKalkman/python-pygame-galaga` is a Bezier path *editor*
companion to a tutorial article rather than a playable Galaga.

**4. Frame-rate independence is handled deliberately.** `src/systems/flight.js` advances
on a millisecond delta and returns a new flight rather than mutating, and the comment at
`src/systems/stages.js:53-60` documents a real bug that was fixed: per-frame
`Math.random() < fireChance` made the same stage twice as hard on a 144 Hz display. By
contrast `Galaga5`'s `EnemyManager` mixes a `timeScalar` with raw per-frame constants
(`this.enemies[i].frame.x += 1 * modifier * timeScalar` alongside
`enemy.frame.x -= Math.pow(timeScalar, 0.5)`), which is the class of bug this repo went
out of its way to eliminate.

**One place a clone does something better.**
`PatrickKalkman/python-pygame-galaga` stores its Bezier control points as data
(`control_points.txt`) edited by an interactive tool, and its `bezier/path_point_selector.py`
explicitly maintains the relationship between a path point and the two control handles
either side of it, so adjacent cubic segments stay smooth at the join. This repo's paths
are hand-written literals in `src/systems/paths.js` with no continuity guarantee: at a
segment boundary the incoming and outgoing tangents are not constrained to be collinear,
so a path can kink. `tangentAngle` (`paths.js:63-69`) hides this by sampling numerically
across the boundary, but the geometry itself can still turn a corner. Extracting the
control points to data and adding a `pathIsSmooth` assertion to `tests/paths.test.js`
would be a cheap improvement and would make gap 8 (four more challenging-stage shapes)
much less painful to author.

---

## 4. What the second pass closed

The first revision of this report ended with three admitted gaps. All three are now
closed, each the same way: put the rule in a pure module, test it there, and leave the
scene doing nothing but Phaser.

**Entrance patterns are fixed per stage.** `entrancePatternFor(stage)` in
`src/systems/stages.js` picks one of three, and `buildEntryGroups(pattern)` builds all
five flights from it. Each flight member now carries the curve it flies and its `step` in
the launch order, which is what lets the first pattern -- the sourced "only pattern where
enemies enter from both sides at the same time" -- pair its members two to a step while
the other two stay single file. `assemblyDurationMs` reads the last step off the groups
rather than assuming eight, so the paired pattern's shorter assembly is not padded.
Six tests in `tests/formation.test.js` pin the shapes, including that exactly one of the
three enters from both sides at once.

**The captive fights.** `captiveCanBomb(state, captorIsDiving)` in `capture.js` is the
rule; the scene rearms the held ship when its captor begins a dive and fires at the same
point of the run the captor bombs from, so the pair of shots arrives together. When the
captor is shot down *in formation* the captive no longer drops off the screen: it flies
`captiveEscapePath` -- break away, converge on the player's column, one shot, out through
the bottom -- and can ram the player on the way. That is what makes taking the wrong shot
at a captor cost something beyond the forfeited rescue.

**The artwork is drawn, not borrowed.** `src/art/pixelArt.js` holds hand-authored pixel
grids and a strict parser; `src/art/textures.js` turns them into NEAREST-filtered
textures at run time. The three transform ships are 16 x 16, the size the arcade's own
sprites are, and are generated at exactly their drawn size so nothing is resampled. The
six flags are 10 x 12 pennants with per-denomination motifs. Because the art is data, it
is testable: `tests/pixelArt.test.js` asserts every ship is symmetric about its centre
line, which is the failure mode of hand-edited pixel grids, and that no two types share a
silhouette.

**And one gap the first pass never listed: the game was almost silent.** The repo shipped
28 sound files and used seven. The Boss Galaga's cry, the two alternating fighter shots,
the transform fanfare, the extra-life chime, the challenging-stage stings, the title
theme, the coin, the start jingle, the death tune and the background pulse were all
present and unreferenced. `src/systems/audio.js` is now the manifest and the selection
rules -- `deathSoundFor` gives each rank its own cry and distinguishes a boss surviving
its first hit from one dying, `playerShotSound` alternates per trigger pull -- and
`tests/audio.test.js` asserts the selection rules can never name a sound the manifest does
not load. 27 of the 28 files are wired.

## 5. What the third pass closed

The second revision ended with three admitted remainders and one row of the table still
reading "missing". All of it is now closed except the entrance-pattern mapping, which
cannot be closed without a source.

**The stage counter rolls over.** `nextStage` in `stages.js` wraps 255 to 0, which is what
the arcade's single-byte counter does, and the stage after 0 is 1 again. Everything a stage
decides for itself -- its entrance pattern, whether it is a Challenging Stage, which
transform enemy it produces, how many flags the HUD draws -- is derived from that number
and therefore wraps with it. Difficulty deliberately does not: `GameScene` keeps a separate
monotonic count of stages played and drives `stageDifficulty` from that, because handing a
player who has survived 255 stages the opening round's dive interval would be a bug wearing
a rollover's clothes.

**The cabinet's board is back.** Galaga does not keep one number, it keeps five names, and
it asks anyone who makes the table for three initials. `persistence.js` now holds the
ranking rules -- where a score lands, that a tie does not displace the score it matched,
that a scoreless run never qualifies, and that every corrupt-storage path falls back to the
factory ladder rather than to an empty board -- and `GameOverScene` has the entry panel.
The two `name_entry` sound files, which had been doing duty as a generic game-over sting,
now play the parts they were recorded for: one tune for taking first place, another for
taking any other place. The HUD's HIGH SCORE reads the top row of that board rather than a
second stored number, so the header and the BEST 5 screen cannot disagree.

**Every ship is drawn, and the borrowed sprites are gone.** The second pass authored the
three transform ships and the six flags as pixel grids; this one finished the job. The
fighter, the captured fighter, the Zako, the Goei and the Boss Galaga in both health states
are now 16 x 16 grids in `src/art/pixelArt.js`, generated NEAREST-filtered at exactly their
drawn size and used at scale 1. `assets/images/galaga_enemy_*.png`, `mainship.png` and
`capturedShip.png` have been deleted.

That last part is the one change here that *costs* fidelity, and it is worth being straight
about why it was made anyway. Those PNGs looked more like the cabinet than anything drawn by
hand will. They are also Bandai Namco's artwork, sitting in a public repository with a live
demo. Replacing them buys three things: the repository can honestly say its art is its own,
the boss's two health states become two palettes over one grid rather than a green tint laid
over purple artwork, and the whole sprite sheet becomes testable data -- `tests/pixelArt.test.js`
asserts every ship is symmetric about its centre line, that the four ranks have four different
silhouettes, and that each recolour is pixel-identical to the ship it recolours.

**And the last sound.** `challengeResultSound` gives `challengeMiss` the one event that fits
it: a Challenging Stage that ended short of forty. All 28 sounds are now wired, and
`SOUND_NAMES` is read straight off the bank, so a sound cannot be composed without an event
-- which is how twenty-one of the original files came to be sitting there unreferenced in
the first place.

Those files are gone. Every sound is now synthesised from a spec in
`src/audio/soundBank.js`; the mp3s they replaced were ripped from the ROM and served from a
public demo, and `tests/audio.test.js` now reads `git ls-files` and fails if any audio file
is ever committed again. See `docs/local-audio.md`.

## 6. What the fourth pass closed

The third pass ended claiming one open remainder: the stage-to-entrance-pattern mapping, "which
cannot be closed without a source". A source was then found — a reverse-engineering corpus derived
from the Galaga Z80 ROM, at
[`ZaneLogi/ZaneLogi.github.io/galaga_clone`](https://github.com/ZaneLogi/ZaneLogi.github.io/tree/main/galaga_clone),
citing routine addresses and data tables directly. It settled that item and overturned four others
this report had recorded as "matches". The full pass is in
[`galaga-audit-2026-07-31-pass4.md`](galaga-audit-2026-07-31-pass4.md); what changed here:

**Four rows of the table in section 1 were wrong.**

- *Boss damage colour.* The table recorded the sources as disagreeing between blue and purple and
  said purple was taken. The ROM account is unambiguous — "the first hit changes the boss's palette
  from green to blue" — so `BOSS_DAMAGED` is blue.
- *The captured fighter.* Drawn drained, in grey and violet. On capture the arcade "recolors to red
  (sprite code 7)" and holds it. Now red.
- *Transform bonus scoring.* Priced per set of three, with a partial set worth nothing, on the
  reading that the sources only quoted a per-set figure. A per-ship figure of 160 exists alongside
  them, so `transformKillPoints` pays 160 a ship and the set bonus on the third.
- *Entrance patterns.* Three, cycling `(stage - 1) % 3`. The ROM holds thirteen caravan rows indexed
  through a seventeen-row-per-rank table with a wrap past stage 23. `combatStageIndex` reproduces
  that index arithmetic; the three authored shapes remain three, and the code now says which half of
  that is authentic.

**Five behaviours were missing rather than wrong.**

The capture boss did not aim at the player, so the beam opened over whatever column the boss
happened to occupy; captures ran off a bare twelve-second clock with no stage or enemy-count gate;
stage 1 bombed, where the arcade's opening difficulty row disables bombing outright; the transform
trio never fired; and the challenging stage flew the full 4/16/20 formation roster rather than one
rank plus four Boss Galaga. All five are closed, the rules test-first in `src/systems/stages.js`
and `src/systems/scoring.js`.

**And the cabinet around the game arrived.** Sections 1-5 audit the game between "STAGE 1" and
"GAME OVER" and never look either side of it. Galaga's attract mode — logo, the chart of what every
enemy is worth, the bonus ladder, the board — is the part a passer-by sees before deciding to play,
and none of it existed. `TitleScene` is now that loop, with every figure on the value chart read
from `scoreFor()` at draw time so the chart cannot drift from the table it documents. Demo play, the
one part of the attract cycle where the machine plays itself, is still not implemented — it is closed
by the fifth pass, in section 7.

## 7. What the fifth pass closed

The fourth pass ended with a list of four things it had not done. This pass did all four.

**Demo play.** The attract loop showed four static panels and never demonstrated anything,
which is the half of the cabinet's attract cycle that actually sells the game. The machine
now plays itself: after the board panel, `TitleScene` hands the screen to `GameScene` with
`demo: true`, and the fighter is flown by `demoInput` in `src/systems/demo.js` -- a pure
function of the board that dodges what is falling at it, leaves an open tractor beam, and
otherwise lines up on the lowest enemy and fires. It is subject to every rule a player is,
including the two-shot limit; it never writes to the score table; any start button takes the
game off it mid-run, which is what a cabinet does. Seventeen tests fly the pilot without a
canvas.

**The caravan table.** "Three entrance patterns" was a strategy guide describing what a
player can *tell apart*; the ROM holds thirteen caravan rows of eighteen bytes and a
rank-indexed table that selects between them. `src/systems/caravans.js` is that table in the
arcade's own encoding, path byte for path byte -- shape in bits 0-5, mirror in bit 6, launch
gate in bit 7 -- with the cabinet's real stage-1 row as row 0. The three hard-coded
`{curves, paired}` patterns that used to live in `formation.js` are gone: the both-sides
entrance is no longer a special case in code, it is what `0x00 / 0xC0` decodes to. The six
fly-in shapes in `paths.js` are authored as left-hand approaches and mirrored by the bit, so
one shape serves both sides and cannot drift out of symmetry with itself.

**The rank dimension.** The arcade's difficulty is DIP-selected, A to D, and it is the reason
"stage 1 does not bomb" is true on a factory machine and false on a hard one.
`stageDifficulty(stage, rank)` takes the rank, `enemiesBomb` and `captureAllowed` take the
rank, and the caravan a stage flies takes the rank. It is set from the attract screen with
`R` and stored like a machine setting rather than carried in a game, because that is what it
is. The 26-row-per-rank parameter table is deliberately not ported; see the remainder list.

**Two-player alternating play.** The `1UP` had been blinking over a `2UP` column that could
never fill. `src/systems/players.js` is the session: two players, each with their own score,
ships, stage, round and accuracy, and one rule -- `loseShip` -- that spends the life, retires
the player when it was their last, and hands the machine to whoever is left. `GameScene`
banks the live game into the outgoing player's record, tears the board down, and restarts the
incoming player's *own* stage; the blink follows whoever is actually flying rather than
whoever the session has already moved on to. The results screen reports both runs side by
side and asks each qualifying player for initials in turn, re-ranking between them so nobody
is asked for three letters that a better score has already pushed off the board.

**And it was watched running.** The fourth pass admitted it had never seen its own changes in
a browser. This one drove a headless Chromium through the attract loop, a two-player start, a
handover, a full demo run and the two-name results screen. That caught two things unit tests
could not: the attract screen's bottom line was clipped off the canvas, and for the second and
a half between a death and the handover the incoming player's column showed the outgoing
player's score. Both are fixed. `docs/screenshots/demo-play.png` and
`docs/screenshots/two-player.png` are from that session.

## 8. Overall verdict

The numbers were right from the start, the behaviours caught up over four passes, and
the sixth pass -- recorded in section 9 -- replaced the last authored layer with the
ROM's own data. Every constant that can be looked up in a strategy guide is authentic
and unit tested, and so is what a strategy guide cannot hold: the caravan byte streams
and their wave order, the segment bytecode every flight runs on, the octant motion
model, the per-frame difficulty reloads, the strip-built beam and its 64-frame grab
window, the six rescue branches, the once-a-stage transform trio, and the 05XX's fixed
star table. The operator's cabinet is around it -- DIP switches, coinage, service mode,
attract demo, two players taking turns -- and the no-fire bug waits behind its switch.

What remains is listed at the end of section 1 and is narrower again than what it
replaced: original art and audio by deliberate licensing choice, the facts of being a
browser rather than a cabinet, a handful of labelled authored constants no source
attests, and one bug sourced from folklore-grade archaeology rather than the
disassembly. None of them is a rule error, and none of them is data this project could
have obtained and did not.

The rules layer that carries all of this is 745 unit tests across thirty Phaser-free
test files, a large share of them pinning ROM bytes and machine semantics directly
against the disassembly citations. Against the five clones surveyed in section 3 —
four with no tests at all and one with a single screen-state test — that is the part
of this repo least likely to be matched.

## 9. What the sixth pass closed

The fifth pass ended on a remainder that felt safe: the structures were the arcade's,
but "the published reverse-engineering gives the structures, the counts and the
addresses, but not the data", and closing that "would mean disassembling the ROM". That
premise was wrong. The bytes were published, three times over: in
[hackbar/galaga](https://github.com/hackbar/galaga), an annotated Z80 disassembly of
the program ROMs with every data table as labelled `.db` lines; in the
[ZaneLogi `galaga_clone` corpus](https://github.com/ZaneLogi/ZaneLogi.github.io/tree/main/galaga_clone),
which researched that disassembly routine by routine and ported its tables verbatim;
and in MAME's starfield sources, where the 05XX's star table was measured off the chip.
Five dissection reports in `docs/rom-research/` transcribed every table and every
routine's semantics with line citations, and five commits then ported them. What each
replaced:

**The starfield** became MAME's 252-star hardware table. The 63-star LFSR was an
approximation of the wrong kind of source -- the 05XX generates a *fixed* field, not a
random one. `starData.js` now carries `star_seed_tab`'s 252 records verbatim, four sets
of 63 with two lit at a time by two independent select bits, with the real gun levels
{0x00, 0x47, 0x97, 0xDE} and the real speed table. The field is frozen in attract (the
old title drift was wrong), stops dead with no fighter on the board, and runs backwards
during the capture pull with an exact down-then-up position restore.

**Difficulty** became the ROM's nibble tables and dynamic reloads. The replica's
4 x 26 x 10 table had the right shape and invented column meanings; the real row's ten
nibbles are mostly *indices into four secondary reload tables* (`d_08CD`, `d_08EB`,
`d_0909`, `d_0929`), recomputed every frame from the live bug count and a 2 Hz stage
timer -- the machine behind "the longer you camp, the harder it gets", which no static
per-stage scheme can express. `difficultyData.js` holds all 520 packed bytes and the
secondary tables verbatim, including the ROM's two intentional overrun reads (the
bugs-per-ten column 4 running off its row; the byte past `d_0929`, 0x3A). `attack.js`
is now `f_1B65`'s scheduler: a 16-frame tick, a djnz loop that decrements only the
first non-zero timer in [boss, red, yellow] order, a cap gate that parks an expired
timer at 1, reload before dispatch, one launch per tick, and a four-slot boss pool that
drains one member per frame and bypasses both the tick gate and the cap. Initial launch
timers are the ROM's hardcoded 0x16/2/2 ticks. The continuous-bombing endgame pins
every reload to 2 and loops divers through the FA token instead of sending them home.
Bombs arm at launch -- counter 0x1E, the `d_0909` mask, 0x14-frame spacing -- and each
bomb's vector is computed once at the drop, `vx = clamp(+/-3, 5 * dx/dy)`, and frozen,
which is why dodging works.

**Flights** became the ROM's segment bytecode. The invented heading-delta encoding is
gone; `pathcode.js` is a port of `f_08D3`: 3-byte segments `[(vy<<4)|vx, signed
rotRate, duration]`, a 10-bit angle with 1024 units to the turn, per-segment speed
nibbles applied alternately by frame parity in the octant scheme -- speed is
axis-aligned at the nibble value and grows toward ~1.41x on diagonals -- and the full
token set: FB turn-home, FC dive-to-Y, F7/FE transient swoops, F3 player-aimed hooks,
F0/EF stage gates, FA loop gates, F2 clone splits, F4 capture aim, and the rest.
`flightData.js` carries all 22 fly-in blocks, the 12 F0/F7 sub-paths, the three
attack-dive tables and the capture, carry-home, rogue and convoy paths, byte for byte.
Flights whose tokens read the live game -- the swaying formation slot, the player's
column, the continuous-bombing flag -- run as live flights stepped frame by frame
(`flight.js`); the rest still compile to tracks.

**The launcher** became the ROM's byte-stream caravan machine. `c_25A2` compiles the
stage's row into a flat stream -- 0x7E wave markers, `[pathByte, objectId]` pair
records, 0x7F end -- with transients injected from each triplet's first byte into
random slots, and `f_2916` walks it one byte per frame on the `frame & 7` beat under
the 12-slot in-flight cap. Wave membership comes from `db_attk_wav_IDs`: the bosses
arrive in wave 2, with butterflies around them, and some variants enter from the
bottom edges of the screen. Transients -- extra fly-through enemies in slots
0x38-0x3E, from stage 4's rows -- ride the wave's own entrance path, branch at F7 into
a player-bent swoop, never bomb, never join the grid, and despawn: from stage 4 the
waves are visibly bigger than the formation they leave behind, which no prior pass had
at all. Formation motion swapped its sinusoids for the triangle sway, the
coast-to-centre handoff and the `d_1E64` bitmap pulse.

**Capture and the trio** became the ROM's machines. The twelve-second attempt timer
and its dive chance died: every other boss launch is a capture mission, blocked while
a ship is held. The beam is eleven strips unfurling at `parms[6]` frames each --
faster every few stages, the one mechanism that speeds *up* with difficulty -- then a
fixed 64-frame grab window in which capture is a bare positional test, no drag, the
player in full control until caught. On stage 1 the grow-plus-grab outlasts the FC
token's ~255-frame hover, so the boss legitimately retreats while the cone is still
furling -- behaviour that looked like a bug until the timers explained it. Rescue is
the six-branch table in the section 1 row, the held ship dives as a genuine escort,
and the transform trio is `f_1A80`'s endgame set-piece: one resting bee, flashing,
splitting two clones mid-dive, the survivor flying home.

### What the data overturned

Porting real bytes falsified claims earlier passes had recorded as fact -- two of them
"closures" the fourth pass had been proud of. For the record:

- **"Stage 1 does not bomb" was wrong.** Stage 1 *is* dive-bombing-armed: its
  `parms[0]` indexes a non-zero `d_0909` row. What stage 1 disarms is **fly-in**
  bombing, through the caravan header mask -- a different table entirely. The fourth
  pass's fix had disabled the wrong thing for the right stage. Relatedly, the
  difficulty stage adjust is `while (s >= 0x1B) s -= 4`: the repeating endgame set is
  stages 23-26, not a clamp to the last row.
- **Capture was never stage-gated.** `FLAG_CAPTURE` did not exist in the ROM; the
  nibble read as a capture gate is the beam's animation speed. Capture is legal from
  stage 1, structurally, on every other boss launch.
- **The transform pull was never "every 6th Zako".** `TRANSFORM_EVERY_NTH_ZAKO` had no
  ROM counterpart; the real gate is once per stage, below ten enemies alive.
- **The challenge roster was authored fiction.** "One rank of enemy plus four Boss
  Galaga" contradicts `d_challg_stg_dat`: challenge stages fly the full 40-ID roster,
  bosses in wave 2, over shapes the combat stages never use (6-23; combat owns 0-5 --
  its variety comes from variants, gating and transients, not from more shapes).
- **Bit 6 was not "enter from the other side of the screen".** It selects the spawn
  variant's pair member *and* negates every rotation rate; a stage-1 pair spawns 32 px
  apart at top centre and the mirrored arcs do the rest. Bit 7 is a frame gate, not
  "immediate"; the triplet's first byte, previously ignored, is the transient loader.
- **The inter-wave pause is challenge-only.** The 2-tick timer wait behind the wave
  marker applies to challenge stages; combat waves chain the moment the sky is clear
  (`l_2953`, gg1-3.s:1682-1709). Even the dissection report over-generalised this; it
  now carries a dated correction (`docs/rom-research/stage-init.md`, section 2.4).
- **The rank ladders were never a monotone difficulty curve.** The real index tables
  replay row 0 -- the stage-1 entrance -- in mid-game (factory rank A meets it again
  at stage 10, with no fly-in bombing), and factory rank A never flies caravan row 5
  at all. Two rank mappings coexist: the rotation LUT `[1,2,3,0]` for difficulty, the
  raw rank for caravans, and the factory letter A is raw value 3.
- **The motion model was wrong in kind.** Heading deltas at 256 units per turn and a
  constant scalar speed gave way to the 10-bit angle, per-segment nibble speeds
  alternating by frame parity, and octant arithmetic; `c_0E5B` turned out to be the
  octant scheme's own inverse, not an atan2. Token bytes stall the interpreter for one
  frame, and FC's deliberate timer wrap is what produces the capture boss's long
  hover.
- **The starfield was never an LFSR**, the attract field was never drifting, and the
  formation's breathing was never a sinusoid -- it is a bitmap-driven accordion that
  moves rows vertically as well as columns horizontally, behind a triangle sway with
  a real handoff between the two.

Each overturned claim is now a test: the tables are pinned byte for byte, the machine
semantics case by case, in the 745-test suite this pass leaves green.
