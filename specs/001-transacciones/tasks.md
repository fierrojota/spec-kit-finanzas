---

description: "Tareas de la spec 001: Transacciones y ciclo de sueldo"
---

# Tasks: Transacciones y ciclo de sueldo

**Input**: Design documents from `specs/001-transacciones/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/openapi.yaml, quickstart.md

**Tests**: OBLIGATORIOS en este proyecto (constitución, principio VII). Cada slice abre con una
tarea de aceptación por escenario (BDD), sigue con el test unitario de cada regla antes de su
código (TDD) y cierra con su Checkpoint. Cada Checkpoint es una parada humana: el agente se
detiene y espera un "sigue".

**Organization**: una fase por historia (slice vertical: contrato, dominio, API y web), en orden
de prioridad.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: se puede hacer en paralelo (archivos distintos, sin dependencias pendientes)
- **[Story]**: historia de spec.md (US1…US6)
- Rutas según plan.md: `apps/api/`, `apps/web/`, `packages/shared/`, escenarios en
  `specs/001-transacciones/features/`

## Reglas del doble ciclo (valen en cada slice)

1. Escribir los escenarios del slice en su `.feature` (`# language: es`, tag de feature
   `@001-USn`, tag de escenario `@001-USn-En`, mismos datos que spec.md) y sus steps.
2. Correrlos: MUST fallar por falta de funcionalidad, no por compilación ni configuración.
3. 🛑 **Parada 1**: mostrar cada `.feature`, el escenario de spec.md que cubre y la salida en
   rojo. Con el "sigue": commit `test(USn): …`.
4. TDD: test unitario en rojo → mínimo código → refactor, por cada función pura. Registrar en el
   reporte que cada test falló antes de existir su código.
5. API y web del slice; los escenarios pasan sin editar, saltar ni borrar ninguno.
6. 🛑 **Parada 2**: escenarios del slice en verde, suite completa en verde, cobertura, lint,
   typecheck, contrato y cómo probarlo a mano (Independent Test). Con el "sigue": commit
   `feat(USn): …`.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: monorepo, herramientas y dos modos de ejecución. Sin comportamiento de producto.

- [ ] T001 Crear la raíz del monorepo: `package.json` (scripts `dev`, `test`, `test:coverage`, `lint`, `typecheck`, `contract:types`, `design:tokens`), `pnpm-workspace.yaml` (`apps/*`, `packages/*`), `tsconfig.base.json` con `strict: true` y `.nvmrc` (24), según plan.md › Project Structure
- [ ] T002 [P] Configurar ESLint (flat config) y Prettier en `eslint.config.mjs` y `.prettierrc`, con `no-restricted-imports` que prohíbe `mongodb` fuera de `apps/api/src/db/` (constitución V)
- [ ] T003 [P] Crear `docker-compose.yml` con `mongo` (arranca con `--replSet rs0` y un healthcheck que inicializa el replica set), `redis` y el perfil `app` (`api` y `web` construidos como en producción), según research R5 y quickstart.md §2–3
- [ ] T004 [P] Crear `.env.example` con `MONGODB_URI`, `REDIS_URL`, `APP_TIMEZONE`, `API_PORT`, `VITE_API_URL` (valores locales, sin secretos) y verificar que `.gitignore` excluye `.env`
- [ ] T005 Generar `apps/api` con NestJS 11 (`apps/api/package.json`, `apps/api/tsconfig.json` con `emitDecoratorMetadata`, `apps/api/nest-cli.json`, `apps/api/src/main.ts` con prefijo global `/api`, `apps/api/src/app.module.ts`) e instalar las dependencias de api de research R13
- [ ] T006 [P] Generar `apps/web` con React 19 + Vite (`apps/web/package.json`, `apps/web/vite.config.ts` con Vitest en jsdom y `@tailwindcss/vite`, `apps/web/src/main.tsx`, `apps/web/src/App.tsx` vacío) e instalar las dependencias de web de research R13
- [ ] T007 [P] Generar `packages/shared` como `@finanzas/shared` (`packages/shared/package.json`, `packages/shared/tsup.config.ts` con salida ESM + CJS, `packages/shared/src/index.ts`, `packages/shared/vitest.config.ts` con umbral de cobertura del 90 % en `src/money` y `src/dates`)
- [ ] T008 Configurar Jest en `apps/api/jest.config.ts` (ts-jest; proyectos `unit` en `src/**/*.spec.ts`, `integration` en `test/integration`, `contract` en `test/contract`; `coverageThreshold` del 90 % en `src/domain`)
- [ ] T009 Configurar Cucumber en `apps/api/cucumber.cjs` (paths `../../specs/*/features/**/*.feature`, steps `test/acceptance/**/*.ts`, `requireModule: ['ts-node/register']`) y el script `test:acceptance` en `apps/api/package.json`, según research R10
- [ ] T010 [P] Crear `apps/api/Dockerfile` y `apps/web/Dockerfile` (build de producción; web servida como estático en el puerto 8080) para el perfil `app`
- [ ] T011 Verificar el setup: `pnpm install`, `pnpm lint`, `pnpm typecheck` y `pnpm test` en verde con suites vacías, y `docker compose up -d mongo redis` con Mongo `healthy` como replica set (`package.json`, `docker-compose.yml`)

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: piezas que usan todos los slices: reloj, errores, base de datos, formato de dinero y
fechas, harness de escenarios y de contrato, cliente web, tokens.

**⚠️ CRITICAL**: ninguna historia empieza antes de terminar esta fase.

- [x] T012 🛑 Confirmar con el usuario el carril para agregar a `DESIGN.md` los tokens de grupo y advertencia de research R12. Confirmado el 2026-11-23: dentro de la 001, en T013
- [ ] T013 Agregar a `DESIGN.md` los 8 tokens de research R12 (`group-needs`, `group-needs-container`, `group-wants`, `group-wants-container`, `group-savings`, `group-savings-container`, `warning`, `warning-container`), corregir el token `primary` de `#000000` a `#0F172A` para que coincida con el texto de `DESIGN.md` (Slate 900) y verificar `npx @google/design.md lint DESIGN.md` con 0 errores y 0 avisos; commit propio `docs(design): tokens de grupo y advertencia`
- [ ] T014 Generar `apps/web/src/styles/tokens.css` con `npx @google/design.md export --format css-tailwind DESIGN.md` (script `design:tokens`) e importarlo desde `apps/web/src/styles/index.css` junto a Tailwind
- [ ] T015 [P] Escribir en rojo `apps/api/src/clock/clock.spec.ts` (`SystemClock` devuelve la fecha local `YYYY-MM-DD` en `APP_TIMEZONE`; 23:30 en Santiago no salta al día siguiente) y luego implementar `apps/api/src/clock/clock.ts` y `apps/api/src/clock/clock.module.ts` (interfaz `Clock`, `SystemClock`, token de inyección), según research R1
- [ ] T016 [P] Escribir en rojo `apps/api/src/common/domain-error.filter.spec.ts` y luego implementar `apps/api/src/common/domain-error.ts` (`DomainError(code, message, kind)`) y `apps/api/src/common/domain-error.filter.ts` (respuesta `{ statusCode, code, message }`: validación 422, conflicto 409, no encontrado 404), con los códigos de `Error.code` en `contracts/openapi.yaml`, según research R11
- [ ] T017 [P] Implementar la validación de entorno en `apps/api/src/config/env.ts` con `@nestjs/config` (falla al arrancar si falta `MONGODB_URI` o `APP_TIMEZONE`)
- [ ] T018 Implementar `apps/api/src/db/database.module.ts` (conexión por `MONGODB_URI`, `mongoose.set('runValidators', true)` global) y `apps/api/src/db/index-check.ts` (al arrancar, falla si falta un índice único declarado), con su test en rojo primero en `apps/api/test/integration/index-check.spec.ts` contra `MongoMemoryReplSet`
- [ ] T019 Implementar el harness de escenarios: `apps/api/test/acceptance/support/world.ts` (Nest en memoria con `Test.createTestingModule`, `Clock` reemplazado por `FixedClock`, agente supertest y mapa nombre → id de cuentas, categorías y ciclos), `apps/api/test/acceptance/support/hooks.ts` (`BeforeAll` con `MongoMemoryReplSet`, `Before` que limpia la base, `AfterAll` que la detiene), `apps/api/test/acceptance/support/parse.ts` (helpers solo de test, sin reglas de dominio: `isoFromDmy("28-11-2026")` → `"2026-11-28"`; `amountFromText("$1.454.010")` → `1454010`, quita no dígitos y conserva el `-` inicial; `parseCycleRange("28-11-2026 → 28-12-2026 (estimado)")` → inicio, fin y si es estimado, para comparar con `startDate`, `expectedNextDate` o `endDate` y `status` de la API) y `apps/api/test/acceptance/steps/common.steps.ts` (`hoy es {fecha}`; `se rechaza con el mensaje {texto}`)
- [ ] T020 Implementar el harness de contrato: `apps/api/test/contract/contract-helper.ts` (carga `specs/001-transacciones/contracts/openapi.yaml` con `yaml`, compila validadores `ajv` por operación y código de estado, lee el documento de Nest) y `apps/api/test/contract/operations.contract.spec.ts` (toda operación del documento de Nest existe en el contrato con los mismos códigos de estado), según research R9
- [ ] T021 Implementar el OpenAPI de Nest en `apps/api/src/openapi/openapi.ts` (`DocumentBuilder`, servido en `/api/docs-json`) y `apps/api/src/openapi/export.ts` (escribe `packages/shared/openapi.json`); el script raíz `contract:types` corre el export y `openapi-typescript` hacia `packages/shared/src/api/schema.d.ts`
- [ ] T022 [P] Implementar la base de la web: `apps/web/src/api/client.ts` (`openapi-fetch` con `VITE_API_URL`, tipado con `@finanzas/shared`), `apps/web/src/components/ErrorBanner.tsx` (muestra `message` del error de la API, estilo de alerta de DESIGN.md §7 con tokens) con su test en rojo primero en `apps/web/src/components/ErrorBanner.test.tsx`, y el layout de `apps/web/src/App.tsx` según DESIGN.md › Layout & Spacing

