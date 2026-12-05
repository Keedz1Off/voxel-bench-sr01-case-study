# Граф: правила и сценарии

[README](README.md) · [Матрицы](MATRICES.md)

🟢 **Обычный** — допустимое действие или штатное поведение. 🩷 **Отрицательный** — попытка нарушить правило, неверный ввод или отказ/прерывание.

**Цвет не показывает успех или баг.** Результат указан отдельно. ПЛАН означает, что выполнение не подтверждено; АНАЛИЗ КОДА — статическую запись; ТЕСТ В КОДЕ — наличие assertions без заявления о свежем запуске.

**Normal (green) / negative (pink) describe scenario kind, not pass/fail.** Planned branches are not executed coverage. Original evidence and CI scope remain unchanged.

[PNG](docs/assets/boundary-matrix-graph.png) · [SVG](docs/assets/boundary-matrix-graph.svg) · [Obsidian Canvas](docs/assets/boundary-matrix-graph.canvas?raw=true) · [ZIP](docs/assets/boundary-matrix-graph.zip?raw=true)

## Obsidian

Скачай ZIP и распакуй. В Obsidian выбери **Open folder as vault / Открыть папку как хранилище**, затем открой `boundary-matrix-graph.canvas`. Ветки и карточки можно двигать. Изменение расположения не меняет результаты. В Canvas использованы обычные текстовые карточки и связи; плагины не требуются.

## Правила и сценарии

