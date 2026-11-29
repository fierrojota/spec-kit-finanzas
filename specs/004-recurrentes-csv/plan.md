# Implementation Plan: Recurrentes e importación CSV

**Branch**: `004-recurrentes-csv` | **Date**: 2026-11-28 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `specs/004-recurrentes-csv/spec.md`

## Summary

La 004 agrega dos formas de registrar movimientos sin anotarlos uno por uno.

- **Recurrentes**: una regla (gasto o ingreso, monto, cuenta, categoría, periodo, inicio y
  término opcional) que un registro diario convierte en transacciones. Cada fecha se procesa una
  sola vez, con un índice único `{ recurringId, date }` en una colección de fechas procesadas:
  es la idempotencia que fija la constitución. La fecha queda registrada, rechazada con su motivo
  u omitida por pausa. El registro lo disparan el job diario de BullMQ, el arranque de la API y
  la creación de un recurrente que empieza hoy, siempre por el mismo `RecurringRunner`.
- **Importación CSV**: formato propio `fecha;detalle;monto`, leído por una función pura. La
  vista previa no se guarda; confirmar registra las filas seleccionadas en una transacción de
  Mongo, todas o ninguna.
- **Pendientes del ciclo**: lista y total de los gastos recurrentes que vencen antes del
  próximo abono, solo en la pantalla Recurrentes.

Todo movimiento nuevo pasa por las mismas reglas de la 001 (`createInSession`), lleva una marca
de origen (`manual`, `recurring` o `import`, con migración) e invalida la cache del dashboard de
la 003. La web suma la pantalla Recurrentes y un panel para importar en Transacciones. Los 27
escenarios `@004-USn-En` corren contra la API en memoria; el job se dispara llamando al runner.
Detalle en [research.md](research.md).

## Technical Context

**Language/Version**: igual que la 001: TypeScript strict, Node 24 LTS, pnpm 11 workspaces

**Primary Dependencies**: las de la 001 a la 003, más `bullmq` (research R16)

**Storage**: MongoDB vía Mongoose: colecciones nuevas `recurrings` y `recurring_occurrences` (índice único `{ recurringId, date }`); `transactions` suma `origin` y `recurringId`, con la migración `0002-transaction-origin`. Redis para la cola BullMQ `recurrings`, opcional por `REDIS_URL`

**Testing**: igual que la 001 a la 003: Jest (unitarios, integración, contrato), Vitest (web, shared) y Cucumber.js contra `MongoMemoryReplSet`. Los escenarios llaman a `RecurringRunner.runDue()` con el `Clock` fijo. Contrato combinado 001 + 002 + 003 + 004

**Target Platform**: navegador de escritorio y móvil; API Node en contenedor Linux

**Project Type**: web application (monorepo: api + web + shared)

**Performance Goals**: SC-005, vista previa de 500 filas en < 2 s (test de integración, research R15); SC-001 y SC-004 medidos a mano

**Constraints**:

- sin IA en runtime; CSV leído por una función pura;
- montos enteros CLP; "hoy" inyectado, en `APP_TIMEZONE`;
- una transacción por recurrente y fecha, garantizada por índice único;
- Redis solo para la cache de la 003 y esta cola; nunca un error por Redis caído;
- solo tokens de DESIGN.md

