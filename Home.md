Welcome to the wiki for A Balanced Diet!

## Using Datapacks

A Balanced Diet is configured through data files, managed with food group, diet suite, and item tag files, loaded with a datapack. If you are already familiar with datapacks, I recommend skipping to one of the pages above. If you are unfamiliar with datapacks, the information below will be necessary to configure A Balanced Diet.

For information not covered on this page, I recommend reviewing [the datapacks page](https://minecraft.wiki/w/Data_pack) and [this tutorial](https://minecraft.wiki/w/Tutorial:Creating_a_data_pack) on the Minecraft Wiki.

### Creating a Datapack

Create your root datapack folder and name it anything you'd like. In that folder, create a file named `pack.mcmeta` and put the following text into it:

```json
{
  "pack": {
    "pack_format": 15,
    "description": "put a description here, or not"
  }
}
```

In the folder, create a folder named `data`. All data files should be placed inside a namespace folder inside this data folder. For example, food groups would go in `data/[namespace]/diet/groups/`. The rest of this wiki details how to make each type of A Balanced Diet's data files.

> [!NOTE]
> `[namespace]` should be replaced by the namespace chosen for this portion of the datapack. If this is part of a mod, the namespace is usually the mod ID. If this is part of a user-defined datapack, the namespace can be any lowercase string with no special characters.

The `.mcmeta` file and `.json` files can be opened and edited in any text editor, such as Notepad.

### Activating a Datapack

#### Vanilla Minecraft

In vanilla Minecraft, datapacks are per-world and need to be placed in the `datapacks` folder of a world folder. Find this folder by navigating to your Minecraft root folder and opening the `saves` folder. Select one of your world saves from that, navigate to `datapacks`, and place the datapack folder you made inside. The full path would look something like `[minecraft-root]/saves/[world-name]/datapacks/[datapack-name]`.

The datapacks placed in this folder are enabled by default upon loading the world. After modifying them, reopen the world or run the `/reload` command to load any new changes.

#### Data Loader Mods

Datapacks can be loaded for an entire Minecraft instance using a mod with data loading capabilities, such as [KubeJS](https://modrinth.com/mod/kubejs) or [Open Loader](https://modrinth.com/mod/open-loader). I recommend using one of these options when using A Balanced Diet in a modpack to ensure all players load your configuration automatically.
