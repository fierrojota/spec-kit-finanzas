# Feature Specification: Dashboard del ciclo

**Feature Branch**: `003-dashboard`

**Created**: 2026-11-27

**Status**: Draft

**Input**: User description: "003 · Dashboard del ciclo: sueldo, gastos y % ejecutado por grupo y
por categoría." (mapa de specs, principio I de la constitución; reglas de los principios III y IX)

## Clarifications

### Session 2026-11-27

- Q: ¿Sobre qué base se calcula el % de una categoría? → A: Sobre el tope de su grupo
  (gastado de la categoría ÷ tope del grupo); las categorías de un grupo suman casi el % del
  grupo.
- Q: ¿El dashboard muestra los ingresos extra del ciclo? → A: Sí, como "Otros ingresos" junto al
  sueldo, sin cambiar topes ni %.
- Q: ¿El dashboard muestra en qué punto del ciclo voy? → A: Sí, "Día X de Y" y los días para el
  próximo abono estimado, solo en el ciclo abierto.
- Q: ¿El "gastado total" incluye lo que va a categorías de ahorro? → A: No. El resumen muestra
  dos líneas: "Gastado" (necesidades y deseos) y "Ahorrado" (ahorro), cada una con su % del
  sueldo.
- Q: Si pasó la fecha estimada del abono sin registrar el sueldo, ¿qué muestra el avance? → A:
  "Día X" sin "de Y", junto a "El abono estimado es hoy" o "El abono estimado era el <fecha>".
- Q: Al abrir la app, ¿qué pantalla aparece primero? → A: El dashboard; Transacciones y
  Presupuesto siguen en la navegación.

## User Scenarios & Testing *(mandatory)*

Convenciones de los escenarios:

- Todos los datos son ficticios (principio IV).
- Fechas en formato `dd-mm-aaaa`; "hoy" es un dato del escenario, no el reloj del sistema.
- Montos en CLP, enteros, mostrados con separador de miles y sin decimales (`$1.500.000`).
- Porcentajes ejecutados como enteros redondeados hacia abajo (`6 %`, `99 %`, `110 %`).
- ID de escenario: `@003-USn-En` (spec, historia, escenario).
- Ciclos, cuentas, categorías y transacciones se crean como define la spec 001; topes, porcentajes,
  avisos y señal, como define la spec 002.

Contexto común (salvo que el escenario diga otra cosa): hay un ciclo abierto desde 28-11-2026
con sueldo $1.500.000 en "Cuenta Vista Demo" y los porcentajes por defecto (topes: necesidades
$750.000, deseos $450.000, ahorro $300.000); existen las categorías "Supermercado" y "Transporte"
(necesidades), "Delivery" y "Streaming" (deseos) y "Fondo de emergencia" (ahorro); hoy es
05-12-2026.

### User Story 1 - Ver el resumen del ciclo y el % ejecutado por grupo (Priority: P1)

Abro el dashboard y veo de un vistazo el ciclo en curso: su rango de fechas, el sueldo, cuánto
llevo gastado en total y, por grupo, qué porcentaje de su tope ya ejecuté.

**Why this priority**: es la pregunta diaria ("¿cómo voy este ciclo?") y la razón de ser de la
pantalla. Sin el resumen por grupo, el desglose por categoría no tiene contexto.

**Independent Test**: con un ciclo abierto y gastos en los tres grupos, abrir el dashboard y ver
que el gastado, lo ahorrado y el % ejecutado de cada grupo cuadran con los gastos y los topes.

**Acceptance Scenarios**:

1. `@003-US1-E1` **Dado** el contexto común y gastos de $150.000 en "Supermercado", $90.000 en
   "Delivery" y $300.000 en "Fondo de emergencia", **Cuando** veo el dashboard, **Entonces** se
   muestra el ciclo "28-11-2026 → 28-12-2026 (estimado)" con sueldo $1.500.000, "Gastado
   $240.000 (16 % del sueldo)", "Ahorrado $300.000 (20 % del sueldo)", y necesidades 20 %
   ejecutado ($150.000 de $750.000), deseos 20 % ($90.000 de $450.000) y ahorro 100 % ($300.000
   de $300.000).
