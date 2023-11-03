# PrefabDef

PrefabDefs link everything together. The fields that can be configured in XML are:

* (string) defName: Like any other def in the game. Recommend using a prefix. For example everything in this mod uses "AP_"+whatever.
* (string) label: Like any other def in the game. Label will only appear on the individual prefab listing, and on mouseover. The names that appear when the player clicks on a category are controlled by: 
* (string) shortLabel: This one
* (string) labelForDefaultVariation: This third label is what will appear on the "Order" button in case the prefab has variations.
* (string) description: This description will appear when the player mouses over the prefab's icon, and also on the detailed prefab info.
* (string) detailedImage: These are the preview images that the player can look at to see what comes inside the prefab item. detailedImage is also scaled and cut to work as the prefab's icon when the player clicks on a category.
* (string) author: In case you have contributors to your mod and you want to give credit inside each prefab.
* (float) priority: Order in which prefabs will be displayed on the catalog. Lower numbers mean they appear first. It's a float, not an int!
* (PrefabCategoryDef) category: The [PrefabCategoryDef](https://github.com/juanosarg/AlphaPrefabs/wiki/PrefabCategoryDef) this PrefabDef is assigned to 
* (List<PrefabCategoryDef>) categories: Alternatively, it can have several categories.
* (KCSG.StructureLayoutDef) layout: a Layout for this prefab, which was created via [KCSG](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Exporting-buildings)
* (float) marketvalue: Total value (in silver) you want the prefab to have. There is a Dev Mode command to calculate this, taking into account materials needed for each individual item inside and so on. The prefab will be on sale in-game for 60% of the price you set here.
* (List<ResearchProjectDef>) researchPrerequisites: A list of research projects the prefab will need to be built. If this isn't set, prefabs would give players access to buildings they shouldn't be able to build yet. There is however a mod option to toggle this, but it should be up to the players. There is a Dev Mode command to calculate these. NOTE: if you want to add modded research projects here, I recommend you add them via XPATH patch.
* (List<string>) modPrerequisites: A list of LOWERCASE packageids of mods needed for this prefab to be shown.
* (List<string>) suggestedMods: A list of plain mod names (no packageid needed, just write whatever) to suggest to the player.
* (List<LayoutVariationsWithName>) variations: Prefab [variations](https://github.com/juanosarg/AlphaPrefabs/wiki/LayoutVariationsWithName) require their own explanation

# Example

This is the Small tavern with brewing room prefab in Alpha Prefabs. 

```xml
<AlphaPrefabs.PrefabDef>
	<defName>AP_Prefab_Eating_2</defName>
	<label>small tavern with brewing room</label>
	<shortLabel>small tavern</shortLabel>
	<description>A small sized tavern with sitting space for 12 guests, plus a kitchen and a dark room for brewing vodka, whiskey, tequila and gin.</description>
	<priority>3</priority>
	<category>AP_Category_Eating</category>
	<detailedImage>UI/Prefabs_Preview/AP_Prefab_Eating_2_Preview</detailedImage>
	<layout>AP_Prefab_Eating_2</layout>
	<marketvalue>4340</marketvalue>
	<researchPrerequisites>
		<li>Stonecutting</li>
		<li>CarpetMaking</li>
		<li>ComplexFurniture</li>
		<li>Electricity</li>
	</researchPrerequisites>
	<suggestedMods>
		<li>Vanilla Furniture Expanded: Props</li>
		<li>Vanilla Furniture Expanded: Core</li>
	</suggestedMods>
	<modPrerequisites>
		<li>vanillaexpanded.vbrewe</li>
	</modPrerequisites>
</AlphaPrefabs.PrefabDef>
```