With Quartz 1.7.0, the vanilla `XUiC_HUDStatBar` has been split into multiple `XUiControllers`. All of these new controllers take advantage of Quartz's `XUiC_HUDStatbar`. To see a list of the controllers replacing the `XUiC_HUDStatBar`, look [here](https://github.com/s7092910/Quartz/wiki/HUD-StatBars#hudstatbar-controllers-included-in-quartz)

## What is XUiC_HUDStatbar

`XUiC_HUDStatbar` or `HUDStatbar` is an abstract C# class that handles statbars and their common xml bindings. It gives the ability to easily create new statbars for other stats. The HUDStatbar does this by abstracting away the filling and the handling of the xml bindings, so that any child classes only need to implement 4 methods. This allows easily adding a statbar for a new stat in C#.

## Extending the HUDStatbar

The HUDStatbar only requires 4 methods to be implemented for the child class XUiController to function properly. These methods are as followed:

```csharp
protected abstract float GetStatUIPercentage();

protected abstract float GetCurrentStat();

protected abstract float GetMaxStat();

protected abstract float GetModifiedMax();
```

* `GetStatUIPercentage()` returns the percentage of the statbar's fill. This number is to be between 0 and 1. For example, for a Health statbar, if the player's health is at 40/200, the player's health is at 20% and this should return 0.2.

* `GetCurrentStat()` returns the current value of the stat. For example, for a Health statbar, if the player's health is at 40/200, this should return 40.

* `GetMaxStat()` returns the max value of the stat. For example, for a Health statbar, if the player's health is at 40/200, this should return 200.

* `GetModifiedMax()` returns the modified max value of the stat. For example, for a Health statbar, if the player's health is at 40/200, but if the player's health can not heal past 40, this should return 40. As the modified max value is 40.

Note: If you are not able to fetch the value that should be returned when the method is called, it should return 0.

The abstract HUDStatbar will handle the filling and refreshing of the xml bindings based on the values returned from these methods.

The HUDStatbar also has 2 other methods that can be overridden. These are as followed

```csharp
protected virtual bool HasChanged();

protected virtual bool IsStatVisible();
```

* `HasChanged()` returns true if the stat has been changed. You can override this method to add additional checks to see if the stat has changed. Or if you want to prevent the updating based on certain states. For example, if the player is not in a vehicle, you could prevent it from checking if the value has been updated.

* `IsStatVisible()` returns true if the stat should be visible. Currently if the player object is null or the player is dead, this will return false, otherwise it returns true. You can override this method to add additional requirements for if the stat is visible. For example, if the player is not in a vehicle, you could return false so the statbar will only show if the player is alive and in a vehicle.

## Using HUDStatbar Controllers in XML

See [Add the controller in XML](https://github.com/s7092910/Quartz/wiki/Controllers#add-the-controller-in-xml) on how to add a controller to a view in XML. Due to HUDStatbar being an abstract class, it is only possible to use the child classes of the HUDStatbar. All HUDStatbar controllers share some common behaviour. These behaviours are as followed, the controller will handle the fill of a sprite view acting as the statbar and handle common xml bindings.

### Adding a Statbar Sprite

One common way of displaying a stat is as a statbar, this is done by adding a sprite as a child view to a view that has a HUDStatbar Controller attached to. A requirement of the sprite is that the name must be `BarContent`. If the sprite is missing the name `BarContent`, HUDStatbar will not use that sprite as a statbar.

```xml
<rect ... controller="A child HUDStatbar controller" ... >
  <filledsprite ... name="BarContent" type="filled" fill="0" ... />
</rect>
```

### Changing the Statbar fill animation duration

If there is a `BarContent` being used by the HUDStatbar, it will play a smooth damp animation if there is a change in the fill amount of the bar. A smooth damp animation is an animation smoothed by some spring-damper like function, which will never overshoot. By default, this animation plays out over 300 ms. It is possible to change the duration of this animation with an attribute in xml.

```xml
<rect 
  ... 
  controller="A child HUDStatbar controller" 
  animation_duration="float" - The duration of the fill animation in seconds.
  ... >
```

### Common HUDStatbar Bindings

Examples will be with for a Health statbar, with the player's health is at 40/200. With a modified max of 60.

XML Binding | Description
---------|----------
`{stat}`               | The current value of the stat. For example, this return `40`.
`{statcurrent}`        | Same as above.
`{statmax}`            | The max value of the stat. For example, this return `200`.
`{statwithmax}`        | The current value of the stat and the max value of the stat. For example, this returns `40/200`
`{statcurrentwithmax}` | Same as above.
`{statuipercentage}`   | The percentage of the max value that the current value is at as a float from 0 to 1. For example, this returns `0.2`
`{statpercentage}`     | Same as above, but int from 0 to 100
`{statvisible}`        | Should the stat be shown.

## HUDStatbar Controllers included in Quartz

Since `XUiC_HUDStatBar` has been split into multiple HUDStatbar controllers, this is the list of the controllers using the HUDStatbar and what stat they are for. The Vanilla stat relates to the `stat_type` attribute of the `XUiC_HUDStatBar`

Quartz Controller | Vanilla Stat
---------|----------
`Quartz.HUDHealth`     | Health
`Quartz.HUDStamina`    | Stamina
`Quartz.HUDFood`       | Food
`Quartz.HUDWater`      | Water
`Quartz.HUDStealth`    | Stealth
`Quartz.VehicleHealth` | VehicleHealth
`Quartz.VehicleGas`    | VehicleGas
`Quartz.HUDCVar`       | _new_

## Quartz.HUDCVar

The `HUDCVar` statbar is used to easily create a statbar by using a CVar as the stat. This controller like the HUDStatbar will detect if there is a change in the value of the Cvar and update the bindings and the `BarContent`. This allows modders to not worry about requiring a controller that is refreshing the xml bindings when making a statbar using a CVar.

### Using the HUDCVar Controller
```XML
<Widget
    ...
    controller="Quartz.HUDCVar, Quartz"
    
    cvar_name="string" - The name of the CVar to use for the statbar

    max_value="float" - The max value of the statbar. This is used to determine the xml bindings
            related to the max value of the statbar along with the amount to fill the 
            statbar.
    ...
/>
```

## Quartz.HUDStealth

`XUiC_HUDStatBar` when using it to display the stealth stat would move the buff list upwards by 52 if the stat was visible. With the new HUDStealth controller, it is possible to set the offset that the buff list should be moved. So it is possible to have this offset as 0. 

### Using the HUDStealth Controller
```XML
<Widget
    ...
    controller="Quartz.HUDCVar, Quartz"
    
    buff_offset="int" - The offset amount of the buff list.
    ...
/>
```