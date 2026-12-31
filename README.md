# Deadlock PvE: what changed

A fan-made PvE mode for Valve's Deadlock, by ZZ. The players defend the Archmother's base on the Blue lane for 30 minutes. The newest version is at the top.

## 0.7.3 (1 January 2027)

The shop works after a pause, and also while others still choose.

- **"No Nearby Shop" at every shop is repaired.** It came when a player changed his hero while the game was paused, for example while somebody else still chose an item. Deadlock gives a changed hero a new body, and in a pause it does not finish it. The hero ran and shot as always, but no shop and no base noticed him any more, so he could buy nothing until he died once. Now the mode builds that body again as soon as the game goes on. Items, souls, health and place stay.
- **You can buy while the game is paused for the item choice or the Broker: with a right-click.** Until now one player who did not choose kept everybody else from buying, for up to 90 seconds at the item choice and 60 seconds at the Broker. The game is really paused in that time, and Deadlock refuses every purchase in a pause without a message. Now a right-click on an item in the shop buys it at once, for the usual price and with the usual rules: at a shop, in the base, or while you are dead. The chat tells you so when you are done with your choice and when you open the shop.
- The left-click still does nothing in a pause, because Deadlock on your PC stops it before the server hears of it. After the pause it works as always.
- While you still choose without the window, a right-click is your choice, as before. It buys from the moment your choice is set.
- An item that needs one of your abilities, like Mystic Expansion, cannot be bought in a pause. It stays in your quick-buy bar. A whole build that you put into the bar at once is not bought either. After a change of hero in the pause you can shop again when the game goes on.
- **The Broker does not wait for a player who owns nothing he can corrupt.** Until now that player had to click LEAVE, or everybody waited for a minute.
- **The fire-rate slow no longer switches itself off.** From 15:00 shooting an enemy slows your gun. When it met a hero in the moment he died, it was off for everybody until the next match.
- The server's log says what the shop looks like for a player who opens it, and why a purchase did nothing.

## 0.7.2 (31 December 2026)

Help for one or two players, a souls fix, and new numbers for the Sentry Buster, Vindicta and Shiv.

- **A death costs at most 10 seconds in a team of one or two.** Until now it was up to 30 seconds late in a match, not 20: the game adds 10 seconds to a death that no enemy hero had a part in, and in this mode that is every death. For one or two players those 10 seconds are gone as well. With three or more players a death costs what it did before. The team is counted while you play: when a third player joins, the longer time counts from then on, and when one leaves, the short one again.
- **Alone, your Guardian and your Walker have 1.5 times their health**: the Guardian 24,750 instead of 16,500 and the Walker 27,000 instead of 18,000. When a second player joins, they go back to their usual health and keep the share of it that they had.
- **Alone, troopers and Giants do half their damage**, to you and to your buildings. The Tank, the Walker boss and Sentry Busters are unchanged.
- **Changing your hero gives no souls any more.** With every `mvm_hero` the game paid the 600 souls of the start again: 1,200 after one change, 1,800 after two. Now they are paid once, and the new hero has the souls the old one had. It is the fix that Eternus Bots uses.
- **A Sentry Buster waits one second before it blows up, and its blast reaches twice as far.** It runs to its player, stops, grows and flashes red for one second with a warning sound, and then blows up where it stands. The blast reaches 39.6 m instead of 19.8 m, for players and for the troopers of both sides. Until now it blew up at once.
- **Vindicta's Assassinate gives no bonus souls for minions any more, and its stacks stop at 100.** Until now it gave 250 souls for every minion it killed, and the stacks had no limit. A shot that kills still gives one stack.
- **Shiv's Slice and Dice is weaker.** With its last upgrade every enemy the dash hits takes 0.5 seconds off the cooldown. Until now it was 2 seconds each, so a dash through 5 minions gave the whole cooldown back. Now it takes 20. It does half its damage. And it lowers the spirit resist by 2%, where it was 6%, and 10% with the last upgrade.
- The texts of Assassinate and Slice and Dice in the game still show the old numbers. They come from the files on each player's PC.
- When the team is small the chat says which of these rules count, and `mvm_status` shows them.
- New numbers for `mvm_set`: `respawn` (20), `respawn_small` (10), `respawn_extra` (10), `respawn_extra_small` (0), `small_team` (2), `solo_buildings` (1.5), `solo_minion_damage` (0.5) and `start_souls_again` (0; 1 is as until 0.7.1).

## 0.7.1 (31 December 2026)

Fixes after the match with 0.7.