| Раздел / правило | 🟢 Обычный | 🩷 Отрицательный | Записанный результат правила |
| --- | --- | --- | --- |
| ATTESTER / [VX-ATTESTER](#vx-attester) | Разрешённая публикация через attester<br>**ПЛАН · НЕ ПРОВЕРЕНО** | Публикация в обход attester<br>**ПЛАН · НЕ ПРОВЕРЕНО** | Upstream implemented the attester boundary and records SR-01 closed; retained suite records 64 passes. |
| AUTHORSHIP / [VX-DIRECT](#vx-direct) | Создатель публикует собственный рецепт<br>**ПЛАН · НЕ ПРОВЕРЕНО** | Наблюдатель первым регистрирует чужой recipe ID<br>**ЗАПИСАНО** | Preserved direct-path PoC passed, demonstrating the original capture. |
| AUTHORSHIP / [VX-SIGNED](#vx-signed) | Подпись создателя с проверенным происхождением<br>**ПЛАН · НЕ ПРОВЕРЕНО** | Собственная подпись претендента на чужой ID<br>**АНАЛИЗ** | Original source accepts valid self-signature without provenance; fixed routes require the attester. |
| AUTHORSHIP / [VX-RELAY-CONTROL](#vx-relay-control) | Relay подписи автора сохраняет авторство<br>**ЗАПИСАНО** | Попытка relay присвоить чужое авторство<br>**ПЛАН · НЕ ПРОВЕРЕНО** | Control passed. |

## VX-ATTESTER

**Правило:** Publication must require the attester and eligible craft provenance.

**Записанный результат / статус:** Upstream implemented the attester boundary and records SR-01 closed; retained suite records 64 passes.

[Исходная строка](https://github.com/Keedz1Off/voxel-bench-sr01-case-study/blob/460d86fb32fbd4345af50e90ee0c146e7937b4a2/matrices/boundaries.json)

### 🟢 Обычный

Разрешённая публикация через attester

**Ожидаем:** Штатная операция выполняется с соблюдением правила.

**Основание:** ПЛАН · НЕ ПРОВЕРЕНО

**Результат:** Не запускался; предложенный сценарий.

### 🩷 Отрицательный

Публикация в обход attester

**Ожидаем:** Правило сохраняется; запрещённый эффект не возникает.

**Основание:** ПЛАН · НЕ ПРОВЕРЕНО

**Результат:** Не запускался; предложенный сценарий.


**Ограничения:** The attester remains trusted; current deployment and full app exploit chain were not revalidated.

## VX-DIRECT

**Правило:** Knowing an unclaimed ID alone must not authorize an outsider to become its author.

**Записанный результат / статус:** Preserved direct-path PoC passed, demonstrating the original capture.

[Исходная строка](https://github.com/Keedz1Off/voxel-bench-sr01-case-study/blob/460d86fb32fbd4345af50e90ee0c146e7937b4a2/matrices/boundaries.json)

### 🟢 Обычный

Создатель публикует собственный рецепт

**Ожидаем:** Штатная операция выполняется с соблюдением правила.

**Основание:** ПЛАН · НЕ ПРОВЕРЕНО

**Результат:** Не запускался; предложенный сценарий.

### 🩷 Отрицательный

Наблюдатель первым регистрирует чужой recipe ID

**Ожидаем:** Правило сохраняется; запрещённый эффект не возникает.

**Основание:** ЗАПИСАНО

**Результат:** См. записанный результат правила и исходные ограничения: Preserved direct-path PoC passed, demonstrating the original capture.

- [Подтверждающая запись](https://github.com/Keedz1Off/voxel-bench-sr01-case-study/blob/8ed2b57c5e51dd266fcb24844027444c86b06186/CASE-STUDY.md)
- [Подтверждающая запись](https://github.com/Keedz1Off/voxel-bench-sr01-case-study/blob/8ed2b57c5e51dd266fcb24844027444c86b06186/SOURCES.json)
- [Подтверждающая запись](https://github.com/ETH-GLOBAL-ONLINE/voxel-bench/blob/2734fc4e31a6763986a62d5bdf2704e770c1c71d/contracts/audit/evidence/historical-sr01-poc.log)

**Ограничения:** Favorable ordering needed; no reliable mempool race, production loss or fresh execution here.

## VX-SIGNED

**Правило:** A valid claimant signature must not be treated as proof of recipe ownership.

**Записанный результат / статус:** Original source accepts valid self-signature without provenance; fixed routes require the attester.

[Исходная строка](https://github.com/Keedz1Off/voxel-bench-sr01-case-study/blob/460d86fb32fbd4345af50e90ee0c146e7937b4a2/matrices/boundaries.json)

### 🟢 Обычный

Подпись создателя с проверенным происхождением

**Ожидаем:** Штатная операция выполняется с соблюдением правила.

**Основание:** ПЛАН · НЕ ПРОВЕРЕНО

**Результат:** Не запускался; предложенный сценарий.

### 🩷 Отрицательный

Собственная подпись претендента на чужой ID

**Ожидаем:** Правило сохраняется; запрещённый эффект не возникает.

**Основание:** АНАЛИЗ

**Результат:** См. записанный результат правила и исходные ограничения: Original source accepts valid self-signature without provenance; fixed routes require the attester.

- [Подтверждающая запись](https://github.com/Keedz1Off/voxel-bench-sr01-case-study/blob/8ed2b57c5e51dd266fcb24844027444c86b06186/CASE-STUDY.md)
- [Подтверждающая запись](https://github.com/Keedz1Off/voxel-bench-sr01-case-study/blob/8ed2b57c5e51dd266fcb24844027444c86b06186/SOURCES.json)

**Ограничения:** The original preserved PoC log does not execute this self-signed attack variant.

## VX-RELAY-CONTROL

**Правило:** Relaying a legitimate author's signature must credit that author, not the relayer.

**Записанный результат / статус:** Control passed.

[Исходная строка](https://github.com/Keedz1Off/voxel-bench-sr01-case-study/blob/460d86fb32fbd4345af50e90ee0c146e7937b4a2/matrices/boundaries.json)

### 🟢 Обычный

Relay подписи автора сохраняет авторство

**Ожидаем:** Штатная операция выполняется с соблюдением правила.

**Основание:** ЗАПИСАНО

**Результат:** См. записанный результат правила и исходные ограничения: Control passed.

- [Подтверждающая запись](https://github.com/Keedz1Off/voxel-bench-sr01-case-study/blob/8ed2b57c5e51dd266fcb24844027444c86b06186/CASE-STUDY.md)
- [Подтверждающая запись](https://github.com/ETH-GLOBAL-ONLINE/voxel-bench/blob/2734fc4e31a6763986a62d5bdf2704e770c1c71d/contracts/audit/evidence/historical-sr01-poc.log)
### 🩷 Отрицательный

Попытка relay присвоить чужое авторство

**Ожидаем:** Правило сохраняется; запрещённый эффект не возникает.

**Основание:** ПЛАН · НЕ ПРОВЕРЕНО

**Результат:** Не запускался; предложенный сценарий.


**Ограничения:** A valid relay is distinct from an attacker's independent first claim.

## Обновление

Источником представления служит `docs/graph-scenarios.json`. Исходные матрицы и исторические измерения при перерисовке не меняются.

```sh
python scripts/render_boundary_graph.py
python scripts/render_boundary_graph.py --check
```
