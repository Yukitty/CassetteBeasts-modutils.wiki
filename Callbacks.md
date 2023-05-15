Sometimes, it's difficult to replace a Scene properly due to lingering references to the original PackedScene floating around in various AutoLoads or class scripts. If you simply want to add, remove, or tweak some small Node or value in a scene when it appears, it may be easier to use a callback and make your changes in a script when the Scene is added to the SceneTree.

## callbacks.connect_class_ready
```GDScript
func connect_class_ready(script: Script, callback_owner: Object, callback_function: String, callback_binds: Array = []) -> void
```

Runs a function when any Node instanced from a given script class enters the `SceneTree` for the first time.
This is useful if multiple scenes contain instances of the same class and you want to change most or all of them.

⚠️ This callback only functions for an exact-match of the class script, not including `extends` or the resource path, and only for `Node` scripts.

Example:
```GDScript
func init_content():
	DLC.mods_by_id.cat_modutils.callbacks.connect_class_ready(EncounterConfig, self, "_on_WarpTarget_ready")

func _on_WarpTarget_ready(scene: Node) -> void:
	print("There's a WarpTarget named " + scene.name + " here!")
```

## callbacks.connect_scene_ready
```GDScript
func connect_scene_ready(scene: String, callback_owner: Object, callback_function: String, callback_binds: Array = []) -> void
```

Runs a function when any Node instanced from a given scene path enters the `SceneTree` for the first time.
This is useful to change a specific `PackedScene` at a known resource path, even if another mod has taken over the path.

Example:
```GDScript
func init_content():
	DLC.mods_by_id.cat_modutils.callbacks.connect_scene_ready("res://world/maps/interiors/GramophoneInterior.tscn", self, "_on_GramophoneCafe_ready")

func _on_GramophoneCafe_ready(scene: Node) -> void:
	print("Entered the Gramophone Café!")
```