**Scale/Scope**: 1 usuario; decenas de recurrentes; archivos de hasta 500 filas; 4 historias, 27 escenarios, 9 operaciones HTTP nuevas y ninguna que cambie

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| # | Principio / regla | Cómo lo cumple el plan | Estado |
| --- | --- | --- | --- |
| I | Producto: ciclo de abono a abono, CLP, es-CL | Los recurrentes registran en el ciclo de su fecha con las reglas de la 001; pendientes contra el próximo abono, no contra el mes; textos de la spec en español | ✅ |
| I | Una pantalla principal por spec | Pantalla Recurrentes; la importación es un panel de Transacciones (R14) | ✅ |
| II | Cálculos y parseo determinísticos | Fechas, pausas, término, pendientes en `domain/recurring.ts`; CSV en `domain/import-csv.ts` y `parseCsvAmount` en `shared/money` (R2, R11) | ✅ |
| III | Dinero = entero, `currency` | `amount` entero > 0 y `currency: 'CLP'` en `recurrings`; monto del CSV sin decimales | ✅ |
| III | El ciclo es la unidad; cerrado no se edita sin reabrir | `createInSession` de la 001: una fecha en un ciclo cerrado se rechaza y queda "no registrada" (R5, `@004-US1-E7`) | ✅ |
| III | Aviso, no bloqueo | Un recurrente o una fila importada que pasa el tope avisa (002); la importación devuelve `budgetAlerts` | ✅ |
| III | Idempotencia: una vez por (regla, fecha) | `recurring_occurrences` con índice único `{ recurringId, date }`, en la misma transacción que el gasto (R1, R4) | ✅ |
| IV | Datos ficticios, cero secretos | Escenarios y CSV de ejemplo con "Demo"; sin variables nuevas | ✅ |
| V | Solo Mongoose desde `apps/api/src/db/` | Schemas e índices nuevos en `db/schemas/`; BullMQ usa Redis, no Mongo | ✅ |
| V | Contrato antes que implementación | `contracts/openapi.yaml` de la 004, acumulativo; redefine `Error` y `Transaction` (R8) | ✅ |
| V | Config por `.env`; solo `MONGODB_URI` y `REDIS_URL` cambian | Usa `REDIS_URL` y `APP_TIMEZONE`, que ya existen | ✅ |
| VI | Dependencia nueva justificada | `bullmq`, justificada en R16; sin parser de CSV ni de archivos | ✅ |
| VI | Dominio en funciones puras | Tabla de funciones en data-model, con `today` por argumento; servicios y runner finos | ✅ |
| VII | SDD + BDD + TDD, dos paradas por slice | `.feature` por historia en `specs/004-recurrentes-csv/features/`; steps en `recurrings.steps.ts` e `imports.steps.ts`; contexto `004` en `common-context.ts`; sin guardas esperadas (R10) | ✅ |
| VIII | Sin comportamiento especulativo | No se construyen "Disponible Real", mapeo de columnas, categorización automática, deshacer importación ni un endpoint para correr el registro (R3, R14) | ✅ |
| IX | Solo tokens de DESIGN.md | Tablas (§4) y banners (§7) con tokens existentes; sin tokens nuevos | ✅ |
| Stack | Redis solo para la cache del dashboard y la cola de recurrentes | `bullmq` solo en `apps/api/src/recurrings/`; sin locks ni datos en Redis (R3, R4) | ✅ |
| Stack | Índices únicos en todos los entornos | El índice de `recurring_occurrences` entra al chequeo de índices al arrancar de la 001 | ✅ |
| Stack | Cambio de forma → migración versionada | `0002-transaction-origin.ts`, idempotente, al arrancar (R6) | ✅ |
| Stack | Integridad entre colecciones en el servicio, con test | Borrar categoría o cuenta con recurrentes: `409 HAS_RECURRINGS`, con escenario `@004-US2-E6` y test de integración (R7) | ✅ |
| Gates | Cobertura ≥ 90 % dominio, lint, typecheck, contrato | `domain/recurring.ts`, `domain/import-csv.ts` y `shared/src/money` entran al umbral; contrato combinado | ✅ |

**Resultado**: pasa. Sin violaciones que justificar; Complexity Tracking vacío.

**Re-check post-diseño (Fase 1)**: data-model, contrato y quickstart no agregan nada fuera de
`bullmq`. Tres observaciones, que no son violaciones:

1. **La 004 toca código anterior**, siempre de forma aditiva:
   - 001: `TransactionsService` extrae `createInSession` (R5); `CategoriesService` y
     `AccountsService` cuentan recurrentes al borrar (R7); `nextExpectedDate` usa
     `addMonthsClamped` (R2); `DatabaseModule` corre la migración 0002; `TransactionList` muestra la etiqueta de origen;
   - 002: `budgetAlerts` se reutiliza en la respuesta de la importación;
   - 003: dos filas más en la tabla de invalidación de la cache y en `dashboard-cache.spec.ts`;
     el contexto `004` en `common-context.ts`; el `After` cubre `@004`; una entrada más en la
     navegación.

   Las suites `@001-*`, `@002-*` y `@003-*` tienen que seguir en verde en cada Parada 2.
