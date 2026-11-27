[Português](../analise/03-blindados.md) · **English**

# Vehicles and armour

**Bottom line:** the Warden advantage is clear in one place: the super tank. Elsewhere, Colonials have more HP in almost every class, while Wardens have more speed, more specialised types and more anti-infantry weapons. The current pattern is **Colonial = more HP, Warden = more speed and variety**.

| Class | Colonial | Warden | Reading |
| --- | --- | --- | --- |
| Armoured car | T3 "Xiphos": 1,250 HP, 25 Refined | V.190 "Knave": 1,500 HP, 40 Refined | Warden tougher, Colonial cheaper |
| Light tank | H-5 "Hatchet": 1,950 HP, 115 Refined | Devitt Mk. III: 1,950 HP, 120 Refined | Mirrored |
| Assault tank | 86K-a "Bardiche": 4,000 HP (68mm + MG), 165 Refined | Silverhand Mk. IV: 3,100 HP (40mm + 68mm), 160 Refined | Colonial +29% HP |
| Assault variants | 6 models (Falchion, Spatha, Bardiche, Ranseur, Talos, Nemesis) | 3 models (Silverhand, Chieftain, Lordscar 94.5mm) | Colonial in numbers |
| Battle tank | Lance-36: 6,250 HP, 6.25 m/s on road | Flood Mk. I: 5,100 HP, 7.22 m/s on road | Colonial +22% HP, Warden +15% speed |
| Super tank | O-75b "Ares": 9,250 HP, 15,650 armour, 5.03 m/s | Cullen Predator Mk. III: 12,000 HP, 17,650 armour, 7.22 m/s | Warden by a wide margin |
| Colonial only | HC-2 Scorpion (infantry tank), HC-7 Ballista (250mm), T12–T20 tankettes | — | |
| Warden only | — | King Spire (scout), Gallagher (cruiser), Noble Widow (tank destroyer, 68mm with +75% projectile velocity) | |

Full data in [`data/tanks.csv`](../data/tanks.csv).

## Lance-36 vs Flood Mk. I

They're closer than their reputations suggest. Same cost (50 Steel, 30 AM III, 60 AM IV, 35 AM V), same armour (15,650) and same 75mm gun (1,750 damage, 6 s reload, 35 m). The Lance has 1,150 more HP and a hull MG that does almost double the damage (66–98 vs 35–52). The Flood is 15% faster (7.22 vs 6.25 m/s on road), which matters for disengaging and repairing.

## Ares vs Predator

This is the biggest armour imbalance in the game. At the same cost (275 Steel, 3 Rare Alloys etc.), the Predator has 30% more HP, 2,000 more armour and is 44% faster. It also carries two 360° quad grenade launchers. The Ares has the double-barrel advantage (3,500 damage per volley vs 2,187 for the Predator), but the wiki itself says it is slower and worse at escaping.

## Anti-infantry weapons

On the Colonial side, the Bardiche (12.7mm coaxial MG), Ranseur (12.7mm), Nemesis (quad grenade launcher), Scorpion (twin 12.7mm), Vulcan (flamethrower) and Lance-36 all carry anti-infantry weapons. Outside the tank list there are also the Actaeon and Vesta tankettes.

Even so, the Warden trend is real: 10 of 20 Warden tanks carry an MG, flamethrower or grenade launcher, versus 6 of 17 Colonial tanks. The whole Gallagher line has MGs. The gap is widest at the top: the Flood Juggernaut has a flamethrower and the Predator two grenade launchers, while the Ares has no anti-infantry weapon at all.

## Community report: "Colonial tank lines can't kill infantry"

A community report says Colonial tank lines can't kill infantry, so Warden infantry can fire Cutlers from trenches safely, while Colonial infantry firing Venoms from trenches get cut down by the Outlaw's MG. It adds that only three Warden tanks lack an anti-infantry weapon: the "HTD", the Silverhand and the Predator.

| Claim | What the data says | Verdict |
| --- | --- | --- |
| Only 3 Warden tanks lack anti-infantry | 10 of 20 Warden tanks have none: King Gallant, King Jester, Devitt Mk. III, Devitt Ironhide, Devitt-Caine (mortar), Birdeater, Silverhand Mk. IV, Silverhand Lordscar, Noble Widow and Flood Stain | Contradicted |
| The Predator has no anti-infantry | It carries 2 quad grenade launchers | Contradicted |
| The "HTD" has no anti-infantry | The wiki lists no Warden heavy tank destroyer. The closest are the Noble Widow and the Lordscar (94.5mm), and neither has an MG | Partly true (if it means one of those) |
| The Outlaw has an MG | 40mm long-barrel cannon + 7.92mm hull MG. The Brigand, Highwayman, Thornfall, Flood Mk. I and Chieftain also have an MG | Confirmed |
| Colonial tanks can't kill infantry | 6 of 17 have an anti-infantry weapon: Bardiche, Ranseur, Nemesis, Scorpion, Vulcan, Lance-36 | Partly true |

The core of the report holds: Wardens have more anti-infantry tanks (50% vs 35%), and their main line tanks (Gallagher line, Flood Mk. I) carry an MG. On the Colonial side, the Falchion, Spatha, Talos, Hasta and Ares carry only a cannon. The exaggeration is in the count: half of the Warden tanks have no MG, and the Predator has grenade launchers.

Counterpoints, for impartiality:

