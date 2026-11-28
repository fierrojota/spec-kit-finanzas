# Research: Dashboard del ciclo (003)

Fase 0 del plan. Cada decisión dice qué se eligió, por qué y qué se descartó. Acá no se vuelve a
discutir lo que ya decidieron la [001](../001-transacciones/research.md) (fechas, dinero, errores,
contrato, escenarios) ni la [002](../002-presupuesto/research.md) (topes, gastado por grupo,
avisos, contrato acumulativo). Esto resuelve lo que la 003 agrega encima.

## R1. Qué se calcula y de dónde sale

- **Decision**: el dashboard no se guarda: se deriva al leer, con funciones puras, desde lo que
  la 001 y la 002 ya guardan:
  - el ciclo y su sueldo (`cycles`, `salaryTransactionId`);
  - los porcentajes del ciclo (`cycles.allocation`, 002);
  - las transacciones del ciclo (`cycleId`), con su `type`, `group` y `categoryId`;
  - los nombres actuales de las categorías.

  Los topes, el gastado por grupo y los avisos se toman de las funciones de la 002
  (`computeCaps`, `sumSpentByGroup`, `budgetAlerts`), sin volver a escribirlas. La 003 agrega
  encima el % ejecutado, el desglose por categoría, Gastado y Ahorrado, Otros ingresos y el
  avance del ciclo.
- **Rationale**: los datos están al día por construcción (FR-012, SC-003). Una sola regla por
  cálculo: si la 003 recalculara topes o avisos, habría dos fuentes que se pueden
  desincronizar con la pantalla Presupuesto (FR-005: "los mismos textos y tonos").
- **Alternatives considered**: guardar totales por ciclo y actualizarlos en cada escritura
  (riesgo de descuadre, y cada cambio de grupo, sueldo o porcentajes obliga a recalcular);
  llamar por HTTP al endpoint de presupuesto (acopla dos controladores y duplica lecturas).

## R2. % ejecutado y redondeo

- **Decision**: función pura `percentOf(part, whole)`. Si `whole = 0` devuelve `null`; si no,
  `Math.floor((part * 100) / whole)`, solo con enteros y sin dividir antes de multiplicar. La
  usan:
  - el % ejecutado del grupo: `spent ÷ cap` (FR-003);
  - el % de la categoría: `spent de la categoría ÷ cap del grupo` (FR-007, Clarificación);
  - Gastado y Ahorrado como % del sueldo (FR-002).

  `null` significa "Sin tope" (FR-004, `@003-US1-E7`). El sueldo nunca es 0 (spec 001), así que
  el % del sueldo nunca es `null`.
- **Rationale**: los escenarios lo fijan: $45.990 de $750.000 da 6 %, $449.999 de $450.000 da
  99 % y $495.000 de $450.000 da 110 % (`@003-US1-E2`, `E3`). `part × 100` cabe de sobra en un
  entero seguro de JS. Con `null`, la web no tiene que decidir qué hacer con un tope $0.
- **Alternatives considered**: redondear al más cercano ("100 %" aparecería antes de llegar al
  tope, contra el caso borde de redondeo); devolver `Infinity` o `0` con tope $0 (la web tendría
  que reinterpretarlo).

## R3. Gastado, Ahorrado y Otros ingresos

- **Decision**:
  - `spent` (Gastado) = gastado de necesidades + gastado de deseos;
  - `saved` (Ahorrado) = gastado de ahorro.

  Los dos salen de `sumSpentByGroup` de la 002 y van con su % del sueldo (`percentOf`).
  `otherIncome` = suma de las transacciones `income` del ciclo; es el mismo total que la 001
  expone como `Cycle.totals.incomes` (`cycleTotals`). Sueldo y transferencias no entran en
  ninguno (FR-002, FR-006). La API devuelve `otherIncome: 0` cuando no hay ingresos extra, y la
  web oculta la línea.
- **Rationale**: Clarificaciones Q1 y Q2. Con `@003-US1-E1` (Gastado $240.000, 16 %; Ahorrado
  $300.000, 20 %) y `@003-US1-E8` (Otros ingresos $35.000, gastado $0, topes intactos).
- **Alternatives considered**: `otherIncome: null` sin ingresos (dos formas de decir "no hay";
  ocultar la línea es presentación).

## R4. Desglose por categoría