**Checkpoint**: base lista; `pnpm test`, `pnpm lint` y `pnpm typecheck` en verde. Commit `chore(001): base del monorepo`.

---

## Phase 3: User Story 1 - Abrir el primer ciclo con el sueldo (Priority: P1) 🎯 MVP

**Goal**: crear la cuenta del sueldo, registrar el abono y ver el ciclo abierto con su rango (abono → próximo abono estimado); corregir el sueldo del primer ciclo.

**Independent Test**: con la app vacía, crear una cuenta, registrar un sueldo y ver un ciclo abierto con su rango de fechas, el sueldo y el saldo de la cuenta actualizado.

### Acceptance (BDD) for User Story 1 — escribir primero, deben fallar

- [ ] T023 [US1] Crear `specs/001-transacciones/features/001-US1-abrir-ciclo.feature` con `# language: es`, `@001-US1` y la `Característica` de US1
- [ ] T024 [US1] Escenario `@001-US1-E1` (crear cuenta con saldo inicial $250.000) en `specs/001-transacciones/features/001-US1-abrir-ciclo.feature`
- [ ] T025 [US1] Escenario `@001-US1-E2` (sueldo $1.500.000 abre el ciclo `28-11-2026 → 28-12-2026 (estimado)`) en `specs/001-transacciones/features/001-US1-abrir-ciclo.feature`
- [ ] T026 [US1] Escenario `@001-US1-E3` (monto `"1500000,50"` rechazado) en `specs/001-transacciones/features/001-US1-abrir-ciclo.feature`
- [ ] T027 [US1] Escenario `@001-US1-E4` (monto $0 rechazado) en `specs/001-transacciones/features/001-US1-abrir-ciclo.feature`
- [ ] T028 [US1] Escenario `@001-US1-E5` (sueldo con fecha futura rechazado) en `specs/001-transacciones/features/001-US1-abrir-ciclo.feature`
- [ ] T029 [US1] Escenario `@001-US1-E6` (31-01-2027 mensual estima 28-02-2027) en `specs/001-transacciones/features/001-US1-abrir-ciclo.feature`
- [ ] T030 [US1] Escenario `@001-US1-E7` (quincenal: 13-11-2026 estima 28-11-2026) en `specs/001-transacciones/features/001-US1-abrir-ciclo.feature`
- [ ] T031 [US1] Escenario `@001-US1-E8` (editar monto del sueldo a $1.480.000) en `specs/001-transacciones/features/001-US1-abrir-ciclo.feature`
- [ ] T032 [US1] Escenario `@001-US1-E9` (cambiar fecha del sueldo del primer ciclo a 27-11-2026) en `specs/001-transacciones/features/001-US1-abrir-ciclo.feature`
- [ ] T033 [US1] Escenario `@001-US1-E10` (cambio de fecha rechazado por transacciones anteriores) en `specs/001-transacciones/features/001-US1-abrir-ciclo.feature`
- [ ] T034 [US1] Escenario `@001-US1-E11` (nombre de cuenta duplicado rechazado) en `specs/001-transacciones/features/001-US1-abrir-ciclo.feature`
- [ ] T035 [US1] Escenario `@001-US1-E12` (renombrar "Cuenta Vista Demo" a "Cuenta Sueldo Demo") en `specs/001-transacciones/features/001-US1-abrir-ciclo.feature`
- [ ] T036 [US1] Escenario `@001-US1-E13` (borrar "Cuenta Ahorro Demo" sin transacciones) en `specs/001-transacciones/features/001-US1-abrir-ciclo.feature`
- [ ] T037 [US1] Escenario `@001-US1-E14` (semanal: 06-11-2026 estima 13-11-2026) en `specs/001-transacciones/features/001-US1-abrir-ciclo.feature`
- [ ] T038 [US1] Escenario `@001-US1-E15` (borrar cuenta con 1 transacción rechazado) en `specs/001-transacciones/features/001-US1-abrir-ciclo.feature`
- [ ] T039 [P] [US1] Steps de cuentas en `apps/api/test/acceptance/steps/accounts.steps.ts` (crear cuenta, existe cuenta con saldo, el saldo de la cuenta es, la renombro, la borro, intento borrarla, desaparece de la lista, la cuenta sigue existiendo, hay una sola cuenta)
- [ ] T040 [P] [US1] Steps de ciclo y sueldo en `apps/api/test/acceptance/steps/cycle.steps.ts` (registro un sueldo, hay un único ciclo abierto que se muestra como, el sueldo del ciclo es, cambio el monto o la fecha del sueldo, no se abre ningún ciclo); el step de US1-E10 que crea un gasto previo inserta el dato con el helper de fixtures `apps/api/test/acceptance/support/fixtures.ts`, porque el alta de gastos llega en US3
- [ ] T041 [US1] Correr `pnpm --filter api test:acceptance -- --tags @001-US1` y confirmar que los 15 escenarios fallan por falta de funcionalidad (404 o comportamiento ausente), no por compilación, sobre `specs/001-transacciones/features/001-US1-abrir-ciclo.feature`

**🛑 Parada 1 (US1)**: mostrar el `.feature`, el escenario de spec.md que cubre cada uno y la salida en rojo. Esperar "sigue". Commit `test(US1): escenarios en rojo`.

### Unit tests (TDD) for User Story 1 — rojo antes de cada implementación

