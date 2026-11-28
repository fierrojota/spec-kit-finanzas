---

description: "Tareas de la spec 002: Presupuesto 50-30-20 del ciclo"
---

# Tasks: Presupuesto 50-30-20 del ciclo

**Input**: Design documents from `specs/002-presupuesto/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/openapi.yaml, quickstart.md. La 001 cerrada (su T177 hecho).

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
  `specs/002-presupuesto/features/`
- La 002 se construye sobre el código de la 001. "Suite completa" incluye los 53 escenarios
  `@001-*`, que tienen que seguir en verde en cada parada.

## Reglas del doble ciclo (valen en cada slice)

1. Escribir los escenarios del slice en su `.feature` (`# language: es`, tag de feature
   `@002-USn`, tag de escenario `@002-USn-En`, mismos datos que spec.md) y sus steps. Reutilizar
   los steps de la 001 (cuentas, categorías, sueldo, gastos, ingresos, transferencias, cierre).
2. Correrlos: MUST fallar por falta de funcionalidad, no por compilación ni configuración. Un
   escenario de guarda (constitución 1.0.2) puede pasar: se lista aparte en la Parada 1 con su
   motivo y el slice en que nació ese comportamiento.
3. Sin `Antecedentes`: cada escenario abre con el step explícito `Dado el contexto común`, como
   en spec.md (research R13).
4. 🛑 **Parada 1**: mostrar cada `.feature`, el escenario de spec.md que cubre y la salida en
   rojo. Con el "sigue": commit `test(002-USn): …`.
5. TDD: test unitario en rojo → mínimo código → refactor, por cada función pura. Registrar en el
   reporte que cada test falló antes de existir su código.
6. API y web del slice; los escenarios pasan sin editar, saltar ni borrar ninguno.
7. 🛑 **Parada 2**: escenarios del slice en verde, suite completa en verde (`@001-*` incluidos),
   cobertura, lint, typecheck, contrato y cómo probarlo a mano (Independent Test). Con el
   "sigue": commit `feat(002-USn): …`.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: confirmar la base de la 001 y preparar la cobertura del módulo nuevo. Sin
comportamiento de producto.

- [ ] T001 Verificar la base: rama `002-presupuesto` al día con la 001 cerrada; `pnpm test`, `pnpm lint` y `pnpm typecheck` en verde con los 53 escenarios `@001-*` (scripts de `package.json` en la raíz)
- [ ] T002 [P] Agregar `src/budget` al umbral de cobertura del 90 % en `packages/shared/vitest.config.ts` (el de `apps/api/jest.config.ts` ya cubre `src/domain`, donde vivirá `budget.ts`)

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: contrato combinado 001 + 002, forma de la respuesta de transacciones, navegación de
la web y la corrección de DESIGN.md.

**⚠️ CRITICAL**: ninguna historia empieza antes de terminar esta fase. Excepción: T003 y T004
solo bloquean la web de US3 (T069) y pueden quedar pendientes hasta ahí.

- [ ] T003 🛑 Confirmar con el usuario el carril para corregir el texto de `DESIGN.md` de research R12 ("Over Budget" pasa de la línea roja a la ámbar de "Cycle Warning"): cambio menor o flujo completo
- [ ] T004 Corregir el texto de `DESIGN.md` según research R12 (sin tokens nuevos), verificar `npx @google/design.md lint DESIGN.md` con 0 errores y 0 avisos; commit propio `docs(design): pasarse del tope es advertencia, no error` (depende de T003)
- [ ] T005 Test en rojo de la combinación de contratos en `apps/api/test/contract/contract-helper.spec.ts` (carga `specs/*/contracts/openapi.yaml` en orden de número; una operación con el mismo método y ruta reemplaza a la anterior; un componente con el mismo nombre reemplaza al anterior; con solo la 001 da el mismo documento que hoy) y luego extender `apps/api/test/contract/contract-helper.ts`, según research R9
- [ ] T006 Crear `apps/api/test/contract/pending-operations.ts` con `getOpenCycleBudget`, `getCycleBudget`, `getBudgetSettings` y `updateBudgetSettings`, y cambiar `apps/api/test/contract/operations.contract.spec.ts` para exigir igualdad entre el documento de Nest y el contrato combinado menos las operaciones pendientes; cada slice saca de la lista las que implementa
- [ ] T007 Test de contrato en rojo en `apps/api/test/contract/transaction-saved.contract.spec.ts` (`createTransaction` y `updateTransaction` de gasto, ingreso y transferencia validan contra `TransactionSaved` del contrato combinado) y luego agregar data-model.md `TransactionSaved.budgetAlerts` (`[]` por ahora) a esas respuestas con el DTO `apps/api/src/transactions/dto/transaction-saved.dto.ts` y `apps/api/src/transactions/transactions.controller.ts`. Es solo la forma: sin presupuesto todavía no hay avisos; US3 la llena (research R8). Es código antes de un escenario de la 002: lo exige el contrato combinado y lo prueba este test de contrato
- [ ] T008 [P] Test en rojo de `apps/web/src/navigation/useHashScreen.test.ts` (`#/presupuesto` → `budget`; sin hash o desconocido → `transactions`; cambiar de pantalla actualiza el hash) y luego implementar `apps/web/src/navigation/useHashScreen.ts`, según research R11
- [ ] T009 Test en rojo de `apps/web/src/App.test.tsx` (navegación con "Transacciones" y "Presupuesto"; la entrada activa se marca) y luego cambiar `apps/web/src/App.tsx` (barra lateral de 260 px en escritorio y pestañas arriba en móvil, según DESIGN.md › Layout & Spacing, solo con tokens) con `apps/web/src/features/budget/BudgetScreen.tsx` como pantalla vacía con su título
- [ ] T010 Correr `pnpm contract:types`, `pnpm test`, `pnpm lint` y `pnpm typecheck` (scripts de `package.json` en la raíz): los 53 escenarios `@001-*` y los tests de contrato de la 001 siguen en verde con el contrato combinado

