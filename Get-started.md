# Get started with CitizensText
## Installation
You must first download [Citizens](https://www.spigotmc.org/resources/citizens.13811/) (to download it for free, go [here](https://ci.citizensnpcs.co/job/Citizens2/)).

Then, download CitizensText from the [SpigotMC page](https://www.spigotmc.org/resources/citizenstext.40107/) or the [GitHub releases page](https://github.com/SkytAsul/CitizensText/releases) (which provides pre-releases).

Now, simply put the two JAR files into your server's _plugins_ folder, and restart it.

## Configuration
You can change the default behaviors of CitizensText through the config file, created after first launch: `/plugins/CitizensText/config.yml`.

Seek more help on [this page](https://github.com/SkytAsul/CitizensText/wiki/Configuration).

## First NPC
### NPC creation
To make a NPC talk using CitizensText, you first have to create one. Use `/npc create <npc name>` to create one, and then use the other `/npc` commands to customize it (`/npc type`, `/npc skin`...).

If you want to use a previously created NPC, select it using `/npc select` while looking at it.

### Messages
_For further informations, go to the advanced command reference here (page in writing)._

To add messages to a NPC, use `/text add <your message here>` for every line of message you want. You can see a list of added messages (and their IDs) by using `/text list`, and insert/remove messages using `/text insert` or `/text remove`.

You can also change text options for this NPC, in example `/text repeat` to make so that the NPC cannot give its speech more than once per player.

To add commands to specific messages, use `/text cmd <message id> add <your command, without />`. You can also make it ran by the console by using `/text cmd <message id> console`.