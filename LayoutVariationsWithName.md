# LayoutVariationsWithName

Prefabs are not necessarily limited to a single Layout, allowing you for example to have:

1. Prefabs that can be offered in 4 rotations. KCSG doesn't let you (yet) rotate layouts, so you can make 4 different layouts and link them all on the same prefab
2. Prefabs that have, for example, a variation using only vanilla items, and a variation using Vanilla Nutrient Paste Expanded items

LayoutVariationsWithName is used on a PrefabDef to specify these variations. The fields that can be configured in XML are:

* (string) name: Can be whatever you want. This name will display in the "Order" prefab button
* (StructureLayoutDef) layoutVariation: a Layout for this variation, which was created via [KCSG](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Exporting-buildings)
* (List string) modPrerequisites: A list of LOWERCASE packageids of mods needed for this variation to be shown.

# Example

Two examples here. The first one corresponds to the first case we mentioned, a prefab that needs to have four orientations, and each orientation is offered as a variation:

```xml
<AlphaPrefabs.PrefabDef>
	<defName>AP_Prefab_MultiEntrance</defName>
	<label>base multi-entrance</label>
	<shortLabel>base multi-entrance</shortLabel>
	<description>A multi-door base entrance designed to slow down attackers.</description>
	<priority>51</priority>
	<labelForDefaultVariation>Facing South</labelForDefaultVariation>
	<detailedImage>UI/Prefabs_Preview/AP_Prefab_MultiEntrance_Preview</detailedImage>
	<category>AP_Category_Military</category>
	<layout>AP_Prefab_MultiEntrance</layout>
	<author>Heretic</author>
	<marketvalue>1938</marketvalue>
	<researchPrerequisites>
		<li>Stonecutting</li>
	</researchPrerequisites>
	<variations>
		<li>
			<name>Facing North</name>
			<layoutVariation>AP_Prefab_MultiEntrance_North</layoutVariation>
		</li>
		<li>
			<name>Facing West</name>
			<layoutVariation>AP_Prefab_MultiEntrance_West</layoutVariation>
		</li>
		<li>
			<name>Facing East</name>
			<layoutVariation>AP_Prefab_MultiEntrance_East</layoutVariation>
		</li>
	</variations>
</AlphaPrefabs.PrefabDef>
```

The second example corresponds to the second use case, a prefab that has a variation adding objects from other mods. The variation to the brewery will only be offered if the player has VE Medieval and Vikings:

```xml
<AlphaPrefabs.PrefabDef>
	<defName>AP_Prefab_LargeBrewery</defName>
	<label>large brewery</label>
	<shortLabel>large brewery</shortLabel>
	<description>A large sized brewery with a brewery room as well as brewing stations for tequila, vodka, whiskey, gin and ambrandy, as well as ample storage space for the finished liquors. If you have VE Medieval and Vikings you'll also get access to a bigger prefab with wine and mead brewing rooms.</description>
	<priority>3.5</priority>
	<labelForDefaultVariation>VE Brewing only</labelForDefaultVariation>
	<category>AP_Category_Eating</category>
	<author>Kolopo</author>
	<detailedImage>UI/Prefabs_Preview/AP_Prefab_LargeBrewery_Preview</detailedImage>
	<layout>AP_Prefab_LargeBrewery</layout>
	<marketvalue>8199</marketvalue>
	<researchPrerequisites>
		<li>Stonecutting</li>
		<li>ComplexFurniture</li>
		<li>Brewing</li>
		<li>AirConditioning</li>
		<li>Electricity</li>
	</researchPrerequisites>
		
	<suggestedMods>
		<li>Vanilla Furniture Expanded: Props</li>
	</suggestedMods>
	<modPrerequisites>
		<li>vanillaexpanded.vbrewe</li>
	</modPrerequisites>
	<variations>
		<li>
			<name>VE Brewing + Medieval + Vikings</name>
			<layoutVariation>AP_Prefab_LargeBrewery_Expanded</layoutVariation>
			<modPrerequisites>
				<li>oskarpotocki.vfe.vikings</li>
				<li>oskarpotocki.vanillafactionsexpanded.medievalmodule</li>
			</modPrerequisites>
		</li>
	</variations>
</AlphaPrefabs.PrefabDef>
```