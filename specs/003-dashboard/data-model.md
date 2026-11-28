# Data Model: Dashboard del ciclo (003)

Cambios sobre los modelos de la [001](../001-transacciones/data-model.md) y la
[002](../002-presupuesto/data-model.md). Las convenciones son las mismas:

- `_id` se expone como `id`;
- montos enteros CLP;
- fechas ISO `YYYY-MM-DD`;
- grupos `needs` (Necesidades), `wants` (Deseos) y `savings` (Ahorro).

## Colecciones

Sin cambios. La 003 no agrega colecciones, ni campos, ni índices, ni migraciones: lee `cycles`,
`transactions` y `categories` (research R1). La consulta por ciclo usa el índice
`{ cycleId: 1, date: 1 }` de la 001.

## Cache: `summary:{cycleId}` (Redis)

Valor: JSON de `CycleSummary` (abajo), sin el avance ni los nombres de categoría, junto a
`SUMMARY_VERSION`; un valor de otra versión cuenta como ausente (research R7). No tiene TTL.

### Invalidación

Después de que la escritura confirma, se invalidan las claves de los ciclos que tocó:

| Operación (spec que la entrega) | Ciclos que se invalidan | Slice |
| --- | --- | --- |
| Alta, edición o borrado de gasto, ingreso o transferencia (001) | el `cycleId` de la transacción | US1 |
| Registrar sueldo con ciclo abierto: cierra, abre y mueve transacciones (001) | el ciclo que cierra y el que abre | US1 |
| Editar el sueldo: monto, cuenta o fecha (001) | su ciclo | US1 |
| `PUT /budget-settings` (002) | el ciclo abierto, si existe | US1 |
| Cambiar el grupo de una categoría (001) | el ciclo abierto, si existe | US2 |
| Reabrir, cerrar un reabierto, deshacer abono (001) | el ciclo afectado y, al deshacer abono, también el anterior | US3 |
| Renombrar una categoría (001) | ninguno: el nombre se resuelve al leer | — |

Lo prueba `apps/api/test/integration/dashboard-cache.spec.ts`, con una fila por operación.
Cada fila llena la cache, escribe, lee y afirma el dato nuevo. La tabla crece con cada slice.

## Vistas derivadas (no se guardan)

### CycleSummary (lo que se cachea)

| Campo | Cálculo |
| --- | --- |
| `cycle` | `BudgetCycle` de la 002: `id`, `status`, `startDate`, `expectedNextDate`, `endDate` |
| `salary` | monto del sueldo que abrió el ciclo |
| `otherIncome` | Σ `income` del ciclo; `0` si no hay (FR-006, research R3) |
| `spent` | `SalaryShare` de necesidades + deseos (FR-002) |
| `saved` | `SalaryShare` de ahorro (FR-002) |
| `groups[]` | tres `GroupExecution`, en orden `needs`, `wants`, `savings` |
| `alerts[]` | `BudgetAlert[]` de la 002, con `budgetAlerts` (FR-005) |

### Dashboard (respuesta de la API)

`CycleSummary`, con dos agregados que se calculan en cada lectura:

- `progress`: `CycleProgress | null`;
- en cada `CategoryExecution`, su `name`.

### SalaryShare

| Campo | Tipo | Cálculo |
| --- | --- | --- |
| `amount` | integer ≥ 0 | suma de gastos de los grupos que corresponden |
| `percentOfSalary` | integer ≥ 0 | `percentOf(amount, salary)` (research R2); nunca `null`, porque el sueldo es > 0 |

### GroupExecution

| Campo | Tipo | Cálculo |
| --- | --- | --- |
| `group` | `Group` | |
| `cap` | integer ≥ 0 | `computeCaps` de la 002 |
| `spent` | integer ≥ 0 | `sumSpentByGroup` de la 002 (FR-003) |
| `executedPercent` | integer ≥ 0 \| `null` | `percentOf(spent, cap)`: `null` si `cap = 0`, mostrado como "Sin tope" (FR-003, FR-004). Puede pasar de 100 |
| `categories[]` | `CategoryExecution[]` | solo las categorías con gastos en el ciclo, ordenadas por `spent` descendente y luego por `name` con `localeCompare('es-CL')` (FR-007) |

