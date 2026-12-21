# Can I stab you?

That’s the million-dollar question for a thief, especially in *Throne of Bhaal* (ToB). If I’ve gone to the trouble of sneaking up behind a beholder, I’d like a shot at that giant eyeball.

This mod lets you choose which creatures are immune to backstabs and which can see through invisibility. You can change the rules for everyone, for a whole creature type, or for a single boss.

## Installation order

> As a rule of thumb, install *Can I stab you?* **after all mods that add items or creatures, including Sword Coast Stratagems (SCS).**

The components that remove backstab immunity can only patch creature and item files that exist **at installation time**. If a later mod adds a golem or a weapon that grants backstab immunity, those new files won’t be patched. You could end up with two otherwise identical golems, one you can backstab and one you can’t.

## Supported games and setup

The mod supports Baldur’s Gate: Enhanced Edition (BGEE), Baldur’s Gate II: Enhanced Edition (BG2EE), Icewind Dale: Enhanced Edition (IWDEE), and the Enhanced Edition Trilogy (EET). Some components only apply to specific games.

Extract the mod into your game folder (the one containing `chitin.key`). On Windows, run `setup-ZS_CanIStabYou.exe`. On macOS or Linux, use WeiDU to install `ZS_CanIStabYou/ZS_CanIStabYou.tp2`. Choose the components you want when prompted.

## Choosing components

Your **game version** matters when a creature can see through invisibility.

- **2.6 and later** — Seeing through invisibility no longer grants automatic backstab immunity. You can remove a creature’s immunity and let it keep its ability to see you.
- **Before 2.6** — Creatures that can see through invisibility are automatically immune to backstabs. To backstab one, you’ll need to remove its invisibility detection as well as any explicit backstab immunity.

For example, to backstab dragons other than Abazigal, choose **110**. On game versions before 2.6, add **302** so those dragons can’t see through invisibility.

To remove backstab immunity across the board and then make exceptions for spectral creatures and golems, choose **99**, **201**, and **205**.

## Component reference

### Remove backstab immunity or invisibility detection

Each number is a separate installer option. Choose from either column or both. A dash means there’s no separate option for that target.

| Target | Remove backstab immunity | Remove invisibility detection |
| --- | --- | --- |
| All creatures | 99 | 301 |
| Humanoids except the four ToB bosses listed below | 106 | — |
| Beholders | 100 | — |
| Celestials (including planetars, devas, and solars) | 115 | 304 |
| Demons and devils except Demogorgon | 116 | 303 |
| Demiliches | 109 | 306 |
| Dragons except Abazigal | 110 | 302 |
| Golems, including animated armor | 101 | — |
| Liches | 118 | 305 |
| Minotaurs | 104 | — |
| Mist creatures, including vampiric mists | 120 | — |
| Slimes | 108 | — |

- **99** removes backstab immunity from all creatures and from non-droppable items such as golem weapons and dragon rings. The installer skips the other immunity removals if you choose it.
- **301** removes built-in invisibility detection from all creatures. The installer then skips **302–315**. Creatures can still use spells to dispel invisibility.
- **101** checks all creatures the game classifies as golems, but only a fixed list of golem weapons. A custom weapon from another mod can still grant immunity even if you installed that mod first.
- **104** also corrects the race of several minotaurs classified as ogres or gnolls in BG2EE and EET.

### Bosses and other specific enemies

| Target | Remove backstab immunity | Remove invisibility detection |
| --- | --- | --- |
| All four humanoid ToB bosses (Gromnir, Sendai, Balthazar, and Amelyssan) | 102 | — |
| Gromnir | 107 | — |
| Sendai | 112 | 308 |
| Balthazar | 122 | 309 |
| Amelyssan | 105 | 311 |
| Yaga-Shura | 103 | 310 |
| Abazigal | 113 (human form), 114 (dragon form) | 312 (both forms) |
| Bhaal’s avatars (the Slayer and the Ravager) | 121 | 314 |
| Demogorgon | 117 | 313 |
| The Unseeing Eye | — | 307 |
| Rune Assassins | — | 315 |

Choose **102** for all four humanoid ToB bosses or pick them individually. For example, **106** and **112** remove immunity from ordinary humanoids and Sendai while leaving Gromnir, Balthazar, and Amelyssan alone.

Other sources of immunity can still apply. If SCS makes Gromnir a barbarian, for instance, his class can still grant him backstab immunity.

### Enforce backstab immunity

These components run after the immunity removals, so you can use them to add exceptions even if you chose **99**.

| Component | Creatures that gain backstab immunity |
| --- | --- |
| 201 | Spectral creatures, including shadows, spectres, wraiths, spectral trolls, and undead mists such as vampiric mists |
| 205 | All creatures the game classifies as golems, including Battle Horrors and statues |

### Restore the pre-2.6 rule

On game versions 2.6 and later, **300** is meant to restore automatic backstab immunity for creatures that can see through invisibility. You’ll find it under *Invisibility Detection: Removals* in the installer.

## What counts as a backstab?

I see four schools of thought.

- **A. Hit a weak point.** A golem might have a crack in its armor. A beholder has that giant eyeball. A slime, on the other hand… well, that’s like stabbing soup.
- **B. Take them by surprise.** If you can catch a creature off guard, you can backstab it. Good luck sneaking up on a celestial.
- **C. Both.** You need the element of surprise to reach a weak point. Take either away and you’re out of luck.
- **D. Just let my thief have some fun.** Everything can be backstabbed. Yes, even the soup.

I’m in camp A. A demon might see through invisibility and still be distracted by the fighter swinging an axe at its head. If my thief can get behind it and find a weak spot, I think that effort should pay off.

## Acknowledgements

Thanks to everyone on Discord and the Gibberlings Three (G3) forums for the ideas and help.