- **Decision**: función pura `sumSpentByCategory(transactions)`. Agrupa los `expense` por
  `(group, categoryId)`: toma el `group` guardado en el gasto (R6 de la 001), no el grupo actual
  de la categoría. Cada fila lleva `categoryId`, `group` y `spent`. El servicio resuelve el
  nombre actual con una sola consulta a `categories` por los ids presentes. `buildGroupExecution`
  ordena las filas por `spent` descendente y, a igual gasto, por nombre con
  `localeCompare(…, 'es-CL')`. Solo aparecen categorías con gastos (`@003-US2-E2`). Cada fila
  trae su % sobre el tope del grupo, o `null` si el tope es $0.
- **Rationale**:
  - FR-008 y `@003-US2-E4`, `@003-US3-E4`: en el ciclo abierto, la 001 ya reescribe
    `transactions.group` al cambiar el grupo de la categoría; en un cerrado o reabierto no lo
    toca. Agrupar por el `group` del gasto da justo ese comportamiento.
  - El nombre se resuelve al leer porque una categoría renombrada se muestra con su nombre
    actual (caso borde).
  - Con ~10² gastos por ciclo, sumar en memoria es inmediato y la regla queda en una función pura
    (mismo criterio que R6 de la 002).
- **Alternatives considered**: agrupar por el grupo actual de la categoría (rompe
  `@003-US3-E4`); `$group` en Mongo (la regla queda fuera del TDD); guardar el nombre en el
  gasto (un renombre dejaría nombres viejos).

## R5. Avance del ciclo

- **Decision**: función pura `cycleProgress(cycle, today)`. Devuelve `null` si el ciclo no está
  `open` (FR-013, `@003-US4-E4`). Si está abierto:
  - `day = daysBetween(startDate, today) + 1`;
  - `totalDays = daysBetween(startDate, expectedNextDate)`.

  Según `today`, frente a `expectedNextDate`:

  | Estado | Cuándo | `totalDays` | `daysLeft` | `dayLabel` | `nextPaymentLabel` |
  | --- | --- | --- | --- | --- | --- |
  | `in-progress` | `today < expectedNextDate` | el valor calculado | `daysBetween(today, expectedNextDate)` | "Día 8 de 30" | "Faltan 23 días para el próximo abono (estimado)" |
  | `due-today` | `today = expectedNextDate` | `null` | `null` | "Día 31" | "El abono estimado es hoy" |
  | `overdue` | `today > expectedNextDate` | `null` | `null` | "Día 34" | "El abono estimado era el 28-12-2026" |

  Los textos los arma el dominio, con `formatDate` de `packages/shared`. Con `daysLeft = 1`, la
  etiqueta dice "Falta 1 día para el próximo abono (estimado)".

  `daysBetween(a, b)` es nueva en `domain/dates.ts`: resta días de calendario sobre fechas ISO
  en UTC, igual que `addDays` de la 001.
- **Rationale**: FR-013, Clarificación Q2 y los escenarios `@003-US4-E1` a `E3`:
  - 28-11 → 05-12 son 7 días, así que hoy es el día 8;
  - 28-11 → 28-12 son 30 días;
  - 05-12 → 28-12 son 23 días.

  Mismo criterio que R7 de la 002: el texto que piden los escenarios tiene una sola fuente, la
  API, y la web no lo recalcula. Un `status` estable le permite a la web elegir el estilo sin
  comparar textos.
- **Alternatives considered**: que la web arme los textos desde `day` y `totalDays` (dos fuentes
  para el texto de los escenarios); contar con `Date` y husos horarios (R1 de la 001: las fechas
  de dominio son días).

## R6. Operaciones nuevas y lista de ciclos

- **Decision**:
  - `GET /cycles/open/dashboard`: dashboard del ciclo abierto. Sin ciclo abierto responde
    `404 NO_OPEN_CYCLE` con el mensaje "Abre el ciclo registrando tu sueldo", el mismo de la 001
    y la 002 (FR-011, `@003-US1-E4`).
  - `GET /cycles/{id}/dashboard`: dashboard de cualquier ciclo, abierto, cerrado o reabierto
    (FR-010). Un id inexistente responde `404 NOT_FOUND`.
  - La lista de ciclos es `listCycles` de la 001, que ya los devuelve del más reciente al más
    antiguo. El abierto siempre es el más reciente, porque el siguiente abono cierra al anterior.
    La web elige el abierto por defecto. La 003 no agrega endpoint de lista.
  - Sin errores nuevos: `NO_OPEN_CYCLE` y `NOT_FOUND` ya existen. El contrato de la 003 no
    redefine `Error`.
