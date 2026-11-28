# Implementation Plan: Dashboard del ciclo

**Branch**: `003-dashboard` | **Date**: 2026-11-28 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `specs/003-dashboard/spec.md`

## Summary

El dashboard muestra un ciclo con su rango y su sueldo, más:

- Otros ingresos;
- Gastado (necesidades + deseos) y Ahorrado (ahorro), cada uno con su % del sueldo;
- por grupo, el tope, el gastado y el % ejecutado, con sus categorías ordenadas por gasto;
- los avisos de la 002;
- en el ciclo abierto, el avance ("Día X de Y" y los días que faltan para el abono).

Nada se guarda. Todo se deriva al leer, con funciones puras que reutilizan las de la 002 para
topes, gastado y avisos. El % se calcula con enteros, redondeado hacia abajo, y vale `null` si el
tope es $0 ("Sin tope"). Las categorías se agrupan por el `group` guardado en cada gasto: así un
ciclo cerrado conserva su reparto.

La parte que depende de la base se cachea en Redis (`summary:{cycleId}`), como fija la
constitución. Se invalida al escribir y, si Redis cae, se calcula directo. El avance y los
nombres de categoría quedan fuera de la cache.

La web suma la tercera pantalla y la deja como inicial (FR-015). Los 21 escenarios `@003-USn-En`
corren contra la API en memoria, con la cache activa. Detalle en [research.md](research.md).

## Technical Context

**Language/Version**: igual que la 001: TypeScript strict, Node 24 LTS, pnpm 11 workspaces

**Primary Dependencies**: las de la 001 (research R13 de la 001), más `ioredis` (research R12)

**Storage**: MongoDB vía Mongoose, sin cambios de forma: la 003 solo lee `cycles`, `transactions` y `categories`. Redis para la cache `summary:{cycleId}` (research R7), opcional por `REDIS_URL`

**Testing**: igual que la 001 y la 002: Jest (unitarios, integración, contrato), Vitest (web, shared) y Cucumber.js contra `MongoMemoryReplSet`. Los escenarios usan `MemorySummaryCache`. Contrato combinado 001 + 002 + 003

**Target Platform**: navegador de escritorio y móvil; API Node en contenedor Linux

**Project Type**: web application (monorepo: api + web + shared)

**Performance Goals**: SC-005, dashboard de un ciclo con 300 gastos en < 1 s sin cache (test de integración, research R11); SC-004, el % de un grupo en < 5 s desde que se abre la app (medido a mano)

**Constraints**:

- sin IA en runtime;
- montos enteros CLP; % enteros redondeados hacia abajo;
- "hoy" inyectado;
- Redis solo para esta cache, y nunca un error por Redis caído;
- solo tokens de DESIGN.md

**Scale/Scope**: 1 usuario; 4 historias, 21 escenarios, 2 operaciones HTTP nuevas y ninguna que cambie

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| # | Principio / regla | Cómo lo cumple el plan | Estado |
| --- | --- | --- | --- |
| I | Producto: ciclo de abono a abono, 50-30-20, CLP, es-CL | Dashboard por ciclo, con su rango; textos de la spec en español | ✅ |
| II | Cálculos determinísticos en código | % ejecutado, desglose, Gastado y Ahorrado, avance y sus textos en `domain/dashboard.ts` (funciones puras); topes y avisos de `domain/budget.ts` | ✅ |
| III | Dinero = entero | Sumas enteras; `percentOf` con `Math.floor(part × 100 / whole)` (R2) | ✅ |
| III | El ciclo es la unidad; reportes y cache por ciclo | Un dashboard por `cycleId`; clave `summary:{cycleId}`; avance contra el próximo abono, no contra el mes (R5, R7) | ✅ |
| III | Aviso, no bloqueo; sin topes por categoría | La 003 solo lee; el % de categoría no avisa (FR-009); avisos de la 002 sin cambios | ✅ |
| III | Idempotencia de recurrentes | No aplica (spec 004) | N/A |
| IV | Datos ficticios, cero secretos | Escenarios con "Demo"; `REDIS_URL` ya en `.env.example`, sin secretos | ✅ |
| V | Solo Mongoose desde `apps/api/src/db/` | Las lecturas usan los modelos de la 001 y la 002; la 003 no agrega schemas | ✅ |
| V | Contrato antes que implementación | `contracts/openapi.yaml` de la 003, acumulativo; el harness combina los tres (R6) | ✅ |
| V | Config por `.env`; solo `MONGODB_URI` y `REDIS_URL` cambian entre entornos | Usa `REDIS_URL`, opcional; sin variables nuevas (R12) | ✅ |
| VI | Dependencia nueva justificada | `ioredis`, justificada en R12 | ✅ |
| VI | Dominio en funciones puras | Tabla de funciones en data-model, con `today` por argumento; servicios finos | ✅ |
| VII | SDD + BDD + TDD, dos paradas por slice | `.feature` por historia en `specs/003-dashboard/features/`; steps en `dashboard.steps.ts`; `Dado el contexto común` compartido por spec (tag); guarda esperada `@003-US4-E4` (R10) | ✅ |
| VIII | Sin comportamiento especulativo | No se construye el "% del ciclo consumido" ni el desvío al pasar el cursor que dibuja DESIGN.md, ni "Disponible Real" (R9) | ✅ |
| IX | Solo tokens de DESIGN.md; la constitución gana | Tokens `group-*` y `warning` de la 001; sin tokens nuevos. Advertencia en ámbar | ✅ |
| Stack | Redis solo para la cache del dashboard y la cola | `ioredis` solo en `apps/api/src/dashboard/`; degrada a consulta directa (R7) | ✅ |
| Stack | Cambio de forma → migración | Sin cambios de forma | N/A |
| Gates | Cobertura ≥ 90 % dominio, lint, typecheck, contrato | `domain/dashboard.ts`, `daysBetween` y `shared/src/dashboard` entran al umbral; contrato combinado | ✅ |

