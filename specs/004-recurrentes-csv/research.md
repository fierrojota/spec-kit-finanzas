# Research: Recurrentes e importación CSV (004)

Fase 0 del plan. Cada decisión dice qué se eligió, por qué y qué se descartó. No se vuelve a
discutir lo que ya decidieron la [001](../001-transacciones/research.md) (fechas, dinero,
errores, contrato, escenarios, `Clock`), la [002](../002-presupuesto/research.md) (avisos,
contrato acumulativo, migraciones) ni la [003](../003-dashboard/research.md) (cache
`summary:{cycleId}`, contexto común por spec, `ioredis`). Esto resuelve lo que la 004 agrega.

## R1. Qué se guarda: recurrente y fecha procesada

- **Decision**: dos colecciones nuevas.
  - `recurrings`: la regla. Nombre, tipo (`expense` o `income`), monto, moneda, cuenta,
    categoría (solo gastos), periodo, fecha de inicio, fecha de término opcional, estado
    (`active`, `paused` o `ended`) y sus pausas (`pauses: [{ from, to }]`).
  - `recurring_occurrences`: una por recurrente y fecha procesada, con su resultado
    (`registered` con su `transactionId`, `rejected` con `code` y `message`, o `skipped` por
    pausa). **Índice único `{ recurringId: 1, date: 1 }`**: es la regla de idempotencia de la
    constitución (principio III; Stack y persistencia: "índice único (regla, fecha)").

  La próxima fecha no se guarda: se deriva de la regla y de cuántas fechas ya se procesaron
  (R2). El estado sí se guarda, porque `ended` es final (Clarificación Q4) y `paused` depende
  de una acción del usuario.
- **Rationale**:
  - FR-004 y SC-002: la fecha procesada existe aunque la transacción registrada se borre o se
    edite, así que el gasto no se vuelve a crear (`@004-US1-E4`).
  - FR-006 y SC-003: una fecha rechazada queda escrita con su motivo y no se reintenta, porque
    ya está procesada (`@004-US1-E7`).
  - Con el índice único, dos ejecuciones simultáneas no pueden registrar la misma fecha aunque
    la validación del servicio falle (mismo criterio que R4 de la 001).
- **Alternatives considered**:
  - un índice único sobre `transactions` (`recurringId`, `date`): se pierde al borrar el gasto,
    y el recurrente lo volvería a crear (rompe `@004-US1-E4`);
  - guardar `nextDate` en la regla: es una segunda fuente que se puede desincronizar de las
    fechas procesadas;
  - guardar la historia embebida en la regla: crece sin tope y el índice único tiene que ser
    sobre una colección propia.

## R2. Fechas de un recurrente

- **Decision**: funciones puras en `apps/api/src/domain/recurring.ts`:
  - `occurrenceAt(start, period, n)`: la fecha número `n` (desde 0), siempre calculada desde la
    de inicio (FR-002). Mensual: `addMonthsClamped(start, n)`, el mismo día o el último del
    mes si no lo tiene. Quincenal: `addDays(start, 15n)`. Semanal: `addDays(start, 7n)`.
  - `addMonthsClamped(date, n)` es nueva en `domain/dates.ts`; `nextExpectedDate` de la 001
    pasa a usarla con `n = 1` (mismo resultado; sus tests siguen en verde).
  - `isPausedOn(pauses, date)`: `from ≤ date` y (`to` nulo o `date < to`). Reanudar el mismo
    día de una fecha la deja fuera de la pausa.
  - `nextOccurrence(rule, processedCount)`: la primera fecha desde el índice
    `processedCount` que no cae en una pausa cerrada, o `null` si el recurrente está pausado o
    terminado, o si esa fecha pasa la de término.
  - `planDueOccurrences(rule, processedCount, today)`: lista ordenada de las fechas vencidas
    (`≤ today`) aún no procesadas, cada una con su acción, `register` o `skip` (si cae en una
    pausa), más si después de ellas el recurrente queda terminado.
- **Rationale**:
  - `@004-US1-E5`: desde 31-12-2026, las fechas son 31-01-2027, 28-02-2027 y 31-03-2027; si
    se calculara desde la anterior, después del 28-02 vendría el 28-03.
  - Las fechas procesadas siempre son las primeras `k` de la serie: el registro procesa en
    orden todo lo vencido, incluido lo que salta por pausa. Por eso basta contarlas.
  - Misma aritmética de calendario sobre fechas ISO que R1 y R2 de la 001, sin librería.
