---

description: "Tareas de la spec 003: Dashboard del ciclo"
---

# Tasks: Dashboard del ciclo

**Input**: Design documents from `specs/003-dashboard/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/openapi.yaml, quickstart.md. La 002 cerrada (su T095 hecho).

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
  `specs/003-dashboard/features/`
- La 003 se construye sobre el código de la 001 y la 002. "Suite completa" incluye los 53
  escenarios `@001-*` y los 23 `@002-*`, que tienen que seguir en verde en cada parada.

## Reglas del doble ciclo (valen en cada slice)

1. Escribir los escenarios del slice en su `.feature` (`# language: es`, tag de feature
   `@003-USn`, tag de escenario `@003-USn-En`, mismos datos que spec.md) y sus steps. Reutilizar
   los steps de la 001 (cuentas, categorías, sueldo, gastos, ingresos, transferencias, cambio de
   grupo, cierre, reapertura, "hoy es") y de la 002 (porcentajes).
2. Correrlos: MUST fallar por falta de funcionalidad, no por compilación ni configuración. Un
   escenario de guarda (constitución 1.0.2) puede pasar: se lista aparte en la Parada 1 con su
   motivo y el slice en que nació ese comportamiento. Guarda esperada: `@003-US4-E4` (research
   R10).
3. Sin `Antecedentes`: los escenarios que lo usan abren con el step explícito
   `Dado el contexto común`, como en spec.md. Desde el Setup ese step aplica el contexto de la
   spec del escenario, leída de su tag (research R10).
4. Los steps verifican: un `Dado` comprueba el estado que describe y un `Cuando` confirma que la
   acción tuvo éxito (constitución 1.0.2).
5. 🛑 **Parada 1**: mostrar cada `.feature`, el escenario de spec.md que cubre y la salida en
   rojo. Con el "sigue": commit `test(003-USn): …`.
6. TDD: test unitario en rojo → mínimo código → refactor, por cada función pura. Registrar en el
   reporte que cada test falló antes de existir su código.
7. API y web del slice; los escenarios pasan sin editar, saltar ni borrar ninguno. Los escenarios
   corren con `MemorySummaryCache`: una invalidación olvidada los hace fallar.
8. 🛑 **Parada 2**: escenarios del slice en verde, suite completa en verde (`@001-*` y `@002-*`
   incluidos), cobertura, lint, typecheck, contrato y cómo probarlo a mano (Independent Test).
   Con el "sigue": commit `feat(003-USn): …`.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: confirmar la base de la 002, sumar la única dependencia nueva y preparar la
cobertura. Sin comportamiento de producto.

- [ ] T001 Verificar la base: rama `003-dashboard` al día con la 002 cerrada; `pnpm test`, `pnpm lint` y `pnpm typecheck` en verde con los 53 escenarios `@001-*` y los 23 `@002-*` (scripts de `package.json` en la raíz)
- [ ] T002 [P] Agregar `ioredis` a `apps/api/package.json` con `pnpm --filter api add ioredis`, con la justificación de research R12 (cliente de la cache que fija la constitución; el mismo que usará BullMQ en la 004)
- [ ] T003 [P] Agregar `src/dashboard` al umbral de cobertura del 90 % en `packages/shared/vitest.config.ts` (el de `apps/api/jest.config.ts` ya cubre `src/domain`, donde viven `dashboard.ts` y `dates.ts`)

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: contrato combinado con la 003, puerto de la cache con sus adaptadores, contexto común
por spec y entrada Dashboard en la navegación.

**⚠️ CRITICAL**: ninguna historia empieza antes de terminar esta fase.

- [ ] T004 Volver a crear `apps/api/test/contract/pending-operations.ts` con `getOpenCycleDashboard` y `getCycleDashboard`, y cambiar `apps/api/test/contract/operations.contract.spec.ts` para exigir igualdad entre el documento de Nest y el contrato combinado 001 + 002 + 003 menos las operaciones pendientes (la 002 lo dejó en igualdad exacta); cada slice saca de la lista las que implementa. Correr `pnpm contract:types` para generar los tipos del contrato combinado
- [ ] T005 Test en rojo en `apps/api/src/dashboard/summary-cache.spec.ts` y luego implementar `apps/api/src/dashboard/summary-cache.ts`, según research R7: puerto `SummaryCache` (`get`, `set`, `invalidate(...cycleIds)`) con su token de inyección; `NoopSummaryCache` (`get` → `null`; `set` e `invalidate` no hacen nada); `RedisSummaryCache` probado con un cliente falso (`get` lee y parsea `summary:{cycleId}`; `set` guarda el JSON sin TTL, con `SUMMARY_VERSION` junto al resumen; `get` trata un valor de otra versión como ausente; `invalidate` borra todas las claves con un solo `del` y no llama al cliente sin ids; si el cliente falla en `get`, `set` o `invalidate`, registra un `warn`, `get` devuelve `null` y nunca lanza); y `createSummaryCache(redisUrl?)`, que devuelve `NoopSummaryCache` sin URL y `RedisSummaryCache` con `enableOfflineQueue: false`, `maxRetriesPerRequest: 1` y `commandTimeout: 200` con URL
- [ ] T006 Implementar `apps/api/src/dashboard/dashboard.module.ts` (provee `SummaryCache` con `createSummaryCache(REDIS_URL)`, cierra el cliente de Redis al apagar la app y exporta `SummaryCache`; desde US1 también tiene el servicio y el controlador del dashboard. Para evitar ciclos, solo importa `MongooseModule.forFeature` con los modelos de `apps/api/src/db/` y el módulo del `Clock` de `apps/api/src/clock/`, nunca los módulos de transacciones, ciclos, categorías ni presupuesto, que lo importan a él) y registrarlo en `apps/api/src/app.module.ts`; dejar `REDIS_URL` opcional en `apps/api/src/config/env.ts` (research R12, sin variables nuevas)
- [ ] T007 [P] Crear `apps/api/test/acceptance/support/memory-summary-cache.ts` (`MemorySummaryCache` sobre un `Map`, con `keys()` para que los tests vean qué está cacheado); en `apps/api/test/acceptance/support/world.ts`, reemplazar el token `SummaryCache` por una `MemorySummaryCache`, y vaciarla en el `Before` de `apps/api/test/acceptance/support/hooks.ts`
- [ ] T008 Mover `Dado el contexto común` de `apps/api/test/acceptance/steps/budget.steps.ts` a `apps/api/test/acceptance/support/common-context.ts`: un `Before` en `apps/api/test/acceptance/support/hooks.ts` guarda en el `World` la spec del escenario, leída de su tag `@00N-…`, y el step aplica el contexto de esa spec desde una tabla (por ahora solo `002`, con el mismo contenido y las mismas verificaciones de antes; una spec sin contexto falla con un mensaje claro). El `After` de la 002 pasa a cubrir `@002 or @003`. Verificar que los 23 escenarios `@002-*` siguen en verde sin tocar sus `.feature`, según research R10
- [ ] T009 [P] Test en rojo de `apps/web/src/navigation/useHashScreen.test.ts` (`#/dashboard` → `dashboard`; los casos de la 002 sin cambio, incluido el default en `transactions`, que cambia en US1) y de `apps/web/src/App.test.tsx` (navegación con "Dashboard", "Transacciones" y "Presupuesto", en ese orden; la entrada activa se marca), y luego cambiar `apps/web/src/navigation/useHashScreen.ts` y `apps/web/src/App.tsx` con `apps/web/src/features/dashboard/DashboardScreen.tsx` como pantalla vacía con su título, solo con tokens de DESIGN.md, según research R8
- [ ] T010 Correr `pnpm contract:types`, `pnpm test`, `pnpm lint` y `pnpm typecheck` (scripts de `package.json` en la raíz): los 53 escenarios `@001-*`, los 23 `@002-*` y los tests de contrato siguen en verde con el contrato combinado

