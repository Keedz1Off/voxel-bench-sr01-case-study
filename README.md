# Voxel Bench SR-01: claiming someone else's recipe

<!-- matrixbound-navigation -->
**[Начать с объяснения](GUIDE.md)** · [Читать матрицы без большого JSON](MATRICES.md) · [Основной метод MatrixBound](https://github.com/Keedz1Off/MatrixBound) · [Контекст для ИИ](AI_CONTEXT.md)
<!-- /matrixbound-navigation -->

**Status:** publicly acknowledged finding, fixed upstream. My documented security contribution to **ETHOnline 2026**.

- **Expected:** only an eligible crafter can register recipe authorship.
- **Original behavior:** anyone knowing an unclaimed recipe ID could register first as its author. A self-signature proved wallet control, not recipe ownership.
- **Impact:** future crafts could credit author royalties to the wrong address. Production loss was not established.
- **Fix:** trusted-attester publication plus private craft-provenance checks. The attester remains trusted.
- **Evidence:** preserved direct-path PoC, fixed regression source and a historical 64-pass Solidity suite. The self-signed variant has source/regression support, not a fresh attack execution here.

## Where to start

| Open | What you will find |
| --- | --- |
| [Boundary graph](#boundary-graph) | View the indexed checks and download PNG, SVG or editable Canvas files. |
| [Matrices](#matrices) | Read the authorship rule and the trusted-attester rule. |
| [Flow](#flow) · [Testing pipeline](#testing-pipeline) | Follow author attribution and the checks on its historical evidence. |
| [Source index](evidence/source-index.json) | Find the pinned revisions and the recorded upstream test result. |
| [GitHub Actions](#github-actions) | Check the matrix links against the saved source index. |

## Boundary graph

![Boundary matrix graph](docs/assets/boundary-matrix-graph.png)

Green branches are normal scenarios; pink branches are negative scenarios. Colors encode scenario kind, not pass/fail. Dashed / PLANNED branches have no confirmed execution. Outcomes and evidence states are written separately. Sections remain labeled; edges show membership, not runtime calls.

Recorded scope only. Follow source rows for evidence, observed outcomes and limitations.

Download: [PNG](docs/assets/boundary-matrix-graph.png?raw=true) · [SVG](docs/assets/boundary-matrix-graph.svg?raw=true) · [Obsidian Canvas](docs/assets/boundary-matrix-graph.canvas?raw=true) · [JSON source](docs/assets/boundary-matrix-graph.json?raw=true) · [All formats ZIP](docs/assets/boundary-matrix-graph.zip?raw=true)

Layout inspired by [Sera5imSec's boundary matrix graph](https://github.com/Sera5imSec/eks-boundary-matrix-ci/blob/main/docs/assets/boundary-matrix-graph.png).

## Boundaries, tests and evidence

The [boundary index](matrices/boundaries.json) links the author and attester checks. The [fixed upstream regression tests](https://github.com/ETH-GLOBAL-ONLINE/voxel-bench/blob/ba067ec240835cbc9e03bb991e644b75a1f30eb6/contracts/test/FrontRunPublishFor.t.sol) belong to the pinned Voxel Bench source. [Python tests](tests/test_recorded_evidence.py) check links in the saved evidence index.

Run the offline evidence checks from the repository root with Python 3.10 or later.

```sh
python -B -m unittest discover -s tests -v
```

## Flow

```mermaid
flowchart LR
    Recipe["Recipe ID"] --> Claim["Authorship claim"]
    Claim --> Author["Recorded recipe author"]
    Author --> Credits["Attribution of future royalty credits"]
```

The [AUTHORSHIP matrix](matrices/AUTHORSHIP.json) describes the original attribution rule and observation. The [ATTESTER matrix](matrices/ATTESTER.json) describes the trusted publication boundary used by the fix.

## Testing pipeline

```mermaid
flowchart TD
    Rule["Authorship and attester rules"] --> Matrices["JSON matrix rows"]
    Matrices --> References["Pinned original and fixed source references"]
    References --> Evidence["Historical observations and regression results"]
    Evidence --> Index["Saved source index"]
    Matrices --> Check["Offline Python reference check"]
    Index --> Check
    Check --> Report["Read the finding, fix and remaining trust assumptions"]
```

| Part | Open |
| --- | --- |
| Rules and observations | [Boundary index](matrices/boundaries.json), [AUTHORSHIP](matrices/AUTHORSHIP.json) and [ATTESTER](matrices/ATTESTER.json) |
| Historical source and test references | [Source index](evidence/source-index.json) |
| Current CI assertion | [Offline Python test](tests/test_recorded_evidence.py) |

Actions checks the recorded references. The 64-pass Solidity result belongs to the pinned historical suite linked from the source index.

## GitHub Actions

Open [Case study checks](https://github.com/Keedz1Off/voxel-bench-sr01-case-study/actions/workflows/checks.yml) and click **Run workflow**. CI reads the matrix JSON and checks the saved evidence offline. The run saves a `check-results` log. Select **CD demo** to also download `verified-delivery` with the log, commit SHA and checksum after checks pass.

### CI flow

```mermaid
flowchart TD
    Trigger["Push, pull request or Run workflow"] --> Setup["Checkout commit and prepare Python"]
    Setup --> Input["Read matrix JSON"]
    Input --> Check["Check matrix links against source index"]
    Check --> Log["Save check-results log"]
    Check --> Result{"Checks passed?"}
    Result -->|No| Fail["CI failed"]
    Result -->|Yes| Pass["CI passed"]
    Pass -->|"Manual run with CD demo enabled"| Bundle["Archive log, commit and checksum"]
    Bundle --> Delivery["Save verified-delivery artifact"]
```

### What happens in Actions

| Step | What it does |
| --- | --- |
| Checkout and Python | GitHub runs the selected commit on Ubuntu with Python 3.12. |
| Matrix JSON | CI requires the boundary index and reads every JSON file in the matrices folder. |
| Evidence tests | One test checks that the matrix points to the same historical source and fix references as the evidence index. |
| Check log | CI uploads the result as `check-results`. |
| CD demo | After a passing manual run, CI saves the log, commit SHA and SHA-256 checksum as `verified-delivery`. |

[See the workflow file](.github/workflows/checks.yml). This job checks the material shipped in this repository offline.

## Matrices

| Boundary | JSON |
| --- | --- |
| Recipe claim and wallet signature | [AUTHORSHIP](matrices/AUTHORSHIP.json) |
| Fixed trusted publication boundary | [ATTESTER](matrices/ATTESTER.json) |

Read each row as: **invariant → scenario → oracle → observation → status → evidence → limit**.

[Detailed report and source references](https://github.com/Keedz1Off/voxel-bench-sr01-case-study/tree/8ed2b57c5e51dd266fcb24844027444c86b06186) are preserved in the pinned evidence snapshot. Matrix links open the exact supporting records.

Voxel Bench SR-01; original and fixed source snapshots with historical local records. Independent, AI-assisted work. [File inventory](package-manifest.json).

<!-- scenario-graph-guide -->
## Как читать обновлённый граф

Зелёный — обычный сценарий; розовый — отрицательный. Цвет обозначает тип сценария, а не результат. Пунктир / ПЛАН — запуск не подтверждён. Результат и вид подтверждения указаны отдельно; ссылки ведут к исходным строкам и evidence.

[Полный разбор правил и сценариев](GRAPH.md). В Obsidian открой скачанный `.canvas`: узлы можно перемещать без плагинов.

The view may include planned counterparts. Two branches per card do not mean two executed tests; original row counts, measurements and CI scope are unchanged.
<!-- /scenario-graph-guide -->