- **Alternatives considered**: sumar un mes a la fecha anterior (rompe `@004-US1-E5`);
  `date-fns` (la 001 ya descartó una librería de fechas; son ~20 líneas más).

## R3. El registro diario: quién lo dispara

- **Decision**: un solo punto de entrada, `RecurringRunner.runDue()` en
  `apps/api/src/recurrings/`, que pide "hoy" al `Clock` y procesa todos los recurrentes no
  terminados. Lo disparan:
  1. **El job diario de BullMQ** (constitución: "la cola BullMQ de recurrentes (job diario
     repetible)"). Cola `recurrings`, con un job scheduler `daily-recurrings` que corre a las
     00:05 en `APP_TIMEZONE` (`upsertJobScheduler` con `pattern: '5 0 * * *'` y `tz`), y un
     worker con concurrencia 1 que llama a `runDue()`. Se registra al arrancar la API; el
     `upsert` es idempotente.
  2. **El arranque de la API**: una llamada a `runDue()` después de las migraciones. La app es
     local y puede estar apagada a las 00:05; con esto, lo atrasado se registra apenas se
     abre (FR-003: "incluidas las de días en que no se ejecutó"). Es idempotente (R4).
  3. **Crear un recurrente que empieza hoy** (Clarificación Q1): `processRule(rule)` solo para
     ese recurrente, después de guardarlo (FR-003).

  Sin `REDIS_URL` no hay cola: `NoopRecurringScheduler` registra un `warn` y el registro corre
  solo al arrancar y al crear. Mismo patrón de puerto y adaptadores que la cache de la 003
  (R7): `RecurringScheduler` con `BullRecurringScheduler` y `NoopRecurringScheduler`, elegido
  según `REDIS_URL`. Con `REDIS_URL` y Redis caído pasa lo mismo: el arranque no espera a la
  cola (`upsertJobScheduler` sin bloquear, `warn` si falla y `on('error')` en la cola y el
  worker).
- **Rationale**: la constitución fija BullMQ para este job. Un solo punto de entrada asegura
  que las tres vías apliquen las mismas reglas. Redis caído no pierde fechas: la siguiente
  ejecución registra todo lo vencido (SC-003).
- **Alternatives considered**:
  - `@nestjs/schedule` (cron en memoria): la constitución pide BullMQ;
  - `@nestjs/bullmq`: un decorador más sobre BullMQ, para un solo worker; el worker a mano son
    ~20 líneas y no suma dependencia;
  - un endpoint HTTP "correr el registro" para los escenarios: es una funcionalidad que la spec
    no pide (principio VIII). Ver R10.

## R4. Idempotencia y concurrencia

- **Decision**: por cada fecha vencida, en una transacción de Mongo
  (`session.withTransaction`, R5 de la 001):
  1. insertar la fecha procesada (`recurring_occurrences`);
  2. si la acción es `register`: crear la transacción con las reglas de la 001 (R5); si esas
     reglas la rechazan, la fecha procesada queda `rejected` con el `code` y el `message` del
     rechazo;
  3. si con esa fecha el recurrente queda terminado, cambiar su estado a `ended`.

  Si el paso 1 choca con el índice único (`E11000`, también después de un reintento por
  conflicto de escritura), otra ejecución ya procesó esa fecha: el runner deja ese recurrente
  y sigue con el siguiente. Después de confirmar, invalida `summary:{cycleId}` del ciclo del
  gasto (R9).
- **Rationale**: FR-004, SC-002 y el principio III. La transacción asegura que no queda un
  gasto sin su fecha procesada, ni una fecha procesada sin su gasto. El índice resuelve la
  carrera entre el job y el arranque, o entre dos workers.
- **Alternatives considered**: un lock en Redis (la constitución no lo permite: Redis es solo
  para la cache y la cola); verificar antes de insertar sin índice (carrera).

## R5. Registrar con las reglas de un gasto anotado a mano

- **Decision**: `TransactionsService` de la 001 extrae su alta a
  `createInSession(input, origin, session)`, con las mismas validaciones
  (`validateTransactionInput`, `resolveCycleForDate`) y el mismo `group` copiado de la
  categoría (R6 de la 001). Lo usan el alta a mano (`origin: 'manual'`), el runner
  (`'recurring'`, con `recurringId`) y la importación (`'import'`). El rechazo de una fecha
  recurrente es el mismo `DomainError` de la 001, por ejemplo `DATE_BEFORE_OPEN_CYCLE` con "La
  fecha es anterior al inicio del ciclo abierto (11-12-2026)" (`@004-US1-E7`).
