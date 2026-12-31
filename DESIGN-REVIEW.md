# Design review

## First pass: frontend-design

Purpose: a renovation estimator used to enter quantities, check rates and export a document. The estimate itself is the opening visual, not a fictional floor plan.

Tokens: canvas `#f3f5f6`, surface `#ffffff`, graphite `#26343a`, secondary text `#637078`, petrol `#24565f`, rules `#d5dde0`. Manrope 400/500/600 is bundled locally with Cyrillic. Numeric amounts use tabular figures. Spacing follows 4/8/12/16/20/24/32/40/48/64.

Layout: left aligned title and project commands, compact project details, room editor at left and sticky estimate at right. Mobile stacks the estimate below the room editor. Neutral dividers group rows; the total and primary export action receive the accent.

```text
Смета Просто                         Помощь   Тарифы
Смета на ремонт                  Пример  Открыть  Сохранить
Название  Заказчик  Исполнитель  Адрес  Дата
Комнаты / размеры / строки        Итог / поправки / экспорт
Справка / тарифы / приватность
```

Review against brief: discarded the brochure layout, oversized hero and fictional plan. Kept project details visible rather than collapsed: they are short, are part of the exported document and need no extra interaction. The room editor starts within the first screen. Rows are differentiated by structure rather than identical floating cards. No functional logic, IDs or data attributes are to change.

## Second pass: unslop-ui --surface

- [x] Read frontend-design, unslop-ui and references/tokens.md.
- [x] Run load_unslop.py (bundled writing rules).
- [x] Count before: 50 regex candidates.
- [x] Read all visible strings. Verdict: heavy in the original UI.
- [x] Edit copy/chrome/surface after layout pass.
- [x] Count again with identical command: 1 remaining heuristic candidate.
- [x] Review desktop and mobile, exports and persistence.
- [x] Report kept cases and rewrites below.

Both counts used Python 3.13 with `PYTHONIOENCODING=utf-8`, `count_tells.py --surface C:\Users\remardo\webprojects\estimate\src`. Automated candidates total 50 → 1. Manual rows are marked below because the heuristic did not recognize the original markup.

| Rule | Before | After | Kept |
|---|---:|---:|---:|
| U1 eyebrow (manual) | 7 | 0 | 0 |
| U2 decorative numbering | 6 | 0 | 0 |
| U6 status string | 1 | 1 | 1 |
| U8 slogans (manual) | 4 | 0 | 0 |
| U9 decorative badges (manual) | 2 | 0 | 0 |
| U10 static dot (manual) | 1 | 0 | 0 |
| unslop 13 em dash | 8 | 0 | 0 |
| U17 gradient or glow | 2 | 0 | 0 |
| U18 off-scale spacing | 32 | 0 | 0 |
| U19 extra-heavy weight | 1 | 0 | 0 |
| U20 decorative motion | 0 | 0 | 0 |

**Rewritten**