**Checkpoint**: base de la 003 lista; suite completa en verde. Commit `chore(003): cache del dashboard, contexto común por spec y navegación`.

---

## Phase 3: User Story 1 - Ver el resumen del ciclo y el % ejecutado por grupo (Priority: P1) 🎯 MVP

**Goal**: abrir el dashboard y ver el ciclo en curso con su rango, el sueldo, Otros ingresos,
Gastado y Ahorrado con su % del sueldo y, por grupo, tope, gastado y % ejecutado, con los avisos
de la 002. La app abre en el dashboard.

**Independent Test**: con un ciclo abierto y gastos en los tres grupos, abrir el dashboard y ver
que el gastado, lo ahorrado y el % ejecutado de cada grupo cuadran con los gastos y los topes.

### Acceptance (BDD) for User Story 1 — escribir primero, deben fallar

- [ ] T011 [US1] Crear `specs/003-dashboard/features/003-US1-resumen.feature` con `# language: es`, `@003-US1`, la `Característica` de US1 y sin `Antecedentes` (`Dado el contexto común` en todos salvo `@003-US1-E4`)
- [ ] T012 [US1] Escenario `@003-US1-E1` (gastos $150.000 / $90.000 / $300.000 → ciclo `28-11-2026 → 28-12-2026 (estimado)`, sueldo $1.500.000, "Gastado $240.000 (16 % del sueldo)", "Ahorrado $300.000 (20 % del sueldo)", necesidades 20 %, deseos 20 %, ahorro 100 %) en `specs/003-dashboard/features/003-US1-resumen.feature`
- [ ] T013 [US1] Escenario `@003-US1-E2` ($45.990 en "Supermercado" y $449.999 en "Delivery" → 6 % y 99 %) en `specs/003-dashboard/features/003-US1-resumen.feature`
- [ ] T014 [US1] Escenario `@003-US1-E3` ($495.000 en "Delivery" → deseos 110 % con estilo de advertencia y "Te pasaste del tope de Deseos por $45.000") en `specs/003-dashboard/features/003-US1-resumen.feature`
- [ ] T015 [US1] Escenario `@003-US1-E4` (sin ciclo abierto: "Abre el ciclo registrando tu sueldo" y ningún monto) en `specs/003-dashboard/features/003-US1-resumen.feature`
- [ ] T016 [US1] Escenario `@003-US1-E5` (gasto de $150.000 con "Tarjeta Crédito Demo" y transferencia de $150.000 → gastado $150.000, necesidades 20 %) en `specs/003-dashboard/features/003-US1-resumen.feature`
- [ ] T017 [US1] Escenario `@003-US1-E6` (ya vi el dashboard con necesidades en 20 %; cambio el gasto a $120.000 → gastado $120.000, necesidades 16 %) en `specs/003-dashboard/features/003-US1-resumen.feature`
- [ ] T018 [US1] Escenario `@003-US1-E7` (porcentajes 80/20/0 y $10.000 en "Fondo de emergencia" → ahorro gastado $10.000 y "Sin tope") en `specs/003-dashboard/features/003-US1-resumen.feature`
- [ ] T019 [US1] Escenario `@003-US1-E8` (ingreso de $35.000 "Reembolso seguro Demo" → "Otros ingresos $35.000", gastado $0, topes sin cambio) en `specs/003-dashboard/features/003-US1-resumen.feature`
- [ ] T020 [US1] Agregar el contexto `003` a la tabla de `apps/api/test/acceptance/support/common-context.ts` (ciclo abierto desde 28-11-2026, sueldo $1.500.000 en "Cuenta Vista Demo", porcentajes por defecto, "Supermercado" y "Transporte" en necesidades, "Delivery" y "Streaming" en deseos, "Fondo de emergencia" en ahorro, hoy 05-12-2026; el step verifica los topes $750.000 / $450.000 / $300.000 con `GET /cycles/open/budget`), con la variante `el contexto común con porcentajes …`, que además usa `PUT /budget-settings`; y crear `apps/api/test/acceptance/steps/dashboard.steps.ts` con la traducción de research R10: veo el dashboard / vuelvo a ver el dashboard → `GET /cycles/open/dashboard`; ya vi el dashboard con {grupo} en N % (hace el `GET` y lo afirma; con eso llena la cache); se muestra el ciclo con su rango y sueldo, con `parseCycleRange`; "Gastado …" y "Ahorrado …" sobre `spent` y `saved`; {grupo} N % ejecutado ($X de $Y) sobre `executedPercent`, `spent` y `cap`; con estilo de advertencia → hay un `over-cap` de ese grupo en `alerts`; el aviso … sobre `alerts`; "Sin tope" → `executedPercent: null`; "Otros ingresos …" sobre `otherIncome`; el gastado sigue en $0 y los topes no cambian, comparando con los topes del contexto; se muestra el mensaje … sobre el `message` del 404, sin montos en el cuerpo
- [ ] T021 [US1] Cambiar en `apps/web/src/navigation/useHashScreen.test.ts` el caso del default: sin hash o con un hash desconocido → `dashboard` (FR-015, Clarificación Q6). Queda en rojo. No es ajustar un test para que pase: el comportamiento cambia por la spec, y se dice así en la Parada 1 (research R8)
- [ ] T022 [US1] Correr `pnpm --filter api test:acceptance -- --tags @003-US1` y confirmar que los 8 escenarios fallan por falta de funcionalidad (404 de ruta inexistente; en `@003-US1-E4`, el mensaje no es el de `NO_OPEN_CYCLE`), no por compilación, sobre `specs/003-dashboard/features/003-US1-resumen.feature`; y que el test de T021 falla

