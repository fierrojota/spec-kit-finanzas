# Implementation Plan: Presupuesto 50-30-20 del ciclo

**Branch**: `002-presupuesto` | **Date**: 2026-11-25 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `specs/002-presupuesto/spec.md`

## Summary

Reparte el sueldo de cada ciclo en necesidades, deseos y ahorro, y muestra por grupo el tope, lo
gastado y el restante, con avisos que nunca bloquean. Cada ciclo guarda sus porcentajes, tomados
de una configuración única (50/30/20 por defecto). Todo lo demás se deriva al leer, con funciones
puras: topes (necesidades y deseos hacia abajo, el ahorro recibe el resto), gastado (desde el
`group` que la 001 ya copia en cada gasto), restante, ahorro apartado, disponible para gastar,
avisos y señal. Los avisos llegan armados desde la API, con su texto y su tono. Aparecen en el
presupuesto y en la respuesta al guardar un gasto. El contrato de la 002 se combina con el de la
001. La web suma una segunda pantalla sin router. Los 23 escenarios `@002-USn-En` corren contra
la API en memoria. Detalle en [research.md](research.md).

## Technical Context

**Language/Version**: igual que la 001: TypeScript strict, Node 24 LTS, pnpm 11 workspaces

**Primary Dependencies**: las de la 001 (research R13 de la 001). La 002 no agrega ninguna (research R14)

**Storage**: MongoDB vía Mongoose desde `apps/api/src/db/`. Nuevo: colección `budget_settings` (un documento) y campo `cycles.allocation`, con la migración versionada `0001-cycle-allocation`. Redis sin uso (la cache es de la 003)

**Testing**: igual que la 001: Jest (unitarios, integración, contrato) · Vitest (web, shared) · Cucumber.js contra `MongoMemoryReplSet`. El harness de contrato pasa a combinar los contratos de todas las specs (research R9)

**Target Platform**: navegador de escritorio y móvil; API Node en contenedor Linux

**Project Type**: web application (monorepo: api + web + shared)

**Performance Goals**: saber cuánto queda en un grupo en < 5 s desde que se abre la app (SC-004, medido a mano). Presupuesto calculado al leer sobre ~10² gastos por ciclo: sin cache

**Constraints**: sin IA en runtime; topes y montos enteros CLP; porcentajes enteros 0–100 que suman 100; pasarse del tope nunca bloquea; "hoy" inyectado; solo tokens de DESIGN.md

