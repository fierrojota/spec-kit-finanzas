# Implementation Plan: Transacciones y ciclo de sueldo

**Branch**: `main` (sin rama propia; feature `001-transacciones`) | **Date**: 2026-11-23 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `specs/001-transacciones/spec.md`

## Summary

Primera spec del repo: deja el monorepo funcionando (api NestJS + Mongo, web React + Vite,
`packages/shared`, Docker con dos modos) y entrega el núcleo del dominio. Incluye cuentas,
categorías por grupo, el ciclo de sueldo (abrir, cerrar con el siguiente abono, deshacer abono,
reabrir con motivo), gastos, ingresos y transferencias. Las reglas viven en funciones puras con
"hoy" inyectado. Las invariantes duras (un abierto, un reabierto, nombres únicos) son índices
únicos de Mongo. Cerrar o deshacer un ciclo corre en una transacción. Los 53 escenarios
`@001-USn-En` corren como Gherkin en español contra la API en memoria. Detalle de decisiones en
[research.md](research.md).

## Technical Context

**Language/Version**: TypeScript strict en todo; Node 24 LTS (local: v24.11.1); pnpm 11 workspaces

**Primary Dependencies**: NestJS 11 + `@nestjs/mongoose` + `@nestjs/swagger` + `@nestjs/config` + class-validator; React 19 + Vite + Tailwind 4 + openapi-fetch; tsup y openapi-typescript en `shared`. Lista completa y razones: research R13

**Storage**: MongoDB (replica set) vía Mongoose, desde `apps/api/src/db/`. Docker local, Atlas en deploy. Redis va en el compose pero la 001 no lo usa

**Testing**: Jest + ts-jest (api: unitarios, integración y contrato) · Vitest + Testing Library (web, shared) · Cucumber.js + ts-node + supertest (escenarios) · mongodb-memory-server `MongoMemoryReplSet` · ajv + yaml (contrato)

**Target Platform**: navegador de escritorio y móvil (web responsive según DESIGN.md); API Node en Linux (contenedor)

**Project Type**: web application (monorepo: api + web + shared)

**Performance Goals**: un usuario. Registrar un gasto en < 20 s de interacción (SC-001); sin metas de latencia propias en la 001 (un usuario, ~10² transacciones por ciclo)

**Constraints**: sin IA en runtime; montos enteros CLP; fechas `YYYY-MM-DD` con "hoy" inyectado (zona `America/Santiago`); solo tokens de DESIGN.md en la web; datos ficticios en seeds y tests; cero secretos

