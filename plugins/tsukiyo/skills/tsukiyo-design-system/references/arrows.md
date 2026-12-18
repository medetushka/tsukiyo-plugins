# Стрелки flow to design: клоны коннектора из FigJam

В файле дизайна скрипт не может создать новую стрелку: `figma.createConnector` там недоступен. Можно только **клонировать** коннектор, который уже лежит в файле. Поэтому один коннектор переносят из FigJam руками, один раз.

## Подготовка (делает человек, один раз)

1. Открой доску FigJam со схемой фичи, выдели любую стрелку, `Ctrl+C`.
2. В файле «Karsakbayev Medet — Tsukiyo» создай страницу `_service` (если её нет) и вставь стрелку туда `Ctrl+V`.
3. Больше её не трогай: это образец для всех клонов.

Нет коннектора в файле — **остановись и попроси пользователя вставить стрелку из FigJam**. Не рисуй стрелки векторами вместо коннекторов: в разделе «Flow to design» это ошибка.

## Правила

1. Каждый переход схемы FigJam — одна стрелка. Подпись — та же, что на стрелке в FigJam (действие пользователя). Переход без подписи в FigJam — без подписи.
2. **Соседние экраны в ряду** — `STRAIGHT`, из `RIGHT` источника в `LEFT` цели. Стрелка идёт на середине высоты экрана, заметки справа от экрана стоят выше середины (см. раздел «Flow to design»), поэтому стрелка их не задевает.
3. **Переход в следующую дорожку** (следующий ряд начинается под последним экраном предыдущего) — вертикальная `STRAIGHT`, из `BOTTOM` в `TOP`.
4. **Ветка** (свой ряд под экраном, где она начинается, первый экран в следующей колонке) — `ELBOWED`, из `BOTTOM` источника в `LEFT` цели: вниз под экраном, потом вправо в экран ветки.
5. Возврат назад или переход через несколько экранов — `ELBOWED` через коридор над подписями экранов; если коридор пересекает экран — сначала переставь экраны.
6. **Стрелка никогда не проходит через экран, подпись или заметку.** Проверяй скриншотом секции.
7. Линия толщиной 4, наконечник `ARROW_LINES` только на конце, цвет — `color/accent-pressed` (#5B86F0): 3,44 : 1 на белом фоне секции и 5,48 : 1 на `color/bg` — проходит WCAG 1.4.11 (≥ 3 : 1) на обоих фонах.
8. Имя слоя: `Стрелка · <подпись>` (или `Стрелка · <код> → <код>`, если подписи нет). Клон хранит имя образца — переименуй.
9. Удаление экрана удаляет привязанные к нему стрелки. Сначала перевяжи стрелку (`connectorStart`, `connectorEnd`) на новый экран, потом удаляй старый.

## Код

```js
// образец: коннектор, вставленный из FigJam на страницу _service
let src = null;
for (const p of figma.root.children) {
  await p.loadAsync();
  src = p.findAllWithCriteria({ types: ['CONNECTOR'] })[0];
  if (src) break;
}
if (!src) throw new Error('Нет стрелки: вставьте одну из FigJam на страницу _service');

const accent = await figma.variables.getVariableByIdAsync('VariableID:37:2486'); // color/accent-pressed

async function link(section, from, to, label, kind) {
  // kind: 'next' (в ряду) | 'down' (следующая дорожка) | 'branch' (ветка)
  const a = src.clone();
  section.appendChild(a);
  const m = { next: ['RIGHT', 'LEFT'], down: ['BOTTOM', 'TOP'], branch: ['BOTTOM', 'LEFT'] }[kind];
  a.connectorStart = { endpointNodeId: from.id, magnet: m[0] };
  a.connectorEnd   = { endpointNodeId: to.id,   magnet: m[1] };
  a.connectorLineType = kind === 'branch' ? 'ELBOWED' : 'STRAIGHT';
  a.connectorStartStrokeCap = 'NONE';
  a.connectorEndStrokeCap = 'ARROW_LINES';
  a.strokeWeight = 4;
  a.strokes = [figma.variables.setBoundVariableForPaint({ type: 'SOLID', color: { r: 0, g: 0, b: 0 } }, 'color', accent)];
  if (a.text) {
    await figma.loadFontAsync(a.text.fontName === figma.mixed ? { family: 'Inter', style: 'Medium' } : a.text.fontName);
    a.text.characters = label || '';
  }
  a.name = 'Стрелка · ' + (label || (from.name.split(' / ')[1] + ' → ' + to.name.split(' / ')[1]));
  return a;
}
```