- **One choice enhances one item.** Until now a chosen item was enhanced together with every item built from it: with Spirit Lifesteal chosen, Infuser and Leech were both enhanced. Now a choice is on one item you own: the chosen item itself, or the first item you build from it. Buy Infuser first and Infuser is enhanced; a Leech you buy later stays normal, and the chat says why. When you sell the enhanced item, the choice moves to the other one. To enhance both, choose the second item itself at the next item choice.
- **Without the window you can choose an item you already own.** The shop's quick-buy bar does not take an item you own, so the chat now lists the items you own with numbers. Type an item's number to choose it, the same number again to take it back, and 0 to set your choice at once. For an item you do not own yet, the right-click in the shop works as before. With one choice, the item you right-clicked last is the choice.
- **A Hide button in the item-choice window**, at the top right, next to the counter. It closes the window for you, and you choose with the right-click in the shop or with a number in chat. What you chose in the window so far stays. Type `menu` in chat to get the window back.
- **The Walker boss can be stunned.** It no longer carries Unstoppable and no longer refuses stuns. While it is stunned it does not walk, attack or hurt a building. The Tank stays Unstoppable.
- **The Walker boss does 1.5 times less damage**, to players and to buildings. Under its beam a building now lasts 45 seconds instead of 30, and each phase of the Archmother's Patron 90 seconds instead of 60.
- **The Walker boss fights the players in its ring first.** While it sees a living player inside its range ring (24 m), it stands still, attacks only players and leaves the building alone. With nobody in the ring it walks on to the next building and attacks only that. A player who steps behind a corner still holds it for 3 seconds.
- **The Patron's second phase has to be fought.** When the Walker boss's beam used up the first phase of the Archmother's Patron, the match was lost in that moment, without the second phase. The game does not let the first phase die: it holds the Patron at 1 health and lets it fall into its second phase. The beam went past that and killed the Patron outright. Now the beam leaves the first phase at 1 health, the Patron falls for about 14 seconds and comes back with its 12,000 health, and the match is lost only when that second phase is gone. The beam needs its full time for the second phase too. The chat says when the first phase is over and when the second begins, and `mvm_status` shows the phase.
- A boss's sight is no longer blocked by the map's invisible boxes around some buildings.
- New numbers for `mvm_set`: `walker_damage` (0.667), `walker_ring` (24 metres; 0 is the behaviour until 0.7) and `walker_stuns` (1; 0 is as until 0.7).

## 0.7: The Scaling Update (30 December 2026)

ZZ's answers after the match of 29 December. Spirit resist, the healers' regen and minion health stay as they were.

- **Bullets do more against what the enemies wear.** After all of their items, 75% of a bullet is left from 10:00, 50% from 20:00 and 25% from 25:00, the same on an enemy above and below half health. Before, it was 50%, 25% and 10%, and half of that below half health. In numbers: Bullet Resilience takes 25% (before: 50%, and 75% below half health), Plated Armor deflects a third of the bullets from 20:00 and 52% from 25:00 (before: 50% and 70%), and Lil Helpers still take 30% from 25:00. Metal Skin is unchanged, and Armor Piercer still goes through it, through Bullet Resilience and through Plated Armor.
- **The fire-rate slow is 20%.** From 15:00, shooting an enemy slows your fire rate by 20% instead of 50%. Measured with a bot: the time between two shots gets 20% longer, which is 17% fewer shots. With the 50% it was 52% longer, a third fewer shots.
- **From 20:00, at most 50 enemy troopers are alive, and the next 25 come when 25 are left.** No clock sends the waves after 20:00 any more, and there are no double waves after 20:00. Until now a wave came every 30 seconds, and up to 150 troopers could be alive. Troopers that are still alive at 20:00 count too: nothing comes until 25 are left. Before 20:00 nothing changes.
- **After 20:00 the waves' souls follow the clock, not the number of waves.** A wave brings the souls of the seconds since the wave before it: 950 for each player near it after 20 seconds, 475 after 10. Kill fast and more waves come that are worth less each; kill slowly and fewer come that are worth more. In a minute it is the same. A wave that comes later than 100 seconds after the last one brings the souls of 100 seconds.
- **Minion damage grows every minute**, with no jumps: x1.5 at 5:00, x2 at 10:00, x2.6 at 20:00 and x3.1 in the last minute. Before, it was x1 until 10:00, x2 from 10:00 and x3.2 from 20:00. Giants are unchanged.
- **Of every seven troopers of a wave, two are healing troopers, three gun troopers and two melee troopers.** Healing troopers do spirit damage, melee troopers melee damage and gun troopers gun damage, as since 0.4; what changes is how many there are. The 25 troopers that come after 20:00 are 7 healing, 11 gun and 7 melee troopers. Before, a wave at 20:00 had 2, 16 and 7, and there were no melee troopers at all before 5:00.
- **The regen stays what it was.** Two healing troopers of each wave heal, 5% of a minion's health a second until 10:00 and 20% after it. The other healing troopers only shoot. `dw_mvm_set heal_all 1` lets every healing trooper heal.
- **Souls: 50,000 at 25:00 for each player, with 1 to 6 players.** Every player near a kill gets 38% of what it is worth, however many players there are. Before, as in the game: 100% alone, 54% with two players near, 36% with three, 25% with four or more. The 38% comes from the match of 29 December, in which five players killed about nine tenths of what came: it gives about 17,000 souls at 10:00, 34,000 at 20:00 and 50,000 at 25:00. A team that kills less gets less.
- **A Giant pays three waves' worth:** 376 souls for each player near it until 20:00 and 684 after it. Before, it paid one wave's worth, and up to five Giants came.
- New for `dw_mvm_set`: `bullet_resilience`, `plated`, `plated_25`, `fire_slow`, `damage_grow`, `damage_grow_10`, `kind_healing`, `kind_gun`, `kind_melee`, `heal_all`, `wave_20_left`, `wave_20_size`, `giant_souls`, `soul_share` and `soul_share_1` to `soul_share_6`.

