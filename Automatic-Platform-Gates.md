Automatic platform gates are half-height doors that prevent passengers from trespassing onto the railway tracks. They are typically used in above-ground stations, so that natural ventilation is possible. It also give the station a more open feel. [Platform screen doors](https://github.com/jonafanho/Minecraft-Transit-Railway/wiki/Platform-Screen-Doors) are generally used for underground stations instead.

# Obtaining

## Breaking

Automatic platform gates require a [pickaxe](https://minecraft.gamepedia.com/Pickaxe) to be mined, in which case it drops itself. When mined without a pickaxe, it drops nothing. It has a [hardness](https://minecraft.gamepedia.com/Breaking#Blocks_by_hardness) of 2.

## Crafting

| Name | Ingredients | [Crafting](https://minecraft.gamepedia.com/Crafting) Recipe |
| --- | --- | --- |
| Automatic Platform Gates (Door Section) | [Redstone Block](https://minecraft.gamepedia.com/Block_of_Redstone) + [Iron Door](https://minecraft.gamepedia.com/Door) + [Glowstone Dust](https://minecraft.gamepedia.com/Glowstone_Dust) + [Glass Pane](https://minecraft.gamepedia.com/Glass_Pane)<br><br>_Shapeless Recipe_ | ![Automatic Platform Gates Crafting Recipe 1](https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/recipes/apg_door_1.png) |
| Automatic Platform Gates (Door Section) | Automatic Platform Gates (Glass End Section)<br><br>_Shapeless Recipe_ | ![Automatic Platform Gates Crafting Recipe 2](https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/recipes/apg_door_2.png) |
| Automatic Platform Gates (Glass Section) | Automatic Platform Gates (Door Section)<br><br>_Shapeless Recipe_ | ![Automatic Platform Gates Crafting Recipe 3](https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/recipes/apg_glass.png) |
| Automatic Platform Gates (Glass End Section) | Automatic Platform Gates (Glass Section)<br><br>_Shapeless Recipe_ | ![Automatic Platform Gates Crafting Recipe 4](https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/recipes/apg_glass_end.png) |

## Usage

There are three different types of automatic platform gates.

* "Door": These will open when a [train](https://github.com/jonafanho/Minecraft-Transit-Railway/wiki/Trains) is at the platform, allowing passengers to walk through to board the train. When the doors are closed, passengers are unable to pass.
* "Glass": Similar to glass panes, they are transparent and act as a barrier to prevent passengers to walk through. They do not open.
* "Glass End": These are very similar to the "glass" type but are used on the ends of the platform.

The different types of automatic platform gates can be obtained by cycling through the crafting recipes shown above. As of version 3.0 of the mod, platform screen doors and automatic platform gates can no longer be opened by [redstone](https://minecraft.gamepedia.com/Mechanics/Redstone/Circuit). Only trains stopping at the station can open the doors.

### Joining Glass Panes

When first placed, the "glass" and "glass end" sections of the automatic platform gates are only one block wide. If multiple "glass" or "glass end" are next to each other, they can be visually joined together to form a larger window. This can be done by right clicking on the "glass" or "glass end" sections with a brush after they have been placed.

Furthermore, the route map of [trains](https://github.com/jonafanho/Minecraft-Transit-Railway/wiki/Trains) passing through the station will only show up on the automatic platform gates if two or more "glass" sections are joined together.

### Route Direction Arrows

There is an arrow, a circle, and text on the "glass" section of the automatic platform gates.

The arrow indicates the direction of travel of incoming [trains](https://github.com/jonafanho/Minecraft-Transit-Railway/wiki/Trains) and can be reconfigured by right clicking the top half of the gates.

The circle consists of the colours of routes that enter the platform. In the centre of the circle, the platform number is shown. Refer to the [platform rail](https://github.com/jonafanho/Minecraft-Transit-Railway/wiki/Platform-Rail) for directions on how to change the platform number.

Finally, the text lists the destinations of all routes that enter the platform. By default, the first line supports CJK characters and the following lines do not. This can be changed by editing the [language file](https://minecraft.gamepedia.com/Language).