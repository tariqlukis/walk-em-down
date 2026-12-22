# Walk Em Down

[Play in your browser](https://tariqlukis.github.io/walk-em-down/) · [Watch 20 seconds of gameplay](https://tariqlukis.github.io/walk-em-down/preview.mp4) · [Tariq Lukis portfolio](https://tariqlukis.github.io/air-raid/)

A third-person fighting game I designed and programmed as a school project in Unity 6 and C#. You play as a zombie fighting robots. The street level introduces one-on-one combat, then the industrial yard tests how well you can manage a crowd.

## How to play

Use a desktop browser with WebGL 2 and a keyboard. Click **Start** and face your opponent at close range.

| Key | Action |
| --- | --- |
| W A S D or arrow keys | Move |
| J | Light attack |
| K | Kick |
| L | Heavy attack |
| I | Block |

Defeat six robots for 600 points and step through the portal. Level 2 starts with a fresh health bar and score. Clear all three waves to win.

## Gameplay programming

- **Combat.** A short raycast checks whether a robot is in front of the player. Separate cooldowns control the three attacks. Blocking reduces incoming damage by 60%.
- **Enemy behavior.** Street enemies attack in range. In the yard, robots turn toward the player and close the distance. Each wave adds more robots and reduces the time between spawns.
- **Progression.** The wave manager spawns 5, 8 and 12 robots. Victory requires the last robot to be defeated after spawning finishes.
- **Pickups.** Hearts restore full health. The strength boost increases damage by 50% for 25 seconds. Collected items respawn in the yard.

## Credits

Game design and gameplay programming by Tariq Lukis. Music by Tariq Lukis and collaborators. Art, animation, effects and supporting tools include these Unity Asset Store packages.

- [Zombie](https://assetstore.unity.com/packages/3d/characters/humanoids/zombie-30232)
- [SimplePoly City](https://assetstore.unity.com/packages/3d/environments/simplepoly-city-low-poly-assets-58899)
- [Industrial Set](https://assetstore.unity.com/packages/3d/environments/industrial/rpg-fps-game-assets-for-pc-mobile-industrial-set-v2-0-86679)
- [Banana Man](https://assetstore.unity.com/packages/3d/characters/humanoids/banana-man-196830)
- [Gems and Items](https://assetstore.unity.com/packages/3d/props/simple-gems-and-items-ultimate-animated-customizable-pack-73764)
- [Health System Lite](https://assetstore.unity.com/packages/tools/game-toolkits/health-system-lite-health-bar-hitbox-248090)
- [Fighting Motions Vol. 1](https://assetstore.unity.com/packages/3d/animations/fighting-motions-vol-1-76699)
- [Hit Effects](https://assetstore.unity.com/packages/vfx/particles/hit-effects-free-284613)
- [Cartoon FX Remaster](https://assetstore.unity.com/packages/vfx/particles/cartoon-fx-remaster-free-109565)
- [Deadly Kombat](https://assetstore.unity.com/packages/audio/sound-fx/free-deadly-kombat-228835)
- [Zombie Sound Pack](https://assetstore.unity.com/packages/audio/sound-fx/zombie-sound-pack-free-version-124430)
- [Runes and Portals](https://assetstore.unity.com/packages/3d/environments/fantasy/runesandportals-85098)

This repository contains the playable WebGL build, game page and preview. The editable Unity project and source asset packs are kept separately.
