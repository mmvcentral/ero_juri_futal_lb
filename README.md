# FutaLB Juri (ero_juri_futal_lb)

## Introduction

**Character Name:** Juri Han (Display: FutaLB Juri)  
**Original Source:** Capcom's Juri Han from Street Fighter IV  
**Base MUGEN Authors:** Chuchoryu & PRIME SC (Chucho & Prime)  
**Futa Edit By:** mugenfutacharsmaker  
**Contact:** kingtwan1313@gmail.com  
**Version Date:** 06/06/2014  
**MUGEN Version:** 1.1  

### Character Storyline

Juri Han is a Korean Taekwondo fighter and S.I.N. agent introduced in Street Fighter IV. She is driven by revenge against M. Bison (Vega), who destroyed her family and left her with an artificial Feng Shui Engine in her left eye. She fights with a sadistic, playful style, using Taekwondo kicks and the Feng Shui Engine to store and release energy. This MUGEN character is a customized fan work based on Capcom's original design, with additional Futa (futanari) edit content by mugenfutacharsmaker.

---

## System Architecture

### Fight Mode Overview

The character supports two primary modes:

1. **Standard Fight Mode** — Normal Street Fighter–style combat using the base Juri Han moveset.
2. **Futa Mode** — Additional adult-oriented states (Futinea.cns, Victinea.cns) with grab mechanics, minigames, and victim/target interactions.

### CNS File Structure

| File | Purpose |
|------|---------|
| `System.cns` | Core system states, hit reactions, guard, dizzy, KO, recovery |
| `Normal.cns` | Standing, crouching, jumping normals (states 0–699) |
| `Specials.cns` | Special moves: Fuhaijin, Kasatushi, Senpusha, Shikusen (1000–1399) |
| `Supers.cns` | Super moves: Toriga Kogeki, Fuharenjin, Kaisen Dankairaku (3000–3699) |
| `Helpers.cns` | Helper/projectile logic |
| `custom.cns` | Custom combo system |
| `Futinea.cns` | Futa grab, taunt, minigame states (50001–75009) |
| `Victinea.cns` | Victim/target states, minigame helpers (50005, 50150, 50250) |

### State Number Ranges

| Range | Category |
|-------|----------|
| 0–699 | Normal attacks, idle, walk, crouch, jump |
| 1000–1399 | Special moves (Fuhaijin, Kasatushi, Senpusha, Shikusen) |
| 3000–3699 | Super moves (Toriga Kogeki, Fuharenjin, Kaisen Dankairaku) |
| 50001–75009 | Futa grab, taunt, minigame, victim states |

### Skills & State Mapping

#### Specials (Specials.cns)

| Skill | StateDef | Description |
|-------|----------|-------------|
| **Fuhaijin** (LK/MK/HK/EX) | 1000, 1001, 1013, 1002–1005 | Store/release energy projectile; EX cannot hold |
| **Kasatushi** | 1100, 1210 | Counter move; EX allows direction change (back/up/forward) |
| **Senpusha** | 1200, 1400 | Ground slide; MK/HK/EX knockdown |
| **Shikusen** | 1500 | Air dive kick; landing animations per version |

#### Supers (Supers.cns)

| Skill | StateDef | Power | Description |
|-------|----------|-------|-------------|
| **Toriga Kogeki** | 3000, 3050 | 1000 | Level 1 super |
| **Max Toriga Kogeki** | 3100 | 2000 | Level 2 super |
| **Fuharenjin** | 3000 | 2000 | Multi-hit super |
| **Kaisen Dankairaku** | 4100, 3200, 3400 | 3000 | Level 3 ultra |

#### Futa States (Futinea.cns)

| State | Description |
|-------|-------------|
| 50100 | Futa Normal Grab |
| 50001 | Futa Normal Taunt (post-grab) |
| 50002 | Grab success transition |
| 50005 | Victim lost (ground) |
| 50250 | Helper Minigame |
| 75008–75009 | Demon Futas compatibility (grab helpers) |

### Animation & Counterparty Mapping

| Animation ID | Description | Related States |
|--------------|-------------|----------------|
| 25100 | Normal Grab | 25100 |
| 25200–25202 | Violent Grab (pre/success/fail) | 25200, 25201, 25202 |
| 55125 | Super Hit (large gauge) | Supers |
| 70000–80000 | Missionary N (idle/variant/1/2) | Futa states |
| 1000–1013 | Fuhaijin animations | 1000–1005 |
| 1200–1500 | Kasatushi, Senpusha, Shikusen | 1100–1500 |
| 3000–4100 | Super animations | 3000–4100 |

### Variable Usage (Futinea)

| Variable | Purpose |
|----------|---------|
| fvar(27) | Speeds 1/2/3/4/5/Cum |
| fvar(26) | Pose Changer |
| fvar(24) | Minigame directional selector, cooldown, transparency |
| fvar(23) | Minigame correct/wrong, cum munition |
| fvar(29) | Cum bar load |
| fvar(28) | Failed times |
| fvar(31) | Cum resizer randomness |

---

## Documentation Index

| Document | Description |
|----------|-------------|
| [docs/log.md](docs/log.md) | Creator history, fixes, combos, changelog |
| [docs/TRANSLATION.md](docs/TRANSLATION.md) | Japanese and non-English text translations |

---

## License

**Creative Circle License (Edition from Original Author)**

This character is a non-profit fan work. Juri Han and related properties are © Capcom. This MUGEN character cannot be used for commercial purposes.

- **Base character:** Chuchoryu & PRIME SC  
- **Futa edit:** mugenfutacharsmaker  
- **Special thanks:** Werewood (FX), FeloLlop (sprites), Memo, Walrus, Solidus Snake, Taybear (playtesting), Chucho and Rei, Jmorph (custom combo), Mistah Jorge, Odb718
