# Introduction

The 3.0 release of _Minecraft Transit Railway_ has reimagined the concept of Minecraft train systems. Rather than using the traditional [minecart](https://minecraft.gamepedia.com/Minecart), a central dashboard system controls where trains are at all times. Lagging entities, inactive trains inside unloaded chunks, and overloaded servers are now problems of the past.

# What's New

The [railway dashboard](https://github.com/jonafanho/Minecraft-Transit-Railway/wiki/Railway-Dashboard) item is the central part of the mod. Stations and routes can be added, moved, and deleted, and [trains](https://github.com/jonafanho/Minecraft-Transit-Railway/wiki/Trains) everywhere in the world can be tracked.

Trains are no longer entities or "retextured minecarts". Instead, they are part of the world data, with each train's position simulated on every server tick. This avoids a lot of unnecessary entity position, velocity, and collision calculations, and can move trains even outside of currently loaded chunks. Entities are only spawned when a player is close to a train and removed again when the player moves away. This also means that train-spawning items no longer exist, as trains now run according to user-created schedules.

# Building Your First Railway

## Platforms

A platform is a section of track where trains can spawn, stop to pick up passengers, and get removed at the end of its route.

1. Using the [platform rail](https://github.com/jonafanho/Minecraft-Transit-Railway/wiki/Platform-Rail), place a short stretch of track on the ground. Make sure that the ground is flat, as the platform rails cannot slope. This will be the first train platform.
1. Go somewhere else and place down another stretch of track on the ground with the platform rails. Try to keep it about the same length as before. This will be the second train platform.
1. Using normal Minecraft rails, connect the two train platforms together.
1. Place down an additional normal Minecraft rail on the unconnected end of each platform.

> <img alt="Build Platform" src="https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/getting-started/build-platform.png" width=512/><br>This is an example setup for your railway network. Note the additional normal Minecraft rails on the ends of the platform.

Congratulations! The building portion of your very first railway network is complete.

## Stations

A station is a rectangular area marked in the world. Each station should completely cover one or more platforms.

1. Obtain the [railway dashboard](https://github.com/jonafanho/Minecraft-Transit-Railway/wiki/Railway-Dashboard) item and right click to open it.
   * The menu on the left has three tabs: `Stations`, `Routes`, and `Trains`.
      * The _Stations_ tab is selected by default.
   * The map on the right shows the current world.
      * The blue dot with a white outline marks the current player location.
      * Platform rails are bright white on the map.
      * Click and drag on the map to move it.
      * Use the `+` or `-` buttons on the bottom right or scroll to zoom.
1. Move around the map to find the first platform that was built.
1. On the `Stations` tab, click on the button at the bottom called `Add Station`.
1. The map is now in edit mode. Left click and drag to draw a rectangular station area over the first platform.
   * If a mistake was made, just click and drag again. The previously defined station area will disappear.
1. At the text box on the bottom left, type in a name for the new station. Use the `|` character to separate different languages, for example `第一城|City One`.
1. Click `Done` when finished.
1. Move around the map to find the second platform that was built.
1. Click on the `Add Station` button again. Draw another rectangular station area, covering the second platform. Type in a name for the second station.
1. Click `Done` when finished.

> <img alt="Create Station" src="https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/getting-started/create-station.png" width=512/><br>Two example stations, Northgate and East Green Lake, have been created in the railway dashboard.

The two stations should now be visible on the map.

## Routes

A route is simply a list of platforms (not stations). Trains assigned to a route will attempt to find a path to visit all the platforms. At the end of the route, the trains will be removed.

1. Inside the railway dashboard, click on the `Routes` tab.
1. Click on the button at the bottom called `Add Route`.
1. The map is now in edit mode. Click on the first platform (in white) on the map. It should show up under the `Routes` tab on the left.
1. Click on the second platform on the map. There should now be two entries under the `Routes` tab on the left.
1. Type in a name for the new route. Use the `|` character to separate different languages, for example `馬鞍山綫|Ma On Shan Line`.
1. Click `Done` when finished.

> <img alt="Create Route" src="https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/getting-started/create-route.png" width=512/><br>A route serving the two platforms has been created.

The route is now complete! Hit `Esc` on the keyboard to exit out of the railway dashboard.

## Schedules

A [train](https://github.com/jonafanho/Minecraft-Transit-Railway/wiki/Trains) schedule must be created for trains to appear. Hours listed on the schedule are based on the [game time](https://minecraft.gamepedia.com/Daylight_cycle), not real life time.

1. Use the brush item to right click on the [platform rails](https://github.com/jonafanho/Minecraft-Transit-Railway/wiki/Platform-Rail) of the first platform. A schedule creator menu should appear on the screen.
1. Drag all the sliders to the very right. This means that five trains will spawn per in-game hour, or every ten seconds in real life.
1. On the right side, under the `Routes` section, click on `Add Route`.
1. Hover over the route that was just created and click on the `+` button. The route should now appear under the `Routes` section.
1. Under the `Trains` section, click on `Add Train`.
1. Hover over `Minecart` and click on the `+` button. The `Minecart` should now appear under  the `Trains` section.
1. Untick `Shuffle Routes` and `Shuffle Trains`.
1. Hit `Esc` on the keyboard to exit out of the menu.
1. Without holding the brush item (or the platform rail), right click on the platform rails again.
   * The train schedule should now show all the departures from the current platform.
   * Since `Shuffle Routes` was deselected, the route corresponding to each departure is also listed.
   * Since `Shuffle Trains` was deselected, the train corresponding to each departure is also listed.
   * The current in-game time is shown on the top right.

> <img alt="Configure Schedule" src="https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/getting-started/configure-schedule.png" width=512/><br>The left side of the schedule configuration screen has sliders for each in-game hour.<br>The right side of the screen is used for configuring which routes and trains will be used.

> <img alt="View Schedule" src="https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/getting-started/view-schedule.png" width=512/><br>Right clicking on the platform rail (without holding a brush or the platform rail) brings up the train schedule for the platform.

A train made up of minecarts should start spawning every ten (real life) seconds. Right click on any of the minecarts to hop in. Enjoy the ride; your first railway is complete!

> <img alt="Enjoy Ride" src="https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/getting-started/enjoy-ride.png" width=512/><br>A player is enjoying the train ride.

## Notes

* [Trains](https://github.com/jonafanho/Minecraft-Transit-Railway/wiki/Trains) will momentarily stop at each platform. This is normal.
* Make sure that there are normal Minecraft rails connected to both ends of each platform, or else trains will not move along the route properly.
* The train with minecarts is not actually made up of real minecarts from the vanilla Minecraft game. In fact, placing in a vanilla minecart manually on the rails won't interact with the routes or schedules at all.
* The length of the train that will spawn is limited by the length of the first platform on the route.
   * If the platform is too short to spawn even one carriage, no trains will appear!
   * If subsequent platforms along the route are shorter than the length of the trains, the trains might move in unexpected ways. Make sure all platforms along the route are at least as long as the first one.