- [ ] T042 [P] [US1] Test en rojo de `isIsoDate`, `compareIsoDates` y `addDays` en `apps/api/src/domain/dates.spec.ts` (cruce de mes y de año bisiesto), según research R1
- [ ] T043 [P] [US1] Test en rojo de `isValidAmount`, `parseClpInput` y `formatClp` en `packages/shared/src/money/money.test.ts` (`isValidAmount`: rechaza 0, negativos, decimales y no números; `parseClpInput`: `"1.500.000"` → 1500000, `"$45.990"` → 45990, `"1500000,50"` → error; `formatClp`: `1454010` → `$1.454.010`, `-45990` → `-$45.990`), según research R3
- [ ] T044 [P] [US1] Test en rojo de `formatDate` y `formatCycleRange` en `packages/shared/src/dates/dates.test.ts` (`28-11-2026`; `28-11-2026 → 28-12-2026 (estimado)` si está abierto, `28-11-2026 → 27-12-2026` si está cerrado o reabierto), según spec FR-011 y FR-024
- [ ] T045 [P] [US1] Test en rojo de `normalizeName` en `apps/api/src/domain/names.spec.ts` (trim + minúsculas es-CL; `"Supermercado"` y `"supermercado "` coinciden), según research R7
- [ ] T046 [P] [US1] Test en rojo de `nextExpectedDate` en `apps/api/src/domain/cycle.spec.ts` (mensual 28-11 → 28-12, 31-01-2027 → 28-02-2027, 31-03 → 30-04; quincenal +15; semanal +7), según research R2 y spec FR-010
- [ ] T047 [US1] Test en rojo de `decideSalaryRegistration`, caso sin ciclo abierto, en `apps/api/src/domain/cycle.spec.ts` (abre un ciclo con `startDate` = fecha y `expectedNextDate`; rechaza `INVALID_AMOUNT` y `DATE_IN_FUTURE`), según spec FR-008, FR-021 y FR-022
- [ ] T048 [US1] Test en rojo de `decideSalaryEdit` en `apps/api/src/domain/cycle.spec.ts` (monto y cuenta editables en el ciclo abierto; fecha editable solo en el primer ciclo, sin transacciones anteriores a la fecha nueva → `TRANSACTIONS_BEFORE_DATE`; recalcula `expectedNextDate`), según spec FR-025 y FR-026
- [ ] T049 [P] [US1] Test en rojo de `signedAmountFor` y `computeBalance` para cuentas con saldo inicial y sueldos en `apps/api/src/domain/balance.spec.ts`, según spec FR-002
- [ ] T050 [P] [US1] Test en rojo de `cycleTotals` (sueldo; gastos e ingresos en 0 sin transacciones) en `apps/api/src/domain/cycle.spec.ts`
- [ ] T051 [P] [US1] Test de integración en rojo en `apps/api/test/integration/integrity.spec.ts`: borrar una cuenta con transacciones responde `HAS_TRANSACTIONS` con el conteo y sin transacciones se borra (constitución: integridad entre colecciones con test)

### Implementation for User Story 1

- [ ] T052 [P] [US1] Implementar `apps/api/src/domain/dates.ts`, `packages/shared/src/money/index.ts` y `packages/shared/src/dates/index.ts` hasta pasar sus tests
- [ ] T053 [P] [US1] Implementar `normalizeName` en `apps/api/src/domain/names.ts` hasta pasar su test
- [ ] T054 [US1] Implementar `nextExpectedDate`, `decideSalaryRegistration` (caso de apertura), `decideSalaryEdit` y `cycleTotals` en `apps/api/src/domain/cycle.ts` hasta pasar sus tests
- [ ] T055 [P] [US1] Implementar `signedAmountFor` y `computeBalance` (sueldo) en `apps/api/src/domain/balance.ts` hasta pasar su test
- [ ] T056 [P] [US1] Crear el schema `apps/api/src/db/schemas/account.schema.ts` según data-model.md `accounts.name`, `accounts.normalizedName` (índice único), `accounts.initialBalance` y `accounts.currency`
- [ ] T057 [P] [US1] Crear el schema `apps/api/src/db/schemas/cycle.schema.ts` según data-model.md `cycles.startDate` (índice único), `cycles.period`, `cycles.expectedNextDate`, `cycles.endDate`, `cycles.status` (índices únicos parciales `open` y `reopened`), `cycles.salaryTransactionId` y `cycles.history` con `CycleEvent.type`, `CycleEvent.date` y `CycleEvent.reason`
- [ ] T058 [P] [US1] Crear el schema `apps/api/src/db/schemas/transaction.schema.ts` según data-model.md `transactions.type`, `transactions.amount` (validador entero > 0), `transactions.currency`, `transactions.date`, `transactions.cycleId`, `transactions.accountId`, `transactions.categoryId`, `transactions.group`, `transactions.fromAccountId`, `transactions.toAccountId` y `transactions.note`, con sus índices; registrar los tres schemas en `apps/api/src/db/database.module.ts`
- [ ] T059 [US1] Implementar `apps/api/src/accounts/accounts.service.ts` (crear con `normalizeName`; nombre duplicado → `DUPLICATE_NAME`; listar con saldo por agregación + `computeBalance` y `transactionCount`; renombrar (`@001-US1-E12`); borrar solo sin transacciones, contando `accountId`; con transacciones → `HAS_TRANSACTIONS` con el conteo (`@001-US1-E13`, `@001-US1-E15`)), según data-model.md `accounts.name` y research R8
- [ ] T060 [US1] Implementar `apps/api/src/accounts/accounts.controller.ts` y `apps/api/src/accounts/dto/` (`GET /accounts`, `POST /accounts`, `PATCH /accounts/{id}`, `DELETE /accounts/{id}`) con decoradores de swagger según `contracts/openapi.yaml` (`Account`, `CreateAccount`, `RenameAccount`)
- [ ] T061 [US1] Implementar `apps/api/src/cycles/cycles.service.ts`: `registerSalary` (caso sin ciclo abierto: crea sueldo y ciclo en una transacción de Mongo), `getOpen`, `get`, `list` (con `cycleTotals`) y `editSalary` (usa `decideSalaryEdit`; recalcula `startDate` y `expectedNextDate`), con "hoy" desde `Clock`
- [ ] T062 [US1] Implementar `apps/api/src/cycles/cycles.controller.ts` (`GET /cycles`, `GET /cycles/open`, `GET /cycles/{id}`) y `apps/api/src/cycles/salaries.controller.ts` (`POST /salaries`, `PATCH /salaries/{id}`) con DTOs en `apps/api/src/cycles/dto/` según `contracts/openapi.yaml` (`Cycle`, `RegisterSalary`, `SalaryRegistered`, `EditSalary`); los montos que no son enteros mayores que 0 responden `INVALID_AMOUNT` con el mensaje de spec FR-021
- [ ] T063 [P] [US1] Test de contrato en `apps/api/test/contract/us1.contract.spec.ts`: respuestas de `listAccounts`, `createAccount`, `renameAccount`, `deleteAccount` (204 y 409), `registerSalary`, `editSalary`, `getOpenCycle`, `getCycle` y `listCycles` validan contra `contracts/openapi.yaml`
- [ ] T064 [P] [US1] Test en rojo de `apps/web/src/components/MoneyInput.test.tsx` (prefijo `$` fijo; formatea miles mientras se escribe; rechaza decimales con el mensaje de FR-021) y luego implementar `apps/web/src/components/MoneyInput.tsx` con `parseClpInput`, según DESIGN.md §6
- [ ] T065 [P] [US1] Test en rojo de `apps/web/src/components/CycleRange.test.tsx` (muestra `formatCycleRange`; nunca nombra un mes) y luego implementar `apps/web/src/components/CycleRange.tsx`
- [ ] T066 [US1] Test en rojo de `apps/web/src/features/accounts/AccountsPanel.test.tsx` y luego implementar `apps/web/src/features/accounts/AccountsPanel.tsx` (crear, renombrar y borrar cuentas, y listar saldos con `formatClp`, montos alineados a la derecha con cifras tabulares)
- [ ] T067 [US1] Test en rojo de `apps/web/src/features/cycle/SalaryForm.test.tsx` y `apps/web/src/features/cycle/CycleHeader.test.tsx`; luego implementar `apps/web/src/features/cycle/SalaryForm.tsx` (monto, fecha, cuenta, periodo; editar el sueldo del ciclo abierto) y `apps/web/src/features/cycle/CycleHeader.tsx` (rango y sueldo en `display-currency`), y montarlos en `apps/web/src/App.tsx`
- [ ] T068 [US1] Correr `pnpm contract:types`, `pnpm --filter api test:acceptance -- --tags @001-US1` (15 en verde), `pnpm test`, `pnpm test:coverage`, `pnpm lint` y `pnpm typecheck` (scripts de `package.json` en la raíz); con `pnpm dev`, cronometrar a mano SC-002 (desde la app vacía, crear cuenta y registrar sueldo; meta < 2 min) y anotar el tiempo en `specs/001-transacciones/quickstart.md` §6

