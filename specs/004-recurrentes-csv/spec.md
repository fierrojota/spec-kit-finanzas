# Feature Specification: Recurrentes e importación CSV

**Feature Branch**: `004-recurrentes-csv`

**Created**: 2026-11-28

**Status**: Draft

**Input**: User description: "004 · Recurrentes e importación CSV." (mapa de specs, principio I de
la constitución; reglas de los principios II y III: idempotencia de recurrentes y parseo
determinístico del CSV)

## Clarifications

### Session 2026-11-28

- Q: Si creo un recurrente con fecha de inicio hoy, ¿se registra al crearlo o espera al registro
  diario de mañana? → A: Se registra al crearlo. Reanudar no registra nada, porque lo que vence
  en pausa nunca se registra.
- Q: Si un archivo trae dos filas iguales (misma fecha, monto y tipo), ¿se marcan las dos como
  "Posible duplicado" o solo la segunda? → A: Solo la segunda y las siguientes; la primera queda
  seleccionada, salvo que coincida con un movimiento que ya existe en la cuenta.
- Q: Si veo la vista previa y cierro la pantalla sin confirmar, ¿la importación se guarda para
  retomarla o se descarta? → A: Se descarta. La vista previa no guarda nada; al confirmar se
  registran las filas seleccionadas con su categoría.
- Q: Un recurrente terminado, ¿se puede reactivar poniéndole una fecha de término posterior? →
  A: No. Terminado es final: no se edita ni se reanuda, solo se borra; para seguir, se crea uno
  nuevo.

## User Scenarios & Testing *(mandatory)*

Convenciones de los escenarios:

- Todos los datos son ficticios (principio IV).
- Fechas en formato `dd-mm-aaaa`; "hoy" es un dato del escenario, no el reloj del sistema.
- Montos en CLP, enteros, mostrados con separador de miles y sin decimales (`$1.500.000`).
- ID de escenario: `@004-USn-En` (spec, historia, escenario).
- Ciclos, cuentas, categorías y transacciones se crean como define la spec 001.
- "Corre el registro diario" es la ejecución del proceso que, una vez al día, registra los
  recurrentes que vencen; en los escenarios se dispara a mano para fijar el momento.
- Las filas de un archivo CSV se escriben entre comillas invertidas, tal cual vienen en el
  archivo.

Contexto común (salvo que el escenario diga otra cosa): hay un ciclo abierto desde 28-11-2026
con sueldo $1.500.000 abonado en "Cuenta Vista Demo" (saldo $1.500.000), periodo mensual y
próximo abono estimado 28-12-2026; existen las
categorías "Arriendo" y "Supermercado" (necesidades) y "Streaming" y "Gimnasio" (deseos); hoy es
05-12-2026.

### User Story 1 - Programar un recurrente y que se registre solo (Priority: P1)

Creo un recurrente para un gasto que se repite, como el arriendo, con su monto, categoría, cuenta
y periodo. Cada vez que llega su fecha, el gasto queda registrado en el ciclo sin que yo lo
anote, y nunca dos veces.

**Why this priority**: es la mitad central de la spec y la regla de idempotencia de la
constitución (principio III). Sin registro automático, un recurrente es solo una lista.

**Independent Test**: con un ciclo abierto, crear un recurrente con fecha de hoy, correr el
registro diario dos veces y ver un solo gasto en el ciclo con los datos del recurrente.

**Acceptance Scenarios**:

1. `@004-US1-E1` **Dado** el contexto común, **Cuando** creo el gasto recurrente "Arriendo Demo"
   de $450.000 en "Arriendo", cuenta "Cuenta Vista Demo", mensual desde 10-12-2026,
   **Entonces** aparece en la lista de recurrentes como activo con próxima fecha 10-12-2026, y el
   ciclo no tiene gastos nuevos.
2. `@004-US1-E2` **Dado** el contexto común, el gasto recurrente "Arriendo Demo" de $450.000 en
   "Arriendo", mensual desde 10-12-2026, y hoy es 10-12-2026, **Cuando** corre el registro
   diario, **Entonces** el ciclo tiene un gasto de $450.000 en "Arriendo" con fecha 10-12-2026,
   nota "Arriendo Demo" y marca de recurrente, el saldo de "Cuenta Vista Demo" es $1.050.000 y la
   próxima fecha del recurrente es 10-01-2027.