**🛑 Parada 1 (US1)**: mostrar el `.feature`, el escenario de spec.md que cubre cada uno, la salida en rojo y el test de navegación cambiado por FR-015. Sin guardas en este slice. Esperar "sigue". Commit `test(003-US1): escenarios en rojo`.

### Unit tests (TDD) for User Story 1 — rojo antes de cada implementación

- [ ] T023 [US1] Test en rojo de `percentOf` en `apps/api/src/domain/dashboard.spec.ts` ($45.990 de $750.000 → 6; $449.999 de $450.000 → 99; $495.000 de $450.000 → 110; $300.000 de $300.000 → 100; 0 de un tope → 0; tope 0 → `null`), según research R2 y spec FR-003 y FR-004
- [ ] T024 [US1] Test en rojo de `salaryShares` y `sumOtherIncome` en `apps/api/src/domain/dashboard.spec.ts` (`spent` = necesidades + deseos y `saved` = ahorro, con su % del sueldo: $240.000 → 16 y $300.000 → 20; `sumOtherIncome` suma solo `income`: sueldo, gastos y transferencias no cuentan; sin ingresos, 0), según research R3 y spec FR-002 y FR-006
- [ ] T025 [US1] Test en rojo de `computeCycleSummary` en `apps/api/src/domain/dashboard.spec.ts` (arma el resumen con `computeCaps`, `sumSpentByGroup` y `budgetAlerts` de la 002: grupos en orden needs, wants, savings; `executedPercent` con `percentOf`; `null` con tope $0; `alerts` iguales a las de `budgetAlerts`, "Te pasaste del tope de Deseos por $45.000" con $495.000; la transferencia y el ingreso no suman; `categories: []` en este slice), según research R1
- [ ] T026 [P] [US1] Test en rojo de `formatPercent` en `packages/shared/src/dashboard/dashboard.test.ts` (16 → "16 %"; 110 → "110 %"; `null` → "Sin tope"), según spec FR-004 y FR-014
- [ ] T027 [P] [US1] Test de integración en rojo en `apps/api/test/integration/dashboard-cache.spec.ts` contra `MongoMemoryReplSet` con `MemorySummaryCache`, una fila por operación de US1 en la tabla de invalidación de data-model.md (alta, edición y borrado de gasto, ingreso y transferencia; registrar sueldo con ciclo abierto, que invalida el que cierra y el que abre; editar el sueldo; `PUT /budget-settings`). Cada fila llena la cache con `GET /cycles/open/dashboard`, comprueba que existe `summary:{cycleId}`, escribe, vuelve a leer y afirma el dato nuevo

### Implementation for User Story 1