**🛑 Parada 2 (US1)**: escenarios `@001-US1` en verde, suite completa en verde, cobertura del dominio, contrato, lint, typecheck y la prueba a mano de quickstart.md §4 (US1). Esperar "sigue". Commit `feat(US1): abrir el primer ciclo con el sueldo`.

---

## Phase 4: User Story 2 - Organizar categorías por grupo (Priority: P2)

**Goal**: crear, renombrar, cambiar de grupo y borrar categorías; cada una en exactamente un grupo.

**Independent Test**: crear, renombrar, cambiar de grupo y borrar categorías, y verlas listadas bajo su grupo, sin necesidad de un ciclo abierto.

### Acceptance (BDD) for User Story 2 — escribir primero, deben fallar

- [ ] T069 [US2] Crear `specs/001-transacciones/features/001-US2-categorias.feature` con `# language: es`, `@001-US2` y la `Característica` de US2
- [ ] T070 [US2] Escenario `@001-US2-E1` (crear "Supermercado" en necesidades) en `specs/001-transacciones/features/001-US2-categorias.feature`
- [ ] T071 [US2] Escenario `@001-US2-E2` (crear sin grupo rechazado) en `specs/001-transacciones/features/001-US2-categorias.feature`
- [ ] T072 [US2] Escenario `@001-US2-E3` (nombre duplicado `"supermercado "` rechazado) en `specs/001-transacciones/features/001-US2-categorias.feature`
- [ ] T073 [US2] Escenario `@001-US2-E4` ("Delivery" pasa de necesidades a deseos) en `specs/001-transacciones/features/001-US2-categorias.feature`
- [ ] T074 [US2] Escenario `@001-US2-E5` (borrar "Gimnasio" sin transacciones) en `specs/001-transacciones/features/001-US2-categorias.feature`
- [ ] T075 [US2] Escenario `@001-US2-E6` (renombrar "Fondo de emergencia") en `specs/001-transacciones/features/001-US2-categorias.feature`
- [ ] T076 [P] [US2] Steps de categorías en `apps/api/test/acceptance/steps/categories.steps.ts` (crear con o sin grupo, aparece listada bajo, cambiar de grupo, renombrar, borrar, desaparece de la lista)
- [ ] T077 [US2] Correr `pnpm --filter api test:acceptance -- --tags @001-US2` y confirmar que los 6 escenarios fallan por falta de funcionalidad, sobre `specs/001-transacciones/features/001-US2-categorias.feature`

**🛑 Parada 1 (US2)**: `.feature`, escenarios de spec.md y salida en rojo. Esperar "sigue". Commit `test(US2): escenarios en rojo`.

### Unit tests (TDD) for User Story 2

- [ ] T078 [P] [US2] Test en rojo de `validateCategoryInput` en `apps/api/src/domain/categories.spec.ts` (nombre obligatorio tras trim → `NAME_REQUIRED`; grupo ausente o fuera de `needs`/`wants`/`savings` → `GROUP_REQUIRED` con el mensaje de `@001-US2-E2`), según data-model.md `categories.name` y `categories.group`

### Implementation for User Story 2

- [ ] T079 [US2] Implementar `validateCategoryInput` en `apps/api/src/domain/categories.ts` hasta pasar su test
- [ ] T080 [P] [US2] Crear el schema `apps/api/src/db/schemas/category.schema.ts` según data-model.md `categories.name`, `categories.normalizedName` (índice único) y `categories.group`; registrarlo en `apps/api/src/db/database.module.ts`
- [ ] T081 [US2] Implementar `apps/api/src/categories/categories.service.ts` (crear, listar con `transactionCount`, renombrar, cambiar grupo, borrar sin transacciones; duplicado → `DUPLICATE_NAME`); la propagación del grupo a los gastos del ciclo abierto llega en US4 con su escenario
- [ ] T082 [US2] Implementar `apps/api/src/categories/categories.controller.ts` y DTOs en `apps/api/src/categories/dto/` (`GET /categories`, `POST /categories`, `PATCH /categories/{id}`, `DELETE /categories/{id}`) según `contracts/openapi.yaml` (`Category`, `CreateCategory`, `UpdateCategory`)
- [ ] T083 [P] [US2] Test de contrato en `apps/api/test/contract/us2.contract.spec.ts`: respuestas de `listCategories`, `createCategory`, `updateCategory` y `deleteCategory` validan contra `contracts/openapi.yaml`
- [ ] T084 [P] [US2] Test en rojo de `apps/web/src/components/GroupPill.test.tsx` (texto Necesidades, Deseos o Ahorro; clase del token de su grupo) y luego implementar `apps/web/src/components/GroupPill.tsx` con los tokens `group-*` (DESIGN.md §7: pill de 24 px, `label-sm` en mayúsculas)
- [ ] T085 [US2] Test en rojo de `apps/web/src/features/categories/CategoriesPanel.test.tsx` y luego implementar `apps/web/src/features/categories/CategoriesPanel.tsx` (lista agrupada por grupo; crear, renombrar, cambiar de grupo, borrar; muestra el mensaje de la API en `ErrorBanner`) y montarlo en `apps/web/src/App.tsx`
- [ ] T086 [US2] Correr `pnpm contract:types`, los escenarios `@001-US2` (6 en verde), `pnpm test`, `pnpm test:coverage`, `pnpm lint` y `pnpm typecheck` (scripts de `package.json` en la raíz)

**🛑 Parada 2 (US2)**: escenarios `@001-US2` en verde, suite completa en verde (incluido US1), cobertura, contrato, lint, typecheck y prueba a mano (quickstart.md §4, US2). Esperar "sigue". Commit `feat(US2): categorías por grupo`.

---

## Phase 5: User Story 3 - Registrar gastos e ingresos en el ciclo abierto (Priority: P3)

**Goal**: registrar, editar y borrar gastos e ingresos en el ciclo abierto, con el saldo de la cuenta cuadrado; integridad al borrar cuentas y categorías.

**Independent Test**: con un ciclo abierto, una cuenta y una categoría, registrar, editar y borrar gastos, y ver la lista de transacciones del ciclo y el saldo de la cuenta cuadrar.

### Acceptance (BDD) for User Story 3 — escribir primero, deben fallar