3. `@004-US1-E3` **Dado** el contexto común, el gasto recurrente "Arriendo Demo" mensual desde
   10-12-2026, hoy es 10-12-2026 y el registro diario ya corrió hoy, **Cuando** corre otra vez,
   **Entonces** sigue habiendo un solo gasto de "Arriendo Demo" con fecha 10-12-2026.
4. `@004-US1-E4` **Dado** el contexto común, el gasto recurrente "Arriendo Demo" mensual desde
   10-12-2026, su gasto del 10-12-2026 registrado y que después lo borré, y hoy es 11-12-2026,
   **Cuando** corre el registro diario, **Entonces** no se vuelve a registrar el gasto del
   10-12-2026.
5. `@004-US1-E5` **Dado** el contexto común, el gasto recurrente "Streaming Demo" de $9.990 en
   "Streaming", mensual desde 31-12-2026, que el registro diario no ha corrido desde que lo creé
   y hoy es 31-01-2027, **Cuando** corre el registro diario, **Entonces** quedan registrados dos
   gastos de $9.990, con fechas 31-12-2026 y 31-01-2027, y la próxima fecha del recurrente es
   28-02-2027.
6. `@004-US1-E6` **Dado** el contexto común, el ingreso recurrente "Arriendo bodega Demo" de
   $80.000 en "Cuenta Vista Demo", mensual desde 15-12-2026, y hoy es 15-12-2026, **Cuando**
   corre el registro diario, **Entonces** el ciclo tiene un ingreso de $80.000 sin categoría,
   con fecha 15-12-2026 y nota "Arriendo bodega Demo".
7. `@004-US1-E7` **Dado** el contexto común, el gasto recurrente "Arriendo Demo" mensual desde
   10-12-2026, que el registro diario no corrió el 10-12-2026 ni el 11-12-2026, que hoy es
   12-12-2026 y que registré un sueldo con fecha 11-12-2026, que cerró el ciclo, **Cuando** corre
   el registro diario, **Entonces** no se registra el gasto del 10-12-2026 y el recurrente
   muestra esa fecha como no registrada, con el motivo "La fecha es anterior al inicio del ciclo
   abierto (11-12-2026)".
8. `@004-US1-E8` **Dado** el contexto común, **Cuando** creo un gasto recurrente mensual desde
   01-12-2026, **Entonces** se rechaza con el mensaje "La fecha de inicio no puede ser anterior a
   hoy" y no se crea.
9. `@004-US1-E9` **Dado** el contexto común, **Cuando** creo el gasto recurrente "Arriendo Demo"
   de $450.000 sin categoría, **Entonces** se rechaza con el mensaje "El gasto recurrente
   necesita una categoría" y no se crea.
10. `@004-US1-E10` **Dado** el contexto común, **Cuando** creo el gasto recurrente "Streaming
   Demo" de $9.990 en "Streaming", cuenta "Cuenta Vista Demo", mensual desde 05-12-2026,
   **Entonces** el ciclo tiene un gasto de $9.990 en "Streaming" con fecha 05-12-2026, nota
   "Streaming Demo" y marca de recurrente, el saldo de "Cuenta Vista Demo" es $1.490.010 y la
   próxima fecha del recurrente es 05-01-2027.

---

### User Story 2 - Administrar mis recurrentes (Priority: P2)

Cambio el monto de un recurrente cuando sube el arriendo, lo pauso un tiempo, le pongo fecha de
término o lo borro. Lo ya registrado no cambia.

**Why this priority**: los gastos fijos cambian; sin poder editarlos, pausarlos o terminarlos,
el registro automático anota montos equivocados. Pero primero tiene que existir el registro
(US1).

**Independent Test**: con un recurrente que ya registró un gasto, cambiar su monto y ver que el
gasto registrado no cambia y que el siguiente sale con el monto nuevo.

**Acceptance Scenarios**:

1. `@004-US2-E1` **Dado** el contexto común y el gasto recurrente "Arriendo Demo" de $450.000,
   mensual desde 10-12-2026, con su gasto del 10-12-2026 registrado, **Cuando** cambio su monto a
   $470.000 y el 10-01-2027 corre el registro diario, **Entonces** el gasto del 10-12-2026 sigue
   en $450.000 y el del 10-01-2027 es de $470.000.