- [ ] T028 [US1] Implementar `percentOf`, `salaryShares`, `sumOtherIncome` y `computeCycleSummary` en `apps/api/src/domain/dashboard.ts`, sin Nest, Mongoose ni I/O, hasta pasar sus tests, según data-model.md `CycleSummary.cycle`, `CycleSummary.salary`, `CycleSummary.otherIncome`, `CycleSummary.spent`, `CycleSummary.saved`, `CycleSummary.groups`, `CycleSummary.alerts`, `SalaryShare.amount`, `SalaryShare.percentOfSalary`, `GroupExecution.group`, `GroupExecution.cap`, `GroupExecution.spent` y `GroupExecution.executedPercent`
- [ ] T029 [P] [US1] Implementar `formatPercent` en `packages/shared/src/dashboard/index.ts`, exportado desde `packages/shared/src/index.ts`, hasta pasar su test
- [ ] T030 [US1] Implementar `apps/api/src/dashboard/dashboard.service.ts` con `getOpen()`: sin ciclo `open` → `NO_OPEN_CYCLE` con "Abre el ciclo registrando tu sueldo"; si no, `SummaryCache.get(cycleId)` y, si no está, lee el ciclo, su sueldo y sus transacciones (índice `{ cycleId, date }`), arma el resumen con `computeCycleSummary` y lo guarda con `SummaryCache.set`; responde el `Dashboard` con data-model.md `Dashboard.progress` en `null` y `GroupExecution.categories` en `[]` en este slice (US2 y US4 los llenan), según research R6 y R7
- [ ] T031 [US1] Implementar `apps/api/src/dashboard/dashboard.controller.ts` (`GET /cycles/open/dashboard`) y los DTOs en `apps/api/src/dashboard/dto/` según `contracts/openapi.yaml` (`Dashboard`, `SalaryShare`, `GroupExecution`, `CategoryExecution`, `ExecutedPercent`, `CycleProgress`); sacar `getOpenCycleDashboard` de `apps/api/test/contract/pending-operations.ts`
- [ ] T032 [US1] Invalidar después de que la escritura confirma, fuera de la transacción de Mongo, con `SummaryCache.invalidate` (importar `DashboardModule` en cada módulo): en `apps/api/src/transactions/transactions.service.ts` al crear, editar y borrar (el `cycleId` de la transacción); en `apps/api/src/cycles/cycles.service.ts` al registrar el sueldo (el ciclo que cierra y el que abre) y al editarlo (su ciclo); en `apps/api/src/budget/budget-settings.service.ts` en `update` (el ciclo abierto, si existe); hasta pasar las filas de US1 de `apps/api/test/integration/dashboard-cache.spec.ts`, según la tabla de invalidación de data-model.md
- [ ] T033 [P] [US1] Test de contrato en `apps/api/test/contract/dashboard.contract.spec.ts`: `getOpenCycleDashboard` 200 (con `alerts` y con un `executedPercent` en `null`) y 404 `NO_OPEN_CYCLE` validan contra el contrato combinado
- [ ] T034 [P] [US1] Test en rojo de `apps/web/src/features/dashboard/CycleSummaryCard.test.tsx` (rango con `CycleRange`; sueldo y montos con `formatClp`; "Otros ingresos" solo si es mayor que 0; "Gastado $240.000 (16 % del sueldo)" y "Ahorrado $300.000 (20 % del sueldo)" con `formatPercent`) y luego implementar `apps/web/src/features/dashboard/CycleSummaryCard.tsx`, según spec FR-001, FR-002 y FR-006
- [ ] T035 [P] [US1] Test en rojo de `apps/web/src/features/dashboard/GroupExecutionCard.test.tsx` (título con `groupLabel`; tope y gastado con `formatClp` y cifras tabulares; % con `formatPercent` o "Sin tope"; barra con ancho de dato `min(%, 100)` y color del token `group-*` del grupo; con `overCap` usa los tokens `warning` y `warning-container`, nunca `error`) y luego implementar `apps/web/src/features/dashboard/GroupExecutionCard.tsx`, según DESIGN.md › Components §2 y §3 y research R8 y R9
- [ ] T036 [US1] Test en rojo de `apps/web/src/features/dashboard/DashboardScreen.test.tsx` (con ciclo abierto: `CycleSummaryCard`, tres `GroupExecutionCard` y los `alerts` con `AlertBanner` en el orden que llegan; un grupo va con `overCap` solo si `alerts` trae un `over-cap` de ese grupo, así ahorro nunca va en ámbar: con un `savings-over-cap` (`tone: positive`) la tarjeta de ahorro va sin `overCap` y el aviso en verde; con un `needs-over-half`, la señal se muestra al final de los avisos; sin ciclo: el `message` del 404) y luego implementar `apps/web/src/features/dashboard/DashboardScreen.tsx` con `getOpenCycleDashboard` desde `apps/web/src/api/client.ts`, según spec FR-005 y FR-011
- [ ] T037 [US1] Cambiar el default de `apps/web/src/navigation/useHashScreen.ts` a `dashboard` hasta pasar el test de T021 (FR-015)
- [ ] T038 [US1] Correr `pnpm contract:types`, `pnpm --filter api test:acceptance -- --tags @003-US1` (8 en verde), `pnpm test` (`@001-*` y `@002-*` incluidos), `pnpm test:coverage`, `pnpm lint` y `pnpm typecheck` (scripts de `package.json` en la raíz); con `pnpm dev`, cronometrar a mano SC-004 (desde abrir la app hasta leer el % de Deseos; meta < 5 s) y anotar el tiempo en `specs/003-dashboard/quickstart.md` §5

**🛑 Parada 2 (US1)**: escenarios `@003-US1` en verde, suite completa en verde, cobertura del dominio, contrato, lint, typecheck, SC-004 y la prueba a mano de quickstart.md §3 (US1). Esperar "sigue". Commit `feat(003-US1): resumen del ciclo y % ejecutado por grupo`.

---

## Phase 4: User Story 2 - Ver el gastado y el % ejecutado por categoría (Priority: P2)

**Goal**: dentro de cada grupo, ver las categorías con gastos, cada una con su gastado y su %
sobre el tope del grupo, de mayor a menor gastado.

**Independent Test**: con varios gastos en categorías de un mismo grupo, ver que cada categoría
muestra su gastado y su %, ordenadas de mayor a menor gastado.

### Acceptance (BDD) for User Story 2 — escribir primero, deben fallar

- [ ] T039 [US2] Crear `specs/003-dashboard/features/003-US2-categorias.feature` con `# language: es`, `@003-US2`, la `Característica` de US2 y sin `Antecedentes` (cada escenario abre con `Dado el contexto común`)
- [ ] T040 [US2] Escenario `@003-US2-E1` ("Supermercado" $210.000 (28 %) y "Transporte" $40.000 (5 %), en ese orden; necesidades $250.000 (33 %)) en `specs/003-dashboard/features/003-US2-categorias.feature`
- [ ] T041 [US2] Escenario `@003-US2-E2` (solo "Delivery" $30.000; no aparece "Streaming") en `specs/003-dashboard/features/003-US2-categorias.feature`
- [ ] T042 [US2] Escenario `@003-US2-E3` ($20.000 en "Delivery" y en "Streaming" → "Delivery" antes) en `specs/003-dashboard/features/003-US2-categorias.feature`
- [ ] T043 [US2] Escenario `@003-US2-E4` (mover "Delivery" a necesidades → aparece en necesidades con $20.000; deseos 0 %) en `specs/003-dashboard/features/003-US2-categorias.feature`
- [ ] T044 [US2] Escenario `@003-US2-E5` ("Delivery" $480.000 sin aviso propio; único aviso "Te pasaste del tope de Deseos por $30.000") en `specs/003-dashboard/features/003-US2-categorias.feature`
- [ ] T045 [US2] Extender `apps/api/test/acceptance/steps/dashboard.steps.ts` (veo el detalle de {grupo} → `GET /cycles/open/dashboard` y toma ese grupo; se muestran X $a (n %) y Y $b (m %), en ese orden, sobre `categories`; y {grupo} $X (N %), sobre el grupo; se muestra solo X $Y; no aparece X; X aparece antes que Y; X aparece en el detalle de {grupo} con $Y; X muestra $Y sin aviso propio: el único aviso es …, que afirma que `alerts` trae solo ese aviso); el cambio de grupo usa el step de la 001
- [ ] T046 [US2] Correr los escenarios `@003-US2` y confirmar que los 5 fallan por falta de funcionalidad (`categories` llega vacío), sobre `specs/003-dashboard/features/003-US2-categorias.feature`

