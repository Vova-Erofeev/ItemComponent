# Компонент «Custom Model Data»
Подробнее см. на [Minecraft Wiki](https://minecraft.wiki/w/Data_component_format#custom_model_data)

## colors
| Placeholder | Описание |
|-|-|
| `%itemcomponent_<slot>:custom_model_data:colors%` <br> `%itemcomponent_<slot>:custom_model_data:colors.<index>%` <br><br> Пример: `%itemcomponent_mainhand:custom_model_data:colors%` <br> `%itemcomponent_mainhand:custom_model_data:colors.0%` | Показывает значение цвета из списка `colors` в формате HEX, используемое для окрашивания слоёв модели предмета в ресурспаке |

## flags
| Placeholder | Описание |
|-|-|
| `%itemcomponent_<slot>:custom_model_data:flags%` <br> `%itemcomponent_<slot>:custom_model_data:flags.<index>%` <br><br> Пример: `%itemcomponent_mainhand:custom_model_data:flags%` <br> `%itemcomponent_mainhand:custom_model_data:flags.0%` | Показывает значение из списка `flags`, используемое для переключения состояний модели в ресурспаке <br><br> `false` / `true` |

## floats
| Placeholder | Описание |
|-|-|
| `%itemcomponent_<slot>:custom_model_data:floats%` <br> `%itemcomponent_<slot>:custom_model_data:floats.<index>%` <br><br> Пример: `%itemcomponent_mainhand:custom_model_data:floats%` <br> `%itemcomponent_mainhand:custom_model_data:floats.0%` | Показывает дробное число из списка `floats`, используемое для выбора модели предмета в ресурспаке |

## strings
| Placeholder | Описание |
|-|-|
| `%itemcomponent_<slot>:custom_model_data:strings%` <br> `%itemcomponent_<slot>:custom_model_data:strings.<index>%` <br><br> Пример: `%itemcomponent_mainhand:custom_model_data:strings%` <br> `%itemcomponent_mainhand:custom_model_data:strings.0%` | Показывает строку из списка `strings` по которой ресурспак определяет вариант текстуры или модели |
