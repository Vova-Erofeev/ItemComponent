# Компонент «Equippable»
Подробнее см. на [Minecraft Wiki](https://minecraft.wiki/w/Data_component_format#equippable)

| Placeholder | Описание |
|-|-|
| `%itemcomponent_<slot>:equippable:allowed_entities%` <br><br> Пример: <br> `%itemcomponent_mainhand:equippable:allowed_entities%` | Кто может надевать предмет |
| `%itemcomponent_<slot>:equippable:asset_id%` <br><br> Пример: <br> `%itemcomponent_mainhand:equippable:asset_id%` | ID модели надетого предмета |
| `%itemcomponent_<slot>:equippable:camera_overlay%` <br><br> Пример: <br> `%itemcomponent_mainhand:equippable:camera_overlay%` | ID текстуры оверлея на экране при надевании предмета (как у тыквы) |
| `%itemcomponent_<slot>:equippable:can_be_sheared%` <br><br> Пример: <br> `%itemcomponent_mainhand:equippable:can_be_sheared%` | Можно ли снять предмет, используя ножницы <br><br> `false` / `true` |
| `%itemcomponent_<slot>:equippable:damage_on_hurt%` <br><br> Пример: <br> `%itemcomponent_mainhand:equippable:damage_on_hurt%` | Теряет ли предмет прочность при получении урона по тому, кто её надел <br><br> `false` / `true` |
| `%itemcomponent_<slot>:equippable:dispensable%` <br><br> Пример: <br> `%itemcomponent_mainhand:equippable:dispensable%` | Может ли предмет надеваться из раздатчика <br><br> `false` / `true` |
| `%itemcomponent_<slot>:equippable:equip_on_interact%` <br><br> Пример: <br> `%itemcomponent_mainhand:equippable:equip_on_interact%` | Можно ли надеть предмет на сущность, используя ПКМ <br><br> `false` / `true` |
| `%itemcomponent_<slot>:equippable:equip_sound%` <br><br> Пример: <br> `%itemcomponent_mainhand:equippable:equip_sound%` | ID звука при надевании предмета |
| `%itemcomponent_<slot>:equippable:shearing_sound%` <br><br> Пример: <br> `%itemcomponent_mainhand:equippable:shearing_sound%` | ID звука при снятии предмета, используя ножницы |
| `%itemcomponent_<slot>:equippable:slot%` <br><br> Пример: <br> `%itemcomponent_mainhand:equippable:slot%` | Слот для надевания предмета |
| `%itemcomponent_<slot>:equippable:swappable%` <br><br> Пример: <br> `%itemcomponent_mainhand:equippable:swappable%` | Можно ли быстро менять экипировку из слота, используя ПКМ <br><br> `false` / `true` |