**Scale/Scope**: 1 usuario; decenas de cuentas y categorías; ~10² transacciones por ciclo; 6 historias, 53 escenarios, 20 operaciones HTTP

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| # | Principio / regla | Cómo lo cumple el plan | Estado |
| --- | --- | --- | --- |
| I | Producto: un usuario, CLP, ciclo de abono a abono, español de Chile | Sin auth; ciclo como entidad propia; textos y mensajes en es-CL | ✅ |
| II | Sin IA en runtime; cálculos y parseo determinísticos | Ninguna dependencia de IA; `parseClpInput`, `nextExpectedDate`, saldos y cierres son funciones puras versionadas | ✅ |
| III | Dinero = entero, `currency` | Validador entero > 0 en schema y DTO; `currency: 'CLP'` en cuentas y transacciones (R3) | ✅ |
| III | El ciclo es la unidad; un abierto; cerrado no se edita sin motivo | Índices únicos parciales `open` y `reopened`; `assertTransactionEditable`; deshacer abono y reabrir exigen motivo (R4, data-model) | ✅ |
| III | 50-30-20: categoría en un grupo; aviso, no bloqueo | `group` obligatorio en categoría; la 001 no calcula topes (spec 002) | ✅ |
| III | Idempotencia de recurrentes | No aplica a la 001 (spec 004) | N/A |
| IV | Datos ficticios, cero secretos | Escenarios con "Demo"; `.env.example` sin secretos; `.env` en `.gitignore` | ✅ |
| V | Mongo en todos los entornos, solo Mongoose desde `apps/api/src/db/` | Schemas, conexión e índices en `apps/api/src/db/`; regla de lint que prohíbe importar `mongodb` fuera de ahí | ✅ |
| V | Contrato antes que implementación | `contracts/openapi.yaml` antes del código; test de contrato; web tipada desde el OpenAPI generado (R9) | ✅ |
| V | Config por `.env` + `.env.example` | `@nestjs/config` con validación al arrancar; solo cambian `MONGODB_URI`, `REDIS_URL` entre entornos | ✅ |
| VI | Dependencia nueva justificada | Tabla en research R13; sin router, sin librería de estado ni de fechas | ✅ |
| VI | Dominio en funciones puras, "hoy" e IDs por argumento | `apps/api/src/domain/` y `packages/shared/src/{money,dates}` sin Nest, Mongoose ni I/O (data-model, tabla final) | ✅ |
| VII | SDD + BDD + TDD, dos paradas por slice | `.feature` por historia en `specs/001-transacciones/features/`; steps en `apps/api/test/acceptance/`; unidades TDD listadas en data-model | ✅ |
| VIII | Sin comportamiento especulativo | Todo endpoint sale de un FR o escenario; lo no pedido (router, Redis, topes) queda fuera | ✅ |
| IX | Solo tokens de DESIGN.md; lint de DESIGN.md | Tailwind v4 desde `npx @google/design.md export`; lint hoy: 0 errores, 0 avisos | ⚠️ ver abajo |
| Stack | Monorepo pnpm, Nest, React + Vite, shared, TS strict | Estructura abajo | ✅ |
| Stack | `runValidators` global, transacción al cerrar, replica set local | `mongoose.set('runValidators', true)`; `withTransaction` (R5); compose con `--replSet rs0` | ✅ |
| Stack | Índices únicos en todos los entornos, incluido Atlas | `autoIndex` activo en todos los entornos + chequeo al arrancar que falla si falta un índice único | ✅ |
| Stack | Dos modos de ejecución | `docker compose up -d mongo redis` + `pnpm dev`; `docker compose --profile app up` | ✅ |
| Gates | Cobertura ≥ 90 % dominio, lint, typecheck, contrato | Umbrales de cobertura en Jest y Vitest; scripts raíz `lint`, `typecheck`, `test:contract` | ✅ |

**⚠️ IX, tokens faltantes**: DESIGN.md describe en su texto los colores de los grupos
(necesidades, deseos, ahorro) y de advertencia, pero no los define como tokens en el
frontmatter. Sin esos tokens, la web no puede pintar las pills de grupo sin escribir colores a
mano. Decisión (research R12): antes de las tareas web de US2, agregar 8 tokens a DESIGN.md y
volver a correr el lint. No es una violación del plan; es un prerrequisito. Carril confirmado
por el usuario (2026-11-23): dentro de la 001, en T013, que además corrige `primary` a `#0F172A`.

**Resultado**: pasa. Sin violaciones que justificar; Complexity Tracking vacío.

**Re-check post-diseño (Fase 1)**: data-model, contrato y quickstart no agregan dependencias ni
desvíos. Se mantiene ✅, con el mismo ⚠️ de IX pendiente.

## Project Structure

### Documentation (this feature)

```text
specs/001-transacciones/
├── spec.md
├── plan.md              # este archivo
├── research.md          # Fase 0
├── data-model.md        # Fase 1
├── quickstart.md        # Fase 1
├── contracts/
│   └── openapi.yaml     # Fase 1: contrato de la API
├── features/            # .feature en Gherkin español, uno por historia (los escribe /speckit-implement)
│   ├── 001-US1-abrir-ciclo.feature
│   ├── 001-US2-categorias.feature
│   ├── 001-US3-gastos-ingresos.feature
│   ├── 001-US4-cerrar-ciclo.feature
│   ├── 001-US5-reabrir-ciclo.feature
│   └── 001-US6-transferencias.feature
├── checklists/
│   └── requirements.md
└── tasks.md             # Fase 2 (/speckit-tasks)
```

### Source Code (repository root)

