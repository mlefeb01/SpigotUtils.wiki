## Introduction
Minecraft has a fixed number of assets (i.e. - blocks and items) so to create "custom items" (e.g. - vouchers, banknotes, genbuckets, etc.) we must apply metadata to existing items (e.g. - name, lore, nbt, etc.) and then create listeners to identify them. This creates scalability issues as each custom item will require an entry point

## Traditional Approach
As mentioned in the introduction, the traditional approach is to create an entry point for each custom item. Usually, this is fine, but you will likely face performance issues if you have a large number of custom items
![Custom Items Traditional](https://i.imgur.com/qE9djGO.png)

## SpigotUtils Approach
SpigotUtils CustomItem API improves on the traditional approach by providing a single entry point for custom items. This single entry point will yield relatively significant performance gains. All that you as a developer have to do, is extend the AbstractCustomItem class, add your desired functionality to the item, and then register the custom item. The AbstractCustomItem class contains a wide variety of item lifecycle events that will be listened for in this entry point in addition to default settings that can be toggled for enchanting, repairing, crafting, and more
![Custom Items SpigotUtils](https://i.imgur.com/PISEBKL.png)

## Lifecycle Events
To add functionality to your item, all you have to do is override one of the various lifecycle events in the AbstractCustomItem class and add your code...
```
public void onBlockBreak(BlockBreakEventWrapper wrapper) {}

public void onItemEnchant(EnchantItemEventWrapper wrapper) {}

public void onItemMerge(ItemMergeEventWrapper wrapper) {}

public void onItemDespawn(ItemDespawnEventWrapper wrapper) {}

public void onPlayerJoin(PlayerJoinEventWrapper wrapper) {}

public void onPlayerQuit(PlayerQuitEventWrapper wrapper) {}

public void onPlayerDeath(PlayerDeathEventWrapper wrapper) {}

public void onFurnaceBurn(FurnaceBurnEventWrapper wrapper) {}

public void onHopperPickup(InventoryPickupItemEventWrapper wrapper) {}

public void onPlayerItemDrop(PlayerDropItemEventWrapper wrapper) {}

public void onPlayerItemBreak(PlayerItemBreakEventWrapper wrapper) {}

public void onPlayerItemDamage(PlayerItemDamageEventWrapper wrapper) {}

public void onPlayerItemHeld(PlayerItemHeldEventWrapper wrapper) {}

public void onPlayerItemPickup(PlayerPickupItemEventWrapper wrapper) {}

public void onPlayerSneak(PlayerToggleSneakEventWrapper wrapper) {}

public void onPlayerInteract(PlayerInteractEventWrapper wrapper) {}

public void onItemDamage(EntityDamageEventWrapper wrapper) {}

public void onItemCraft(PrepareItemCraftEventWrapper wrapper) {}

public void onItemRepair(AnvilEventWrapper wrapper) {}
```

## Default Settings
In addition to the numerous lifecycle hooks, AbstractCustomItems have the option to easily toggle certain item functionality: enchanting the item, using the item as fuel in a furnace, if the item can be burned, if the item can be used in an anvil, if the item can be used in a crafting recipe, and if the item can be collected by hoppers. 

By default, custom items have enchanting, repairing, used as fuel, and used as recipe items disabled. You can toggle any of these settings by overriding the following methods...
```
public boolean isEnchantable() {
    return false;
}

public boolean isBurnable() {
    return true;
}

public boolean isFuel() {
    return false;
}
	
public boolean isRepairable() {
    return false;
}

public boolean isRecipeItem() {
    return false;
}

public boolean isHopperCollectible() {
    return true;
}
```

## Lifecycle Events & Default Settings
Each default setting relies on a specific lifecycle hook, and choosing to override the default settings' respective lifecycle hook will override this default setting behavior regardless of value. You can always call super() in your implementation of the lifecycle hook but it is important to realize this relationship...
```
public boolean isEnchantable() {}
public void onItemEnchant(EnchantItemEventWrapper wrapper) {}

public boolean isBurnable() {}
public void onItemDamage(EntityDamageEventWrapper wrapper) {}

public boolean isFuel() {}
public void onFurnaceBurn(FurnaceBurnEventWrapper wrapper) {}

public boolean isRepairable() {}
public void onItemRepair(AnvilEventWrapper wrapper) {}

public boolean isRecipeItem() {}
public void onItemRepair(AnvilEventWrapper wrapper) {}

public boolean isHopperCollectible() {}
public void onHopperPickup(InventoryPickupItemEventWrapper wrapper) {}
```

## Example
In this example, we will create a custom item that when right-clicked, will consume the item and give the player 500 exp.

First, we must create a new class and extend AbstractCustomItem. Inside of the class, we must provide an identifier for this item to the super constructor, and then create a method to get the custom item as an ItemStack (make sure you apply the identifier tag to the item). After that, we can add any functionality we please through the different lifecycle hooks...
```
public class MyCustomItem extends AbstractCustomItem {

    public MyCustomItem() {
        super("example");
    }

    public ItemStack getItem() {
        final NBTItem nbtItem = new NBTItem(new ItemBuilder(Material.DIAMOND).name("A very special diamond").glow(true).build());
        applyIdentifierTag(nbtItem);
        return nbtItem.getItem();
    }

    @Override
    public void onPlayerInteract(PlayerInteractEventWrapper wrapper) {
        final PlayerInteractEvent event = wrapper.getEvent();

        final Action action = event.getAction();
        if (action != Action.RIGHT_CLICK_BLOCK && action != Action.RIGHT_CLICK_AIR) {
            return;
        }

        final Player player = event.getPlayer();
        player.setExp(player.getExp() + 500);
        player.playSound(player.getLocation(), Sound.EXPLODE, 1f, 5f);

        final ItemStack item = player.getItemInHand();
        if (item.getAmount() == 1) {
            player.setItemInHand(null);
        } else {
            item.setAmount(item.getAmount() - 1);
        }
    }

}
```

Lastly, you must register the custom item. You can do this in one of two ways. You can either get the SpigotUtils instance and register the custom item, or you can directly register the custom item through the CustomItemRegistry...
```
SpigotUtils.getInstance().registerCustomItem(new MyCustomItem())

CustomItemRegistry.registerCustomItem(new MyCustomItem())
```