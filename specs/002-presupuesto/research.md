# Research: Presupuesto 50-30-20 del ciclo (002)

Fase 0 del plan. Cada decisión: qué se eligió, por qué y qué se descartó. El stack y lo que ya
decidió la 001 (fechas, dinero, errores, contrato, escenarios: research R1 a R13 de
[la 001](../001-transacciones/research.md)) no se discuten acá. Esto resuelve lo que la 002
agrega encima.

## R1. Qué se guarda y qué se deriva

- **Decision**: cada ciclo guarda sus porcentajes (`cycles.allocation: { needs, wants, savings }`,
  enteros). Los topes, el gastado, el restante, el ahorro apartado, lo disponible para gastar,
  los avisos y la señal se calculan al leer, con funciones puras, a partir del sueldo del ciclo,
  sus porcentajes y sus gastos.
- **Rationale**: el sueldo del ciclo puede cambiar (spec 001, FR-025) y los topes tienen que
  seguirlo (FR-005, `@002-US1-E3`). Si los topes se derivan, nunca quedan desfasados. Guardar
  los porcentajes por ciclo es lo que permite que un ciclo cerrado conserve su reparto
  (FR-008, SC-005, `@002-US4-E4`).
- **Alternatives considered**: guardar los topes en el ciclo (habría que recalcularlos en cada
  edición del sueldo y en cada cambio de porcentajes; riesgo de descuadre); leer siempre los
  porcentajes de la configuración (rompe `@002-US4-E4`).

## R2. Redondeo de los topes

- **Decision**: `needsCap = floor(salary × needs / 100)`, `wantsCap = floor(salary × wants / 100)`,
  `savingsCap = salary − needsCap − wantsCap`. Aritmética entera: `Math.floor((salary * pct) / 100)`.
  `salary × 100` cabe de sobra en un entero seguro de JS (2⁵³).
- **Rationale**: FR-002 y los escenarios `@002-US1-E2` (1.454.011 → 727.005 / 436.203 / 290.803)
  y `@002-US4-E5` (60/20/20 → 872.406 / 290.802 / 290.803). El ahorro nunca queda bajo su
  porcentaje y los tres suman el sueldo al peso (SC-001).
- **Alternatives considered**: redondeo al más cercano (los topes pueden sumar un peso de más o
  de menos); método del mayor resto (más complejo y no es lo que pide la spec).

## R3. Configuración de reparto

- **Decision**: colección `budget_settings` con un solo documento, `_id: 'current'`. Si no
  existe, la configuración vale 50/30/20 (FR-003): no hace falta seed ni migración para el
  default. `PUT /budget-settings` valida, hace upsert del documento y, en la misma transacción
  de Mongo, actualiza `allocation` del ciclo con `status: 'open'`, si existe (FR-008). Los
  ciclos `closed` y `reopened` no se tocan.
- **Rationale**: FR-007 y FR-008. El `_id` fijo garantiza un único documento sin índice extra.
  La transacción evita que la configuración y el ciclo abierto queden con porcentajes distintos
  si el proceso cae a mitad de camino (mismo criterio que R5 de la 001).
- **Alternatives considered**: guardar la configuración en `.env` (no es configuración de
  entorno, la cambia el usuario); guardarla solo en el ciclo abierto y copiarla al abrir el
  siguiente (sin ciclo abierto no habría dónde cambiarla).

## R4. El ciclo nuevo toma los porcentajes vigentes

- **Decision**: al registrar un sueldo (spec 001: primer ciclo o cierre + apertura), el ciclo
  que se abre recibe `allocation` = configuración vigente. Es un cambio en el servicio de
  sueldos de la 001: lee la configuración y la pasa a la creación del ciclo dentro de la misma
  transacción. Deshacer abono devuelve el ciclo anterior a `open` con su `allocation` intacta;
  un ciclo reabierto conserva la suya.
- **Rationale**: FR-008, `@002-US4-E5` y los casos borde "Deshacer abono" y "Ciclo reabierto"
  de la spec.
- **Alternatives considered**: aplicar la configuración vigente al ciclo que vuelve a `open` tras
  deshacer un abono (la spec pide "sus porcentajes de siempre").

## R5. Migración de ciclos existentes

- **Decision**: `allocation` es obligatorio en el schema de `cycles`. Los ciclos creados antes
  de la 002 no lo tienen, así que se agrega la migración versionada
  `apps/api/src/db/migrations/0001-cycle-allocation.ts`: pone 50/30/20 en todo ciclo sin
  `allocation` (`updateMany` con `$exists: false`), es idempotente y corre al arrancar la API,
  en `DatabaseModule`, después del chequeo de índices. Un runner mínimo ejecuta las migraciones
  de la carpeta en orden de nombre. No guarda registro de cuáles ya corrieron, porque cada una
  es idempotente.