2. `@004-US2-E2` **Dado** el contexto común, el gasto recurrente "Arriendo Demo" mensual desde
   10-12-2026, que lo pausé el 05-12-2026, y hoy es 10-12-2026, **Cuando** corre el registro
   diario, **Entonces** no se registra ningún gasto de "Arriendo Demo" y el recurrente aparece
   como pausado.
3. `@004-US2-E3` **Dado** el contexto común, el gasto recurrente "Arriendo Demo" mensual desde
   10-12-2026, pausado desde el 05-12-2026, y hoy es 15-12-2026, **Cuando** lo reanudo y corre el
   registro diario, **Entonces** no se registra el gasto del 10-12-2026 y su próxima fecha es
   10-01-2027.
4. `@004-US2-E4` **Dado** el contexto común y el gasto recurrente "Arriendo Demo" con su gasto
   del 10-12-2026 registrado, **Cuando** borro el recurrente, **Entonces** no aparece en la lista
   de recurrentes y el gasto del 10-12-2026 sigue en el ciclo con su nota "Arriendo Demo".
5. `@004-US2-E5` **Dado** el contexto común, el gasto recurrente "Arriendo Demo" mensual desde
   10-12-2026 con fecha de término 10-01-2027, sus gastos del 10-12-2026 y del 10-01-2027
   registrados, y hoy es 10-02-2027, **Cuando** corre el registro diario, **Entonces** no se
   registra el gasto del 10-02-2027 y el recurrente aparece como terminado.
6. `@004-US2-E6` **Dado** el contexto común y el gasto recurrente "Arriendo Demo" en "Arriendo",
   **Cuando** intento borrar la categoría "Arriendo", **Entonces** se rechaza con el mensaje "No se puede
   borrar: la categoría tiene 1 recurrente" y la categoría sigue existiendo.
7. `@004-US2-E7` **Dado** el contexto común y el gasto recurrente "Arriendo Demo" terminado (fecha
   de término 10-01-2027, hoy es 10-02-2027), **Cuando** cambio su fecha de término a
   10-06-2027, **Entonces** se rechaza con el mensaje "Un recurrente terminado no se puede
   editar; crea uno nuevo" y sigue terminado.

---

### User Story 3 - Importar movimientos desde un archivo CSV (Priority: P3)

Subo un archivo CSV con los movimientos de una cuenta, reviso una vista previa, le asigno
categoría a cada gasto y confirmo. Los movimientos quedan registrados en el ciclo como si los
hubiera anotado a mano.

**Why this priority**: ahorra anotar uno por uno los gastos de la cartola, pero el registro a
mano (spec 001) ya cubre lo esencial y los recurrentes cubren lo que se repite.

**Independent Test**: con un ciclo abierto, importar un archivo de tres filas en una cuenta,
asignar categorías, confirmar y ver los tres movimientos en el ciclo y el saldo de la cuenta
actualizado.

**Acceptance Scenarios**:

1. `@004-US3-E1` **Dado** el contexto común, **Cuando** importo en "Cuenta Vista Demo" un archivo
   con las filas `02-12-2026;Supermercado Demo;-45.990`, `03-12-2026;Reembolso Demo;12.000` y
   `04-12-2026;Feria Demo;-8.500`, asigno "Supermercado" a los dos gastos y confirmo,
   **Entonces** el ciclo tiene dos gastos nuevos en "Supermercado", de $45.990 y $8.500, con
   notas "Supermercado Demo" y "Feria Demo", un ingreso de $12.000 con nota "Reembolso Demo", y el
   saldo de "Cuenta Vista Demo" es $1.457.510.
2. `@004-US3-E2` **Dado** el contexto común, **Cuando** importo en "Cuenta Vista Demo" un archivo
   con las filas `02-12-2026;Supermercado Demo;-45.990`, `03-12-2026;Feria Demo;-1.234,50` y
   `20-11-2026;Kiosco Demo;-2.000`, **Entonces** la vista previa muestra la primera fila lista
   para importar, la segunda con el error "El monto debe ser un número entero mayor que 0" y la
   tercera con el error "La fecha es anterior al inicio del ciclo abierto (28-11-2026)", y solo
   la primera se puede seleccionar.