## 0.6.1 (30 December 2026)

- **A server crash at a win is fixed.** The Walker boss leaves two invisible triggers of the game at the place where it comes onto the map, and they stay there while it walks down the lane. When a match was won at 30:00 with the Walker boss still alive, the mode took the boss off the map. If a player stood within about 55 m of that place at that moment, the server crashed. Now the triggers go away together with the boss. The mistake was as old as the Walker boss; it did not come with 0.6.

## 0.6: The Performance Update (30 December 2026)

What costs frames is every minion in view. Measured in the game on the test PC, always from the same spot: an empty lane ran at 141 frames a second, 100 normal troopers at 85, 100 Rift Troopers at 78, and a fight with 162 troopers and 18 Giants at 47. A lower model detail, no shadows, a smaller size and a greater distance changed nothing.

- **One Giant every two minutes.** Always one, for the whole match. Before, there was one more each time, up to one for every player, so five players got 5 new Giants every two minutes. Its health doubles each time as before, from 1,800 up to 57,600, and it is never more than your group took from enemies in 60 seconds. With five players that is at most 57,600 health of Giants every two minutes. Before, it was up to 157,500.
- **The Giant always comes.** The limit of the waves keeps a place for it. If the game still does not keep a new Giant because the lane is full, the wave trooper that is farthest from every player gives up its place, and the Giant is made again.
- **Lighter Rift Troopers.** From 10:00 every trooper is a Rift Trooper. The game's own one carries a cloud of sparks, and that made it about a fifth heavier to draw than a normal trooper. The new one has no sparks. It has the same size, the same health and the same damage, a black body, and the yellow candle of a normal trooper. `dw_mvm_set rift_light 0` brings the game's own one back.
- **Fewer body updates while many minions are alive.** A minion's body is updated every 4 ticks. With more than 60 enemy minions alive it is every 8 ticks, and with more than 120 every 16. In the fight above that made a frame 5% shorter, and the server has less to do. Minions move a little less smoothly then.

## 0.5.1 (30 December 2026)

- **Healbane stacks by who hits, not by how often.** One attacker is one stack, however often it hits.
  - **The Hidden King's Healbane on you:** each of his units that hits you cuts your healing and your lifesteal by 2.5%. Twenty of them cut it by 50%, and that is the most. A unit that has not hit you for 8 seconds no longer counts. Before, the first hit of a single minion cut it by 50%.
  - **The Healbane you buy:** each player who hits the same minion is one stack. The stacks add up the way Deadlock itself adds up Healbane: each further player takes 35% of what is still left below the game's limit of 80%. Before, they were multiplied without a limit.

    | Players with Healbane on the same minion | What its healers give it is cut by |
    |---|---|
    | 1 | 35% |
    | 2 | 54.7% |
    | 3 | 65.8% |
    | 4 | 72% |
    | 5 | 75.5% |
    | 6 | 77.5% |
- **Yamato's Shadow Transformation does not last longer for a kill.** A minion she kills in it still gives her 15% of her health back. The 2 seconds more of 0.5 are gone.

## 0.5: The Full Item Rework Update (30 December 2026)

**Minions count as heroes for what your abilities give you.** Many abilities give something only when they hit or kill a hero: healing, stamina, a buff, a shorter cooldown, a stack for the rest of the match. This mode has no enemy heroes, so you never got any of it. Now a minion counts.

### What you get for hitting a minion

| Hero | Ability | For a minion you now get |
|---|---|---|
| Abrams | Shoulder Charge | More weapon damage for 6 seconds (last upgrade) |
| Apollo | Disengaging Sigil | The stamina of its second upgrade |
| Apollo | Flawless Advance | A perfect stab heals you (first upgrade) |
| Bebop | Exploding Uppercut | The better gun for 9 seconds, Grapple Arm is ready again, and 18% of your missing health back |
| Billy | Rising Ram | 15% more health for 20 seconds (last upgrade) |
| Billy | Chain Gang | 1.3 seconds of Unstoppable for each minion you pull in, for up to 6 of them |
| Calico | Leaping Slash | Its healing, and 60% of the cooldown back (last upgrade) |
| Celeste | Radiant Daggers | A stack for each explosion that hits, for 30 seconds |
| Deadman Danny | Chimera Mk1 | No stun for landing, its healing, no damage to yourself, and half the cooldown |
| Infernus | Concussive Combustion | Its lifesteal in full |
| The Doorman | Hotel Guest | With the last upgrade you are Unstoppable while your guest is in the hotel, and the cooldown is 15 seconds, because a minion never checks out in time |
| Paige | Bookwyrm | The burning trail burns minions. It only burned heroes |
| Pocket | Barrage | A stack of more damage for each projectile that hits, for 15 seconds |
| Silver | Boot Kick | 2 stamina back |
| Silver | Lycan Curse | Your damage to minions fills the bloodlust. Before, you never became the wolf in this mode |
| Victor | Pain Battery | 15% of your missing health back (last upgrade) |
| Viscous | Puddle Punch | Its lifesteal in full. It was a quarter |
| Yamato | Crimson Slash | Its healing |