- **Rationale**: la constitución pide script de migración versionado ante un cambio de forma
  (Stack y persistencia). Correrla al arrancar asegura que se aplique en todos los entornos,
  Atlas incluido, igual que los índices únicos. 50/30/20 es lo que esos ciclos usaban de hecho:
  antes de la 002 no había forma de cambiarlos.
- **Alternatives considered**: comando manual `db:migrate` (se olvida en el deploy y el
  presupuesto falla con ciclos viejos); un default en el schema de Mongoose (esconde el cambio
  de forma y no queda versionado); colección `migrations` con las ya aplicadas (no hace falta
  mientras todas sean idempotentes; se agrega cuando una no lo sea).

## R6. Gastado por grupo

- **Decision**: el gastado sale del campo `group` que ya guarda cada gasto (R6 de la 001: copia
  del grupo de la categoría, que sigue a la categoría solo en el ciclo abierto). El servicio trae
  los gastos del ciclo por `cycleId` (índice `{ cycleId, date }` de la 001) y la función pura
  `sumSpentByGroup` los suma. Sueldo, ingresos y transferencias no entran (FR-009).
- **Rationale**: `@002-US2-E5` (mover "Delivery" a deseos mueve su gastado del ciclo abierto) y
  `@002-US2-E6` (el cerrado no cambia) quedan cubiertos por la regla que la 001 ya implementa.
  Con ~10² gastos por ciclo, sumar en memoria es inmediato y la regla queda en una función pura.
- **Alternatives considered**: agregación `$group` en Mongo (la suma queda fuera de la función
  pura y del TDD); cache en Redis (la constitución lo reserva para el dashboard de la 003).

## R7. Avisos y señal: forma y texto

- **Decision**: la API devuelve los avisos ya armados, cada uno con:
  - `kind`: `over-cap` (necesidades o deseos sobre su tope), `savings-over-cap` (ahorro sobre su
    tope) o `needs-over-half` (señal de necesidades sobre 50 % del sueldo);
  - `group`, `amount` (el exceso, o lo gastado en necesidades en la señal), `tone` (`warning` o
    `positive`) y `message`, el texto exacto de la spec.

  Textos: "Te pasaste del tope de Necesidades por $10.000", "Te pasaste del tope de Deseos por
  $15.000", "Ahorraste $20.000 más de lo planeado" (`positive`) y "Necesidades supera el 50 % del
  sueldo ($780.000 de $1.500.000)" (`warning`). El texto lo arma una función pura del dominio con
  `formatClp` de `packages/shared`. Orden fijo: avisos de tope en orden necesidades, deseos,
  ahorro; la señal al final.
  Reglas: hay aviso si `spent > cap` (restante $0 no avisa, `@002-US3-E2`); hay señal si
  `2 × spentNeeds > salary`, en enteros, sin dividir (exactamente 50 % no señala, `@002-US3-E5`).
- **Rationale**: es el mismo criterio que R11 de la 001 para los errores. El texto tiene una
  sola fuente, los escenarios lo comparan tal cual y la web lo muestra sin recalcular. `tone` le
  dice a la web qué estilo usar sin comparar textos: `@002-US3-E7` pide el aviso de ahorro "sin
  estilo de advertencia".
- **Alternatives considered**: la API devuelve solo datos y la web arma el texto (dos fuentes
  para el texto que piden los escenarios); un booleano `over` por grupo sin lista de avisos (la
  web tendría que reimplementar la regla de la señal, contra el principio II).

## R8. Avisos al guardar un gasto

- **Decision**: las respuestas de `createTransaction` (201) y `updateTransaction` (200) agregan
  `budgetAlerts`, que siempre viene: es la lista de avisos y señal vigentes en el ciclo del
  gasto, filtrada a los grupos que tocó la operación. Esos grupos son el del gasto después de
  guardarlo y, si una edición le cambió la categoría a una de otro grupo, también el anterior.
  La señal entra si necesidades está entre los grupos tocados. En ingresos y transferencias,
  `budgetAlerts` es `[]`. Vale también en un ciclo reabierto. `deleteTransaction` sigue
  respondiendo 204 sin cuerpo: la spec pide el aviso al registrar o editar, no al borrar.
  Se calcula después de escribir, con la misma función que el presupuesto (R7).
- **Rationale**: Clarificación 2026-11-25 ("en los dos lugares"), FR-011 y FR-012, escenarios
  `@002-US3-E1`, `E3`, `E6` y `E7`. Agregar un campo a la respuesta no rompe a la 001: su
  contrato no prohíbe propiedades adicionales en `Transaction`.
