WorldEdit has its own Player and World classes which will be needed for some methods.

Getting the WE World object:
```
WorldEdit.getInstance().getServer().getWorlds();
// Or for Bukkit specifically
BukkitUtil.getLocalWorld(bukkitWorld);
```

Getting the player

```
// Bukkit
WorldEditPlugin worldEdit = (WorldEditPlugin) Bukkit.getServer().getPluginManager().getPlugin("WorldEdit");
worldedit.wrapPlayer(bukkitPlayer);
// Forge
ForgeWorldEdit.inst.wrap(entityPlayer);
// Alternative with FAWE
FawePlayer.wrap(uuid or username or actor or player object here).getPlayer();
```

For use async see e.g. `PlayerWrapper.wrap(player)`

* [PlayerWrapper (WorldEdit Player)](https://github.com/nik2143/FastAsyncWorldedit-Legacy/blob/master/core/src/main/java/com/boydti/fawe/wrappers/PlayerWrapper.java)
* [WorldWrapper (WorldEdit World)](https://github.com/nik2143/FastAsyncWorldedit-Legacy/blob/master/core/src/main/java/com/boydti/fawe/wrappers/WorldWrapper.java)