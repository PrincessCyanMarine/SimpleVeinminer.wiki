Simple veinminer allows you to create a whitelist or blacklist of what blocks can be veinmined

##### PS: If you are on creative mode and _"Ignore restricions when on creative mode"_ is **on**, the whitelist/blacklist is ignored

# IDs and Tags

If you aren't sure on what a block's ID and Tags are, you can find them on the right side of the F3 menu

![Looking at a lapis block with the f3 menu open](./assets/f3_menu.png)

[More on tags](https://minecraft.fandom.com/wiki/Tag)

# Using Cloth Config and mod menu

Open the mod list and look for _"Cyan's Simple Veinminer"_

![](./assets/mod_menu.png)

Open configs

![](./assets/ConfigMenuButton.png)

Go to the _"Restrictions"_ tab and open the _"Whitelist/Blacklist"_ submenu

![](./assets/Whitelist_Blacklist.png)

There are two options, _"Mode"_ and _"List"_

Clicking on the mode selection will open a dropdown menu with 3 options: _"NONE"_, _"WHITELIST"_, and _"BLACKLIST"_

![](./assets/mode_selection.png)

Clicking on the arrow besides "List" will expand a list of blacklisted/whitelisted blocks (will be ignored if mode is set to _NONE_)

![](./assets/ListExpand.png)

To add a new Block/Tag, click on the **plus shapped** _"Insert new"_ button

This will create an empty line at the end of the list

![](./assets/Insert_new.png)

Change this line to whatever [ID or Tag](#IDs_abd_Tags) you want to blacklist/whitelist

To remove something from the list, select what you want to remove and click on the **minus shapped** _"Delete Selected"_ button

![](./assets/DeleteSelected.png)

# Manually

Go to your config folder and look for a file called simple_veinminer.conf

![A file called simple_veinminer.conf](./assets/simple_veinminer_conf.png)

Open it and look for where it says _"restricionList"_

There will be 2 options _"list"_ and _"listType"_

> ## listType
>
> This option accepts the values _"NONE"_, _"WHITELIST"_ or _"BLACKLIST"_

> ## list
>
> Write the tags or ids of the blocks you want to blacklist/whitelist, between quotes and separated by commas
>
> For example, a list including cobblestone, dirt and all logs would be "minecraft:cobblestone", "minecraft:dirt", "#minecraft:logs"

You can see a block's id and tags on the f3 menu

# Examples

## Only allow ores to be veinmined

### Cloth Config

![](./assets/OnlyOres.png)

### Manually

```json
    list=[
        "#c:ores"
    ]
    listType=WHITELIST
```

## Blacklist stones and dirts

### Cloth Config

![](./assets/BlacklistStoneAndDirt.png)

### Manually

```json
    list=[
        "#minecraft:dirt",
        "#minecraft:base_stone_overworld"
    ]
    listType=BLACKLIST
```
