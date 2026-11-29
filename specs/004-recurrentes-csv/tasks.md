---

description: "Tareas de la spec 004: Recurrentes e importación CSV"
---

# Tasks: Recurrentes e importación CSV

**Input**: Design documents from `specs/004-recurrentes-csv/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/openapi.yaml, quickstart.md. La 003 cerrada (su T090 hecho).

**Tests**: OBLIGATORIOS en este proyecto (constitución, principio VII). Cada slice abre con una
tarea de aceptación por escenario (BDD), sigue con el test unitario de cada regla antes de su
código (TDD) y cierra con su Checkpoint. Cada Checkpoint es una parada humana: el agente se
detiene y espera un "sigue".

**Organization**: una fase por historia (slice vertical: contrato, dominio, API y web), en orden
de prioridad.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: se puede hacer en paralelo (archivos distintos, sin dependencias pendientes)
- **[Story]**: historia de spec.md (US1…US4)
- Rutas según plan.md: `apps/api/`, `apps/web/`, `packages/shared/`, escenarios en
  `specs/004-recurrentes-csv/features/`
- La 004 se construye sobre el código de la 001 a la 003. "Suite completa" incluye los 53
  escenarios `@001-*`, los 23 `@002-*` y los 21 `@003-*`, que tienen que seguir en verde en cada
  parada.

## Reglas del doble ciclo (valen en cada slice)

1. Escribir los escenarios del slice en su `.feature` (`# language: es`, tag de feature
   `@004-USn`, tag de escenario `@004-USn-En`, mismos datos que spec.md) y sus steps. Reutilizar
   los steps de la 001 (cuentas, categorías, sueldo, gastos, ingresos, borrar, saldo, "hoy es",
   "se rechaza con el mensaje") y el `Dado el contexto común` de la 003.
2. Correrlos: MUST fallar por falta de funcionalidad, no por compilación ni configuración. Un
   escenario de guarda (constitución 1.0.2) puede pasar: se lista aparte en la Parada 1 con su
   motivo y el slice en que nació ese comportamiento. Guardas esperadas: ninguna (research R10).
3. Sin `Antecedentes`: los 27 escenarios abren con el step explícito `Dado el contexto común`,
   como en spec.md, que aplica el contexto `004` (research R10).
4. Los steps verifican: un `Dado` comprueba el estado que describe y un `Cuando` confirma que la
   acción tuvo éxito, salvo que el escenario espere un rechazo (constitución 1.0.2). El `After`
   de la 002 falla si una respuesta ≥ 400 no la consumió `se rechaza con el mensaje …`.
5. "Corre el registro diario" llama a `world.app.get(RecurringRunner).runDue()` con el `Clock`
   fijo del escenario; todo lo demás va por HTTP (research R10, plan: observación 2).
6. 🛑 **Parada 1**: mostrar cada `.feature`, el escenario de spec.md que cubre y la salida en
   rojo. Con el "sigue": commit `test(004-USn): …`.
7. TDD: test unitario en rojo → mínimo código → refactor, por cada función pura. Registrar en el
   reporte que cada test falló antes de existir su código.
8. API y web del slice; los escenarios pasan sin editar, saltar ni borrar ninguno. Los escenarios
   corren con `MemorySummaryCache` (003) y sin Redis: una invalidación olvidada los hace fallar.
9. 🛑 **Parada 2**: escenarios del slice en verde, suite completa en verde (`@001-*` a `@003-*`
   incluidos), cobertura, lint, typecheck, contrato y cómo probarlo a mano (Independent Test).
   Con el "sigue": commit `feat(004-USn): …`.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: confirmar la base de la 003, sumar la única dependencia nueva y confirmar la
cobertura. Sin comportamiento de producto.

- [ ] T001 Verificar la base: rama `004-recurrentes-csv` al día con la 003 cerrada; `pnpm test`, `pnpm lint` y `pnpm typecheck` en verde con los 53 escenarios `@001-*`, los 23 `@002-*` y los 21 `@003-*` (scripts de `package.json` en la raíz)
- [ ] T002 [P] Agregar `bullmq` a `apps/api/package.json` con `pnpm --filter api add bullmq`, con la justificación de research R16 (la cola del job diario que fija la constitución; usa el `ioredis` que instaló la 003)
- [ ] T003 [P] Confirmar que el umbral de cobertura del 90 % de `apps/api/jest.config.ts` cubre `src/domain` (donde vivirán `recurring.ts`, `import-csv.ts` e `integrity.ts`) y que el de `packages/shared/vitest.config.ts` cubre `src/money` (donde vivirá `parseCsvAmount`); si falta alguno, agregarlo

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: contrato combinado con la 004, marca de origen en las transacciones (con su
migración y `createInSession`), cola de recurrentes con su runner vacío, contexto común `004` y
entrada Recurrentes en la navegación.

**⚠️ CRITICAL**: ninguna historia empieza antes de terminar esta fase.

**Nota sobre el orden del plan**: el plan ponía `origin`, la migración 0002 y `createInSession`
en US1. Van acá porque el contrato combinado redefine `Transaction` con `origin` obligatorio y
los tests de contrato de la 001 lo exigen desde que existe el contrato de la 004. Mismo criterio
que la 002 con `TransactionSaved.budgetAlerts` (su T007): es forma, no comportamiento, y lo
prueban un test de contrato y uno de migración.

- [ ] T004 Volver a crear `apps/api/test/contract/pending-operations.ts` con `listRecurrings`, `createRecurring`, `listPendingRecurrings`, `updateRecurring`, `deleteRecurring`, `pauseRecurring`, `resumeRecurring`, `previewImport` y `confirmImport`, y cambiar `apps/api/test/contract/operations.contract.spec.ts` para exigir igualdad entre el documento de Nest y el contrato combinado 001 + 002 + 003 + 004 menos las operaciones pendientes (la 003 lo dejó en igualdad exacta); cada slice saca de la lista las que implementa. Correr `pnpm contract:types` para generar los tipos del contrato combinado
- [ ] T005 Test de integración en rojo en `apps/api/test/integration/transaction-origin-migration.spec.ts` contra `MongoMemoryReplSet` (una transacción sin `origin` queda con `origin: 'manual'`; una que ya tiene `origin` no cambia; correrla dos veces no cambia nada; corre después de `0001-cycle-allocation`) y luego implementar `apps/api/src/db/migrations/0002-transaction-origin.ts` (`updateMany` con `$exists: false`, la ejecuta `apps/api/src/db/migrations/run-migrations.ts` por orden de nombre) y agregar a `apps/api/src/db/schemas/transaction.schema.ts` los campos de data-model.md `transactions.origin` y `transactions.recurringId`, según research R6
- [ ] T006 Test de contrato en rojo en `apps/api/test/contract/transaction-origin.contract.spec.ts` (`createTransaction`, `updateTransaction` y el listado de transacciones de la 001, de gasto, ingreso, transferencia y sueldo, validan contra el `Transaction` redefinido del contrato combinado, con `origin: 'manual'` y `recurringId: null`) y luego extraer en `apps/api/src/transactions/transactions.service.ts` el alta a `createInSession(input, origin, session)` con las mismas validaciones (`validateTransactionInput`, `resolveCycleForDate`) y el mismo `group` copiado de la categoría; el alta a mano la llama con `origin: 'manual'`, y los DTOs de `apps/api/src/transactions/dto/` devuelven data-model.md `transactions.origin` y `transactions.recurringId`; exportar `TransactionsService` desde `apps/api/src/transactions/transactions.module.ts`. Es un refactor: los 53 escenarios `@001-*` siguen en verde sin tocarlos (research R5)
- [ ] T007 Test en rojo en `apps/api/src/recurrings/recurring-scheduler.spec.ts` y luego implementar `apps/api/src/recurrings/recurring-scheduler.ts`, según research R3: puerto `RecurringScheduler` (`start(onRun)`, `stop()`) con su token de inyección; `BullRecurringScheduler` probado con una cola y un worker falsos (`start` llama a `upsertJobScheduler('daily-recurrings', { pattern: '5 0 * * *', tz: APP_TIMEZONE })` sobre la cola `recurrings`, crea un worker con concurrencia 1 que llama a `onRun`; un error de Redis o de `onRun` registra un `warn` y nunca lanza; `start` no espera a Redis: llama a `upsertJobScheduler(...)` sin bloquear el arranque y, si falla, registra un `warn` con `.catch`; la cola y el worker tienen un handler `on('error')` que registra un `warn` por desconexión, no por cada reintento; con una cola falsa cuya promesa nunca se resuelve, `start` termina igual; `stop` cierra worker y cola); `NoopRecurringScheduler` (`start` registra un `warn` y no hace nada); y `createRecurringScheduler(redisUrl?)`, que devuelve el Noop sin URL y el de BullMQ con URL. `bullmq` solo se importa en `apps/api/src/recurrings/`
- [ ] T008 Crear `apps/api/src/recurrings/recurring-runner.ts` con `RecurringRunner` y sus métodos `runDue()` y `processRule(rule)` vacíos (resuelven sin hacer nada; US1 los llena), y `apps/api/src/recurrings/recurrings.module.ts` (provee el runner y el scheduler con `createRecurringScheduler(REDIS_URL)`; al arrancar llama a `scheduler.start(() => runner.runDue())` y al apagar a `scheduler.stop()`; importa `MongooseModule.forFeature` con los modelos de `apps/api/src/db/`, el módulo del `Clock` de `apps/api/src/clock/`, `TransactionsModule` y `DashboardModule`); registrarlo en `apps/api/src/app.module.ts`. En `apps/api/test/acceptance/support/world.ts`, reemplazar el token del scheduler por `NoopRecurringScheduler` (research R3 y R10)
- [ ] T009 Agregar el contexto `004` a la tabla de `apps/api/test/acceptance/support/common-context.ts` (ciclo abierto desde 28-11-2026, sueldo $1.500.000 en "Cuenta Vista Demo", periodo mensual, "Arriendo" y "Supermercado" en necesidades, "Streaming" y "Gimnasio" en deseos, hoy 05-12-2026; el step verifica el saldo $1.500.000 con `GET /accounts`, el próximo abono estimado 28-12-2026 del ciclo abierto y el grupo de cada categoría), y en `apps/api/test/acceptance/support/hooks.ts` hacer que el `After` cubra `@002 or @003 or @004`. Verificar que los 23 escenarios `@002-*` y los 21 `@003-*` siguen en verde sin tocar sus `.feature`, según research R10
- [ ] T010 [P] Test en rojo de `apps/web/src/navigation/useHashScreen.test.ts` (`#/recurrentes` → `recurrings`; los casos de la 003 sin cambio, incluido el default en `dashboard`) y de `apps/web/src/App.test.tsx` (navegación con "Dashboard", "Transacciones", "Presupuesto" y "Recurrentes", en ese orden; la entrada activa se marca), y luego cambiar `apps/web/src/navigation/useHashScreen.ts` y `apps/web/src/App.tsx` con `apps/web/src/features/recurrings/RecurringsScreen.tsx` como pantalla vacía con su título, solo con tokens de DESIGN.md, según research R14
- [ ] T011 Correr `pnpm contract:types`, `pnpm test`, `pnpm lint` y `pnpm typecheck` (scripts de `package.json` en la raíz): los 53 escenarios `@001-*`, los 23 `@002-*`, los 21 `@003-*` y los tests de contrato siguen en verde con el contrato combinado

