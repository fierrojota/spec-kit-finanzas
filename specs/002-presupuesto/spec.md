# Feature Specification: Presupuesto 50-30-20 del ciclo

**Feature Branch**: `002-presupuesto`

**Created**: 2026-11-23

**Status**: Draft

**Input**: User description: "002 · Presupuesto 50-30-20: reparto del sueldo del ciclo y restante
por grupo." (mapa de specs, principio I de la constitución; reglas del principio III)

## Clarifications

### Session 2026-11-25

- Q: ¿Qué significa "apartar el ahorro primero, al abrir el ciclo"? → A: Solo se muestra: desde
  que abre el ciclo, el ahorro aparece primero en el presupuesto como "apartado" y lo disponible
  para gastar es el sueldo menos el tope de ahorro. La app no mueve plata ni registra nada; el
  ahorro se ejecuta con gastos en categorías de ahorro.
- Q: ¿Cuándo se señala "necesidades sobre 50 %"? → A: Cuando lo gastado en necesidades supera el
  50 % del sueldo del ciclo, aunque su tope configurado sea mayor. Es una señal distinta del
  aviso de tope y no bloquea nada.
- Q: ¿Dónde aparecen el aviso de tope y la señal de necesidades sobre 50 %? → A: En los dos
  lugares: al registrar o editar un gasto, la confirmación muestra el aviso y la señal vigentes
  de los grupos que tocó ese gasto; además se ven en el presupuesto mientras sigan vigentes.
- Q: ¿Qué mensaje muestra la app al pasarse del tope de ahorro? → A: Un aviso con texto y tono
  propios, "Ahorraste $X más de lo planeado", sin estilo de advertencia; no bloquea y el
  restante queda negativo.

## User Scenarios & Testing *(mandatory)*

Convenciones de los escenarios:

- Todos los datos son ficticios (principio IV).
- Fechas en formato `dd-mm-aaaa`; "hoy" es un dato del escenario, no el reloj del sistema.
- Montos en CLP, enteros, mostrados con separador de miles y sin decimales (`$1.500.000`);
  negativos como `-$15.000`.
- ID de escenario: `@002-USn-En` (spec, historia, escenario).
- Ciclos, cuentas, categorías y transacciones se crean como define la spec 001.

Contexto común (salvo que el escenario diga otra cosa): hay un ciclo abierto desde 28-11-2026
con sueldo $1.500.000 en "Cuenta Vista Demo", con los porcentajes por defecto (necesidades 50 %,
deseos 30 %, ahorro 20 %); existen las categorías "Supermercado" (necesidades), "Delivery"
(deseos) y "Fondo de emergencia" (ahorro); hoy es 05-12-2026.

### User Story 1 - Ver el reparto del sueldo del ciclo (Priority: P1)

Abro el presupuesto y veo cuánto del sueldo del ciclo le toca a cada grupo: necesidades, deseos
y ahorro. El reparto se calcula sobre el sueldo que abrió el ciclo y se muestra con el rango de
fechas del ciclo, nunca como un mes.

**Why this priority**: es la regla de estructura del producto (principio III). Sin topes por
grupo no hay restante ni avisos.

**Independent Test**: con un ciclo abierto, abrir el presupuesto y ver los tres topes, que suman
exactamente el sueldo.

**Acceptance Scenarios**:

1. `@002-US1-E1` **Dado** el contexto común, **Cuando** veo el presupuesto, **Entonces** se
   muestra el ciclo "28-11-2026 → 28-12-2026 (estimado)" con sueldo $1.500.000 y topes de
   $750.000 en necesidades, $450.000 en deseos y $300.000 en ahorro.
2. `@002-US1-E2` **Dado** un ciclo abierto desde 28-11-2026 con sueldo $1.454.011 y los
   porcentajes por defecto, **Cuando** veo el presupuesto, **Entonces** los topes son $727.005
   en necesidades, $436.203 en deseos y $290.803 en ahorro, que suman $1.454.011.
3. `@002-US1-E3` **Dado** el contexto común, **Cuando** cambio el monto del sueldo del ciclo a
   $1.480.000, **Entonces** los topes son $740.000 en necesidades, $444.000 en deseos y $296.000
   en ahorro.
