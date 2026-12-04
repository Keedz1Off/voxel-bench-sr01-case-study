# Матрицы: короткое представление

[README](README.md) · [Маршрут по кейсу](GUIDE.md) · [Общий словарь MatrixBound](https://github.com/Keedz1Off/MatrixBound/blob/main/docs/READING-GUIDE.md)

Эта страница генерируется из файлов данного репозитория. Она не запускает исходный эксперимент и не добавляет новый результат. Дата, версия, классификация и режим CI описаны в GUIDE.md.

В индексе **4 строк**. Строка матрицы не равна отдельной новой уязвимости.

| ID | Правило | Записанное наблюдение | Статус / тип записи |
| --- | --- | --- | --- |
| [VX-ATTESTER](#vx-attester) | Publication must require the attester and eligible craft provenance. | Upstream implemented the attester boundary and records SR-01 closed; retained suite records 64 passes. | upstream_fix_source_and_historical_results_reviewed |
| [VX-DIRECT](#vx-direct) | Knowing an unclaimed ID alone must not authorize an outsider to become its author. | Preserved direct-path PoC passed, demonstrating the original capture. | historical_finding_fixed_upstream |
| [VX-SIGNED](#vx-signed) | A valid claimant signature must not be treated as proof of recipe ownership. | Original source accepts valid self-signature without provenance; fixed routes require the attester. | source_supported_variant_with_fixed_regression_coverage |
| [VX-RELAY-CONTROL](#vx-relay-control) | Relaying a legitimate author's signature must credit that author, not the relayer. | Control passed. | historical_control_passed |

## VX-ATTESTER

**Правило:** Publication must require the attester and eligible craft provenance.

**Граница:** Public claimant -&gt; trusted publication relay

**Сценарий:** Restrict both contract publication routes; verify claimant eligibility in the agent.

**Oracle:** Implemented fix source, regression source and retained fixed-suite output.

**Ограничения:** The attester remains trusted; current deployment and full app exploit chain were not revalidated.

[Исходная матрица](matrices/ATTESTER.json) · [Индекс](matrices/boundaries.json)

**Подтверждающие записи:**

- [Открыть запись](https://github.com/Keedz1Off/voxel-bench-sr01-case-study/blob/8ed2b57c5e51dd266fcb24844027444c86b06186/CASE-STUDY.md)
- [Открыть запись](https://github.com/Keedz1Off/voxel-bench-sr01-case-study/blob/8ed2b57c5e51dd266fcb24844027444c86b06186/SOURCES.json)
- [Открыть запись](https://github.com/ETH-GLOBAL-ONLINE/voxel-bench/blob/2734fc4e31a6763986a62d5bdf2704e770c1c71d/contracts/audit/evidence/2026-09-12-hardhat-test.log)

<details>
<summary>Полное записанное наблюдение</summary>

```text
Upstream implemented the attester boundary and records SR-01 closed; retained suite records 64 passes.
```

</details>

## VX-DIRECT

**Правило:** Knowing an unclaimed ID alone must not authorize an outsider to become its author.

**Граница:** Recipe ID knowledge -&gt; author registration

**Сценарий:** Observer submits a direct publication claim before the creator.

**Oracle:** Recorded author, creator's later claim, and future royalty attribution in the retained PoC.

**Ограничения:** Favorable ordering needed; no reliable mempool race, production loss or fresh execution here.

[Исходная матрица](matrices/AUTHORSHIP.json) · [Индекс](matrices/boundaries.json)

**Подтверждающие записи:**

- [Открыть запись](https://github.com/Keedz1Off/voxel-bench-sr01-case-study/blob/8ed2b57c5e51dd266fcb24844027444c86b06186/CASE-STUDY.md)
- [Открыть запись](https://github.com/Keedz1Off/voxel-bench-sr01-case-study/blob/8ed2b57c5e51dd266fcb24844027444c86b06186/SOURCES.json)
- [Открыть запись](https://github.com/ETH-GLOBAL-ONLINE/voxel-bench/blob/2734fc4e31a6763986a62d5bdf2704e770c1c71d/contracts/audit/evidence/historical-sr01-poc.log)

<details>
<summary>Полное записанное наблюдение</summary>

```text
Preserved direct-path PoC passed, demonstrating the original capture.
```

</details>

## VX-SIGNED

**Правило:** A valid claimant signature must not be treated as proof of recipe ownership.

**Граница:** Wallet consent -&gt; recipe provenance

**Сценарий:** Claimant signs their own first claim for someone else's unregistered ID.

**Oracle:** Vulnerable source and fixed regression source, separated from the retained direct-path PoC.

**Ограничения:** The original preserved PoC log does not execute this self-signed attack variant.

[Исходная матрица](matrices/AUTHORSHIP.json) · [Индекс](matrices/boundaries.json)

**Подтверждающие записи:**

- [Открыть запись](https://github.com/Keedz1Off/voxel-bench-sr01-case-study/blob/8ed2b57c5e51dd266fcb24844027444c86b06186/CASE-STUDY.md)
- [Открыть запись](https://github.com/Keedz1Off/voxel-bench-sr01-case-study/blob/8ed2b57c5e51dd266fcb24844027444c86b06186/SOURCES.json)

<details>
<summary>Полное записанное наблюдение</summary>

```text
Original source accepts valid self-signature without provenance; fixed routes require the attester.
```

</details>

## VX-RELAY-CONTROL

**Правило:** Relaying a legitimate author's signature must credit that author, not the relayer.

**Граница:** Relayer identity -&gt; signed author

**Сценарий:** Attacker relays the legitimate author's valid signature.

**Oracle:** Retained signed-relay control output.

**Ограничения:** A valid relay is distinct from an attacker's independent first claim.

[Исходная матрица](matrices/AUTHORSHIP.json) · [Индекс](matrices/boundaries.json)

**Подтверждающие записи:**

- [Открыть запись](https://github.com/Keedz1Off/voxel-bench-sr01-case-study/blob/8ed2b57c5e51dd266fcb24844027444c86b06186/CASE-STUDY.md)
- [Открыть запись](https://github.com/ETH-GLOBAL-ONLINE/voxel-bench/blob/2734fc4e31a6763986a62d5bdf2704e770c1c71d/contracts/audit/evidence/historical-sr01-poc.log)

<details>
<summary>Полное записанное наблюдение</summary>

```text
Control passed.
```

</details>

## Обновление представления

```sh
python scripts/render_matrix_view.py
python scripts/render_matrix_view.py --check
```

Изменение этой страницы не меняет историческое evidence. Результат конкретного нового запуска ищи в его логе и артефактах.