- **Rationale**: FR-005 y FR-018 piden las mismas reglas y efectos; una sola implementación
  evita que se separen. Un ciclo reabierto que contiene la fecha la acepta, igual que a mano.
- **Alternatives considered**: llamar al endpoint HTTP desde el runner (sin transacción
  compartida); duplicar las validaciones en el runner (dos fuentes).

## R6. Marca de origen en la transacción

- **Decision**: `transactions` suma `origin` (`manual`, `recurring` o `import`, obligatorio) y
  `recurringId` (solo en `recurring`). Es un cambio de forma: migración versionada
  `apps/api/src/db/migrations/0002-transaction-origin.ts`, que pone `origin: 'manual'` donde
  falta (`updateMany` con `$exists: false`). Es idempotente y corre al arrancar, con el runner
  de migraciones de la 002 (R5 de la 002). La API devuelve `origin` y `recurringId` en
  `Transaction`, así que el contrato de la 004 redefine ese schema (R8).
  Borrar el recurrente no toca sus transacciones: conservan `origin` y `recurringId` (FR-009).
- **Rationale**: los escenarios piden "marca de recurrente" (`@004-US1-E2`, `E10`) y la spec,
  "marca de importada" (FR-018). La constitución exige migración ante un cambio de forma.
- **Alternatives considered**: deducir el origen buscando la transacción en
  `recurring_occurrences` (no sirve para importadas, y es una consulta más por fila).

## R7. Administrar recurrentes

- **Decision**:
  - **Editar** (`PATCH`): nombre, monto, cuenta, categoría y fecha de término (FR-007). No se
    editan tipo, periodo ni fecha de inicio: cambiarían la serie de fechas ya procesadas. Solo
    en `active` o `paused`; en `ended`, `409 RECURRING_ENDED` (FR-010, `@004-US2-E7`). Si la
    nueva fecha de término queda antes de la próxima fecha, el recurrente pasa a `ended` en la
    misma escritura.
  - **Pausar**: solo un `active`; agrega `{ from: today, to: null }` y pasa a `paused`.
    **Reanudar**: solo un `paused`; cierra la pausa con `to: today` y pasa a `active`. No
    procesa fechas (Clarificación Q1). Un terminado responde `409 RECURRING_ENDED` (FR-010);
    pausar uno pausado, `409 RECURRING_NOT_ACTIVE`, y reanudar uno activo,
    `409 RECURRING_NOT_PAUSED`.
  - **Fechas en pausa**: el runner también recorre los pausados, y marca `skipped` las fechas
    vencidas que caen en una pausa (FR-008, `@004-US2-E2`, `E3`). Una fecha vencida antes de
    pausar que aún no se procesó se registra.
  - **Borrar**: en una transacción, borra la regla y sus fechas procesadas; sus transacciones
    quedan (FR-009, `@004-US2-E4`). Se puede borrar en cualquier estado.
  - **Integridad** (FR-011): borrar una categoría o una cuenta cuenta también sus recurrentes,
    de cualquier estado. `409 HAS_RECURRINGS`: "No se puede borrar: la categoría tiene 1
    recurrente" ("…tiene 2 recurrentes"; "la cuenta tiene…"). Si además tiene transacciones,
    responde primero el `HAS_TRANSACTIONS` de la 001. Cambia `CategoriesService` y
    `AccountsService` de la 001, de forma aditiva.
- **Rationale**: FR-007 a FR-011 y la Clarificación Q4. Las validaciones son funciones puras
  (`decideRecurringEdit`, `decidePause`, `decideResume`) con "hoy" por argumento.
- **Alternatives considered**: permitir editar el periodo (obliga a decidir qué pasa con las
  fechas ya procesadas, y la spec no lo pide); marcar borrado lógico (la spec dice que no
  aparece en la lista, y nada más lo usaría).

## R8. Contrato acumulativo y errores nuevos