**Checkpoint**: base de la 004 lista; suite completa en verde. Commit `chore(004): contrato combinado, origen de transacciones, cola de recurrentes y navegación`.

---

## Phase 3: User Story 1 - Programar un recurrente y que se registre solo (Priority: P1) 🎯 MVP

**Goal**: crear un recurrente de gasto o ingreso y que cada fecha vencida quede registrada en el
ciclo una sola vez, por el job diario, al arrancar la API o al crearlo si empieza hoy; una fecha
que las reglas de la 001 rechazan queda como no registrada con su motivo.

**Independent Test**: con un ciclo abierto, crear un recurrente con fecha de hoy, correr el
registro diario dos veces y ver un solo gasto en el ciclo con los datos del recurrente.

### Acceptance (BDD) for User Story 1 — escribir primero, deben fallar

- [ ] T012 [US1] Crear `specs/004-recurrentes-csv/features/004-US1-registro-recurrente.feature` con `# language: es`, `@004-US1`, la `Característica` de US1 y sin `Antecedentes` (`Dado el contexto común` en todos)
- [ ] T013 [US1] Escenario `@004-US1-E1` ("Arriendo Demo" $450.000 en "Arriendo", mensual desde 10-12-2026 → activo con próxima fecha 10-12-2026 y sin gastos nuevos) en `specs/004-recurrentes-csv/features/004-US1-registro-recurrente.feature`
- [ ] T014 [US1] Escenario `@004-US1-E2` (hoy 10-12-2026, corre el registro → gasto $450.000 en "Arriendo" del 10-12-2026, nota "Arriendo Demo", marca de recurrente, saldo $1.050.000, próxima fecha 10-01-2027) en `specs/004-recurrentes-csv/features/004-US1-registro-recurrente.feature`
- [ ] T015 [US1] Escenario `@004-US1-E3` (el registro ya corrió hoy; corre otra vez → un solo gasto del 10-12-2026) en `specs/004-recurrentes-csv/features/004-US1-registro-recurrente.feature`
- [ ] T016 [US1] Escenario `@004-US1-E4` (gasto del 10-12-2026 registrado y borrado; hoy 11-12-2026, corre el registro → no se vuelve a registrar) en `specs/004-recurrentes-csv/features/004-US1-registro-recurrente.feature`
- [ ] T017 [US1] Escenario `@004-US1-E5` ("Streaming Demo" $9.990 mensual desde 31-12-2026, sin correr; hoy 31-01-2027 → gastos del 31-12-2026 y del 31-01-2027, próxima fecha 28-02-2027) en `specs/004-recurrentes-csv/features/004-US1-registro-recurrente.feature`
- [ ] T018 [US1] Escenario `@004-US1-E6` (ingreso "Arriendo bodega Demo" $80.000 mensual desde 15-12-2026; hoy 15-12-2026 → ingreso de $80.000 sin categoría, nota "Arriendo bodega Demo") en `specs/004-recurrentes-csv/features/004-US1-registro-recurrente.feature`
- [ ] T019 [US1] Escenario `@004-US1-E7` (sin correr el 10-12 ni el 11-12; sueldo del 11-12-2026 cerró el ciclo; hoy 12-12-2026 → el 10-12-2026 queda no registrado con "La fecha es anterior al inicio del ciclo abierto (11-12-2026)") en `specs/004-recurrentes-csv/features/004-US1-registro-recurrente.feature`
- [ ] T020 [US1] Escenario `@004-US1-E8` (mensual desde 01-12-2026 → "La fecha de inicio no puede ser anterior a hoy", no se crea) en `specs/004-recurrentes-csv/features/004-US1-registro-recurrente.feature`
- [ ] T021 [US1] Escenario `@004-US1-E9` ("Arriendo Demo" $450.000 sin categoría → "El gasto recurrente necesita una categoría", no se crea) en `specs/004-recurrentes-csv/features/004-US1-registro-recurrente.feature`
- [ ] T022 [US1] Escenario `@004-US1-E10` ("Streaming Demo" $9.990 en "Streaming" desde 05-12-2026, hoy → gasto del 05-12-2026 al crearlo, nota "Streaming Demo", marca de recurrente, saldo $1.490.010, próxima fecha 05-01-2027) en `specs/004-recurrentes-csv/features/004-US1-registro-recurrente.feature`
- [ ] T023 [US1] Crear `apps/api/test/acceptance/steps/recurrings.steps.ts` con la traducción de research R10: creo el gasto/ingreso recurrente "X" de $Y en "Cat", cuenta "Cuenta", {periodo} desde {fecha} → `POST /recurrings` (las variantes sin nombre, sin monto o sin cuenta completan datos ficticios fijos, para que solo falle lo que el escenario prueba; "sin categoría" manda `categoryId: null`); "Dado el gasto recurrente …" lo crea con el hoy del contexto (05-12-2026) y verifica `201` y `status: active`; corre el registro diario → `world.app.get(RecurringRunner).runDue()`; "el registro diario ya corrió hoy" y "su gasto del {fecha} registrado" lo corren y afirman que existe ese gasto; "y que después lo borré" → `DELETE` de la 001 sobre esa transacción, con `204`; "que el registro diario no ha corrido" afirma que no hay transacciones con ese `recurringId`; "que registré un sueldo con fecha …, que cerró el ciclo" usa el step de sueldo de la 001 y verifica que el ciclo abierto empieza ese día; aparece en la lista como {estado} con próxima fecha … → `GET /recurrings` (`status`, `nextDate`); el ciclo no tiene gastos nuevos; el ciclo tiene un gasto/ingreso de $X (en "Cat" / sin categoría) con fecha F, nota "N" y marca de recurrente → `note`, `origin: 'recurring'` y `recurringId`; la próxima fecha del recurrente es …; sigue habiendo un solo gasto …; no se vuelve a registrar el gasto del …; quedan registrados N gastos de $X, con fechas …; muestra esa fecha como no registrada, con el motivo … → `notRegistered`; y no se crea → no está en `GET /recurrings`. El saldo y el rechazo usan los steps de la 001
- [ ] T024 [US1] Correr `pnpm --filter api test:acceptance -- --tags @004-US1` y confirmar que los 10 escenarios fallan por falta de funcionalidad (404 de ruta inexistente en `/recurrings`; en E8 y E9, el mensaje no es el esperado), no por compilación, sobre `specs/004-recurrentes-csv/features/004-US1-registro-recurrente.feature`

