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

public void onEntityKill(EntityDeathEventWrapper wrapper) {}

public void onEntityDamage(EntityDamageByEntityEventWrapper wrapper) {}
```

## Additional Settings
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

Each setting relies on a specific lifecycle hook, and choosing to override the settings' respective lifecycle hook will override this setting's behavior regardless of value. You can always call super() in your implementation of the lifecycle hook but it is important to realize this relationship...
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

## Types
![Custom Item Hierarchy](https://i.imgur.com/5QdQmYw.png)\
In addition to the base AbstractCustomItem class, there are currently 4 different subclasses that serve unique purposes.
- CooldownItem (Items that have a single cooldown, applied within the item implementation)
- ConsumableItem (Items that when "used" are consumed)
- ThrowableItem (Items that when "used" launch a projectile, also provides a callback for when that projectile hits)
- UpgradableItem (Items that can be upgraded and have associated data that is meant to persist)

## Examples
A custom item that when consumed (right clicked) will give the player 500 EXP
```
public class ConsumableExample extends AbstractConsumableItem {

    public ConsumableExample() {
        super("exp");
    }

    public ItemStack getItem() {
        final NBTItem nbtItem = new NBTItem(new ItemBuilder(Material.CHEST).name(TextUtils.color("&d&lEXP Chest")).lore(TextUtils.color("&fRight click for 500 EXP")).build());
        applyIdentifierTag(nbtItem);
        return nbtItem.getItem();
    }

    @Override
    public void onItemConsume(Player player) {
        player.giveExp( 500);
    }

    @Override
    public int getCooldownInSeconds() {
        // cooldown < 0 means disabled
        return 0;
    }

    @Override
    public String getCooldownMessage() {
        // cooldown disabled, unnecessary
        return null;
    }

}
```

A custom item that when right clicked will launch a projectile that if it hits an entity will cause the player/hit-entity to swap locations
```
public class ThrowableExample extends AbstractThrowableItem {

    public ThrowableExample() {
        super("switcher", Snowball.class);
    }

    public ItemStack getItem() {
        final NBTItem nbtItem = new NBTItem(new ItemBuilder(Material.SNOW_BALL)
                .name(TextUtils.color("&e&lSwitcher"))
                .lore(TextUtils.color("&fThrow at an entity to switch locations"))
                .glow(true)
                .build()
        );
        applyIdentifierTag(nbtItem);
        return nbtItem.getItem();
    }

    @Override
    public void onHit(Projectile projectile, Entity entity) {
        if (entity == null) {
            return;
        }

        final Player shooter = (Player) projectile.getShooter();
        final Location playerLoc = shooter.getLocation();

        shooter.teleport(entity.getLocation());
        entity.teleport(playerLoc);
    }

    @Override
    public int getCooldownInSeconds() {
        return 5;
    }

    @Override
    public String getCooldownMessage() {
        return TextUtils.color("&cYou can't use another switcher for %remaining%");
    }

}
```