- **Alternatives considered**: un endpoint aparte que la web consulta después de guardar (dos
  llamadas y una carrera entre ambas); devolver todos los avisos del ciclo (la clarificación
  pide los de los grupos que tocó el gasto).

## R9. Contrato acumulativo entre specs

- **Decision**: `specs/002-presupuesto/contracts/openapi.yaml` trae solo lo que la 002 agrega:
  rutas nuevas, schemas nuevos y las operaciones de la 001 que cambia (`createTransaction` y
  `updateTransaction`, que ahora responden `TransactionSaved`). Sus `$ref` apuntan a
  `#/components/...` y se resuelven sobre el contrato combinado. El harness de contrato de la 001
  (`contract-helper.ts`) pasa a cargar todos los `specs/*/contracts/openapi.yaml` en orden de
  número y los combina: una operación con el mismo método y ruta reemplaza a la anterior, y los
  `components` se unen con la misma regla (un nombre repetido reemplaza al anterior). La 002
  solo redefine `Error`, para sumar sus dos códigos nuevos al enum.
- **Rationale**: constitución V ("contrato antes que implementación") sin copiar el contrato de
  la 001 en la 002. Cada spec deja escrito lo que cambió, y los tests validan contra el
  contrato vigente.
- **Alternatives considered**: copiar el contrato completo en cada spec (dos fuentes que se
  desincronizan); editar el contrato de la 001 (la 001 dejaría de describir lo que entregó);
  `$ref` entre archivos (ajv necesita resolver referencias externas, más configuración).

## R10. Operaciones nuevas

- **Decision**:
  - `GET /cycles/open/budget`: presupuesto del ciclo abierto. Sin ciclo abierto responde
    `404 NO_OPEN_CYCLE` con el mensaje de la 001, "Abre el ciclo registrando tu sueldo"
    (FR-014, `@002-US1-E4`).
  - `GET /cycles/{id}/budget`: presupuesto de cualquier ciclo, abierto, cerrado o reabierto
    (FR-013, `@002-US2-E6`, `@002-US4-E4`).
  - `GET /budget-settings` y `PUT /budget-settings`: leer y cambiar los porcentajes (FR-007).
    El `PUT` pide los tres porcentajes y responde la configuración guardada.
  - Errores nuevos (`422`): `INVALID_PERCENTAGE`, "Cada porcentaje debe ser un número entero
    entre 0 y 100", y `PERCENTAGES_SUM`, "Los porcentajes deben sumar 100 % (suman 95 %)". Se
    valida primero cada valor y después la suma. Igual que con los montos (R3 de la 001), el DTO
    acepta cualquier valor y el dominio decide: un decimal, un string o un número fuera de
    rango responden `INVALID_PERCENTAGE`.
- **Rationale**: un recurso por pregunta de la pantalla; los escenarios corren contra la API.
- **Alternatives considered**: incluir el presupuesto dentro de `Cycle` (engorda cada respuesta
  de ciclos de la 001 con cálculos que la pantalla de transacciones no usa); `PATCH` parcial de
  porcentajes (cambiar uno solo nunca suma 100).

## R11. Web: una segunda pantalla sin router

- **Decision**: la web pasa a tener dos pantallas principales, Transacciones (001) y
  Presupuesto (002). `App` muestra una navegación con dos entradas: barra lateral de 260 px en
  escritorio y pestañas arriba en móvil, según DESIGN.md (Layout). La pantalla activa vive en
  `location.hash` (`#/transacciones`, `#/presupuesto`) con un hook propio de ~20 líneas, así un
  recargo conserva la pantalla. La 003 agregará la tercera entrada.
  La pantalla de presupuesto muestra el selector de ciclo (abierto por defecto, y cualquier
  cerrado o reabierto por su rango), primero el ahorro apartado y después lo disponible para
  gastar (FR-004), la barra 50-30-20 de DESIGN.md (Components §2), una tarjeta por grupo con
  tope, gastado y restante, los avisos y un formulario de porcentajes. Al guardar un gasto, el
  formulario de transacciones de la 001 muestra los `budgetAlerts` de la respuesta.
- **Rationale**: constitución VI (simplicidad). Dos o tres rutas fijas no justifican una
  dependencia nueva.
- **Alternatives considered**: `react-router` (dependencia para tres pantallas sin parámetros);
  todo en una pantalla (la constitución pide una pantalla principal por spec).

## R12. Diseño: tokens y un choque con DESIGN.md