2. `@003-US1-E2` **Dado** el contexto común y gastos de $45.990 en "Supermercado" y $449.999 en
   "Delivery", **Cuando** veo el dashboard, **Entonces** necesidades muestra 6 % ejecutado y
   deseos 99 % ejecutado.
3. `@003-US1-E3` **Dado** el contexto común y gastos de $495.000 en "Delivery", **Cuando** veo el
   dashboard, **Entonces** deseos muestra 110 % ejecutado con estilo de advertencia y el aviso
   "Te pasaste del tope de Deseos por $45.000".
4. `@003-US1-E4` **Dado** que no hay ningún ciclo abierto, **Cuando** veo el dashboard,
   **Entonces** se muestra el mensaje "Abre el ciclo registrando tu sueldo" y ningún monto.
5. `@003-US1-E5` **Dado** el contexto común, existe "Tarjeta Crédito Demo", un gasto de $150.000
   en "Supermercado" pagado con ella y una transferencia de $150.000 de "Cuenta Vista Demo" a
   "Tarjeta Crédito Demo", **Cuando** veo el dashboard, **Entonces** el gastado es $150.000
   y necesidades muestra 20 % ejecutado.
6. `@003-US1-E6` **Dado** el contexto común, un gasto de $150.000 en "Supermercado" y que ya vi
   el dashboard con necesidades en 20 %, **Cuando** cambio ese gasto a $120.000 y vuelvo a ver el
   dashboard, **Entonces** el gastado es $120.000 y necesidades muestra 16 % ejecutado.
7. `@003-US1-E7` **Dado** el contexto común con porcentajes necesidades 80 %, deseos 20 % y
   ahorro 0 %, y un gasto de $10.000 en "Fondo de emergencia", **Cuando** veo el dashboard,
   **Entonces** ahorro muestra gastado $10.000 y "Sin tope" en lugar de un porcentaje.
8. `@003-US1-E8` **Dado** el contexto común, **Cuando** registro un ingreso de $35.000 con la
   nota "Reembolso seguro Demo" y veo el dashboard, **Entonces** se muestra "Otros ingresos
   $35.000" junto al sueldo, el gastado sigue en $0 y los topes no cambian.

---

### User Story 2 - Ver el gastado y el % ejecutado por categoría (Priority: P2)

Dentro de cada grupo veo en qué categorías se fue la plata: cuánto gasté en cada una y qué parte
del tope del grupo representa. Así sé qué categoría me está comiendo el grupo.

**Why this priority**: es el detalle que explica el % del grupo; sin el resumen (US1) no tiene
contexto.

**Independent Test**: con varios gastos en categorías de un mismo grupo, ver que cada categoría
muestra su gastado y su %, ordenadas de mayor a menor gastado.

**Acceptance Scenarios**:

1. `@003-US2-E1` **Dado** el contexto común y gastos de $150.000 y $60.000 en "Supermercado" y
   $40.000 en "Transporte", **Cuando** veo el detalle de necesidades, **Entonces** se muestran
   "Supermercado" $210.000 (28 %) y "Transporte" $40.000 (5 %), en ese orden, y necesidades
   $250.000 (33 %); cada % es sobre el tope de necesidades, $750.000.
2. `@003-US2-E2` **Dado** el contexto común y un gasto de $30.000 en "Delivery", **Cuando** veo el
   detalle de deseos, **Entonces** se muestra solo "Delivery" $30.000 y no aparece "Streaming",
   que no tiene gastos en el ciclo.
3. `@003-US2-E3` **Dado** el contexto común y gastos de $20.000 en "Delivery" y $20.000 en
   "Streaming", **Cuando** veo el detalle de deseos, **Entonces** "Delivery" aparece antes que
   "Streaming" (mismo gastado, orden alfabético).
4. `@003-US2-E4` **Dado** el contexto común y un gasto de $20.000 en "Delivery", **Cuando** cambio
   "Delivery" al grupo necesidades y veo el dashboard, **Entonces** "Delivery" aparece en el
   detalle de necesidades con $20.000 y deseos muestra 0 % ejecutado.