### What you get for killing a minion

| Hero | Ability | For a minion you now get |
|---|---|---|
| Drifter | Bloodscent | More damage to a minion with no other one within 20 m, your extra speed near it, and when it dies 24% of your missing health and 2 stamina |
| Shiv | Killing Blow | A second Killing Blow within 12 seconds |
| Silver | Lycan Curse | Your time as the wolf starts again, and the wolf's abilities are ready (last upgrade) |
| Vindicta | Flight | Your time in the air starts again (last upgrade) |
| Yamato | Shadow Transformation | 2 seconds more, and 15% of your health back |

### What stays for the whole match

| Hero | Ability | With minions |
|---|---|---|
| Bebop | Sticky Bomb | Every minion the bomb hits is a hit for good. One that you kill within 10 seconds of the bomb counts double |
| Calico | Leaping Slash | 200 souls for every minion that dies within 3 seconds of the slash (second upgrade) |
| Drifter | Bloodscent | A tenth of a stack for every minion that dies within 20 m of you. A stack is 3% weapon damage. There is no limit |
| Graves | Borrowed Decree | From 15:00 a Ghoul blows up when it reaches a minion. Each minion within 6.5 m loses 10% of its full health. Bosses take nothing from it |
| Grey Talon | Guided Owl | 8 Spirit Power for every minion the owl kills |
| Mina | Nox Nostra | Every burst of Love Bites on a minion is 2 bats more, up to 500 more. The game stops at 50 |
| Mo & Krill | Combo | Minions within 1.5 m of the one you hold are pulled to it and take every hit of the Combo. A Combo that kills gives its health once: 50, and 2 more for each of your boons |
| Nurse Harrow | Leech Therapy | Every leech that has fed on a minion is a stack, up to 25. The game stops at 10, or 18 with the last upgrade |
| Vindicta | Assassinate | The shot goes through every minion in its line. 250 souls for every minion it kills, and one stack for a shot that kills |

### Enhanced or corrupted, never both

- **The Broker does not corrupt an enhanced item.** His window and the chat say which of your items he refuses for that.
- **A corrupted item cannot be enhanced.** In the item choice it is red, and a click says why. If you chose a smaller item before and the corrupted one is built from it, the corrupted one stays as it is.
- The lowest cooldown of 0.4.2 stays for an item that is both anyway.

### Cooldowns after a pause

- **The server counts cooldowns right after a pause.** The game counts cooldowns in a clock that stands still while the game is paused. The server used a clock that runs on. So after the first pause of a match, and the item choice at 0:10 is one, three things were wrong, by all the seconds the match had been paused so far:
  - A cooldown the server starts was that much too long. These are Burst Fire, Recharging Rush, Stalker, Spirit Snatch, Radiant Regeneration, Witchmail, Headshot Booster and the other items whose cooldown this server handles.
  - The server saw an item as ready that much too early, so such an item could work again before its cooldown was over.
  - The lowest cooldown of 0.4.2 did not count at all, so an item that was enhanced and corrupted still had no cooldown.
- All of them use the game's clock now. The same goes for the stamina and the timed bonuses that abilities give in this update.

### Every item with every other item

All 154 items were tried in pairs with bots on troopers: 11,714 pairs. No pair caused an error, and no pair changed what another item does to a minion. 146 pairs first looked wrong and were tried again alone. What they turned out to be:
- 77 pairs with Hollow Point or Frenzy: their signs depend on health, so they do not show in every try, with any partner.
- 66 pairs in which the bot held the key of Healing Rite, Divine Barrier, Guardian Ward, Rescue Beam, Scourge, Colossus or Ethereal Shift and did not shoot meanwhile, so the other item's bullets never came.
- 3 pairs with Torment Pulse: the game does not count an item's damage for Spirit Burn, Healbane and Escalating Exposure, on heroes or on minions.

68 of the 154 items only change numbers (more ammo, more health) and show no sign of their own. For them the test only shows that nothing breaks.

## 0.4.2 (30 December 2026)

- **Everybody gets the windows of the item choice and the Broker.** A window was sent once, and a game that stuttered in that moment never showed it. Now it is sent again until you click in it. After 12 seconds without a click you can also answer in the shop or in the chat. A player who comes while the others choose is asked too. If your game cannot show windows at all, the chat says why and what to do.
- **No cooldown below zero any more.** An item that is enhanced and corrupted got both bonuses, so Refresher came to -70 to -94 seconds. Such an item now has a lowest cooldown: half of the shorter one of its two versions. For Refresher that is 45 seconds, because it is 90 when it is enhanced. The table below has them all.
- **Armor Piercer goes through Metal Skin.** A bullet that pierces (60% of them) hurts an enemy in Metal Skin. It also ignores the enemies' Bullet Resilience, and Plated Armor does not deflect it.
- **The Walker boss destroys your buildings.** It takes them one after the other: your Guardian, your Walker, the two Shrine Guardians of the Blue lane, both Shrines and then the Archmother. Each one falls after 30 seconds, the Archmother after 60. Before, it ran past everything while players were near it.
- **Healbane heals 10 health for a kill,** not 170 and 3 more for each boon. The enhanced one heals 17.
- **The Hidden King's Healbane cuts your healing and lifesteal by 50% at most.** It was 60% for each hit, so three hits left 6% of your healing.
- **The shop itself says what an item does here.** Point at an item, and its own box shows this server's text and numbers, with the cooldown and every detail the game shows. Before, the box had the game's old text, and only the window beside the shop had the right one. It needs this server's small file, and the file is a new one: DCMM brings it when you join and asks you once. Without the file you still get the window.
- **Three more things work in full on minions.** All 155 items were tried again, this time also with minions hitting you.
  - **Recharging Rush:** 200 bullet damage to any enemies within 3.5 seconds gives each of your abilities with charges one charge back. On minions it did nothing.
  - **Berserker:** what troopers and Giants do to you counts in full for its stacks. It was half.
  - **Barriers:** a barrier holds as much of a trooper's damage as its number says. It was half. This counts for every item and every ability that gives a barrier.
