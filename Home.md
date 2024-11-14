# Introduction
Project Fika is a project dedicated to play coop multiplayer with your friends in [Escape From Tarkov](https://escapefromtarkov.com).

The backend infrastructure (characters, inventory, quests, trading, etc.) is handled by the amazing Escape From Tarkov backend server emulator [Single Player Tarkov (SPT)](https://sp-tarkov.com).

## How does Fika work?
- Fika is a combination of a [BepInEx mod](https://github.com/project-fika/Fika-Plugin) and a [SPT plugin](https://github.com/project-fika/Fika-Server)
- Fika uses SPT (with the Fika-Server plugin) as the backend server for matchmaking and other network-related operations
- Fika uses a very efficient P2P-UDP networking for in-game gameplay. While Fika is still in development, the general consensus is that network performance is better than Escape From Tarkov live (provided the host has proper networking capabilities)

## What can Fika do?
- Host your own raid and invite your friends (or play solo)
- Join someone else's raid
- Play together against bots
- Retain character, quest and inventory progression
- Use client/server mods from [SPT](https://hub.sp-tarkov.com/) (some mods are not compatible - see here for the list of incompatible mods)

## What can Fika NOT do?
- Play Escape From Tarkov for free. You must purchase Escape From Tarkov [here](https://www.escapefromtarkov.com/preorder-page/) to use Fika
- PVP against other players. Fika is a COOP mod. If you want to play PVP, just play Escape From Tarkov live.
- Provide a master server for matchmaking. Fika is not a matchmaking service; you can only join raids that are hosted by the players connected to the dedicated server.

# Quick links
- Getting started with Fika - Learn how to install Fika and play with your friends
- Github page - Contribute to Fika
- Fika Discord - Be part of the Fika community

# License
<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" alt="cc by-nc-sa" width="196" height="62" style="float:right">

This project is licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode.en).
- You may only share/create derivatives of Fika as long as proper credits are given and it is not used for commercial purposes.
- You may not monetize your server in terms of payments or donations.
- You may not host massive public servers, Fika is meant for COOP with your friends.
- You may not use Fika's **art assets** that are handcrafted by our developers and artists without permission from the creator.