5. `@003-US2-E5` **Dado** el contexto común y un gasto de $480.000 en "Delivery", **Cuando** veo
   el detalle de deseos, **Entonces** "Delivery" muestra $480.000 sin aviso propio: el único
   aviso es el del grupo, "Te pasaste del tope de Deseos por $30.000".

---

### User Story 3 - Ver el dashboard de ciclos anteriores (Priority: P3)

Elijo un ciclo anterior por su rango de fechas y veo su dashboard tal como quedó: sueldo,
gastado, % por grupo y por categoría. Si reabro un ciclo para corregirlo, su dashboard refleja la
corrección.

**Why this priority**: comparar con ciclos pasados es útil, pero el día a día se resuelve con el
ciclo abierto (US1, US2).

**Independent Test**: con un ciclo cerrado y uno abierto, elegir el cerrado y ver sus números,
distintos de los del abierto.

**Acceptance Scenarios**:

1. `@003-US3-E1` **Dado** que el ciclo "28-11-2026 → 27-12-2026" está cerrado con sueldo
   $1.500.000 y gastos de $165.990 en "Supermercado", hay un ciclo abierto desde 27-12-2026 y hoy
   es 05-01-2027, **Cuando** elijo ese ciclo en el dashboard, **Entonces** se muestra
   "28-11-2026 → 27-12-2026" con gastado $165.990 y necesidades 22 % ejecutado.
2. `@003-US3-E2` **Dado** los ciclos "28-10-2026 → 28-11-2026" y "28-11-2026 → 27-12-2026"
   cerrados, un ciclo abierto desde 27-12-2026 y hoy es 05-01-2027, **Cuando** veo la lista de
   ciclos del dashboard, **Entonces** aparecen en este orden: "27-12-2026 → 27-01-2027
   (estimado)", "28-11-2026 → 27-12-2026" y "28-10-2026 → 28-11-2026", y el abierto está elegido.
3. `@003-US3-E3` **Dado** que el ciclo "28-11-2026 → 27-12-2026" está reabierto con el motivo
   "Corrección Demo" y gastos de $165.990 en "Supermercado", y hoy es 05-01-2027, **Cuando**
   registro en él un gasto de $10.000 en "Supermercado" con fecha 15-12-2026 y veo su dashboard,
   **Entonces** el gastado es $175.990 y necesidades muestra 23 % ejecutado.
4. `@003-US3-E4` **Dado** que el ciclo "28-11-2026 → 27-12-2026" está cerrado con un gasto de
   $20.000 en "Delivery" (deseos), que después cambié "Delivery" al grupo necesidades y que hoy es
   05-01-2027, **Cuando** elijo ese ciclo en el dashboard, **Entonces** "Delivery" aparece en el
   detalle de deseos con $20.000.

---

### User Story 4 - Ver en qué punto del ciclo voy (Priority: P4)

Veo en qué día del ciclo estoy y cuántos días faltan para el próximo abono estimado, para
comparar el avance del ciclo con lo que llevo gastado.

**Why this priority**: da contexto al % ejecutado, pero el dashboard funciona sin él.

**Independent Test**: con un ciclo abierto, ver el día del ciclo y los días que faltan, según
hoy.

**Acceptance Scenarios**:

1. `@003-US4-E1` **Dado** el contexto común, **Cuando** veo el dashboard, **Entonces** se muestra
   "Día 8 de 30" y "Faltan 23 días para el próximo abono (estimado)".
2. `@003-US4-E2` **Dado** el contexto común y que hoy es 28-12-2026, **Cuando** veo el dashboard,
   **Entonces** se muestra "Día 31" (sin "de 30") y "El abono estimado es hoy".
3. `@003-US4-E3` **Dado** el contexto común y que hoy es 31-12-2026, **Cuando** veo el dashboard,
   **Entonces** se muestra "Día 34" (sin "de 30") y "El abono estimado era el 28-12-2026", y
   ningún conteo negativo.
4. `@003-US4-E4` **Dado** que el ciclo "28-11-2026 → 27-12-2026" está cerrado y hoy es
   05-01-2027, **Cuando** elijo ese ciclo en el dashboard, **Entonces** no se muestra el avance
   del ciclo.