**IX**: el choque de la 002 (research R12 de la 002), "Over Budget" en rojo en DESIGN.md, quedó
corregido el 2026-11-28 con un cambio menor confirmado por el usuario: "Over Budget" pasó al
ámbar de "Cycle Warning". El dashboard usa `warning`.

**Resultado**: pasa. Sin violaciones que justificar; Complexity Tracking vacío.

**Re-check post-diseño (Fase 1)**: data-model, contrato y quickstart no agregan nada fuera de
`ioredis`. Dos observaciones, que no son violaciones:

1. **La 003 toca código anterior.** En la 001: servicios de transacciones, sueldos, categorías y
   ciclos. En la 002: servicio de porcentajes, step del contexto común, hook `After` y
   navegación. Todos los cambios son aditivos (llamadas a `invalidate`, mover un step, una
   entrada más en la navegación), y las suites `@001-*` y `@002-*` tienen que seguir en verde en
   cada Parada 2.
2. **FR-015 cambia la pantalla inicial de la 002.** El test de navegación que afirma
   Transacciones por defecto se actualiza en US1, y se avisa en la Parada 1 (R8).

**Spec**: el plan movió un escenario sin cambiar su comportamiento. `@003-US2-E5` (ciclo
cerrado) pasó a ser `@003-US3-E4`, porque necesita el endpoint de US3, y el antiguo `US2-E6`
pasó a ser `@003-US2-E5` (R10). Se mantiene ✅.

## Project Structure

### Documentation (this feature)

```text
specs/003-dashboard/
├── spec.md
├── plan.md              # este archivo
├── research.md          # Fase 0
├── data-model.md        # Fase 1
├── quickstart.md        # Fase 1
├── contracts/
│   └── openapi.yaml     # Fase 1: lo que la 003 agrega (acumulativo sobre la 001 y la 002)
├── features/            # .feature en Gherkin español, uno por historia (los escribe /speckit-implement)
│   ├── 003-US1-resumen.feature
│   ├── 003-US2-categorias.feature
│   ├── 003-US3-ciclos-anteriores.feature
│   └── 003-US4-avance.feature
├── checklists/
│   └── requirements.md
└── tasks.md             # Fase 2 (/speckit-tasks)
```

### Source Code (repository root)

Solo lo que la 003 agrega (＋) o cambia (～) sobre la estructura de la 001 y la 002.