**Scale/Scope**: 1 usuario; 4 historias, 23 escenarios, 4 operaciones HTTP nuevas y 2 que cambian su respuesta (`createTransaction`, `updateTransaction`)

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| # | Principio / regla | Cómo lo cumple el plan | Estado |
| --- | --- | --- | --- |
| I | Producto: ciclo de abono a abono, 50-30-20, CLP, es-CL | Presupuesto por ciclo, mostrado con su rango; textos de la spec en español | ✅ |
| II | Cálculos determinísticos en código | Topes, gastado, restante, avisos y señal en `domain/budget.ts` (funciones puras) | ✅ |
| III | Dinero = entero | Topes enteros con `Math.floor` sobre enteros; `Σ topes = sueldo` (R2, SC-001) | ✅ |
| III | El ciclo es la unidad | Porcentajes guardados por ciclo; presupuesto por `cycleId`; cerrados y reabierto conservan su reparto (R1, R3, R4) | ✅ |
| III | 50-30-20 por defecto, configurable, suma 100; ahorro primero; aviso, no bloqueo; sin topes por categoría | `DEFAULT_PERCENTAGES`; `validatePercentages` + validador de schema; `savingsSetAside` primero (FR-004); avisos solo informativos (R7); solo grupos (FR-006) | ✅ |
| III | Idempotencia de recurrentes | No aplica (spec 004) | N/A |
| IV | Datos ficticios, cero secretos | Escenarios con "Demo"; sin variables nuevas | ✅ |
| V | Solo Mongoose desde `apps/api/src/db/` | Schema `budget_settings`, campo `allocation` y migración en `apps/api/src/db/` | ✅ |
| V | Contrato antes que implementación | `contracts/openapi.yaml` de la 002, acumulativo sobre la 001; harness que combina (R9) | ✅ |
| V | Config por `.env` | Sin variables nuevas; los porcentajes son datos del usuario, no configuración de entorno (R3) | ✅ |
| VI | Dependencia nueva justificada | Ninguna; navegación sin router (R11, R14) | ✅ |
| VI | Dominio en funciones puras | Tabla de funciones en data-model; los servicios solo leen, llaman y escriben | ✅ |
| VII | SDD + BDD + TDD, dos paradas por slice | `.feature` por historia en `specs/002-presupuesto/features/`; steps en `budget.steps.ts`; fixture temporal para la precondición de porcentajes en US3; sin `Antecedentes`; 3 escenarios de guarda listados aparte en la Parada 1, según la constitución 1.0.2 (R13) | ✅ |
| VIII | Sin comportamiento especulativo | Sin cuentas pendientes en "Disponible", sin topes por categoría, sin % ejecutado (spec 003), sin avisos al borrar (R8, R12) | ✅ |
| IX | Solo tokens de DESIGN.md; la constitución gana | Usa los tokens `warning` y `group-*` de la 001 (T013); sin tokens nuevos | ⚠️ ver abajo |
| Stack | Transacción en operaciones multi-documento | `PUT /budget-settings` (configuración + ciclo abierto) y la apertura de ciclo con `allocation` corren en `withTransaction` (R3, R4) | ✅ |
| Stack | Cambio de forma → migración versionada | `0001-cycle-allocation`, idempotente, corre al arrancar en todos los entornos (R5) | ✅ |
| Stack | Redis solo para cache del dashboard y cola | La 002 no usa Redis | ✅ |
| Gates | Cobertura ≥ 90 % dominio, lint, typecheck, contrato | `domain/budget.ts` y `shared/src/budget` entran al umbral; contrato combinado | ✅ |

**⚠️ IX, choque con el texto de DESIGN.md**: DESIGN.md (Colors, Status & Balance Diagnostics)
pone "Over Budget" en rojo, junto a Overdraft. La constitución dice que pasarse del tope es un
aviso, no un error (III y IX), y que si DESIGN.md choca, gana la constitución y se corrige
DESIGN.md. Decisión (research R12): mover "Over Budget" a la línea ámbar de "Cycle Warning",
volver a correr el lint y hacer commit `docs(design)` antes de las tareas web de US3. Es un cambio
de texto, sin tokens nuevos ni cambio de comportamiento: candidato a carril menor. **Pendiente:
que el usuario confirme el carril.** Mientras tanto, la web usa `warning` para el aviso de tope,
que es lo que exige la constitución.

**Resultado**: pasa. Sin violaciones que justificar; Complexity Tracking vacío.

**Re-check post-diseño (Fase 1)**: data-model, contrato y quickstart no agregan dependencias ni
desvíos. Una observación, que no es violación: la 002 toca código de la 001 (servicio de
sueldos, respuesta de transacciones, harness de contrato, formulario de transacciones). Los
cambios son aditivos y la suite `@001-*` tiene que seguir en verde en cada Parada 2. Se mantiene
✅, con el mismo ⚠️ de IX pendiente.

## Project Structure

### Documentation (this feature)

```text
specs/002-presupuesto/
├── spec.md
├── plan.md              # este archivo
├── research.md          # Fase 0
├── data-model.md        # Fase 1
├── quickstart.md        # Fase 1
├── contracts/
│   └── openapi.yaml     # Fase 1: lo que la 002 agrega o cambia (acumulativo sobre la 001)
├── features/            # .feature en Gherkin español, uno por historia (los escribe /speckit-implement)
│   ├── 002-US1-reparto.feature
│   ├── 002-US2-restante.feature
│   ├── 002-US3-avisos.feature
│   └── 002-US4-porcentajes.feature
├── checklists/
│   └── requirements.md
└── tasks.md             # Fase 2 (/speckit-tasks)
```

### Source Code (repository root)

Solo lo que la 002 agrega (＋) o cambia (～) sobre la estructura de la 001.