**🛑 Parada 1 (US2)**: `.feature`, escenarios de spec.md y salida en rojo. Sin guardas. Esperar "sigue". Commit `test(003-US2): escenarios en rojo`.

### Unit tests (TDD) for User Story 2

- [ ] T047 [US2] Test en rojo de `sumSpentByCategory` en `apps/api/src/domain/dashboard.spec.ts` (agrupa los `expense` por `(group, categoryId)` con el `group` guardado en el gasto, no el actual de la categoría; una categoría con gastos en dos grupos da dos filas; sueldo, ingresos y transferencias no cuentan), según research R4 y spec FR-007 y FR-008
- [ ] T048 [US2] Test en rojo de `buildGroupExecution` en `apps/api/src/domain/dashboard.spec.ts` (ordena por `spent` descendente y, a igual gasto, por nombre con `localeCompare(…, 'es-CL')`; % de cada categoría sobre el tope del grupo: $210.000 → 28 y $40.000 → 5; con tope $0, `percent: null`; toma el nombre del mapa de nombres; sin filas, `categories: []`), según research R4 y spec FR-007 y FR-009
- [ ] T049 [P] [US2] Agregar en rojo a `apps/api/test/integration/dashboard-cache.spec.ts` las filas de US2: cambiar el grupo de una categoría invalida el ciclo abierto; renombrar una categoría no invalida nada y el dashboard ya muestra el nombre nuevo (data-model.md, tabla de invalidación)
- [ ] T050 [P] [US2] Test de integración en rojo en `apps/api/test/integration/dashboard-performance.spec.ts` contra `MongoMemoryReplSet`: un ciclo con 300 gastos en 5 categorías y `NoopSummaryCache`; `GET /cycles/open/dashboard` con supertest responde en < 1 s (SC-005, research R11)

### Implementation for User Story 2

- [ ] T051 [US2] Implementar `sumSpentByCategory` y `buildGroupExecution` en `apps/api/src/domain/dashboard.ts` hasta pasar sus tests, y usar `sumSpentByCategory` en `computeCycleSummary` para guardar en la cache las filas sin nombre; subir `SUMMARY_VERSION` en `apps/api/src/dashboard/summary-cache.ts`, porque cambia la forma de lo cacheado (research R7), según data-model.md `GroupExecution.categories`, `CategoryExecution.categoryId`, `CategoryExecution.spent` y `CategoryExecution.percent`
- [ ] T052 [US2] Extender `apps/api/src/dashboard/dashboard.service.ts`: en cada lectura, resolver los nombres actuales con una sola consulta a `categories` por los ids presentes y armar cada grupo con `buildGroupExecution`, según data-model.md `CategoryExecution.name` (no se cachea); y en `apps/api/src/categories/categories.service.ts`, invalidar el ciclo abierto después de que el cambio de grupo confirma; hasta pasar las filas de US2 de `apps/api/test/integration/dashboard-cache.spec.ts` y `apps/api/test/integration/dashboard-performance.spec.ts`
- [ ] T053 [P] [US2] Extender `apps/api/test/contract/dashboard.contract.spec.ts`: `getOpenCycleDashboard` con categorías en dos grupos y con un `percent` en `null` valida contra el contrato combinado
- [ ] T054 [P] [US2] Test en rojo de `apps/web/src/features/dashboard/CategoryList.test.tsx` (nombre, gastado con `formatClp` y % con `formatPercent`; con `percent: null`, solo el gastado; en el orden que llegan; sin categorías, "Sin gastos en este grupo"; nunca estilo de advertencia por categoría; pozo hundido con el token de superficie de la 001) y luego implementar `apps/web/src/features/dashboard/CategoryList.tsx`, según spec FR-007 y FR-009 y DESIGN.md › Depth Principles
- [ ] T055 [US2] Test en rojo en `apps/web/src/features/dashboard/GroupExecutionCard.test.tsx` (muestra su `CategoryList` debajo) y luego montarla en `apps/web/src/features/dashboard/GroupExecutionCard.tsx`
- [ ] T056 [US2] Correr `pnpm contract:types`, los escenarios `@003-US2` (5 en verde), `pnpm test`, `pnpm test:coverage`, `pnpm lint` y `pnpm typecheck` (scripts de `package.json` en la raíz); anotar el tiempo de `dashboard-performance.spec.ts` (SC-005; meta < 1 s) en `specs/003-dashboard/quickstart.md` §5

**🛑 Parada 2 (US2)**: escenarios `@003-US2` en verde, suite completa en verde (US1, `@001-*` y `@002-*` incluidos), cobertura, contrato, lint, typecheck, SC-005 y prueba a mano (quickstart.md §3, US2). Esperar "sigue". Commit `feat(003-US2): gastado y % por categoría`.

---

## Phase 5: User Story 3 - Ver el dashboard de ciclos anteriores (Priority: P3)

**Goal**: elegir un ciclo anterior por su rango y ver su dashboard tal como quedó; si se reabre y
se corrige, el dashboard refleja la corrección.

**Independent Test**: con un ciclo cerrado y uno abierto, elegir el cerrado y ver sus números,
distintos de los del abierto.

### Acceptance (BDD) for User Story 3 — escribir primero, deben fallar