4. `@002-US1-E4` **Dado** que no hay ningún ciclo abierto, **Cuando** veo el presupuesto,
   **Entonces** se muestra el mensaje "Abre el ciclo registrando tu sueldo" y ningún tope.
5. `@002-US1-E5` **Dado** que no hay ningún ciclo abierto y hoy es 28-11-2026, **Cuando** registro
   un sueldo de $1.500.000 con fecha 28-11-2026 y veo el presupuesto, **Entonces** el ahorro
   aparece primero, como "Ahorro apartado $300.000", seguido de "Disponible para gastar
   $1.200.000" (necesidades $750.000 y deseos $450.000).

---

### User Story 2 - Ver el restante por grupo (Priority: P2)

Cada gasto del ciclo descuenta del tope de su grupo. Veo, por grupo, cuánto llevo gastado y
cuánto me queda. Los ingresos extra y las transferencias no cambian el presupuesto.

**Why this priority**: es la pregunta diaria ("¿cuánto me queda para deseos?"); depende de que
existan los topes (US1).

**Independent Test**: con un ciclo abierto y gastos en categorías de distintos grupos, ver el
gastado y el restante de cada grupo cuadrar con los gastos.

**Acceptance Scenarios**:

1. `@002-US2-E1` **Dado** el contexto común, **Cuando** registro un gasto de $45.990 en
   "Supermercado" con fecha 30-11-2026, **Entonces** necesidades muestra gastado $45.990 y
   restante $704.010, y deseos y ahorro siguen con restante $450.000 y $300.000.
2. `@002-US2-E2` **Dado** el contexto común, **Cuando** registro un ingreso de $35.000 con la
   nota "Reembolso seguro Demo", **Entonces** los topes y los restantes de los tres grupos no
   cambian.
3. `@002-US2-E3` **Dado** el contexto común, existe "Tarjeta Crédito Demo" y un gasto de $45.990
   en "Supermercado" pagado con ella, **Cuando** transfiero $45.990 de "Cuenta Vista Demo" a
   "Tarjeta Crédito Demo", **Entonces** necesidades sigue con gastado $45.990 y restante
   $704.010.
4. `@002-US2-E4` **Dado** el contexto común, **Cuando** registro un gasto de $300.000 en "Fondo
   de emergencia", **Entonces** ahorro muestra gastado $300.000 y restante $0.
5. `@002-US2-E5` **Dado** el contexto común y un gasto de $20.000 en "Delivery" con
   "Delivery" en necesidades, **Cuando** cambio "Delivery" al grupo deseos, **Entonces**
   necesidades muestra restante $750.000 y deseos restante $430.000.
6. `@002-US2-E6` **Dado** que el ciclo "28-11-2026 → 27-12-2026" está cerrado con sueldo
   $1.500.000 y gastos de $165.990 en "Supermercado", y hoy es 05-01-2027, **Cuando** veo su presupuesto,
   **Entonces** necesidades muestra gastado $165.990 y restante $584.010, y el ciclo se muestra
   como "28-11-2026 → 27-12-2026".

---

### User Story 3 - Avisos: pasarse del tope y necesidades sobre 50 % (Priority: P3)

Si mis gastos de un grupo superan su tope, la app me avisa cuánto me pasé, pero nunca me impide
registrar el gasto. Además, si lo gastado en necesidades supera la mitad del sueldo, la app lo
señala aunque yo haya subido el tope de necesidades.

**Why this priority**: el aviso es lo que vuelve útil al presupuesto, pero sin topes (US1) ni
gastado (US2) no hay nada que avisar.

**Independent Test**: con un grupo cerca de su tope, registrar un gasto que lo supere y ver que
se guarda, que el restante queda negativo y que aparece el aviso; con necesidades en 60 %, gastar
más de la mitad del sueldo en necesidades y ver la señal.

**Acceptance Scenarios**:

1. `@002-US3-E1` **Dado** el contexto común y gastos por $430.000 en "Delivery" (deseos),
   **Cuando** registro un gasto de $35.000 en "Delivery", **Entonces** el gasto se guarda, al
   guardarlo aparece el aviso "Te pasaste del tope de Deseos por $15.000", y el presupuesto
   muestra deseos con restante -$15.000 y el mismo aviso.
2. `@002-US3-E2` **Dado** el contexto común y gastos por $415.000 en "Delivery", **Cuando**
   registro un gasto de $35.000 en "Delivery", **Entonces** deseos muestra restante $0 y no
   aparece ningún aviso.
