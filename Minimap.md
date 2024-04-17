Quartz 2.3.0 adds a new minimap controller that allows adding a high performance and highly customizatable minimap into the UI for 7days. The minimap controller can be used with the texture alpha masking `XUiViews` that can be used to mask part of the UI based on the texture's alpha channel. There are also a few player based settings that allow customization to the user's preference.

## Using the Minimap

The minimap consists of 3 parts. The `MiniMap` controller, the `texture` and the clipping panel using a `panel`. The xml structure can be seen below.

```xml
<rect name="minimap" pos="" depth="" controller="Quartz.MiniMap, Quartz" >
	<texture name="mapViewTexture" depth="1" width="" height="" material="Materials/MaskableMainmap"/>
	<panel name="clippingPanel" depth="2" width="" height="" disableautobackground="true" createuipanel="true" clipping="SoftClip" clippingsoftness="" clippingsize="" clippingcenter=""/>
</rect>
```

The `MiniMap` controller controls the logic behind the minimap. The ui elements `rect` or `panel` can be used to host the controller.

The `texture` renders the minimap into a `texture` element. It can be swapped with a `maskedtexture` for alpha masking of the minimap texture. It requires both the name be `mapViewTexture` and the material be `Materials/MaskableMainmap`.

The `panel` handles holding and the clipping of the map icons. It requires the depth to be higher than the `texture` element, the name `clippingPanel`, `createuipanel` set to true and `disableautobackground` set to true. It can be swapped with a `maskedpanel` for alpha masking to clip the map icons to the shape of the mask texture.

All of these parts are required for the minimap to function.

## Minimap Functionality

### Zoom
When the minimap is at the default zoom level, zoom scale of 1, no matter what the width is of the minimap, it will be 150 blocks across. The default keybindings to control the zoom level is `numkey -` to zoom out and `numkey +` to zoom in.

The zoom levels are limited to between 0.5x to 5x zoom. The default zoom steps are 0.5x, 1x, 2x, and 5x. It is possible to set the zoom steps via xml. The following attribute on the same element with the `MiniMap` controller is used.

```xml
zoomscalesteps="0.5, 1, 2, 5" - Default is 0.5, 1, 2, 5
```

A list of floats is used to set the zoom steps. If any values are outside the range of 0.5x and 5x, they will be ignored. If 1x is not in the list, it will be automatically added. The list will also be sorted from the lowest to highest steps.

### Map Icons
The minimap will display all the same `Nav Objects` that the main map display. They will be clipped by the `clippingPanel`. Each icon has to parts to it. The label and the sprite. The player is able to turn the Icons off or just the label via using Gears.

#### Icon Label
While the player can turn off the label, it is possible to force the label to be off, no matter the setting by the user. The following attribute on the same element with the `MiniMap` controller is used.

```xml
forceicontextoff="true|false" - Default is false 
```

#### Icon Size
The map icons will scale based on the zoom level of the map. The `MiniMap` controller also limits how big or how small the map icons can get. The controller includes xml attributes to set the default size of the map icon and the maximum and minimum size when the icons are scaled. The following attributes are used to control the icon sizes.

```xml
iconsize="int" - The default size of the icon. The default is 50
iconscalemin="int" - The minimum size of the icon. The default is 10
iconscalemax="int" - The maximum size of the icon. The default is 100
```

Users are able to set the size of the icons in the settings via Gears, but icon maximum and minimum will limit the scale.

## Minimap Player Settings
Players using Gears have access to some customizability settings when [Gears](https://www.nexusmods.com/7daystodie/mods/4017) is installed.

Some of these settings have their values exposed with some xml bindings on both the `MiniMap` controller and a `MinimapStats` controller. These bindings are as followed.

XML Binding | Description
---------|----------
`{isminimapenabled}`   		| Is the minimap enabled or not.
`{isfollowingplayerview}`   | Is the Minimap rotation so the player icon is always facing to the top of the screen.
`{viewrotation}`            | How much the Minimap is rotating to keep the player icon facing the top of the screen, if `{isfollowingplayerview}` is returning true. If false, it will be 0
`{iconopacity}`        	| Minimap icons opacity, goes from 1 to 0
`{textureopacity}` 		| The Minimap opacity, goes from 1 to 0

## Adding Minimap Only Icons
As mentioned in the [Map Icons Section](#map-icons), the minimap will automatically display all the same `Nav Objects` that the main map displays. With the addition of the Minimap, a mod developer might not want an icon to show up on the main map, but show up on the Minimap. In the `nav_objects.xml`, an additional `property` can be added to the `map_settings`.

```xml
<property name="minimap_only" value="true"/>
```
If the `minimap_only` property is set to true, the `nav object` that contains has this `nav_object_class` active, will not have the icon show on the main map and only show on minimap.

### Zombie Minimap Only Icon Example
Here is an example to show zombies only on the minimap, but not show on the main map.

**nav_objects.xml**
```xml
	<append xpath="/nav_object_classes">
		<nav_object_class name="zombieMinimap">
			<map_settings>
				<property name="sprite_name" value="ui_game_symbol_enemy_dot"/>
				<property name="min_distance" value="0"/>
				<property name="max_distance" value="110"/>
				<property name="color" value="255,0,0,255"/>
				<property name="has_pulse" value="true"/>
				<property name="minimap_only" value="true"/>
			</map_settings>
		</nav_object_class>
	</append>
```
**entityclasses.xml**

```xml
<append xpath="/entity_classes/entity_class[@name='zombieTemplateMale']/property[@name='NavObject']/@value">,zombieMinimap</append>
```
All zombies with the zombieMinimap `nav_object_class` will show up on the minimap with the sprite `ui_game_symbol_enemy_dot`. They will not appear on the main map.