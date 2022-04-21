[Trains](https://github.com/jonafanho/Minecraft-Transit-Railway/wiki/Trains) require rails to run on. As of version 3.0.0-beta-5, trains no longer use the default Minecraft tracks. Instead, custom rails with custom shapes can be created.

There are two parts for rail creation: the rail node and the rail connector item. A third component, the rail remover item, can be used to remove rails if a mistake was made.

# Obtaining

## Breaking

Rail and boat nodes require a [pickaxe](https://minecraft.gamepedia.com/Pickaxe) to be mined, in which case it drops itself. When mined without a pickaxe, it drops nothing. It has a [hardness](https://minecraft.gamepedia.com/Breaking#Blocks_by_hardness) of 2.

Rail connectors and the rail remover can only be obtained by crafting.

## Crafting

| Name | Ingredients | [Crafting](https://minecraft.gamepedia.com/Crafting) Recipe |
| --- | --- | --- |
| Rail Node | [Iron Ingot](https://minecraft.gamepedia.com/Iron_Ingot) + [Iron Block](https://minecraft.gamepedia.com/Block_of_Iron) + [Log](https://minecraft.gamepedia.com/Log)<br><br>_Shaped Recipe_ | ![Rail Node Crafting Recipe](https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/recipes/rail_node.png) |
| Boat Node | [Iron Ingot](https://minecraft.gamepedia.com/Iron_Ingot) + [Iron Block](https://minecraft.gamepedia.com/Block_of_Iron) + [Log](https://minecraft.gamepedia.com/Log)<br><br>_Shaped Recipe_ | ![Boat Node Crafting Recipe](https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/recipes/boat_node.png) |
| Rail Connector (Wooden) | [Log](https://minecraft.gamepedia.com/Log) + [Rail](https://minecraft.gamepedia.com/Rail) + [Iron Ingot](https://minecraft.gamepedia.com/Iron_Ingot)<br><br>_Shaped Recipe_ | ![Rail Connector (Wooden) Crafting Recipe](https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/recipes/rail_connector_1_wooden.png) |
| Rail Connector (Stone) | [Stone](https://minecraft.gamepedia.com/Stone) + [Rail](https://minecraft.gamepedia.com/Rail) + [Iron Ingot](https://minecraft.gamepedia.com/Iron_Ingot)<br><br>_Shaped Recipe_ | ![Rail Connector (Stone) Crafting Recipe](https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/recipes/rail_connector_2_stone.png) |
| Rail Connector (Iron) | [Iron Block](https://minecraft.gamepedia.com/Block_of_Iron) + [Rail](https://minecraft.gamepedia.com/Rail) + [Iron Ingot](https://minecraft.gamepedia.com/Iron_Ingot)<br><br>_Shaped Recipe_ | ![Rail Connector (Iron) Crafting Recipe](https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/recipes/rail_connector_3_iron.png) |
| Rail Connector (Obsidian) | [Obsidian](https://minecraft.gamepedia.com/Obsidian) + [Rail](https://minecraft.gamepedia.com/Rail) + [Iron Ingot](https://minecraft.gamepedia.com/Iron_Ingot)<br><br>_Shaped Recipe_ | ![Rail Connector (Obsidian) Crafting Recipe](https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/recipes/rail_connector_4_obsidian.png) |
| Rail Connector (Blaze) | [Blaze Rod](https://minecraft.gamepedia.com/Blaze_Rod) + [Rail](https://minecraft.gamepedia.com/Rail) + [Iron Ingot](https://minecraft.gamepedia.com/Iron_Ingot)<br><br>_Shaped Recipe_ | ![Rail Connector (Blaze) Crafting Recipe](https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/recipes/rail_connector_5_blaze.png) |
| Rail Connector (Diamond) | [Diamond Block](https://minecraft.gamepedia.com/Block_of_Diamond) + [Rail](https://minecraft.gamepedia.com/Rail) + [Iron Ingot](https://minecraft.gamepedia.com/Iron_Ingot)<br><br>_Shaped Recipe_ | ![Rail Connector (Diamond) Crafting Recipe](https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/recipes/rail_connector_6_diamond.png) |
| Rail Connector (Platform) | [Redstone Block](https://minecraft.gamepedia.com/Block_of_Redstone) + [Rail](https://minecraft.gamepedia.com/Rail) + [Iron Ingot](https://minecraft.gamepedia.com/Iron_Ingot)<br><br>_Shaped Recipe_ | ![Rail Connector (Platform) Crafting Recipe](https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/recipes/rail_connector_platform.png) |
| Rail Remover | [Lava Bucket](https://minecraft.gamepedia.com/Lava_Bucket) + [Rail](https://minecraft.gamepedia.com/Rail) + [Iron Ingot](https://minecraft.gamepedia.com/Iron_Ingot)<br><br>_Shaped Recipe_ | ![Rail Remover Crafting Recipe](https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/recipes/rail_remover.png) |

# Usage

The rail and boat node is a block that is used to mark where a section of rail starts and ends. The rail connector item is used to create the actual rail between two nodes.

1. Place down a rail node in the world. Boat nodes can only be placed on top of fluids.
1. Place down another node in the world, at least several blocks away from the first one.
1. Right click on one of the nodes with any of the rail connector items. The rail connector item should start flashing in the inventory.
1. Right click on the other node with the same rail connector item. If the nodes are oriented logically, they will be joined. See the [Valid Rail Configurations](#valid-rail-configurations) section for more information. Different node types cannot be connected to each other.

## Types of Rail Connectors

Each of the rail connector items serve a different purpose.

| Rail Connector Type | Function |
| --- | --- |
| Wooden | Sets a passing train's speed to 20 km/h |
| Stone | Sets a passing train's speed to 40 km/h |
| Iron | Sets a passing train's speed to 80 km/h |
| Obsidian | Sets a passing train's speed to 120 km/h |
| Blaze | Sets a passing train's speed to 160 km/h |
| Diamond | Sets a passing train's speed to 300 km/h |
| Platform | <li>Creates a platform (visible on the [railway dashboard](https://github.com/jonafanho/Minecraft-Transit-Railway/wiki/Railway-Dashboard))<li>Slows a passing train to a stop if the train is set to stop at the platform |

Each node can have multiple rail types (except for the platform and siding rail type) connected to it. Only one platform or siding rail may be connected to each node.

If a rail connector is used over an existing section of rail, its type will be replaced with the type of the new rail connector. For example, using an iron rail connector over two rail nodes already connected with a stone rail connector will overwrite it, creating an iron rail of exactly the same shape.

If a node is destroyed, all rails connecting to that node will be removed as well.

## Rail Remover

The rail remover works just like the rail connectors, except that it is used to remove existing connections.

1. Find two rail nodes that have been previously connected.
1. Right click on one of the rail nodes with the rail remover. The rail remover item should start flashing in the inventory.
1. Right click on the other rail node with the same rail remover item. An existing rail connecting the two nodes will be removed.

Note that existing coloured signal blocks will be removed.

## Valid Rail Configurations

The following table shows the possible configurations for two rail nodes to be connected.

| Description | Before Connecting | After Connecting |
| --- | --- | --- |
| Straight Line | ![Straight Line Before Connecting](https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/rails/straight-1.png) | ![Straight Line After Connecting](https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/rails/straight-2.png) |
| 90 Degree Turn | ![90 Degree Turn Before Connecting](https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/rails/90-1.png) | ![90 Degree Turn After Connecting](https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/rails/90-2.png) |
| S-Shape Curve | ![S-Shape Curve Before Connecting](https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/rails/s-1.png) | ![S-Shape Curve After Connecting](https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/rails/s-2.png) |