3. `@002-US3-E3` **Dado** el contexto común, gastos por $430.000 en "Delivery" y un gasto de
   $35.000 en "Delivery" (deseos con restante -$15.000 y aviso), **Cuando** cambio ese gasto a
   $15.000, **Entonces** al guardar no aparece ningún aviso, y el presupuesto muestra deseos con
   restante $5.000 y sin aviso.
4. `@002-US3-E4` **Dado** el contexto común con porcentajes 60/20/20 (tope de necesidades
   $900.000) y gastos por $720.000 en "Supermercado", **Cuando** registro un gasto de $60.000 en
   "Supermercado", **Entonces** necesidades muestra restante $120.000, no hay aviso de tope y
   aparece la señal "Necesidades supera el 50 % del sueldo ($780.000 de $1.500.000)".
5. `@002-US3-E5` **Dado** el contexto común con porcentajes 60/20/20 y gastos por $700.000 en
   "Supermercado", **Cuando** registro un gasto de $50.000 en "Supermercado", **Entonces**
   necesidades suma $750.000, exactamente el 50 % del sueldo, y no aparece la señal.
6. `@002-US3-E6` **Dado** el contexto común y gastos por $740.000 en "Supermercado", **Cuando**
   registro un gasto de $20.000 en "Supermercado", **Entonces** el gasto se guarda y, al
   guardarlo y en el presupuesto, aparecen el aviso "Te pasaste del tope de Necesidades por
   $10.000" y la señal "Necesidades supera el 50 % del sueldo ($760.000 de $1.500.000)".
7. `@002-US3-E7` **Dado** el contexto común y gastos por $300.000 en "Fondo de emergencia",
   **Cuando** registro un gasto de $20.000 en "Fondo de emergencia", **Entonces** el gasto se
   guarda, ahorro muestra restante -$20.000 y, al guardarlo y en el presupuesto, aparece el
   aviso "Ahorraste $20.000 más de lo planeado", sin estilo de advertencia.

---

### User Story 4 - Ajustar los porcentajes del reparto (Priority: P4)

Cambio los porcentajes de los grupos (por ejemplo, 60/20/20 si mis necesidades no caben en el
50 %). Siempre suman 100 %. El cambio rige para el ciclo abierto y los siguientes; los ciclos
cerrados conservan el reparto con que se cerraron.

**Why this priority**: 50/30/20 es el punto de partida y funciona sin configurar nada; ajustarlo
es menos frecuente.

**Independent Test**: cambiar los porcentajes, ver los topes del ciclo abierto recalculados y ver
que un ciclo cerrado no cambia.

**Acceptance Scenarios**:

1. `@002-US4-E1` **Dado** el contexto común, **Cuando** cambio los porcentajes a necesidades
   60 %, deseos 20 % y ahorro 20 %, **Entonces** los topes del ciclo abierto son $900.000,
   $300.000 y $300.000.
2. `@002-US4-E2` **Dado** el contexto común, **Cuando** cambio los porcentajes a necesidades
   50 %, deseos 30 % y ahorro 15 %, **Entonces** se rechaza con el mensaje "Los porcentajes deben
   sumar 100 % (suman 95 %)" y los topes no cambian.
3. `@002-US4-E3` **Dado** el contexto común, **Cuando** cambio el porcentaje de necesidades a
   "50,5", **Entonces** se rechaza con el mensaje "Cada porcentaje debe ser un número entero entre
   0 y 100" y los porcentajes no cambian.
4. `@002-US4-E4` **Dado** que el ciclo "28-11-2026 → 27-12-2026" está cerrado con los
   porcentajes por defecto, hay un ciclo abierto desde 27-12-2026 y hoy es 05-01-2027, **Cuando** cambio los
   porcentajes a 60/20/20, **Entonces** el ciclo cerrado sigue mostrando un tope de necesidades
   de $750.000.
5. `@002-US4-E5` **Dado** que cambié los porcentajes a 60/20/20 y hoy es 27-12-2026, **Cuando**
   registro un sueldo de $1.454.011 con fecha 27-12-2026, **Entonces** el ciclo nuevo tiene topes
   de $872.406 en necesidades, $290.802 en deseos y $290.803 en ahorro.

