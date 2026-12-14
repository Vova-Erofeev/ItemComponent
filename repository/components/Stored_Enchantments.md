# Компонент «Stored Enchantments»
Подробнее см. на [Minecraft Wiki](https://minecraft.wiki/w/Data_component_format#stored_enchantments)

| Placeholder | Описание |
|-|-|
| `%itemcomponent_<slot>:stored_enchantments:count%` <br><br> Пример: `%itemcomponent_mainhand:stored_enchantments:count%` | Показывает количество зачарований на предмете |
| `%itemcomponent_<slot>:stored_enchantments:has.<enchantment>%` <br><br> Пример: `%itemcomponent_mainhand:stored_enchantments:has.power%` | Показывает есть ли зачарование на предмете <br><br> `false` / `true` |
| `%itemcomponent_<slot>:stored_enchantments:level.<enchantment>%` <br><br> Пример: `%itemcomponent_mainhand:stored_enchantments:level.power%` | Показывает уровень зачарования |
| `%itemcomponent_<slot>:stored_enchantments:list%` <br><br> Пример: `%itemcomponent_mainhand:stored_enchantments:list%` | Показывает список ID зачарований, находящихся на предмете |

> [!NOTE]
> Зачарования можно вводить двумя способами:
> - с префиксом. Например, `minecraft:power`
> - без префикса. Например, `power`
