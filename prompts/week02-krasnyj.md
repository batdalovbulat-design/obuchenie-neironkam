# Промпты недели 2 — 🔴 Продвинутый уровень

Промпты и настройки для Flux (ComfyUI), img2img, ControlNet-подобного
контроля и апскейла.
Урок: `weeks/02-generaciya-kartinok/03-prodvinutyj-uroven.md`.
Проверено: 2026-08-03.

**🇷🇺 Доступ из РФ:** локальный стек (ComfyUI + открытые веса Flux +
Upscayl) работает без VPN и зарубежных карт; зарубежные облачные GPU
и Topaz/Magnific — оплата зарубежной картой через посредников.
Подробности — раздел «🇷🇺 Доступ из РФ» в уроке.

Для Flux пишем на английском, полными предложениями, подробно —
модель хорошо держит длинные промпты. Русский понимает ограниченно.

## 1. img2img от «серой» модели (практика 1)

Исходник: скриншот простого массового решения из Revit / 3ds Max /
SketchUp (без материалов, «серая» геометрия).

Промпт:

```
photorealistic architectural render, contemporary residential building,
dark clinker brick and large glass panels, warm evening light, people
walking, green courtyard, overcast sky soft shadows, high detail,
professional archviz photography
```

Негатив / исключения (если интерфейс поддерживает):

```
cartoon, painting, distorted geometry, warped windows, extra floors,
blurry, oversaturated
```

Матрица denoising strength для эксперимента:

| denoise | Что ожидать |
|---|---|
| 0.40 | Геометрия полностью ваша, «подкраска» — часто бледно |
| 0.55 | Рабочая зона: геометрия узнаётся, материалы и свет — от модели |
| 0.70 | Только композиция от исходника, детали модель перепридумала |

Подберите значение, где балконы/окна ещё совпадают с вашей моделью,
а картинка уже «живая».

## 2. Контроль композиции depth / lineart (практика 2)

Тот же исходник + контрольная карта (depth — для объёмов и перспективы;
lineart/MLSD — для чётких прямых фасадов).

Промпт:

```
modern apartment building, red brick facades with white concrete frames,
ground floor glass storefronts, clear summer day, blue sky, trees along
the street, architectural photography, 50mm lens
```

Проверка: наложите результат на исходник с прозрачностью 50% —
углы здания, ритм окон и линия кровли должны совпадать.

## 3. Серия «одно здание — разное время суток» (практика 3)

Зафиксируйте seed и контрольную карту; меняйте только описание света:

```
…warm evening light, windows glowing amber, street lamps on, deep blue
sky…
```

```
…soft morning light, long shadows, light haze, cool tones…
```

```
…overcast midday, even diffuse light, muted colors…
```

## 4. Inpainting — точечная правка

Выделите область (маской) и промптом опишите только её:

```
mature linden trees with dense green crowns, people resting on benches
```

Типовые области: озеленение, небо, люди, автомобили, витрины первого этажа.

## 5. Апскейл (практика 4)

- «Честный» апскейл (Upscayl / ноды ComfyUI): увеличение ×2–×4,
  детали не выдумываются — смотреть, не размылись ли фактуры.
- «Фантазирующий» апскейл (Magnific и подобные): сила креативности
  на минимум, иначе перерисует окна и декор; обязательно сверить
  детали на 100% зуме с оригиналом.

Контрольные точки при сравнении: ритм окон, швы кирпичной кладки,
перила, номерные таблички, текст на вывесках.
