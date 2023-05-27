Mod Club Station is a new fast travel destination Magikrab will make available once any other loaded mod adds content to it. Mod Club Station can host custom NPCs and maps, including custom quests, dungeons, partners, and shops, sourced from every mod that adds content to it. New locations can be accessed through a friendly new "Redkrab" NPC, who acts as the fast travel agent to exclusive Mod Club Station content.

A fully featured demo mod will be uploaded soon.

# Required Mod Utils version

The current version of Mod Club Station was made available in Mod Utils version code 5. You can use your mod's `ContentInfo` script to test for the appropriate Mod Utils version and react accordingly.

Example:
```GDScript
func init_content() -> void:
	assert(DLC.has_mod("cat_modutils", 5))
	if not DLC.has_mod("cat_modutils", 5):
		OS.alert("Required mod dependency \"Mod Utils\" is missing or needs to be updated.", "Missing dependency!")
		return
```
Note that the `assert` function only takes effect when running from the Editor, not the Release build of the game.

# The MODUTILS table

To add content to Mod Club Station, you must add a `MODUTILS` Dictionary to your mod's `ContentInfo` script, or if your mod already uses one, add a new `world` section to it.

Example:
```GDScript
const MODUTILS = {
	"world": {
		"modclub_destinations": [
			{
				"name": "YOURMOD_REGION_NAME_DUNGEON", # Location name (translation key)
				"warp_target_scene": "res://mods/your_mod_id/Dungeon.tscn", # Map file
				"warp_target_chunk": Vector2(0, 0), # Streaming level chunk (Optional!)
				"warp_target_name": "EntranceWarp", # WarpTarget Node (Optional!)
				"flags": [], # Required flag to access (Optional!) ANY flag in this Array will enable it
			},
		],
		"modclub_population": [
			{
				"scene": "res://mods/your_mod_id/ModClubNPC.tscn", # NPC scene path
				"mode": "any idle", # NPC mode from enum (Optional!) See NPC Modes below
				"chance": 1.0, # Spawn chance (Optional!) Refreshes every time the station is entered
				"flags": [], # Required flag to spawn (Optional!) ANY flag in this Array will enable it
			},
		],
	},
}
```

# Population

The population definitions control which NPC scenes will randomly spawn around Mod Club Station to populate it every time the scene is entered.

## NPC Modes

Mod Club Station currently supports the following values for the `mode` value in `modclub_population` entries:
* `"any idle"` Choose any normal (non-shop) NPC mode at random. This is the default value.
* `"standing"` Standing around against a random wall.
* `"bench"` Sitting on a bench.
* `"shop"` Running a shop stall in the midway. One will be selected at random from the Harbourtown Marketplace and spawned along with this NPC. Your NPC is expected to include appropriate interaction behaviors to open the shop interface yourself.
* `"shop full"` Running a shop stall in the midway. The stall geometry is expected to be included in the NPC's scene, and will not be spawned separately.

## ConditionalLayer support

If you'd like your NPCs to use complex flags like quest completion to appear or disappear as appropriate, Mod Club Station has special processing in place to handle `ConditionalLayer` nodes. Simply use any `BaseConditionalLayer`-derived Node as the scene root and instance your `HumanNPC` or `NPC` inside of it, then set up the rest of the scene as normal. When the NPC is spawned by Mod Club Station, the `ConditionalLayer` will be removed, leaving your NPC unwrapped in its place. If the `ConditionalLayer` fails, the NPC will be fully skipped and not consume any of the limited available character slots in the scene.

# Destinations

The destination definitions control which teleport locations show up in Redkrab's "adventure" menu. Any valid world map scene may be provided here to make it accessible in a fun, consolidated, and mostly lore-friendly way from Mod Club Station.

Using Redkrab to access mod locations will automatically add a convenient "Return to Mod Club Station" button to the overworld pause menu, so that your mod may replace the pause map completely and not have to worry about inconveniencing the player's return to vanilla content.

## Blacklisting persistence

By default, Cassette Beasts will attempt to keep the current state of physics props in all maps. Normally, caves and dungeons are exempt from this behavior so that if a physics puzzle breaks, the player can simply leave the room and return to reset it. If your mod provides new dungeon-like areas to Mod Club Station, it is therefore highly recommended to add your mod folder (or dungeon sub-folder) to this blacklist as well.

Example:
```GDScript
func init_content() -> void:
	SceneManager.PRESERVABLE_SCENE_BLACKLIST.push_back("res://mods/your_mod_id/")
```

## Using Redkrab to Return

In addition to the pause menu "Return to Mod Club Station" button which may be activated from anywhere, you may optionally choose to build a "Platform D" somewhere in your mod map, and spawn Redkrab there to take the player home. The specific NPC scene Mod Utils provides for this purpose is located at `res://mods/cat_modutils/world/RedkrabReturn.tscn`

If a "Wired Door" Node is provided in the NPC properties (it's the last property in the "Script Variables" section), the door will open when the player has selected to travel. Reference Mod Club Station itself or any Magikrab in the vanilla game to see how this is normally set up.