3. `@004-US3-E3` **Dado** el contexto común, **Cuando** importo en "Cuenta Vista Demo" un archivo
   con la fila `02-12-2026;Supermercado Demo;-45.990` y confirmo sin asignarle categoría,
   **Entonces** se rechaza con el mensaje "Asigna una categoría a cada gasto" y no se registra
   nada.
4. `@004-US3-E4` **Dado** el contexto común y un gasto de $45.990 en "Supermercado" con fecha
   02-12-2026 en "Cuenta Vista Demo", **Cuando** importo en esa cuenta un archivo con las filas
   `02-12-2026;Supermercado Demo;-45.990` y `03-12-2026;Feria Demo;-8.500`, **Entonces** la
   primera fila aparece como "Posible duplicado" y sin seleccionar, y la segunda, seleccionada.
5. `@004-US3-E5` **Dado** el contexto común, **Cuando** importo en "Cuenta Vista Demo" un archivo
   cuya primera fila es `Fecha,Descripción,Cargo,Abono`, **Entonces** se rechaza con el mensaje
   "El archivo no tiene el formato esperado: fecha;detalle;monto" y no hay vista previa.
6. `@004-US3-E6` **Dado** el contexto común, **Cuando** importo en "Cuenta Vista Demo" un archivo
   con 501 filas de movimientos, **Entonces** se rechaza con el mensaje "El archivo tiene más de
   500 filas" y no hay vista previa.
7. `@004-US3-E7` **Dado** el contexto común, **Cuando** importo en "Cuenta Vista Demo" un archivo
   con las filas `04-12-2026;Café Demo;-2.500` y `04-12-2026;Café Demo;-2.500`, **Entonces** la
   primera fila aparece lista y seleccionada, y la segunda, como "Posible duplicado" y sin
   seleccionar.

---

### User Story 4 - Ver los recurrentes pendientes del ciclo (Priority: P4)

Veo qué gastos recurrentes faltan por registrarse antes del próximo abono y cuánto suman, para
saber cuánto de lo que queda ya está comprometido.

**Why this priority**: da contexto para gastar, pero los recurrentes funcionan sin esta vista.

**Independent Test**: con un ciclo abierto y recurrentes con fechas antes y después del próximo
abono estimado, ver solo los que caen antes, con su total.

**Acceptance Scenarios**:

1. `@004-US4-E1` **Dado** el contexto común y los gastos recurrentes "Arriendo Demo" ($450.000 en
   "Arriendo", mensual desde 10-12-2026), "Streaming Demo" ($9.990 en "Streaming", mensual desde
   20-12-2026) y "Gimnasio Demo" ($25.000 en "Gimnasio", mensual desde 02-01-2027), **Cuando**
   veo los pendientes del ciclo, **Entonces** se muestran "Arriendo Demo" 10-12-2026 $450.000 y
   "Streaming Demo" 20-12-2026 $9.990, en ese orden, con total $459.990, y no aparece "Gimnasio
   Demo".
2. `@004-US4-E2` **Dado** el contexto común, los mismos tres recurrentes, hoy es 10-12-2026 y el
   registro diario ya registró "Arriendo Demo", **Cuando** veo los pendientes del ciclo,
   **Entonces** se muestra solo "Streaming Demo" 20-12-2026 $9.990, con total $9.990.
3. `@004-US4-E3` **Dado** el contexto común, el gasto recurrente "Streaming Demo" mensual desde
   20-12-2026 pausado y el ingreso recurrente "Arriendo bodega Demo" mensual desde 15-12-2026,
   **Cuando** veo los pendientes del ciclo, **Entonces** no hay pendientes y el total es $0.

---

### Edge Cases

- **Mes sin el día del recurrente**: un recurrente mensual del 31 vence el último día de los
  meses más cortos. Cada fecha se calcula desde la fecha de inicio, no desde la anterior: después
  del 28-02-2027 viene el 31-03-2027 (`@004-US1-E5`).
- **Recurrente que empieza hoy**: su primera fecha se registra al crearlo, sin esperar al
  registro diario; si después corre el registro diario, no se duplica (`@004-US1-E10`).
- **Días sin registro diario**: la siguiente ejecución registra todas las fechas vencidas que
  faltaban, cada una con su fecha, una sola vez (`@004-US1-E5`).