- [ ] T057 [US3] Crear `specs/003-dashboard/features/003-US3-ciclos-anteriores.feature` con `# language: es`, `@003-US3`, la `Característica` de US3 y sin `Antecedentes` (ningún escenario usa el contexto común)
- [ ] T058 [US3] Escenario `@003-US3-E1` (ciclo cerrado `28-11-2026 → 27-12-2026` con $165.990, abierto desde 27-12-2026, hoy 05-01-2027 → gastado $165.990, necesidades 22 %) en `specs/003-dashboard/features/003-US3-ciclos-anteriores.feature`
- [ ] T059 [US3] Escenario `@003-US3-E2` (lista en orden: `27-12-2026 → 27-01-2027 (estimado)`, `28-11-2026 → 27-12-2026`, `28-10-2026 → 28-11-2026`; el abierto elegido) en `specs/003-dashboard/features/003-US3-ciclos-anteriores.feature`
- [ ] T060 [US3] Escenario `@003-US3-E3` (reabierto con "Corrección Demo"; gasto de $10.000 del 15-12-2026 → gastado $175.990, necesidades 23 %) en `specs/003-dashboard/features/003-US3-ciclos-anteriores.feature`
- [ ] T061 [US3] Escenario `@003-US3-E4` (cerrado con $20.000 en "Delivery" en deseos; "Delivery" movida después a necesidades → en el cerrado sigue en deseos con $20.000) en `specs/003-dashboard/features/003-US3-ciclos-anteriores.feature`
- [ ] T062 [US3] Extender `apps/api/test/acceptance/steps/dashboard.steps.ts` (elijo ese ciclo en el dashboard / veo su dashboard → busca el id en `GET /cycles` por su rango y llama a `GET /cycles/{id}/dashboard`; veo la lista de ciclos del dashboard → `GET /cycles` y, por cada ciclo listado, `GET /cycles/{id}/dashboard` responde 200: cada ciclo de la lista abre su dashboard (FR-010), y así el `Cuando` confirma que la acción tuvo éxito; aparecen en este orden …, con `formatCycleRange`; el abierto está elegido → el primero de la lista es el `open` y coincide con el `cycle.id` de `GET /cycles/open/dashboard`), según research R10; los `Dado` de ciclos cerrados y reabiertos usan los steps de la 001 y comprueban el estado que describen (en `@003-US3-E4`, que "Delivery" está hoy en necesidades)
- [ ] T063 [US3] Correr los escenarios `@003-US3` y confirmar que los 4 fallan por falta de funcionalidad (404 de ruta inexistente en `GET /cycles/{id}/dashboard`; en `@003-US3-E2`, al abrir el dashboard de los ciclos de la lista). Sin guardas: `@003-US3-E2` afirma un orden y una selección, no que algo no cambia o no aparece (constitución 1.0.2), sobre `specs/003-dashboard/features/003-US3-ciclos-anteriores.feature`

**🛑 Parada 1 (US3)**: `.feature`, escenarios de spec.md y salida en rojo. Sin guardas. Esperar "sigue". Commit `test(003-US3): escenarios en rojo`.

### Tests (TDD) for User Story 3

Sin funciones puras nuevas: el cálculo es el de US1 y US2.

- [ ] T064 [P] [US3] Agregar en rojo a `apps/api/test/integration/dashboard-cache.spec.ts` las filas de US3: reabrir un ciclo, volver a cerrarlo y deshacer el abono (el ciclo afectado y, al deshacer, también el anterior); un gasto en un ciclo reabierto invalida ese ciclo. Cada fila llena la cache con `GET /cycles/{id}/dashboard` (data-model.md, tabla de invalidación)

### Implementation for User Story 3

- [ ] T065 [US3] Agregar `getForCycle(id)` en `apps/api/src/dashboard/dashboard.service.ts` (`NOT_FOUND` si no existe; cualquier estado) y `GET /cycles/{id}/dashboard` en `apps/api/src/dashboard/dashboard.controller.ts`, declarado después de `GET /cycles/open/dashboard` para que `open` no se lea como id; sacar `getCycleDashboard` de `apps/api/test/contract/pending-operations.ts`, según research R6 y spec FR-010
- [ ] T066 [US3] Invalidar en `apps/api/src/cycles/cycles.service.ts` después de que confirman `reopen`, `closeReopened` y `undoSalary` (el ciclo afectado y, al deshacer el abono, también el anterior), hasta pasar las filas de US3 de `apps/api/test/integration/dashboard-cache.spec.ts`
- [ ] T067 [P] [US3] Extender `apps/api/test/contract/dashboard.contract.spec.ts`: `getCycleDashboard` 200 de un ciclo cerrado (con `progress: null`) y de uno reabierto, y 404 `NOT_FOUND`, validan contra el contrato combinado
- [ ] T068 [US3] Confirmar que hay un solo selector de ciclo, `apps/web/src/components/CycleSelector.tsx` (creado en la 001 T138 y movido a `components/` en la 002 T052), y que ningún otro `CycleSelector` existe en `apps/web/src`; el dashboard lo reutiliza sin cambiarlo y sus tests siguen en verde (research R8)
- [ ] T069 [US3] Test en rojo en `apps/web/src/features/dashboard/DashboardScreen.test.tsx` (`CycleSelector` con el abierto elegido por defecto; elegir otro ciclo carga `getCycleDashboard`; sin ciclo abierto, el mensaje y la lista de ciclos cerrados siguen disponibles) y luego extender `apps/web/src/features/dashboard/DashboardScreen.tsx`, según spec FR-010 y FR-011
- [ ] T070 [US3] Correr `pnpm contract:types`, los escenarios `@003-US3` (4 en verde), `pnpm test`, `pnpm test:coverage`, `pnpm lint` y `pnpm typecheck` (scripts de `package.json` en la raíz)

**🛑 Parada 2 (US3)**: escenarios `@003-US3` en verde, suite completa en verde (US1, US2, `@001-*` y `@002-*` incluidos), cobertura, contrato, lint, typecheck y prueba a mano (quickstart.md §3, US3). Esperar "sigue". Commit `feat(003-US3): dashboard de ciclos anteriores`.

---

## Phase 6: User Story 4 - Ver en qué punto del ciclo voy (Priority: P4)