**Checkpoint**: base de la 002 lista; suite completa en verde. Commit `chore(002): contrato combinado y navegación`.

---

## Phase 3: User Story 1 - Ver el reparto del sueldo del ciclo (Priority: P1) 🎯 MVP

**Goal**: ver cuánto del sueldo del ciclo le toca a cada grupo, con el ahorro apartado primero y
lo disponible para gastar, sobre el rango de fechas del ciclo.

**Independent Test**: con un ciclo abierto, abrir el presupuesto y ver los tres topes, que suman
exactamente el sueldo.

### Acceptance (BDD) for User Story 1 — escribir primero, deben fallar

- [ ] T011 [US1] Crear `specs/002-presupuesto/features/002-US1-reparto.feature` con `# language: es`, `@002-US1`, la `Característica` de US1 y sin `Antecedentes`: los escenarios que lo usan abren con `Dado el contexto común` (research R13)
- [ ] T012 [US1] Escenario `@002-US1-E1` (ciclo `28-11-2026 → 28-12-2026 (estimado)`, topes $750.000 / $450.000 / $300.000) en `specs/002-presupuesto/features/002-US1-reparto.feature`
- [ ] T013 [US1] Escenario `@002-US1-E2` (sueldo $1.454.011 → $727.005 / $436.203 / $290.803) en `specs/002-presupuesto/features/002-US1-reparto.feature`
- [ ] T014 [US1] Escenario `@002-US1-E3` (sueldo editado a $1.480.000 → $740.000 / $444.000 / $296.000) en `specs/002-presupuesto/features/002-US1-reparto.feature`
- [ ] T015 [US1] Escenario `@002-US1-E4` (sin ciclo abierto: "Abre el ciclo registrando tu sueldo" y ningún tope) en `specs/002-presupuesto/features/002-US1-reparto.feature`
- [ ] T016 [US1] Escenario `@002-US1-E5` (al abrir el ciclo: "Ahorro apartado $300.000" y "Disponible para gastar $1.200.000") en `specs/002-presupuesto/features/002-US1-reparto.feature`
- [ ] T017 [US1] Steps de presupuesto en `apps/api/test/acceptance/steps/budget.steps.ts` (`Dado el contexto común`: ciclo abierto desde 28-11-2026, sueldo $1.500.000 en "Cuenta Vista Demo", "Supermercado" y "Fondo de emergencia" con su grupo, "Delivery", hoy 05-12-2026, con los steps y helpers de la 001; veo el presupuesto → `GET /cycles/open/budget`; se muestra el ciclo con su rango y sueldo, con `parseCycleRange`; los topes son …; se muestra el mensaje …, sobre el `message` del 404; el ahorro apartado y lo disponible para gastar, sobre `savingsSetAside` y `availableToSpend`), con los helpers de `apps/api/test/acceptance/support/parse.ts`; y un `After` con tag `@002` en `apps/api/test/acceptance/support/hooks.ts` que falla si una respuesta ≥ 400 no la consumió `se rechaza con el mensaje …`, según research R13
- [ ] T018 [US1] Correr `pnpm --filter api test:acceptance -- --tags @002-US1` y confirmar que los 5 escenarios fallan por falta de funcionalidad (404 de ruta inexistente), no por compilación, sobre `specs/002-presupuesto/features/002-US1-reparto.feature`

**🛑 Parada 1 (US1)**: mostrar el `.feature`, el escenario de spec.md que cubre cada uno y la salida en rojo. Esperar "sigue". Commit `test(002-US1): escenarios en rojo`.

### Unit tests (TDD) for User Story 1 — rojo antes de cada implementación

- [ ] T019 [P] [US1] Test en rojo de `DEFAULT_PERCENTAGES` y `computeCaps` en `apps/api/src/domain/budget.spec.ts` (50/30/20 sobre $1.500.000; $1.454.011 con 50/30/20 y con 60/20/20 da los topes de `@002-US1-E2` y `@002-US4-E5`; un grupo en 0 % tiene tope $0; en todos los casos los tres topes suman el sueldo), según research R2 y spec FR-001 a FR-003
- [ ] T020 [P] [US1] Test en rojo de `computeBudget` sin gastos en `apps/api/src/domain/budget.spec.ts` (`groups` en orden needs, wants, savings con `percentage`, `cap`, `spent` 0 y `remaining` = `cap`; `savingsSetAside` = tope de ahorro; `availableToSpend` = sueldo − ahorro apartado; con ahorro en 0 % todo queda disponible), según data-model.md `Budget` y spec FR-004
- [ ] T021 [P] [US1] Test en rojo de `groupLabel` en `packages/shared/src/budget/budget.test.ts` (`needs` → "Necesidades", `wants` → "Deseos", `savings` → "Ahorro")
- [ ] T022 [P] [US1] Test de integración en rojo en `apps/api/test/integration/migrations.spec.ts` contra `MongoMemoryReplSet`: `0001-cycle-allocation` pone 50/30/20 en los ciclos sin `allocation`, no toca los que ya lo tienen y correrla dos veces da el mismo resultado, según research R5 y data-model.md `cycles.allocation`
- [ ] T023 [P] [US1] Test de integración en rojo en `apps/api/test/integration/cycle-allocation.spec.ts`: el primer ciclo y el que abre un cierre reciben la configuración vigente (50/30/20 sin documento en `budget_settings`; la del documento si existe); deshacer el abono devuelve el ciclo anterior a `open` con su `allocation` intacta, según research R4