- **Decision**: `specs/004-recurrentes-csv/contracts/openapi.yaml`, con la misma regla de
  combinación de R9 de la 002. Agrega:

  | Operación | Para |
  | --- | --- |
  | `GET /recurrings` · `POST /recurrings` | listar (FR-010) y crear (FR-001, FR-003) |
  | `PATCH /recurrings/{id}` · `DELETE /recurrings/{id}` | editar (FR-007) y borrar (FR-009) |
  | `POST /recurrings/{id}/pause` · `POST /recurrings/{id}/resume` | FR-008 |
  | `GET /recurrings/pending` | pendientes del ciclo (FR-020) |
  | `POST /imports/preview` · `POST /imports` | vista previa (FR-014) y confirmar (FR-018) |

  Redefine dos schemas: `Error` (suma los códigos nuevos al enum) y `Transaction` (suma
  `origin` y `recurringId`). No cambia ninguna operación de la 001 a la 003: borrar una
  categoría o una cuenta ya declara `409`.

  Errores nuevos, con el formato de R11 de la 001:

  | Código | HTTP | Mensaje |
  | --- | --- | --- |
  | `START_DATE_IN_PAST` | 422 | La fecha de inicio no puede ser anterior a hoy |
  | `END_BEFORE_START` | 422 | La fecha de término no puede ser anterior a la de inicio |
  | `RECURRING_ENDED` | 409 | Un recurrente terminado no se puede editar; crea uno nuevo |
  | `RECURRING_NOT_ACTIVE` | 409 | Solo se puede pausar un recurrente activo |
  | `RECURRING_NOT_PAUSED` | 409 | Solo se puede reanudar un recurrente pausado |
  | `HAS_RECURRINGS` | 409 | No se puede borrar: la categoría tiene 1 recurrente |
  | `IMPORT_BAD_FORMAT` | 422 | El archivo no tiene el formato esperado: fecha;detalle;monto |
  | `IMPORT_EMPTY` | 422 | El archivo no tiene movimientos |
  | `IMPORT_TOO_MANY_ROWS` | 422 | El archivo tiene más de 500 filas |
  | `IMPORT_NOTHING_SELECTED` | 422 | Selecciona al menos un movimiento |
  | `IMPORT_CATEGORY_REQUIRED` | 422 | Asigna una categoría a cada gasto |
  | `ROW_COLUMNS` | (solo en filas) | La fila debe tener 3 columnas: fecha;detalle;monto |

  Se reutilizan códigos de la 001 con su mismo sentido: `CATEGORY_REQUIRED` con "El gasto
  recurrente necesita una categoría" (`@004-US1-E9`), `INCOME_HAS_NO_CATEGORY`,
  `INVALID_AMOUNT`, `INVALID_DATE`, `DATE_IN_FUTURE`, `NO_OPEN_CYCLE`,
  `DATE_BEFORE_OPEN_CYCLE`, `DATE_OUTSIDE_CYCLE` y `NOT_FOUND`.
- **Rationale**: constitución V; mismo criterio que la 002 y la 003. Los mensajes con texto en
  la spec se copian tal cual; los demás (pausar dos veces, nada seleccionado, columnas) no
  tienen escenario y quedan escritos acá.
- **Alternatives considered**: un `RECURRING_CATEGORY_REQUIRED` propio (es el mismo error que
  la 001, con otro texto).

## R9. Cache del dashboard

- **Decision**: la 004 escribe transacciones por dos vías nuevas, y las dos invalidan
  `summary:{cycleId}` después de confirmar, como pide la constitución:
  - registrar una fecha recurrente: el `cycleId` del gasto o ingreso (una fecha `rejected` o
    `skipped` no escribe transacciones y no invalida);
  - confirmar una importación: los `cycleId` de las filas registradas.

  Se suman dos filas a la tabla de data-model de la 003 y a
  `apps/api/test/integration/dashboard-cache.spec.ts`. Los pendientes (FR-020) no tocan el
  dashboard ni su cache (decisión del usuario en la spec).
- **Rationale**: FR-005 y FR-018 ("los mismos efectos": dashboard incluido) y SC-003 de la 003
  (0 casos desactualizados).
- **Alternatives considered**: invalidar todo al terminar el runner (borra ciclos que no
  cambiaron).

## R10. Escenarios BDD de la 004