```text
apps/api/
├── src/
│   ├── domain/
│   │   ├── dashboard.ts                 ＋ percentOf, salaryShares, sumOtherIncome,
│   │   │                                  computeCycleSummary, sumSpentByCategory,
│   │   │                                  buildGroupExecution, cycleProgress
│   │   ├── dashboard.spec.ts            ＋
│   │   └── dates.ts                     ～ daysBetween (+ test)
│   ├── dashboard/                       ＋ controller + service
│   │   │                                  (GET /cycles/open/dashboard, GET /cycles/{id}/dashboard)
│   │   ├── summary-cache.ts             ＋ puerto SummaryCache + RedisSummaryCache + NoopSummaryCache
│   │   ├── summary-cache.spec.ts        ＋ degradación de RedisSummaryCache con un cliente falso
│   │   └── dashboard.module.ts          ＋ elige el adaptador según REDIS_URL; exporta SummaryCache
│   ├── transactions/                    ～ invalida el ciclo al crear, editar y borrar
│   ├── cycles/                          ～ invalida al registrar y editar el sueldo, reabrir,
│   │                                      cerrar y deshacer abono
│   ├── categories/                      ～ invalida el ciclo abierto al cambiar de grupo
│   └── budget/                          ～ invalida el ciclo abierto en PUT /budget-settings
├── test/
│   ├── acceptance/steps/dashboard.steps.ts       ＋
│   ├── acceptance/support/common-context.ts      ＋ "Dado el contexto común" por spec (sale de budget.steps.ts)
│   ├── acceptance/support/memory-summary-cache.ts ＋ adaptador de test
│   ├── acceptance/support/hooks.ts               ～ Before guarda la spec del tag; After cubre @002 or @003
│   ├── contract/dashboard.contract.spec.ts       ＋
│   ├── integration/dashboard-cache.spec.ts       ＋ una fila por operación que invalida
│   └── integration/dashboard-performance.spec.ts ＋ SC-005

apps/web/src/
├── App.tsx                              ～ tercera entrada; Dashboard primero
├── navigation/useHashScreen.ts          ～ sin hash o hash desconocido → #/dashboard (FR-015)
├── components/CycleSelector.tsx         = el de la 001, movido aquí en la 002; el dashboard lo reutiliza
└── features/dashboard/                  ＋ DashboardScreen, CycleSummaryCard, GroupExecutionCard,
                                           CategoryList, CycleProgressStrip

packages/shared/src/
└── dashboard/                           ＋ formatPercent
```

**Structure Decision**: misma estructura de la 001 y la 002.

- **Cálculo**: vive en `apps/api/src/domain/dashboard.ts`, que llama a `domain/budget.ts` para
  topes, gastado y avisos. La web no recalcula: muestra lo que devuelve la API, textos de avance
  y avisos incluidos.
- **Módulo `dashboard/`**: es dueño de la cache. Los demás módulos solo llaman a
  `SummaryCache.invalidate` después de confirmar su escritura.
- **Redis**: solo lo importa `dashboard/summary-cache.ts`.

## Orden de slices (para /speckit-tasks)

0. **Setup** (sin comportamiento):
   - harness de contrato con el contrato de la 003;
   - `ioredis`;
   - puerto `SummaryCache` con sus tres adaptadores;
   - `common-context.ts`, con el step movido desde `budget.steps.ts` y `@002-*` en verde;
   - hooks `Before` y `After`;
   - entrada Dashboard en la navegación, con pantalla vacía.
1. **US1, resumen y % por grupo**:
   - dominio: `percentOf`, `salaryShares`, `sumOtherIncome` y `computeCycleSummary`;
   - `GET /cycles/open/dashboard`, con `categories: []` y `progress: null`;
   - cache e invalidación por transacciones, sueldo y porcentajes;
   - web: resumen, tarjetas de grupo, avisos y pantalla inicial (FR-015);
   - cronometrar SC-004.
2. **US2, categorías**:
   - dominio: `sumSpentByCategory` y `buildGroupExecution`, con nombres resueltos al leer;
   - invalidación por cambio de grupo;
   - web: `CategoryList`;
   - medir SC-005.
3. **US3, ciclos anteriores**:
   - `GET /cycles/{id}/dashboard`;
   - invalidación por reabrir, cerrar y deshacer abono;
   - web: selector de ciclo compartido.
4. **US4, avance**:
   - dominio: `daysBetween` y `cycleProgress`, con estados y textos;
   - web: `CycleProgressStrip`.

Cada slice sigue la misma secuencia: `.feature` en rojo → 🛑 parada 1 → TDD de sus funciones
puras → API → web → verde (con las suites `@001-*` y `@002-*`) → 🛑 parada 2.

## Complexity Tracking

Sin violaciones de la constitución que justificar.
