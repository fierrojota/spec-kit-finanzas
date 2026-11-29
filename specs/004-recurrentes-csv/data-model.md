# Data Model: Recurrentes e importación CSV (004)

Cambios sobre los modelos de la [001](../001-transacciones/data-model.md), la
[002](../002-presupuesto/data-model.md) y la [003](../003-dashboard/data-model.md). Las
convenciones son las mismas:

- `_id` se expone como `id`;
- montos enteros CLP, con `currency: 'CLP'`;
- fechas ISO `YYYY-MM-DD`; "hoy" lo entrega el `Clock` en `APP_TIMEZONE`;
- `runValidators` global; schemas e índices en `apps/api/src/db/schemas/`.

## recurrings (nueva)

| Campo | Tipo | Reglas |
| --- | --- | --- |
| `name` | string | obligatorio, no vacío tras `trim`; pasa a ser la nota de cada transacción |
| `type` | `'expense' \| 'income'` | obligatorio; no se edita |
| `amount` | integer > 0 | FR-001 (reglas de monto de la 001, FR-021) |
| `currency` | `'CLP'` | obligatorio |
| `accountId` | ObjectId | obligatorio; cuenta existente |
| `categoryId` | ObjectId \| null | obligatorio en `expense` (`CATEGORY_REQUIRED`); `null` en `income` (`INCOME_HAS_NO_CATEGORY`) |
| `period` | `'monthly' \| 'biweekly' \| 'weekly'` | obligatorio; no se edita |
| `startDate` | date ISO | obligatorio; ≥ hoy al crear (`START_DATE_IN_PAST`); no se edita |
| `endDate` | date ISO \| null | opcional; ≥ `startDate` (`END_BEFORE_START`) |
| `status` | `'active' \| 'paused' \| 'ended'` | `active` al crear |
| `pauses` | `{ from: date ISO, to: date ISO \| null }[]` | embebido, solo se agrega; a lo más una con `to: null` (la vigente) |

Índices: `{ categoryId: 1 }` y `{ accountId: 1 }` (conteos de integridad, FR-011).

Derivados (no se guardan; research R2):

- `nextDate`: `nextOccurrence(rule, processedCount)`; `null` si está `paused` o `ended`.
- `notRegistered`: las fechas procesadas con resultado `rejected`, con su `date` y `message`
  (FR-006).

### Transiciones de estado

```text
(nada) ──crear──▶ active                         (si startDate = hoy, procesa esa fecha; Clarificación Q1)
active ──pausar──▶ paused                        (+ pausa { from: hoy, to: null })
paused ──reanudar──▶ active                      (cierra la pausa: to = hoy; no procesa fechas)
active | paused ──la siguiente fecha pasa endDate──▶ ended   (al procesar la última fecha, o al editar endDate)
ended ──editar, pausar o reanudar──▶ 409 RECURRING_ENDED     (estado final; Clarificación Q4)
cualquiera ──borrar──▶ (se borra, con sus fechas procesadas; las transacciones quedan)
```

## recurring_occurrences (nueva): fecha procesada

| Campo | Tipo | Reglas |
| --- | --- | --- |
| `recurringId` | ObjectId | obligatorio |
| `date` | date ISO | obligatorio; una fecha de la serie del recurrente (FR-002) |
| `outcome` | `'registered' \| 'rejected' \| 'skipped'` | obligatorio |
| `transactionId` | ObjectId \| null | solo en `registered`; queda aunque la transacción se borre |
| `code` | string \| null | solo en `rejected`: el código del `DomainError` (por ejemplo, `DATE_BEFORE_OPEN_CYCLE`) |
| `message` | string \| null | solo en `rejected`: el mensaje del rechazo, tal cual (`@004-US1-E7`) |

Índice **único** `{ recurringId: 1, date: 1 }`: cada recurrente se materializa una sola vez por
fecha (constitución, principio III; research R4). Es una regla de negocio, no una optimización:
existe en todos los entornos y entra al chequeo de índices al arrancar de la 001.

Se escribe en la misma transacción de Mongo que la transacción registrada y que el cambio a
`ended` (research R4). Se borra solo junto con su recurrente.

## transactions (cambia)

| Campo nuevo | Tipo | Reglas |
| --- | --- | --- |
| `origin` | `'manual' \| 'recurring' \| 'import'` | obligatorio |
| `recurringId` | ObjectId \| null | solo en `recurring`; queda aunque se borre el recurrente (FR-009) |

El resto no cambia. Una transacción recurrente o importada se edita y se borra con las reglas de
la 001 (FR-005). Borrarla no borra su fecha procesada (`@004-US1-E4`).

