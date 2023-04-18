Quartz 1.7.0 adds 5 new controllers related to Vehicles and a Vehicle HUD. Two of these, `VehicleHealth` and `VehicleGas` are child classes of `HUDStatbar`, for more information on those controllers look [here](https://github.com/s7092910/Quartz/wiki/HUD-StatBars).

## Using the Controllers

Like the other Quartz `XUiController`, Quartz is required to be installed on the client side of 7 Days to Die. See [Add the controller in XML](https://github.com/s7092910/Quartz/wiki/Controllers#add-the-controller-in-xml) on how to add a controller to a view in XML.

## The Controllers

* [`Quartz.HUDVehicle`](https://github.com/s7092910/Quartz/wiki/Vehicle-HUD-Controllers#quartzhudvehicle) adds some bindings that are useful for determining visibility for HUD elements related to vehicles.
* [`Quartz.AttitudeIndicator`](https://github.com/s7092910/Quartz/wiki/Vehicle-HUD-Controllers#quartzattitudeindicator) a controller for an flying vehicle's [Attitude Indicator](https://en.wikipedia.org/wiki/Attitude_indicator), also known as an artificial horizon.
* [`Quartz.Speedometer`](https://github.com/s7092910/Quartz/wiki/Vehicle-HUD-Controllers#quartzspeedometer) a controller for stats related to a vehicles speed. Can be used with [`Quartz.DialIndicator`](https://github.com/s7092910/Quartz/wiki/Controllers#quartzdialindicator) to create a speedometer for a vehicle.

## Quartz.HUDVehicle

This controller adds some xml bindings that can be used to set visibility for certain elements related to vehicles.

### Using the HUDVehicle Controller

```xml
<Widget
    ...
    controller="Quartz.HUDVehicle, Quartz"
    ...
/>
```

### HUDVehicle Bindings

These bindings will update whenever the player enters or exits a vehicle.

XML Binding | Description
---------|----------
`{invehicle}`           | Returns if the player is in a vehicle or not.
`{isdriver}`            | Returns if the player is a driver of a vehicle.
`{isaflyingvehicle}`    | Returns if the vehicle the player is in is able to fly.

Note: `{isdriver}` and `{isaflyingvehicle}` will both return false if the player is not in a vehicle.

## Quartz.AttitudeIndicator

This controller can be used to control an attitude indicator/artificial horizon UI element.

### Using the AttitudeIndicator Controller

The controller can be used to control the rotation of a few views with the following names. These views will then rotated to the following bank angle of the vehicle, like a attitude indicator in a plane. The names used are as followed

* `bankIndicator` for the view that indicates the current banking angle

* `horizon` for the view that indicates the current pitch angle

These views are not required.

If you are adding a horizon, it is recommended to use a `Texture` or a `MaskedTexture` view as it is possible to show parts of their texture and to allow the scrolling effect of a artificial horizon based on the pitch angle of the vehicle.

```xml
<Widget ... controller="Quartz.AttitudeIndicator, Quartz" ...>
  ...
  <texture name="horizon" ... />
  <sprite name="bankIndicator" ... />
  ...
</Widget>
```

### How to setup the Artificial Horizon

If including an Artificial Horizon with the Attitude Indicator, as mentioned before it is recommended to use a `Texture` or a `MaskedTexture` view. With either views, it is possible to set the viewport of the texture so only parts of it are visible. With the Attitude Indicator it is possible to have the artificial horizon reflect the pitch of the vehicle. To do this, two attributes on the view are used, `rect_size` and `rect_offset`.

`rect_size="width, height"` determines the size of the viewport for the texture. It is recommended to use a value between 0 and 1 for the values.
`rect_offset="width offset, height offset"` this determines the location of the viewport on the texture. It is recommended to use a value between 0 and 1 for the values.

An example, if the texture is 500 by 1000 and the middle of the texture is to represent a pitch angle of zero, first set the rect_size. In this case, we might set it to `0.35,0.15`. To get the middle of the viewport to be in the middle of the texture, we need to figure out the rect_offset. To figure that out, we do the following for the width offset `0.5 - (rect_size width/2)`, Putting in the `rect_size`'s width, we get `0.325`. Also do the same, but use the `rect_size`'s height instead. Giving us `0.425`

So it looks something like this.

```xml
<texture 
  ...
  rect_size="0.35,0.15" 
  rect_offset="0.325,0.425"
... />
```
To get the horizon move based on the pitch of the vehicle, we need to add the offset from the pitch angle to the offset height. We will use the `{pitchangle}` binding. First we need to determine how much the offset should move based on the pitch angle. To do that, first must determine how many pixels it takes to move the needle up or down 1 degree for the horizon. This can be done by counting how many pixels from one of the known angle notches to zero. For our example, say it takes 15 pixels to go from 0 to 5. So `15/5` is 3. It takes 3 pixels to go up or down 1 degree. With that, we then divide that number with the height of the texture. So 3/1000 gives us 0.003. With 0.003 we combine that with the `{pitchangle}` and the starting height offset to give us this.

```xml
<texture 
  ...
  rect_size="0.35,0.15" 
  rect_offset="0.325,{#pitchangle * 0.003 + 0.425}"
... />
```

Note: See the `{pitchangle}` binding on what value is returned with the binding for more information.

### AttitudeIndicator Bindings

XML Binding | Description
---------|----------
`{angles}`              | Returns the vehicle's transform angles.
`{pitchangle}`          | Returns the pitch angle of the vehicle from -180 to 180. A positive angle has the vehicle's nose pointing up, a negative angle has the vehicle's nose pointing down.
`{rollangle}`           | Returns the roll angle or the banking angle of the vehicle from -180 to 180. A positive angle has the vehicle banking to the right, a negative angle has the vehicle banking to the left.


## Quartz.Speedometer

This controller adds some xml bindings related to the speed of the vehicle.

### Using the Speedometer Controller

```xml
<Widget
    ...
    controller="Quartz.Speedometer, Quartz"
    ...
/>
```

### Speedometer Bindings

The speeds for the vehicles are in km/h.

XML Binding | Description
---------|----------
`{currentspeed}`        | Returns the current total velocity of the vehicle.
`{currentforwardspeed}` | Returns the current forward velocity of the vehicle, if going in reverse, this will still give a positive value.
`{maxspeed}`            | Returns the max speed of the vehicle.
`{maxspeedwithturbo}`   | Returns the max speed of the vehicle while using turbo.
`{showspeed}`           | Returns if the speedometer should be visible. This is the same as the `HUDVehicle`'s binding `{invehicle}`.

Note: The current forward velocity of the vehicle might be different from the total velocity of the vehicle. As the forward velocity could be zero, but the vehicle could still be moving in a different direction, like to the side or downwards due to gravity.