**Goal**: en el ciclo abierto, ver el día del ciclo y los días que faltan para el próximo abono
estimado; si el abono se atrasa, el día sigue contando sin conteos negativos.

**Independent Test**: con un ciclo abierto, ver el día del ciclo y los días que faltan, según
hoy.

### Acceptance (BDD) for User Story 4 — escribir primero, deben fallar

- [ ] T071 [US4] Crear `specs/003-dashboard/features/003-US4-avance.feature` con `# language: es`, `@003-US4`, la `Característica` de US4 y sin `Antecedentes` (`Dado el contexto común` en E1 a E3)
- [ ] T072 [US4] Escenario `@003-US4-E1` ("Día 8 de 30" y "Faltan 23 días para el próximo abono (estimado)") en `specs/003-dashboard/features/003-US4-avance.feature`
- [ ] T073 [US4] Escenario `@003-US4-E2` (hoy 28-12-2026 → "Día 31" sin "de 30" y "El abono estimado es hoy") en `specs/003-dashboard/features/003-US4-avance.feature`
- [ ] T074 [US4] Escenario `@003-US4-E3` (hoy 31-12-2026 → "Día 34" sin "de 30", "El abono estimado era el 28-12-2026" y ningún conteo negativo) en `specs/003-dashboard/features/003-US4-avance.feature`
- [ ] T075 [US4] Escenario `@003-US4-E4` (ciclo cerrado `28-11-2026 → 27-12-2026`, hoy 05-01-2027 → no se muestra el avance) en `specs/003-dashboard/features/003-US4-avance.feature`
- [ ] T076 [US4] Extender `apps/api/test/acceptance/steps/dashboard.steps.ts` (se muestra "Día …" y "…" → `progress.dayLabel` y `progress.nextPaymentLabel`, tal cual; (sin "de 30") → `dayLabel` no contiene "de"; ningún conteo negativo → `progress.day` ≥ 1, `totalDays` y `daysLeft` en `null` o ≥ 1, y `dayLabel` cumple `/^Día \d+( de \d+)?$/` (no se busca "-" en las etiquetas: la fecha "28-12-2026" lo lleva); no se muestra el avance → `progress: null`), según research R10; "y que hoy es …" usa el step de la 001 sobre `FixedClock`
- [ ] T077 [US4] Correr los escenarios `@003-US4` y confirmar que 3 fallan por falta de funcionalidad (`progress` llega en `null`) y que `@003-US4-E4` pasa como guarda (`progress: null` desde US1 y el dashboard de un cerrado desde US3; nació en US3 de la 003; constitución 1.0.2), sobre `specs/003-dashboard/features/003-US4-avance.feature`

**🛑 Parada 1 (US4)**: `.feature`, escenarios de spec.md, salida en rojo y la guarda `@003-US4-E4` listada aparte. Esperar "sigue". Commit `test(003-US4): escenarios en rojo`.

### Unit tests (TDD) for User Story 4

- [ ] T078 [P] [US4] Test en rojo de `daysBetween` en `apps/api/src/domain/dates.spec.ts` (28-11-2026 → 05-12-2026 = 7; 28-11-2026 → 28-12-2026 = 30; 28-12-2026 → 05-01-2027 = 8, cruzando el año; mismo día = 0; días de calendario sobre fechas ISO en UTC, como `addDays`), según research R5
- [ ] T079 [P] [US4] Test en rojo de `cycleProgress` en `apps/api/src/domain/dashboard.spec.ts` con la tabla de estados de research R5 (`in-progress`: "Día 8 de 30", "Faltan 23 días para el próximo abono (estimado)" y, con `daysLeft = 1`, "Falta 1 día…"; `due-today`: "Día 31", "El abono estimado es hoy", `totalDays` y `daysLeft` en `null`; `overdue`: "Día 34", "El abono estimado era el 28-12-2026"; ciclo `closed` o `reopened` → `null`; ningún número negativo), según spec FR-013

### Implementation for User Story 4

- [ ] T080 [US4] Implementar `daysBetween` en `apps/api/src/domain/dates.ts` y `cycleProgress` en `apps/api/src/domain/dashboard.ts` (fecha con `formatDate` de `@finanzas/shared`) hasta pasar sus tests, según data-model.md `CycleProgress.status`, `CycleProgress.day`, `CycleProgress.totalDays`, `CycleProgress.daysLeft`, `CycleProgress.expectedNextDate`, `CycleProgress.dayLabel` y `CycleProgress.nextPaymentLabel`
- [ ] T081 [US4] Extender `apps/api/src/dashboard/dashboard.service.ts` para agregar en cada lectura `cycleProgress(cycle, today)` con "hoy" del `Clock` de la 001, fuera de la cache, según data-model.md `Dashboard.progress` y research R7
- [ ] T082 [P] [US4] Extender `apps/api/test/contract/dashboard.contract.spec.ts`: `getOpenCycleDashboard` con `progress` en `in-progress`, `due-today` y `overdue` valida contra el contrato combinado
- [ ] T083 [P] [US4] Test en rojo de `apps/web/src/features/dashboard/CycleProgressStrip.test.tsx` (muestra `dayLabel` y `nextPaymentLabel` tal cual llegan; en `in-progress`, posición con ancho de dato `day / totalDays`; en `due-today` y `overdue`, la tira completa; no muestra el "% del ciclo consumido") y luego implementar `apps/web/src/features/dashboard/CycleProgressStrip.tsx`, solo con tokens, según DESIGN.md › Components §1 y research R9
- [ ] T084 [US4] Test en rojo en `apps/web/src/features/dashboard/DashboardScreen.test.tsx` (la tira aparece solo si `progress` no es `null`) y luego montar `CycleProgressStrip` en `apps/web/src/features/dashboard/DashboardScreen.tsx`
- [ ] T085 [US4] Correr `pnpm contract:types`, los escenarios `@003-US4` (4 en verde), `pnpm test`, `pnpm test:coverage`, `pnpm lint` y `pnpm typecheck` (scripts de `package.json` en la raíz)

