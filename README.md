# Deadlock PvE: what changed

A fan-made PvE mode for Valve's Deadlock, by ZZ. The players defend the Archmother's base on the Blue lane for 30 minutes. The newest version is at the top.

## 0.3.2 to 0.3.7 (27 December 2026)

- **Counterspell's parry lasts 1.6 seconds** instead of 0.8. (0.3.2)
- **Glass Cannon works like Trophy Collector.** Each trooper or Giant you kill is a tenth of a stack, up to 8 stacks. You only lose them when you die, and then all of them. (0.3.3)
- **Cultist Sacrifice only works on Giants**, however much health they have. On anything else nothing happens, and the item is ready again. (0.3.4)
- **Headshot Booster and Headhunter work on minions.** (0.3.5)
- **A second version with friendly waves.** Four friendly troopers come every 30 seconds, and every 25 seconds from 20:00. The host switches it on with `dw_mvm_friends on`. (0.3.6)
- **The zipline reaches the last building that stands:** the Guardian, then the Walker, then only the base. (0.3.7)
- Fixed: when the server updated itself right after a match, it sent everybody back to their hideout. (0.3.7)

## 0.3.1 (27 December 2026)

- **The changelog is on the server's page**, below the line for joining. One link shows both.

## 0.3 (27 December 2026)

Everything from 0.2.1 to 0.2.19 in one version. The number at the end of a line says which version brought it.

### Enemies

- **Tougher bosses.** The Tank has 60,000 health (it was 11,000) and the Walker boss 150,000 (it was 12,000). They no longer get weaker the longer a match runs. Your hits count from far away now too. (0.2.4)
- **Bosses can't be stunned**, knocked down, put to sleep or slowed. (0.2.5)
- **Attack bosses together.** A boss no longer gets extra protection when three or more players are near it. (0.2.12)
- **The Hidden King buys items against you** at 10:00, 15:00, 20:00 and 25:00. He looks at your last five minutes: against spirit damage his units take 40% less of it, against bullets 50% less, and against healing their hits cut yours by 60%. From 20:00 he adds stronger items. The chat says what he bought. (0.2.6)
- **Armoured enemies.** From 15:00 your fire rate drops when you shoot a trooper, a Giant or a Sentry Buster. From 20:00 they deflect 50% of your bullets, from 25:00 70%. (0.2.2, 0.2.13)
- **Giants every 2 minutes**, the first at 2:00. Each group has double the health of the last one, from 1,800 up to 57,600 for each Giant, but never more than your team can destroy in a minute. (0.2.8)
- **Waves grow every minute:** 4 troopers at the start, 14 at 10:00, 24 at 20:00 and 33 at 29:00. (0.2.9)

### Heroes and items

- **Every ability works on minions.** Troopers, Giants and Sentry Busters are targets for all 176 abilities. Paradox changes places with them, Holliday's lasso drags them along, and Sinclair turns them into rabbits. (0.2.14)
- **Minions count as heroes** for the 14 abilities that had a smaller number for non-heroes. Lash's Flog heals 40% instead of 16%, and Abrams's Siphon Life 70% instead of 35%. (0.2.15)
- **No more REQUIRES TARGET HERO** when you aim at a minion. Each player needs `pak02_dir.vpk` for that: close Deadlock and put it into `Steam\steamapps\common\Deadlock\game\citadel\deadworks_mods`. You can play without it, but the text stays. (0.2.17)
- **All 12 item slots are open** from the start. (0.2.10)
- **One enhanced item at each choice.** It used to be three. (0.2.3)
- **Souls have a limit** for each player: 12,000 at 10:00, 24,000 at 20:00 and 35,000 at 25:00, spent souls included. (0.2.11)
- **Fewer permanent buffs.** Everybody gets one when a whole group of Giants is dead. It used to be four for each Giant. Golden Goose Egg can't be bought any more. (0.2.7)

### Match and server

- **The pause stops everything:** the clock, the waves, the bosses and all damage. (0.2.1)
- **One link to the server.** The host gives you a link that always shows the server's current address. The host's home IP stays hidden. (0.2.16, 0.2.19)
- **The server updates itself.** Versions like 0.3 install themselves when nobody is playing, or after the match. (0.2.18)

### Fixed

- The Walker boss stood still at its start while players were near it. (0.2.15)
- The Tank slid along at half its speed after the item choice at 10:00, and it walked on for up to 20 m in a pause. (0.2.15)

## 0.2 (26 December 2026)

- **Item choice** at 0:10, 10:00 and 20:00: enhanced items. (0.1.13)
- **The Broker** at 15:00 and 25:00: he corrupts one of your items at each visit. (0.1.14)
- **A 30-second start**, then everybody rides the zipline to the lane. (0.1.12)
- **Sentry Busters are zombies** with a ring of fire and an explosion. (0.1.8)
- **The Tank can be damaged**, and each of its shots can be seen. (0.1.7)
- **A wave every 5 seconds**, and troopers run to the fight twice as fast. (0.1.3, 0.1.4)
- **Souls:** the mode pays for every trooper and Giant itself. (0.1.9)
- **Permanent buffs** for Giants and bosses, and Trophy Collector loses its stacks only on death. (0.1.10, 0.1.11)
- No camps for the Hidden King, no healing orbs from troopers. (0.1.5, 0.1.6)
- Anybody can pause as often as they like. (0.1.2)
- Fixed: the game froze when a player died. (0.1.1)

## 0.1 (26 December 2026)

The first version: 30 minutes on the Blue lane, waves of troopers, Giants, the Tank and the Sentry Busters at 10:00, the Walker boss at 20:00.