---

### Edge Cases

- **Redondeo**: el sueldo no siempre se divide exacto. Necesidades y deseos se redondean hacia
  abajo y el ahorro recibe el resto, así los topes suman el sueldo al peso y el ahorro nunca
  queda bajo su porcentaje (`@002-US1-E2`, `@002-US4-E5`).
- **Llegar justo al tope**: restante $0 no es pasarse; no hay aviso (`@002-US3-E2`).
- **Pasarse del tope**: el gasto se guarda siempre; el restante queda negativo y aparece el
  aviso (`@002-US3-E1`).
- **Pasarse del tope de ahorro**: también avisa y no bloquea, pero con texto y tono propios
  ("Ahorraste $X más de lo planeado"), sin estilo de advertencia, porque ahorrar de más no es un
  problema (`@002-US3-E7`).
- **Porcentaje 0 %**: se permite; ese grupo tiene tope $0 y cualquier gasto en él avisa. Con
  ahorro en 0 %, el ahorro apartado es $0 y todo el sueldo queda disponible para gastar.
- **Necesidades sobre 50 % con tope mayor**: con 60/20/20 se puede gastar hasta $900.000 en
  necesidades sin aviso de tope, pero sobre $750.000 aparece la señal (`@002-US3-E4`).
- **Necesidades justo en 50 %**: no aparece la señal (`@002-US3-E5`).
- **Dónde aparecen aviso y señal**: al guardar un gasto (alta o edición) se muestran los
  vigentes de los grupos que tocó: el suyo y, si cambió de categoría a otro grupo, también el
  anterior. Un gasto en un grupo que ya estaba pasado vuelve a mostrar el aviso con el exceso
  nuevo. Ingresos y transferencias no muestran avisos. El presupuesto muestra todos los vigentes
  del ciclo.
- **Aviso y señal juntos**: con 50/30/20, pasarse del tope de necesidades también es superar el
  50 % del sueldo: aparecen ambos (`@002-US3-E6`).
- **Editar el sueldo**: los topes del ciclo se recalculan con el sueldo nuevo (`@002-US1-E3`).
- **Deshacer abono (spec 001)**: el ciclo anterior vuelve a estar abierto con su sueldo y sus
  porcentajes de siempre, y suma los gastos que vuelven a él.
- **Ciclo reabierto**: conserva sus porcentajes; sus topes se recalculan solo si cambia su
  sueldo, y su restante cambia con los gastos que se corrigen en él.
- **Cambiar el grupo de una categoría**: mueve su gastado del ciclo abierto al grupo nuevo; los
  ciclos cerrados no cambian (`@002-US2-E5`; spec 001, FR-007).
- **Ingresos extra y transferencias**: no cambian topes ni restante (`@002-US2-E2`,
  `@002-US2-E3`).

## Requirements *(mandatory)*

### Functional Requirements

**Reparto**

- **FR-001**: Cada ciclo MUST tener un porcentaje para cada grupo (necesidades, deseos, ahorro),
  y su tope por grupo MUST calcularse como sueldo del ciclo × porcentaje.
- **FR-002**: Los topes MUST ser enteros en CLP y sumar exactamente el sueldo del ciclo:
  necesidades y deseos se redondean hacia abajo y el ahorro recibe la diferencia.
- **FR-003**: Los porcentajes por defecto MUST ser necesidades 50 %, deseos 30 % y ahorro 20 %.
- **FR-004**: Desde que abre el ciclo, el presupuesto MUST mostrar primero el tope de ahorro como
  "apartado" y luego lo disponible para gastar (sueldo menos tope de ahorro), repartido en
  necesidades y deseos. Apartar el ahorro MUST NOT mover plata ni registrar transacciones; el
  ahorro se ejecuta con gastos en categorías de ahorro.
- **FR-005**: Los topes MUST recalcularse cuando cambia el sueldo del ciclo (spec 001, FR-025).
- **FR-006**: MUST NOT existir topes por categoría: el presupuesto es solo por grupo.

**Porcentajes**

- **FR-007**: Usuarios MUST poder cambiar los porcentajes de los tres grupos. Cada uno MUST ser
  un entero entre 0 y 100 y los tres MUST sumar 100; si no, MUST rechazarse sin cambiar nada,
  indicando cuánto suman.
