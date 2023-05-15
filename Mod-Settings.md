Mod Utils includes a new tab in the standard Settings window, labelled "Mods".
If your mod has any settings you'd like to make easily configurable, they can show up here!

This menu is currently completely data-driven, so instead of putting code in the `init_content` function, we'll be making a table and variables above it. When changes are applied in the menu, the variables in your mod script will be changed to match, and they'll even be saved automatically to a special `mod_settings.cfg` file and restored the next time your mod loads!

Example:
```GDScript
var setting_toggle_test: bool = false
var setting_options_test: int = 0
var setting_slider_test: float = 0.5
var setting_volume_test: float = 1.0

const MODUTILS: Dictionary = {
	"settings": [
		{
			"property": "setting_toggle_test",
			"type": "toggle",
			"label": "Toggle test",
		},
		{
			"property": "setting_options_test",
			"type": "options",
			"label": "Multiple choice",
			"values": [
				0,
				1,
				2,
			],
			"value_labels": [
				"Default",
				"Alternative 1",
				"Alternative 2",
			],
		},
		{
			"property": "setting_slider_test",
			"type": "slider",
			"label": "Slider",
			"min_value": 0.0,
			"max_value": 1.0,
			"step": 0.01,
		},
		{
			"property": "setting_volume_test",
			"type": "percent_slider",
			"label": "Volume",
		},
	],
}
```

More information coming soon.