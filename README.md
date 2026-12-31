# CK Build Planner

Plan a [Core Keeper](https://store.steampowered.com/app/1621690/Core_Keeper/) build in your browser and see what it can do before you farm for it.

**[Open the planner](https://idoodler-ds.github.io/CK-Build-Planner/)** (free, nothing to install, no account)

![A melee build against Azeos: gear and the weapon list on the left, damage per second and time to kill on the right](screenshots/planner.png)

## Why it exists

Theorycrafting is half the fun of a game like Core Keeper, but testing a build by hand is slow: collect the gear, try it, do the math, then start over for the next idea. CK Build Planner takes care of the slow part. Mix any gear, skills, pets and food, see the result right away, and keep tuning until the build fits the way you play.

It started because I love experimenting with builds in every game I play. I hope it helps you find a few new favorites of your own.

## What you can do with it

- **Build a whole character:** gear, skills, souls, pet, minions, food and potions.
- **Fight a boss on paper.** Pick a target, set it up, and get a detailed breakdown of your build's offense and defense against it.
- **See the complete stat list.** Click any stat to see every item, talent and food that contributes to it.
- **Look beyond damage:** how many hits you survive, what repairs and upgrades cost, and how fast you mine or fish.
- **Load your own character** from a Core Keeper save file. The planner only reads the file, and it never leaves your computer.
- **Check older versions.** Game versions 1.0, 1.1, 1.2 and 1.3 are all there.

### Compare builds

Put builds side by side to see what a different weapon or ring changes.

![Two builds side by side, with the better number in each row marked](screenshots/compare.png)

### Share a build

Press "Share", then pick how to send it:

- "Copy link" puts the whole build in one link. Anyone who opens it sees exactly what you made.
- "Copy image" makes a picture of the build, ready to paste into a chat or a post.

![The picture that the planner makes of a build: equipment, damage, key stats, defense, skills and souls](screenshots/build-image.png)

Builds that you save stay in your own browser, and the planner has no tracking. Export your builds now and then if you want a backup.

## How accurate is it?

The planner has been extensively tested against the game's own values. That covers item stats, weapon damage, set bonuses, skills, talents, souls, food, pets, minions, and the health and attacks of enemies.

Some effects depend on how a fight goes, like a bonus that builds up with each hit or only works while you stand still. You can switch each of these on or off and set its stacks, so the numbers match what you see in your own game.

## Found a problem or have an idea?

[Open an issue](https://github.com/iDoodler-DS/CK-Build-Planner/issues/new/choose), or use the [feedback form](https://docs.google.com/forms/d/e/1FAIpQLSeQ2gho2Y0KSsnwZjQgaqzeOFTPb3GKi7W1n5P4zmLZc0JBKg/viewform) if you have no GitHub account. For a wrong number, a link to your build and the number that you see in the game help the most.

## About this repository

This is the published website, which GitHub Pages serves from the `docs` folder. The files there are build output, so they are not made for reading or editing. The source code is not public.

## Credits and legal

CK Build Planner is free to use, with no ads and no payments. It is an unofficial fan project. It is not affiliated with, endorsed by, or sponsored by Pugstorm or Fireshine Games. Core Keeper and all related assets are the property of their respective owners.

The planner uses [Preact](https://preactjs.com) (MIT License) and the [Jersey 10](https://fonts.google.com/specimen/Jersey+10) font (SIL Open Font License). Their license texts are in the `docs` folder.

Game data last updated: 2026-12-30