```text
apps/api/
├── src/
│   ├── domain/
│   │   ├── budget.ts                    ＋ validatePercentages, computeCaps, sumSpentByGroup,
│   │   │                                  computeBudget, budgetAlerts, touchedGroups, alertsForGroups
│   │   └── budget.spec.ts               ＋
│   ├── db/
│   │   ├── schemas/budget-settings.schema.ts   ＋ documento único `_id: 'current'`
│   │   ├── schemas/cycle.schema.ts             ～ `allocation` obligatorio + validador de suma
│   │   ├── migrations/0001-cycle-allocation.ts ＋ idempotente
│   │   ├── migrations/run-migrations.ts        ＋ runner en orden de nombre
│   │   └── database.module.ts                  ～ corre migraciones al arrancar
│   ├── budget/                          ＋ controller + service + dto
│   │                                      (GET /cycles/open/budget, GET /cycles/{id}/budget,
│   │                                       GET y PUT /budget-settings)
│   ├── cycles/                          ～ al abrir un ciclo, `allocation` = configuración vigente
│   └── transactions/                    ～ respuesta de alta y edición con `budgetAlerts`
├── test/
│   ├── acceptance/steps/budget.steps.ts ＋
│   ├── acceptance/support/fixtures.ts   ～ porcentajes del ciclo abierto (temporal, US3 → US4)
│   ├── contract/contract-helper.ts      ～ combina specs/*/contracts/openapi.yaml (R9)
│   ├── contract/budget.contract.spec.ts ＋
│   └── integration/                     ＋ migración, transacción de PUT /budget-settings

apps/web/src/
├── App.tsx                              ～ navegación Transacciones | Presupuesto (hash, sin router)
├── navigation/useHashScreen.ts          ＋
├── components/AlertBanner.tsx           ＋ tono warning (ámbar) o positive (verde ahorro)
├── components/CycleSelector.tsx         ～ el de la 001 (features/cycle/), movido para usarlo en dos pantallas
└── features/
    ├── budget/                          ＋ BudgetScreen, SetAsideSummary,
    │                                      AllocationBar, GroupCard, PercentagesForm
    └── transactions/TransactionForm.tsx ～ muestra `budgetAlerts` al guardar

packages/shared/src/
└── budget/                              ＋ groupLabel, parsePercentInput

DESIGN.md                                ～ "Over Budget" pasa a la línea ámbar (R12, pendiente de carril)
```

**Structure Decision**: misma estructura de la 001. El cálculo del presupuesto vive entero en
`apps/api/src/domain/budget.ts`: la web no recalcula nada, solo muestra lo que devuelve la API,
textos de avisos incluidos (R7). En `packages/shared` va solo lo que usan los dos lados: nombres
de grupo y parseo del input de porcentajes. Un módulo Nest nuevo, `budget/`, concentra las
lecturas del presupuesto y la configuración. Los cambios en `cycles/` y `transactions/` son
aditivos.

## Orden de slices (para /speckit-tasks)

0. **Setup** (sin comportamiento): harness de contrato combinado (R9) con `@001-*` y contrato de
   la 001 en verde; schema `budget_settings`; `allocation` en `cycles` + migración y su test de
   integración; navegación de la web con la pantalla Presupuesto vacía. Prerrequisito de diseño:
   corrección de "Over Budget" en DESIGN.md (R12), antes de la web de US3.
1. **US1** reparto: topes, ahorro apartado, disponible para gastar, sin ciclo abierto, sueldo
   editado. El ciclo nuevo toma la configuración vigente (por defecto, 50/30/20).
2. **US2** restante por grupo: gastado y restante; ciclo cerrado por su rango. Cronometrar SC-004.
3. **US3** avisos y señal: en el presupuesto y en la respuesta de alta y edición. Precondición de
   porcentajes con fixture temporal.
4. **US4** porcentajes: `GET` y `PUT /budget-settings`, transacción con el ciclo abierto, cerrados
   intactos. Reemplazar el fixture de US3 por la API y verificar `@002-US3` en verde.

Cada slice: `.feature` en rojo → 🛑 parada 1 → TDD de sus funciones puras → API → web → verde
(suite `@001-*` incluida) → 🛑 parada 2.

## Complexity Tracking

Sin violaciones de la constitución que justificar.