### Implementation for User Story 1

- [ ] T024 [US1] Implementar `DEFAULT_PERCENTAGES`, `computeCaps` y `computeBudget` (sin gastos) en `apps/api/src/domain/budget.ts` y `groupLabel` en `packages/shared/src/budget/index.ts` (exportado desde `packages/shared/src/index.ts`) hasta pasar sus tests
- [ ] T025 [P] [US1] Crear el schema `apps/api/src/db/schemas/budget-settings.schema.ts` según data-model.md `budget_settings._id` y `budget_settings.needs`, `budget_settings.wants`, `budget_settings.savings` (con los validadores de data-model.md `Percentages.needs`, `Percentages.wants` y `Percentages.savings` y el validador de suma 100), y registrarlo en `apps/api/src/db/database.module.ts`
- [ ] T026 [US1] Agregar a `apps/api/src/db/schemas/cycle.schema.ts` el campo obligatorio de data-model.md `cycles.allocation` (subdocumento `Percentages`, mismos validadores que T025)
- [ ] T027 [US1] Implementar `apps/api/src/db/migrations/0001-cycle-allocation.ts` y `apps/api/src/db/migrations/run-migrations.ts` (ejecuta las migraciones en orden de nombre) y llamarlo en `apps/api/src/db/database.module.ts` después del chequeo de índices, hasta pasar `apps/api/test/integration/migrations.spec.ts`
- [ ] T028 [US1] Implementar `apps/api/src/budget/budget-settings.service.ts` y `apps/api/src/budget/budget-settings.module.ts` (`getCurrent(session?)`: el documento `current` o `DEFAULT_PERCENTAGES`; sin dependencia de `cycles`) y usarlo en `apps/api/src/cycles/cycles.service.ts` para fijar `allocation` del ciclo que se abre dentro de la transacción de `registerSalary`, hasta pasar `apps/api/test/integration/cycle-allocation.spec.ts`
- [ ] T029 [US1] Implementar `apps/api/src/budget/budget.service.ts` (`getOpen`: sin ciclo `open` → `NO_OPEN_CYCLE` con "Abre el ciclo registrando tu sueldo"; `getForCycle(id)`: `NOT_FOUND` si no existe; arma el `Budget` con `computeBudget`, el sueldo del ciclo y `allocation`; en este slice sin gastos, US2 los suma), según data-model.md `Budget.cycle`, `Budget.salary`, `Budget.percentages`, `Budget.groups`, `Budget.savingsSetAside`, `Budget.availableToSpend` y `Budget.alerts` (`[]` en este slice), y spec FR-013 y FR-014
- [ ] T030 [US1] Implementar `apps/api/src/budget/budget.controller.ts`, `apps/api/src/budget/budget.module.ts` y DTOs en `apps/api/src/budget/dto/` (`GET /cycles/open/budget` declarado antes de `GET /cycles/{id}/budget` para que `open` no se lea como id) según `contracts/openapi.yaml` (`Budget`, `BudgetCycle`, `GroupBudget`, `Percentages`, `BudgetAlert` con `alerts: []` en este slice); registrar el módulo en `apps/api/src/app.module.ts` y sacar `getOpenCycleBudget` y `getCycleBudget` de `apps/api/test/contract/pending-operations.ts`
- [ ] T031 [P] [US1] Test de contrato en `apps/api/test/contract/budget-us1.contract.spec.ts`: `getOpenCycleBudget` (200 y 404) y `getCycleBudget` (200 y 404) validan contra el contrato combinado
- [ ] T032 [P] [US1] Test en rojo de `apps/web/src/features/budget/SetAsideSummary.test.tsx` (primero "Ahorro apartado $300.000", después "Disponible para gastar $1.200.000"; el orden es parte del test, `@002-US1-E5`) y luego implementar `apps/web/src/features/budget/SetAsideSummary.tsx` con `formatClp`, según spec FR-004 y research R13
- [ ] T033 [P] [US1] Test en rojo de `apps/web/src/features/budget/AllocationBar.test.tsx` (tres segmentos en el orden de `groups`, ancho igual a cada porcentaje, colores solo con tokens `group-needs`, `group-wants` y `group-savings`) y luego implementar `apps/web/src/features/budget/AllocationBar.tsx`, según DESIGN.md › Components §2 y research R12
- [ ] T034 [P] [US1] Test en rojo de `apps/web/src/features/budget/GroupCard.test.tsx` (título con `groupLabel`, porcentaje y tope con `formatClp`, cifras tabulares) y luego implementar `apps/web/src/features/budget/GroupCard.tsx`, según DESIGN.md › Components §3
- [ ] T035 [US1] Test en rojo de `apps/web/src/features/budget/BudgetScreen.test.tsx` (con ciclo abierto: `CycleRange`, sueldo, `SetAsideSummary`, `AllocationBar` y tres `GroupCard`; sin ciclo: el `message` del 404, "Abre el ciclo registrando tu sueldo") y luego implementar `apps/web/src/features/budget/BudgetScreen.tsx` con `getOpenCycleBudget` desde `apps/web/src/api/client.ts`
- [ ] T036 [US1] Correr `pnpm contract:types`, `pnpm --filter api test:acceptance -- --tags @002-US1` (5 en verde), `pnpm test` (`@001-*` incluidos), `pnpm test:coverage`, `pnpm lint` y `pnpm typecheck` (scripts de `package.json` en la raíz)

