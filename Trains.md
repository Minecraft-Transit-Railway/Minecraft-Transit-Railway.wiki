As of version 3.0.0-beta-5 of the mod, trains can only be spawned on sidings. They will run according to schedules and instructions in the depot. Sidings must have a length based on the following equation:

```
S = (L + 1)*C + 1
```

`S`: The length of the siding that must be built

`L`: The length of one carriage of the desired train type (see the table below)

`C`: The desired number of cars

# Types

There are currently eight different train types in the mod.

| Name | Colour | Car Length (blocks) | Identifier | Notes |
| --- | --- | --- | --- | --- |
| SP1900 | ![#003399](https://via.placeholder.com/16/003399/000000?text=+) #003399 | 24 | `sp1900` | This is modelled after the [SP1900 EMU](https://en.wikipedia.org/wiki/SP1900_EMU) manufactured by Kinki Sharyo and Kawasaki. |
| SP1900 (Mini) | ![#003399](https://via.placeholder.com/16/003399/000000?text=+) #003399 | 12 | `sp1900_mini` | The miniature version is a smaller SP1900 train with only two passenger doorways on each side. |
| C1141A | ![#B42249](https://via.placeholder.com/16/B42249/000000?text=+) #B42249 | 24 | `c1141a` | This is modelled after the [MTR CRRC Changchun EMU](https://en.wikipedia.org/wiki/MTR_CRRC_Changchun_EMU) manufactured by CRRC Changchun Railway Vehicles. They are also known as the TML C Train or by the stock bid 1141A. |
| C1141A (Mini) | ![#B42249](https://via.placeholder.com/16/B42249/000000?text=+) #B42249 | 12 | `c1141a_mini` | The miniature version is a smaller MTR CRRC Changchun EMU train with only two passenger doorways on each side. |
| M-Train | ![#999999](https://via.placeholder.com/16/999999/000000?text=+) #999999 | 24 | `m_train` | This is modelled after the [Metro Cammell EMU](https://en.wikipedia.org/wiki/MTR_Metro_Cammell_EMU_(DC)) manufactured by Metro-Cammell and GEC-Alstom. |
| M-Train (Mini) | ![#999999](https://via.placeholder.com/16/999999/000000?text=+) #999999 | 9 | `m_train_mini` | The miniature version is a smaller M-Train with only two passenger doorways on each side. |
| MLR | ![#6CB5E2](https://via.placeholder.com/16/6CB5E2/000000?text=+) #6CB5E2 | 24 | `mlr` | This is modelled after the [Metro Cammell EMU](https://en.wikipedia.org/wiki/MTR_Metro_Cammell_EMU_(AC)) manufactured by Metro-Cammell. |
| MLR (Mini) | ![#6CB5E2](https://via.placeholder.com/16/6CB5E2/000000?text=+) #6CB5E2 | 12 | `mlr_mini` | The miniature version is a smaller MLR train with only two passenger doorways on each side. |
| E44 "Yellow Head" | ![#E7AF25](https://via.placeholder.com/16/E7AF25/000000?text=+) #E7AF25 | 24 | `e44` | This is the unrefurbished version of the MLR train above. |
| E44 "Yellow Head" (Mini) | ![#E7AF25](https://via.placeholder.com/16/E7AF25/000000?text=+) #E7AF25 | 12 | `e44_mini` | The miniature version is a smaller E44 train with only one passenger doorway on each side. |
| K-Train | ![#0EAB52](https://via.placeholder.com/16/0EAB52/000000?text=+) #0EAB52 | 24 | `k_train` | This is modelled after the [Rotem EMU](https://en.wikipedia.org/wiki/MTR_Rotem_EMU) manufactured by Rotem and Mitsubishi consortium. |
| K-Train (Mini) | ![#0EAB52](https://via.placeholder.com/16/0EAB52/000000?text=+) #0EAB52 | 9 | `k_train_mini` | The miniature version is a smaller K-Train with only two passenger doorways on each side. |
| K-Train Tung Chung Line | ![#0EAB52](https://via.placeholder.com/16/0EAB52/000000?text=+) #0EAB52 | 24 | `k_train_tcl` | This is modelled after the Tung Chung Line version of the K-Train above. |
| K-Train Tung Chung Line (Mini) | ![#0EAB52](https://via.placeholder.com/16/0EAB52/000000?text=+) #0EAB52 | 9 | `k_train_tcl_mini` | The miniature version is a smaller Tung Chung Line K-Train with only two passenger doorways on each side. |
| K-Train Airport Express | ![#0EAB52](https://via.placeholder.com/16/0EAB52/000000?text=+) #0EAB52 | 24 | `k_train_ael` | This is a fictional train. |
| K-Train Airport Express (Mini) | ![#0EAB52](https://via.placeholder.com/16/0EAB52/000000?text=+) #0EAB52 | 9 | `k_train_ael_mini` | The miniature version is a smaller Airport Express K-Train with only two passenger doorways on each side. |
| CAF Tung Chung Line Train | ![#F69447](https://via.placeholder.com/16/F69447/000000?text=+) #F69447| 24 | `a_train_tcl` | This is modelled after the [Adtranz–CAF EMU](https://en.wikipedia.org/wiki/MTR_Adtranz%E2%80%93CAF_EMU) manufactured by AdTranz and Construcciones y Auxiliar de Ferrocarriles. |
| CAF Tung Chung Line Train (Mini) | ![#F69447](https://via.placeholder.com/16/F69447/000000?text=+) #F69447| 9 | `a_train_tcl_mini` | The miniature version is a smaller CAF Tung Chung Line Train with only two passenger doorways on each side. |
| CAF Airport Express Train | ![#008D8D](https://via.placeholder.com/16/008D8D/000000?text=+) #008D8D | 24 | `a_train_ael` | This is modelled after the [Adtranz–CAF EMU](https://en.wikipedia.org/wiki/MTR_Adtranz%E2%80%93CAF_EMU) manufactured by AdTranz and Construcciones y Auxiliar de Ferrocarriles. The exterior is visually similar to the Tung Chung Line trains but the interior is fancier. |
| CAF Airport Express Train (Mini) | ![#008D8D](https://via.placeholder.com/16/008D8D/000000?text=+) #008D8D | 14 | `a_train_ael_mini` | The miniature version is a smaller CAF Airport Express Train with only one passenger doorway on each side. |
| Light Rail (Phase 1) | ![#D2A825](https://via.placeholder.com/16/D2A825/000000?text=+) #D2A825| 22 | `light_rail_1` | This is modelled after the [Light Rail (Phase 1)](https://en.wikipedia.org/wiki/Light_Rail_(MTR)) trains manufactured by Comeng. |
| Light Rail (Phase 1 Refurbished) | ![#D2A825](https://via.placeholder.com/16/D2A825/000000?text=+) #D2A825| 22 | `light_rail_1r` | The refurbished version of the train has a white livery. |
| Light Rail (Phase 2) | ![#D2A825](https://via.placeholder.com/16/D2A825/000000?text=+) #D2A825| 22 | `light_rail_2` | This is modelled after the [Light Rail (Phase 2)](https://en.wikipedia.org/wiki/Light_Rail_(MTR)) trains manufactured by Kawasaki. |
| Light Rail (Phase 3) | ![#D2A825](https://via.placeholder.com/16/D2A825/000000?text=+) #D2A825| 22 | `light_rail_3` | This is modelled after the [Light Rail (Phase 3)](https://en.wikipedia.org/wiki/Light_Rail_(MTR)) trains manufactured by Goninan. |
| Light Rail (Phase 4) | ![#D2A825](https://via.placeholder.com/16/D2A825/000000?text=+) #D2A825| 22 | `light_rail_4` | This is modelled after the [Light Rail (Phase 4)](https://en.wikipedia.org/wiki/Light_Rail_(MTR)) trains manufactured by Goninan. |
| Light Rail (Phase 5) | ![#D2A825](https://via.placeholder.com/16/D2A825/000000?text=+) #D2A825| 22 | `light_rail_5` | This is modelled after the [Light Rail (Phase 5)](https://en.wikipedia.org/wiki/Light_Rail_(MTR)) trains manufactured by CRRC. |
| R179 | ![#D5D5D5](https://via.placeholder.com/16/D5D5D5/000000?text=+) #D5D5D5 | 19 | `r179` | This is modelled after the New York Subway [R179](https://en.wikipedia.org/wiki/R179_(New_York_City_Subway_car)) subway cars manufactured by Bombardier Transportation. |
| Minecart | ![#666666](https://via.placeholder.com/16/666666/000000?text=+) #666666 | 1 | `minecart` | Although they look visually similar, these are different from Minecraft [minecarts](https://minecraft.gamepedia.com/Minecart). |

# Behaviour

The train doors will open if there are [platform blocks](https://github.com/jonafanho/Minecraft-Transit-Railway/wiki/Platform-Block) lining the platform. All train types must be boarded by walking onto the train. The train must be stopped at a platform to board passengers. Players can move around within the train car after boarding.

To alight, simply walk off the train when the train doors are open. In the case of an emergency, the player may press the dismount key (left shift by default), just like dismounting any other vehicle in Minecraft.

# Gallery

> <img alt="SP1900 Day" src="https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/trains/sp1900-day.png" width=512/><br>SP1900 in the day

> <img alt="SP1900 Mini Day" src="https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/trains/sp1900-mini-day.png" width=512/><br>SP1900 (Mini) in the day

> <img alt="C1141A Day" src="https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/trains/c1141a-day.png" width=512/><br>C1141A in the day

> <img alt="C1141A Mini Day" src="https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/trains/c1141a-mini-day.png" width=512/><br>C1141A (Mini) in the day

> <img alt="M Train Day" src="https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/trains/m-train-day.png" width=512/><br>M Train in the day

> <img alt="M Train Mini Day" src="https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/trains/m-train-mini-day.png" width=512/><br>M Train (Mini) in the day

> <img alt="CAF Tung Chung Line Train Day" src="https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/trains/a-train-tcl-day.png" width=512/><br>CAF Tung Chung Line Train in the day

> <img alt="CAF Tung Chung Line Train Mini Day" src="https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/trains/a-train-tcl-mini-day.png" width=512/><br>CAF Tung Chung Line Train (Mini) in the day

> <img alt="CAF Airport Express Train Day" src="https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/trains/a-train-ael-day.png" width=512/><br>CAF Airport Express Train in the day

> <img alt="SP1900 Night" src="https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/trains/sp1900-night.png" width=512/><br>SP1900 in the night

> <img alt="SP1900 Mini Night" src="https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/trains/sp1900-mini-night.png" width=512/><br>SP1900 (Mini) in the night

> <img alt="M Train Night" src="https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/trains/m-train-night.png" width=512/><br>M Train in the night

> <img alt="M Train Mini Night" src="https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/trains/m-train-mini-night.png" width=512/><br>M Train (Mini) in the night

> <img alt="CAF Tung Chung Line Train Night" src="https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/trains/a-train-tcl-night.png" width=512/><br>CAF Tung Chung Line Train in the night

> <img alt="CAF Tung Chung Line Train Mini Night" src="https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/trains/a-train-tcl-mini-night.png" width=512/><br>CAF Tung Chung Line Train (Mini) in the night

> <img alt="CAF Airport Express Train Night" src="https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/trains/a-train-ael-night.png" width=512/><br>CAF Airport Express Train in the night

> <img alt="Minecart Day" src="https://github.com/jonafanho/Minecraft-Transit-Railway/blob/master/images/trains/minecart-day.png" width=512/><br>Minecarts in the day