**🛑 Parada 1 (US1)**: mostrar el `.feature`, el escenario de spec.md que cubre cada uno y la salida en rojo. Sin guardas. Esperar "sigue". Commit `test(004-US1): escenarios en rojo`.

### Unit and integration tests (TDD) for User Story 1 — rojo antes de cada implementación

- [ ] T025 [P] [US1] Test en rojo de `addMonthsClamped` en `apps/api/src/domain/dates.spec.ts` (31-12-2026 + 1 → 31-01-2027; + 2 → 28-02-2027; + 3 → 31-03-2027; 31-01-2028 + 1 → 29-02-2028; 28-11-2026 + 1 → 28-12-2026; n = 0 → la misma fecha; cruza el año), según research R2 y spec FR-002. Los tests de `nextExpectedDate` de la 001 no cambian
- [ ] T026 [US1] Test en rojo de `occurrenceAt` y `nextOccurrence` (sin pausas ni término) en `apps/api/src/domain/recurring.spec.ts` (mensual desde 31-12-2026: n = 0..3 → 31-12-2026, 31-01-2027, 28-02-2027, 31-03-2027; quincenal + 15 n; semanal + 7 n; `nextOccurrence` con 0 procesadas → la de inicio y con 2 → 28-02-2027), según research R2 y spec FR-002
- [ ] T027 [US1] Test en rojo de `planDueOccurrences` (sin pausas ni término) en `apps/api/src/domain/recurring.spec.ts` (desde 31-12-2026, 0 procesadas, hoy 31-01-2027 → dos `register` en orden; hoy antes del inicio → ninguna; 1 procesada → solo 31-01-2027; inicio = hoy → una), según research R2 y spec FR-003
- [ ] T028 [US1] Test en rojo de `validateRecurringInput` en `apps/api/src/domain/recurring.spec.ts` (inicio antes de hoy → `START_DATE_IN_PAST`; término antes del inicio → `END_BEFORE_START`; gasto sin categoría → `CATEGORY_REQUIRED` con "El gasto recurrente necesita una categoría"; ingreso con categoría → `INCOME_HAS_NO_CATEGORY`; monto inválido → `INVALID_AMOUNT` con el mensaje de la 001; fecha inválida → `INVALID_DATE`; nombre vacío tras `trim` → `NAME_REQUIRED`, el de la 001), según research R8 y spec FR-001
- [ ] T029 [US1] Test en rojo de `sortRecurrings` en `apps/api/src/domain/recurring.spec.ts` (por próxima fecha ascendente; los pausados y terminados al final; a igual fecha, por nombre con `localeCompare(…, 'es-CL')`), según spec FR-010
- [ ] T030 [P] [US1] Test de integración en rojo en `apps/api/test/integration/recurring-idempotency.spec.ts` contra `MongoMemoryReplSet` (SC-002, research R15): `runDue()` dos veces en paralelo con `Promise.all`; con días sin ejecutar (dos fechas vencidas); después de borrar un gasto registrado; `processRule` en paralelo con `runDue`; y al arrancar una instancia nueva de la app con un recurrente vencido, se registra (research R3). En todos, como máximo una transacción y una fecha procesada por recurrente y fecha
- [ ] T031 [P] [US1] Agregar en rojo a `apps/api/test/integration/dashboard-cache.spec.ts` las filas de US1 de la tabla de invalidación de data-model.md: registrar una fecha de un recurrente invalida el `cycleId` de la transacción creada; una fecha rechazada no invalida nada (research R9)
- [ ] T032 [P] [US1] Agregar en rojo a `apps/api/test/integration/index-check.spec.ts` el caso del índice único `{ recurringId: 1, date: 1 }` de `recurring_occurrences`: si falta, la app no arranca (constitución: los índices únicos son reglas de negocio)

### Implementation for User Story 1

- [ ] T033 [US1] Implementar `addMonthsClamped` en `apps/api/src/domain/dates.ts` y hacer que `nextExpectedDate` de `apps/api/src/domain/cycle.ts` la use con n = 1, hasta pasar su test y los de la 001 sin cambios
- [ ] T034 [US1] Implementar `occurrenceAt`, `nextOccurrence`, `planDueOccurrences`, `validateRecurringInput` y `sortRecurrings` en `apps/api/src/domain/recurring.ts`, sin Nest, Mongoose ni I/O, hasta pasar sus tests, según data-model.md `recurrings.name`, `recurrings.type`, `recurrings.amount`, `recurrings.currency`, `recurrings.accountId`, `recurrings.categoryId`, `recurrings.period`, `recurrings.startDate` y `recurrings.endDate`
- [ ] T035 [US1] Implementar `apps/api/src/db/schemas/recurring.schema.ts` según data-model.md `recurrings.name`, `recurrings.type`, `recurrings.amount`, `recurrings.currency`, `recurrings.accountId`, `recurrings.categoryId`, `recurrings.period`, `recurrings.startDate`, `recurrings.endDate`, `recurrings.status` (`active` al crear) y `recurrings.pauses` (`[]` al crear), con los índices `{ categoryId: 1 }` y `{ accountId: 1 }`; e `apps/api/src/db/schemas/recurring-occurrence.schema.ts` según data-model.md `recurring_occurrences.recurringId`, `recurring_occurrences.date`, `recurring_occurrences.outcome`, `recurring_occurrences.transactionId`, `recurring_occurrences.code` y `recurring_occurrences.message`, con el índice único `{ recurringId: 1, date: 1 }` declarado en `apps/api/src/db/index-check.ts`; hasta pasar el caso de T032
- [ ] T036 [US1] Implementar `RecurringRunner` en `apps/api/src/recurrings/recurring-runner.ts`, según research R3 y R4: `runDue()` pide hoy al `Clock` y llama a `processRule` por cada recurrente no terminado; `processRule(rule)` cuenta sus fechas procesadas, pide `planDueOccurrences` y, por cada fecha, en una `session.withTransaction`, inserta la fecha procesada y crea la transacción con `TransactionsService.createInSession(input, 'recurring', session)` (con `recurringId`, el nombre como nota y la categoría solo en gastos); si las reglas de la 001 la rechazan con un `DomainError`, la fecha queda `rejected` con su `code` y su `message`; un `E11000` del índice único deja ese recurrente y sigue con el siguiente; después de confirmar, `SummaryCache.invalidate` del `cycleId` de la transacción. Hasta pasar `apps/api/test/integration/recurring-idempotency.spec.ts` y las filas de US1 de `apps/api/test/integration/dashboard-cache.spec.ts`
- [ ] T037 [US1] Implementar `apps/api/src/recurrings/recurrings.service.ts`, `apps/api/src/recurrings/recurrings.controller.ts` y los DTOs en `apps/api/src/recurrings/dto/` según `contracts/openapi.yaml` (`Recurring`, `CreateRecurring`, `RecurringType`, `RecurringStatus`): `GET /recurrings` (cada recurrente con `nextDate` de `nextOccurrence` y `notRegistered` desde sus fechas `rejected`, en el orden de `sortRecurrings`) y `POST /recurrings` (`validateRecurringInput` con hoy del `Clock`; cuenta o categoría inexistente → `NOT_FOUND`; guarda y, si la fecha de inicio es hoy, llama a `runner.processRule` antes de responder, así el `201` ya trae la próxima fecha; Clarificación Q1); sacar `listRecurrings` y `createRecurring` de `apps/api/test/contract/pending-operations.ts`
- [ ] T038 [US1] En `apps/api/src/recurrings/recurrings.module.ts`, llamar a `runner.runDue()` al arrancar la app (`onApplicationBootstrap`, después de las migraciones que corre `apps/api/src/db/database.module.ts`), hasta pasar el caso de arranque de `apps/api/test/integration/recurring-idempotency.spec.ts` (research R3, plan: observación 3)
- [ ] T039 [P] [US1] Test de contrato en `apps/api/test/contract/recurrings.contract.spec.ts`: `listRecurrings` 200 (con un `nextDate` y un `notRegistered`), `createRecurring` 201, 422 `START_DATE_IN_PAST`, 422 `CATEGORY_REQUIRED` y 404 `NOT_FOUND`, y una transacción con `origin: 'recurring'` y su `recurringId`, validan contra el contrato combinado
- [ ] T040 [P] [US1] Test en rojo de `apps/web/src/features/recurrings/RecurringForm.test.tsx` (gasto o ingreso; nombre, monto con `MoneyInput`, cuenta, categoría solo en gasto, periodo, fecha de inicio y de término opcional; muestra el `message` de la API con `ErrorBanner`) y luego implementar `apps/web/src/features/recurrings/RecurringForm.tsx` con `createRecurring` desde `apps/web/src/api/client.ts`, según spec FR-001
- [ ] T041 [P] [US1] Test en rojo de `apps/web/src/features/recurrings/RecurringList.test.tsx` (nombre, tipo, monto con `formatClp` a la derecha y cifras tabulares, categoría, cuenta, periodo, próxima fecha con `formatDate` y estado "Activo", "Pausado" o "Terminado"; en el orden que llegan) y luego implementar `apps/web/src/features/recurrings/RecurringList.tsx`, según spec FR-010 y DESIGN.md › Components §4
- [ ] T042 [P] [US1] Test en rojo de `apps/web/src/features/recurrings/NotRegisteredBanner.test.tsx` (por cada fecha, `formatDate` y el `message` tal cual; nada si la lista está vacía) y luego implementar `apps/web/src/features/recurrings/NotRegisteredBanner.tsx` como banner de atención, solo con tokens, según spec FR-006 y DESIGN.md › Components §7
- [ ] T043 [P] [US1] Test en rojo en `apps/web/src/features/transactions/TransactionList.test.tsx` (una transacción con `origin: 'recurring'` muestra la etiqueta "Recurrente"; con `origin: 'manual'`, ninguna) y luego extender `apps/web/src/features/transactions/TransactionList.tsx`, solo con tokens existentes, según spec FR-005 y research R14
- [ ] T044 [US1] Test en rojo de `apps/web/src/features/recurrings/RecurringsScreen.test.tsx` (lista con `listRecurrings`, formulario de alta, al crear vuelve a cargar la lista, banner de fechas no registradas por recurrente) y luego implementar `apps/web/src/features/recurrings/RecurringsScreen.tsx`, según research R14
- [ ] T045 [US1] Correr `pnpm contract:types`, `pnpm --filter api test:acceptance -- --tags @004-US1` (10 en verde), `pnpm test` (`@001-*` a `@003-*` incluidos), `pnpm test:coverage`, `pnpm lint` y `pnpm typecheck` (scripts de `package.json` en la raíz); con `pnpm dev`, cronometrar a mano SC-001 (crear un recurrente; meta < 1 min) y anotar el tiempo en `specs/004-recurrentes-csv/quickstart.md` §5