- **Decision**:
  - Aviso de tope y señal de necesidades: tokens `warning` y `warning-container`, que agrega la
    001 en T013. Aviso de ahorro (`tone: positive`): `group-savings` y
    `group-savings-container`. Barra y tarjetas de grupo: `group-needs`, `group-wants` y
    `group-savings` (también de T013). La 002 no agrega tokens.
  - El ancho de cada segmento de la barra sale de los datos (porcentaje del sueldo), como
    `style={{ width: '50%' }}`. No es un token de diseño escrito a mano: es un valor de datos.
  - **Choque**: el texto de DESIGN.md (Colors, Status & Balance Diagnostics) pone "Over Budget"
    junto a Overdraft, en rojo (`#DC2626`). La constitución dice que pasarse del tope es un
    aviso, no un error (principios III y IX). Gana la constitución: se corrige el texto de
    DESIGN.md para mover "Over Budget" a la línea de "Cycle Warning" (ámbar) y se vuelve a
    correr el lint. Es un cambio menor (documentación, sin tokens nuevos), con commit propio
    `docs(design)`. Carril confirmado por el usuario el 2026-11-28 (constitución, Dos
    carriles); DESIGN.md ya corregido.
  - "Hero Cycle Card · Disponible Real del Ciclo" de DESIGN.md descuenta cuentas fijas
    pendientes; la 002 muestra "Disponible para gastar" = sueldo − ahorro apartado (FR-004). Las
    cuentas pendientes no están en ninguna spec: no se construyen (principio VIII). No es choque:
    la web usa el texto de la spec.
- **Rationale**: principio IX (solo tokens, la constitución gana sobre DESIGN.md).
- **Alternatives considered**: usar `error` para el aviso de tope, como sugiere DESIGN.md
  (contradice la constitución); un token nuevo `positive` para el aviso de ahorro (`group-savings`
  ya significa ahorro y es verde).

## R13. Escenarios BDD de la 002

- **Decision**: `.feature` en `specs/002-presupuesto/features/`, uno por historia, con los tags
  `@002-USn` y `@002-USn-En`. `apps/api/cucumber.cjs` ya carga `specs/*/features/**`. Se
  reutilizan los steps de la 001 (cuentas, categorías, sueldo, gastos, ingresos,
  transferencias). Los steps nuevos van en `apps/api/test/acceptance/steps/budget.steps.ts`.
  - Montos y rangos se afirman con los helpers de test de la 001 (R10): `"-$15.000"` → `-15000`.
  - Avisos y señal: se compara `message` tal cual y, cuando el escenario lo dice, `tone`
    ("sin estilo de advertencia" → `positive`). "Al guardarlo" se afirma sobre `budgetAlerts`
    de la respuesta del `POST` o `PATCH`; "en el presupuesto", sobre `GET .../budget`.
  - **Precondición de porcentajes**: en US3, "Dado … con porcentajes 60/20/20" escribe la
    configuración y el `allocation` del ciclo abierto con el helper de fixtures de la 001
    (`apps/api/test/acceptance/support/fixtures.ts`). Así US3 (`E4`, `E5`) no espera a US4, que
    es la que entrega `PUT /budget-settings`. Es el fixture temporal que la 001 usa en US1-E10 y
    US4-E9: al cerrar US4, el fixture se reemplaza por la llamada a la API y `@002-US3` tiene que
    seguir en verde.
  - **Sin `Antecedentes`**: los escenarios abren con el step explícito `Dado el contexto común`,
    igual que spec.md. Un `Antecedentes` correría también en los escenarios sin ciclo abierto
    (`@002-US1-E4`, `E5`) o con un ciclo cerrado (`@002-US2-E6`, `@002-US4-E4`) y los haría
    fallar por configuración.
  - **Steps que verifican** (constitución 1.0.2, escenario de guarda): un `Dado` que describe un
    estado lo comprueba (`@002-US3-E3`: deseos con restante -$15.000 y aviso), y un `After` con
    tag `@002` hace fallar el escenario si una respuesta ≥ 400 no la consumió el step
    `se rechaza con el mensaje …`. Así `@002-US4-E4` falla en rojo por el `PUT` inexistente.
  - **Guardas esperadas en la Parada 1**: `@002-US2-E2` (US1 no suma transacciones),
    `@002-US3-E2` y `@002-US3-E5` (sin avisos desde US1 y el stub de T007).
  - "El ahorro aparece primero" (`@002-US1-E5`): el escenario afirma `savingsSetAside` y
    `availableToSpend`; el orden en pantalla lo cubre un test de Vitest de la pantalla, porque
    es presentación.
- **Rationale**: constitución, Flujo de desarrollo; slices que se prueban solos y en orden de
  prioridad.
- **Alternatives considered**: reordenar US4 antes de US3 (la constitución pide orden de
  prioridad); que la precondición llame al `PUT` (US3 quedaría bloqueada hasta US4).

## R14. Dependencias nuevas (principio VI)

Ninguna. La 002 usa lo que instala la 001. Redis sigue sin usarse: el presupuesto se calcula al
leer, y la cache `summary:{cycleId}` es de la 003.
