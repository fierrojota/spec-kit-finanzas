<!--
Sync Impact Report
==================
Version: 1.0.1 → 1.0.2
Bump: PATCH. Aclaración sin cambio de reglas: define cómo se trata en la Parada 1 un escenario
que verifica que algo no cambia o no aparece.

Modificado:
- Flujo de desarrollo y calidad › Doble ciclo por slice › paso 1 (Rojo de afuera): agrega el
  "escenario de guarda" y exige que los steps verifiquen su `Dado` y el éxito de su `Cuando`.

Principios: sin cambios. Secciones agregadas o eliminadas: ninguna.

Plantillas y specs:
- ✅ .specify/templates/*: sin cambios.
- ⚠ specs/002-presupuesto/tasks.md: T045, T063 y T080 cuentan guardas (hallazgo C1 de
  /speckit-analyze); se actualiza en el mismo cambio.
- ✅ specs/001-transacciones: sin escenarios de guarda detectados que cambien su Parada 1.

TODOs diferidos: ninguno.
-->

# Constitución de spec-kit-finanzas

## Principios

### I. Naturaleza del producto

App web de finanzas personales para un usuario, local y sin auth en v1. Modela el ciclo de
sueldo (de abono a abono), no el mes calendario, y reparte el sueldo con la regla 50-30-20.
Moneda: CLP. Interfaz en español de Chile.

Mapa de specs (una pantalla principal por spec):

- **001 · Transacciones**: abrir y cerrar el ciclo con el sueldo; cuentas, categorías (cada una
  en un grupo), ingresos y gastos.
- **002 · Presupuesto 50-30-20**: reparto del sueldo del ciclo y restante por grupo.
- **003 · Dashboard del ciclo**: sueldo, gastos y % ejecutado por grupo y por categoría.
- **004 · Recurrentes e importación CSV.**

**Por qué**: es el contexto que leen Spec Kit y Stitch; sin él, cada uno se imagina su propia app.

### II. Independencia de IA (NON-NEGOTIABLE)

- La app (API y web) MUST NOT invocar modelos de IA en runtime.
- Todo cálculo (ciclo, saldos, reparto 50-30-20, restante y % ejecutado, avisos de tope,
  recurrentes) y todo parseo (montos, CSV importado) MUST ser una función determinística
  versionada en código.
- Un LLM puede asistir en el diseño, la spec y la escritura del código (Stitch, Spec Kit,
  Claude Code), jamás en la ejecución de la app.

**Por qué**: las finanzas personales exigen resultados reproducibles y auditables.

### III. Reglas de dominio inmutables

Cambiarlas requiere confirmación explícita (principio VIII).

- **Dinero = entero.** Los montos MUST guardarse en la unidad mínima (CLP no tiene decimales),
  nunca como float. El campo `currency` MUST estar presente aunque v1 sea solo CLP.
  **Por qué**: los floats rompen los totales.
- **El ciclo es la unidad, no el mes.** Un ciclo abre el día que se abona el sueldo y cierra con
  el siguiente abono. Cubre un periodo (por defecto un mes, configurable: mensual, quincenal,
  semanal), pero sus límites los marca el abono, no el calendario. Solo hay un ciclo abierto a
  la vez; un ciclo cerrado MUST NOT editarse salvo reabriéndolo con un motivo. Todo reporte,
  presupuesto y cache MUST calcularse por ciclo.
  **Por qué**: el dinero de un sueldo se administra entre abonos, no entre el día 1 y el 31;
  sin esta regla el agente cae en mes calendario.
- **Presupuesto 50-30-20 por defecto.** Cada categoría pertenece a un grupo (necesidades, deseos
  o ahorro). Los grupos reparten el sueldo del ciclo en porcentajes (50/30/20 por defecto,
  configurables) y MUST sumar siempre 100 %. El ahorro se aparta primero, al abrir el ciclo.
  Pasarse del tope de un grupo avisa, MUST NOT bloquear.
  **Por qué**: es una regla de estructura, no de registro; el agente no debe inventar topes por
  categoría.
- **Idempotencia.** Un job repetido MUST NOT duplicar una transacción: cada recurrente se
  materializa una sola vez por (regla, fecha).
  **Por qué**: un duplicado descuadra el ciclo sin que nadie lo note.

### IV. Privacidad: datos ficticios (NON-NEGOTIABLE)

- Seeds, tests, capturas y pantallas de Stitch MUST usar datos ficticios.
- Cero secretos en el repo.

**Por qué**: el repo y los videos son públicos.

### V. Paridad de entornos y contrato

- **Mismo motor en local y en producción.** MongoDB en local (Docker) y en el deploy (Atlas);
  entre entornos solo cambian `MONGODB_URI` y `REDIS_URL`. Todo acceso a datos MUST pasar por
  Mongoose, desde `apps/api/src/db/`; prohibido el driver nativo en código de aplicación.
  **Por qué**: 12-factor (dev/prod parity): motores distintos esconden diferencias que solo
  aparecen en el deploy, y el driver nativo se salta las validaciones del schema.
- **Contrato antes que implementación.** La API se define en OpenAPI y el front depende del
  contrato, no del backend.
- **Configuración por entorno (12-factor).** Todo por `.env`, con `.env.example` versionado.
  **Por qué**: el mismo código corre local y en Render/Vercel.

### VI. Simplicidad

- Una dependencia nueva MUST tener justificación escrita en el plan.
- Las reglas de dominio (dinero, ciclo, presupuesto) MUST vivir en funciones puras, sin Nest,
  Mongoose ni I/O: reciben todo por argumento, incluidos la fecha de hoy y los IDs. Los
  servicios de Nest son una capa fina encima.

**Por qué**: una función pura se prueba en milisegundos y da siempre el mismo resultado.

### VII. SDD + BDD + TDD, tests primero (NON-NEGOTIABLE)

La spec dice qué y por qué (SDD); cada escenario Dado/Cuando/Entonces se vuelve un test de
aceptación que corre (BDD), y cada regla de dominio nace con su test unitario en rojo (TDD).
El agente MUST detenerse dos veces por slice: con los escenarios en rojo y al cerrarlo (detalle
en Flujo de desarrollo y calidad).

**Por qué**: es la única prueba de que el agente no inventó comportamiento.

### VIII. Comportamiento del agente

- **Sin comportamiento especulativo.** Si algo no está en la spec, no se construye; se pregunta
  (`/speckit-clarify`).
- **La constitución manda.** Si una instrucción la contradice, el agente MUST detenerse, avisar
  y pedir que se actualice la spec (o se enmiende la constitución) antes de tocar código.

### IX. Diseño: una sola fuente visual (DESIGN.md)

Esta constitución dice qué hace la app; `DESIGN.md` dice cómo se ve. Lo genera Stitch a partir
de esta constitución y vive versionado en la raíz del repo.

- `apps/web` MUST usar solo los tokens de `DESIGN.md`: ningún color, tipografía, espaciado ni
  radio escrito a mano.
- `/speckit-plan` y `/speckit-implement` MUST leer `DESIGN.md` en toda tarea de `apps/web`.
- `DESIGN.md` MUST pasar `npx @google/design.md lint DESIGN.md` sin errores ni avisos de
  contraste (contrast-ratio, WCAG AA).
- Si `DESIGN.md` choca con esta constitución, gana la constitución y se corrige `DESIGN.md`.
- Reglas de experiencia que Stitch y la web MUST respetar:
  - montos en CLP sin decimales y con separador de miles;
  - el ciclo se muestra con su rango de fechas (abono → siguiente abono), nunca como un mes
    calendario;
  - pasarse del tope de un grupo es un aviso, no un error;
  - necesidades sobre 50 % se señala, no se oculta.

**Por qué**: sin una fuente visual, cada pantalla inventa su estilo; con `DESIGN.md`, Stitch y
el agente dibujan la misma app.

## Stack y persistencia

- **Monorepo** pnpm workspaces: `apps/api` (NestJS), `apps/web` (React + Vite) y
  `packages/shared` (tipos y contrato). TypeScript strict en todo.
- **Persistencia**: MongoDB + Mongoose (`@nestjs/mongoose`). Schemas, conexión e índices viven
  en `apps/api/src/db/`. Lo que una base relacional daba gratis, acá es regla:
  - Montos: el schema MUST validar entero mayor que 0 (el `Number` de Mongoose acepta
    decimales).
  - Los validadores MUST correr también en las actualizaciones (`runValidators` global).
  - Un solo ciclo abierto: índice único parcial sobre `{ status: 'open' }`.
  - Idempotencia de recurrentes: índice único (regla, fecha).
  - Cerrar un ciclo y abrir el siguiente MUST ir en una transacción, así que Mongo corre como
    replica set, también en local.
  - Sin llaves foráneas: la integridad entre colecciones (por ejemplo, borrar una categoría con
    transacciones) MUST validarse en el servicio y tener test.
  - Los índices únicos son reglas de negocio, no optimización: MUST existir en todos los
    entornos, incluido Atlas.
  - Un cambio de forma en documentos ya guardados MUST llevar script de migración versionado.
- **Entornos**: un solo `docker-compose.yml` con Mongo y Redis. Dos modos que MUST funcionar:
  infra en Docker + `pnpm dev` (día a día, con hot reload) o todo en Docker con el perfil `app`
  (api y web construidas como en producción).
- **Redis, solo para dos cosas**: la cache del dashboard (`summary:{cycleId}`, se invalida al
  escribir una transacción del ciclo; si Redis cae, se degrada a consulta directa, no a error)
  y la cola BullMQ de recurrentes (job diario repetible). Nada más vive en Redis.
  **Por qué**: son la consulta más cara y la única tarea programada; sin ellas, Redis no
  estaría.
- **Contrato**: OpenAPI generado por Nest; `apps/web` consume tipos generados desde ese
  contrato.
- **Estilos**: tokens de `DESIGN.md` exportados a Tailwind v4 con
  `npx @google/design.md export --format css-tailwind DESIGN.md`.
- **Tests**: Jest (api: unitarios y de contrato) · Vitest (web) · Cucumber.js
  (`@cucumber/cucumber`) para los escenarios en Gherkin en español, contra la API levantada en
  memoria (Nest + supertest). Integración y escenarios corren contra un Mongo real con
  `mongodb-memory-server` (replica set), sin Docker.

## Flujo de desarrollo y calidad

Tres niveles, una cadena: SDD + BDD + TDD. No compiten: se apilan.

| Nivel | Responde | Asegura | Artefacto | En Spec Kit |
| --- | --- | --- | --- | --- |
| SDD · spec | ¿Construimos lo correcto, y por qué? | Intención (arquitectura) | Constitución, `spec.md`, `plan.md` | `/speckit-constitution`, `-specify`, `-clarify`, `-plan` |
| BDD · comportamiento | ¿El sistema hace lo que el usuario necesita? | Comportamiento (usuario) | Escenarios Dado/Cuando/Entonces → `.feature` ejecutables | Escenarios en `spec.md`; tareas de aceptación en `tasks.md` |
| TDD · código | ¿El código es correcto? | Corrección (unitario) | Tests unitarios del dominio | Tareas de test antes de cada regla; `/speckit-implement` |

Para todo cambio de comportamiento: sin spec no hay escenario; sin escenario no hay test; sin
test no hay código.

### Dos carriles: flujo completo o cambio menor

Casi todo va por el flujo completo. Un cambio menor no cambia comportamiento: un texto, un
estilo dentro de los tokens de `DESIGN.md`, documentación, una dependencia de parche o un
refactor sin cambios visibles. No pasa por `/speckit-specify`, `-plan` ni `-tasks`: se deja
escrito qué cambió y por qué (en el commit) y se hace, con la suite completa en verde.

- Si toca un escenario, una regla de dominio, el contrato de la API o la forma de los datos, no
  es menor: va por el flujo completo.
- Antes de un cambio menor, el agente MUST decir qué más podría romperse. El carril lo confirmo
  yo; en la duda, flujo completo.

**Por qué**: no todo merece una spec, pero todo cambio queda escrito y probado.

### Slices

Un slice es una User Story de la spec (P1, P2…): un corte vertical (contrato, dominio, API y
web) que se prueba y se demuestra solo. Se trabaja un slice a la vez, en orden de prioridad.

### Escenarios (BDD)

Cada historia MUST traer sus escenarios en Dado/Cuando/Entonces, con datos de ejemplo ficticios
y concretos (montos, fechas) y un ID (`@002-US1-E2`: spec, historia, escenario). Cada escenario
se vuelve un `.feature` en Gherkin en español (`# language: es`), en `specs/NNN-…/features/` y
con el mismo ID, que corre contra la API por HTTP: prueba comportamiento, no funciones
internas.

### Doble ciclo por slice, con dos paradas (NON-NEGOTIABLE)

1. **Rojo de afuera (BDD).** Los `.feature` del slice se escriben primero y se corren: MUST
   fallar por la razón correcta (falta la funcionalidad, no un error de compilación ni de
   configuración).
   - **Escenario de guarda.** Un escenario que solo verifica que algo no cambia o no aparece
     (por ejemplo, "un ingreso no cambia el presupuesto" o "restante $0, sin aviso") puede
     pasar en este paso si ese comportamiento ya existe por un slice anterior. El agente MUST
     listarlo aparte en la Parada 1 como guarda, con el motivo por el que pasa y el slice en
     que nació ese comportamiento. Los demás escenarios del slice MUST fallar igual.
   - No es guarda un escenario que pasa porque sus steps no verifican nada: el `Dado` MUST
     verificar el estado que la spec describe, y el `Cuando` MUST confirmar que la acción tuvo
     éxito, salvo que el escenario espere un rechazo.
2. **🛑 Parada 1: escenarios en rojo.** El agente MUST detenerse y mostrar cada `.feature`, el
   escenario de la spec que cubre y la salida en rojo. No escribe código de producción hasta
   recibir un "sigue".
3. **Ciclo de adentro (TDD).** Por cada regla de dominio que piden los escenarios: test
   unitario en rojo → el mínimo código para pasarlo → refactor. Cada test unitario MUST fallar
   antes de que exista su código, y el agente lo deja en su reporte.
4. **Verde de afuera.** Los escenarios del slice pasan. MUST NOT editar, saltar (`.skip`) ni
   borrar un test o un escenario para que pase: si uno está mal, se detiene y lo dice.
5. **🛑 Parada 2: slice completo.** El agente MUST detenerse y mostrar los escenarios en verde,
   la suite completa en verde (incluidos los slices anteriores), la cobertura y cómo probar el
   slice a mano (el Independent Test de `tasks.md`). El siguiente slice empieza solo con un
   "sigue".

Con cada "sigue" se hace un commit: `test(US1): …` con los escenarios en rojo aprobados y
`feat(US1): …` con el slice en verde. El historial del repo muestra el ciclo.

### Cómo lo aplican los comandos de Spec Kit

- `/speckit-specify`: cada historia MUST traer escenarios Dado/Cuando/Entonces con ID y datos
  concretos. Un escenario sin datos concretos no está listo.
- `/speckit-clarify`: un escenario ambiguo es una pregunta, no un supuesto del agente.
- `/speckit-plan`: define dónde viven los `.feature` y sus steps, y qué reglas del dominio van
  como funciones puras (las unidades del TDD).
- `/speckit-tasks`: cada slice abre con una tarea de aceptación por escenario (BDD), sigue con
  el test unitario de cada regla antes de su implementación (TDD) y cierra con su Checkpoint.
  En este proyecto los tests no son opcionales.
- Cada Checkpoint de `tasks.md` es una parada humana, no una verificación interna del agente.
- `/speckit-analyze`: un escenario sin su tarea de aceptación, o un slice sin tests, es
  CRITICAL.
- `/speckit-implement`: doble ciclo y las dos paradas de cada slice.

### Gates para cerrar un slice

- Cada escenario del slice tiene su `.feature` con el mismo ID, y está en verde.
- Suite completa en verde: un slice nuevo MUST NOT romper uno anterior.
- Cobertura ≥ 90 % en el dominio (dinero, ciclo, presupuesto).
- Lint y typecheck sin errores.
- Tests de contrato: la API cumple el contrato que dejó el plan (`contracts/`).
- Un bug se corrige escribiendo primero el escenario o el test que lo reproduce.

**Por qué**: SDD asegura que construimos lo correcto; BDD, que el sistema hace lo que el
usuario espera; TDD, que el código es correcto. Los escenarios en rojo son la spec convertida
en algo ejecutable: si no dicen lo que pedí, corregirlos ahí es barato porque todavía no hay
código. Y cada slice cerrado deja una base en verde: el siguiente se construye encima sin miedo
a romper lo anterior.

## Fuera de alcance (v1)

Multi-moneda, multiusuario, auth (entra con el deploy público), apps móviles, conexión a
bancos, varias fuentes de ingreso (v1 tiene un sueldo ancla: solo el sueldo abre y cierra
ciclos y es la base del reparto 50-30-20; un ingreso extra, como un reembolso o una venta, es
una transacción del ciclo que sube el saldo, no abre ni cierra un ciclo y no entra al reparto),
arrastrar el remanente de un ciclo al siguiente e IA en runtime (principio II).

## Gobernanza

- Esta constitución prevalece sobre cualquier otra práctica del repo, incluido `DESIGN.md`.
- **Enmiendas**: por escrito, con aprobación explícita y versión semver: MAJOR quita o redefine
  un principio, MINOR agrega uno o amplía una sección, PATCH aclara.
- **Cumplimiento**: `/speckit-plan` lo verifica en su Constitution Check y `/speckit-analyze`
  marca como CRITICAL cualquier conflicto con un MUST.

**Version**: 1.0.2 | **Ratified**: 2026-11-23 | **Last Amended**: 2026-11-27