**🛑 Parada 2 (US1)**: escenarios `@004-US1` en verde, suite completa en verde, cobertura del dominio, contrato, lint, typecheck, SC-001, SC-002 y la prueba a mano (Independent Test de US1). Esperar "sigue". Commit `feat(004-US1): recurrentes que se registran solos`.

---

## Phase 4: User Story 2 - Administrar mis recurrentes (Priority: P2)

**Goal**: editar, pausar, reanudar, ponerle término y borrar un recurrente sin cambiar lo ya
registrado; terminado es final; una categoría o cuenta con recurrentes no se puede borrar.

**Independent Test**: con un recurrente que ya registró un gasto, cambiar su monto y ver que el
gasto registrado no cambia y que el siguiente sale con el monto nuevo.

### Acceptance (BDD) for User Story 2 — escribir primero, deben fallar

- [ ] T046 [US2] Crear `specs/004-recurrentes-csv/features/004-US2-administrar-recurrentes.feature` con `# language: es`, `@004-US2`, la `Característica` de US2 y sin `Antecedentes` (`Dado el contexto común` en todos)
- [ ] T047 [US2] Escenario `@004-US2-E1` (gasto del 10-12-2026 registrado; cambio el monto a $470.000 y el 10-01-2027 corre el registro → el del 10-12-2026 sigue en $450.000 y el del 10-01-2027 es de $470.000) en `specs/004-recurrentes-csv/features/004-US2-administrar-recurrentes.feature`
- [ ] T048 [US2] Escenario `@004-US2-E2` (pausado el 05-12-2026; hoy 10-12-2026, corre el registro → ningún gasto de "Arriendo Demo" y aparece como pausado) en `specs/004-recurrentes-csv/features/004-US2-administrar-recurrentes.feature`
- [ ] T049 [US2] Escenario `@004-US2-E3` (pausado desde el 05-12-2026; hoy 15-12-2026, lo reanudo y corre el registro → no se registra el del 10-12-2026; próxima fecha 10-01-2027) en `specs/004-recurrentes-csv/features/004-US2-administrar-recurrentes.feature`
- [ ] T050 [US2] Escenario `@004-US2-E4` (borro el recurrente con su gasto del 10-12-2026 → no aparece en la lista y el gasto sigue con su nota "Arriendo Demo") en `specs/004-recurrentes-csv/features/004-US2-administrar-recurrentes.feature`
- [ ] T051 [US2] Escenario `@004-US2-E5` (término 10-01-2027, gastos del 10-12-2026 y del 10-01-2027 registrados; hoy 10-02-2027, corre el registro → no se registra el del 10-02-2027 y aparece como terminado) en `specs/004-recurrentes-csv/features/004-US2-administrar-recurrentes.feature`
- [ ] T052 [US2] Escenario `@004-US2-E6` (borrar la categoría "Arriendo" → "No se puede borrar: la categoría tiene 1 recurrente" y la categoría sigue existiendo) en `specs/004-recurrentes-csv/features/004-US2-administrar-recurrentes.feature`
- [ ] T053 [US2] Escenario `@004-US2-E7` (terminado con término 10-01-2027, hoy 10-02-2027; cambio el término a 10-06-2027 → "Un recurrente terminado no se puede editar; crea uno nuevo" y sigue terminado) en `specs/004-recurrentes-csv/features/004-US2-administrar-recurrentes.feature`
- [ ] T054 [US2] Extender `apps/api/test/acceptance/steps/recurrings.steps.ts`: "con fecha de término …" en la creación; cambio su monto a $X / cambio su fecha de término a … → `PATCH /recurrings/{id}`; "y el {fecha} corre el registro diario" cambia el `Clock` y llama a `runDue()`; "que lo pausé el {fecha}" y "pausado desde el {fecha}" → `POST /recurrings/{id}/pause` con ese hoy, y verifican `status: paused`; lo reanudo → `POST /recurrings/{id}/resume`; borro el recurrente → `DELETE /recurrings/{id}`; "sus gastos del … y del … registrados" corren el registro en cada fecha y los afirman; "terminado (fecha de término …, hoy es …)" crea, registra hasta el término, cambia hoy, corre el registro y verifica `status: ended`; el gasto del {fecha} sigue en $X / es de $Y; no se registra ningún gasto de "N"; aparece como pausado / terminado; sigue terminado; no aparece en la lista de recurrentes; el gasto del {fecha} sigue en el ciclo con su nota "N". Borrar la categoría y "la categoría sigue existiendo" usan los steps de la 001
- [ ] T055 [US2] Correr los escenarios `@004-US2` y confirmar que los 7 fallan por falta de funcionalidad (404 de ruta inexistente en `PATCH`, `DELETE`, `pause` y `resume`; en E5 se registra el 10-02-2027 porque el término aún no se aplica; en E6 la 001 deja borrar la categoría), sobre `specs/004-recurrentes-csv/features/004-US2-administrar-recurrentes.feature`. Sin guardas (research R10)

**🛑 Parada 1 (US2)**: `.feature`, escenarios de spec.md y salida en rojo. Sin guardas. Esperar "sigue". Commit `test(004-US2): escenarios en rojo`.

### Unit and integration tests (TDD) for User Story 2