- [ ] T087 [US3] Crear `specs/001-transacciones/features/001-US3-gastos-ingresos.feature` con `# language: es`, `@001-US3`, la `Característica` de US3 y `Antecedentes` con el contexto común de US3 de spec.md
- [ ] T088 [US3] Escenario `@001-US3-E1` (gasto $45.990 deja el saldo en $1.454.010) en `specs/001-transacciones/features/001-US3-gastos-ingresos.feature`
- [ ] T089 [US3] Escenario `@001-US3-E2` (gasto sin ciclo abierto rechazado) en `specs/001-transacciones/features/001-US3-gastos-ingresos.feature`
- [ ] T090 [US3] Escenario `@001-US3-E3` (fecha anterior al inicio del ciclo rechazada) en `specs/001-transacciones/features/001-US3-gastos-ingresos.feature`
- [ ] T091 [US3] Escenario `@001-US3-E4` (gasto sin categoría rechazado) en `specs/001-transacciones/features/001-US3-gastos-ingresos.feature`
- [ ] T092 [US3] Escenario `@001-US3-E5` (editar monto a $52.300) en `specs/001-transacciones/features/001-US3-gastos-ingresos.feature`
- [ ] T093 [US3] Escenario `@001-US3-E6` (borrar gasto devuelve el saldo) en `specs/001-transacciones/features/001-US3-gastos-ingresos.feature`
- [ ] T094 [US3] Escenario `@001-US3-E7` (borrar categoría con 1 transacción rechazado) en `specs/001-transacciones/features/001-US3-gastos-ingresos.feature`
- [ ] T095 [US3] Escenario `@001-US3-E8` (gasto con fecha futura rechazado) en `specs/001-transacciones/features/001-US3-gastos-ingresos.feature`
- [ ] T096 [US3] Escenario `@001-US3-E9` (ingreso $35.000 sube el saldo sin cambiar el sueldo) en `specs/001-transacciones/features/001-US3-gastos-ingresos.feature`
- [ ] T097 [US3] Escenario `@001-US3-E10` (ingreso con categoría rechazado) en `specs/001-transacciones/features/001-US3-gastos-ingresos.feature`
- [ ] T098 [US3] Escenario `@001-US3-E11` (editar ingreso a $40.000: saldo $1.540.000, sueldo sin cambio) en `specs/001-transacciones/features/001-US3-gastos-ingresos.feature`
- [ ] T099 [US3] Escenario `@001-US3-E12` (borrar ingreso devuelve el saldo) en `specs/001-transacciones/features/001-US3-gastos-ingresos.feature`
- [ ] T100 [P] [US3] Steps de transacciones en `apps/api/test/acceptance/steps/transactions.steps.ts` (registro un gasto o un ingreso, cambio su monto, lo borro, aparece en las transacciones del ciclo, no se guarda); reemplazar en `apps/api/test/acceptance/support/fixtures.ts` el gasto insertado directo de US1-E10 por el alta vía API y verificar que `@001-US1` sigue en verde
- [ ] T101 [US3] Correr los escenarios `@001-US3` y confirmar que los 12 fallan por falta de funcionalidad, sobre `specs/001-transacciones/features/001-US3-gastos-ingresos.feature`

**🛑 Parada 1 (US3)**: `.feature`, escenarios de spec.md y salida en rojo. Esperar "sigue". Commit `test(US3): escenarios en rojo`.

### Unit tests (TDD) for User Story 3

- [ ] T102 [P] [US3] Test en rojo de `validateTransactionInput` para `expense` e `income` en `apps/api/src/domain/transactions.spec.ts` (gasto sin categoría → `CATEGORY_REQUIRED`; ingreso con categoría → `INCOME_HAS_NO_CATEGORY`; monto inválido → `INVALID_AMOUNT`), según data-model.md `transactions.categoryId` y `transactions.amount`
- [ ] T103 [US3] Test en rojo de `resolveCycleForDate` con solo un ciclo abierto en `apps/api/src/domain/cycle.spec.ts` (sin ciclo → `NO_OPEN_CYCLE`; antes del inicio → `DATE_BEFORE_OPEN_CYCLE` con la fecha de inicio en el mensaje; después de hoy → `DATE_IN_FUTURE`; ciclo abierto cuya fecha estimada ya pasó sin abono acepta fechas posteriores a la estimada, caso borde de spec.md), según spec FR-018 y FR-022
- [ ] T104 [US3] Test en rojo de `assertTransactionEditable` (ciclo `open` permite; el resto se cubre en US4) en `apps/api/src/domain/cycle.spec.ts`
- [ ] T105 [P] [US3] Test en rojo de `signedAmountFor` para `expense` (resta) e `income` (suma) y de `cycleTotals` con gastos e ingresos en `apps/api/src/domain/balance.spec.ts` y `apps/api/src/domain/cycle.spec.ts`
- [ ] T106 [P] [US3] Test de integración en rojo en `apps/api/test/integration/integrity.spec.ts`: agregar el caso de categorías: borrar una categoría con transacciones responde `HAS_TRANSACTIONS` con el conteo y sin transacciones se borra

### Implementation for User Story 3

- [ ] T107 [US3] Implementar `validateTransactionInput` (expense, income) en `apps/api/src/domain/transactions.ts` y `resolveCycleForDate`, `assertTransactionEditable` y la extensión de `cycleTotals` en `apps/api/src/domain/cycle.ts`, y la extensión de `signedAmountFor` en `apps/api/src/domain/balance.ts`, hasta pasar sus tests
- [ ] T108 [US3] Implementar `apps/api/src/transactions/transactions.service.ts` para `expense` e `income`: alta con `cycleId` resuelto por fecha, `group` copiado de la categoría (data-model.md `transactions.group`), edición y borrado de gastos e ingresos solo en un ciclo editable (`@001-US3-E5`, `E6`, `E12`, `E13`); borrar un sueldo → `SALARY_NOT_DELETABLE`
- [ ] T109 [US3] Implementar `apps/api/src/transactions/transactions.controller.ts` y DTOs en `apps/api/src/transactions/dto/` (`POST /transactions`, `PATCH /transactions/{id}`, `DELETE /transactions/{id}`) y `GET /cycles/{id}/transactions` en `apps/api/src/cycles/cycles.controller.ts`, según `contracts/openapi.yaml` (`Transaction`, `CreateTransaction`, `UpdateTransaction`)
- [ ] T110 [US3] Agregar el conteo de transacciones en el borrado de `apps/api/src/categories/categories.service.ts` (`@001-US3-E7`), hasta pasar `apps/api/test/integration/integrity.spec.ts`
- [ ] T111 [P] [US3] Test de contrato en `apps/api/test/contract/us3.contract.spec.ts`: respuestas de `createTransaction`, `updateTransaction`, `deleteTransaction`, `listCycleTransactions` validan contra `contracts/openapi.yaml`
- [ ] T112 [US3] Test en rojo de `apps/web/src/features/transactions/TransactionForm.test.tsx` y luego implementar `apps/web/src/features/transactions/TransactionForm.tsx` (modo gasto con categoría y cuenta; modo ingreso sin categoría; nota opcional; `MoneyInput`; errores en `ErrorBanner`)
- [ ] T113 [US3] Test en rojo de `apps/web/src/features/transactions/TransactionList.test.tsx` y luego implementar `apps/web/src/features/transactions/TransactionList.tsx` (columnas de DESIGN.md §4: fecha, detalle, categoría, `GroupPill`, monto a la derecha con cifras tabulares; editar y borrar) y montarlos en `apps/web/src/App.tsx`
- [ ] T114 [US3] Correr `pnpm contract:types`, los escenarios `@001-US3` (12 en verde), `pnpm test`, `pnpm test:coverage`, `pnpm lint` y `pnpm typecheck` (scripts de `package.json` en la raíz); con `pnpm dev`, cronometrar a mano SC-001 (registrar un gasto con ciclo abierto; meta < 20 s) y anotar el tiempo en `specs/001-transacciones/quickstart.md` §6

**🛑 Parada 2 (US3)**: escenarios `@001-US3` en verde, suite completa en verde (US1 y US2 incluidos), cobertura, contrato, lint, typecheck y prueba a mano (quickstart.md §4, US3). Esperar "sigue". Commit `feat(US3): gastos e ingresos`.

---

## Phase 6: User Story 4 - Cerrar el ciclo con el siguiente sueldo (Priority: P4)

**Goal**: el siguiente sueldo cierra el ciclo y abre el nuevo en una sola operación; el cerrado no se edita; deshacer abono con motivo; el cambio de grupo no altera ciclos cerrados.

**Independent Test**: con un ciclo abierto y algunos gastos, registrar el siguiente sueldo y ver el ciclo anterior cerrado con su rango real, el nuevo abierto, y que el cerrado no acepta cambios.

### Acceptance (BDD) for User Story 4 — escribir primero, deben fallar