- **FR-008**: Un cambio de porcentajes MUST aplicarse al ciclo abierto y a los ciclos que se
  abran después. Los ciclos cerrados y el reabierto MUST conservar sus porcentajes.

**Gastado, restante y avisos**

- **FR-009**: El gastado de un grupo MUST ser la suma de los gastos del ciclo que cuentan en ese
  grupo (spec 001, FR-007). Sueldo, ingresos y transferencias MUST NOT contar.
- **FR-010**: El restante de un grupo MUST ser su tope menos su gastado, y MUST mostrarse aunque
  sea negativo.
- **FR-011**: Cuando el gastado de un grupo supera su tope, el sistema MUST mostrar un aviso con
  el grupo y el exceso, y MUST NOT bloquear el registro ni la edición del gasto. En necesidades
  y deseos el aviso es "Te pasaste del tope de <Grupo> por $X", con estilo de advertencia; en
  ahorro es "Ahorraste $X más de lo planeado", sin estilo de advertencia. El aviso MUST
  verse en el presupuesto mientras siga vigente y también al guardar (registrar o editar) un
  gasto de ese grupo, como parte de la confirmación.
- **FR-012**: Cuando lo gastado en necesidades supera el 50 % del sueldo del ciclo, el sistema
  MUST mostrar una señal con el gastado y el sueldo, aunque el tope de necesidades sea mayor. Es
  independiente del aviso de tope (pueden aparecer ambos) y MUST NOT bloquear nada. Exactamente
  50 % no es superarlo. Se muestra en los mismos lugares que el aviso (FR-011), al guardar un
  gasto de necesidades.

**Presentación**

- **FR-013**: El presupuesto MUST poder verse para el ciclo abierto y para cualquier ciclo
  cerrado o reabierto, identificado por su rango de fechas, nunca por un mes calendario.
- **FR-014**: Sin ciclo abierto, el presupuesto MUST mostrar "Abre el ciclo registrando tu
  sueldo".
- **FR-015**: Los montos MUST mostrarse en CLP, sin decimales, con separador de miles y `-$` en
  negativos.

### Key Entities *(include if feature involves data)*

- **Configuración de reparto**: los porcentajes vigentes de necesidades, deseos y ahorro.
  Enteros, suman 100. Los toma cada ciclo nuevo.
- **Reparto del ciclo**: porcentajes que usa un ciclo y sus tres topes derivados del sueldo. Se
  fija al abrir el ciclo y solo cambia si el ciclo está abierto (cambio de porcentajes) o si
  cambia su sueldo.
- **Estado del grupo en el ciclo** (derivado, no se guarda): tope, gastado, restante y si hay
  aviso. Del ciclo se derivan también el ahorro apartado, lo disponible para gastar y la señal de
  necesidades sobre 50 %.
- Ciclo, Grupo, Categoría y Transacción: definidos en la spec 001.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: En el 100 % de los casos de prueba, los tres topes suman exactamente el sueldo del
  ciclo, al peso.
- **SC-002**: En el 100 % de los casos de prueba, el restante de cada grupo es igual a su tope
  menos la suma de sus gastos del ciclo, al peso.
- **SC-003**: Ningún gasto se rechaza por superar el tope de un grupo: 0 bloqueos.
- **SC-004**: Saber cuánto queda en un grupo toma menos de 5 segundos desde que se abre la app.
- **SC-005**: Cambiar los porcentajes no altera los topes de ningún ciclo cerrado: 0 cambios.

## Assumptions

- Usuario único, sin auth, moneda única CLP (principio I).
- Los grupos son fijos: necesidades, deseos y ahorro (spec 001, FR-004).
- La base del reparto es solo el sueldo del ciclo; los ingresos extra no la cambian (constitución
  1.0.1, Fuera de alcance; spec 001, FR-019).
- El % ejecutado por grupo y por categoría, y el dashboard, son de la spec 003. Esta spec muestra
  tope, gastado y restante por grupo, que es lo mínimo para el restante y el aviso.
- No se arrastra el remanente de un ciclo al siguiente (Fuera de alcance v1).
- Pasarse del tope avisa en los tres grupos (principio III); solo cambian el texto y el tono en
  ahorro (FR-011).
- Hoy es un dato que se entrega al sistema, para que los escenarios sean reproducibles.