- [ ] T056 [US2] Test en rojo de `isPausedOn` en `apps/api/src/domain/recurring.spec.ts` (`from ≤ fecha` y (`to` nulo o `fecha < to`); reanudar el mismo día de una fecha la deja fuera de la pausa; sin pausas → `false`), según research R2 y spec FR-008
- [ ] T057 [US2] Test en rojo de `planDueOccurrences` y `nextOccurrence` con pausas y término en `apps/api/src/domain/recurring.spec.ts` (pausado el 05-12-2026, hoy 10-12-2026 → 10-12-2026 como `skip`; reanudado el 15-12-2026 → próxima 10-01-2027; término 10-01-2027 con 2 procesadas y hoy 10-02-2027 → ninguna fecha y queda terminado; la fecha igual al término se registra; `nextOccurrence` → `null` si está pausado, terminado o pasa el término), según research R2 y spec FR-008 y FR-010
- [ ] T058 [US2] Test en rojo de `decideRecurringEdit` en `apps/api/src/domain/recurring.spec.ts` (terminado → `RECURRING_ENDED` con "Un recurrente terminado no se puede editar; crea uno nuevo"; término antes del inicio → `END_BEFORE_START`; término antes de la próxima fecha → queda `ended` en la misma escritura; `endDate: null` quita el término; monto inválido → `INVALID_AMOUNT`; gasto con categoría `null` → `CATEGORY_REQUIRED`; ingreso con categoría → `INCOME_HAS_NO_CATEGORY`), según research R7 y spec FR-007 y FR-010
- [ ] T059 [US2] Test en rojo de `decidePause` y `decideResume` en `apps/api/src/domain/recurring.spec.ts` (pausar un activo → `paused` con la pausa `{ from: hoy, to: null }`; reanudar un pausado → `active` y la pausa vigente con `to: hoy`; pausar uno pausado → `RECURRING_NOT_ACTIVE`; reanudar uno activo → `RECURRING_NOT_PAUSED`; un terminado → `RECURRING_ENDED` en los dos), según research R7 y spec FR-008 y FR-010
- [ ] T060 [P] [US2] Test en rojo de `usageMessage` en `apps/api/src/domain/integrity.spec.ts` (categoría y 1 → "No se puede borrar: la categoría tiene 1 recurrente"; cuenta y 2 → "No se puede borrar: la cuenta tiene 2 recurrentes"), según spec FR-011
- [ ] T061 [P] [US2] Test de integración en rojo en `apps/api/test/integration/recurring-integrity.spec.ts` contra `MongoMemoryReplSet` (research R7): borrar una categoría o una cuenta con un recurrente en cualquier estado, también terminado → `409 HAS_RECURRINGS` con el conteo; con transacciones y recurrentes → `HAS_TRANSACTIONS` de la 001; después de borrar el recurrente, se puede borrar; borrar un recurrente borra sus fechas procesadas y sus transacciones quedan con `origin` y `recurringId`

### Implementation for User Story 2

- [ ] T062 [US2] Implementar `isPausedOn`, `decideRecurringEdit`, `decidePause` y `decideResume` y extender `planDueOccurrences` y `nextOccurrence` con pausas y término en `apps/api/src/domain/recurring.ts`, y `usageMessage` en `apps/api/src/domain/integrity.ts`, hasta pasar sus tests, según data-model.md `recurrings.status`, `recurrings.pauses` y `recurrings.endDate`
- [ ] T063 [US2] Extender `RecurringRunner` en `apps/api/src/recurrings/recurring-runner.ts`: también recorre los pausados; una fecha `skip` queda como fecha procesada `skipped` sin transacción ni invalidación; si con una fecha el recurrente queda terminado, cambia su estado a `ended` en la misma transacción de Mongo (research R4 y R7), según data-model.md `recurring_occurrences.outcome`
- [ ] T064 [US2] Extender `apps/api/src/recurrings/recurrings.service.ts`, `apps/api/src/recurrings/recurrings.controller.ts` y los DTOs de `apps/api/src/recurrings/dto/` según `contracts/openapi.yaml` (`UpdateRecurring`): `PATCH /recurrings/{id}` con `decideRecurringEdit` (cambia solo la regla; las transacciones registradas no cambian), `DELETE /recurrings/{id}` (en una transacción, borra la regla y sus fechas procesadas), `POST /recurrings/{id}/pause` y `POST /recurrings/{id}/resume` con `decidePause` y `decideResume` y hoy del `Clock`; ninguno procesa fechas (FR-003); id inexistente, o cuenta o categoría inexistente → `NOT_FOUND`, como en `POST`; sacar `updateRecurring`, `deleteRecurring`, `pauseRecurring` y `resumeRecurring` de `apps/api/test/contract/pending-operations.ts`
- [ ] T065 [US2] Al borrar, contar los recurrentes de cualquier estado en `apps/api/src/categories/categories.service.ts` y `apps/api/src/accounts/accounts.service.ts`: `409 HAS_RECURRINGS` con `usageMessage`, después del chequeo de `HAS_TRANSACTIONS` de la 001, hasta pasar `apps/api/test/integration/recurring-integrity.spec.ts` (spec FR-011)
- [ ] T066 [P] [US2] Extender `apps/api/test/contract/recurrings.contract.spec.ts`: `updateRecurring` 200 y 409 `RECURRING_ENDED`, `deleteRecurring` 204 y 404, `pauseRecurring` y `resumeRecurring` 200 y 409 (`RECURRING_NOT_ACTIVE`, `RECURRING_NOT_PAUSED`), y el `409 HAS_RECURRINGS` de borrar una categoría y una cuenta, validan contra el contrato combinado
- [ ] T067 [P] [US2] Test en rojo en `apps/web/src/features/recurrings/RecurringList.test.tsx` (acciones Editar, Pausar, Reanudar y Borrar según el estado; un terminado solo muestra Borrar; borrar pide confirmación) y en `apps/web/src/features/recurrings/RecurringForm.test.tsx` (modo edición: tipo, periodo y fecha de inicio a la vista sin poder cambiarlos; muestra el `message` de un 409), y luego extender `apps/web/src/features/recurrings/RecurringList.tsx`, `apps/web/src/features/recurrings/RecurringForm.tsx` y `apps/web/src/features/recurrings/RecurringsScreen.tsx` con `updateRecurring`, `deleteRecurring`, `pauseRecurring` y `resumeRecurring`, según spec FR-007 a FR-010
- [ ] T068 [P] [US2] Test en `apps/web/src/features/categories/CategoriesPanel.test.tsx` y `apps/web/src/features/accounts/AccountsPanel.test.tsx`: un `409 HAS_RECURRINGS` al borrar muestra su `message` tal cual. Si ya pasa con el manejo de errores de la 001, no se cambia el componente
- [ ] T069 [US2] Correr `pnpm contract:types`, los escenarios `@004-US2` (7 en verde), `pnpm test`, `pnpm test:coverage`, `pnpm lint` y `pnpm typecheck` (scripts de `package.json` en la raíz)

**🛑 Parada 2 (US2)**: escenarios `@004-US2` en verde, suite completa en verde (US1 y `@001-*` a `@003-*` incluidos), cobertura, contrato, lint, typecheck y prueba a mano (Independent Test de US2). Esperar "sigue". Commit `feat(004-US2): administrar recurrentes`.

---

## Phase 5: User Story 3 - Importar movimientos desde un archivo CSV (Priority: P3)

**Goal**: subir un CSV `fecha;detalle;monto` a una cuenta, ver la vista previa con errores y
posibles duplicados, asignar categorías y confirmar: todas las filas seleccionadas o ninguna.

**Independent Test**: con un ciclo abierto, importar un archivo de tres filas en una cuenta,
asignar categorías, confirmar y ver los tres movimientos en el ciclo y el saldo de la cuenta
actualizado.

### Acceptance (BDD) for User Story 3 — escribir primero, deben fallar