- [ ] T115 [US4] Crear `specs/001-transacciones/features/001-US4-cerrar-ciclo.feature` con `# language: es`, `@001-US4`, la `Característica` de US4 y `Antecedentes` con el contexto común de US4 de spec.md
- [ ] T116 [US4] Escenario `@001-US4-E1` (sueldo $1.520.000 cierra `28-11-2026 → 27-12-2026` con gastos por $165.990 y abre el nuevo) en `specs/001-transacciones/features/001-US4-cerrar-ciclo.feature`
- [ ] T117 [US4] Escenario `@001-US4-E2` (gasto del 27-12-2026 pasa al ciclo nuevo) en `specs/001-transacciones/features/001-US4-cerrar-ciclo.feature`
- [ ] T118 [US4] Escenario `@001-US4-E3` (sueldo con fecha igual al inicio rechazado) en `specs/001-transacciones/features/001-US4-cerrar-ciclo.feature`
- [ ] T119 [US4] Escenario `@001-US4-E4` (editar gasto de ciclo cerrado rechazado) en `specs/001-transacciones/features/001-US4-cerrar-ciclo.feature`
- [ ] T120 [US4] Escenario `@001-US4-E5` (cambio de grupo no altera el ciclo cerrado) en `specs/001-transacciones/features/001-US4-cerrar-ciclo.feature`
- [ ] T121 [US4] Escenario `@001-US4-E6` (deshacer abono con motivo deja el ciclo anterior abierto con gastos por $174.490) en `specs/001-transacciones/features/001-US4-cerrar-ciclo.feature`
- [ ] T122 [US4] Escenario `@001-US4-E7` (deshacer abono sin motivo rechazado) en `specs/001-transacciones/features/001-US4-cerrar-ciclo.feature`
- [ ] T123 [US4] Escenario `@001-US4-E8` (cambiar la fecha del sueldo de un ciclo no primero rechazado) en `specs/001-transacciones/features/001-US4-cerrar-ciclo.feature`
- [ ] T124 [US4] Escenario `@001-US4-E9` (deshacer abono con un ciclo reabierto rechazado) en `specs/001-transacciones/features/001-US4-cerrar-ciclo.feature`
- [ ] T125 [P] [US4] Steps de cierre en `apps/api/test/acceptance/steps/cycle.steps.ts` (el ciclo anterior queda cerrado y se muestra como, gastos por, deshago ese abono con el motivo, el historial del ciclo registra, los gastos de X siguen contando en); el estado "ciclo reabierto" de US4-E9 se prepara con `apps/api/test/acceptance/support/fixtures.ts` hasta que US5 traiga el endpoint
- [ ] T126 [US4] Correr los escenarios `@001-US4` y confirmar que los 9 fallan por falta de funcionalidad, sobre `specs/001-transacciones/features/001-US4-cerrar-ciclo.feature`

**🛑 Parada 1 (US4)**: `.feature`, escenarios de spec.md y salida en rojo. Esperar "sigue". Commit `test(US4): escenarios en rojo`.

### Unit tests (TDD) for User Story 4

- [ ] T127 [US4] Test en rojo de `decideSalaryRegistration`, caso con ciclo abierto, en `apps/api/src/domain/cycle.spec.ts` (fecha ≤ inicio → `SALARY_DATE_NOT_AFTER_CYCLE_START`; cierra con `endDate` = fecha nueva; mueve las transacciones con `date ≥` fecha nueva), según spec FR-008, FR-012 y FR-013 y data-model.md `cycles.endDate` y `cycles.status`
- [ ] T128 [US4] Test en rojo de `assertTransactionEditable` con ciclo `closed` → `CYCLE_CLOSED` (mensaje de `@001-US4-E4`) en `apps/api/src/domain/cycle.spec.ts`
- [ ] T129 [US4] Test en rojo de `decideSalaryEdit` con un ciclo que no es el primero: cambiar la fecha → `SALARY_DATE_LOCKED` (mensaje de `@001-US4-E8`), en `apps/api/src/domain/cycle.spec.ts`
- [ ] T130 [US4] Test en rojo de `decideUndoSalary` en `apps/api/src/domain/cycle.spec.ts` (sin motivo → `REASON_REQUIRED`; sin ciclo anterior → `NO_PREVIOUS_CYCLE`; con ciclo reabierto → `REOPENED_CYCLE_EXISTS`; si no, el anterior vuelve a `open` con `endDate` null y evento `salary-undone`), según spec FR-027 y data-model.md `CycleEvent.type` y `CycleEvent.reason`
- [ ] T131 [P] [US4] Test de integración en rojo en `apps/api/test/integration/cycle-transitions.spec.ts`: cerrar con sueldo nuevo y deshacer abono son atómicos (si una escritura falla dentro de la transacción, no queda ningún cambio) y nunca hay dos ciclos `open`
- [ ] T132 [P] [US4] Test de integración en rojo en `apps/api/test/integration/category-regroup.spec.ts`: cambiar el grupo de una categoría actualiza `transactions.group` solo en los gastos del ciclo `open`, según research R6 y data-model.md `transactions.group`

### Implementation for User Story 4

- [ ] T133 [US4] Extender `decideSalaryRegistration`, `assertTransactionEditable` y `decideSalaryEdit` e implementar `decideUndoSalary` en `apps/api/src/domain/cycle.ts` hasta pasar sus tests
- [ ] T134 [US4] Extender `registerSalary` en `apps/api/src/cycles/cycles.service.ts` para el caso de cierre (cerrar el actual, crear el nuevo y mover transacciones en una transacción de Mongo, en ese orden) e implementar `undoSalary` (borrar el ciclo abierto y su sueldo, devolver transacciones, reabrir el anterior y registrar el evento, en una transacción), según research R5
- [ ] T135 [US4] Agregar `POST /cycles/{id}/undo-salary` en `apps/api/src/cycles/cycles.controller.ts` con el DTO `Reason` en `apps/api/src/cycles/dto/reason.dto.ts` (`reason` opcional en el DTO: sin motivo, el dominio responde `REASON_REQUIRED`, `@001-US4-E7`), según `contracts/openapi.yaml`
- [ ] T136 [US4] Agregar en `apps/api/src/categories/categories.service.ts` la propagación del cambio de grupo a los gastos del ciclo abierto, en una transacción de Mongo, hasta pasar `apps/api/test/integration/category-regroup.spec.ts`
- [ ] T137 [P] [US4] Test de contrato en `apps/api/test/contract/us4.contract.spec.ts`: `registerSalary` con cierre (`closedCycle` no nulo) y `undoSalary` validan contra `contracts/openapi.yaml`
- [ ] T138 [US4] Test en rojo de `apps/web/src/features/cycle/CycleSelector.test.tsx` y luego implementar `apps/web/src/features/cycle/CycleSelector.tsx` (chips con el rango de cada ciclo, con scroll horizontal en móvil según DESIGN.md › Layout; ver un ciclo cerrado en solo lectura)
- [ ] T139 [US4] Test en rojo de `apps/web/src/features/cycle/UndoSalaryDialog.test.tsx` y luego implementar `apps/web/src/features/cycle/UndoSalaryDialog.tsx` (motivo obligatorio); ajustar `apps/web/src/features/cycle/SalaryForm.tsx` para mostrar que registrar un sueldo cierra el ciclo actual, y `apps/web/src/features/transactions/TransactionList.tsx` para desactivar la edición en ciclos cerrados
- [ ] T140 [US4] Correr `pnpm contract:types`, los escenarios `@001-US4` (9 en verde), `pnpm test`, `pnpm test:coverage`, `pnpm lint` y `pnpm typecheck` (scripts de `package.json` en la raíz)

**🛑 Parada 2 (US4)**: escenarios `@001-US4` en verde, suite completa en verde (US1 a US3 incluidos), cobertura, contrato, lint, typecheck y prueba a mano (quickstart.md §4, US4). Esperar "sigue". Commit `feat(US4): cerrar el ciclo con el siguiente sueldo`.