**🛑 Parada 2 (US1)**: escenarios `@002-US1` en verde, suite completa en verde, cobertura del dominio, contrato, lint, typecheck y la prueba a mano de quickstart.md §3 (US1). Esperar "sigue". Commit `feat(002-US1): reparto del sueldo del ciclo`.

---

## Phase 4: User Story 2 - Ver el restante por grupo (Priority: P2)

**Goal**: cada gasto del ciclo descuenta del tope de su grupo; ver gastado y restante por grupo,
también en un ciclo cerrado. Ingresos y transferencias no cambian el presupuesto.

**Independent Test**: con un ciclo abierto y gastos en categorías de distintos grupos, ver el
gastado y el restante de cada grupo cuadrar con los gastos.

### Acceptance (BDD) for User Story 2 — escribir primero, deben fallar

- [ ] T037 [US2] Crear `specs/002-presupuesto/features/002-US2-restante.feature` con `# language: es`, `@002-US2`, la `Característica` de US2 y sin `Antecedentes` (cada escenario abre con `Dado el contexto común`, salvo `@002-US2-E6`)
- [ ] T038 [US2] Escenario `@002-US2-E1` (gasto $45.990 en "Supermercado" → necesidades gastado $45.990, restante $704.010; deseos y ahorro sin cambio) en `specs/002-presupuesto/features/002-US2-restante.feature`
- [ ] T039 [US2] Escenario `@002-US2-E2` (ingreso $35.000 "Reembolso seguro Demo" no cambia topes ni restantes) en `specs/002-presupuesto/features/002-US2-restante.feature`
- [ ] T040 [US2] Escenario `@002-US2-E3` (transferencia de $45.990 a "Tarjeta Crédito Demo" no cambia necesidades) en `specs/002-presupuesto/features/002-US2-restante.feature`
- [ ] T041 [US2] Escenario `@002-US2-E4` (gasto $300.000 en "Fondo de emergencia" → ahorro restante $0) en `specs/002-presupuesto/features/002-US2-restante.feature`
- [ ] T042 [US2] Escenario `@002-US2-E5` (mover "Delivery" a deseos → necesidades restante $750.000, deseos $430.000) en `specs/002-presupuesto/features/002-US2-restante.feature`
- [ ] T043 [US2] Escenario `@002-US2-E6` (ciclo cerrado `28-11-2026 → 27-12-2026` con $165.990, hoy 05-01-2027 → gastado $165.990, restante $584.010) en `specs/002-presupuesto/features/002-US2-restante.feature`
- [ ] T044 [US2] Extender `apps/api/test/acceptance/steps/budget.steps.ts` (`{grupo} muestra gastado X y restante Y`; `{grupo} y {grupo} siguen con restante …`; los topes y los restantes de los tres grupos no cambian, comparando con el presupuesto leído antes del `Cuando`; veo su presupuesto → `GET /cycles/{id}/budget` del ciclo buscado por su rango), según research R13
- [ ] T045 [US2] Correr los escenarios `@002-US2` y confirmar que 5 fallan por falta de funcionalidad (gastado en 0) y que `@002-US2-E2` pasa como guarda (US1 no suma transacciones; constitución 1.0.2), sobre `specs/002-presupuesto/features/002-US2-restante.feature`

**🛑 Parada 1 (US2)**: `.feature`, escenarios de spec.md y salida en rojo. Esperar "sigue". Commit `test(002-US2): escenarios en rojo`.

### Unit tests (TDD) for User Story 2

- [ ] T046 [P] [US2] Test en rojo de `sumSpentByGroup` en `apps/api/src/domain/budget.spec.ts` (suma solo `expense` por `group`; `salary`, `income` y `transfer` no cuentan; sin gastos, 0 en los tres), según spec FR-009 y research R6
- [ ] T047 [P] [US2] Test en rojo de `computeBudget` con gastos en `apps/api/src/domain/budget.spec.ts` (`remaining` = `cap` − `spent`; puede ser negativo; restante $0 al gastar justo el tope), según data-model.md `Budget` y spec FR-010

### Implementation for User Story 2

- [ ] T048 [US2] Implementar `sumSpentByGroup` y la extensión de `computeBudget` en `apps/api/src/domain/budget.ts` (spent y remaining de data-model.md `Budget.groups`) hasta pasar sus tests
- [ ] T049 [US2] Extender `apps/api/src/budget/budget.service.ts` para leer los gastos del ciclo (`type: 'expense'`, `cycleId`, con el índice `{ cycleId, date }`) y pasarlos por `sumSpentByGroup` a `computeBudget`, según data-model.md `transactions` (sin cambios) y research R6
- [ ] T050 [P] [US2] Test de contrato en `apps/api/test/contract/budget-us2.contract.spec.ts`: `getCycleBudget` de un ciclo cerrado con gastos y de uno abierto con restante negativo validan contra el contrato combinado
- [ ] T051 [P] [US2] Test en rojo de gastado y restante en `apps/web/src/features/budget/GroupCard.test.tsx` (`-$15.000` con `formatClp`; montos a la derecha con cifras tabulares) y luego extender `apps/web/src/features/budget/GroupCard.tsx`
- [ ] T052 [US2] Mover el selector de la 001 (`apps/web/src/features/cycle/CycleSelector.tsx` y su test, T138 de la 001) a `apps/web/src/components/CycleSelector.tsx` y `apps/web/src/components/CycleSelector.test.tsx`, sin cambiar lo que ya hace, y actualizar sus imports en la 001; agregar al test en rojo lo que pide la 002 si falta (lista los ciclos con `formatCycleRange`, nunca por mes; el abierto por defecto) y luego completarlo con `listCycles`; usarlo en `apps/web/src/features/budget/BudgetScreen.tsx` para cargar `getCycleBudget` del ciclo elegido, según spec FR-013
- [ ] T053 [US2] Correr `pnpm contract:types`, los escenarios `@002-US2` (6 en verde), `pnpm test`, `pnpm test:coverage`, `pnpm lint` y `pnpm typecheck` (scripts de `package.json` en la raíz); con `pnpm dev`, cronometrar a mano SC-004 (desde abrir la app hasta leer el restante de Deseos; meta < 5 s) y anotar el tiempo en `specs/002-presupuesto/quickstart.md` §5

