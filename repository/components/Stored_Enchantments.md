# Компонент «Stored Enchantments»
Подробнее см. на [Minecraft Wiki](https://minecraft.wiki/w/Data_component_format#stored_enchantments)

> [!NOTE]
> Зачарования можно вводить двумя способами:
> - с префиксом. Например, `minecraft:power`
> - без префикса. Например, `power`

| Placeholder | Описание |
|-|-|
| `%itemcomponent_<slot>:stored_enchantments:count%` <br><br> Пример: <br> `%itemcomponent_mainhand:stored_enchantments:count%` | Показывает количество зачарований <br><br> **В других примерах: его значения используются, как `<index>` (счёт с 0)** |
|ㅤ|ㅤ|
| `%itemcomponent_<slot>:stored_enchantments:all.id%` <br><br> Пример: <br> `%itemcomponent_mainhand:stored_enchantments:all.id%` | Показывает все строчки со списком ID зачарований |
| `%itemcomponent_<slot>:stored_enchantments:<index>.id%` <br><br> Пример: <br> `%itemcomponent_mainhand:stored_enchantments:<index>.id%` | Показывает ID зачарований |
|ㅤ|ㅤ|
| `%itemcomponent_<slot>:stored_enchantments:all.id_and_level%` <br><br> Пример: <br> `%itemcomponent_mainhand:stored_enchantments:all.id_and_level%` | Показывает все строчки со списком ID и уровней зачарований |
| `%itemcomponent_<slot>:stored_enchantments:<index>.id_and_level%` <br><br> Пример: <br> `%itemcomponent_mainhand:stored_enchantments:<index>.id_and_level%` | Показывает ID и уровень зачарований |
|ㅤ|ㅤ|
| `%itemcomponent_<slot>:stored_enchantments:all.level%` <br><br> Пример: <br> `%itemcomponent_mainhand:stored_enchantments:all.level%` | Показывает все строчки со списком уровней зачарований |
| `%itemcomponent_<slot>:stored_enchantments:<index>.level%` <br><br> Пример: <br> `%itemcomponent_mainhand:stored_enchantments:<index>.level%` | Показывает уровень зачарований |

## Другое
| Placeholder | Описание |
|-|-|
| `%itemcomponent_<slot>:stored_enchantments:has.<enchantment>%` <br><br> Пример: <br> `%itemcomponent_mainhand:stored_enchantments:has.power%` | Показывает, есть ли зачарование <br><br> (`false` / `true`) |
| | |
| `%itemcomponent_<slot>:stored_enchantments:level.<enchantment>%` <br><br> Пример: <br> `%itemcomponent_mainhand:stored_enchantments:level.power%` | Показывает уровень зачарования |