- **Ejecuciones repetidas o simultáneas del registro diario**: nunca duplican un gasto
  (`@004-US1-E3`).
- **Gasto recurrente borrado o editado a mano**: no se vuelve a registrar ni se corrige; su fecha
  ya quedó procesada (`@004-US1-E4`).
- **Fecha que cae en un ciclo cerrado o sin ciclo que la acepte**: se aplican las mismas reglas
  que a un gasto anotado a mano (spec 001). Si se rechaza, la fecha queda como no registrada con
  el motivo, a la vista en el recurrente, y no se reintenta (`@004-US1-E7`). Para registrarla,
  se anota a mano, reabriendo el ciclo si hace falta.
- **Pausa**: las fechas que vencen mientras está pausado no se registran nunca, ni al reanudar
  (`@004-US2-E3`).
- **Fecha de término**: si una fecha del recurrente coincide con la de término, se registra;
  cuando la siguiente fecha sería posterior, el recurrente queda terminado (`@004-US2-E5`).
  Terminado es final: no se reactiva; se borra o se crea uno nuevo (`@004-US2-E7`).
- **Categoría o cuenta usada por un recurrente**: no se puede borrar mientras exista el
  recurrente (`@004-US2-E6`); renombrarla sí.
- **Recurrente que pasa el tope del grupo**: el gasto registrado avisa como cualquier gasto
  (spec 002); nunca se bloquea.
- **Montos en el CSV**: se aceptan con o sin separador de miles (`-45.990` o `-45990`) y con o
  sin `$`. Decimales, cero o texto son error de la fila (`@004-US3-E2`).
- **Filas con error**: no se pueden importar; el resto del archivo sí.
- **Posibles duplicados**: una fila con la misma fecha, monto y tipo que un movimiento de la
  misma cuenta, o que una fila anterior del mismo archivo, se marca y queda sin seleccionar; se
  puede seleccionar igual (`@004-US3-E4`, `@004-US3-E7`). La primera de varias filas iguales
  queda seleccionada. Volver a importar el mismo archivo marca todas sus filas.
- **Confirmar la importación**: registra todas las filas seleccionadas o ninguna. Si entre la
  vista previa y la confirmación una fila dejó de ser válida (por ejemplo, entró el sueldo y
  cerró el ciclo), no se registra ninguna.
- **Cerrar la vista previa sin confirmar**: no registra nada ni guarda la importación.
- **Archivo vacío, sin filas de movimientos o con más de 500**: se rechaza sin vista previa
  (`@004-US3-E6`).
- **Abono atrasado**: si ya pasó el próximo abono estimado, no hay pendientes del ciclo: todo lo
  que vence se registra en el ciclo abierto (`@004-US4`).

## Requirements *(mandatory)*

### Functional Requirements

**Recurrentes**

- **FR-001**: Usuarios MUST poder crear un recurrente de tipo gasto o ingreso, con nombre,
  monto, cuenta, periodo (mensual, quincenal o semanal) y fecha de inicio (obligatorios), y una
  fecha de término opcional. Un gasto recurrente MUST tener categoría; un ingreso recurrente no
  lleva. El monto sigue las reglas de la spec 001 (FR-021). La fecha de inicio MUST NOT ser
  anterior a hoy, y la de término, si existe, MUST NOT ser anterior a la de inicio.
- **FR-002**: Las fechas de un recurrente MUST ser la de inicio y las siguientes según su
  periodo: mensual, el mismo día del mes de inicio o, si ese mes no lo tiene, el último día;
  quincenal, cada 15 días; semanal, cada 7 días. Cada fecha MUST calcularse desde la de inicio,
  no desde la anterior.
- **FR-003**: Una vez al día, el sistema MUST registrar, para cada recurrente activo, todas sus
  fechas hasta hoy que no se hayan procesado, incluidas las de días en que no se ejecutó. Al
  crear un recurrente con fecha de inicio hoy, esa fecha MUST procesarse en el momento, con las
  mismas reglas (FR-004 a FR-006); reanudar o editar un recurrente no procesa fechas.
- **FR-004**: Cada fecha de un recurrente MUST procesarse una sola vez, aunque el registro
  diario se ejecute varias veces, en paralelo, o la transacción registrada se edite o se borre
  (constitución, principio III: idempotencia por recurrente y fecha).