- **The Lance-36 MG is better than the Flood's.** It does 66–98 damage with +20% velocity, against 35–52 with -36% on the Flood Mk. I.
- **The Warden MG tanks are lighter.** The Gallagher tanks have 2,950 HP (Thornfall 2,650). The Bardiche, which has a coaxial MG, has 4,000. Wardens pay for the MG with HP. That is a doctrine difference, not the same cost with a worse result.
- **Trenches.** How much a trench protects against an MG versus a grenade or a mortar isn't on any public source used here, so the Cutler-versus-Venom scenario can't be checked with numbers. Colonials have arcing options (Nemesis grenades, Ballista 250mm) that suit trench targets; Wardens have the Thornfall and the Chieftain for the same job.

On the dev branch, the Bardiche's 68mm magazine drops from 3 to 2. Its MG is unchanged.

## Community report: "Colonial tanks are supercharged"

A Warden player's comment lists Colonial advantages to argue there is no Warden bias. Checked against the data:

| Claim | What the data says | Verdict |
| --- | --- | --- |
| 40 m Talos | It was 40 m until Update 67, which cut it to 37.5 m | Outdated |
| 45 m Spatha | True on live. The dev branch cuts it to 40 m but adds +20% velocity and a 3.5 s reload | True today, changing |
| Stygian Bolt at 42.5 m (ineffective up to 47.5) | Those are the dev branch numbers for the **Balfour Stockade** (Warden) range buff. The Stygian Bolt's range isn't in our data | Unverified; numbers belong to the Warden gun |
| 3-round Bardiche with more HP than Warden tanks | 3-round magazine true on live (dev branch: 2). 4,000 HP vs 3,100 for the Silverhand. Its armour isn't in our data | HP and magazine confirmed, armour unknown |
| "50 meter EAT" | Item not identified and not in our data | Unknown |
| Harpy perfect against logistics vehicles | Quad 14.5mm AT rifles (187–281). There is no data on damage to logistics vehicles | Opinion, not checkable |
| Ares at release "killed anything" | Release-day stats aren't in our data | Not checkable |
| The 120mm dies easily to the Harbinger | The Koronides is Light Armoured with 1,000 HP. The Harbinger's 14.5mm cannon does 225–337 AT damage | Plausible; no damage-vs-armour-type figure to confirm |

What holds: Colonial tanks have more HP in almost every class (see the table at the top). That has been this page's main finding, so the comment supports it. What doesn't: two of the range numbers are outdated or belong to a Warden gun. The comment leaves out the Warden advantages measured here: the Predator (+30% HP, +44% speed over the Ares at the same cost), more speed, and more anti-infantry tanks.

## Update 68 dev branch (preview, not live)

Tank engineer seats can switch between modes: forward (higher top speed, lower reverse speed), reverse (the opposite), turn (tighter turning radius), targeting (faster turret rotation) and overheat (lessens the effect of being tracked before the tank is immobilised). The mode system applies to both factions, and the patch notes give no numbers. If the size of the speed bonus doesn't depend on faction, the Flood's 15% road speed lead over the Lance-36 stays the same in relative terms. The notes limit the modes to battle and super tanks. The Lordscar and Talos get a "Loader" seat with no modes.

The notes were updated after this page's first preview. The tank changes:

| Change | Colonial | Warden | Reading |
| --- | --- | --- | --- |
| Assault tank | Spatha: range 45 -> 40 m, +20% velocity, reload 4 -> 3.5 s, about +27% armour health | Silverhand Mk. IV: manoeuvrability back to pre-Update 64, 68mm magazine 1 -> 2, track disable 30% -> 25% | Both buffed |
| 68mm magazine | Bardiche 3 -> 2 | Silverhand 1 -> 2 | Both end at 2 |
| Tank destroyer | — | Noble Widow: velocity bonus 75% -> 32.5%, top speed about +40%, more fuel use | Trades penetration for mobility |
| New AA battle tank | Lance-50 "Lampades": 68mm + AA rockets | Flood Veilcleave Mk. X: small cannon + AA rockets | Mirrored, no numbers yet |

The update also adds one anti-tank RPG per side: the Bolt of Zeus (Colonial, single use, area explosion) and the P-A-C "Bastard" Burst Launcher (Warden, three White Ash rockets). Neither has published damage numbers.

Community report (dev branch test, no numbers): the Bastard has long range, kills infantry and works well for clearing trenches; the Bolt of Zeus took 5 hits to disable a battle tank's subsystems. Subsystem disables are chance-based, so a single test doesn't set a number. Another report argues the two RPGs suit the enemy's tanks unevenly (armour-shredding vs high base HP, raw damage vs high armour). The data only partly supports that premise: Colonial tanks do have more HP (Lance-36 6,250 vs Flood Mk. I 5,100), but battle tank armour is identical (15,650), and only the Predator has more armour than its rival (17,650 vs 15,650). Without each RPG's damage type and value, the matchup can't be checked yet.

Sources: [Tanks](https://foxhole.wiki.gg/wiki/Tanks), [Lance-36](https://foxhole.wiki.gg/wiki/Lance-36), [Flood Mk. I](https://foxhole.wiki.gg/wiki/Flood_Mk._I), [Ares](https://foxhole.wiki.gg/wiki/O-75b_%22Ares%22), [Predator](https://foxhole.wiki.gg/wiki/Cullen_Predator_Mk._III), [Update 68 dev branch](https://www.foxholegame.com/post/update-68-dev-branch-released), [Devblog: Update 68](https://www.foxholegame.com/post/devblog-update-68-engines-of-war)
