Welcome to the Alpha Prefabs wiki!

![](https://github.com/juanosarg/AlphaPrefabs/blob/main/About/preview.png)

It is very simple to add prefabs to this mod, as most of it is defined via XML

# How do I add a prefab?

First of all, you'll need to add this mod as a dependency to yours. You do this by adding this to your mod's about.xml file:

```xml
<modDependencies>
  <li>
    <packageId>Sarg.AlphaPrefabs</packageId>
    <displayName>Alpha Prefabs</displayName>  
    <downloadUrl>https://github.com/juanosarg/AlphaPrefabs/releases</downloadUrl>
  </li>
</modDependencies>
```

It is also recommended that you add it in Steam workshop to your list of Required Items.

# That's obvious! What then?

Well, then you need to understand how the prefabs are structured. Basically, you'll have five things:

- A prefab category. The mod includes 15 categories, but you can add your own
- A layout for the prefab
- Symbols for the objects stored in the prefab
- The prefab itself
- A pretty preview image

# Step by step

1- First of all, you will need to create the structure that will be "stored" as a prefab. I recommend not mixing more than two mods on each structure, as otherwise very few players will actually see it in-game. I also recommend using dev mode, unless you are insane.

2- You will then use the KCSG system, which is part of the VE Framework, to export that structure's layout and symbols. KCSG has its own detailed wiki, which can be found [here](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Exporting-buildings). We will not go over all the details, just that in the end you'll have a KCSG.StructureLayoutDef and probably a bunch of KCSG.SymbolDef. These are XML files that will be part of your mod. Here for example they are stored in LayoutDefs and SymbolDefs folders

![Folders inside the Defs folder](https://i.imgur.com/cc9Rpel.png)

***

![Individual XML files inside the LayoutDefs folder](https://i.imgur.com/1dcnabD.png)

3- At this point, you can create in-game a screenshot to edit it into a preview image for the prefab. Note that these images are BY FAR the highest impact the mod will have on game performance (during game loading, in this case), as they add up. For that reason I keep them quite small, and they are stretched inside the game. I also tinify them to make them occupy less disk space. You can use [https://tinypng.com/](https://tinypng.com/) for that. The preview images are stored in your mod's Textures folder. In Alpha Prefabs they are in Textures/UI/Prefabs_Preview

![Example](https://i.imgur.com/zzwE6D3.png)

4- Regarding categories, it's a pretty simple custom def. You can see all its fields [here](https://github.com/juanosarg/AlphaPrefabs/wiki/PrefabCategoryDef), with examples.

5- Finally, you can create the PrefabDefs that link all of that together. You can see all its fields [here](https://github.com/juanosarg/AlphaPrefabs/wiki/PrefabDef), with examples.