**Migración** `apps/api/src/db/migrations/0002-transaction-origin.ts`: pone `origin: 'manual'`
en toda transacción sin `origin` (`updateMany` con `$exists: false`). Idempotente; corre al
arrancar, después de `0001-cycle-allocation` de la 002 (research R6).

## categories y accounts (sin cambios de forma)

Borrar MUST rechazarse si algún recurrente las usa, en cualquier estado (FR-011):
`409 HAS_RECURRINGS`, "No se puede borrar: la categoría tiene 1 recurrente" / "…la cuenta tiene
2 recurrentes". Si también tienen transacciones, gana el `HAS_TRANSACTIONS` de la 001
(research R7).

## Importación (no se guarda)

La vista previa y sus filas existen solo en la respuesta de `POST /imports/preview`
(Clarificación Q3; research R12). Lo que queda después de confirmar son las transacciones, con
`origin: 'import'`.

Fila de la vista previa (`ImportPreviewRow` en el contrato):

| Campo | Tipo | Reglas |
| --- | --- | --- |
| `line` | integer ≥ 2 | línea del archivo (la 1 es el encabezado) |
| `date` | date ISO \| null | `null` si no se pudo leer |
| `detail` | string \| null | con `trim`; vacío → `null` |
| `amount` | integer ≥ 1 \| null | valor absoluto; `null` si no se pudo leer |
| `type` | `'expense' \| 'income'` \| null | por el signo del monto |
| `status` | `'ready' \| 'error' \| 'duplicate'` | ver orden de validación |
| `code`, `message` | string \| null | solo en `error` |
| `selected` | boolean | `true` solo en `ready` |

Orden de validación de una fila:

1. lectura (`parseImportCsv`: columnas, fecha, monto; research R11);
2. reglas de la 001: fecha no posterior a hoy y ciclo que la acepte (`resolveCycleForDate`);
3. duplicados (`markDuplicates`): misma fecha y monto con signo que un movimiento de la cuenta
   (`signedAmountFor` de la 001) o que una fila válida anterior del archivo.

## Cache `summary:{cycleId}` (de la 003)

Filas nuevas para la tabla de invalidación de la 003 (research R9):

| Operación (spec que la entrega) | Ciclos que se invalidan | Slice |
| --- | --- | --- |
| Registrar una fecha de un recurrente (004) | el `cycleId` de la transacción creada | US1 |
| Confirmar una importación (004) | los `cycleId` de las transacciones creadas | US3 |
| Fecha rechazada u omitida por pausa (004) | ninguno: no escribe transacciones | — |

## Funciones puras del dominio (unidades del TDD)

En `apps/api/src/domain/` y `packages/shared/src/`. Sin Nest, sin Mongoose, sin I/O: reciben
todo por argumento, incluido `today`.

| Función | Dónde | Cubre |
| --- | --- | --- |
| `addMonthsClamped(date, n)` | domain/dates | FR-002; `nextExpectedDate` de la 001 pasa a usarla |
| `occurrenceAt(start, period, n)` | domain/recurring | FR-002, `@004-US1-E5` |
| `isPausedOn(pauses, date)` | domain/recurring | FR-008 |
| `nextOccurrence(rule, processedCount)` | domain/recurring | FR-010 (próxima fecha) |
| `planDueOccurrences(rule, processedCount, today)` | domain/recurring | FR-003, FR-008, FR-010 (`ended`) |
| `validateRecurringInput(input, today)` | domain/recurring | FR-001 |
| `decideRecurringEdit(rule, change, processedCount)` | domain/recurring | FR-007, FR-010 |
| `decidePause(rule, today)` / `decideResume(rule, today)` | domain/recurring | FR-008, FR-010 |
| `sortRecurrings(items)` | domain/recurring | FR-010 (orden de la lista) |
| `pendingForCycle(rules, processedCounts, today, expectedNextDate)` | domain/recurring | FR-020 |
| `usageMessage(kind, count)` | domain/integrity | FR-011 ("1 recurrente", "2 recurrentes") |
| `parseImportCsv(text)` | domain/import-csv | FR-012, FR-013, FR-019 |
| `markDuplicates(rows, existing)` | domain/import-csv | FR-017 |
| `validateImportConfirmation(rows)` | domain/import-csv | FR-016, FR-018 (antes de escribir) |
| `parseCsvAmount(text)` | shared/money | FR-013 (monto con signo, `$` y miles) |

Cobertura ≥ 90 % en `domain/` y en `shared/src/money` (gate de la constitución).