- [ ] T070 [US3] Crear `specs/004-recurrentes-csv/features/004-US3-importar-csv.feature` con `# language: es`, `@004-US3`, la `Característica` de US3 y sin `Antecedentes` (`Dado el contexto común` en todos)
- [ ] T071 [US3] Escenario `@004-US3-E1` (tres filas; "Supermercado" a los dos gastos y confirmo → gastos de $45.990 y $8.500 con notas "Supermercado Demo" y "Feria Demo", ingreso de $12.000 con nota "Reembolso Demo", saldo $1.457.510) en `specs/004-recurrentes-csv/features/004-US3-importar-csv.feature`
- [ ] T072 [US3] Escenario `@004-US3-E2` (fila lista; `-1.234,50` con "El monto debe ser un número entero mayor que 0"; 20-11-2026 con "La fecha es anterior al inicio del ciclo abierto (28-11-2026)"; solo la primera se puede seleccionar) en `specs/004-recurrentes-csv/features/004-US3-importar-csv.feature`
- [ ] T073 [US3] Escenario `@004-US3-E3` (confirmo sin categoría → "Asigna una categoría a cada gasto" y no se registra nada) en `specs/004-recurrentes-csv/features/004-US3-importar-csv.feature`
- [ ] T074 [US3] Escenario `@004-US3-E4` (gasto existente de $45.990 del 02-12-2026 → la primera fila "Posible duplicado" sin seleccionar, la segunda seleccionada) en `specs/004-recurrentes-csv/features/004-US3-importar-csv.feature`
- [ ] T075 [US3] Escenario `@004-US3-E5` (primera fila `Fecha,Descripción,Cargo,Abono` → "El archivo no tiene el formato esperado: fecha;detalle;monto" y no hay vista previa) en `specs/004-recurrentes-csv/features/004-US3-importar-csv.feature`
- [ ] T076 [US3] Escenario `@004-US3-E6` (501 filas → "El archivo tiene más de 500 filas" y no hay vista previa) en `specs/004-recurrentes-csv/features/004-US3-importar-csv.feature`
- [ ] T077 [US3] Escenario `@004-US3-E7` (dos filas `04-12-2026;Café Demo;-2.500` → la primera lista y seleccionada, la segunda "Posible duplicado" sin seleccionar) en `specs/004-recurrentes-csv/features/004-US3-importar-csv.feature`
- [ ] T078 [US3] Crear `apps/api/test/acceptance/steps/imports.steps.ts` con la traducción de research R10: importo en "Cuenta" un archivo con las filas `…` → `POST /imports/preview` con `content` = `fecha;detalle;monto` más las filas, una por línea, tal cual; "un archivo cuya primera fila es `…`" → esa línea seguida de una fila ficticia válida; "un archivo con 501 filas de movimientos" → encabezado y 501 filas ficticias válidas; asigno "Cat" a los dos gastos y confirmo → `POST /imports` con las filas seleccionadas, el monto con signo y `categoryId` en los gastos, con `201`; confirmo sin asignarle categoría → `POST /imports` sin `categoryId`; la vista previa muestra la fila N lista para importar / con el error … / como "Posible duplicado" → `rows[N].status` y `message`; seleccionada / sin seleccionar → `rows[N].selected`; solo la primera se puede seleccionar → las demás con `status: error`; no hay vista previa → la respuesta fue 422 y sin `rows`; el ciclo tiene N gastos nuevos en "Cat", de $X y $Y, con notas …, un ingreso de $Z con nota … → transacciones con `origin: 'import'`; no se registra nada → ninguna transacción con `origin: 'import'`. El gasto previo, el saldo y el rechazo usan los steps de la 001
- [ ] T079 [US3] Correr los escenarios `@004-US3` y confirmar que los 7 fallan por falta de funcionalidad (404 de ruta inexistente en `/imports/preview`; en E3, E5 y E6, el mensaje no es el esperado), sobre `specs/004-recurrentes-csv/features/004-US3-importar-csv.feature`. Sin guardas

**🛑 Parada 1 (US3)**: `.feature`, escenarios de spec.md y salida en rojo. Sin guardas. Esperar "sigue". Commit `test(004-US3): escenarios en rojo`.

### Unit and integration tests (TDD) for User Story 3

- [ ] T080 [P] [US3] Test en rojo de `parseCsvAmount` en `packages/shared/src/money/money.test.ts` (`-45.990` → -45990; `12.000` → 12000; `-45990`; `$-45.990` y `-$45.990` → -45990; `+$12.000` → 12000; `-1.234,50`, `0`, `abc`, `1.2345` y vacío → inválido), según research R11 y spec FR-013
- [ ] T081 [US3] Test en rojo de `parseImportCsv` en `apps/api/src/domain/import-csv.spec.ts` (quita el BOM; acepta `\r\n`; ignora líneas vacías; encabezado con `trim` y en minúsculas; encabezado distinto → `IMPORT_BAD_FORMAT` con "El archivo no tiene el formato esperado: fecha;detalle;monto"; vacío o solo encabezado → `IMPORT_EMPTY`; 500 filas pasa y 501 → `IMPORT_TOO_MANY_ROWS`; fila con 2 o 4 columnas → `ROW_COLUMNS`; `31-02-2026` → `INVALID_DATE` con el mensaje de la 001; monto inválido → `INVALID_AMOUNT` con "El monto debe ser un número entero mayor que 0"; el signo da el tipo; detalle vacío → `null`; número de línea del archivo, desde 2), según research R11 y spec FR-012, FR-013 y FR-019
- [ ] T082 [US3] Test en rojo de `markDuplicates` en `apps/api/src/domain/import-csv.spec.ts` (fila igual a un movimiento de la cuenta en fecha y monto con signo → `duplicate` y `selected: false`; dos filas iguales → la primera `ready` y seleccionada, la segunda `duplicate`; si la primera coincide con un movimiento, las dos `duplicate`; mismo monto con otro signo no es duplicado; un sueldo o una transferencia que entra cuenta como ingreso y una que sale como gasto, con `signedAmountFor` de la 001; las filas con error no se comparan), según research R12, Clarificación Q2 y spec FR-017
- [ ] T083 [US3] Test en rojo de `validateImportConfirmation` en `apps/api/src/domain/import-csv.spec.ts` (sin filas → `IMPORT_NOTHING_SELECTED`; 501 → `IMPORT_TOO_MANY_ROWS`; un gasto sin `categoryId` → `IMPORT_CATEGORY_REQUIRED` con "Asigna una categoría a cada gasto"; en ese orden; filas válidas → sin error), según research R12 y spec FR-016 y FR-018
- [ ] T084 [P] [US3] Test de integración en rojo en `apps/api/test/integration/import-confirm.spec.ts` contra `MongoMemoryReplSet` (spec FR-018): si una fila deja de ser válida entre la vista previa y la confirmación (entró el sueldo y cerró el ciclo), no se registra ninguna y responde el error de esa fila; con todas válidas se registran todas, con `origin: 'import'`, y la respuesta trae los `budgetAlerts` de la 002 de los grupos tocados
- [ ] T085 [P] [US3] Test de integración en rojo en `apps/api/test/integration/import-performance.spec.ts` contra `MongoMemoryReplSet`: `POST /imports/preview` con 500 filas válidas sobre una cuenta con 300 transacciones responde en < 2 s (SC-005, research R15)
- [ ] T086 [P] [US3] Agregar en rojo a `apps/api/test/integration/dashboard-cache.spec.ts` la fila de US3 de la tabla de invalidación de data-model.md: confirmar una importación invalida los `cycleId` de las transacciones creadas (research R9)

### Implementation for User Story 3