**🛑 Parada 2 (US2)**: escenarios `@002-US2` en verde, suite completa en verde (US1 y `@001-*` incluidos), cobertura, contrato, lint, typecheck y prueba a mano (quickstart.md §3, US2). Esperar "sigue". Commit `feat(002-US2): restante por grupo`.

---

## Phase 5: User Story 3 - Avisos: pasarse del tope y necesidades sobre 50 % (Priority: P3)

**Goal**: avisar cuánto se pasó un grupo de su tope y señalar necesidades sobre 50 % del sueldo,
sin bloquear nunca; en el presupuesto y al guardar el gasto.

**Independent Test**: con un grupo cerca de su tope, registrar un gasto que lo supere y ver que
se guarda, que el restante queda negativo y que aparece el aviso; con necesidades en 60 %, gastar
más de la mitad del sueldo en necesidades y ver la señal.

### Acceptance (BDD) for User Story 3 — escribir primero, deben fallar

- [ ] T054 [US3] Crear `specs/002-presupuesto/features/002-US3-avisos.feature` con `# language: es`, `@002-US3`, la `Característica` de US3 y sin `Antecedentes` (cada escenario abre con `Dado el contexto común`)
- [ ] T055 [US3] Escenario `@002-US3-E1` (deseos -$15.000: el gasto se guarda y "Te pasaste del tope de Deseos por $15.000" al guardarlo y en el presupuesto) en `specs/002-presupuesto/features/002-US3-avisos.feature`
- [ ] T056 [US3] Escenario `@002-US3-E2` (deseos justo en $0: ningún aviso) en `specs/002-presupuesto/features/002-US3-avisos.feature`
- [ ] T057 [US3] Escenario `@002-US3-E3` (el `Dado` comprueba deseos con restante -$15.000 y el aviso; editar el gasto a $15.000: sin aviso al guardar; restante $5.000 sin aviso) en `specs/002-presupuesto/features/002-US3-avisos.feature`
- [ ] T058 [US3] Escenario `@002-US3-E4` (60/20/20, necesidades $780.000: restante $120.000, sin aviso de tope, señal "Necesidades supera el 50 % del sueldo ($780.000 de $1.500.000)") en `specs/002-presupuesto/features/002-US3-avisos.feature`
- [ ] T059 [US3] Escenario `@002-US3-E5` (60/20/20, necesidades justo $750.000: sin señal) en `specs/002-presupuesto/features/002-US3-avisos.feature`
- [ ] T060 [US3] Escenario `@002-US3-E6` (50/30/20, necesidades $760.000: aviso de $10.000 y señal ($760.000 de $1.500.000), al guardar y en el presupuesto) en `specs/002-presupuesto/features/002-US3-avisos.feature`
- [ ] T061 [US3] Escenario `@002-US3-E7` (ahorro +$20.000: restante -$20.000 y "Ahorraste $20.000 más de lo planeado" sin estilo de advertencia) en `specs/002-presupuesto/features/002-US3-avisos.feature`
- [ ] T062 [US3] Extender `apps/api/test/acceptance/steps/budget.steps.ts` (al guardarlo aparece el aviso …, sobre `budgetAlerts` de la respuesta del `POST` o `PATCH`; en el presupuesto aparece …, sobre `alerts`; no aparece ningún aviso; no aparece la señal; sin estilo de advertencia → `tone: positive`; el gasto se guarda; `Dado … {grupo} con restante X y el aviso …`, que lee el presupuesto y lo comprueba) y agregar a `apps/api/test/acceptance/support/fixtures.ts` el fixture temporal "con porcentajes X/Y/Z", que escribe `budget_settings` y el `allocation` del ciclo abierto con los modelos de Mongoose (data-model.md `budget_settings._id` y `cycles.allocation`), según research R13
- [ ] T063 [US3] Correr los escenarios `@002-US3` y confirmar que 5 fallan por falta de funcionalidad (sin avisos; `@002-US3-E3` en su `Dado`) y que `@002-US3-E2` y `@002-US3-E5` pasan como guardas (sin avisos desde US1 y el stub de T007; constitución 1.0.2), sobre `specs/002-presupuesto/features/002-US3-avisos.feature`

**🛑 Parada 1 (US3)**: `.feature`, escenarios de spec.md y salida en rojo. Esperar "sigue". Commit `test(002-US3): escenarios en rojo`.

### Unit tests (TDD) for User Story 3

