# Time

## Server location

The coordinates of the server (or whichever place you want to sync in-game time to)

Use internet search to find them. [geodatos.net](https://www.geodatos.net/en/coordinates) is a convenient website for finding coordinates for countries and cities.

## Miscellaneous

* **Invert**: Turns daytime into nighttime and vice-versa

# Game Time

* **Enabled**: Enables setting the in-game time. Disabling this effectively disables the whole mod.

## Time modifiers

These affect in-game tick values. You shouldn't really need them, but they are here in case you would like to use them.

* **Scalar**: Scales the actual tick value by a factor.
* **Offset**: Offsets the actual tick value. If your game is crashing because you started it before the first morning, set the offset to 24000 (this adjusts game time a whole day ahead).

# Debug

Options meant for debugging or advanced usage

## Toggles

* **Set time**: Enables setting the in-game time in absolute ticks.
* **Brute-force set time**: Sets the game time every tick if enabled. Rough and may be buggy.
* **Set rate**: Enables setting the rate at which in-game time advances. Uses [Custom Time Cycle](https://modrinth.com/mod/customtimecycle).
* **Prevent sleeping**: Prevents players from skipping the night by sleeping.

## API result properties

* **Sunrise**: Specifies the JSON property to look up for the time of sunrise.
* **Sunset**: Specifies the JSON property to look up for the time of sunset.