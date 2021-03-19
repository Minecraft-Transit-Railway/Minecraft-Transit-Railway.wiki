# IMPORTANT NOTE

> As of version 3.0.0-beta-5, the platform rail has been removed. Please use the [rail nodes and rail connectors](https://github.com/jonafanho/Minecraft-Transit-Railway/wiki/Rails) instead.

The platform rail is a special type of [rail](https://minecraft.gamepedia.com/Rail) that is used to define platforms. It is similar to other Minecraft rails, except that it cannot slope or curve.

# Obtaining

## Breaking

Rails can be mined with anything, but [pickaxes](https://minecraft.gamepedia.com/Pickaxe) are the quickest.

## Crafting

| Name | Ingredients | [Crafting](https://minecraft.gamepedia.com/Crafting) Recipe |
| --- | --- | --- |
| Platform Rail | [Iron Ingot](https://minecraft.gamepedia.com/Iron_Ingot) + [Redstone Dust](https://minecraft.gamepedia.com/Redstone_Dust) + [Stick](https://minecraft.gamepedia.com/Stick) + [Platform Block](https://github.com/jonafanho/Minecraft-Transit-Railway/wiki/Platform-Block)<br><br>_Shaped Recipe_ | ![Platform Rail Crafting Recipe](https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/recipes/platform_rail.png) |

# Usage

When placed, the platform rail defines a platform in the world. They can be seen in through the [railway dashboard](https://github.com/jonafanho/Minecraft-Transit-Railway/wiki/Railway-Dashboard) as bright white tiles. A train route can also be created through the dashboard.

## Platform Configuration

Each platform in the world can be configured to spawn [trains](https://github.com/jonafanho/Minecraft-Transit-Railway/wiki/Trains) that run on a selected route. When the platform rail is right clicked with a brush, the platform configuration screen appears.

### Schedule Configuration

The sliders on the left half of the screen are used to define [train](https://github.com/jonafanho/Minecraft-Transit-Railway/wiki/Trains) frequencies according to the [game time](https://minecraft.gamepedia.com/Daylight_cycle). Each slider corresponds to one hour of in-game time, and the sliders control how many trains spawn within that hour. The number to the right in brackets indicate the corresponding train frequency in real-life seconds.

Routes and trains to be spawned are selected on the right half of the screen. The `Add Route` button will bring up a selection menu for currently defined routes from the [railway dashboard](https://github.com/jonafanho/Minecraft-Transit-Railway/wiki/Railway-Dashboard), and the `Add Train` button will bring up a selection menu for currently available trains.

When the train schedule is generated, the selected routes and trains will be assigned to each schedule entry. If `Shuffle Routes` is selected, the routes will be randomly assigned to each schedule entry. If `Shuffle Trains` is selected, the trains will be randomly assigned to each schedule entry.

### Changing the Platform Number

Generally, platforms in a station are numbered to reduce confusion for passengers. Although uncommon in the real world, letters or even words can be used as a platform "number". In the platform configuration screen, there is a field called `Platform Number`. Numbers, letters, or even words can be entered there.

## Viewing the Schedule

Right click the platform rail (without holding the brush or platform rail) to view the schedule for the particular platform. If it is blank, that means no [trains](https://github.com/jonafanho/Minecraft-Transit-Railway/wiki/Trains) will spawn.

The current in-game time is shown on the top right of the screen.

## Important Note About Train Length

The number of train cars that will spawn is dependent on the length of the platform. If the length of the platform is shorter than the length of at least one car of a train, the train will not spawn. Refer to the [table for the lengths of different types of trains](https://github.com/jonafanho/Minecraft-Transit-Railway/wiki/Trains#types).

It is highly recommended to make all platform lengths on a route the same length. If subsequent platforms on a route are shorter than the first platform on the same route, the trains might move unexpectedly.