---

### Edge Cases

- **Redondeo del %**: hacia abajo, así "100 %" solo aparece cuando se llegó al tope
  (`@003-US1-E2`: $449.999 de $450.000 es 99 %). Puede superar 100 % (`@003-US1-E3`).
- **Grupo con tope $0** (porcentaje 0 %): no hay % que calcular; se muestra "Sin tope" junto al
  gastado (`@003-US1-E7`). Sus categorías muestran su gastado sin %.
- **Sin gastos**: los tres grupos en 0 % y el detalle de cada grupo vacío, con el mensaje "Sin
  gastos en este grupo".
- **Ingresos y transferencias**: no cuentan como gasto (`@003-US1-E5`). Los ingresos extra se
  ven como "Otros ingresos", sin tocar topes ni % (`@003-US1-E8`).
- **Abono atrasado**: el ciclo sigue abierto hasta que llega el sueldo, así que el día sigue
  contando: "Día 34" (sin "de 30") y "El abono estimado era el <fecha>", sin días negativos
  (`@003-US4-E2`, `@003-US4-E3`).
- **Datos siempre al día**: cualquier alta, edición o borrado de un gasto, cambio de sueldo, de
  porcentajes, de grupo de una categoría o corrección en un ciclo reabierto se ve la próxima vez
  que se abre el dashboard (`@003-US1-E6`, `@003-US2-E4`, `@003-US3-E3`).
- **Categoría que cambia de grupo**: en el ciclo abierto, sus gastos pasan al grupo nuevo; en los
  ciclos cerrados quedan en el grupo que tenían (spec 001, FR-007; `@003-US2-E4`, `@003-US3-E4`).
- **Categoría renombrada o borrada**: se muestra con su nombre actual. Una categoría con gastos no
  se puede borrar (spec 001, FR-006).
- **Suma de % por categoría**: cada % se redondea hacia abajo por separado, así que la suma de
  las categorías puede quedar hasta un punto por categoría bajo el % del grupo.
- **Pasarse del tope**: el dashboard repite los avisos y la señal vigentes de la spec 002; la
  categoría no tiene tope propio y no avisa sola (principio III; `@003-US2-E5`).
- **Editar el sueldo**: cambia los topes y, con ellos, los % ejecutados.

## Requirements *(mandatory)*

### Functional Requirements

**Resumen del ciclo**

- **FR-001**: El dashboard MUST mostrar un ciclo con su rango de fechas (spec 001, FR-011), nunca
  como un mes calendario, y el sueldo que lo abrió.
- **FR-002**: El resumen MUST mostrar por separado "Gastado", la suma de los gastos del ciclo en
  categorías de necesidades y deseos, y "Ahorrado", la suma de los gastos en categorías de
  ahorro, cada uno también como % del sueldo redondeado hacia abajo. Sueldo, ingresos y
  transferencias MUST NOT contar en ninguno de los dos.
- **FR-003**: Para cada grupo, el dashboard MUST mostrar su tope (spec 002), su gastado y su %
  ejecutado = gastado ÷ tope × 100, redondeado hacia abajo a un entero. El % MUST poder superar
  100.
- **FR-004**: Un grupo con tope $0 MUST mostrar "Sin tope" en lugar de un %.
- **FR-005**: El dashboard MUST mostrar los avisos de tope y la señal de necesidades sobre 50 %
  vigentes del ciclo, con los mismos textos y tonos de la spec 002 (FR-011, FR-012). Un grupo
  sobre 100 % se marca con estilo de advertencia, salvo ahorro, que no usa estilo de advertencia.
- **FR-006**: El dashboard MUST mostrar la suma de los ingresos extra del ciclo como "Otros
  ingresos", junto al sueldo y aparte de él. MUST NOT cambiar topes ni % ejecutados (los
  ingresos extra no entran al reparto; constitución, Fuera de alcance). Sin ingresos extra, la
  línea no se muestra.

**Por categoría**

- **FR-007**: Para cada grupo, el dashboard MUST mostrar las categorías con gastos en el ciclo,
  cada una con su gastado y su % = gastado de la categoría ÷ tope de su grupo × 100,
  redondeado hacia abajo, ordenadas de mayor a menor gastado y, a igual gastado, por nombre.
