# Компонент «Attribute Modifiers»
Подробнее см. на [Minecraft Wiki](https://minecraft.wiki/w/Data_component_format#attribute_modifiers)

| Placeholder | Описание |
|-|-|
| `%itemcomponent_<slot>:attribute_modifiers:count%` <br><br> Пример: <br> `%itemcomponent_mainhand:attribute_modifiers:count%` | Показывает количество модификаторов на предмете <br><br> **В других примерах: его значения используются, как `<index>` (счёт с 0)** |
| `%itemcomponent_<slot>:attribute_modifiers:<index>.amount%` <br><br> Пример: <br> `%itemcomponent_mainhand:attribute_modifiers:0.amount%` | Показывает числовое значение модификатора |
| `%itemcomponent_<slot>:attribute_modifiers:<index>.id%` <br><br> Пример: <br> `%itemcomponent_mainhand:attribute_modifiers:0.id%` | Показывает уникальный ID модификатора |
| `%itemcomponent_<slot>:attribute_modifiers:<index>.operation%` <br><br> Пример: <br> `%itemcomponent_mainhand:attribute_modifiers:0.operation%` | Показывает тип операции модификатора |
| `%itemcomponent_<slot>:attribute_modifiers:<index>.slot%` <br><br> Пример: <br> `%itemcomponent_mainhand:attribute_modifiers:0.slot%` | Показывает слот модификатора |
| `%itemcomponent_<slot>:attribute_modifiers:<index>.type%` <br><br> Пример: <br> `%itemcomponent_mainhand:attribute_modifiers:0.type%` | Показывает тип модификатора |

## display
| Placeholder | Описание |
|-|-|
| `%itemcomponent_<slot>:attribute_modifiers:<index>.display.type%` <br><br> Примеры: <br> `%itemcomponent_mainhand:attribute_modifiers:0.display.type%` | Показывает режим отображения модификатора <br><br> `default`, `hidden`, `override` |
| `%itemcomponent_<slot>:attribute_modifiers:<index>.display.value%` <br> `%itemcomponent_<slot>:attribute_modifiers:<index>.display.value_plain%` <br><br> Пример: <br> `%itemcomponent_mainhand:attribute_modifiers:0.display.value%` <br> `%itemcomponent_mainhand:attribute_modifiers:0.display.value_plain%` | Показывает текст модификатора без форматирования (если режим `override`) |
| `%itemcomponent_<slot>:attribute_modifiers:<index>.display.value_minimessage%` <br><br> Пример: <br> `%itemcomponent_mainhand:attribute_modifiers:0.display.value_minimessage%` | Показывает текст модификатора в формате **MiniMessage** (если режим `override`) |
