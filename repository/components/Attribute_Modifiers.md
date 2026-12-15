# Компонент «Attribute Modifiers»
Подробнее см. на [Minecraft Wiki](https://minecraft.wiki/w/Data_component_format#attribute_modifiers)

| Placeholder | Описание |
|-|-|
| `%itemcomponent_<slot>:attribute_modifiers:count%` <br><br> Пример: `%itemcomponent_mainhand:attribute_modifiers:count%` | Показывает количество модификаторов на предмете <br><br> **В других примерах используется, как `<index>` (счёт с 0)** |
| `%itemcomponent_<slot>:attribute_modifiers:<index>.amount%` <br><br> Пример: `%itemcomponent_mainhand:attribute_modifiers:0.amount%` | Показывает числовое значение |
| `%itemcomponent_<slot>:attribute_modifiers:<index>.id%` <br><br> Пример: `%itemcomponent_mainhand:attribute_modifiers:0.id%` | Показывает уникальный ID модификатора |
| `%itemcomponent_<slot>:attribute_modifiers:<index>.operation%` <br><br> Пример: `%itemcomponent_mainhand:attribute_modifiers:0.operation%` | Показывает тип операции |
| `%itemcomponent_<slot>:attribute_modifiers:<index>.type%` <br><br> Пример: `%itemcomponent_mainhand:attribute_modifiers:0.type%` | Показывает тип атрибута |
| `%itemcomponent_<slot>:attribute_modifiers:<index>.slot%` <br><br> Пример: `%itemcomponent_mainhand:attribute_modifiers:0.slot%` | Показывает слот применения |