- [ ] T087 [P] [US3] Implementar `parseCsvAmount` en `packages/shared/src/money/index.ts` reutilizando `parseClpInput` de la 001, exportado desde `packages/shared/src/index.ts`, hasta pasar su test
- [ ] T088 [US3] Implementar `parseImportCsv`, `markDuplicates` y `validateImportConfirmation` en `apps/api/src/domain/import-csv.ts`, sin Nest, Mongoose ni I/O, hasta pasar sus tests, según data-model.md `ImportPreviewRow.line`, `ImportPreviewRow.date`, `ImportPreviewRow.detail`, `ImportPreviewRow.amount`, `ImportPreviewRow.type`, `ImportPreviewRow.status`, `ImportPreviewRow.code`, `ImportPreviewRow.message` y `ImportPreviewRow.selected`
- [ ] T089 [US3] Implementar `apps/api/src/imports/imports.service.ts`, `apps/api/src/imports/imports.controller.ts`, `apps/api/src/imports/imports.module.ts` (registrado en `apps/api/src/app.module.ts`) y los DTOs de `apps/api/src/imports/dto/` según `contracts/openapi.yaml` (`PreviewImport`, `ImportPreview`, `ImportPreviewRow`, `ConfirmImport`, `ImportResult`), según research R12: `POST /imports/preview` (cuenta inexistente → `NOT_FOUND`; error del archivo → 422 con su código; cada fila leída se valida con las reglas de la 001, fecha no posterior a hoy y `resolveCycleForDate` con hoy del `Clock`; los movimientos de la cuenta en las fechas del archivo van a `markDuplicates`; no guarda nada) y `POST /imports` (`validateImportConfirmation`; después, en una `session.withTransaction`, `createInSession(input, 'import', session)` por fila; si una falla, no se registra ninguna y responde el error de esa fila; después de confirmar, `SummaryCache.invalidate` de los ciclos tocados; responde las transacciones y los `budgetAlerts` de la 002 de los grupos tocados); subir el límite del parser JSON a 1 MB en `apps/api/src/main.ts` (research R12); sacar `previewImport` y `confirmImport` de `apps/api/test/contract/pending-operations.ts`. Hasta pasar `apps/api/test/integration/import-confirm.spec.ts`, `apps/api/test/integration/import-performance.spec.ts` y la fila de US3 de `apps/api/test/integration/dashboard-cache.spec.ts`
- [ ] T090 [P] [US3] Test de contrato en `apps/api/test/contract/imports.contract.spec.ts`: `previewImport` 200 (con filas `ready`, `error` y `duplicate`), 422 `IMPORT_BAD_FORMAT`, `IMPORT_EMPTY` e `IMPORT_TOO_MANY_ROWS` y 404 `NOT_FOUND`; `confirmImport` 201 (con `budgetAlerts`), 422 `IMPORT_NOTHING_SELECTED` e `IMPORT_CATEGORY_REQUIRED` y el error de una fila, validan contra el contrato combinado; un archivo de 3.000 filas responde 422 `IMPORT_TOO_MANY_ROWS`, no 413
- [ ] T091 [P] [US3] Test en rojo de `apps/web/src/features/imports/ImportPreviewTable.test.tsx` (por fila: fecha con `formatDate`, detalle, monto con `formatClp` y cifras tabulares, tipo, estado y casilla; una fila con error muestra su `message` con los tokens `error` y `error-container` y su casilla deshabilitada; un "Posible duplicado" con `warning` y `warning-container`, sin seleccionar y seleccionable; selector de categoría solo en los gastos) y luego implementar `apps/web/src/features/imports/ImportPreviewTable.tsx`, según spec FR-014 y FR-017 y DESIGN.md › Components §4
- [ ] T092 [US3] Test en rojo de `apps/web/src/features/imports/ImportPanel.test.tsx` (elegir la cuenta y el archivo con `<input type="file">`, leerlo con `File.text()` y llamar a `previewImport`; un 422 muestra su `message` con `ErrorBanner` y ninguna tabla; confirmar manda solo las filas seleccionadas con su categoría a `confirmImport`; al confirmar, muestra los `budgetAlerts` con `AlertBanner` y avisa para recargar las transacciones; cerrar el panel descarta la vista previa) y luego implementar `apps/web/src/features/imports/ImportPanel.tsx` y abrirlo con un botón "Importar CSV" desde la pantalla Transacciones de `apps/web/src/App.tsx`, como los paneles de cuentas y categorías de la 001, según research R14 y Clarificación Q3
- [ ] T093 [P] [US3] Test en rojo en `apps/web/src/features/transactions/TransactionList.test.tsx` (una transacción con `origin: 'import'` muestra la etiqueta "Importado") y luego extender `apps/web/src/features/transactions/TransactionList.tsx`, solo con tokens existentes, según spec FR-018 y research R14
- [ ] T094 [US3] Correr `pnpm contract:types`, los escenarios `@004-US3` (7 en verde), `pnpm test`, `pnpm test:coverage`, `pnpm lint` y `pnpm typecheck` (scripts de `package.json` en la raíz); anotar el tiempo de `import-performance.spec.ts` (SC-005; meta < 2 s) y, con `pnpm dev` y un archivo de 50 filas ficticias, cronometrar a mano SC-004 (meta < 5 min), en `specs/004-recurrentes-csv/quickstart.md` §5

**🛑 Parada 2 (US3)**: escenarios `@004-US3` en verde, suite completa en verde (US1, US2 y `@001-*` a `@003-*` incluidos), cobertura, contrato, lint, typecheck, SC-004, SC-005 y la prueba a mano de quickstart.md §3. Esperar "sigue". Commit `feat(004-US3): importar movimientos desde CSV`.

---

## Phase 6: User Story 4 - Ver los recurrentes pendientes del ciclo (Priority: P4)

**Goal**: en la pantalla Recurrentes, ver los gastos recurrentes activos que vencen desde hoy
hasta antes del próximo abono estimado, en orden de fecha, con su total.

**Independent Test**: con un ciclo abierto y recurrentes con fechas antes y después del próximo
abono estimado, ver solo los que caen antes, con su total.

### Acceptance (BDD) for User Story 4 — escribir primero, deben fallar

- [ ] T095 [US4] Crear `specs/004-recurrentes-csv/features/004-US4-pendientes.feature` con `# language: es`, `@004-US4`, la `Característica` de US4 y sin `Antecedentes` (`Dado el contexto común` en todos)
- [ ] T096 [US4] Escenario `@004-US4-E1` ("Arriendo Demo" 10-12-2026 $450.000 y "Streaming Demo" 20-12-2026 $9.990, en ese orden, total $459.990; no aparece "Gimnasio Demo") en `specs/004-recurrentes-csv/features/004-US4-pendientes.feature`
- [ ] T097 [US4] Escenario `@004-US4-E2` (hoy 10-12-2026 y "Arriendo Demo" ya registrado → solo "Streaming Demo" 20-12-2026 $9.990, total $9.990) en `specs/004-recurrentes-csv/features/004-US4-pendientes.feature`
- [ ] T098 [US4] Escenario `@004-US4-E3` ("Streaming Demo" pausado e ingreso "Arriendo bodega Demo" → no hay pendientes y el total es $0) en `specs/004-recurrentes-csv/features/004-US4-pendientes.feature`
- [ ] T099 [US4] Extender `apps/api/test/acceptance/steps/recurrings.steps.ts`: "los gastos recurrentes "A" ($X en "Cat", {periodo} desde F), …" crea cada uno y lo verifica; "los mismos tres recurrentes" crea los tres de `@004-US4-E1`; "el registro diario ya registró "N"" corre el registro y afirma su gasto; "pausado" en la creación pausa y verifica `status: paused`; veo los pendientes del ciclo → `GET /recurrings/pending`, con `200`; se muestran "A" F $X y "B" F $Y, en ese orden, con total $Z / se muestra solo … → `items` en orden y `total`; no aparece "N"; no hay pendientes y el total es $0 → `items: []` y `total: 0`
- [ ] T100 [US4] Correr los escenarios `@004-US4` y confirmar que los 3 fallan por falta de funcionalidad (404 de ruta inexistente en `GET /recurrings/pending`, también en E3, porque el `Cuando` exige `200`), sobre `specs/004-recurrentes-csv/features/004-US4-pendientes.feature`. Sin guardas

**🛑 Parada 1 (US4)**: `.feature`, escenarios de spec.md y salida en rojo. Sin guardas. Esperar "sigue". Commit `test(004-US4): escenarios en rojo`.

### Unit tests (TDD) for User Story 4

- [ ] T101 [US4] Test en rojo de `pendingForCycle` en `apps/api/src/domain/recurring.spec.ts` (datos de `@004-US4-E1` → dos ítems en orden y total 459990; con "Arriendo Demo" procesado y hoy 10-12-2026 → solo "Streaming Demo"; pausados e ingresos no cuentan; hoy ≥ próximo abono estimado → lista vacía y total 0; la fecha de término corta la serie; un quincenal con dos fechas antes del abono trae las dos; a igual fecha, por nombre con `localeCompare(…, 'es-CL')`), según research R13 y spec FR-020

### Implementation for User Story 4

