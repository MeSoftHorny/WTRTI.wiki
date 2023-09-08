## General
#### getTime()
Returns the current time in seconds from the start of the application.

#### getUpdateTime()
Returns the current update time in seconds.

#### getStateValue(state_key_str)
Returns the state value, otherwise `nil` if key not found.  
> **Note:** Press **F2** in the main window to display the State window.

__Usage:__  
`local rpm = getStateValue("RPM 1")`

#### getVehicleData(veh_key_str)
Returns values from FM database.  
__Usage:__  
`local crit_spd = getVehicleData("crit_spd")`

| Key | Description |
| --- | --- |
| `type`  | string, returns Vehicle's Type (fighter, bomber, helipoter, etc). |
| `name` | string, returns Vehicle's Name (yak3, bf-109_g6, etc). |
| `empty_mass` | number, returns Empty Mass, kg. |
| `max_fuel_mass` | number, returns Mass with max Fuel, kg. |
| `crit_spd` | number, returns Critical Air Speed, km/h. |  On Vehicles with Variable WingSpan, returns speed at minimum wing sweep. |
| `crit_max_spd` | number, returns Critical Air Speed at maximum Wing Sweep on Vehicles with Variable WingSpan. |
| `crit_mach_spd` | number, returns Critical Air Mach Speed. |
| `crit_max_mach_spd` | number, returns Critical Air Mach Speed on Vehicles with Variable WingSpan at maximum wing sweep. |
| `crit_combat_flaps_spd` | number, returns Critical Combat Flaps Speed, km/h. |
| `crit_takeoff_flaps_spd` | number, returns Critical Takeoff Flaps Speed, km/h. |
| `crit_landing_flaps_spd` | number, returns Critical Landing Flaps Speed, km/h. |
| `crit_flaps_spd` | array of numbers, returns Critical Flaps Speed, km/h.<br> `[ pos1, spd1, pos2, spd2, ... ]` |
| `crit_gear_spd` | number, returns Critical Gear Speed, km/h. |
| `combat_flaps_pos` | number [0, 1], Combat flaps position. |
| `takeoff_flaps_pos` | number [0, 1], Takeoff flaps position. |
| `num_engines` | number, Number of Engines. |
| `max_nitro` | number, amount of Nitro, kg. |
| `nitro_consume` | number, Nitro consumption, kg/s. |
| `vne` | array of numbers, returns Critical Air Speed, km/h.<br> `[ pos, spd ]` <br> When Variable WingSpan:<br> `[ pos1, spd1, pos2, spd2, ... ]` |
| `vne_mach` | array of numbers, returns Critical Air Speed, km/h.<br> `[ pos, spd ]` <br> When Variable WingSpan:<br> `[ pos1, spd1, pos2, spd2, ... ]` |
| `crit_aoa` | array of numbers, returns Critical AoA.<br> `[ aoa_positive1, aoa_negative1, aoa_positive2, aoa_negative2, ... ]` <br> When Variable WingSpan:<br> `[ wing_pos1, aoa_positive1, aoa_negative1,`<br> `wing_pos2, aoa_positive2, aoa_negative2, ... ]` |
| `crit_wing_overload` | array of numbers, returns Critical Wing Overload (N).<br> `[ positive_overload, negative_overload ]` <br> When Variable WingSpan:<br> `[ wing_pos1, positive_overload1, negative_overload1,` <br> `wing_pos2, positive_overload2, negative_overload2, ... ]` |
| `rpm_range` | array of numbers, returns RPM range.<br> `[ min_rpm, max_rpm, crit_rpm ]` |

#### getScreenSize()
Returns `width` and `height` of the Primary Screen.  
__Usage:__  
`local w, h = getScreenSize()`

## Group
#### getGroupPosition()
Returns the current Group position.  
__Usage:__  
`local x, y = getGroupPosition()`

#### getGroupScale()
Return the current Group scale.

## Indicator
#### getIndicNameColor()
Return the current Indicator name color.  
__Usage:__  
`local r, g, b, a = getIndicNameColor()`

#### getIndicValueColor()
Return the current Indicator value color.  
__Usage:__  
`local r, g, b, a = getIndicUnitsColor()`

#### getIndicUnitsColor()
Return the current Indicator units color.  
__Usage:__  
`local r, g, b, a = getIndicValueColor()`

## Graphics
#### gfxSave()
Saves the current render state into a state stack.
#### gfxRestore()
Restores render state from stack.
#### gfxReset()
Resets the current render state to default values.

#### gfxFillColor(r, g, b [, a])
Sets fill color.  
__Usage:__  
`gfxFillColor(255, 0, 0)`  
`gfxFillColor(255, 0, 0, 255)`

#### gfxStrokeColor(r, g, b [, a])
Sets stroke color.  
__Usage:__  
`gfxStrokeColor(255, 0, 0)`  
`gfxStrokeColor(255, 0, 0, 255)`

#### gfxSetColor(r, g, b [, a])
Sets boths fill and stroke colors  
__Usage:__  
`gfxSetColor(255, 0, 0)`  
`gfxSetColor(255, 0, 0, 255)`

#### gfxBeginPath()
Clears the current path and sub-paths.
#### gfxClosePath()
Closes the current path and sub-paths.

#### gfxMoveTo(x, y)
Starts a new sub-path.
#### gfxLineTo(x, y)
Adds line segment from the last point in the path to the specified point.

#### gfxFill()
Fills the current path with current fill color.
#### gfxStroke()
Fills the current path with the current stroke color.

#### gfxStrokeWidth(width)
Sets the stroke width.

#### gfxScissor(x, y, width, height)
Sets the current scissor rectangle.
#### gfxResetScissor()
Reset and disables scissoring.

#### gfxResetTransform()
Resets current transform to a identity matrix.
#### gfxRotate(angle)
Rotates current coordinate system. Angle is specified in radians.
#### gfxTranslate(x, y)
Translates current coordinate system.
#### gfxScale(x, y)
Scales the current coordinate system.
#### gfxScale(scale)
Alias to gfxScale(scale, scale)

#### gfxRect(x, y, width, height) 
Creates new rectangle shaped sub-path.
#### gfxRoundedRect(x, y, width, height, roundness)
Creates new rounded rectangle shaped sub-path.
#### gfxCircle(x, y, radius)
Creates new circle shaped sub-path.
#### gfxEllipse(x, y, rx, ry)
Creates new ellipse shaped sub-path.

#### gfxFontSize(size)
Sets the font size.
#### gfxTextAlign(align [, ...])
Sets the text align.  

| Align | Description |
| --- | --- |
| `left` | align horizontally to left |
| `center` | align horizontally to center |
| `right` | align horizontally to right |
| `top` | align vertically to top |
| `middle` | align vertically to middle |
| `bottom` | align vertically to bottom |
| `baseline` | align vertically to baseline |

__Usage:__  
`gfxTextAlign("left")`

You can combine horizontal and vertical aligns, like this:  

`gfxTextAlign("center", "bottom")`

#### gfxText(x, y, str) 
Draws text string at specified location.  
__Usage:__  
`gfxTextAlign(100, 500, "Hello world!")`

#### gfxLine(x1, y1, x2, y2)
Draws line. Short verions of:
```
gfxBeginPath()
gfxMoveTo(x1, y1)
gfxLineTo(x2, y2) 
gfxEndPath()
```