- [ ] T064 [P] [US3] Test en rojo de `budgetAlerts` en `apps/api/src/domain/budget.spec.ts`: `over-cap` solo si `spent > cap` en necesidades y deseos, con el exceso y su texto exacto; restante $0 no avisa; `savings-over-cap` con `tone: positive` y "Ahorraste $X más de lo planeado"; `needs-over-half` si `2 × spent(needs) > salary` aunque el tope sea mayor, y no con exactamente 50 %; aviso y señal juntos; un grupo en 0 % avisa con cualquier gasto; orden needs, wants, savings y la señal al final, según data-model.md `BudgetAlert.kind`, `BudgetAlert.group`, `BudgetAlert.amount`, `BudgetAlert.tone` y `BudgetAlert.message`, y spec FR-011 y FR-012
- [ ] T065 [P] [US3] Test en rojo de `touchedGroups` y `alertsForGroups` en `apps/api/src/domain/budget.spec.ts` (alta: el grupo del gasto; edición con categoría de otro grupo: ambos grupos; ingreso y transferencia: ninguno; la señal entra solo si `needs` está entre los tocados), según research R8 y data-model.md `TransactionSaved`

### Implementation for User Story 3

- [ ] T066 [US3] Implementar `budgetAlerts`, `touchedGroups` y `alertsForGroups` en `apps/api/src/domain/budget.ts` (textos con `formatClp` y `groupLabel` de `@finanzas/shared`) según data-model.md `BudgetAlert.kind`, `BudgetAlert.group`, `BudgetAlert.amount`, `BudgetAlert.tone` y `BudgetAlert.message`, e incluir data-model.md `Budget.alerts` en `computeBudget`, hasta pasar sus tests
- [ ] T067 [US3] Test de integración en rojo en `apps/api/test/integration/transaction-alerts.spec.ts` contra `MongoMemoryReplSet` (alta y edición de un gasto en el ciclo abierto y en un ciclo reabierto devuelven los avisos de los grupos tocados; edición que cambia de grupo trae los dos; ingreso y transferencia, `[]`) y luego extender `apps/api/src/transactions/transactions.service.ts`: después de crear o editar un gasto, calcular el presupuesto del ciclo del gasto con `BudgetService` (importar `BudgetModule` en `apps/api/src/transactions/transactions.module.ts`) y devolver data-model.md `TransactionSaved.budgetAlerts` con `alertsForGroups` sobre `touchedGroups` (el grupo anterior se captura antes de editar); en ingresos y transferencias sigue `[]`; también en un ciclo reabierto, según research R8
- [ ] T068 [P] [US3] Test de contrato en `apps/api/test/contract/budget-us3.contract.spec.ts`: `createTransaction` y `updateTransaction` con `budgetAlerts` no vacío y `getOpenCycleBudget` con `alerts` de los tres `kind` validan contra el contrato combinado
- [ ] T069 [P] [US3] Test en rojo de `apps/web/src/components/AlertBanner.test.tsx` (muestra `message`; `tone: warning` usa los tokens `warning` y `warning-container`, nunca `error`; `tone: positive` usa `group-savings` y `group-savings-container`) y luego implementar `apps/web/src/components/AlertBanner.tsx`, según DESIGN.md › Components §7 y research R12
- [ ] T070 [US3] Test en rojo de avisos en `apps/web/src/features/budget/BudgetScreen.test.tsx` (lista `alerts` con `AlertBanner` en el orden que llegan) y luego extender `apps/web/src/features/budget/BudgetScreen.tsx`
- [ ] T071 [US3] Test en rojo de avisos al guardar en `apps/web/src/features/transactions/TransactionForm.test.tsx` (tras guardar un gasto, muestra `budgetAlerts` con `AlertBanner`; el gasto queda guardado igual; sin avisos no muestra nada) y luego extender `apps/web/src/features/transactions/TransactionForm.tsx`, según spec FR-011
- [ ] T072 [US3] Correr `pnpm contract:types`, los escenarios `@002-US3` (7 en verde), `pnpm test`, `pnpm test:coverage`, `pnpm lint` y `pnpm typecheck` (scripts de `package.json` en la raíz)

**🛑 Parada 2 (US3)**: escenarios `@002-US3` en verde, suite completa en verde (US1, US2 y `@001-*` incluidos), cobertura, contrato, lint, typecheck y prueba a mano (quickstart.md §3, US3). Esperar "sigue". Commit `feat(002-US3): avisos de tope y señal de necesidades`.

---

## Phase 6: User Story 4 - Ajustar los porcentajes del reparto (Priority: P4)

**Goal**: cambiar los porcentajes de los grupos (enteros, suman 100); rige para el ciclo abierto
y los siguientes; los cerrados conservan su reparto.

**Independent Test**: cambiar los porcentajes, ver los topes del ciclo abierto recalculados y ver
que un ciclo cerrado no cambia.

### Acceptance (BDD) for User Story 4 — escribir primero, deben fallar

