# Weapons and damage: PC original, C64 and this rebuild

Assessment of 2026-11-20. It is based on the code (our asm in `src\dos\`, the host models
`tools\mission_decisions.py` and `tools\mission_damage.py`, the PC disassembly
`analysis\gameplay-full-disassembly.txt`) and on a C64 disassembly (listings in
`build\scratch\c64combat\*.asm`, made with `build\scratch\c64dis\dis.py`; load bases DE `$E000`, DX `$81C2`,
MA `$3A00`, P `$8000`, DI `$0800`). Nothing here comes from playing the game.

How to read the tables:

- "= PC" means the same as the PC original.
- **?** means the C64 code was found but the meaning of a value is inferred.
- Addresses: `[xxxxh]` are PC DS words, `CS:xxxx` is PC code, `$xxxx` is C64.

## 1. Your weapons

| Mechanic | How it works | PC original | C64 | Ours |
| --- | --- | --- | --- | --- |
| Weapon types | Four types: Missiles, Blasters, Cannons, Thermos (kinds 0-3). Each is a ship system (parts 4-7) that can be damaged. | 4 types | = PC | = PC |
| "Sug" weapon | Each enemy gets one weapon type (1-4) when it spawns (`[07DAh+obj]`); the scan list shows it as "Sug". Shots of that type use 4 × the officer's hit value. | ×4, not capped. Because the hit check was reversed (below), the Sug weapon actually hit *less* often | ×4, capped at 255 (DE `$E72C..E753`) | ×4, works as intended. A value of 64 or more always hits |
| Officer hit values | From the weapons officer's file: hit values per type at byte 36 (normal) and 44 (overload); delays at 52/60. Examples (normal, missile/blaster/cannon/thermo): Boris 35/13/40/35, Q6-D 23/40/23/23, Yeela 50/35/26/50, Al Zott 20/40/50/40, Skulard 50/26/50/26, Grolo 40/26/26/20. | `[8B30h]` normal, `[8B38h]` overload | Same values (P `$8000`, copied by MA `$8172`) | = PC |
| Fire orders | Weapons bar: Status, Display, ?, Cancel, Rank, Fire. Fire takes a weapon type and a target. At most 8 orders; up to 5 are assigned per pass. No ammo and no reload: only a delay between shots. | = | 5 weapon stations with a shot counter each (DE `$E0AC..E17B`) | = PC; order lists stay open when you take a hit |
| Order readiness | Only "in-range" orders fire. The others show broken (system offline), no power, need lock (Track Lock / scan lock-on missing), or out-range (target not in the window). | = | Similar (target must be flagged as fireable) | = PC |
| Auto-fire | With an officer on duty and no orders left, the officer fires on their own at a target that is locked, visible and has fired at you. The weapon type rotates; 2-8 shots per burst and the delay come from the officer. | = | Not checked | = PC. Without a weapons officer the Fire queue now empties and stops (the original kept retrying) |
| Weapons overload `[4CF2h]` | Too many ships in play (> `[8B52h]`) or too many queued orders (> `[8B54h]`) put the officer into overload for `[8B50h]` ticks. The overload hit values and delays apply. | = | Also a timed state (`$60`, timer `$0777`); the trigger reads other values (?) | = PC |
| Shot slots | 2 of your shots can be in flight. After firing, the slot waits the officer's delay for that type and the other slot gets at least 1 tick. | 2 | 2 (the cooldown index uses the weapon kind, possibly a C64 bug ?) | 2 |
| Fire sound | One sound per weapon type (`[2F70h+kind]` = 1Ah/1Ch/1Eh/20h). | Yes | Yes (SFX 4-7) | Yes |
| Guidance | A shot steers towards its target every frame. | = | Same shape (DE `$E410`) | = |
| Distance check | A shot is only tested when it is close in depth to its target (high byte of target Z minus shot Z). | **Bug:** CS:626B used `[DI+4D74h]`, a value at the target's slot, so the check was meaningless for most targets | Gap 0-3 (DE `$E720`) | Uses the shot's own Z; gap 0-4 |
| Both slots tested | Whether both shots in flight can hit. | **Bug:** only slot offset 2 was tested (CS:6242/6256 `sub si,2 / jnz`); a second shot could never hit | Both | Both, plus a guard so two shots cannot kill the same ship twice |
| Hit roll | A random 0-255 is compared with the hit value. | **Reversed:** skips when value ≥ roll (CS:62A7 `jnl`), so a *low* value hits more. Grolo with missiles: 84 %, and 37 % with Sug | Hits when value ≥ roll (DE `$E755`). Reuses one random number per frame, so both shots see the same roll | Hits when value ≥ roll, chance (value+1)/256, with a fresh roll per check. Grolo: 16 %, and 63 % with Sug |
| Wound or kill | Enemy ships have no shields or hit points. A status word per ship (`[073Eh]`, starts at 8): if bit 0 is set, the landed shot kills. Otherwise 1-7 is OR-ed in: bit 0 = next landed shot kills, bit 1 = cannot fire, bit 2 = no course changes. About 3 landed shots per kill on average, at least 2. A wounding shot is not used up and can land again. | Fresh random draw for the bits | Reuses the hit roll's low bits; ORs into the whole byte | = PC |
| Kill counting | Shots and kills per type and class (capped at 99) for the Weapons Firing Summary, and the per-type kill count used for the score. | = | = (if its 5-slot kill queue is full, the ship disappears uncounted) | = PC |
| Sound on a landed shot | | Silent; only a kill sounds (22h, seq 17) | One sound for every landed shot (SFX 8), no separate kill sound | New "thump" on a wound (speaker id 18, Tandy effect 20), the original sound on a kill |

## 2. Enemy weapons

| Mechanic | How it works | PC original | C64 | Ours |
| --- | --- | --- | --- | --- |
| Attack decision | Every 4-19 ticks each enemy decides. Types 6-7 always attack, types 1-5 on a 50 % coin flip, types 8-9 only once provoked. After it has fired, or you have fired at it, it fires every 1-4 ticks. A ship with status bit 1 cannot fire. | = | Same rule (DE `$E242..E2DF`) | = PC |
| Enemy shots | 2 enemy shots in flight. The lane the shot comes from decides which side of your ship it strikes (lane 0 Port, 1 Fore, 2 Star, 3 Aft). | Aim point random in a fixed range | Aim point depends on the enemy's side of the screen; lane from its X position | = PC |
| Evasion | Navigation's Evade (`[0B64h]`=1; needs both retros working) gives a dodge roll against the navigation officer's value `[0B208h]`: Nik 75, Tegra 58, Bronx 50, Yenx 50, KLG 20 (of 256). | **Bug:** under evasion a hit when roll ≥ dodge, and the accuracy roll was skipped, so evading made hits *more* likely: (256 − dodge)/256 | Dodge first, then accuracy (DE `$E806`); both from one random word | Dodge first, then accuracy; 2 draws. P(hit) = (1 − dodge/256) × accuracy/256 |
| Enemy accuracy `[622Fh]` | Per course, out of 256. | 40 / 40 / 72 / 128 (Renlozen, Kozzar-7, Zipo-Aga, Splyteux) | **24** / 40 / 72 / 128; Markus-3 32 | = PC; Markus-3 32 |
| Effect of a hit | A damage request for the struck side, the enemy-hit sound, a screen flash. | Sound 18h (seq 12) plus a bright white background for 5 view frames (CS:677A, CS:5BED `INT 10h AH=0Bh`, reset at CS:6E3A) | Sound (SFX 3) plus flash (`$5837 = $0F`) | Sound; the flash was **missing** until 2026-11-20 (see findings) |
| Damage queue full | 5 waiting requests. | Overwrites the 5th | Infinite loop (`$E827`); probably unreachable | = PC |

## 3. Damage to your ship

| Mechanic | How it works | PC original | C64 | Ours |
| --- | --- | --- | --- | --- |
| Damage queue | Waiting hits are handled on the damage pass (slow slice 0). | **Bug:** the queue index and the part number shared one word (`[BP+8]`), so usually only one damaging hit per pass; the rest waited | All 5 (DX `$B5C3`) | All 5 |
| Shields | If the struck side's shield is powered and not offline, the Shield Battery `[0F8Ch]` loses one of 4 course values (`[6231h]`, 3-21). If that empties it, the hit goes through. Otherwise it still goes through with a course chance: `[624Eh]` (shield ok) or `[6250h]` (damaged), 25-125 of 256. An unpowered or offline shield lets the hit through. | Battery starts at 50; recharges +1 every 3 s (power task; timer `[0F96h]` refill 2) while "Charge Shield Batt" is powered, up to 100 | Same values. Capped at 99, recharges steadily while its switch is on. Reuses the random number; "exactly 0 left" still rolls the shield chance | = PC |
| Which part is hit | One roll over the table `[129Ch]`. The struck side's own shield 43/256 (16.8 %); weapons, engines, scanner, Track Lock, reactors, droids, retros, cargo parts and life support about 10-11/256 each; N Life Sup 5/256; cargo hit, special 27 and special 28 1/256 each. | = | Same odds. The parts are reordered (Shield Batt moved to the end); Cravenlator about 7/256 instead of about 11/256 | = PC |
| Part condition | ok (2) → damaged (1) → offline (0). Each hit adds repair work; above 99 the part is destroyed for good (`[0EF0h]`). A hit on a destroyed part is wasted. | = | Same three stages. Work is counted in decimal digits that drop up to 9 points at each tens rollover, so parts last a bit longer | = PC |
| Repair work per hit | From the repair officer's file (normal / busy). Anxy: shields 5/8, weapons 11/17, engines 20/26, scanner 10/14, Track Lock 5/8. | = | Similar table; which column is used differs (?) | = PC |
| Repair | 7 repair droids, 26 job slots. Progress per tick depends on the number of droids on a job (Anxy 32/36/40/48/42 for 1-5); 256 progress removes one work unit. When the work reaches 0 the part is ok again. The officer self-starts jobs after a delay; too many jobs put them in overload (busy table). | = | Same structure (DX `$A02F..A140`) | = PC; job lists stay open on hits, blink phase fixed |
| Droid damage | A hit on Robodroid 2, 5 or 7 disables repair droid 1, 4 or 6 until it is repaired, or for good if destroyed. | = | = | = |
| Cargo hit | 1/256: Cargo % `[03B4h]` loses one of 4 course values (`[6239h]`, 1-8). | = | = (DX `$B664`) | = |
| Cargo parts | Cargo Envir (21) / Cargo Stab (22): while offline, −1 Cargo % on every fourth damage pass; destroyed, −1 on every pass. | = | Not checked | = |
| Specials 27/28 | 2/256, only when `[0B7Ah]` > `[6241h]` (late in the course). 27 takes out an officer picked by the struck side (Fore → scanning, Port → weapons, Star → engineering, Aft → repair); 28 (50 %) one picked by side number (Fore → weapons, Port → scanning, Star → navigation, Aft → engineering). | = | Same gate | = PC |
| Officer loss | Also when life support stays offline long enough (E Life Sup: engineering officer; N Life Sup: navigation officer). The department falls back to weak defaults (e.g. weapons hit values 32, delay 7) and the loss costs score. | = | Not traced | = PC |
| All systems down | Parts 0-9 all offline or unpowered and speed 0: alarm, firing blocked, cargo drains. | = | Not checked | = PC |
| Mission failure | Cargo % exactly 0, or more than 60 past the course time limit. | = | Not checked | = PC |
| Score | Kills of types 1-7 × class points, plus cargo and a time bonus on arrival, minus lost officers and damaged/destroyed parts. Types 8 and 9 score nothing. | = | Kills only add to the tally; the score otherwise only drops through penalties | = PC |

### Per-course combat values (mission record)

| Course | Accuracy `[622Fh]` (of 256) | Shield drain `[6231h]` | Cargo loss `[6239h]` | Shield pass-through ok/damaged `[624Eh]/[6250h]` | Specials after `[6241h]` |
| --- | --- | --- | --- | --- | --- |
| Renlozen | 40 (C64: 24) | 5/3/10/8 | 1/2/1/1 | 25/30 | 50 (never) |
| Kozzar-7 | 40 | 12/10/11/14 | 1/2/3/4 | 40/60 | 45 |
| Zipo-Aga | 72 | 15/10/13/17 | 3/2/4/1 | 50/75 | 42 |
| Splyteux | 128 | 18/12/16/21 | 1/4/3/2 | 100/125 | 20 |
| Markus-3 (C64 course) | 32 | 5/6/7/8 | 5/4/8/7 | 50/75 | 40 |

## 4. Findings

1. **Our build differs from the PC original in combat in these places**:
   - Six fixes of PC port bugs, mostly following the C64: the reversed hit roll, evasion helping the enemy,
     one shot slot tested, the depth check, the damage queue, and the double-kill guard.
   - The new wounding-hit thump.

   The fixes change the random-number sequence, so later random events differ from the original.
2. **The enemy-hit screen flash was missing.** `mission_incoming_collision` recorded the flash request
   (`[6514h]`) and set `[3B02h]`=5 for the differential harness, but nothing changed the screen and nothing counted
   `[3B02h]` down. This was not a deliberate change. Restored on 2026-11-20.
3. **The thump is very short on the PC speaker.** The code path works on paper (every first landed shot on a
   ship calls it). The speaker data, however, is 5 single-tick notes (8 ms each) at 33-131 Hz with a gap: about
   67 ms of faint clicks. An 8 ms note is shorter than one cycle of its own frequency. Next to the 0.6 s kill buzz
   it is easy to miss. The Tandy/PCjr version is 80 ms of noise. It was picked from an unfiltered WAV preview.
   An INT/speaker probe (`tools.verify_hit_probe`, 2026-11-20) shows it does start on a wound when the speaker is
   idle (6 of 6 per machine). Because it is non-preemptive, it is dropped while another sequence plays: the 19.6 s
   start theme, or the 0.6 s enemy-hit and kill sounds.
   **Fixed on 2026-11-24:** the speaker notes are now 110-330 Hz over 100 ms, and the Tandy/PCjr version is louder (120 ms).
4. **The C64 still differs from ours** in small ways. None of these look worth copying:
   - one random number reused for several checks;
   - a distance check one unit narrower;
   - Renlozen accuracy 24;
   - shields capped at 99 with steady recharge;
   - decimal damage digits;
   - no separate kill sound.
5. **Website corrections (2026-11-20).** `tools\site_ship.py` and `tools\site_enemies.py` were corrected:
   - a hit on a destroyed part is wasted;
   - `[03B4h]` is Cargo %, not hull;
   - types 8 and 9 give no points;
   - the cargo parts drain Cargo %;
   - the accuracy figure is for a ship that is not evading.

## 5. Open questions

- The length of a slow-slice "tick" in seconds (about 1 s, not measured).
- What the specials 27/28 do when they fall through as part 27/28 (out of range of the 26 parts).
- Whether the repair work table choice (`[0D1Eh+struck side]`) was meant to use the damaged part's own power
  switch.
- C64: the starting shield value (`$3A39`), what `$64` (evade), `$62` and `$3A0B` hold at run time, and the
  overload trigger (`$1A`, `$52`).
