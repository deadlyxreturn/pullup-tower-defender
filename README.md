# PULL UP Tower Defender

A hood tower defense game for phones, built with **Phaser 4**. All art was made with ChatGPT.

**▶ Play it:** https://deadlyxreturn.github.io/pullup-tower-defender/

Works in any phone or desktop browser. Progress saves in the browser on that device.

---

## How the game plays

- Enemies walk or drive down the road toward your **HQ**. Don't let them reach it.
- Pick a turret card at the bottom (tap or drag), then drop it on a **hammer spot**.
- Tap a placed turret to **upgrade (UP)**, **sell**, or **fix** it.
- Tap **START** to send the first wave. Tap **NEXT** early to get a +$20 bonus.
- **AUTO** upgrades turrets for you. **2x** speeds the game up.

## Levels (blocks)

- About **1,000 blocks**. Blocks 1–6 are hand-made; every block after that is generated, with new roads, and the enemies get tougher as you go.
- **Six parts of the city**, in rotation:

| Blocks | Area | Look |
|---|---|---|
| 1–11 | Westside | Hood streets, graffiti, liquor store, pawn shop |
| 12–16 | Downtown | Bigger buildings |
| 17–21 | The Yards | Warehouses, shipping containers |
| 22–26 | Eastside | Houses, church, barbershop, taco truck |
| 27–31 | Little Italy | Cobblestone, restaurant, social club, cigar shop, bank |
| 32–36 | The Projects | Project towers, basketball court, bodega, chicken spot |

*(After that the six areas repeat, harder each time.)*

- **Stars:** 1–3 stars per win, depending on how much HQ health you keep.
- **Story dialogue** plays at the start of story blocks until you beat them (through block 36).

## Turrets

| Turret | Unlocks | What it does |
|---|---|---|
| Lookout (sniper) | Start | Very long range, big single hits |
| Watchtower | Start | Fast, cheap shooter |
| Barrier | Beat 2 blocks | Slows enemies, spike damage |
| Minigun | Beat 3 blocks | Fast fire, great against bikes, drones and shields |
| Lowrider | Beat 5 blocks | Splash damage |

**In a fight:** each turret goes to level 3, and its look changes each level (green → white → black/gold).
At level 3 you **pick a style**:

| Style | Unlocks | Effect |
|---|---|---|
| 🔥 Fire | Start | Sets enemies on fire |
| ❄️ Ice | 4 blocks | Slows, can freeze |
| ☠️ Poison | 8 blocks | Toxic damage that spreads when they die |
| ⚡ Shock | 12 blocks | Lightning jumps to 2 more enemies |

**Permanent upgrades (TURRETS tab):** 10 levels per turret.
- Levels 1–5 each unlock a different perk (more range, faster reload, headshots, ricochet, spin-up, shredder, napalm, stun pulse and more).
- Levels 6–10 are **ELITE**: +12% damage each.

Towers have **health**. Fire Starters, Wrench guys and Hitmen damage them. A tower that hits 0 is destroyed. Fix it with **FIX** or a **Repair Kit**.

## Crew (GANG tab → CREW)

Pick one hero to bring into every fight. In a level, tap the hero button, then a hammer spot. Heroes level up to 10 with cash.

| Hero | How to get | Gun | Ability |
|---|---|---|---|
| OG | Free after 3 blocks | Golden revolver | Nearby towers +20% damage. **FOCUS FIRE**: all towers shoot 2x faster |
| Ricky | 40 gems, after 8 blocks | Two pistols | **SPRAY**: 30-shot bullet storm |
| Keisha | 60 gems, after 14 blocks | SMG | Kills near her pay +50% cash. **PAYDAY**: instant cash |

**GANG → PERKS:** upgrade HQ health, starting cash and backup.

## Backup (drive-by)

The **BACKUP** button sends a lowrider. It pulls up behind the biggest group of enemies, stops, shoots for about 1.5 seconds, then peels off.
- Limited uses: you start with 3. Get more in the Shop (2 for 15 gems) or from chests.
- Its car upgrades with your Gang backup level.

## Power-ups (row above the turret cards)

| Power-up | Unlocks | Effect |
|---|---|---|
| Roadblock | 4 blocks | Every enemy stops for 3 seconds |
| Repair Kit | 6 blocks | Fixes every tower |
| Airstrike | 7 blocks | Missiles hit the 6 enemies furthest along |
| HQ Shield | 9 blocks | HQ takes no damage for 12 seconds |
| Cash Drop | 11 blocks | Instant cash for this fight |