- **Witchmail's text** no longer says 7% shorter cooldowns. The game never gave that.

Lowest cooldowns of items that are enhanced and corrupted. Items that are not here stay above their lowest one by themselves.

| Item | Both bonuses together | Now at least |
|---|---|---|
| Refresher | -70 to -94 s | 45 s |
| Majestic Leap | -20 to -25 s | 5 s |
| Indomitable | -10 to -15 s | 10 s |
| Phantom Strike | -8 to -11 s | 6 s |
| Capacitor | -7 to -9 s | 4 s |
| Unstoppable | -5 to -10 s | 12.5 s |
| Vortex Web | -2 to -5 s | 10 s |
| Lifestrike | 0 s | 0.5 s |
| Vampiric Burst | 0 to -1.5 s | 5 s |
| Veil Walker | 1 s | 3 s |
| Arctic Blast | 2 s | 6 s |
| Headhunter | 2 s | 2.5 s |
| Spellbreaker | 2 s | 2.5 s |
| Dispel Magic | 4 s | 13.5 s |
| Counterspell | 5 s | 6.5 s |
| Cursed Relic | 5 s | 12.5 s |
| Echo Shard | 5 s | 7.5 s and a quarter of the cooldown of its ability |
| Shadow Weave | 5 s | 10 s |
| Decay | 7 s | 8.5 s |
| Divine Barrier | 7 s | 14 s |
| Diviner's Kevlar | 11 s | 12.5 s |

## 0.4.1 (28 December 2026)

- **Fewer enemies between 5:00 and 10:00:** a wave comes every 10 seconds then. Before, it was every 5. Each of these waves pays more souls, so together they pay the same as before.
- **Your Guardian and your Walker have 1.5 times as much health:** 16,500 and 18,000.
- **Witchmail works on minions.** Every 75 spirit damage they do to you makes a random ability ready 4 seconds sooner, at most once a second.

## 0.4: The Item Update (28 December 2026)

Everything from 0.3.9.4 to 0.3.9.9 in one version. The number at the end says which version brought a change.

**Every item works on minions.** 49 items did nothing to them, or less than to a hero. Now each one does to every enemy what it does to a hero: troopers, Giants, Sentry Busters, bosses and neutrals. Some got new numbers too. (0.3.9.4)

**Read what an item does before you buy it.** The shop still shows the game's old text. A window beside it shows what each changed item does on this server. Right-click an item in the shop, and its text goes to the top. If you joined without the Deadworks launcher, the text comes in the chat. (0.3.9.4)

### Weapon items (0.3.9.4)

| Item | What it does here |
|---|---|
| Restorative Shot | Heals 100 on any enemy. It was 50 on a hero and 20 on a minion. |
| Active Reload | Its lifesteal works in full on every enemy. |
| Slowing Bullets | Slows every enemy. New: +15% weapon damage and +5% melee resist. |
| Spirit Shredder | Works in full on every enemy. |
| Split Shot | Every attack that hits more than one enemy gives a stack. New drawback: -10% fire rate and -8% bullet resist. |
| Stalker | Works on every enemy. |
| Alchemical Fire | Full damage on every enemy, for 6 s instead of 5. |
| Ballistic Enchantment | +20% weapon damage for each enemy, like on heroes. It was 5%. Up to 8 enemies. |
| Burst Fire | Any enemy sets it off. |
| Escalating Resilience | Every shot that hits any enemy gives a stack. |
| Hunter's Aura | Works on every enemy. It is no longer doubled when you are alone. It is doubled while a teammate is within 15 m. |
| Point Blank | Works on every enemy. |
| Spirit Rend | Works in full on every enemy. |
| Toxic Bullets | Full bleed on every enemy, a fifth of it on bosses. |
| Weighted Shots | Slows every enemy. It no longer makes you slower or your stamina come back later. |
| Frenzy | +10% bullet lifesteal in full on every enemy. |
| Silencer | Silences every enemy. A silenced trooper stops shooting and comes to punch you. |
| Spellslinger | Every ability or item you use in a fight gives +4% fire rate and 6% faster reload for 5 s, up to 4 times. |
| Spiritual Overflow | Works on every enemy. It takes twice as many hits to start. |

### Vitality items (0.3.9.4)