### CategoryExecution

| Campo | Tipo | Cálculo |
| --- | --- | --- |
| `categoryId` | string | |
| `name` | string | nombre actual de la categoría, resuelto al leer; no se cachea |
| `spent` | integer > 0 | Σ gastos del ciclo con ese `categoryId` y ese `group`, el `group` guardado en el gasto (FR-008, research R4) |
| `percent` | integer ≥ 0 \| `null` | `percentOf(spent, cap del grupo)`. No es un tope y no genera avisos (FR-009) |

En el ciclo abierto, una categoría aparece en un solo grupo: la 001 reescribe el `group` de sus
gastos cuando cambia de grupo. En un cerrado o reabierto queda en el grupo que tenían sus
gastos.

### CycleProgress

`null` si `cycle.status` no es `open` (FR-013). Si no:

| Campo | Tipo | Valor |
| --- | --- | --- |
| `status` | `'in-progress' \| 'due-today' \| 'overdue'` | según `today` frente a `expectedNextDate` (research R5) |
| `day` | integer ≥ 1 | `daysBetween(startDate, today) + 1` |
| `totalDays` | integer ≥ 1 \| `null` | `daysBetween(startDate, expectedNextDate)` en `in-progress`; `null` en los otros dos |
| `daysLeft` | integer ≥ 1 \| `null` | `daysBetween(today, expectedNextDate)` en `in-progress`; `null` en los otros dos |
| `expectedNextDate` | date ISO | la del ciclo |
| `dayLabel` | string | "Día 8 de 30" en `in-progress`; si no, "Día 31" |
| `nextPaymentLabel` | string | según el estado, ver abajo |

Textos de `nextPaymentLabel`:

| Estado | Texto |
| --- | --- |
| `in-progress` | "Faltan 23 días para el próximo abono (estimado)" ("Falta 1 día…" si `daysLeft = 1`) |
| `due-today` | "El abono estimado es hoy" |
| `overdue` | "El abono estimado era el 28-12-2026" |

Ningún campo es negativo (`@003-US4-E3`).

## Funciones puras del dominio (unidades del TDD)

Viven en `apps/api/src/domain/` y `packages/shared/src/dashboard/`. Sin Nest, sin Mongoose, sin
I/O: reciben `today` por argumento.

| Función | Dónde | Cubre | Slice |
| --- | --- | --- | --- |
| `percentOf(part, whole)` | domain/dashboard | FR-002, FR-003, FR-004, FR-007; research R2 | US1 |
| `salaryShares(salary, spentByGroup)` | domain/dashboard | FR-002: `spent` y `saved` | US1 |
| `sumOtherIncome(transactions)` | domain/dashboard | FR-006 | US1 |
| `computeCycleSummary(cycle, salary, transactions)` | domain/dashboard | arma `CycleSummary` con `computeCaps`, `sumSpentByGroup` y `budgetAlerts` de la 002 (FR-003, FR-005); en US1, `categories: []` | US1 |
| `sumSpentByCategory(transactions)` | domain/dashboard | FR-007, FR-008: filas `(group, categoryId, spent)` | US2 |
| `buildGroupExecution(group, cap, spent, rows, names)` | domain/dashboard | FR-007: orden, `percent`, nombres | US2 |
| `daysBetween(a, b)` | domain/dates | base de `cycleProgress` | US4 |
| `cycleProgress(cycle, today)` | domain/dashboard | FR-013; estados y textos (research R5) | US4 |
| `formatPercent(n)` | shared/dashboard | FR-014: `16` → `"16 %"`; `null` → `"Sin tope"` | US1 |

Cobertura ≥ 90 % en `domain/dashboard.ts`, en `daysBetween` y en `shared/src/dashboard` (gate de
la constitución).