---

## Phase 7: User Story 5 - Reabrir un ciclo cerrado con un motivo (Priority: P5)

**Goal**: reabrir un ciclo cerrado con motivo, corregirlo dentro de su rango y volver a cerrarlo; máximo un reabierto; el registro diario sigue en el ciclo abierto.

**Independent Test**: cerrar un ciclo, intentar editarlo (falla), reabrirlo con motivo, corregir un gasto, volver a cerrarlo y ver el motivo en su historial.

### Acceptance (BDD) for User Story 5 — escribir primero, deben fallar

- [ ] T141 [US5] Crear `specs/001-transacciones/features/001-US5-reabrir-ciclo.feature` con `# language: es`, `@001-US5`, la `Característica` de US5 y `Antecedentes` con el contexto común de US5 de spec.md
- [ ] T142 [US5] Escenario `@001-US5-E1` (reabrir sin motivo rechazado) en `specs/001-transacciones/features/001-US5-reabrir-ciclo.feature`
- [ ] T143 [US5] Escenario `@001-US5-E2` (reabrir con motivo y agregar $38.700: gastos por $204.690 e historial) en `specs/001-transacciones/features/001-US5-reabrir-ciclo.feature`
- [ ] T144 [US5] Escenario `@001-US5-E3` (fecha fuera del rango del reabierto rechazada) en `specs/001-transacciones/features/001-US5-reabrir-ciclo.feature`
- [ ] T145 [US5] Escenario `@001-US5-E4` (volver a cerrar con el mismo rango) en `specs/001-transacciones/features/001-US5-reabrir-ciclo.feature`
- [ ] T146 [US5] Escenario `@001-US5-E5` (segundo reabierto rechazado) en `specs/001-transacciones/features/001-US5-reabrir-ciclo.feature`
- [ ] T147 [US5] Escenario `@001-US5-E6` (gasto del 02-01-2027 va al ciclo abierto, no al reabierto) en `specs/001-transacciones/features/001-US5-reabrir-ciclo.feature`
- [ ] T148 [P] [US5] Steps de reapertura en `apps/api/test/acceptance/steps/reopen.steps.ts` (reabro el ciclo con o sin motivo, lo vuelvo a cerrar, su historial tiene la reapertura); reemplazar en `apps/api/test/acceptance/support/fixtures.ts` la preparación directa del ciclo reabierto de US4-E9 por el endpoint y verificar que `@001-US4` sigue en verde
- [ ] T149 [US5] Correr los escenarios `@001-US5` y confirmar que los 6 fallan por falta de funcionalidad, sobre `specs/001-transacciones/features/001-US5-reabrir-ciclo.feature`

**🛑 Parada 1 (US5)**: `.feature`, escenarios de spec.md y salida en rojo. Esperar "sigue". Commit `test(US5): escenarios en rojo`.

### Unit tests (TDD) for User Story 5

- [ ] T150 [US5] Test en rojo de `decideReopen` y `decideCloseReopened` en `apps/api/src/domain/cycle.spec.ts` (sin motivo → `REASON_REQUIRED`; ciclo no cerrado → `CYCLE_NOT_CLOSED`; ya hay reabierto → `REOPENED_CYCLE_EXISTS`; cerrar uno que no está reabierto → `CYCLE_NOT_REOPENED`; eventos `reopened` y `closed-again` con fecha de hoy), según spec FR-015 y data-model.md `cycles.status`, `CycleEvent.type`, `CycleEvent.date` y `CycleEvent.reason`
- [ ] T151 [US5] Test en rojo de `resolveCycleForDate` y `assertTransactionEditable` con un ciclo reabierto en `apps/api/src/domain/cycle.spec.ts` (fecha dentro del rango del reabierto → ese ciclo; fuera → `DATE_OUTSIDE_CYCLE` con el rango; fecha ≥ inicio del abierto → el abierto), según spec FR-016

### Implementation for User Story 5

- [ ] T152 [US5] Implementar `decideReopen` y `decideCloseReopened` y extender `resolveCycleForDate` y `assertTransactionEditable` en `apps/api/src/domain/cycle.ts` hasta pasar sus tests
- [ ] T153 [US5] Implementar `reopen` y `closeReopened` en `apps/api/src/cycles/cycles.service.ts` y `POST /cycles/{id}/reopen` y `POST /cycles/{id}/close` en `apps/api/src/cycles/cycles.controller.ts`, según `contracts/openapi.yaml` (reabrir sin motivo → `REASON_REQUIRED` desde el dominio, `@001-US5-E1`, con el mismo DTO `Reason`); el índice único parcial `reopened` de data-model.md `cycles.status` respalda la regla
- [ ] T154 [US5] Permitir en `apps/api/src/transactions/transactions.service.ts` altas, ediciones y bajas en el ciclo reabierto con `resolveCycleForDate`, y en `apps/api/src/cycles/cycles.service.ts` editar monto y cuenta del sueldo de un ciclo reabierto (spec FR-025)
- [ ] T155 [P] [US5] Test de contrato en `apps/api/test/contract/us5.contract.spec.ts`: `reopenCycle` y `closeReopenedCycle` validan contra `contracts/openapi.yaml`
- [ ] T156 [US5] Test en rojo de `apps/web/src/features/cycle/ReopenDialog.test.tsx` y luego implementar `apps/web/src/features/cycle/ReopenDialog.tsx` (motivo obligatorio), el botón "Cerrar de nuevo" y el historial del ciclo en `apps/web/src/features/cycle/CycleHeader.tsx`; habilitar la edición del ciclo reabierto en `apps/web/src/features/transactions/TransactionList.tsx`
- [ ] T157 [US5] Correr `pnpm contract:types`, los escenarios `@001-US5` (6 en verde), `pnpm test`, `pnpm test:coverage`, `pnpm lint` y `pnpm typecheck` (scripts de `package.json` en la raíz)

**🛑 Parada 2 (US5)**: escenarios `@001-US5` en verde, suite completa en verde (US1 a US4 incluidos), cobertura, contrato, lint, typecheck y prueba a mano (quickstart.md §4, US5). Esperar "sigue". Commit `feat(US5): reabrir un ciclo con motivo`.

---

## Phase 8: User Story 6 - Transferir entre mis cuentas (Priority: P6)

**Goal**: mover saldo entre cuentas sin que cuente como gasto, ingreso ni presupuesto.

**Independent Test**: con dos cuentas y un ciclo abierto, transferir entre ellas y ver ambos saldos actualizados sin que cambien los gastos ni los ingresos del ciclo.

### Acceptance (BDD) for User Story 6 — escribir primero, deben fallar

- [ ] T158 [US6] Crear `specs/001-transacciones/features/001-US6-transferencias.feature` con `# language: es`, `@001-US6`, la `Característica` de US6 y `Antecedentes` con el contexto común de US6 de spec.md
- [ ] T159 [US6] Escenario `@001-US6-E1` (transferir $45.990 deja la tarjeta en $0 y los gastos en $45.990) en `specs/001-transacciones/features/001-US6-transferencias.feature`
- [ ] T160 [US6] Escenario `@001-US6-E2` (misma cuenta de origen y destino rechazada) en `specs/001-transacciones/features/001-US6-transferencias.feature`
- [ ] T161 [US6] Escenario `@001-US6-E3` (fecha anterior al ciclo rechazada) en `specs/001-transacciones/features/001-US6-transferencias.feature`
- [ ] T162 [US6] Escenario `@001-US6-E4` (borrar transferencia devuelve los saldos) en `specs/001-transacciones/features/001-US6-transferencias.feature`
- [ ] T163 [US6] Escenario `@001-US6-E5` (editar transferencia a $30.000: tarjeta -$15.990) en `specs/001-transacciones/features/001-US6-transferencias.feature`
- [ ] T164 [P] [US6] Steps de transferencias en `apps/api/test/acceptance/steps/transfers.steps.ts` (transfiero de A a B, el saldo de A es, cambio su monto, la borro)
- [ ] T165 [US6] Correr los escenarios `@001-US6` y confirmar que los 5 fallan por falta de funcionalidad, sobre `specs/001-transacciones/features/001-US6-transferencias.feature`