- [ ] T073 [US4] Crear `specs/002-presupuesto/features/002-US4-porcentajes.feature` con `# language: es`, `@002-US4`, la `Característica` de US4 y sin `Antecedentes` (`Dado el contexto común` en E1 a E3)
- [ ] T074 [US4] Escenario `@002-US4-E1` (60/20/20 → topes $900.000 / $300.000 / $300.000) en `specs/002-presupuesto/features/002-US4-porcentajes.feature`
- [ ] T075 [US4] Escenario `@002-US4-E2` (50/30/15 → "Los porcentajes deben sumar 100 % (suman 95 %)" y topes sin cambio) en `specs/002-presupuesto/features/002-US4-porcentajes.feature`
- [ ] T076 [US4] Escenario `@002-US4-E3` (`"50,5"` → "Cada porcentaje debe ser un número entero entre 0 y 100" y porcentajes sin cambio) en `specs/002-presupuesto/features/002-US4-porcentajes.feature`
- [ ] T077 [US4] Escenario `@002-US4-E4` (ciclo cerrado `28-11-2026 → 27-12-2026`, abierto desde 27-12-2026, hoy 05-01-2027; sigue con tope de necesidades $750.000) en `specs/002-presupuesto/features/002-US4-porcentajes.feature`
- [ ] T078 [US4] Escenario `@002-US4-E5` (con 60/20/20, sueldo $1.454.011 del 27-12-2026 → $872.406 / $290.802 / $290.803) en `specs/002-presupuesto/features/002-US4-porcentajes.feature`
- [ ] T079 [US4] Steps de porcentajes en `apps/api/test/acceptance/steps/budget-settings.steps.ts` (cambio los porcentajes a …, y "Dado que cambié …", con `PUT /budget-settings`; cambio el porcentaje de necesidades a {texto}, que manda el texto tal cual como string, por ejemplo `"50,5"`; los porcentajes no cambian, con `GET /budget-settings`; el ciclo cerrado sigue mostrando un tope …); el rechazo usa el step común `se rechaza con el mensaje {texto}`
- [ ] T080 [US4] Correr los escenarios `@002-US4` y confirmar que los 5 fallan por falta de funcionalidad (404 de ruta inexistente; `@002-US4-E4` por el `After` de T017, porque nadie esperaba el rechazo), sobre `specs/002-presupuesto/features/002-US4-porcentajes.feature`

**🛑 Parada 1 (US4)**: `.feature`, escenarios de spec.md y salida en rojo. Esperar "sigue". Commit `test(002-US4): escenarios en rojo`.

### Unit tests (TDD) for User Story 4

- [ ] T081 [P] [US4] Test en rojo de `validatePercentages` en `apps/api/src/domain/budget.spec.ts` (decimal, string, negativo, 101 o ausente → `INVALID_PERCENTAGE`; se valida cada valor antes que la suma; suma distinta de 100 → `PERCENTAGES_SUM` con la suma en el mensaje, "suman 95 %"; 0 y 100 son válidos), según data-model.md `Percentages.needs`, `Percentages.wants`, `Percentages.savings` y spec FR-007
- [ ] T082 [P] [US4] Test en rojo de `parsePercentInput` en `packages/shared/src/budget/budget.test.ts` (`"60"` → 60; `"50,5"`, `"50.5"`, `"abc"` y vacío → error con el texto de `INVALID_PERCENTAGE`)
- [ ] T083 [P] [US4] Test de integración en rojo en `apps/api/test/integration/budget-settings.spec.ts` contra `MongoMemoryReplSet`: el cambio actualiza `budget_settings` y el `allocation` del ciclo `open` en una transacción; un ciclo `closed` y uno `reopened` conservan el suyo; sin ciclo abierto solo cambia la configuración; un cambio rechazado no toca nada, según research R3 y data-model.md `cycles.allocation`

### Implementation for User Story 4

- [ ] T084 [US4] Implementar `validatePercentages` en `apps/api/src/domain/budget.ts` y `parsePercentInput` en `packages/shared/src/budget/index.ts` hasta pasar sus tests, y agregar `INVALID_PERCENTAGE` y `PERCENTAGES_SUM` (422) a los códigos de `apps/api/src/common/domain-error.ts`, según `Error.code` del contrato combinado
- [ ] T085 [US4] Extender `apps/api/src/budget/budget-settings.service.ts` con `update(input)`: `validatePercentages`, upsert del documento `current` y `allocation` del ciclo `open` dentro de `withTransaction`, hasta pasar `apps/api/test/integration/budget-settings.spec.ts`, según data-model.md `budget_settings._id` y `cycles.allocation`
- [ ] T086 [US4] Implementar `apps/api/src/budget/budget-settings.controller.ts` y DTOs en `apps/api/src/budget/dto/` (`GET /budget-settings`, `PUT /budget-settings`; el DTO del `PUT` acepta cualquier valor y decide el dominio, research R10) según `contracts/openapi.yaml` (`Percentages`, `UpdateBudgetSettings`), y sacar `getBudgetSettings` y `updateBudgetSettings` de `apps/api/test/contract/pending-operations.ts`
- [ ] T087 [P] [US4] Test de contrato en `apps/api/test/contract/budget-us4.contract.spec.ts`: `getBudgetSettings` y `updateBudgetSettings` (200 y 422 con los dos códigos nuevos) validan contra el contrato combinado
- [ ] T088 [US4] Reemplazar en `apps/api/test/acceptance/support/fixtures.ts` el fixture temporal de porcentajes de US3 (T062) por `PUT /budget-settings` y verificar que `@002-US3` sigue en verde
- [ ] T089 [US4] Test en rojo de `apps/web/src/features/budget/PercentagesForm.test.tsx` (tres campos con los porcentajes vigentes; `parsePercentInput` rechaza `"50,5"`; el error de suma de la API se muestra en `ErrorBanner`; al guardar, la pantalla recarga el presupuesto) y luego implementar `apps/web/src/features/budget/PercentagesForm.tsx` con `getBudgetSettings` y `updateBudgetSettings`, y montarlo en `apps/web/src/features/budget/BudgetScreen.tsx`
- [ ] T090 [US4] Correr `pnpm contract:types`, los escenarios `@002-US4` (5 en verde), `pnpm test`, `pnpm test:coverage`, `pnpm lint` y `pnpm typecheck` (scripts de `package.json` en la raíz)