| Item | What it does here |
|---|---|
| Melee Lifesteal | Heals 100 on any enemy. New: +5% melee resist. |
| Rebuttal | You can parry the punch of any enemy. New drawback: -10% bullet resist. |
| Bullet Lifesteal | In full on every enemy. |
| Healbane | Works on every enemy, and cuts what healer troopers heal. |
| Restorative Locket | Every minion that dies near you is half a stack. |
| Spirit Lifesteal | In full on every enemy. |
| Spirit Shielding | Back in the shop. Damage from every enemy counts. Its cooldown is 67.5 s instead of 45. |
| Weapon Shielding | Back in the shop. Damage from every enemy counts. Its cooldown is 52.5 s instead of 35. |
| Fury Trance | For 8 s instead of 6.5, with 20% bullet resist on top. |
| Lifestrike | Full healing and slow on every enemy. New: +15% melee resist. |
| Infuser | +60% spirit lifesteal instead of 75%, for 5 s instead of 7, every 45 s instead of 30. In full on every enemy. |
| Leech | Both lifesteals in full on every enemy. |
| Phantom Strike | Works on every enemy. |
| Siphon Bullets | Works on every enemy. From a boss you take 0.5% of its health with a hit instead of 2.5%. |
| Vampiric Burst | For 6 s instead of 5, every 20 s instead of 30. In full on every enemy. |

### Spirit items (0.3.9.4)

| Item | What it does here |
|---|---|
| Mystic Regeneration | Every enemy you hit gives you 4 health a second for 7 s. New drawback: -8% spirit resist. |
| Rusted Barrel | Works on every enemy, and on everyone within 1 m of it. |
| Spirit Strike | Works on every enemy. New drawback: -10% melee resist. |
| Slowing Hex | Works on every enemy, and on everyone within 1 m of it. |
| Spirit Sap | Works on every enemy, and on everyone within 1 m of it. |
| Decay | Works on every enemy. A boss loses a fifth of what others lose. |
| Disarming Hex | Works on every enemy, and on everyone within 1 m of it. |
| Knockdown | Works on every enemy, and stuns everyone within 2.5 m of it. Bosses still can't be stunned. |
| Radiant Regeneration | Works in every fight. Every enemy you hit gives you 1 health a second for 3 s. |
| Silence Wave | Silences every enemy. |
| Spirit Snatch | Works on every enemy. New drawback: -5% bullet resist. |
| Cursed Relic | Works on every enemy. You no longer deal less damage. |
| Focus Lens | Works on every enemy. |
| Mystic Reverb | Works on every enemy, within 25 m instead of 16. The chosen ability gets 15% lifesteal instead of 22%. |
| Spirit Burn | Full damage on every enemy. |

### Enemies and abilities

- **Your items react when you hit the Tank or the Walker boss**, from any distance. Before, a boss took the damage, but most items did nothing to it. (0.3.9.4)
- **Two healer troopers in every wave**, the ones with the flag. (0.3.9.5)
- **Healer troopers do spirit damage, and melee troopers do melee damage.** (0.3.9.5)
- **Healer troopers heal other troopers.** Each healer takes the most hurt trooper within 15 m that nobody else heals. That one gets back 5% of its full health every second until 10:00, and 20% from then on. A green beam shows which one it is. They don't heal Giants, Sentry Busters or bosses. A healer that is stunned or silenced can't heal. So shoot the healers first. (0.3.9.8)
- **Sentry Busters blow up at once.** Before, you had 2 seconds. The blast reaches 1.5 times as far, 19.8 m, and also does 150,000 damage to the troopers of both sides. (0.3.9.6)
- **Trophy Collector and Glass Cannon show tenths of a stack**, above your souls. (0.3.9.7)
- **Lash's Death Slam takes every minion in sight.** Before, it took six. Fixed: thrown minions disappeared into the ground and came back up as if nothing had happened. Now they are stunned in the air, get the full damage and the slow when they land, and the stun of its third level. (0.3.9.9)
- Fixed: three things did nothing when you used them on minions. These are Headhunter's extra speed after a headshot, the barrier of Paradox's Paradoxical Swap, and the resists of Billy's Chain Gang. (0.3.9.4)

## 0.3.8 to 0.3.9.3 (27 December 2026)

- **There is no soul limit any more.** (0.3.8)
- **Souls are back to normal.** From 0.3.8.1 to 0.3.9.2 you earned 1.5 times as many. With 4 players it is about 35,000 each at 25:00 again. (0.3.9.3)
- **Troopers and Giants do their full damage again.** From 0.3.8.1 to 0.3.9.1 they did half of it. (0.3.9.2)
- **Your Guardian and your Walker have double health:** 11,000 and 12,000. (0.3.9.1)
- **The Tank, the Guardian that walks in at 10:00, is weaker.** It has 30,000 health instead of 60,000 and does half its damage. (0.3.8.1) It also attacks half as often. (0.3.9.1) And it shoots only one player, the same one until that player dies or gets away. Before, it shot everybody it could see. (0.3.9.2)
- **No more "Too Far"** when you shoot the Tank or the Walker boss. Your shots count from everywhere, and you see their damage. "Too Low" is gone as well. (0.3.9.1)
- **The server installs every new version by itself**, small ones too. (0.3.9)
- **Fewer waves later in the match:** one every 15 seconds from 10:00, and one every 30 seconds from 20:00. Until 10:00 it is still every 5 seconds. Each of these waves pays more souls, so together they pay the same as before. (0.3.9.3)
- **The item choice and the Broker use the game's normal pause.** Everything stands still, even healing. (0.3.9.3)
- Fixed: the server froze once when the Broker came at 15:00. If it ever gets stuck in a pause again, it frees itself after a few seconds. (0.3.9.3)
- **Less lag:** minions cost your PC a bit less, and there are far fewer of them after 10:00. (0.3.9.3)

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

