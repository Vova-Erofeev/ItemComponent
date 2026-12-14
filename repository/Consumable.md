# Consumable
Подробнее см. на [Minecraft Wiki](https://minecraft.wiki/w/Data_component_format#consumable)

### animation
| Placeholder | Описание |
|-|-|
| `%itemcomponent_<slot>:consumable:animation%` | Показывает тип анимации при съедании предмета |

### consume_seconds
| Placeholder | Описание |
|-|-|
| `%itemcomponent_<slot>:consumable:consume_seconds%` | Показывает количество секунд для съедания предмета  |

### has_consume_particles
| Placeholder | Описание |
|-|-|
| `%itemcomponent_<slot>:consumable:has_consume_particles%` | Показывает, выделяются ли частицы при съедании предмета |

## on_consume_effects
| Placeholder | Result |
|-|-|
| `%itemcomponent_<slot>:consumable:on_consume_effects.<line>.type%` | Показывает тип <br><br> `apply_effects` / `clear_all_effects` / `play_sound` / `remove_effects` / `teleport_randomly` |