- **FR-005**: La transacción registrada MUST seguir las mismas reglas y tener los mismos efectos
  que una anotada a mano (spec 001: ciclo de su fecha, saldo de la cuenta; specs 002 y 003:
  presupuesto, avisos y dashboard), con el nombre del recurrente como nota y una marca de
  recurrente. Se MUST poder editar y borrar como cualquier otra.
- **FR-006**: Si las reglas de la spec 001 rechazan una fecha (por ejemplo, cae en un ciclo
  cerrado o no hay ciclo que la acepte), esa fecha MUST quedar como no registrada, con el mensaje
  del rechazo, visible en el recurrente, y MUST NOT reintentarse.
- **FR-007**: Usuarios MUST poder editar nombre, monto, cuenta, categoría y fecha de término de
  un recurrente activo o pausado. Los cambios MUST aplicarse solo a las fechas aún no
  procesadas; las transacciones ya registradas no cambian.
- **FR-008**: Usuarios MUST poder pausar un recurrente activo y reanudar uno pausado. Las fechas que vencen
  mientras está pausado MUST NOT registrarse, tampoco al reanudar.
- **FR-009**: Usuarios MUST poder borrar un recurrente. Borrarlo MUST NOT borrar ni cambiar las
  transacciones que ya registró.
- **FR-010**: La lista de recurrentes MUST mostrar de cada uno su nombre, tipo, monto,
  categoría (si es gasto), cuenta, periodo, próxima fecha y estado (activo, pausado o
  terminado), ordenada por próxima fecha, con los pausados y terminados al final. Un recurrente
  queda terminado cuando su siguiente fecha sería posterior a su fecha de término. Terminado es
  un estado final: editarlo, pausarlo o reanudarlo MUST rechazarse con "Un recurrente terminado
  no se puede editar; crea uno nuevo"; solo se puede borrar.
- **FR-011**: Borrar una categoría o una cuenta usada por un recurrente MUST rechazarse,
  indicando cuántos recurrentes la usan (igual que con las transacciones, spec 001, FR-003 y
  FR-006).

**Importación CSV**

- **FR-012**: Usuarios MUST poder importar un archivo CSV de movimientos en una cuenta que
  eligen. Se acepta un solo formato, propio de la app: encabezado `fecha;detalle;monto` y una
  fila por movimiento. No hay mapeo de columnas ni formatos de bancos: el usuario adapta su
  cartola a este formato antes de subirla.
- **FR-013**: El sistema MUST leer cada fila de forma determinística (constitución, principio
  II): fecha en `dd-mm-aaaa`; monto entero en CLP, con o sin separador de miles y con o sin `$`,
  negativo para un gasto y positivo para un ingreso; detalle, que pasa a ser la nota.
- **FR-014**: Antes de registrar nada, el sistema MUST mostrar una vista previa con cada fila:
  fecha, detalle, monto, tipo (gasto o ingreso) y estado (lista, con error y su mensaje, o
  posible duplicado). La vista previa no guarda nada: si se cierra sin confirmar, se descarta y
  hay que volver a subir el archivo.
- **FR-015**: Cada fila MUST validarse con las reglas de la spec 001 para un gasto o ingreso
  anotado a mano (monto, fecha no posterior a hoy, ciclo que acepte la fecha), con los mismos
  mensajes. Una fila con error MUST NOT poder importarse.
- **FR-016**: Cada gasto seleccionado MUST tener una categoría asignada antes de confirmar; si
  falta, la confirmación MUST rechazarse con "Asigna una categoría a cada gasto". Los ingresos no
  llevan categoría.
- **FR-017**: Una fila con la misma fecha, monto y tipo que un movimiento existente de la misma
  cuenta, o que una fila anterior del mismo archivo, MUST marcarse como "Posible duplicado" y
  quedar sin seleccionar; el usuario MUST poder seleccionarla igual. La primera de varias filas
  iguales del archivo no se marca, salvo que coincida con un movimiento existente.
- **FR-018**: Confirmar MUST registrar todas las filas seleccionadas en una sola operación: o se
  registran todas o ninguna. Al confirmar, cada fila MUST validarse de nuevo (FR-015); si una ya
  no es válida, se rechaza la confirmación completa con el mensaje de esa fila. Cada una sigue
  las reglas y efectos de un movimiento anotado a mano (FR-005) y lleva una marca de importada.
