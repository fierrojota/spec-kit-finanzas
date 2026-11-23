# Data Model: Transacciones y ciclo de sueldo (001)

Colecciones de MongoDB, todas definidas con Mongoose en `apps/api/src/db/schemas/`. Convenciones:

- `_id`: ObjectId. En la API se expone como `id` (string).
- Fechas de dominio: string `YYYY-MM-DD` (research R1). `createdAt` y `updatedAt`: timestamps
  de Mongoose, solo para auditoría.
- Montos: entero, validador `Number.isInteger(v) && v > 0` (salvo `initialBalance`, que admite
  0 y negativos). `runValidators` global.
- `currency`: `'CLP'` (enum de un valor en v1), obligatorio en cuentas y transacciones.

## accounts

| Campo | Tipo | Reglas |
| --- | --- | --- |
| `name` | string | obligatorio, no vacío tras `trim` |
| `normalizedName` | string | `trim().toLocaleLowerCase('es-CL')`; **índice único** (FR-001) |
| `initialBalance` | integer | obligatorio, entero (puede ser 0 o negativo) |
| `currency` | `'CLP'` | obligatorio |

Saldo (derivado, no guardado; FR-002, research R8):
`initialBalance + Σ salary + Σ income + Σ transfer(destino) − Σ expense − Σ transfer(origen)`.

Borrado: solo si ninguna transacción la referencia (`accountId`, `fromAccountId` o
`toAccountId`). Si no, `409 HAS_TRANSACTIONS` con el conteo.

## categories

| Campo | Tipo | Reglas |
| --- | --- | --- |
| `name` | string | obligatorio, no vacío tras `trim` |
| `normalizedName` | string | **índice único** (FR-005) |
| `group` | `'needs' \| 'wants' \| 'savings'` | obligatorio (FR-004). UI: Necesidades, Deseos, Ahorro |

Cambio de `group`: en una transacción de Mongo, actualiza `transactions.group` de los gastos de
esa categoría cuyo ciclo está `open` (research R6).
Borrado: solo sin transacciones; si no, `409 HAS_TRANSACTIONS` con el conteo (FR-006).

## cycles

| Campo | Tipo | Reglas |
| --- | --- | --- |
| `startDate` | date ISO | fecha del abono que lo abrió |
| `period` | `'monthly' \| 'biweekly' \| 'weekly'` | default `monthly` (FR-010) |
| `expectedNextDate` | date ISO | `nextExpectedDate(startDate, period)` (research R2) |
| `endDate` | date ISO \| null | fecha del abono que lo cerró; `null` si está `open` |
| `status` | `'open' \| 'closed' \| 'reopened'` | ver transiciones |
| `salaryTransactionId` | ObjectId | el sueldo que lo abrió |
| `history` | `CycleEvent[]` | embebido, solo se agrega (FR-015, FR-027) |

`CycleEvent` (entidad Reapertura de la spec):

| Campo | Tipo | Reglas |
| --- | --- | --- |
| `type` | `'reopened' \| 'closed-again' \| 'salary-undone'` | |
| `date` | date ISO | "hoy" al momento del evento |
| `reason` | string \| null | obligatorio y no vacío tras `trim` en `reopened` y `salary-undone` |

Índices:

- **Único parcial** `{ status: 1 }` donde `status: 'open'` → máximo un ciclo abierto (FR-009).
- **Único parcial** `{ status: 1 }` donde `status: 'reopened'` → máximo uno reabierto (FR-009).
- **Único** `{ startDate: 1 }` → dos ciclos no empiezan el mismo día (SC-003).

Rango del ciclo: `[startDate, endDate)` si está cerrado o reabierto; `[startDate, ∞)` si está
abierto. Una transacción pertenece al ciclo cuyo rango contiene su fecha.

### Transiciones de estado

```text
(nada) ──registrar sueldo──▶ open
open ──registrar siguiente sueldo (fecha > startDate)──▶ closed   (+ nuevo open, misma transacción)
closed ──reabrir con motivo (sin otro reopened)──▶ reopened         (+ evento reopened)
reopened ──cerrar──▶ closed                                         (+ evento closed-again)
open ──deshacer abono con motivo──▶ (se borra)                      (anterior: closed ──▶ open,
                                                                     endDate = null, evento salary-undone)
```

Precondiciones de deshacer abono (FR-027): existe un ciclo anterior (el de `endDate` igual a
`startDate` de este) y no hay ningún ciclo `reopened`.

## transactions