Everything from 0.2.1 to 0.2.19 in one version. The number at the end says which version brought a change.

### Enemies

**Tougher bosses** (0.2.4)

- The Tank has 60,000 health. It was 11,000.
- The Walker boss has 150,000 health. It was 12,000.
- They no longer get weaker the longer a match runs. Before, your hits did up to 50% more to the Tank and up to 65% more to the Walker boss.
- Your hits count from any distance. Before, the Tank ignored hits from more than 24 m away or from lower ground, and the Walker boss hits from more than 22 m away.

**Bosses can't be stunned**, knocked down, put to sleep or slowed. (0.2.5)

**Attack bosses together.** A boss no longer gets extra protection when three or more players are near it. (0.2.12)

**The Hidden King buys items against you** (0.2.6)

He shops at 10:00, 15:00, 20:00 and 25:00 and looks at your team's last five minutes. His troopers, Giants and Sentry Busters wear the items for the rest of the match. The chat says what he bought.

| Against | From 10:00 | From 20:00 |
|---|---|---|
| Spirit damage | **Spirit Resilience:** 40% less spirit damage, 1% more every minute, and another 15% below half health | **Spellbreaker:** a hit of 175 or more does 65% less, 1% more every minute, once every 3 seconds for each enemy |
| Bullets | **Bullet Resilience:** 50% less bullet damage, and another 25% below half health | |
| Healing | **Healbane:** each hit cuts your healing by 60% for 8 seconds, up to 3 times (94%) | **Inhibitor:** their shots cut your damage by 50% for 5 seconds |
| Everybody | | **Metal Skin:** a trooper or Giant that lost half its health to bullets alone is immune to bullets for 5 seconds |

- He buys against spirit damage or bullets when they are 40% of your damage or more. So he can buy against both.
- He buys against healing when you healed back at least half of the health you lost.

**Armoured enemies** (0.2.2, 0.2.13)

- From 15:00, shooting a trooper, a Giant or a Sentry Buster slows your gun for 4 seconds, like Juggernaut. You fire about a third fewer shots.
- From 20:00 they deflect 50% of your bullets, like Plated Armor. From 25:00 it is 70%.
- Spirit damage and melee hits are not affected. The Tank and the Walker boss have no armour.

**Giants every 2 minutes** (0.2.8)

- The first one comes at 2:00. It used to be every 3 minutes, from 3:00 on.
- Each time one more comes, up to one for each player.
- Each group has double the health of the last one: 1,800 at 2:00, 3,600 at 4:00, 7,200 at 6:00, 14,400 at 8:00, 28,800 at 10:00 and 57,600 from 12:00 on.
- A whole group never has more health than your team can take off in one minute.

**Waves grow every minute** (0.2.9)

- A wave has 4 troopers at the start and one more every minute: 14 at 10:00, 24 at 20:00 and 33 at 29:00.
- It still comes every 5 seconds, and a double one every 2 minutes.
- At most 150 enemy troopers are alive at once. It was 100.

### Abilities

**Every ability works on minions** (0.2.14)

Minions are troopers, Giants and Sentry Busters. In the normal game, 32 of the 176 abilities don't accept all of them. Now they do. The other 144 already worked, or they aren't aimed at an enemy.

These 25 didn't accept minions as a target:

| Hero | Ability | What it does to a minion now |
|---|---|---|
| Billy | Rising Ram | You ram the minion and throw it into the air |
| Billy | Chain Gang | Chains every minion near you and pulls them to you |
| Calico | Leaping Slash | Slashes every minion around you |
| Deadman Danny | Close The Deal | You grab the minion, fly up and crash down with it |
| Drifter | Bloodscent | Marks minions the way it marks isolated heroes |
| Drifter | Eternal Night | Covers minions in darkness |
| Grey Talon | Spirit Snare | The trap catches minions and stuns them |
| Holliday | Spirit Lasso | Drags the minion behind you, a Giant too |
| Kelvin | Frozen Shelter | Slows the minions inside the dome |
| Lady Geist | Soul Exchange | Swaps your health with the minion's |
| Lash | Death Slam | Lifts minions and slams them into the ground |
| Mo & Krill | Combo | Holds the minion in place and damages it |
| Paradox | Paradoxical Swap | You and the minion change places |
| Seven | Static Charge | Sticks to the minion, then stuns and damages the enemies around it |
| Silver | Boot Kick | Kicks the minion and marks it |
| Silver | Entangling Bola | Damages the minion and slows it |
| Sinclair | Vexing Bolt | Damages the minion |
| Sinclair | Rabbit Hex | Turns minions into rabbits: they do no damage and take more |
| Sinclair | Audience Participation | A minion has no ultimate to copy, so you get a random teammate's for one use within 9 seconds. Alone you get Infernus's |
| The Doorman | Luggage Cart | Takes minions along and stuns them at a wall |
| The Doorman | Hotel Guest | Sends the minion away and brings it back with the damage |
| Venator | Hex-Lined Snap Trap | The trap springs on minions, damages them and holds them |
| Violet | Still Life | Damages the minion while you look at it, then stuns it |
| Warden | Binding Word | Damages and holds the minion if it doesn't get away in time |
| Wraith | Telekinesis | Lifts the minion and slams it down |