- **Decision**: un `.feature` por historia en `specs/004-recurrentes-csv/features/`, con los
  tags `@004-USn` y `@004-USn-En`. Se reutilizan los steps de la 001 a la 003 (cuentas,
  categorías, sueldo, gastos, saldo, "hoy es"). Los nuevos van en
  `apps/api/test/acceptance/steps/recurrings.steps.ts` e `imports.steps.ts`.
  - **Contexto común**: se agrega `004` a la tabla de `support/common-context.ts` (003, R10):
    ciclo abierto desde 28-11-2026, sueldo $1.500.000 en "Cuenta Vista Demo", "Arriendo" y
    "Supermercado" en necesidades, "Streaming" y "Gimnasio" en deseos, hoy 05-12-2026. Verifica
    el saldo $1.500.000 con `GET /accounts`. El `After` pasa a cubrir `@002 or @003 or @004`.
  - **"Corre el registro diario"**: el step llama a `world.app.get(RecurringRunner).runDue()`,
    el mismo punto de entrada que el worker de BullMQ (R3), con el `Clock` fijo del escenario.
    El actor es el programador de tareas, no el usuario; todo lo demás (crear, ver la lista,
    ver el ciclo y el saldo) va por HTTP. Así no se agrega un endpoint que la spec no pide.
  - **Fechas en los `Dado`**: el recurrente se crea por `POST /recurrings` con el "hoy" del
    contexto (05-12-2026) y después el step cambia el `Clock` ("y hoy es 10-12-2026"). Así la
    validación de FR-001 se cumple sin fixtures. "Que lo pausé el 05-12-2026" pausa con hoy en
    05-12. "Que el registro diario no ha corrido" verifica que no hay transacciones con ese
    `recurringId`.
  - **Steps que verifican** (constitución 1.0.2): "su gasto del 10-12-2026 registrado" corre
    el registro y lo afirma; "terminado" afirma `status: ended`; "pausado", `status: paused`.
  - **Cómo se traducen los textos**:

    | Texto en el escenario | Qué afirma el step |
    | --- | --- |
    | "aparece en la lista como activo con próxima fecha 10-12-2026" | `GET /recurrings`: `status: active`, `nextDate: 2026-12-10` |
    | "marca de recurrente" | `origin: recurring` y `recurringId` del recurrente |
    | "nota 'Arriendo Demo'" | `note` de la transacción |
    | "muestra esa fecha como no registrada, con el motivo …" | `notRegistered` del recurrente: `{ date, message }` |
    | "la vista previa muestra la fila lista / con el error … / como 'Posible duplicado'" | `rows[i].status` (`ready`, `error`, `duplicate`) y `message` |
    | "seleccionada" / "sin seleccionar" | `rows[i].selected` |
    | "solo la primera se puede seleccionar" | las demás tienen `status: error` |
    | "asigno 'Supermercado' a los dos gastos y confirmo" | `POST /imports` con las filas seleccionadas y su `categoryId` |
    | "no hay vista previa" | el `POST /imports/preview` respondió 422, sin `rows` |
    | "se muestran 'Arriendo Demo' 10-12-2026 $450.000 …, en ese orden, con total …" | `GET /recurrings/pending`: `items` en orden y `total` |

  - **Stub de Setup**: `RecurringRunner` existe desde el Setup con un `runDue()` vacío, para
    que los steps compilen y los escenarios fallen por la razón correcta (mismo criterio que el
    stub de la 002).
  - **Guardas esperadas en la Parada 1**: ninguna. Cada escenario afirma algo que su slice
    agrega: los rechazos necesitan endpoints nuevos, y `@004-US2-E6` falla porque hasta US2
    la 001 deja borrar la categoría.
- **Rationale**: constitución, Flujo de desarrollo; escenarios por HTTP salvo el disparo del
  job, que no es una acción de usuario.
- **Alternatives considered**: `POST /recurrings/run` (funcionalidad no pedida; un usuario
  podría disparar el registro y la spec dice que corre solo); escenarios contra BullMQ real
  (necesitan Redis en CI; el adaptador se prueba con un cliente falso y a mano con Docker).

## R11. Lectura del CSV

