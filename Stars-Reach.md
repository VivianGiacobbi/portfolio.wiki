![Stars Reach Official Banner Art](https://i.imgur.com/CUXT4tb.jpeg)
As technical designer at Playable Worlds, my primary role was to design, implement, iterate on, and document core features of the in-development simulation MMO [Stars Reach](https://starsreach.com/) using both Unity and our proprietary TypeScript engine. Working as a designer, a programmer, and a product owner on major features, I spent most of my days iterating on player-facing content and sticking to our core mission: finding fun!

&emsp;

&emsp;

&emsp;

<center>
  <img src="https://i.imgur.com/orjcQFH.png" alt="Core Combat">
</center>

As technical designer, I led development on Stars Reach's core combat functionality, taking inspiration from fast-action arcade games of the 1980s and 1990s. Player characters can freely run, fly, and dodge to counter enemies, and are rewarded for skillful play. However, we also took care to balance for more casual players, with homing and AOE weapons to reward less precise playstyles. I also personally owned and created the powerups system (below), resource tables, and item collection to highlight and reward active gameplay.

https://github.com/VivianGiacobbi/portfolio/assets/57081585/389beff2-fec2-4247-a975-a09356e8b4b1

https://github.com/VivianGiacobbi/portfolio/assets/57081585/aaf8578c-ba27-45d4-ad2a-f31c346caebd

&emsp;

&emsp;

&emsp;

<center>
  <img src="https://i.imgur.com/nkb8Zkk.png" alt="Boss Encounters">
</center>

To fulfill Stars Reach's mission statement of "the most living world in gaming", I experimented with classic raid boss mechanics within our procedural creature generation. Not only do the enemy spawners act to sustain the ecology of a world by creating new inhabitants, they also fulfill that itch of challenging impossible odds. Players must discover them, fend off guarding sentries, and coordinate to hack outlying weak points that power their shields. I built these bosses with accessible data knobs and difficulty options like variable hack points and cloaking behavior so designers could quickly tune and test various iterations 

<video height="800" autoplay muted>
  <source src="https://github.com/VivianGiacobbi/portfolio/blob/82e45f665d7b8f759e0d21c76b62222c10c7673f/giacobbi_vid_spawners.mp4" type="video/mp4">
</video> 

&emsp;

&emsp;

&emsp;

<center>
  <img src="https://i.imgur.com/SlVLEZK.png" alt="Crafting">
</center>

Resource collection and crafting are core tenants of Stars Reach; nearly every surface and object in the world is harvestable for resources. Leveraging our proprietary world simulation, I created player harvesting tools to tunnel through the world and terraform planets to the players' whims.

https://github.com/VivianGiacobbi/portfolio/assets/57081585/f962a5a0-8318-42ca-945a-34e2b95de8ec

https://github.com/VivianGiacobbi/portfolio/assets/57081585/5696ce2c-34fc-41bd-a5c3-b518eb978302

Our simulated world allows players to harvest props, which share resource tags with terrain to make them as reactive to player actions. My work on simulated tree growth allows tree props to evolve from seedling to sapling to mature adult, spread new saplings at maturity, and be harvested for wood with another player tool.

https://github.com/VivianGiacobbi/portfolio/assets/57081585/450e6cfe-34b8-44b2-b0e8-370d6cc6b31b

I also assisted in designing the crafting interface from its initial spec all the way to player-facing gameplay script. All materials that the player collects can be used in a crafting system to provide them stronger tools and collectables sustain them in combat.

https://github.com/VivianGiacobbi/portfolio/assets/57081585/babd0fab-dac3-4066-b644-c15f908f484b

&emsp;

&emsp;

&emsp;

<center>
  <img src="https://i.imgur.com/rbABUNg.png" alt="Dev Tooling">
</center>

Below is in-engine developer tooling I created in order to debug enemy aggression. I wanted to provide other developers easy visibility on how enemies make combat choices, and this tool shows the player's position in an enemy's list of threats, as well as the distance and idle period remaining for a player to be completely dropped from enemy aggro.

https://github.com/VivianGiacobbi/portfolio/assets/57081585/caf2ebe3-7d56-4a19-b140-2f51b69cd58c

&emsp;

&emsp;

&emsp;

<center>
  <img src="https://i.imgur.com/aTL1vkU.png" alt="Design Documentation">
</center>

Although I worked in a technical position at Playable Worlds, I'm a trained designer and leveraged these skills when speccing out major system. I created this flow chart diagram to update and refine our game's core character controllers, tracking all transitions and available actions in our main game states.

[![Design Document](https://i.imgur.com/fjHJhLF.png)](https://github.com/VivianGiacobbi/portfolio/blob/5aa8218518b3b90f0593f90307d6319546edd687/giacobbi_diagram_movement.pdf)