- **Rationale**: un recurso por pregunta de la pantalla, igual que R10 de la 002. El orden de
  la lista (FR-010) ya lo entrega la 001; lo nuevo de `@003-US3-E2` es que cada ciclo listado
  abre su dashboard.
- **Alternatives considered**: sumar el dashboard a la respuesta de `Budget` (cambia un contrato
  cerrado y engorda la pantalla Presupuesto); `GET /dashboard?cycleId=` (rompe la convención de
  rutas de la 002).

## R7. Cache `summary:{cycleId}` en Redis

- **Decision**: el resumen del ciclo se guarda en Redis con la clave `summary:{cycleId}`, como
  fija la constitución (Stack y persistencia).
  - **Qué se cachea**: solo la parte que depende de la base: sueldo, otros ingresos, topes,
    gastado por grupo, filas por `categoryId` y avisos. El avance (depende de "hoy") y los
    nombres de categoría (pueden cambiar sin tocar el ciclo) se calculan en cada lectura.
  - **Puerto**: `SummaryCache { get, set, invalidate(...cycleIds) }` en
    `apps/api/src/dashboard/summary-cache.ts`, con tres adaptadores:
    - `RedisSummaryCache` (`ioredis`) cuando hay `REDIS_URL`;
    - `NoopSummaryCache` cuando no hay;
    - `MemorySummaryCache`, solo en tests: los escenarios corren con cache, así un olvido de
      invalidación falla en verde.
  - **Degradación**: el cliente usa `enableOfflineQueue: false`, `maxRetriesPerRequest: 1` y
    `commandTimeout` de 200 ms. Si un `get`, `set` o `invalidate` falla, el adaptador registra un
    `warn` y sigue como si no hubiera cache: el dashboard se calcula directo y nunca responde
    error por Redis.
  - **Sin TTL**: la vigencia la da la invalidación explícita. Un TTL escondería en los tests una
    invalidación olvidada.
  - **Versión del valor**: el valor guarda `SUMMARY_VERSION` junto al resumen, y `get` trata un
    valor de otra versión como ausente. Se sube cuando cambia la forma de lo cacheado (US2 suma
    las filas por categoría). Sin eso, Redis serviría resúmenes con la forma vieja hasta la
    próxima escritura. La clave sigue siendo `summary:{cycleId}`.
  - **Invalidación**: después de que la escritura confirma (fuera de la transacción de Mongo), se
    invalidan los ciclos que tocó. El detalle por operación está en data-model.md, sección Cache.
- **Rationale**: la constitución reserva Redis para esta cache y pide que se invalide al escribir
  y que, si Redis cae, se degrade sin error. Con eso se cumplen FR-012 y SC-003 (0 casos
  desactualizados) y SC-005. Al dejar "hoy" y los nombres fuera de la cache, no hace falta
  invalidar por el paso del tiempo ni al renombrar.
- **Riesgo aceptado**: una lectura que empezó antes de una escritura puede guardar un resumen
  viejo después de la invalidación. Con un usuario único y lecturas de milisegundos, es
  improbable. Si pasa, se corrige con la escritura siguiente. Se deja escrito y no se agrega
  control de concurrencia.
- **Alternatives considered**:
  - sin cache: SC-005 se cumple igual con 300 gastos, pero la constitución la pide;
  - cachear también el avance: obliga a invalidar cada día;
  - invalidar con eventos (`@nestjs/event-emitter`): dependencia nueva para seis llamadas
    directas;
  - `ioredis-mock` en los tests: dependencia; el adaptador en memoria son ~15 líneas;
  - `redis-memory-server`: descarga un binario en CI; el adaptador real se prueba con un cliente
    falso y a mano con Docker (quickstart).

## R8. Web: el dashboard, pantalla inicial

- **Decision**:
  - **Navegación**: la navegación de la 002 (`useHashScreen`, sin router) suma la entrada
    Dashboard (`#/dashboard`) y la pone primera. Sin hash, o con un hash desconocido, abre el
    dashboard (FR-015). Esto cambia el default de la 002, que era Transacciones. El test de
    Vitest de `useHashScreen` que afirma ese default se actualiza en US1, y se avisa en la
    Parada 1 por qué: el cambio de comportamiento viene de FR-015 (Clarificación Q3), no de un
    test que se ajusta para pasar.
  - **Pantalla**:
    - selector de ciclo: uno solo, `components/CycleSelector.tsx`. Lo crea la 001 (T138) y la 002
      (T052) lo mueve a `components/` para usarlo en Presupuesto; el dashboard lo reutiliza;
    - resumen: rango, sueldo, Otros ingresos si es mayor que 0, Gastado y Ahorrado;
    - una tarjeta por grupo: tope, gastado, % o "Sin tope", una barra con ancho
      `min(%, 100)` y, debajo, sus categorías. Si no hay gastos, "Sin gastos en este grupo";
    - los avisos (`AlertBanner` de la 002);
    - en el ciclo abierto, la tira de avance (DESIGN.md, Components §1).
  - **Estilo de advertencia** de un grupo sobre 100 % (FR-005): se aplica cuando `alerts` trae un
    aviso `over-cap` de ese grupo. Ahorro trae `savings-over-cap` con `tone: positive` y no se
    pinta en ámbar (`@003-US1-E3`). La web no compara números.