## Enemies

**Hood crew:** Runner, Bat guy, Pit bull, Shotgun, Thug, BMX, Motorbike, Car.
**Specials:**

| Enemy | Shows up | Special |
|---|---|---|
| Skater | 5 | Fast, dodges 1 in 3 shots |
| Medic | 6 | Heals nearby enemies |
| Fire Starter | 7 | Throws flaming bottles that burn towers |
| Riot Shield | 8 | Shield soaks bullets |
| Go-kart | 9 | Fast vehicle |
| Hype Man | 10 | Speeds up nearby enemies |
| Drone | 11 | Flies, ignores slows |
| Party Bus | 12 | Splits into 4 when destroyed |
| Wrench | 13 | Smashes towers next to the road |
| Tagger | 14 | Smoke jams a tower |
| Ghost | 16 | Goes invisible |
| Bruiser | 18 | Huge, gets mad and faster when hurt |
| Getaway Car | 24 | Fast armored sedan |
| Enforcer | 26 | Charges in bursts |
| Hitman | 27 | Snipes towers from far away |
| Consigliere | 28 | Bribes a tower so it stops shooting ("PAID OFF") |
| Bodyguard | 29 | Big riot shield |

**Bosses:** Big guy, Van, Tow truck, Big Duke (block 21+), Ice cream truck, Mob Limo (block 29+, drops hitmen).
Bosses talk when they roll in. From block 15 on they come back once with a **2nd life**.

## Story cast

- **Your crew:** OG, Ricky, Keisha.
- **Rivals:** Lil Purp, Savage (Westside), Tony (Downtown and Little Italy), Marco (The Yards), Big Duke (Eastside).

## Rewards and extras

- **Chests after every win:** a wooden, steel or gold chest, by stars. Tap to open: cash, gems, power-ups, sometimes energy or backup.
- **Daily Jobs** (clipboard on Home): 3 new jobs every day that pay gems.
- **Kill streaks:** TRIPLE, RAMPAGE, UNSTOPPABLE and MENACE, each with bonus cash.
- **Cash bags** drop next to the road during waves. Tap them fast.
- **Energy:** each block costs 5. Energy refills over time and can stack past 30 with packs, daily drops and wins.
- **Shop:** power-up packs, Power Crate, Backup, energy, cash, daily drop. *(Prototype: no real money.)*
- **MENU (Home):** Replay Story, Reset Game. The pause menu also has Replay Story.

---

## Files

```
index.html            ← the whole game (code + screens)
assets/               ← UI art (buttons, panels, icons, home screen)
assets/sprites/       ← game art
.nojekyll             ← tells GitHub Pages to serve files as-is
```

**Sprite name prefixes in `assets/sprites/`:**

| Prefix | What |
|---|---|
| `t_` | Turrets (`t_sniper2`/`t_sniper3` etc. = upgrade looks) |
| `v_` | Vehicles (enemy cars, and your lowriders `v_green`, `v_car2`, `v_car3`) |
| `e_` | Walking enemies |
| `p_` | Story portraits (`p_og`, `p_savage`…) and map props (`p_hq`, `p_lamp`…) |
| `hr_` / `hb_` | Hero sprites / hero badges |
| `el_` | Element style icons, bullets (`el_b…`) and hits (`el_x…`) |
| `pu_` | Power-up icons |
| `r_` | Rewards (chests, clipboard, trophy, gems) |
| `b_` `g_` `h_` `z_` `m_` `j_` | Buildings (Westside, hood, houses, Yards/Eastside, Little Italy, Projects) |
| `q_` `n_` `d_` | Street props, neighborhood props, road decals and graffiti |
| `x_` | Effects (fire bottle, flames) |

## How to update

1. Edit `index.html` or add art to `assets/sprites/`.
2. Commit and push to `main`.
3. GitHub Pages updates the play link in 1–2 minutes. Refresh the page; if you still see the old version, do a hard refresh.

To test on your computer, run a local web server in this folder (for example `python -m http.server`) and open `http://localhost:8000`. Opening the file directly won't load the art.

## Change log

See [CHANGELOG.md](CHANGELOG.md).
