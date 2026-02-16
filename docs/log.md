# Creator History & Changelog

This document consolidates history logs, fixes, and creator journals from the original character files.

---

## Source: Readme.txt (Juri Han By Chuchoryu & PRIME SC)

**Date:** 2/26/2018  
**Contact:** kingtwan1313@gmail.com  
**Base:** Customized version of Capcom's Juri Han for MUGEN 1.0

---

## Movelist

### Controls

- **U** = up | **D** = down | **F** = forward | **B** = back | **s** = start  
- **LP** = light punch | **MP** = medium punch | **HP** = heavy punch | **P** = any punch | **2P** = two punches  
- **LK** = light kick | **MK** = medium kick | **HK** = heavy kick (KnockDown) | **K** = any kick | **2K** = two kicks  
- **(Air)** = Move must be performed in the air  
- **(EX)** = EX version, two punch/kick buttons  
- **(MAX)** = Two punch/kick for powered-up Super  

### Normals

| Move | Input |
|------|-------|
| Karen Geri | F (or B) + 2P or 2K (near opponent) |
| Sekku | F + MK |

### Specials

| Move | Input |
|------|-------|
| Fuhaijin (EX) | D, DF, F + K |
| Kasatushi (EX) | D, DB, B + P (Counter Move) |
| Senpusha (EX) | D, DB, B + K |
| Shikusen (EX) (Air) | D, DB, B + K |

### Supers

| Move | Input | Power |
|------|-------|-------|
| Toriga Kogeki | D, B, D, F + P | POWER >= 1000 |
| Max Toriga Kogeki | D, B, D, F + PP | POWER >= 2000 |
| Fuharenjin | D, DB, B, D, DB, B + K | POWER >= 2000 |
| Kaisen Dankairaku | D, DF, F, D, DF, F + KK | POWER >= 3000 |

### System

- Dash: F, F  
- Backward Dash: B, B  
- Low Jump: tap U  
- High Jump: tap D, U  
- Long Low Jump: tap D, tap U  
- Sidestep: LP + LK  
- Forward Roll: F + LP + LK  
- Backward Roll: B + LP + LK  
- Parry High: tap F  
- Parry Low: tap D  
- Air Parry: tap F (Air)  
- Power Charge: hold MP + MK  
- Zero Counter: B, DB, D, P / K (during standing or crouching guard)  
- Custom Combo: HP + HK (Air also)  
- Fall Recovery: 2P / 2K (while falling and allowed)  

---

## Gameplay Notes

- Fuhaijin projectile can be held and released later; EX version cannot hold.
- When EX Kasatushi starts, you can hold the direction (Back = go back, Up = go up, Fwd = go forward).
- Cancels are mostly similar to SSFIV: normals cancel into specials only.

### Custom Combo

- Removes cancellable attack restrictions and gives freedom to combo.
- Juggle limit is lifted.
- EX Special or Super can only be used from the point the character starts flashing faster and brighter; doing so ends Custom Combo.
- Short invulnerability window at the start.

---

## Fixes / Updates (Readme.txt)

- 98% of hitboxes remade to SSFIV AE  
- All frame data accurate from SSFIV AE  
- Realigned some sprites  
- Fixed size of Fuhaijin Helper  
- Fixed poweradd on HK Fuhaijin  
- Realigned hitsparks  
- EX Fuhaijin does knockdown  
- Resized hitsparks to match updated ones  
- Added HK animation for Senpusha so it doesn't share with MK version  
- Fixed Senpusha hits not connecting; MK, HK, EX versions do knockdown now  
- Recoded Shikusen to more resemble SSFIV AE  
- Added landing animations for all versions of Shikusen  
- Recoded Kasatushi; added direction change to EX version  
- Added new level 1 super  
- Fixed gethit hitboxes  
- Fixed recovery hitboxes  
- Made level 3 portrait  
- Fixed animations and timings for level 3  
- Fixed custom combo  
- Fixed grab so it works properly  
- Fixed pal positions  
- Updated Eng Voicepack  
- Added win quotes  
- Fuhaijin Kick can now block projectiles with proper timing like SSFIV  
- Added level 2 version of Toriga Kogeki  
- Re-added air guard  

---

## Source: JuriFixes.txt

### Fix List

- 98% of hitboxes remade to SSFIV AE  
- All frame data accurate from SSFIV AE  
- Realigned some sprites  
- Fixed size of Fuhaijin Helper  
- Fixed poweradd on HK Fuhaijin  
- Realigned hitsparks  
- EX Fuhaijin does knockdown  
- Resized hitsparks to match updated ones  
- Added HK animation for Senpusha so it doesn't share with MK version  
- Fixed Senpusha hits not connecting; MK, HK, EX versions do knockdown now  
- Recoded Shikusen to more resemble SSFIV AE  
- Added landing animations for all versions of Shikusen  
- Recoded Kasatushi; added direction change to EX version  
- Added new level 1 super  
- Fixed gethit hitboxes  
- Fixed recovery hitboxes  
- Made level 3 portrait  
- Fixed animations and timings for level 3  

---

## Combos

```
cr.lk, st cl.mp, any fuhaijin
f.mk, st.lp, cr.mk, senpusha
Fwd jump mp, any shikusen
Fwd jump mp, ex shikusen, ex senpusha
Fuhaijin hold, close mp, Fuhaijin Release, mp, (lk, mk or ex senpusha)
Fuhaijin hold, close mk(1st Hit), Fuhaijin Release, mp, (lk, mk or ex senpusha)
Fuhaijin hold, close mp, Fuhaijin Release, cr.mk, (lk, mk or ex senpusha)
Corner: Fuhaijin Store, close mp, Fuhaijin Release, cr.lk, Fuhaijin
Corner: Fuhaijin Store, Any normal, Fuhaijin Release, Any normal, Senpusha
Corner: Fuhaijin Store x2, Far s.hp, release 1, s.mp, release 2, s.mp, senpusha
Corner: Fuhaijin Store x2, Cr.HP, release 1, s.mp, release 2, s.mp, senpusha
```

---

## Special Thanks

- **Werewood** — FX  
- **FeloLlop** — Walking and crouching sprites  
- **Memo, Walrus, Solidus Snake, Taybear** — Playtesting  
- **Chucho and Rei** — Base to continue working on  
- **Jmorph** — Custom combo code  
- **Mistah Jorge, Odb718** — Help when requested  

---

## Disclaimer

- The Juri Han character is property of Capcom.  
- Capcom vs SNK is property of Capcom.  
- This MUGEN character is a non-profit fan work and cannot be used for commercial purposes.