2. **El registro diario se dispara en los escenarios llamando al runner**, no por HTTP. El
   actor es el programador de tareas; el resto de cada escenario va por HTTP. Agregar un
   endpoint solo para los tests sería comportamiento que la spec no pide (R10).
3. **El registro corre también al arrancar la API.** No es comportamiento nuevo: es cómo se
   cumple FR-003 ("incluidas las de días en que no se ejecutó") en una app local que puede
   estar apagada a la hora del job (R3).

## Project Structure

### Documentation (this feature)

```text
specs/004-recurrentes-csv/
├── spec.md
├── plan.md              # este archivo
├── research.md          # Fase 0
├── data-model.md        # Fase 1
├── quickstart.md        # Fase 1
├── contracts/
│   └── openapi.yaml     # Fase 1: lo que la 004 agrega (acumulativo sobre la 001 a la 003)
├── features/            # .feature en Gherkin español, uno por historia (los escribe /speckit-implement)
│   ├── 004-US1-registro-recurrente.feature
│   ├── 004-US2-administrar-recurrentes.feature
│   ├── 004-US3-importar-csv.feature
│   └── 004-US4-pendientes.feature
├── checklists/
│   └── requirements.md
└── tasks.md             # Fase 2 (/speckit-tasks)
```

### Source Code (repository root)

Solo lo que la 004 agrega (＋) o cambia (～) sobre la estructura de la 001 a la 003.

```text
apps/api/
├── src/
│   ├── domain/
│   │   ├── dates.ts                     ～ addMonthsClamped (+ test); nextExpectedDate la usa
│   │   ├── recurring.ts                 ＋ occurrenceAt, isPausedOn, nextOccurrence,
│   │   │                                  planDueOccurrences, validateRecurringInput,
│   │   │                                  decideRecurringEdit, decidePause, decideResume,
│   │   │                                  sortRecurrings, pendingForCycle
│   │   ├── recurring.spec.ts            ＋
│   │   ├── import-csv.ts                ＋ parseImportCsv, markDuplicates, validateImportConfirmation
│   │   ├── import-csv.spec.ts           ＋
│   │   └── integrity.ts                 ＋ usageMessage (+ test)
│   ├── db/
│   │   ├── schemas/recurring.schema.ts            ＋
│   │   ├── schemas/recurring-occurrence.schema.ts ＋ índice único { recurringId, date }
│   │   ├── schemas/transaction.schema.ts          ～ origin, recurringId
│   │   └── migrations/0002-transaction-origin.ts  ＋
│   ├── recurrings/                      ＋ controller + service (CRUD, pausa, pendientes)
│   │   ├── recurring-runner.ts          ＋ runDue() y processRule(); stub vacío desde Setup
│   │   ├── recurring-scheduler.ts       ＋ puerto + BullRecurringScheduler + NoopRecurringScheduler
│   │   ├── recurring-scheduler.spec.ts  ＋ registro del scheduler con una cola falsa
│   │   └── recurrings.module.ts         ＋ elige el scheduler según REDIS_URL; corre runDue al arrancar
│   ├── imports/                         ＋ controller + service (POST /imports/preview, POST /imports)
│   ├── transactions/                    ～ createInSession(input, origin, session); origin 'manual' en el alta a mano
│   ├── categories/                      ～ 409 HAS_RECURRINGS al borrar
│   └── accounts/                        ～ 409 HAS_RECURRINGS al borrar
├── test/
│   ├── acceptance/steps/recurrings.steps.ts       ＋
│   ├── acceptance/steps/imports.steps.ts          ＋
│   ├── acceptance/support/common-context.ts       ～ contexto 004
│   ├── acceptance/support/hooks.ts                ～ After cubre @002 or @003 or @004
│   ├── contract/recurrings.contract.spec.ts       ＋
│   ├── contract/imports.contract.spec.ts          ＋
│   ├── contract/transaction-origin.contract.spec.ts ＋ Transaction con origin
│   ├── integration/recurring-idempotency.spec.ts  ＋ SC-002
│   ├── integration/recurring-integrity.spec.ts    ＋ borrar categoría o cuenta con recurrentes
│   ├── integration/import-performance.spec.ts     ＋ SC-005
│   ├── integration/import-confirm.spec.ts         ＋ FR-018: todas o ninguna
│   ├── integration/transaction-origin-migration.spec.ts ＋
│   └── integration/dashboard-cache.spec.ts        ～ filas de la 004

apps/web/src/
├── App.tsx                              ～ cuarta entrada: Recurrentes
├── navigation/useHashScreen.ts          ～ #/recurrentes
├── features/recurrings/                 ＋ RecurringsScreen, RecurringList, RecurringForm,
│                                          NotRegisteredBanner, PendingList
├── features/imports/                    ＋ ImportPanel, ImportPreviewTable (abierto desde Transacciones)
└── features/transactions/TransactionList.tsx ～ etiqueta "Recurrente" o "Importado"

packages/shared/src/
└── money/                               ～ parseCsvAmount (+ test)
```

