# Research: Transacciones y ciclo de sueldo (001)

Fase 0 del plan. Cada decisión: qué se eligió, por qué y qué se descartó. El stack base no se
discute acá: lo fija la constitución (Stack y persistencia). Esto resuelve lo que la constitución
deja abierto para la 001.

## R1. Representación de fechas y "hoy"

- **Decision**: toda fecha de dominio es una fecha calendario sin hora, `YYYY-MM-DD` (string ISO),
  en la API, en Mongo y en las funciones puras. "Hoy" llega como argumento a las funciones de
  dominio; en la API lo entrega un proveedor `Clock` que calcula la fecha local en la zona
  `APP_TIMEZONE` (por defecto `America/Santiago`) con `Intl.DateTimeFormat`. En tests y escenarios
  el `Clock` se reemplaza por uno fijo ("hoy es 28-11-2026").
- **Rationale**: un abono es un día, no un instante. Con `Date` y UTC, un sueldo anotado a las
  22:00 en Chile cae al día siguiente. El string ISO ordena bien de forma lexicográfica, así que
  "fecha ≥ inicio" se compara sin parsear. Inyectar "hoy" es exigencia del principio VI.
- **Alternatives considered**: `Date` en Mongo (problema de zona horaria descrito); librería de
  fechas (date-fns, Luxon, Temporal polyfill): la aritmética que pide la 001 (sumar 7, 15 días o un
  mes con tope a fin de mes) cabe en ~40 líneas puras y testeadas, no justifica dependencia
  (principio VI).

## R2. Aritmética del próximo abono estimado

- **Decision**: función pura `nextExpectedDate(start, period)`. Semanal = +7 días, quincenal =
  +15 días, mensual = mismo día del mes siguiente o, si no existe, último día de ese mes
  (31-01-2027 → 28-02-2027). Se calcula con aritmética de calendario en UTC sobre la fecha ISO.
- **Rationale**: lo fijan FR-010 y los escenarios `@001-US1-E2`, `E6`, `E7`.
- **Alternatives considered**: mensual = +30 días (rompe `@001-US1-E2`: 28-11 → 28-12).

## R3. Dinero

- **Decision**: montos como enteros CLP en JSON (`integer`, mínimo 1). La API rechaza cualquier
  otro valor (decimal, 0, negativo, string) con `422 INVALID_AMOUNT` y el mensaje "El monto debe
  ser un número entero mayor que 0". El schema de Mongoose valida `Number.isInteger(v) && v > 0`
  y `runValidators` está activo global. El parseo del texto que escribe el usuario
  (`"1.500.000"`, `"1500000,50"`) vive en `packages/shared` (`parseClpInput`), lo usa la web y
  devuelve error en vez de redondear. El formato (`$1.454.010`, `-$45.990`) también vive ahí
  (`formatClp`).
- **Rationale**: principio III (dinero = entero) y principio II (parseo determinístico en
  código). El signo negativo sigue a DESIGN.md (`-$125.000`).
- **Alternatives considered**: aceptar strings en la API y parsearlos allá (duplica el parseo y
  esconde errores del cliente); redondear decimales (inventa plata).

## R4. Ciclos: estados e invariantes en Mongo

- **Decision**: colección `cycles` con `status ∈ {open, closed, reopened}`. Dos índices únicos
  parciales: `{ status: 1 }` con `partialFilterExpression: { status: 'open' }` y otro igual con
  `status: 'reopened'`. Garantizan "máximo un abierto" y "máximo un reabierto" (FR-009) aunque
  falle la validación del servicio.
