# Data Model: Presupuesto 50-30-20 del ciclo (002)

Cambios sobre el modelo de la [001](../001-transacciones/data-model.md). Mismas convenciones:
Mongoose en `apps/api/src/db/schemas/`, `_id` expuesto como `id`, montos enteros CLP,
`runValidators` global. Grupos: `needs` (Necesidades), `wants` (Deseos), `savings` (Ahorro).

## Percentages (subdocumento)

Lo usan `budget_settings` y `cycles.allocation`.

| Campo | Tipo | Reglas |
| --- | --- | --- |
| `needs` | integer | 0 a 100 |
| `wants` | integer | 0 a 100 |
| `savings` | integer | 0 a 100 |

Invariante: `needs + wants + savings = 100` (FR-007). La valida el dominio
(`validatePercentages`) antes de escribir, y también un validador del schema, para que no se
pueda saltar.

## budget_settings (nueva)

Configuración de reparto de la spec. Un solo documento.

| Campo | Tipo | Reglas |
| --- | --- | --- |
| `_id` | string | siempre `'current'`: garantiza un único documento (research R3) |
| `needs`, `wants`, `savings` | integer | `Percentages` |

Sin documento, la configuración vale 50/30/20 (FR-003). Se escribe con upsert en
`PUT /budget-settings`.

## cycles (cambia)

| Campo nuevo | Tipo | Reglas |
| --- | --- | --- |
| `allocation` | `Percentages` | obligatorio. Reparto del ciclo de la spec |

- **Al abrir un ciclo** (registrar sueldo, spec 001 FR-008 y FR-012): `allocation` = configuración
  vigente, dentro de la misma transacción que crea el ciclo (research R4).
- **Al cambiar los porcentajes**: en la misma transacción que el upsert de `budget_settings`, se
  actualiza el `allocation` del ciclo con `status: 'open'`, si existe. `closed` y `reopened` no
  cambian (FR-008).
- **Deshacer abono y reabrir**: no tocan `allocation`.
- **Migración** `0001-cycle-allocation` (research R5): `updateMany({ allocation: { $exists: false } },
  { $set: { allocation: { needs: 50, wants: 30, savings: 20 } } })`. Idempotente; corre al
  arrancar la API.

Sin índices nuevos.

## transactions (sin cambios)

El gastado por grupo usa `type: 'expense'`, `cycleId` y `group`, que ya existen (research R6). El
índice `{ cycleId: 1, date: 1 }` de la 001 cubre la consulta.

## Vistas derivadas (no se guardan)

### Budget (presupuesto de un ciclo)

| Campo | Cálculo |
| --- | --- |
| `cycle` | `id`, `status`, `startDate`, `expectedNextDate`, `endDate` del ciclo (para mostrar el rango, FR-013) |
| `salary` | monto del sueldo que abrió el ciclo |
| `percentages` | `cycle.allocation` |
| `groups[]` | uno por grupo, en orden `needs`, `wants`, `savings`: `percentage`, `cap`, `spent`, `remaining` |
| `savingsSetAside` | `cap` de ahorro (FR-004) |
| `availableToSpend` | `salary − savingsSetAside` (FR-004) |
| `alerts[]` | `BudgetAlert` vigentes del ciclo (FR-011, FR-012) |

- `cap`: research R2. Suma exacta: `Σ cap = salary` (SC-001).
- `spent`: suma de los gastos del ciclo con ese `group` (FR-009).
- `remaining = cap − spent`, puede ser negativo (FR-010, SC-002).

### BudgetAlert

En la spec, "aviso" es pasarse de un tope (`over-cap`, `savings-over-cap`) y "señal" es
necesidades sobre 50 % del sueldo (`needs-over-half`). El modelo los junta en `alerts` porque se
muestran en los mismos lugares; `kind` los distingue.

| Campo | Tipo | Valor |
| --- | --- | --- |
| `kind` | `'over-cap' \| 'savings-over-cap' \| 'needs-over-half'` | ver reglas |
| `group` | `Group` | grupo del aviso; `needs` en la señal |
| `amount` | integer > 0 | exceso (`spent − cap`) en los avisos de tope; `spent` de necesidades en la señal |
| `tone` | `'warning' \| 'positive'` | `positive` solo en `savings-over-cap` |
| `message` | string | texto exacto de la spec (research R7) |

Reglas:

- `over-cap`: grupo `needs` o `wants` con `spent > cap`. "Te pasaste del tope de {Necesidades|Deseos}
  por {formatClp(spent − cap)}".
- `savings-over-cap`: `savings` con `spent > cap`. "Ahorraste {formatClp(spent − cap)} más de lo
  planeado".
- `needs-over-half`: `2 × spent(needs) > salary`, aunque `cap(needs)` sea mayor. "Necesidades
  supera el 50 % del sueldo ({formatClp(spent)} de {formatClp(salary)})".
- Orden: avisos de tope en orden `needs`, `wants`, `savings`; la señal al final.
- Ninguna regla bloquea una escritura (FR-011, SC-003).

### TransactionSaved (respuesta de alta y edición)

`Transaction` de la 001 más `budgetAlerts: BudgetAlert[]`, siempre presente (research R8):

- gasto: avisos de `alerts` del ciclo del gasto cuyo `group` está entre los grupos tocados (el
  del gasto y, si la edición cambió la categoría a otro grupo, el anterior). La señal entra si
  `needs` está entre los grupos tocados;
- ingreso y transferencia: `[]`.

## Funciones puras del dominio (unidades del TDD)

En `apps/api/src/domain/budget.ts` y `packages/shared/src/budget/`. Sin Nest, sin Mongoose, sin
I/O.

| Función | Dónde | Cubre |
| --- | --- | --- |
| `DEFAULT_PERCENTAGES` | domain/budget | FR-003 |
| `validatePercentages(input)` | domain/budget | FR-007: cada valor entero 0–100 (`INVALID_PERCENTAGE`), luego suma 100 (`PERCENTAGES_SUM` con la suma en el mensaje) |
| `computeCaps(salary, percentages)` | domain/budget | FR-001, FR-002, FR-005; research R2 |
| `sumSpentByGroup(transactions)` | domain/budget | FR-009: solo `expense`, por `group` |
| `computeBudget(cycle, salary, spent)` | domain/budget | FR-004, FR-010; arma `groups`, `savingsSetAside`, `availableToSpend` y `alerts` |
| `budgetAlerts(salary, groups)` | domain/budget | FR-011, FR-012; reglas, textos y orden de `BudgetAlert` |
| `touchedGroups(before, after)` / `alertsForGroups(alerts, groups)` | domain/budget | research R8 |
| `groupLabel(group)` | shared/budget | "Necesidades", "Deseos", "Ahorro" (lo usan la API para los textos y la web para los títulos) |
| `parsePercentInput(text)` | shared/budget | parseo del input de la web: `"50,5"` o `"abc"` → error con el texto de `INVALID_PERCENTAGE` |

Cobertura ≥ 90 % en `domain/budget.ts` y en `shared/src/budget` (gate de la constitución).
