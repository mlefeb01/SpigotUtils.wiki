## Introduction
Minecraft has a fixed number of assets (i.e. - blocks and items) so to create "custom items" (e.g. - vouchers, banknotes, genbuckets, etc.) we must apply metadata to existing items (e.g. - name, lore, nbt, etc.) and then create listeners to identify them. This creates scalability issues as each custom item will require an entry point

## Traditional Approach
As mentioned in the introduction, the traditional approach is to create an entry point for each custom item. Usually, this is fine, but you will likely face performance issues if you have a large number of custom items
![Custom Items Traditional](https://i.imgur.com/qE9djGO.png)

## SpigotUtils Approach
SpigotUtils CustomItem API improves on the traditional approach by providing a single entry point for custom items. All that you as a developer have to do, is extend the AbstractCustomItem class, add your desired functionality to the item, and then register the custom item. The AbstractCustomItem class contains a wide variety of item lifecycle events that will be listened for in this entry point in addition to default settings that can be toggled for enchanting, repairing, crafting, and more
![Custom Items SpigotUtils](https://i.imgur.com/PISEBKL.png)