# Time

## Server location

The coordinates of the server (or whichever place you want to sync in-game time to)

Use internet search to find them. [geodatos.net](https://www.geodatos.net/en/coordinates) is a convenient website for finding coordinates for countries and cities.

* **Latitude** (`latitude`): The latitude of the server in decimal coordinates format. This number usually comes first.
* **Longitude** (`longitude`): The longitude of the server in decimal coordinates format. This usually comes after latitude.

## Miscellaneous

* **Invert** (`invert`): Turns daytime into nighttime and vice-versa.

# Game Time

* **Enabled** (`gametimeEnabled`): Enables setting the in-game time. Disabling this effectively disables the whole mod.

## Time modifiers

These affect in-game tick values. You shouldn't really need them, but they are here in case you would like to use them.

* **Scalar** (`scalar`): Scales the actual tick value by a factor.
* **Offset** (`offsetTicks`): Offsets the actual tick value. If your game is crashing because you started it before the first morning, set the offset to 24000 (this adjusts game time a whole day ahead).

## Miscellaneous

* **Adjusted Phantom Spawns** (`adjustedPhantomSpawnsIntegration`): Automagically change phantoms to spawn after 3 real-life days. Only works when [Adjusted Phantom Spawns](https://modrinth.com/mod/adjusted-phantom-spawns) is installed.

# Weather

* **Enabled** (`weatherEnabled`): Enables updating in-game weather according to real-life conditions.
* **Weather Model** (`weatherModel`): Which model to use when mapping real-life weather conditions into in-game weather states. Possible values are:
  * `VANILLA` - clear weather, rain, and thunder

# Debug

> [!WARNING]
>
> These are options meant for debugging or advanced usage.

## Toggles

* **Set time** (`setTime`): Enables setting the in-game time in absolute ticks.
* **Brute-force set time** (`bruteForce`): Sets the game time every tick if enabled. Rough and may be buggy.
* **Set rate** (`setRate`): Enables setting the rate at which in-game time advances. Uses [Custom Time Cycle](https://modrinth.com/mod/customtimecycle).
* **Prevent sleeping** (`preventSleep`): Prevents players from skipping the night by sleeping.
* **Remove conflicting commands** (`removeCommands`): Remove some commands (currently `/timecycle`) that interfere with this mod.

## API result properties

* **Sunrise** (`sunriseProperty`): Specifies the JSON property to look up for the time of sunrise.
* **Sunset** (`sunsetProperty`): Specifies the JSON property to look up for the time of sunset.