Mod Club Station is a new fast travel destination Magikrab will make available once any other mod uses it. In future versions Mod Club Station will provide centralized access to new mod locations (new islands, new dungeons, etc.), but in the currently released prototype it can populate itself with NPCs and NPC shops from multiple external mods with an automatic interface.

## world.NPCMode
```GDScript
# This enum may be subject to change in future versions.
# Please reference it by name instead of number.
enum NPCMode {
	ANY_IDLE, # Standing, sitting, or walking
	STANDING, # Standing around
	BENCH, # Sitting on a bench
	WALKING, # Not implemented yet, DO NOT USE.
	SHOP, # Running a randomly selected market stall
	SHOP_FULL, # Running a custom market stall included in the NPC scene
}
```
The mode of use for NPCs added to Mod Club Station.

## world.add_modclub_npc
```GDScript
func add_modclub_npc(scene: PackedScene, mode: NPCMode = NPCMode.ANY_IDLE) -> void
```
Call this with your NPC scene to add it to Mod Club Station. The scene will be instanced and placed automatically based on the NPCMode passed to it.

Example:
```GDScript
func init_content():
	var modutils: ContentInfo = DLC.mods_by_id.cat_modutils
	modutils.world.add_modclub_npc(preload("MyShop.tscn"), modutils.world.NPCMode.SHOP)
```

## world.add_modclub_destination
```GDScript
func add_modclub_destination(name: String, warp_target_scene: String, warp_target_name: String, warp_target_chunk: Vector2 = Vector2.ZERO, flags: Array = []) -> void
```
Calling this with the location name, scene resource path, and `WarpTarget` node name (typically `Entrance`, `EntranceWarp`, or `PlatformD`) of your custom mod maps will add them to Redkrab's list of available "adventure" destinations. You may build a custom dungeon, a friendly town, or even an entire island, and make it readily accessible this way without disrupting the vanilla game.

Using Redkrab to access mod locations automatically adds a convenient "Return to Mod Club Station" button to the overworld pause menu, so that your mod may replace the pause map completely and not have to worry about adding a fast travel destination to return to vanilla locations.
