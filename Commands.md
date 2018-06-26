# Cammands
In this programm three modes can be used, the `testmode`, the `hotkeymode` and the `automaticmode`.
The testmode can be used to testing the hardware, the hotkeymode can be used to controll the raspberrypi with the wasd buttons and the automaticmode controll the raspberrypi to avoid obstacles automaticly.

|Command|Description|
|---|---|
|`help`|A help list like this table|
|`stop`|Stopps engines|
|`testmode`|Go in Testmode|
|`hotkeymode`|Go in Hotkeymode|
|`automaticmode`|Go in Automaticmode|
|`exit`|Close programm  and cleanup GPIO|
|`^C`|Close programm and cleanup GPIO|

## Testmode
|Command|Description|
|---|---|
|`help`|Open this interface|
|`engineOnForward`|Starts the engines forward|
|`engineOnBackard`|Starts the engines backward|
|`engineOnTimeForward`|Starts the engines forward with timelimit|
|`engineOnTimeBackard`|Starts the engines backward with timelimit|
|`engineOff`|Stopps engines|
|`stop`|Stopps engines|
|`exit`|Leave the testmode|

## Hotkeymode
|Command|Description|
|---|---|
|`help`|Open this interface")
|`-w`|Go forward for 1 second slow")
|`w`|Go forward for 1 second")
|`ww`|Go forward for 2 seconds fast")
|`wwww`|Go forward for 3 seconds very fast")
|`a`|Go left for ~45°")
|`aa`|Go left for ~90°")
|`-s`|Go backward for 1 second slow")
|`s`|Go backward for 1 second")
|`ss`|Go backward for 1 second fast")
|`d`|Go right for ~45°")
|`dd`|Go right for ~90°")
|`exit`|Leave the hotkeymode")

## Automaticmode
|Command|Description|
|---|---|
|`obstacle`|Avoid obstacles by drive backward and turn around, if a obstacle is near as 30 cm|
|`line`|Drive forward on a black line, if a obstacle is near as 20 cm or the line ends, the motors stopps|