**🛑 Parada 2 (US4)**: escenarios `@002-US4` en verde, suite completa en verde (US1 a US3 y `@001-*` incluidos), cobertura, contrato, lint, typecheck y prueba a mano (quickstart.md §3, US4). Esperar "sigue". Commit `feat(002-US4): ajustar porcentajes del reparto`.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: cierre de la 002 completa.

- [ ] T091 Verificar que `apps/api/test/contract/pending-operations.ts` quedó vacío, borrarlo y dejar `apps/api/test/contract/operations.contract.spec.ts` exigiendo igualdad exacta entre el documento de Nest y el contrato combinado 001 + 002
- [ ] T092 [P] Verificar que `apps/web/src` no tiene colores, tipografías, espaciados ni radios escritos a mano, que ningún aviso de tope usa los tokens `error` que la pantalla de presupuesto nunca nombra un ciclo por su mes (quickstart.md §4) y que ni la API ni la web exponen topes por categoría (spec FR-006)
- [ ] T093 [P] Verificar la migración en los dos modos de `docker-compose.yml`: con una base creada por la 001, `pnpm dev` y `docker compose --profile app up --build` arrancan, migran y muestran el presupuesto de los ciclos viejos (quickstart.md §2)
- [ ] T094 [P] Actualizar `README.md` (pantalla Presupuesto, enlace a `specs/002-presupuesto/quickstart.md`) y `CHANGELOG.md`
- [ ] T095 Correr la validación completa de `specs/002-presupuesto/quickstart.md`: 23 escenarios `@002-*` y 53 `@001-*` en verde, contrato combinado, cobertura ≥ 90 % en el dominio, lint, typecheck y SC-004 dentro de su meta en §5

**Checkpoint final**: 002 cerrada. Parada humana antes de la spec 003.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: depende de la 001 cerrada.
- **Foundational (Phase 2)**: depende del Setup y bloquea todas las historias, salvo T003 y T004. La confirmación del carril de DESIGN.md (T003) solo bloquea T004, y T004 solo bloquea la web de US3 (T069).
- **Historias (Phase 3–6)**: en orden de prioridad, una a la vez (constitución: un slice a la vez). Cada una empieza con el "sigue" de la Parada 2 anterior.
- **Polish (Phase 7)**: después de US4.

### User Story Dependencies

- **US1 (P1)**: solo Foundational. Agrega `allocation` a los ciclos, la migración y los endpoints de lectura del presupuesto.
- **US2 (P2)**: usa US1 (topes) y los gastos, categorías, transferencias y cierres de la 001.
- **US3 (P3)**: usa US1 y US2 (topes y gastado). La precondición de porcentajes se prepara con un fixture hasta US4.
- **US4 (P4)**: usa US1 (reparto por ciclo). Reemplaza el fixture de US3 por la API.

### Within Each User Story

- `.feature` y steps → rojo → 🛑 Parada 1 → tests unitarios y de integración en rojo → dominio → schemas → servicios → controladores → contrato → web → verde → 🛑 Parada 2.
- Ningún escenario ni test se edita, salta ni borra para que pase. Reemplazar un fixture temporal por la API (T088) no cambia el escenario, solo cómo se prepara su `Dado`.

### Parallel Opportunities

- Foundational: navegación (T008) en paralelo con el harness de contrato (T005–T007).
- Dentro de un slice: los escenarios comparten archivo (secuenciales), pero los tests unitarios de archivos distintos, los tests de integración, los schemas, el test de contrato y los componentes web independientes van en paralelo.
- Entre slices: no; la constitución pide uno a la vez.

---

## Parallel Example: User Story 1

```bash
# Tests en rojo (archivos distintos):
Task: "Test en rojo de computeCaps en apps/api/src/domain/budget.spec.ts"
Task: "Test en rojo de groupLabel en packages/shared/src/budget/budget.test.ts"
Task: "Test de integración de la migración en apps/api/test/integration/migrations.spec.ts"
Task: "Test de integración de allocation en apps/api/test/integration/cycle-allocation.spec.ts"

# Web (componentes independientes):
Task: "SetAsideSummary en apps/web/src/features/budget/SetAsideSummary.tsx"
Task: "AllocationBar en apps/web/src/features/budget/AllocationBar.tsx"
Task: "GroupCard en apps/web/src/features/budget/GroupCard.tsx"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Setup + Foundational.
2. US1 con sus dos paradas.
3. **STOP and VALIDATE**: Independent Test de US1 (quickstart.md §3).
4. Con eso ya se ve el reparto del sueldo del ciclo, con el ahorro apartado primero.

### Incremental Delivery

1. Setup + Foundational → contrato combinado y navegación, `@001-*` en verde.
2. US1 → reparto (MVP).
3. US2 → restante diario por grupo.
4. US3 → avisos y señal, en el presupuesto y al guardar.
5. US4 → porcentajes configurables.

Cada slice deja la suite completa en verde antes del siguiente.

---

## Notes

- [P] = archivos distintos y sin dependencias pendientes.
- Cada Checkpoint 🛑 es una parada humana, no una verificación interna del agente.
- Commits: `test(002-USn): …` con los escenarios en rojo aprobados y `feat(002-USn): …` con el slice en verde. El prefijo `002-` los distingue de los slices de la 001.
- Un bug se corrige escribiendo primero el escenario o test que lo reproduce.
- Datos ficticios en todo (constitución IV).
