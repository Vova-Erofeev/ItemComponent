# Компонент «Attribute Modifiers»
Подробнее см. на [Minecraft Wiki](https://minecraft.wiki/w/Data_component_format#attribute_modifiers)

| Placeholder | Описание |
|-|-|
| `%itemcomponent_<slot>:attribute_modifiers:count%` <br><br> Пример: `%itemcomponent_mainhand:attribute_modifiers:count%` | Показывает количество модификаторов <br><br> **В других примерах используется, как `<index>` (счёт с 0)** |
| `%itemcomponent_<slot>:attribute_modifiers:<index>.amount%` <br><br> Пример: `%itemcomponent_mainhand:attribute_modifiers:0.amount%` | Показывает числовое значение модификатора |
| `%itemcomponent_<slot>:attribute_modifiers:<index>.display%` <br><br> Пример: `%itemcomponent_mainhand:attribute_modifiers:0.display%` | Показывает режим отображения модификатора <br><br> `default`, `hidden`, `override` |
| `%itemcomponent_<slot>:attribute_modifiers:<index>.display_text%` <br><br> Пример: `%itemcomponent_mainhand:attribute_modifiers:0.display_text%` | Показывает текст модификатора без форматирования (если режим `override`) |
| `%itemcomponent_<slot>:attribute_modifiers:<index>.display_text_mm%` <br><br> Пример: `%itemcomponent_mainhand:attribute_modifiers:0.display_text_mm%` | Показывает текст модификатора в формате **MiniMessage** (если режим `override`) |
| `%itemcomponent_<slot>:attribute_modifiers:<index>.id%` <br><br> Пример: `%itemcomponent_mainhand:attribute_modifiers:0.id%` | Показывает уникальный ID модификатора |
| `%itemcomponent_<slot>:attribute_modifiers:<index>.operation%` <br><br> Пример: `%itemcomponent_mainhand:attribute_modifiers:0.operation%` | Показывает тип операции модификатора |
| `%itemcomponent_<slot>:attribute_modifiers:<index>.type%` <br><br> Пример: `%itemcomponent_mainhand:attribute_modifiers:0.type%` | Показывает тип модификатора |
| `%itemcomponent_<slot>:attribute_modifiers:<index>.slot%` <br><br> Пример: `%itemcomponent_mainhand:attribute_modifiers:0.slot%` | Показывает слот применения модификатора |
