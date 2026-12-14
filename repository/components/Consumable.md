# Компонент «Consumable»
Подробнее см. на [Minecraft Wiki](https://minecraft.wiki/w/Data_component_format#consumable)

### animation
| Placeholder | Описание |
|-|-|
| `%itemcomponent_<slot>:consumable:animation%` <br><br> Пример: `%itemcomponent_mainhand:consumable:animation%` | Показывает ID анимации, воспроизводящейся во время съедания предмета <br><br> `block`, `bow`, `brush`, `bundle`, `crossbow`, `drink`, `eat`, `none`, `spear`, `spyglass`, `toot_horn`, `trident` |

### consume_seconds
| Placeholder | Описание |
|-|-|
| `%itemcomponent_<slot>:consumable:consume_seconds%` <br><br> Пример: `%itemcomponent_mainhand:consumable:consume_seconds%` | Показывает количество секунд для съедания предмета  |

### has_consume_particles
| Placeholder | Описание |
|-|-|
| `%itemcomponent_<slot>:consumable:has_consume_particles%` <br><br> Пример: `%itemcomponent_mainhand:consumable:has_consume_particles%` | Показывает, выделяются ли частицы при съедании предмета <br><br> `false` / `true` |

### sound
| Placeholder | Описание |
|-|-|
| `%itemcomponent_<slot>:consumable:sound%` <br><br> Пример: `%itemcomponent_mainhand:consumable:sound%` | Показывает ID звука, воспроизводящегося во время съедания предмета |

## on_consume_effects
| Placeholder | Описание |
|-|-|
| `%itemcomponent_<slot>:consumable:on_consume_effects.count%` <br><br> Пример: `%itemcomponent_mainhand:consumable:on_consume_effects.count%` | Показывает количество строк <br><br> **В других примерах используется, как** `<line_1>` (счёт с 0) |
| `%itemcomponent_<slot>:consumable:on_consume_effects.<line_1>.type%` <br><br> Пример: `%itemcomponent_mainhand:consumable:on_consume_effects.0.type%` | Показывает тип эффекта при съедании предмета <br><br> `apply_effects`, `clear_all_effects`, `play_sound`, `remove_effects`, `teleport_randomly` |

### on_consume_effects/type/apply_effects
| Placeholder | Описание |
|-|-|
| `%itemcomponent_<slot>:consumable:on_consume_effects.<line_1>.effects.count%` <br><br> Пример: `%itemcomponent_mainhand:consumable:on_consume_effects.0.effects.count%` | Показывает количество применяемых эффектов <br><br> **В других примерах используется, как** `<line_2>` (счёт с 0) |
| `%itemcomponent_<slot>:consumable:on_consume_effects.<line_1>.effects.<line_2>.ambient%` <br><br> Пример: `%itemcomponent_mainhand:consumable:on_consume_effects.0.effects.0.ambient%` | Показывает, должен ли эффект быть менее навязчивым на экране <br><br> `false` / `true` |
| `%itemcomponent_<slot>:consumable:on_consume_effects.<line_1>.effects.<line_2>.amplifier%` <br><br> Пример: `%itemcomponent_mainhand:consumable:on_consume_effects.0.effects.0.amplifier%` | Показывает силу эффекта |
| `%itemcomponent_<slot>:consumable:on_consume_effects.<line_1>.effects.<line_2>.duration%` <br><br> Пример: `%itemcomponent_mainhand:consumable:on_consume_effects.0.effects.0.duration%` | Показывает длительность эффекта |
| `%itemcomponent_<slot>:consumable:on_consume_effects.<line_1>.effects.<line_2>.id%` <br><br> Пример: `%itemcomponent_mainhand:consumable:on_consume_effects.0.effects.0.id%` | Показывает ID эффекта |
| `%itemcomponent_<slot>:consumable:on_consume_effects.<line_1>.effects.<line_2>.show_icon%` <br><br> Пример: `%itemcomponent_mainhand:consumable:on_consume_effects.0.effects.0.show_icon%` | Показывает, отображается ли иконка эффекта <br><br> `false` / `true` |
| `%itemcomponent_<slot>:consumable:on_consume_effects.<line_1>.effects.<line_2>.show_particles%` <br><br> Пример: `%itemcomponent_mainhand:consumable:on_consume_effects.0.effects.0.show_particles%` | Показывает, отображаются ли частицы от эффекта <br><br> `false` / `true` |
| `%itemcomponent_<slot>:consumable:on_consume_effects.<line_1>.probability%` <br><br> Пример: `%itemcomponent_mainhand:consumable:on_consume_effects.0.probability%` | Показывает шанс срабатывания эффекта |

### on_consume_effects/type/play_sound
| Placeholder | Описание |
|-|-|
| `%itemcomponent_<slot>:consumable:on_consume_effects.<line_1>.sound%` <br><br> Пример: `%itemcomponent_mainhand:consumable:on_consume_effects.0.sound%` | Показывает ID звука, воспроизводящегося при съедании предмета |

### on_consume_effects/type/remove_effects
| Placeholder | Описание |
|-|-|
| `%itemcomponent_<slot>:consumable:on_consume_effects.<line_1>.remove_effects%` <br><br> Пример: `%itemcomponent_mainhand:consumable:on_consume_effects.0.remove_effects%` | Показывает ID эффектов, снимающихся при съедании предмета |

### on_consume_effects/type/teleport_randomly
| Placeholder | Описание |
|-|-|
| `%itemcomponent_<slot>:consumable:on_consume_effects.<line_1>.diameter%` <br><br> Пример: `%itemcomponent_mainhand:consumable:on_consume_effects.0.diameter%` | Показывает диаметр, в пределах которого можно телепортироваться |