- **Decision**: función pura `parseImportCsv(text)` en `apps/api/src/domain/import-csv.ts`.
  - Quita el BOM, separa por `\n` (acepta `\r\n`) e ignora las líneas vacías.
  - Encabezado: la primera línea, con `trim` y en minúsculas, MUST ser `fecha;detalle;monto`;
    si no, `IMPORT_BAD_FORMAT` (`@004-US3-E5`). Sin filas después del encabezado, o archivo
    vacío: `IMPORT_EMPTY`. Más de 500 filas: `IMPORT_TOO_MANY_ROWS` (`@004-US3-E6`). Estos tres
    rechazan el archivo entero, sin vista previa (FR-019).
  - Cada fila se separa por `;` y MUST tener 3 columnas; si no, error de fila `ROW_COLUMNS`. No
    hay comillas: un detalle con `;` es un error de columnas.
  - Fecha: `dd-mm-aaaa` y una fecha real (`isIsoDate` tras convertirla); si no, `INVALID_DATE`
    con el mensaje de la 001.
  - Monto: `parseCsvAmount`, nueva en `packages/shared/src/money/`. Acepta signo opcional (`-`
    o `+`) antes o después de `$`, y el número con o sin separador de miles; reutiliza
    `parseClpInput` de la 001 para el número. El signo da el tipo: negativo es gasto y positivo
    es ingreso. Decimales, cero, texto o miles mal agrupados: `INVALID_AMOUNT`, "El monto debe
    ser un número entero mayor que 0" (`@004-US3-E2`).
  - Detalle: con `trim`; vacío queda como nota `null`.

  La función no toca la base: devuelve las filas leídas (número de línea, fecha, detalle,
  monto con signo) o el error de la fila. El servicio agrega después la validación contra los
  ciclos (R12).
- **Rationale**: principio II (parseo determinístico en código), FR-012, FR-013 y FR-019.
  `parseCsvAmount` vive en `shared` junto a `parseClpInput` para que las dos reglas de montos
  estén en un solo lugar.
- **Alternatives considered**: `csv-parse` o `papaparse` (dependencia para un formato de tres
  columnas sin comillas, que la app define); aceptar `,` como separador (choca con la coma
  decimal de los montos chilenos).

## R12. Vista previa y confirmación, sin estado

- **Decision**: la importación no se guarda (Clarificación Q3).
  - **`POST /imports/preview`** recibe `{ accountId, content }`: el texto del archivo, que la
    web lee con `File.text()`. Devuelve una fila por línea: `line`, `date`, `detail`, `amount`
    (positivo), `type`, `status` (`ready`, `error` o `duplicate`), `message` y `selected`.
    Orden de validación de cada fila: lectura (R11), después las reglas de la 001 con la
    función pura `resolveCycleForDate` y "hoy" (FR-015), después duplicados.
  - **Duplicados** (FR-017, Clarificación Q2): función pura `markDuplicates(rows, existing)`.
    Una fila válida es duplicado si coincide en fecha y monto con signo con un movimiento
    existente de la cuenta, o con una fila válida anterior del archivo. El monto con signo del
    movimiento existente sale de `signedAmountFor(tx, accountId)` de la 001: un sueldo o una
    transferencia que entra cuentan como ingreso, y una que sale, como gasto. La consulta trae
    solo las transacciones de la cuenta en las fechas del archivo.
  - `selected` es `true` solo en `ready`; una fila `duplicate` se puede seleccionar, una
    `error` no.
  - **`POST /imports`** recibe `{ accountId, rows: [{ date, detail, amount, categoryId }] }`,
    solo las filas seleccionadas, con el monto con signo. En orden: sin filas,
    `IMPORT_NOTHING_SELECTED`; más de 500, `IMPORT_TOO_MANY_ROWS`; algún gasto sin
    `categoryId`, `IMPORT_CATEGORY_REQUIRED` (`@004-US3-E3`); después, cada fila se valida de
    nuevo con `createInSession` (R5). Todo corre en una transacción de Mongo: si una fila falla,
    no se registra ninguna y se responde el error de esa fila (FR-018). No se vuelven a buscar
    duplicados: el usuario ya eligió. Responde las transacciones creadas y los `budgetAlerts`
    de la 002 de los grupos tocados (FR-018: "los mismos efectos").
- **Rationale**: FR-014 a FR-018. Sin estado no hay borradores que limpiar (principio VI).
  Mandar el texto como JSON evita una dependencia para subir archivos: 500 filas son ~30 kB.
  El límite del parser JSON sube de 100 kB a 1 MB, así un archivo de miles de filas llega al
  dominio y recibe `IMPORT_TOO_MANY_ROWS` en vez de un 413 (FR-019).
- **Alternatives considered**: guardar la importación como borrador (descartado en la
  Clarificación Q3); `multipart/form-data` con `multer` (dependencia y otro formato de
  request); leer el CSV en la web y mandar filas (dos parsers, o el parser en el cliente sin
  test de contrato).