- «Ремонт начинается с понятной сметы» → «Смета на ремонт» (U8, unslop 27).
- «Как это работает» → «Инструкция» (U3).
- «Смета Просто — главная» → «Смета Просто, главная» (unslop 13; accessible name retained).
- «Ваша смета» → «Итог сметы» (U7, concrete purpose).
- «От размеров до документа за три шага» → «Как составить смету» (U8).
- «Опишите комнаты» → «Измерьте комнаты»; «Введите длину, ширину, высоту и площадь проёмов. Площади считаются автоматически» → «Введите длину, ширину, высоту и площадь окон и дверей. Для сложной геометрии укажите объёмы работ вручную» (U3; preserves the supported manual quantity option).
- «Добавьте ваши цены» → «Укажите работы и цены»; «Выберите нужные работы, добавьте материалы и отдельные расходы: доставку или вывоз мусора» → «Отключите ненужные строки. Добавьте материалы, доставку и другие расходы со своими ставками» (U3, unslop 29).
- «Поделитесь сметой» → «Сохраните результат»; «Сохраните PDF через диалог печати или откройте CSV в Excel. JSON пригодится для продолжения работы» → «PDF и CSV подойдут для согласования. JSON сохранит проект для дальнейшего редактирования» (U4).
- «Начните бесплатно. Работайте с пользой» → «Тарифы» (U8).
- «0 ₽, навсегда для MVP» → «Бесплатно» (U5).
- «В ПЛАНАХ · ОПЛАТА НЕ ПОДКЛЮЧЕНА» → «Планируемая подписка. Оплата пока не подключена» (U6, U9; factual restriction retained as prose).
- «/ месяц, планируемая цена» → «в месяц, планируемая цена» (unslop 31).
- «Подписка появится после запуска этих функций. Сейчас списаний нет» → «Подписка появится после запуска этих функций. Все возможности текущей версии бесплатны» (U3; current code has no paid restrictions).
- «Ответы до начала ремонта» → «Вопросы о расчёте» (U3).
- «✓ Сохранено в этом браузере» → «Сохранено в этом браузере» (U11).
- «Сохранение недоступно — скачайте JSON» → «Сохранение недоступно. Скачайте JSON» (unslop 13).
- «Расценки в примере демонстрационные. Замените их ценами вашего мастера и поставщика. Расчёт предварительный» → «Расценки демонстрационные. Укажите цены исполнителя и поставщика перед согласованием сметы» (U4, unslop 28).
- «Проёмы — общая площадь окон и дверей, которую вычитаем из стен. Потолок равен площади пола; сложные комнаты разбейте на прямоугольники» → «Площадь окон и дверей вычитается из стен. Потолок равен площади пола. Для сложной геометрии задайте объёмы вручную» (unslop 13, 28).
- «Запас увеличивает количество материалов. Скидка применяется ко всей смете, резерв — к сумме после скидки» → «Запас увеличивает количество материалов. Скидка действует на всю смету. Резерв считается после скидки» (unslop 13, 28).
- «Распечатать / сохранить PDF ↗» → «Распечатать / сохранить PDF»; «Скачать для Excel (CSV) ↓» → «Скачать для Excel (CSV)»; «Сохранить JSON ↓» → «Сохранить JSON» (U11).
- «Сравнить прайсы ↗» → «Сравнить прайсы»; «Печать этикеток ↗» → «Печать этикеток» (U11).
- «Начальные цены — пример, а не рыночный прайс» → «Начальные цены демонстрационные» (unslop 13).
- «Сервис не вычитает пересечения стен между такими зонами — скорректируйте объёмы вручную» → «Сервис не вычитает пересечения стен между зонами. Скорректируйте объёмы вручную» (unslop 13, 28).
- «Проёмы больше площади стен — проверьте размеры» → «Проёмы больше площади стен. Проверьте размеры» (unslop 13).
- «N комн. · X м² по полу» → «Площадь пола: X м²» (U6; room names remain directly below).
- «Двухкомнатная квартира · пример» → «Пример квартиры с двумя комнатами» in the demo data (U6).
- Added visible labels «Учесть» and «Название работы или материала» to previously unnamed-on-screen input controls (U7 accessibility guardrail). Existing aria-labels remain.

**Kept on purpose**

- One U6 heuristic candidate in the print template: floor/wall/ceiling areas are three distinct measured quantities needed in the exported specification. They are data, not status decoration.
- The empty-value em dash in printed requisites remains. It is explicitly exempt from unslop 13.
- Demonstration prices, preliminary-estimate disclosure, storage limitations, future subscription status and advertising consent remain because they affect user decisions.
- Delete icon buttons retain accessible names. Plus/minus in FAQ indicates disclosure state. No opacity is applied to disabled item rows, so their text stays readable.

**Validation**

- `npm test`: 4 calculation/import tests pass. `npm run build`: passes, local Cyrillic and Latin font assets included.
- `LOCAL=1 node ../launch-ops/ui-review.cjs estimate`: 1440px desktop screenshot inspected; 33 controls above the fold; 360px, 390px and 768px widths have no horizontal overflow; zero page errors and zero axe WCAG A/AA violations.
- `LOCAL=1 node ../launch-ops/flows.cjs estimate`: edits and totals, JSON export/import, persistence, CSV and print/PDF pass; no unexpected advertising requests.
- Calculation source is unchanged. Existing actions, data attributes and IDs are preserved. Print stylesheet remains last so screen styles do not override the document.
- Follow-up display correction requested during review: automatic quantity inputs now display their computed base area, not the dormant manual quantity. They refresh when room dimensions change. Material allowance remains in the line result. Browser assertions passed for walls 34.8 → 40.2, floor 12 → 15, and switching to manual restores the unchanged manual quantity 1. Calculations and stored project model are unchanged. Repeated build, tests and browser flows pass; final tell count remains 1.