| Campo | Tipo | Aplica a | Reglas |
| --- | --- | --- | --- |
| `type` | `'salary' \| 'expense' \| 'income' \| 'transfer'` | todas | obligatorio |
| `amount` | integer > 0 | todas | FR-021 |
| `currency` | `'CLP'` | todas | FR-023 |
| `date` | date ISO | todas | ≤ hoy (FR-022); dentro del rango del ciclo |
| `cycleId` | ObjectId | todas | ciclo cuyo rango contiene `date` |
| `accountId` | ObjectId | salary, expense, income | obligatorio en esos tipos |
| `categoryId` | ObjectId | expense | obligatorio; prohibido en income y salary (`@001-US3-E10`) |
| `group` | `'needs' \| 'wants' \| 'savings'` | expense | copia del grupo de la categoría (research R6) |
| `fromAccountId`, `toAccountId` | ObjectId | transfer | obligatorios y distintos (`@001-US6-E2`) |
| `note` | string \| null | todas | opcional |

Índices: `{ cycleId: 1, date: 1 }` (listado del ciclo), `{ accountId: 1 }`,
`{ fromAccountId: 1 }`, `{ toAccountId: 1 }`, `{ categoryId: 1 }` (conteos de integridad).

Reglas de escritura (las valida el dominio antes de tocar la base):

- **Alta** de gasto, ingreso o transferencia: tiene que haber ciclo abierto o reabierto que
  contenga la fecha; si no, `NO_OPEN_CYCLE` (no hay ciclo abierto) o `DATE_BEFORE_OPEN_CYCLE` /
  `DATE_OUTSIDE_CYCLE` (FR-016, FR-018).
- **Edición y borrado**: solo si su ciclo está `open` o `reopened` (FR-014). Si cambia la fecha,
  la fecha nueva debe quedar en el mismo ciclo.
- **Sueldo**: no se borra por `DELETE`; se usa "deshacer abono". Monto y cuenta se editan en
  `open` y `reopened` (FR-025); la fecha solo en el primer ciclo, en estado `open`, y sin
  transacciones anteriores a la fecha nueva (FR-026). Cambiar la fecha recalcula `startDate` y
  `expectedNextDate` del ciclo.
- **Cierre por sueldo nuevo** (FR-008, FR-013): las transacciones del ciclo abierto con
  `date ≥ fecha del sueldo nuevo` cambian su `cycleId` al ciclo nuevo.

## Funciones puras del dominio (unidades del TDD)

En `apps/api/src/domain/` y `packages/shared/src/`. Sin Nest, sin Mongoose, sin I/O: reciben
todo por argumento, incluido `today`.

| Función | Dónde | Cubre |
| --- | --- | --- |
| `isValidAmount(value)` | shared/money | FR-021 |
| `parseClpInput(text)` | shared/money | parseo del input de la web; error ante decimales |
| `formatClp(amount)` | shared/money | FR-024, `-$45.990` |
| `formatDate(iso)`, `formatCycleRange(cycle)` | shared/dates | FR-011, FR-024 |
| `compareIsoDates`, `isIsoDate`, `addDays` | domain/dates | base de lo demás |
| `nextExpectedDate(start, period)` | domain/cycle | FR-010, research R2 |
| `normalizeName(name)` | domain/names | FR-001, FR-005 |
| `decideSalaryRegistration(state, input, today)` | domain/cycle | FR-008, FR-012, FR-013, FR-022 |
| `resolveCycleForDate(cycles, date, today)` | domain/cycle | FR-016, FR-018, FR-022 |
| `assertTransactionEditable(cycle)` | domain/cycle | FR-014 |
| `validateTransactionInput(input)` | domain/transactions | FR-017, FR-019, FR-020, FR-021 |
| `decideSalaryEdit(cycle, isFirstCycle, change, txDates, today)` | domain/cycle | FR-025, FR-026 |
| `decideReopen(cycle, reason, hasReopened)` / `decideCloseReopened(cycle)` | domain/cycle | FR-015 |
| `decideUndoSalary(openCycle, previous, reason, hasReopened)` | domain/cycle | FR-027 |
| `signedAmountFor(tx, accountId)` / `computeBalance(initial, txs, accountId)` | domain/balance | FR-002 |
| `cycleTotals(txs)` | domain/cycle | totales de sueldo, gastos e ingresos del ciclo |

Cobertura ≥ 90 % en `domain/` y en `shared/src/money` + `shared/src/dates` (gate de la
constitución).