- **Rationale**: constitución, Stack y persistencia ("un solo ciclo abierto: índice único
  parcial") y clarificación Q1.
- **Alternatives considered**: un solo índice sobre `{open, reopened}` (impediría tener uno de cada
  a la vez, que la clarificación permite).

## R5. Operaciones multi-documento

- **Decision**: registrar sueldo con ciclo abierto (cerrar + abrir + mover transacciones),
  deshacer abono, y cambiar el grupo de una categoría (propagar a gastos del ciclo abierto) corren
  en una transacción de Mongo (`session.withTransaction`). El orden dentro de la transacción
  respeta los índices: al cerrar, primero se cierra el actual y luego se crea el nuevo abierto; al
  deshacer, primero se borra el ciclo abierto y luego el anterior pasa a `open`.
- **Rationale**: FR-008 ("o pasan ambas cosas o ninguna") y FR-027. La constitución ya exige
  replica set en local y en tests (mongodb-memory-server `MongoMemoryReplSet`).
- **Alternatives considered**: compensaciones manuales sin transacción (dejan estados intermedios
  visibles si el proceso cae).

## R6. Grupo de un gasto al cambiar el grupo de la categoría

- **Decision**: cada gasto guarda una copia de su grupo (`group`). Al cambiar el grupo de una
  categoría, en la misma transacción se actualiza `group` de los gastos de esa categoría que están
  en el ciclo **abierto**. Los de ciclos cerrados o reabiertos no se tocan. Un gasto nuevo toma el
  grupo actual de su categoría, también en un ciclo reabierto.
- **Rationale**: `@001-US4-E5` exige ambas cosas: el ciclo cerrado conserva necesidades y el
  abierto pasa a deseos. FR-007. Aclara la entidad Transacción de la spec ("el grupo que tenía la
  categoría al registrarlo"): ese valor sigue a la categoría solo mientras el ciclo está abierto.
- **Alternatives considered**: leer siempre el grupo desde la categoría (rompe FR-007);
  congelar el grupo al registrar sin propagar (rompe la mitad de `@001-US4-E5`).

## R7. Nombres únicos

- **Decision**: cuentas y categorías guardan `normalizedName = name.trim().toLocaleLowerCase('es-CL')`
  con índice único. La función de normalización es pura y está en el dominio.
- **Rationale**: FR-001, FR-005, `@001-US2-E3`. El índice cubre la carrera que la validación del
  servicio no ve.
- **Alternatives considered**: collation case-insensitive de Mongo (no recorta espacios; menos
  explícito que un campo propio).

## R8. Saldo de cuentas

- **Decision**: el saldo se calcula al leer: saldo inicial + suma de transacciones con signo por
  tipo (FR-002), con una agregación de Mongo agrupada por cuenta y la regla de signos en una
  función pura (`signedAmountFor(tx, accountId)`), que también usan los tests.
- **Rationale**: un usuario, cientos de transacciones por ciclo: la agregación es inmediata. Un
  saldo guardado tendría que mantenerse en cada alta, edición, borrado, cierre y deshacer.
- **Alternatives considered**: saldo materializado en la cuenta (más escrituras y riesgo de
  descuadre, contra SC-004); cache en Redis (la constitución reserva Redis para el dashboard y la
  cola).

## R9. Contrato y tipos de la web

- **Decision**: el contrato de diseño está en `specs/001-transacciones/contracts/openapi.yaml`.
  Nest genera su OpenAPI con `@nestjs/swagger` a partir de los DTO. Un script exporta ese
  documento a `packages/shared/openapi.json`, y `openapi-typescript` genera
  `packages/shared/src/api/schema.d.ts`. La web llama a la API con `openapi-fetch`, tipado contra
  ese esquema.
  Tests de contrato (Jest): (1) el documento generado por Nest tiene exactamente las operaciones
  de `contracts/openapi.yaml` (método + ruta + códigos de estado); (2) las respuestas reales de
  supertest validan contra los schemas del contrato con `ajv`.
- **Rationale**: constitución V ("contrato antes que implementación", "OpenAPI generado por
  Nest; la web consume tipos generados") y gate "tests de contrato".
- **Alternatives considered**: cliente hecho a mano (se desincroniza del contrato sin que nada
  falle); generar un SDK completo (openapi-generator: pesado, código generado grande).

## R10. Escenarios BDD

- **Decision**: los `.feature` viven en `specs/001-transacciones/features/`, uno por historia
  (`001-US1-abrir-ciclo.feature`, …), en Gherkin español (`# language: es`). Cada escenario lleva
  su tag `@001-USn-En` y cada feature el tag `@001-USn` para correr un slice. Los steps están en
  `apps/api/test/acceptance/steps/`, con un `World` que levanta Nest en memoria (supertest) contra
  `MongoMemoryReplSet`, con el `Clock` reemplazado. Base limpia antes de cada escenario. Cucumber
  carga TypeScript con `ts-node` (Nest necesita `emitDecoratorMetadata`, que esbuild/tsx no
  emiten).
  Los steps afirman sobre datos crudos de la API con helpers solo de test, sin reglas de dominio
  (así el harness existe antes de la Parada 1): montos (`"$1.454.010"` → 1454010 quitando no
  dígitos) y rangos ("28-11-2026 → 28-12-2026 (estimado)" separado en inicio, fin y "estimado",
  comparado con `startDate`, `expectedNextDate` o `endDate` y `status`).
- **Rationale**: constitución, Flujo de desarrollo (escenarios por HTTP, mismo ID, español).
- **Alternatives considered**: steps en `packages/` (no tienen la app); tsx como loader (rompe la
  inyección de dependencias de Nest).

## R11. Errores

- **Decision**: el dominio lanza `DomainError(code, message, kind)`; un filtro de Nest lo traduce
  a `{ statusCode, code, message }`. `422` para validación de entrada (monto, fecha, categoría
  faltante), `409` para conflictos de estado (ciclo cerrado, nombre duplicado, con transacciones,
  ciclo reabierto existente), `404` para recursos inexistentes. Los mensajes son los textos de la
  spec, en español.
- **Rationale**: los escenarios afirman el mensaje exacto. Un `code` estable permite a la web
  decidir sin comparar textos.
- **Alternatives considered**: mensajes en la web a partir del código (dos fuentes de verdad
  para el texto que piden los escenarios).

## R12. Tokens de diseño faltantes

- **Decision**: antes de las tareas web de US2 (pills de grupo) se agregan a DESIGN.md los tokens
  de color que su texto ya define y su frontmatter no: `group-needs` (#2563eb) y
  `group-needs-container` (#eff6ff), `group-wants` (#8b5cf6) y `group-wants-container` (#f5f3ff),
  `group-savings` (#059669) y `group-savings-container` (#ecfdf5), `warning` (#d97706) y
  `warning-container` (#fffbeb). Se vuelve a correr `npx @google/design.md lint DESIGN.md` y la
  exportación a Tailwind. Carril confirmado por el usuario (2026-11-23): dentro de la 001, en
  T013, con commit propio `docs(design)`. En la misma tarea, el token `primary` pasa de
  `#000000` a `#0F172A`, el valor que el texto de DESIGN.md usa para tinta y botón primario
  (contraste con `on-primary` #ffffff ≈ 17,9:1).
- **Rationale**: principio IX prohíbe colores escritos a mano en `apps/web`; sin estos tokens, la
  web no puede pintar grupos ni avisos. Hoy `npx @google/design.md lint DESIGN.md` pasa sin
  errores ni avisos (47 colores).
- **Alternatives considered**: pills de grupo sin color en la 001 (pierde la distinción
  semántica que DESIGN.md pide); usar `secondary` para ahorro y `error` para avisos (mezcla
  significados).
- **Nota**: el texto de DESIGN.md nombra `#0F172A` como primario y `#F8FAFC` como lienzo, pero
  los tokens dicen `primary: #000000` y `surface: #f8f9ff`. La web usa los tokens; la diferencia
  queda para revisar en DESIGN.md.

## R13. Dependencias nuevas (principio VI)

Cada una con su razón. Versiones: la última estable al hacer el setup, fijada en
`pnpm-lock.yaml`. Majors esperados: Node 24 LTS, NestJS 11, React 19, Tailwind 4.

| Dependencia | Dónde | Por qué |
| --- | --- | --- |
| `@nestjs/core`, `@nestjs/common`, `@nestjs/platform-express` | api | Stack fijado por la constitución |
| `@nestjs/mongoose`, `mongoose` | api | Persistencia fijada por la constitución |
| `@nestjs/swagger` | api | Generar el OpenAPI desde Nest (constitución V) |
| `@nestjs/config` | api | Leer y validar `.env` (12-factor) |
| `class-validator`, `class-transformer` | api | Validación de DTO que Nest y swagger entienden |
| `jest`, `ts-jest`, `@types/jest` | api | Tests unitarios y de contrato (constitución) |
| `@cucumber/cucumber`, `ts-node` | api (dev) | Escenarios Gherkin; ts-node por los decoradores de Nest |
| `supertest`, `@types/supertest` | api (dev) | API en memoria por HTTP (constitución) |
| `mongodb-memory-server` | api (dev) | Mongo real con replica set sin Docker (constitución) |
| `ajv`, `yaml` | api (dev) | Validar respuestas contra `contracts/openapi.yaml` |
| `react`, `react-dom`, `vite`, `@vitejs/plugin-react` | web | Stack fijado |
| `tailwindcss`, `@tailwindcss/vite` | web | Estilos con los tokens de DESIGN.md (constitución) |
| `openapi-fetch` | web | Cliente tipado contra el contrato, ~6 kB |
| `vitest`, `@testing-library/react`, `@testing-library/user-event`, `jsdom` | web, shared (dev) | Tests de la web (constitución) |
| `openapi-typescript` | shared (dev) | Tipos desde el OpenAPI generado |
| `tsup` | shared (dev) | Compilar `shared` a ESM + CJS: la web es ESM, Nest es CJS |
| `typescript`, `eslint`, `typescript-eslint`, `prettier` | raíz (dev) | TypeScript strict y gate de lint y typecheck |

Sin router, sin librería de estado ni de fetching en la web: la 001 tiene una pantalla principal
(Transacciones) con paneles para cuentas y categorías. Redis va en `docker-compose.yml` (la
constitución lo fija), pero la 001 no lo usa: sin cliente Redis ni BullMQ hasta las specs 003 y
004.
