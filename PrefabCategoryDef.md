# PrefabCategoryDef

PrefabCategoryDefs allow you to create new prefab categories. These will get added to the prefab catalog seamlessly. The fields that can be configured in XML are:

* (string) defName: Like any other def in the game. Recommend using a prefix. For example everything in this mod uses "AP_"+whatever.
* (string) label: Like any other def in the game.
* (string) description: This description will appear when the player mouses over the category's icon. Go wild.
* (float) priority: Order in which categories will be displayed on the catalog. Lower numbers mean they appear first. It's a float, not an int!
* (string) icon: The location of the category's icon. Recommended 128x128 pixels. This mod's icons are in UI/Categories (inside the Textures folder)
* (List<string>) modPrerequisites: A list of LOWERCASE packageids of mods needed for this category to be shown

# Example

This is the "Temples" category in Alpha Prefabs. Note how it requires Ideology to be shown at all.

```xml
<AlphaPrefabs.PrefabCategoryDef>
	<defName>AP_Category_Temples</defName>
	<label>temples</label>
	<description>Ideology based structures such as temples, churches, and similar</description>
	<priority>8.75</priority>
	<icon>UI/Categories/AP_Category_Temples</icon>
	<modPrerequisites>
		<li>ludeon.rimworld.ideology</li>
	</modPrerequisites>
</AlphaPrefabs.PrefabCategoryDef>
```