```text
package.json                 # scripts raíz: dev, test, test:coverage, lint, typecheck, contract:types
pnpm-workspace.yaml
tsconfig.base.json           # strict
eslint.config.mjs            # incluye: prohibido importar 'mongodb' fuera de apps/api/src/db/
docker-compose.yml           # mongo (rs0) + redis; perfil app: api + web
.env.example

apps/api/
├── src/
│   ├── main.ts
│   ├── app.module.ts
│   ├── config/              # validación de .env
│   ├── clock/               # Clock (hoy en APP_TIMEZONE); reemplazable en tests
│   ├── common/              # DomainError + filtro HTTP { statusCode, code, message }
│   ├── domain/              # funciones puras (TDD), *.spec.ts al lado
│   │   ├── dates.ts
│   │   ├── names.ts
│   │   ├── cycle.ts
│   │   ├── transactions.ts
│   │   └── balance.ts
│   ├── db/                  # único lugar con Mongoose
│   │   ├── database.module.ts   # conexión, runValidators global, chequeo de índices
│   │   ├── schemas/             # account, category, cycle, transaction
│   │   └── migrations/          # vacío en 001; versionado desde aquí
│   ├── accounts/            # controller + service + dto
│   ├── categories/
│   ├── cycles/              # ciclos, sueldos, reabrir, cerrar, deshacer abono
│   ├── transactions/
│   └── openapi/             # DocumentBuilder + script de exportación
├── test/
│   ├── acceptance/          # Cucumber: world.ts, hooks.ts, steps/*.steps.ts
│   ├── contract/            # *.contract.spec.ts contra specs/001-transacciones/contracts/
│   └── integration/         # servicios contra MongoMemoryReplSet (integridad, transacciones)
├── cucumber.cjs             # paths: ../../specs/*/features/**/*.feature
└── jest.config.ts           # coverageThreshold 90 % en src/domain

apps/web/
├── src/
│   ├── main.tsx
│   ├── App.tsx              # pantalla Transacciones: cabecera del ciclo + lista + paneles
│   ├── api/client.ts        # openapi-fetch tipado con @finanzas/shared
│   ├── styles/
│   │   ├── tokens.css       # generado: npx @google/design.md export --format css-tailwind
│   │   └── index.css
│   ├── components/          # MoneyInput, CycleRange, GroupPill, ErrorBanner
│   └── features/
│       ├── cycle/           # SalaryForm, CycleHeader, ReopenDialog, UndoSalaryDialog
│       ├── accounts/        # AccountsPanel
│       ├── categories/      # CategoriesPanel
│       └── transactions/    # TransactionList, TransactionForm (gasto/ingreso/transferencia)
├── Dockerfile               # build + servidor estático
└── vite.config.ts           # vitest en jsdom

packages/shared/             # @finanzas/shared
├── src/
│   ├── money/               # isValidAmount, parseClpInput, formatClp
│   ├── dates/               # formatDate, formatCycleRange
│   ├── api/schema.d.ts      # generado por openapi-typescript
│   └── index.ts
├── openapi.json             # exportado desde Nest (fuente de los tipos)
└── tsup.config.ts           # ESM + CJS
```

**Structure Decision**: monorepo de la constitución (`apps/api`, `apps/web`, `packages/shared`).
El dominio del backend (ciclo, transacciones, saldo) vive en `apps/api/src/domain/`. Lo que
necesitan los dos lados (formato y parseo de CLP, formato de fechas y rangos) vive en
`packages/shared`: así la web parsea el input y los steps de Cucumber verifican los textos de
los escenarios con la misma función. Los `.feature` viven junto a la spec; los steps, junto a la
app que prueban.

## Orden de slices (para /speckit-tasks)

0. **Setup** (sin comportamiento): monorepo, TS strict, lint, compose con replica set,
   `.env.example`, Cucumber + Jest + Vitest corriendo en vacío, filtro de errores, `Clock`,
   módulo de base de datos. Prerrequisito de diseño: tokens de grupo y advertencia en DESIGN.md
   (R12).
1. **US1** abrir el primer ciclo (incluye crear cuenta, monto y fecha, próximo abono estimado,
   editar sueldo del primer ciclo).
2. **US2** categorías por grupo.
3. **US3** gastos e ingresos.
4. **US4** cerrar con el siguiente sueldo y deshacer abono.
5. **US5** reabrir y volver a cerrar.
6. **US6** transferencias.

Cada slice: `.feature` en rojo → 🛑 parada 1 → TDD de sus funciones puras → API → web → verde
→ 🛑 parada 2.

## Complexity Tracking

Sin violaciones de la constitución que justificar.