- [ ] T102 [US4] Implementar `pendingForCycle` en `apps/api/src/domain/recurring.ts` hasta pasar su test, según data-model.md `recurrings.type`, `recurrings.status`, `recurrings.amount` y `recurrings.endDate`
- [ ] T103 [US4] Agregar en `apps/api/src/recurrings/recurrings.service.ts` y `apps/api/src/recurrings/recurrings.controller.ts` `GET /recurrings/pending` según `contracts/openapi.yaml` (`PendingRecurrings`), declarado antes de las rutas con `{id}`: con el ciclo abierto y su `expectedNextDate` y hoy del `Clock`, `pendingForCycle`; sin ciclo abierto → `404 NO_OPEN_CYCLE` con "Abre el ciclo registrando tu sueldo"; no toca el dashboard ni su cache (FR-020); sacar `listPendingRecurrings` de `apps/api/test/contract/pending-operations.ts`
- [ ] T104 [P] [US4] Extender `apps/api/test/contract/recurrings.contract.spec.ts`: `listPendingRecurrings` 200 (con ítems y vacío) y 404 `NO_OPEN_CYCLE` validan contra el contrato combinado
- [ ] T105 [US4] Test en rojo de `apps/web/src/features/recurrings/PendingList.test.tsx` (nombre, fecha con `formatDate` y monto con `formatClp` en el orden que llegan; total; sin ítems, total $0; sin ciclo abierto, el `message` del 404) y luego implementar `apps/web/src/features/recurrings/PendingList.tsx` y montarla en `apps/web/src/features/recurrings/RecurringsScreen.tsx` con `listPendingRecurrings`, solo con tokens, según spec FR-020 y research R14
- [ ] T106 [US4] Correr `pnpm contract:types`, los escenarios `@004-US4` (3 en verde), `pnpm test`, `pnpm test:coverage`, `pnpm lint` y `pnpm typecheck` (scripts de `package.json` en la raíz)

**🛑 Parada 2 (US4)**: escenarios `@004-US4` en verde, suite completa en verde (US1 a US3 y `@001-*` a `@003-*` incluidos), cobertura, contrato, lint, typecheck y prueba a mano (Independent Test de US4). Esperar "sigue". Commit `feat(004-US4): pendientes del ciclo`.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: cierre de la 004 completa.

- [ ] T107 Verificar que `apps/api/test/contract/pending-operations.ts` quedó vacío, borrarlo y dejar `apps/api/test/contract/operations.contract.spec.ts` exigiendo igualdad exacta entre el documento de Nest y el contrato combinado 001 + 002 + 003 + 004
- [ ] T108 [P] Correr los chequeos de quickstart.md §4: `bullmq` solo en `apps/api/src/recurrings/`; `ioredis` solo en `apps/api/src/dashboard/summary-cache.ts` y `apps/api/src/recurrings/`; el índice único `recurringId: 1, date: 1` en `apps/api/src/db/schemas/`; sin colores, tipografías, espaciados ni radios escritos a mano en `apps/web/src/features/recurrings` y `apps/web/src/features/imports`; ningún ciclo nombrado por su mes; sin "Disponible Real", mapeo de columnas ni categorización automática (research R14)
- [ ] T109 [P] Verificar el registro diario con Redis en `docker-compose.yml` según quickstart.md §2: crear un recurrente que empieza hoy lo registra al instante; aparece el scheduler `daily-recurrings` en `bull:recurrings:*`; reiniciar la API no duplica el gasto de hoy; con Redis detenido la API arranca con un `warn` y el registro corre al arrancar. Comprobar también que `docker compose --profile app up --build` arranca y muestra la pantalla Recurrentes
- [ ] T110 [P] Actualizar `README.md` (pantalla Recurrentes; importar CSV con el formato `fecha;detalle;monto`; la cola del registro diario es opcional por `REDIS_URL`; enlace a `specs/004-recurrentes-csv/quickstart.md`) y `CHANGELOG.md`
- [ ] T111 Correr la validación completa de `specs/004-recurrentes-csv/quickstart.md`: 27 escenarios `@004-*`, 21 `@003-*`, 23 `@002-*` y 53 `@001-*` en verde, contrato combinado, cobertura ≥ 90 % en el dominio y en `shared/src/money`, lint, typecheck, y SC-001, SC-002, SC-004 y SC-005 dentro de su meta en §5

**Checkpoint final**: 004 cerrada. Parada humana: con la 004 se completa el mapa de specs de la constitución.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: depende de la 003 cerrada.
- **Foundational (Phase 2)**: depende del Setup y bloquea todas las historias. T005 → T006 (el DTO devuelve el campo que agrega el schema); T007 → T008 (el módulo usa el factory del scheduler); T006 → T008 (el módulo importa `TransactionsModule`); T008 → T009 (mismo `world.ts` y `hooks.ts`). T004 y T010 no dependen de las demás.
- **Historias (Phase 3–6)**: en orden de prioridad, una a la vez (constitución: un slice a la vez). Cada una empieza con el "sigue" de la Parada 2 anterior.
- **Polish (Phase 7)**: después de US4.

### User Story Dependencies

- **US1 (P1)**: solo Foundational. Entrega los recurrentes, el runner real con sus tres disparadores, la idempotencia y la pantalla Recurrentes.
- **US2 (P2)**: usa US1 (crear y registrar). Agrega pausas, término, edición, borrado e integridad.
- **US3 (P3)**: solo Foundational (`createInSession` y `origin`); no depende de los recurrentes. Va después de US2 por prioridad.
- **US4 (P4)**: usa US1 (crear y registrar) y US2 (`@004-US4-E3` pausa un recurrente).

### Within Each User Story

- `.feature` y steps → rojo → 🛑 Parada 1 → tests unitarios y de integración en rojo → dominio → schemas → runner y servicio → controlador e invalidaciones → contrato → web → verde → 🛑 Parada 2.
- Ningún escenario ni test se edita, salta ni borra para que pase.

### Parallel Opportunities

- Setup: `bullmq` (T002) y la cobertura (T003).
- Foundational: el contrato (T004) y la navegación (T010) en paralelo con la migración, el scheduler y el contexto (T005–T009).
- Dentro de un slice: los escenarios comparten archivo (secuenciales) y los tests de `recurring.spec.ts` e `import-csv.spec.ts` también; en paralelo van los tests de archivos distintos (shared, integración, contrato) y los componentes web independientes.
- Entre slices: no; la constitución pide uno a la vez.

---

## Parallel Example: User Story 1

```bash
# Tests en rojo (archivos distintos):
Task: "Test en rojo de addMonthsClamped en apps/api/src/domain/dates.spec.ts"
Task: "Test de integración de idempotencia en apps/api/test/integration/recurring-idempotency.spec.ts"
Task: "Filas de US1 en apps/api/test/integration/dashboard-cache.spec.ts"
Task: "Índice único en apps/api/test/integration/index-check.spec.ts"

# Web (componentes independientes):
Task: "RecurringForm en apps/web/src/features/recurrings/RecurringForm.tsx"
Task: "RecurringList en apps/web/src/features/recurrings/RecurringList.tsx"
Task: "NotRegisteredBanner en apps/web/src/features/recurrings/NotRegisteredBanner.tsx"
Task: "Etiqueta Recurrente en apps/web/src/features/transactions/TransactionList.tsx"
```

## Parallel Example: User Story 3

```bash
# Tests en rojo (archivos distintos):
Task: "Test en rojo de parseCsvAmount en packages/shared/src/money/money.test.ts"
Task: "Test de integración en apps/api/test/integration/import-confirm.spec.ts"
Task: "Test de integración en apps/api/test/integration/import-performance.spec.ts"
Task: "Fila de US3 en apps/api/test/integration/dashboard-cache.spec.ts"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Setup + Foundational.
2. US1 con sus dos paradas.
3. **STOP and VALIDATE**: Independent Test de US1.
4. Con eso los gastos fijos se registran solos, una vez por fecha, y la regla de idempotencia de
   la constitución queda probada (SC-002).

### Incremental Delivery

1. Setup + Foundational → contrato combinado, `origin` con su migración, cola de recurrentes y
   navegación; `@001-*` a `@003-*` en verde.
2. US1 → recurrentes que se registran solos (MVP).
3. US2 → administrarlos.
4. US3 → importar CSV.
5. US4 → pendientes del ciclo.

Cada slice deja la suite completa en verde antes del siguiente.

---

## Notes

- [P] = archivos distintos y sin dependencias pendientes.
- Cada Checkpoint 🛑 es una parada humana, no una verificación interna del agente.
- Commits: `test(004-USn): …` con los escenarios en rojo aprobados y `feat(004-USn): …` con el slice en verde.
- Un bug se corrige escribiendo primero el escenario o test que lo reproduce.
- Datos ficticios en todo (constitución IV).
- La 004 toca código de la 001 a la 003 solo de forma aditiva: `createInSession` extraído, `origin` con su migración, `nextExpectedDate` sobre `addMonthsClamped`, el conteo de recurrentes al borrar categorías y cuentas, llamadas a `invalidate`, el contexto `004`, el `After` con `@004`, una entrada más en la navegación y la etiqueta de origen en `TransactionList`.