- **FR-019**: Un archivo vacío, sin filas de movimientos o con más de 500 MUST rechazarse sin
  vista previa, con un mensaje que diga el motivo.

**Pendientes del ciclo**

- **FR-020**: En el ciclo abierto, el sistema MUST mostrar los pendientes del ciclo: las fechas
  de los gastos recurrentes activos que aún no se procesan, desde hoy hasta el día anterior al
  próximo abono estimado, con nombre, fecha y monto, ordenadas por fecha, y su total. Los
  ingresos recurrentes y los recurrentes pausados no cuentan. Se muestran solo en la pantalla de
  recurrentes: esta spec no cambia el dashboard de la 003 (su contrato, su cache ni sus
  escenarios), y el "Disponible Real del Ciclo" de DESIGN.md queda para una spec aparte.

### Key Entities *(include if feature involves data)*

- **Recurrente**: regla de un gasto o ingreso que se repite. Nombre, tipo, monto, moneda, cuenta,
  categoría (solo gastos), periodo, fecha de inicio, fecha de término opcional y estado (activo,
  pausado o terminado).
- **Fecha procesada de un recurrente**: recurrente, fecha y resultado: registrada (con su
  transacción), no registrada (con el motivo) u omitida por pausa. Existe una sola por
  recurrente y fecha.
- **Importación**: archivo subido a una cuenta y sus filas, con su vista previa. No se guarda:
  existe solo mientras dura la vista previa. Al confirmar, registra las filas seleccionadas.
- **Fila importada**: fecha, detalle, monto, tipo, categoría asignada, estado (lista, con error o
  posible duplicado) y si está seleccionada. Tampoco se guarda; lo que queda es la transacción,
  con su marca de importada.
- Cuenta, Categoría, Ciclo y Transacción: spec 001. Las transacciones suman una marca de origen
  (a mano, recurrente o importada).

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Crear un recurrente toma menos de 1 minuto.
- **SC-002**: En el 100 % de los casos de prueba (registro diario repetido, simultáneo, con días
  sin ejecutar o después de borrar un gasto registrado) hay como máximo una transacción por
  recurrente y fecha.
- **SC-003**: Después del registro diario, el 100 % de las fechas vencidas de los recurrentes
  activos queda registrada o como no registrada con su motivo: ninguna se pierde sin aviso.
- **SC-004**: Importar un archivo de 50 movimientos, asignando sus categorías, toma menos de 5
  minutos.
- **SC-005**: La vista previa de un archivo de 500 filas aparece en menos de 2 segundos.
- **SC-006**: El 100 % de las filas con error se muestra con su motivo y ninguna se registra.

## Assumptions

- Usuario único, sin auth, moneda única CLP (principio I).
- El sueldo no puede ser recurrente: lo registra el usuario porque abre y cierra el ciclo (spec
  001; constitución, Fuera de alcance: un sueldo ancla).
- Las transferencias recurrentes (por ejemplo, pagar la tarjeta desde la cuenta vista) quedan
  fuera de esta spec; se anotan a mano.
- El monto de un recurrente es fijo. Un gasto que varía (luz, agua) se corrige editando la
  transacción registrada o el recurrente.
- El registro diario corre una vez al día, a primera hora del día local. "Hoy" es un dato que se
  entrega al sistema, para que los escenarios sean reproducibles.
- La importación no asigna categorías sola ni aprende de importaciones anteriores (principio
  II, sin IA en runtime; principio VIII, sin comportamiento especulativo).
- La importación no se deshace en bloque: cada movimiento importado se edita o borra como
  cualquier otro.
- Un archivo se importa a una sola cuenta. No hay conexión directa con bancos (constitución,
  Fuera de alcance).
- El archivo viene en UTF-8 y con `;` como separador.
- El formato del CSV es propio de la app (FR-012), elegido por el usuario el 2026-11-28: es el
  más simple y siempre da el mismo resultado (principio II). Mapear columnas o leer cartolas de
  bancos específicos queda para otra spec.
- Los pendientes del ciclo viven solo en la pantalla de recurrentes (FR-020), elegido por el
  usuario el 2026-11-28. El "Disponible Real del Ciclo" que dibuja DESIGN.md, que descuenta los
  pendientes, queda para una spec aparte.