- **Rationale**: principio VI (sin router para tres pantallas) y principio IX (componentes de
  DESIGN.md). La regla de cuándo hay aviso vive en un solo lugar, el dominio de la 002.
- **Alternatives considered**: `react-router` (dependencia para tres rutas fijas); que la web
  marque la advertencia con `percent > 100` (repite la regla del aviso y fallaría con ahorro).

## R9. Diseño: tokens y lo que DESIGN.md propone y la spec no pide

- **Decision**:
  - **Tokens**: los de la 001 (T013): `group-needs`, `group-wants`, `group-savings` y sus
    `-container`, `warning` y `warning-container`. Las categorías van en un pozo hundido
    (DESIGN.md, Depth Principles), con el token de superficie que ya usa la 001. La 003 no
    agrega tokens.
  - **Anchos de data**: el ancho de la barra de un grupo y la posición en la tira de avance salen
    de los datos (`style={{ width: '20%' }}`), igual que la barra de la 002 (R12). No son tokens
    escritos a mano.
  - **Lo que no se construye** (principio VIII):
    - DESIGN.md (Components §1) propone mostrar junto al contador el "porcentaje del ciclo
      consumido", y la spec no lo pide: quedó fuera en el clarify. Se muestra solo "Día X de Y"
      y los días que faltan.
    - Components §2 propone, al pasar el cursor, desvío y cuota restante: no está en la spec de
      la 003 (el restante es de la pantalla Presupuesto).
    - "Disponible Real del Ciclo" sigue fuera (Assumptions de la spec).

    No son choques con la constitución: la web sigue la spec.
  - **"Over Budget" en rojo**: es el mismo choque que R12 de la 002. Si al empezar la web de la
    003 la corrección de DESIGN.md no está hecha, el dashboard igual usa `warning`, que es lo que
    exige la constitución.
- **Rationale**: principio IX (solo tokens; gana la constitución) y principio VIII.
- **Alternatives considered**: construir el % del ciclo consumido porque DESIGN.md lo dibuja (la
  spec manda sobre el diseño en qué se muestra).

## R10. Escenarios BDD de la 003