- **FR-008**: Una categoría MUST aparecer en el grupo con que se registraron sus gastos en ese
  ciclo: en el ciclo abierto, el grupo actual de la categoría; en un ciclo cerrado o reabierto,
  el que tenían sus gastos al cerrarse (spec 001, FR-007).
- **FR-009**: El % de una categoría MUST NOT ser un tope ni generar avisos propios: el presupuesto
  es solo por grupo (principio III; spec 002, FR-006).

**Ciclos**

- **FR-010**: El dashboard MUST poder verse para el ciclo abierto y para cualquier ciclo cerrado o
  reabierto, elegido de una lista por rango de fechas: el abierto primero y elegido por defecto,
  después los demás del más reciente al más antiguo.
- **FR-011**: Sin ciclo abierto, el dashboard MUST mostrar "Abre el ciclo registrando tu sueldo".
  Los ciclos cerrados siguen disponibles en la lista.
- **FR-012**: Todo cambio que afecte el ciclo (gastos, sueldo, porcentajes, grupo de una
  categoría, correcciones en un ciclo reabierto) MUST verse la próxima vez que se abre su
  dashboard.
- **FR-013**: En el ciclo abierto, el dashboard MUST mostrar el avance del ciclo: "Día X de Y",
  donde el día de inicio es el día 1 e Y son los días entre el inicio y el próximo abono
  estimado, y "Faltan N días para el próximo abono (estimado)". Desde el día del abono
  estimado, el contador MUST mostrar solo "Día X" (sin "de Y"): ese día, junto a "El abono
  estimado es hoy"; después, junto a "El abono estimado era el <fecha>". Nunca hay conteos
  negativos. En ciclos cerrados y reabiertos no se muestra.

**Presentación**

- **FR-014**: Los montos MUST mostrarse en CLP, sin decimales y con separador de miles; los % como
  enteros seguidos de " %".
- **FR-015**: La app MUST abrir en el dashboard. Transacciones y Presupuesto MUST seguir
  accesibles desde la navegación.

### Key Entities *(include if feature involves data)*

- **Resumen del ciclo** (derivado, no se guarda): ciclo y su rango, sueldo, otros ingresos,
  gastado y ahorrado (montos y % del sueldo), los tres grupos, los avisos vigentes y, en el ciclo
  abierto, su avance.
- **Ejecución del grupo** (derivado): tope, gastado, % ejecutado y sus categorías.
- **Ejecución de la categoría** (derivado): categoría, gastado y %.
- Ciclo, Grupo, Categoría y Transacción: spec 001. Topes, porcentajes, avisos y señal: spec 002.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: En el 100 % de los casos de prueba, el gastado es la suma de los gastos de
  necesidades y deseos del ciclo, lo ahorrado la de ahorro, y el gastado de cada grupo y
  categoría cuadra al peso.
- **SC-002**: En el 100 % de los casos de prueba, el % ejecutado de cada grupo es gastado ÷ tope ×
  100 redondeado hacia abajo.
- **SC-003**: Después de cualquier cambio en un ciclo, su dashboard muestra los datos nuevos la
  próxima vez que se abre: 0 casos desactualizados.
- **SC-004**: Saber el % ejecutado de un grupo toma menos de 5 segundos desde que se abre la app.
- **SC-005**: El dashboard de un ciclo con 300 gastos se muestra en menos de 1 segundo.

## Assumptions

- Usuario único, sin auth, moneda única CLP (principio I).
- El dashboard no reemplaza al presupuesto de la spec 002: el presupuesto muestra el reparto y el
  restante; el dashboard, el % ejecutado y el desglose por categoría.
- "Disponible Real del Ciclo" de DESIGN.md (descontar cuentas pendientes) no se construye: no hay
  cuentas pendientes en v1 hasta los recurrentes de la spec 004.
- No hay comparación entre ciclos ni gráficos históricos: se ve un ciclo a la vez.
- Hoy es un dato que se entrega al sistema, para que los escenarios sean reproducibles.