**Structure Decision**: misma estructura de la 001 a la 003.

- **Reglas**: viven en `apps/api/src/domain/recurring.ts` e `import-csv.ts`. El runner y los
  servicios solo leen, llaman a las funciones puras y escriben en una transacción.
- **Un solo camino para crear movimientos**: `TransactionsService.createInSession`, que usan el
  alta a mano, el runner y la importación.
- **Módulo `recurrings/`**: es dueño de la cola. BullMQ solo se importa ahí.

## Orden de slices (para /speckit-tasks)

0. **Setup** (sin comportamiento):
   - harness de contrato con el contrato de la 004;
   - `origin` en `transactions` con la migración 0002 y `createInSession` (los exige el
     contrato combinado, que redefine `Transaction`);
   - `bullmq`;
   - `RecurringsModule` con `RecurringRunner` vacío y el puerto `RecurringScheduler` con sus
     adaptadores;
   - contexto `004` en `common-context.ts`, `After` con `@004`;
   - entrada Recurrentes en la navegación, con pantalla vacía.
1. **US1, el recurrente se registra solo**:
   - dominio: `addMonthsClamped`, `occurrenceAt`, `nextOccurrence`, `planDueOccurrences` (sin
     pausas ni término todavía) y `validateRecurringInput`;
   - schemas `recurrings` y `recurring_occurrences`;
   - `POST /recurrings` (con registro inmediato si empieza hoy) y `GET /recurrings`;
   - runner real, scheduler de BullMQ y registro al arrancar; invalidación de la cache;
   - SC-002 (`recurring-idempotency.spec.ts`);
   - web: lista, formulario y fechas no registradas; cronometrar SC-001.
2. **US2, administrar**:
   - dominio: `isPausedOn`, término en `planDueOccurrences`, `decideRecurringEdit`,
     `decidePause`, `decideResume` y `usageMessage`;
   - `PATCH`, `DELETE`, `pause` y `resume`; `HAS_RECURRINGS` en categorías y cuentas;
   - web: editar, pausar, reanudar y borrar.
3. **US3, importar CSV**:
   - dominio: `parseCsvAmount`, `parseImportCsv`, `markDuplicates` y
     `validateImportConfirmation`;
   - `POST /imports/preview` y `POST /imports`; invalidación de la cache;
   - SC-005 (`import-performance.spec.ts`);
   - web: `ImportPanel` en Transacciones; cronometrar SC-004.
4. **US4, pendientes**:
   - dominio: `pendingForCycle`;
   - `GET /recurrings/pending`;
   - web: `PendingList` en Recurrentes.

Cada slice sigue la misma secuencia: `.feature` en rojo → 🛑 parada 1 → TDD de sus funciones
puras → API → web → verde (con las suites `@001-*` a `@003-*`) → 🛑 parada 2.

## Complexity Tracking

Sin violaciones de la constitución que justificar.
