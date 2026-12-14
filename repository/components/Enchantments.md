# Компонент «Enchantments»
Подробнее см. на [Minecraft Wiki](https://minecraft.wiki/w/Data_component_format#enchantments)

| Placeholder | Описание |
|-|-|
| `%itemcomponent_<slot>:enchantments:count%` <br><br> Пример: `%itemcomponent_mainhand:enchantments:count%` | Показывает количество зачарований на предмете |
| `%itemcomponent_<slot>:enchantments:has.<enchantment>%` <br><br> Пример: `%itemcomponent_mainhand:enchantments:has.power%` | Показывает есть ли зачарование на предмете <br><br> `false` / `true` |
| `%itemcomponent_<slot>:enchantments:level.<enchantment>%` <br><br> Пример: `%itemcomponent_mainhand:enchantments:level.sharpness%` | Показывает уровень зачарования |
| `%itemcomponent_<slot>:enchantments:list%` <br><br> Пример: `%itemcomponent_mainhand:enchantments:list%` | Показывает список ID зачарований, находящихся на предмете |

> [!NOTE]
> Зачарования можно вводить двумя способами:
> - с префиксом. Например, `minecraft:power`
> - без префикса. Например, `power`
