# How does Fika work?

Fika is an unofficial mod for SPT. Many features, such as profiles, characters, hideouts, inventory, quests, and trading, are provided by SPT itself. 

Project Fika builds on this by offering a lobby interface for joining other players' raids and provide in-game networking capabilities, along with additional features that do not alter the standard Escape from Tarkov experience by default.

It goes without saying that SPT is a mandatory requirement for Fika.

# Specifications
- Fika is a combination of a [BepInEx mod](https://github.com/project-fika/Fika-Plugin) and a [SPT plugin](https://github.com/project-fika/Fika-Server)
- Fika uses SPT (with the Fika-Server plugin) as the backend server for lobbies and other network-related operations
- Fika uses an efficient P2P-UDP networking for in-game gameplay. While Fika is still in development, the general consensus is that network performance is better than Escape From Tarkov live (provided the host has proper networking capabilities)

# Features
- Host your own backend server.
- Create your own raid (or play solo).
- Join someone else's raid.
- Play together against bots, share items, progress quests together in the same raid.
- Preserve character, quest, inventory, and hideout progression.
- Use client/server mods from [SPT](https://hub.sp-tarkov.com/) (some mods are not compatible - see here for the list of incompatible mods).

# Limitations
- You cannot play SPT/Fika without owning a legitimate copy of Escape From Tarkov. You will be banned if you're caught.
- There is practically no protection against abuse or cheating. Fika is designed to be played with trusted friends. Hosting a public server is strongly discouraged.
- Only one raid active at a time. There are some underlying issues with the backend server that may corrupt your profile when two or more raids are active at the same time.
- Fika does not include any PvP mechanisms, as supporting PvP is not the goal of this project.
- Fika does not offer a global matchmaking service. Only players connected to your server can create or join raids.
- Some SPT mods are incompatible with Fika. SPT mods are typically designed for a standard SPT installation, which does not include multiplayer functionality. It is the responsibility of the mod's author to make their mod compatible with Fika if they choose to do so.