**🛑 Parada 1 (US6)**: `.feature`, escenarios de spec.md y salida en rojo. Esperar "sigue". Commit `test(US6): escenarios en rojo`.

### Unit tests (TDD) for User Story 6

- [ ] T166 [P] [US6] Test en rojo de `validateTransactionInput` para `transfer` en `apps/api/src/domain/transactions.spec.ts` (origen y destino obligatorios y distintos → `SAME_ACCOUNT`; sin categoría), según data-model.md `transactions.fromAccountId` y `transactions.toAccountId`
- [ ] T167 [P] [US6] Test en rojo de `signedAmountFor` y `computeBalance` con transferencias (resta en origen, suma en destino) y de `cycleTotals` que las excluye, en `apps/api/src/domain/balance.spec.ts` y `apps/api/src/domain/cycle.spec.ts`

### Implementation for User Story 6

- [ ] T168 [US6] Extender `validateTransactionInput` en `apps/api/src/domain/transactions.ts`, `signedAmountFor` y `computeBalance` en `apps/api/src/domain/balance.ts` y `cycleTotals` en `apps/api/src/domain/cycle.ts` hasta pasar sus tests
- [ ] T169 [US6] Extender `apps/api/src/transactions/transactions.service.ts` para `transfer` (alta, edición y borrado con las mismas reglas de ciclo; `@001-US6-E1`, `E4`, `E5`) y el conteo de integridad de `apps/api/src/accounts/accounts.service.ts` para contar `fromAccountId` y `toAccountId` (agregar el caso a `apps/api/test/integration/integrity.spec.ts`, en rojo primero)
- [ ] T170 [P] [US6] Test de contrato en `apps/api/test/contract/us6.contract.spec.ts`: `createTransaction`, `updateTransaction` y `deleteTransaction` de tipo `transfer` validan contra `contracts/openapi.yaml`
- [ ] T171 [US6] Test en rojo del modo transferencia en `apps/web/src/features/transactions/TransactionForm.test.tsx` y luego implementarlo en `apps/web/src/features/transactions/TransactionForm.tsx` (cuenta de origen y de destino, sin categoría) y mostrar transferencias en `apps/web/src/features/transactions/TransactionList.tsx` sin `GroupPill`
- [ ] T172 [US6] Correr `pnpm contract:types`, los escenarios `@001-US6` (5 en verde), `pnpm test`, `pnpm test:coverage`, `pnpm lint` y `pnpm typecheck` (scripts de `package.json` en la raíz)

**🛑 Parada 2 (US6)**: escenarios `@001-US6` en verde, suite completa en verde (US1 a US5 incluidos), cobertura, contrato, lint, typecheck y prueba a mano (quickstart.md §4, US6). Esperar "sigue". Commit `feat(US6): transferencias entre cuentas`.

---

## Phase 9: Polish & Cross-Cutting Concerns

**Purpose**: cierre de la 001 completa.

- [ ] T173 Endurecer `apps/api/test/contract/operations.contract.spec.ts` para exigir igualdad: el documento de Nest y `contracts/openapi.yaml` tienen exactamente las mismas operaciones
- [ ] T174 [P] Verificar que `apps/web/src` no tiene colores, tipografías, espaciados ni radios escritos a mano (quickstart.md §5) y que ningún texto de la web nombra un ciclo por su mes
- [ ] T175 [P] Verificar con `docker-compose.yml` el modo `docker compose --profile app up --build` (api y web como en producción) y el modo `docker compose up -d mongo redis` + `pnpm dev`
- [ ] T176 [P] Actualizar `README.md` (cómo correr y probar, enlace a `specs/001-transacciones/quickstart.md`) y `CHANGELOG.md`
- [ ] T177 Correr la validación completa de `specs/001-transacciones/quickstart.md`: 53 escenarios `@001-*` en verde, contrato, cobertura ≥ 90 % en el dominio, lint, typecheck y la tabla de §6 con SC-001 y SC-002 dentro de su meta

**Checkpoint final**: 001 cerrada. Parada humana antes de la spec 002.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: sin dependencias.
- **Foundational (Phase 2)**: depende del Setup; bloquea todas las historias. La confirmación del carril de los tokens de DESIGN.md la bloquea parcialmente: sin ella se puede avanzar todo menos los tokens; la web de US2 los necesita.
- **Historias (Phase 3–8)**: en orden de prioridad, una a la vez (constitución: un slice a la vez). Cada una empieza con el "sigue" de la Parada 2 anterior.
- **Polish (Phase 9)**: después de US6.

### User Story Dependencies

- **US1 (P1)**: solo Foundational. Usa un fixture directo para el gasto previo de `@001-US1-E10`.
- **US2 (P2)**: solo Foundational; se prueba sin ciclo abierto.
- **US3 (P3)**: usa cuentas y ciclo (US1) y categorías (US2) como contexto de sus escenarios.
- **US4 (P4)**: usa US1–US3. El ciclo reabierto de `@001-US4-E9` se prepara por fixture hasta US5.
- **US5 (P5)**: usa US4 (ciclos cerrados).
- **US6 (P6)**: usa US1 y US3 (cuentas, ciclo, gastos).

### Within Each User Story

- `.feature` y steps → rojo → 🛑 Parada 1 → tests unitarios en rojo → dominio → schemas → servicios → controladores → contrato → web → verde → 🛑 Parada 2.
- Ningún escenario ni test se edita, salta ni borra para que pase.

### Parallel Opportunities

- Setup: ESLint, compose, `.env.example`, web, shared y Dockerfiles en paralelo tras la raíz.
- Foundational: clock, errores y env en paralelo.
- Dentro de un slice: los escenarios comparten archivo (secuenciales), pero los steps de archivos distintos, los tests unitarios de módulos distintos, los schemas y el test de contrato van en paralelo.
- Entre slices: no; la constitución pide uno a la vez.

---

## Parallel Example: User Story 1

```bash
# Tests unitarios en rojo (archivos distintos):
Task: "Test en rojo de normalizeName en apps/api/src/domain/names.spec.ts"
Task: "Test en rojo de signedAmountFor y computeBalance en apps/api/src/domain/balance.spec.ts"
Task: "Test en rojo de nextExpectedDate en apps/api/src/domain/cycle.spec.ts"

# Schemas (archivos distintos):
Task: "Schema account en apps/api/src/db/schemas/account.schema.ts"
Task: "Schema cycle en apps/api/src/db/schemas/cycle.schema.ts"
Task: "Schema transaction en apps/api/src/db/schemas/transaction.schema.ts"

# Web (componentes independientes):
Task: "MoneyInput en apps/web/src/components/MoneyInput.tsx"
Task: "CycleRange en apps/web/src/components/CycleRange.tsx"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Setup + Foundational.
2. US1 con sus dos paradas.
3. **STOP and VALIDATE**: Independent Test de US1 (quickstart.md §4).
4. Con eso ya se abre un ciclo y se ve su rango y saldo.

### Incremental Delivery

1. Setup + Foundational → base en verde.
2. US1 → abrir ciclo (MVP).
3. US2 → categorías.
4. US3 → uso diario: gastos e ingresos.
5. US4 → ciclos encadenados (abono a abono).
6. US5 → correcciones de ciclos cerrados.
7. US6 → transferencias.

Cada slice deja la suite completa en verde antes del siguiente.

---

## Notes

- [P] = archivos distintos y sin dependencias pendientes.
- Cada Checkpoint 🛑 es una parada humana, no una verificación interna del agente.
- Commits: `test(USn): …` con los escenarios en rojo aprobados y `feat(USn): …` con el slice en verde.
- Un bug se corrige escribiendo primero el escenario o test que lo reproduce.
- Datos ficticios en todo (constitución IV).