These 5 worked on troopers and Giants, and now also on Sentry Busters:

- Bebop: Grapple Arm
- Celeste: Dazzling Trick
- Deadman Danny: Strix Salvo
- Paradox: Time Wall
- Shiv: Killing Blow

These 2 worked on Sentry Busters, and now also on troopers and Giants:

- Baba: Feed The Birds
- Vyper: Lethal Venom

The Tank and the Walker boss keep the game's own rules: no ability moves or stuns them.

**Minions count as heroes** (0.2.15)

14 abilities had a smaller number for everything that isn't a hero. They use the hero's number now.

| Hero | Ability | What it is | Before | Now |
|---|---|---|---|---|
| Abrams | Siphon Life | Healing from its damage | 35% | 70% |
| Abrams | Infernal Resilience | Healing after damage from minions | 40% | 100% |
| Baba | Granny Long Legs, last upgrade | Healing from melee hits | 60% | 100% |
| Bebop | Hyper Beam, last upgrade | Healing from its damage | 20% | 65% |
| Billy | Blasted | Charge from hitting minions | 25% | 100% |
| Holliday | Crackshot, last upgrade | Shorter cooldown for each headshot | 3 s | 6 s |
| Lash | Flog | Healing from its damage | 16% | 40% |
| Lash | Flog, last upgrade | Healing from its damage | 22% | 55% |
| McGinnis | Mini Turret | Damage | 65% | 100% |
| Mo & Krill | Scorn | Healing from its damage | 35% | 130% |
| Nurse Harrow | Healing Needles | Charge from damage | 35% | 100% |
| Shiv | Slice and Dice, last upgrade | Shorter cooldown for each hit | 1 s | 2 s |
| Shiv | Killing Blow | Rage from damage | 0% | 100% |
| Warden | Last Stand | Healing from its damage | 15% | 70% |
| Warden | Last Stand, second upgrade | Healing from its damage | 15% | 90% |
| Wraith | Card Trick | Charge from hitting minions | 35% | 100% |
| Wraith | Card Trick, heart card | Healing from hitting minions | 50% | 100% |

The new numbers also count for bosses and camps. The ability texts in the game still show the old ones.

**No more REQUIRES TARGET HERO** when you aim at a minion. Each player needs `pak02_dir.vpk` for that: close Deadlock and put it into `Steam\steamapps\common\Deadlock\game\citadel\deadworks_mods`. You can play without it, but the text stays. (0.2.17)

### Items and souls

**One enhanced item at each choice**, at 0:10, 10:00 and 20:00. It used to be three. (0.2.3)

**All 12 item slots are open** from the start. (0.2.10)

**Souls have a limit** for each player, spent souls included (0.2.11)

- 12,000 at 10:00, 24,000 at 20:00, 35,000 at 25:00 and 46,000 at 30:00. In between it grows evenly.
- At the limit you get no more souls until it has grown.
- With 4 players a whole wave pays each of you about 82 souls, and 150 from 20:00 on, however many troopers are in it. A Giant pays as much as a wave.

**Fewer permanent buffs** (0.2.7)

- Everybody gets one when a whole group of Giants is dead. It used to be four for each Giant.
- The Tank and the Walker boss still give 16.
- Golden Goose Egg is greyed out in the shop and can't be chosen as an enhanced item.

### Match and server

**The pause stops everything:** the clock, the waves, the bosses, every unit and all damage. That goes for the item choice, the Broker and a pause by a player. Before, the fight went on behind it. Respawn timers and health regeneration still run. (0.2.1)

**The host's home IP stays hidden.** Everybody plays through Valve's relays. (0.2.16)

**One link to the server.** The server gets a new address at every start. The host gives you a link that always shows the current one. (0.2.16, 0.2.19)

**The server updates itself.** Versions like 0.3 install themselves when nobody is playing, or after the match. If a new version doesn't run within 30 seconds, the old one comes back. (0.2.18)

**The host can change the numbers** while the server runs, for example a boss's health or how fast the waves grow. (0.2.13)

**A practice range.** While no match runs, the host can open it for one hero. You are that hero with every ability upgraded and ready, and three troopers, a Giant and a Sentry Buster stand in front of you. (0.2.14)

### Fixed

- The Walker boss stood still at its start while players were near it. (0.2.15)
- The Tank slid along at half its speed after the item choice at 10:00. (0.2.15)
- The Tank walked on for up to 20 m in a pause. (0.2.15)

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