## R13. Pendientes del ciclo

- **Decision**: función pura `pendingForCycle(rules, processedCounts, today, expectedNextDate)`
  en `domain/recurring.ts`. Para cada gasto recurrente `active`, junta las fechas desde
  `nextOccurrence` que cumplen `today ≤ fecha < expectedNextDate` y no pasan su fecha de
  término. Ordena por fecha y, a igual fecha, por nombre (`localeCompare(…, 'es-CL')`), y
  suma el total. Si `today ≥ expectedNextDate` (abono atrasado), la lista está vacía.
  `GET /recurrings/pending` la expone para el ciclo abierto; sin ciclo abierto,
  `404 NO_OPEN_CYCLE` con "Abre el ciclo registrando tu sueldo".
- **Rationale**: FR-020 y `@004-US4-E1` a `E3`. Se muestra solo en la pantalla de recurrentes
  (decisión del usuario en la spec); el dashboard de la 003 no cambia.
- **Alternatives considered**: incluir las fechas vencidas aún no procesadas (FR-020 dice
  "desde hoy"; el registro las procesa en su próxima ejecución).

## R14. Web

- **Decision**:
  - **Navegación**: la de la 002 y la 003 suma la entrada Recurrentes (`#/recurrentes`), al
    final. El default sigue siendo Dashboard.
  - **Pantalla Recurrentes** (`features/recurrings/`): lista con nombre, tipo, monto,
    categoría, cuenta, periodo, próxima fecha y estado (DESIGN.md, Components §4, montos a la
    derecha con cifras tabulares); formulario de alta y edición con `MoneyInput` de la 001;
    acciones pausar, reanudar y borrar; las fechas no registradas con su motivo, en un banner
    de atención (§7); y el bloque de pendientes del ciclo con su total.
  - **Importar** (`features/imports/ImportPanel.tsx`): panel que se abre desde la pantalla
    Transacciones, como los paneles de cuentas y categorías de la 001. Elegir la cuenta y el
    archivo, ver la vista previa en una tabla (§4) con casilla por fila, selector de categoría
    en cada gasto y el estado de la fila: error con `error`/`error-container`, posible
    duplicado con `warning`/`warning-container`. Confirmar muestra los avisos de la 002.
  - **Marca de origen**: `TransactionList` de la 001 muestra la etiqueta "Recurrente" o
    "Importado" (FR-005, FR-018); la manual no lleva etiqueta.
  - **Tokens**: solo los que ya existen; la 004 no agrega tokens.
  - **Lo que no se construye** (principio VIII): el "Disponible Real del Ciclo" (Hero Cycle
    Card de DESIGN.md), el mapeo de columnas, la categorización automática y deshacer una
    importación.
- **Rationale**: principio IX y una pantalla principal por spec (principio I). La importación
  registra transacciones en una cuenta, así que vive junto a ellas.
- **Alternatives considered**: una pantalla propia para importar (una quinta entrada de
  navegación para una acción ocasional); `react-dropzone` (un `<input type="file">` alcanza).

## R15. SC-002 y SC-005

- **Decision**:
  - **SC-002**: `apps/api/test/integration/recurring-idempotency.spec.ts`, contra
    `MongoMemoryReplSet`: corre `runDue()` dos veces en paralelo (`Promise.all`), también con
    días sin ejecutar y después de borrar un gasto registrado, y afirma como máximo una
    transacción por recurrente y fecha.
  - **SC-005**: `apps/api/test/integration/import-performance.spec.ts`: `POST /imports/preview`
    con 500 filas válidas sobre una cuenta con 300 transacciones. Meta: < 2 s. Se anota el
    tiempo en la Parada 2 de US3.
  - SC-001 y SC-004 se cronometran a mano, como en la 002 y la 003.
- **Rationale**: los criterios medibles tienen que poder romperse en CI.
- **Alternatives considered**: medir solo a mano (no detecta regresiones).

## R16. Dependencias nuevas (principio VI)

| Dependencia | Dónde | Por qué |
| --- | --- | --- |
| `bullmq` | api | La cola del job diario de recurrentes que fija la constitución. Usa `ioredis`, que ya instaló la 003. Trae sus tipos |

Nada más. Sin variables de entorno nuevas: usa `REDIS_URL` y `APP_TIMEZONE`, que ya existen.