- **Decision**: un `.feature` por historia en `specs/003-dashboard/features/`, con los tags
  `@003-USn` y `@003-USn-En`. Se reutilizan los steps de la 001 y la 002 (cuentas, categorías,
  sueldo, gastos, ingresos, transferencias, porcentajes, cerrar y reabrir ciclos). Los steps
  nuevos van en `apps/api/test/acceptance/steps/dashboard.steps.ts`.
  - **"Dado el contexto común"**: la 002 lo define en `budget.steps.ts` con su contexto. La 003
    tiene otro (suma "Transporte" y "Streaming"). Cucumber no admite dos definiciones del mismo
    texto. Por eso:
    - el step pasa a `apps/api/test/acceptance/support/common-context.ts`;
    - un `Before` guarda en el `World` la spec del escenario, leída de su tag `@00N-…`;
    - el step aplica el contexto de esa spec.

    Gherkin queda igual a spec.md. La suite `@002-*` tiene que seguir en verde después del
    movimiento.
  - **Hook `After`**: el de la 002 pasa a cubrir `@002 or @003`: falla si una respuesta ≥ 400 no
    la consumió un step de rechazo o de mensaje. En `@003-US1-E4`, el 404 lo consume
    `se muestra el mensaje "Abre el ciclo registrando tu sueldo"`, que además verifica que el
    cuerpo no trae montos ("ningún monto").
  - **Steps que verifican** (constitución 1.0.2). Ejemplo: en `@003-US1-E6`, "ya vi el
    dashboard con necesidades en 20 %" hace el `GET` y lo afirma. Con eso también llena la
    cache, y el escenario prueba la invalidación.
  - **Cómo se traducen los textos de pantalla**:

    | Texto en el escenario | Qué afirma el step |
    | --- | --- |
    | "Gastado $240.000 (16 % del sueldo)" | `spent.amount` y `spent.percentOfSalary` |
    | "necesidades 20 % ejecutado ($150.000 de $750.000)" | `executedPercent`, `spent` y `cap` del grupo |
    | "con estilo de advertencia" | hay un `over-cap` de ese grupo en `alerts` (R8) |
    | "Sin tope" | `executedPercent: null` |
    | "Otros ingresos $35.000" | `otherIncome` |
    | "Día 8 de 30" y "Faltan 23 días…" | `progress.dayLabel` y `progress.nextPaymentLabel`, tal cual |
    | "no se muestra el avance" | `progress: null` |
    | "ningún conteo negativo" | `day` ≥ 1; `totalDays` y `daysLeft` en `null` o ≥ 1; `dayLabel` cumple `/^Día \d+( de \d+)?$/` (la fecha de la etiqueta lleva "-") |
    | "elijo ese ciclo" | busca el id en `GET /cycles` por su rango y llama a `GET /cycles/{id}/dashboard` |
    | "veo la lista de ciclos" | `GET /cycles` y, por cada ciclo, `GET /cycles/{id}/dashboard` responde 200 |
    | "el abierto está elegido" | el primero de la lista es el `open` y coincide con `GET /cycles/open/dashboard`; la selección por defecto en pantalla la cubre un test de Vitest |

  - **Escenario movido**: el de un ciclo cerrado con una categoría que cambió de grupo se
    escribió primero como US2-E5. Necesita `GET /cycles/{id}/dashboard`, que entrega US3, así
    que US2 no podía cerrar en verde. Pasa a ser `@003-US3-E4`, y el antiguo US2-E6 queda como
    `@003-US2-E5`. El comportamiento no cambia.
  - **Guarda esperada en la Parada 1**:
    - `@003-US4-E4`, sin avance en un ciclo cerrado: pasa porque desde US1 el contrato trae
      `progress: null` y desde US3 se puede pedir el dashboard de un ciclo cerrado; nació en
      US3 de la 003.

    `@003-US3-E2` no es guarda: afirma un orden y una selección, no que algo no cambia o no
    aparece (constitución 1.0.2). Su `Cuando` abre el dashboard de cada ciclo listado, así que
    falla en rojo como el resto de US3.

    Los demás escenarios fallan. En US1 falta el endpoint. En US2, `categories` llega vacío. En
    US3 falta `GET /cycles/{id}/dashboard`. En US4, `progress` es `null`.
- **Rationale**: constitución, Flujo de desarrollo; slices que se prueban solos y en orden de
  prioridad.
- **Alternatives considered**: renombrar el step a "el contexto común del dashboard" (Gherkin
  distinto de spec.md); un contexto único que sirva a la 002 y la 003 (agrega categorías a los
  escenarios de la 002 y cambia lo que verifican); entregar `GET /cycles/{id}/dashboard` en US1
  (`@003-US3-E1` pasaría en rojo sin ser guarda).

## R11. SC-005: 300 gastos en menos de 1 s

- **Decision**: test de integración `apps/api/test/integration/dashboard-performance.spec.ts`.
  Contra `MongoMemoryReplSet`, crea un ciclo con 300 gastos repartidos en 5 categorías y mide
  `GET /cycles/open/dashboard` sin cache (`NoopSummaryCache`), con supertest. Meta: < 1 s. Se
  anota el tiempo medido en la Parada 2 de US2, el slice que completa el cálculo. SC-004
  (< 5 s desde que se abre la app) se cronometra a mano, como en la 002.
- **Rationale**: SC-005 es medible y tiene que poder romperse en CI. Se mide sin cache porque es
  el peor caso.
- **Alternatives considered**: medir solo a mano (no detecta regresiones); medir con cache (no
  prueba nada del cálculo).

## R12. Dependencias nuevas (principio VI)

| Dependencia | Dónde | Por qué |
| --- | --- | --- |
| `ioredis` | api | Cliente de Redis para la cache `summary:{cycleId}` que fija la constitución. Es el que usa BullMQ, así que la 004 no suma otro cliente. Trae sus tipos |

Nada más. `REDIS_URL` ya está en `.env.example` desde la 001. La validación de entorno lo deja
opcional: sin él, la API corre con `NoopSummaryCache`. No hay variables nuevas.