**🛑 Parada 2 (US4)**: escenarios `@003-US4` en verde, suite completa en verde (US1 a US3, `@001-*` y `@002-*` incluidos), cobertura, contrato, lint, typecheck y prueba a mano (quickstart.md §3, US4). Esperar "sigue". Commit `feat(003-US4): avance del ciclo`.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: cierre de la 003 completa.

- [ ] T086 Verificar que `apps/api/test/contract/pending-operations.ts` quedó vacío, borrarlo y dejar `apps/api/test/contract/operations.contract.spec.ts` exigiendo igualdad exacta entre el documento de Nest y el contrato combinado 001 + 002 + 003
- [ ] T087 [P] Correr los chequeos de quickstart.md §4: sin colores, tipografías, espaciados ni radios escritos a mano en `apps/web/src`; `ioredis` solo en `apps/api/src/dashboard/`; ningún aviso de tope con tokens `error`; ningún ciclo nombrado por su mes (el grep de nombres de mes de §4 en `apps/web/src/features/dashboard` sale vacío); sin "% del ciclo consumido" ni "Disponible Real" (research R9)
- [ ] T088 [P] Verificar la cache en Redis con `docker-compose.yml` según quickstart.md §2: con `pnpm dev` aparece y desaparece `summary:<id>`; con Redis detenido el dashboard responde igual y la API registra un `warn`; al volver Redis, la cache se llena sin reiniciar. Comprobar también que `docker compose --profile app up --build` arranca y muestra el dashboard
- [ ] T089 [P] Actualizar `README.md` (el dashboard es la pantalla inicial; la cache de Redis es opcional por `REDIS_URL`; enlace a `specs/003-dashboard/quickstart.md`) y `CHANGELOG.md`
- [ ] T090 Correr la validación completa de `specs/003-dashboard/quickstart.md`: 21 escenarios `@003-*`, 23 `@002-*` y 53 `@001-*` en verde, contrato combinado, cobertura ≥ 90 % en el dominio, lint, typecheck, y SC-004 y SC-005 dentro de su meta en §5

**Checkpoint final**: 003 cerrada. Parada humana antes de la spec 004.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: depende de la 002 cerrada.
- **Foundational (Phase 2)**: depende del Setup y bloquea todas las historias. T005 → T006 (el módulo usa el factory); T007 depende de T005 (el token); T008 depende de T007 (mismo `hooks.ts`).
- **Historias (Phase 3–6)**: en orden de prioridad, una a la vez (constitución: un slice a la vez). Cada una empieza con el "sigue" de la Parada 2 anterior.
- **Polish (Phase 7)**: después de US4.

### User Story Dependencies

- **US1 (P1)**: solo Foundational. Entrega el endpoint del ciclo abierto, la cache con su invalidación por transacciones, sueldo y porcentajes, y la pantalla inicial.
- **US2 (P2)**: usa US1 (resumen y cache). Agrega el desglose y la invalidación por cambio de grupo.
- **US3 (P3)**: usa US1 y US2: `@003-US3-E4` necesita el desglose por categoría. Agrega el endpoint por id y la invalidación por reabrir, cerrar y deshacer abono.
- **US4 (P4)**: usa US1. Su guarda `@003-US4-E4` necesita el endpoint por id de US3.

### Within Each User Story

- `.feature` y steps → rojo → 🛑 Parada 1 → tests unitarios y de integración en rojo → dominio → servicio → controlador e invalidaciones → contrato → web → verde → 🛑 Parada 2.
- Ningún escenario ni test se edita, salta ni borra para que pase. El cambio del default de navegación (T021) viene de FR-015 y se muestra en la Parada 1 de US1.

### Parallel Opportunities

- Setup: `ioredis` (T002) y la cobertura de shared (T003).
- Foundational: la navegación (T009) en paralelo con la cache y el contexto común (T005–T008).
- Dentro de un slice: los escenarios comparten archivo (secuenciales) y los tests de `dashboard.spec.ts` también; en paralelo van los tests de archivos distintos (shared, integración, contrato) y los componentes web independientes.
- Entre slices: no; la constitución pide uno a la vez.

---

## Parallel Example: User Story 1

```bash
# Tests en rojo (archivos distintos):
Task: "Test en rojo de percentOf, salaryShares, sumOtherIncome y computeCycleSummary en apps/api/src/domain/dashboard.spec.ts"
Task: "Test en rojo de formatPercent en packages/shared/src/dashboard/dashboard.test.ts"
Task: "Test de integración de la invalidación en apps/api/test/integration/dashboard-cache.spec.ts"

# Web (componentes independientes):
Task: "CycleSummaryCard en apps/web/src/features/dashboard/CycleSummaryCard.tsx"
Task: "GroupExecutionCard en apps/web/src/features/dashboard/GroupExecutionCard.tsx"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Setup + Foundational.
2. US1 con sus dos paradas.
3. **STOP and VALIDATE**: Independent Test de US1 (quickstart.md §3).
4. Con eso la app ya abre en el dashboard y responde "¿cómo voy este ciclo?" por grupo.

### Incremental Delivery

1. Setup + Foundational → cache, contexto común por spec y navegación, `@001-*` y `@002-*` en verde.
2. US1 → resumen y % por grupo (MVP).
3. US2 → detalle por categoría.
4. US3 → ciclos anteriores.
5. US4 → avance del ciclo.

Cada slice deja la suite completa en verde antes del siguiente.

---

## Notes

- [P] = archivos distintos y sin dependencias pendientes.
- Cada Checkpoint 🛑 es una parada humana, no una verificación interna del agente.
- Commits: `test(003-USn): …` con los escenarios en rojo aprobados y `feat(003-USn): …` con el slice en verde.
- Un bug se corrige escribiendo primero el escenario o test que lo reproduce.
- Datos ficticios en todo (constitución IV).
- La 003 toca código de la 001 y la 002 solo de forma aditiva: llamadas a `invalidate`, el step movido, una entrada más en la navegación y el selector de ciclo de `components/`, reutilizado.
