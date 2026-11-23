# Feature Specification: Transacciones y ciclo de sueldo

**Feature Branch**: `main` (sin rama propia)

**Created**: 2026-11-23

**Status**: Draft

**Input**: User description: "001 · Transacciones: abrir y cerrar el ciclo con el sueldo; cuentas,
categorías (cada una en un grupo), ingresos y gastos." (mapa de specs, principio I de la
constitución)

## Clarifications

### Session 2026-11-23

- Q: Cuando reabro un ciclo cerrado y ya hay otro abierto después, ¿cómo se cumple la regla de
  un solo ciclo abierto? → A: "Reabierto" es un estado distinto de "abierto": conviven un ciclo
  abierto y como máximo un ciclo reabierto, y el reabierto se vuelve a cerrar con el mismo rango.
- Q: ¿Se puede registrar un ingreso que no sea el sueldo, como un reembolso o la venta de algo
  usado? → A: Sí: el ingreso sube el saldo de la cuenta y aparece en el ciclo, pero no cuenta
  para el reparto 50-30-20 ni lleva categoría.
- Q: ¿Esta spec incluye mover plata entre tus propias cuentas, por ejemplo pagar la tarjeta de
  crédito desde la cuenta vista? → A: Sí: una transferencia mueve saldo de una cuenta a otra; no
  es gasto ni ingreso, no cuenta para el presupuesto y queda en el ciclo de su fecha (US6).
- Q: ¿Qué se puede hacer con el sueldo que abrió un ciclo si lo anoté mal o no correspondía?
  → A: En el ciclo abierto, monto y cuenta se editan libremente. La fecha solo se edita
  libremente en el primer ciclo; si hay un ciclo anterior, se corrige con "deshacer abono" (motivo
  obligatorio, queda en el historial del ciclo anterior, que vuelve a estar abierto con sus
  transacciones; se rechaza si hay un ciclo reabierto) y registrando el sueldo de nuevo. En un
  ciclo cerrado, nada sin reabrirlo; reabierto, solo monto y cuenta. (Ajustado desde la opción
  original para no editar un ciclo cerrado sin motivo, principio III.)

## User Scenarios & Testing *(mandatory)*

Convenciones de los escenarios:

- Todos los datos son ficticios (principio IV).
- Fechas en formato `dd-mm-aaaa`; "hoy" es un dato del escenario, no el reloj del sistema.
- Montos en CLP, enteros, mostrados con separador de miles y sin decimales (`$1.500.000`).
- ID de escenario: `@001-USn-En` (spec, historia, escenario).

### User Story 1 - Abrir el primer ciclo con el sueldo (Priority: P1)

Creo la cuenta donde me abonan el sueldo y registro el abono. Con eso queda abierto mi primer
ciclo, que se muestra con su rango de fechas (abono → próximo abono estimado), nunca como un mes
calendario.

**Why this priority**: sin un ciclo abierto no existe nada más en la app: ni gastos, ni
presupuesto, ni dashboard. Es la unidad de todo (principio III).

**Independent Test**: con la app vacía, crear una cuenta, registrar un sueldo y ver un ciclo
abierto con su rango de fechas, el sueldo y el saldo de la cuenta actualizado.

**Acceptance Scenarios**:

1. `@001-US1-E1` **Dado** que no hay cuentas, **Cuando** creo la cuenta "Cuenta Vista Demo" con
   saldo inicial $250.000, **Entonces** la cuenta aparece en la lista de cuentas con saldo
   $250.000.
2. `@001-US1-E2` **Dado** que existe la cuenta "Cuenta Vista Demo" con saldo $0, no hay ciclos y
   hoy es 28-11-2026, **Cuando** registro un sueldo de $1.500.000 con fecha 28-11-2026 en esa
   cuenta, con periodo mensual, **Entonces** hay un único ciclo abierto que se muestra como
   "28-11-2026 → 28-12-2026 (estimado)", con sueldo $1.500.000, y el saldo de "Cuenta Vista
   Demo" es $1.500.000.
3. `@001-US1-E3` **Dado** que existe "Cuenta Vista Demo", no hay ciclos y hoy es 28-11-2026,
   **Cuando** registro un sueldo de "1500000,50", **Entonces** se rechaza con el mensaje "El
   monto debe ser un número entero mayor que 0" y no se abre ningún ciclo.
4. `@001-US1-E4` **Dado** que existe "Cuenta Vista Demo", no hay ciclos y hoy es 28-11-2026,
   **Cuando** registro un sueldo de $0, **Entonces** se rechaza con el mensaje "El monto debe ser
   un número entero mayor que 0" y no se abre ningún ciclo.
5. `@001-US1-E5` **Dado** que existe "Cuenta Vista Demo", no hay ciclos y hoy es 28-11-2026,
   **Cuando** registro un sueldo de $1.500.000 con fecha 30-11-2026, **Entonces** se rechaza con
   el mensaje "La fecha no puede ser posterior a hoy" y no se abre ningún ciclo.
6. `@001-US1-E6` **Dado** que existe "Cuenta Vista Demo", no hay ciclos y hoy es 31-01-2027,
   **Cuando** registro un sueldo de $1.500.000 con fecha 31-01-2027, periodo mensual,
   **Entonces** el ciclo abierto se muestra como "31-01-2027 → 28-02-2027 (estimado)".
7. `@001-US1-E7` **Dado** que existe "Cuenta Vista Demo", no hay ciclos y hoy es 13-11-2026,
   **Cuando** registro un sueldo de $700.000 con fecha 13-11-2026, periodo quincenal,
   **Entonces** el ciclo abierto se muestra como "13-11-2026 → 28-11-2026 (estimado)".
8. `@001-US1-E8` **Dado** el primer ciclo abierto desde 28-11-2026 con sueldo $1.500.000 en
   "Cuenta Vista Demo" (saldo $1.500.000) y hoy es 30-11-2026, **Cuando** cambio el monto del
   sueldo a $1.480.000, **Entonces** el sueldo del ciclo es $1.480.000 y el saldo de "Cuenta
   Vista Demo" es $1.480.000.
9. `@001-US1-E9` **Dado** el primer ciclo abierto desde 28-11-2026, periodo mensual, sin otras
   transacciones y hoy es 30-11-2026, **Cuando** cambio la fecha del sueldo a 27-11-2026,
   **Entonces** el ciclo se muestra como "27-11-2026 → 27-12-2026 (estimado)".
10. `@001-US1-E10` **Dado** el primer ciclo abierto desde 28-11-2026, un gasto de $45.990 con
    fecha 29-11-2026 y hoy es 30-11-2026, **Cuando** cambio la fecha del sueldo a 30-11-2026,
    **Entonces** se rechaza con el mensaje "Hay transacciones anteriores a esa fecha" y el ciclo
    sigue iniciando el 28-11-2026.
11. `@001-US1-E11` **Dado** que existe "Cuenta Vista Demo", **Cuando** creo la cuenta "cuenta
    vista demo " con saldo inicial $0, **Entonces** se rechaza con el mensaje "Ya existe una cuenta
    con ese nombre" y hay una sola cuenta.
12. `@001-US1-E12` **Dado** que existe "Cuenta Vista Demo" con saldo $250.000, **Cuando** la
    renombro a "Cuenta Sueldo Demo", **Entonces** aparece "Cuenta Sueldo Demo" con saldo $250.000 y
    ya no aparece "Cuenta Vista Demo".
13. `@001-US1-E13` **Dado** que existe "Cuenta Ahorro Demo" sin transacciones, **Cuando** la borro,
    **Entonces** desaparece de la lista de cuentas.
14. `@001-US1-E14` **Dado** que existe "Cuenta Vista Demo", no hay ciclos y hoy es 06-11-2026,
    **Cuando** registro un sueldo de $350.000 con fecha 06-11-2026, periodo semanal, **Entonces**
    el ciclo abierto se muestra como "06-11-2026 → 13-11-2026 (estimado)".
15. `@001-US1-E15` **Dado** que existe "Cuenta Vista Demo" con un sueldo de $1.500.000 registrado
    el 28-11-2026 y hoy es 28-11-2026, **Cuando** intento borrar "Cuenta Vista Demo",
    **Entonces** se rechaza con el mensaje "No se puede borrar: la cuenta tiene 1 transacción" y
    la cuenta sigue existiendo.

---

### User Story 2 - Organizar categorías por grupo (Priority: P2)

Creo las categorías con las que clasifico mis gastos. Cada categoría pertenece a exactamente un
grupo: necesidades, deseos o ahorro. Es la estructura que después usa el presupuesto 50-30-20
(spec 002).

**Why this priority**: todo gasto lleva categoría (US3), así que las categorías van antes. Sin
grupo, el reparto 50-30-20 no tiene dónde caer.

**Independent Test**: crear, renombrar, cambiar de grupo y borrar categorías, y verlas listadas
bajo su grupo, sin necesidad de un ciclo abierto.

**Acceptance Scenarios**:

1. `@001-US2-E1` **Dado** que no hay categorías, **Cuando** creo la categoría "Supermercado" en
   el grupo necesidades, **Entonces** aparece listada bajo "Necesidades".
2. `@001-US2-E2` **Dado** que no hay categorías, **Cuando** creo la categoría "Streaming" sin
   grupo, **Entonces** se rechaza con el mensaje "Elige un grupo: necesidades, deseos o ahorro" y
   no se crea.
3. `@001-US2-E3` **Dado** que existe la categoría "Supermercado", **Cuando** creo la categoría
   "supermercado " (minúsculas y espacio final), **Entonces** se rechaza con el mensaje "Ya
   existe una categoría con ese nombre".
4. `@001-US2-E4` **Dado** que existe la categoría "Delivery" en necesidades, **Cuando** la cambio
   al grupo deseos, **Entonces** aparece listada bajo "Deseos" y ya no bajo "Necesidades".
5. `@001-US2-E5` **Dado** que existe la categoría "Gimnasio" en deseos y no tiene transacciones,
   **Cuando** la borro, **Entonces** desaparece de la lista.
6. `@001-US2-E6` **Dado** que existe la categoría "Fondo de emergencia" en ahorro, **Cuando** la
   renombro a "Fondo emergencia Demo", **Entonces** aparece con el nombre nuevo bajo "Ahorro".

---

### User Story 3 - Registrar gastos e ingresos en el ciclo abierto (Priority: P3)

Anoto cada gasto con monto, fecha, categoría y cuenta. El gasto queda en el ciclo abierto y baja
el saldo de la cuenta. También anoto ingresos que no son el sueldo (por ejemplo, un reembolso):
suben el saldo de la cuenta pero no cambian el sueldo del ciclo. Puedo corregir o borrar
gastos e ingresos mientras el ciclo está abierto.

**Why this priority**: es el uso diario de la app; sin gastos no hay nada que comparar contra el
presupuesto.

**Independent Test**: con un ciclo abierto, una cuenta y una categoría, registrar, editar y
borrar gastos, y ver la lista de transacciones del ciclo y el saldo de la cuenta cuadrar.

Contexto común de US3 (salvo que el escenario diga otra cosa): hay un ciclo abierto desde
28-11-2026 con sueldo $1.500.000 abonado en "Cuenta Vista Demo" (saldo $1.500.000), existe la
categoría "Supermercado" en necesidades y hoy es 05-12-2026.

**Acceptance Scenarios**:

1. `@001-US3-E1` **Dado** el contexto común, **Cuando** registro un gasto de $45.990 en
   "Supermercado", desde "Cuenta Vista Demo", con fecha 30-11-2026, **Entonces** el gasto aparece
   en las transacciones del ciclo abierto y el saldo de "Cuenta Vista Demo" es $1.454.010.
2. `@001-US3-E2` **Dado** que no hay ningún ciclo abierto, existe "Cuenta Vista Demo" y existe
   "Supermercado", **Cuando** registro un gasto de $45.990, **Entonces** se rechaza con el
   mensaje "Abre el ciclo registrando tu sueldo" y no se guarda.
3. `@001-US3-E3` **Dado** el contexto común, **Cuando** registro un gasto de $12.000 con fecha
   27-11-2026, **Entonces** se rechaza con el mensaje "La fecha es anterior al inicio del ciclo
   abierto (28-11-2026)" y no se guarda.
4. `@001-US3-E4` **Dado** el contexto común, **Cuando** registro un gasto de $12.000 sin
   categoría, **Entonces** se rechaza con el mensaje "Elige una categoría" y no se guarda.
5. `@001-US3-E5` **Dado** el contexto común y un gasto de $45.990 en "Supermercado" del
   30-11-2026, **Cuando** cambio su monto a $52.300, **Entonces** el gasto muestra $52.300 y el
   saldo de "Cuenta Vista Demo" es $1.447.700.
6. `@001-US3-E6` **Dado** el contexto común y un gasto de $45.990 en "Supermercado" del
   30-11-2026, **Cuando** lo borro, **Entonces** ya no aparece en el ciclo y el saldo de "Cuenta
   Vista Demo" vuelve a $1.500.000.
7. `@001-US3-E7` **Dado** el contexto común y un gasto de $45.990 en "Supermercado",
   **Cuando** intento borrar la categoría "Supermercado", **Entonces** se rechaza con el mensaje
   "No se puede borrar: la categoría tiene 1 transacción" y la categoría sigue existiendo.
8. `@001-US3-E8` **Dado** el contexto común, **Cuando** registro un gasto de $9.990 en
   "Supermercado" con fecha 06-12-2026, **Entonces** se rechaza con el mensaje "La fecha no puede
   ser posterior a hoy".
9. `@001-US3-E9` **Dado** el contexto común, **Cuando** registro un ingreso de $35.000 con la
    nota "Reembolso seguro Demo", en "Cuenta Vista Demo", con fecha 03-12-2026, **Entonces** el
    ingreso aparece en las transacciones del ciclo abierto, el saldo de "Cuenta Vista Demo" es
    $1.535.000 y el sueldo del ciclo sigue siendo $1.500.000.
10. `@001-US3-E10` **Dado** el contexto común, **Cuando** registro un ingreso de $35.000 con
    categoría "Supermercado", **Entonces** se rechaza con el mensaje "Los ingresos no llevan
    categoría" y no se guarda.
11. `@001-US3-E11` **Dado** el contexto común y un ingreso de $35.000 con la nota "Reembolso
    seguro Demo" del 03-12-2026, **Cuando** cambio su monto a $40.000, **Entonces** el saldo de
    "Cuenta Vista Demo" es $1.540.000 y el sueldo del ciclo sigue siendo $1.500.000.
12. `@001-US3-E12` **Dado** el contexto común y un ingreso de $35.000 del 03-12-2026, **Cuando** lo
    borro, **Entonces** ya no aparece en el ciclo y el saldo de "Cuenta Vista Demo" vuelve a
    $1.500.000.

---

### User Story 4 - Cerrar el ciclo con el siguiente sueldo (Priority: P4)

Cuando me abonan el siguiente sueldo, lo registro y eso cierra el ciclo actual y abre el nuevo en
un solo paso. El ciclo cerrado queda con su rango definitivo (abono → siguiente abono) y no se
edita.

**Why this priority**: sin cierre, la app sirve para un solo ciclo. Es lo que separa "de abono a
abono" del mes calendario.

**Independent Test**: con un ciclo abierto y algunos gastos, registrar el siguiente sueldo y ver
el ciclo anterior cerrado con su rango real, el nuevo abierto, y que el cerrado no acepta
cambios.

Contexto común de US4: hay un ciclo abierto desde 28-11-2026 con sueldo $1.500.000 en "Cuenta
Vista Demo", periodo mensual; existe "Supermercado" en necesidades; hay gastos de $45.990
(30-11-2026) y $120.000 (20-12-2026); hoy es 27-12-2026.

**Acceptance Scenarios**:

1. `@001-US4-E1` **Dado** el contexto común, **Cuando** registro un sueldo de $1.520.000 con fecha
   27-12-2026, **Entonces** el ciclo anterior queda cerrado y se muestra como "28-11-2026 →
   27-12-2026" con gastos por $165.990, hay un único ciclo abierto que se muestra como
   "27-12-2026 → 27-01-2027 (estimado)" con sueldo $1.520.000.
2. `@001-US4-E2` **Dado** el contexto común y además un gasto de $8.500 con fecha 27-12-2026
   registrado antes del sueldo, **Cuando** registro un sueldo de $1.520.000 con fecha
   27-12-2026, **Entonces** el gasto de $8.500 queda en el ciclo nuevo y el ciclo cerrado muestra
   gastos por $165.990.
3. `@001-US4-E3` **Dado** el contexto común, **Cuando** registro un sueldo con fecha 28-11-2026,
   **Entonces** se rechaza con el mensaje "La fecha del sueldo debe ser posterior al inicio del
   ciclo abierto (28-11-2026)" y el ciclo sigue abierto.
4. `@001-US4-E4` **Dado** que el ciclo "28-11-2026 → 27-12-2026" está cerrado, **Cuando** intento
   cambiar el monto del gasto de $45.990 del 30-11-2026, **Entonces** se rechaza con el mensaje
   "El ciclo está cerrado. Reábrelo indicando un motivo" y el gasto no cambia.
5. `@001-US4-E5` **Dado** que el ciclo "28-11-2026 → 27-12-2026" está cerrado y "Supermercado"
   estaba en necesidades, **Cuando** cambio "Supermercado" al grupo deseos, **Entonces** los
   gastos de "Supermercado" del ciclo cerrado siguen contando en necesidades y los del ciclo
   abierto pasan a deseos.
6. `@001-US4-E6` **Dado** el contexto común, un gasto de $8.500 con fecha 27-12-2026 y que
   registré un sueldo de $1.520.000 con fecha 27-12-2026, **Cuando** deshago ese abono con el
   motivo "Monto equivocado", **Entonces** hay un único ciclo abierto que se muestra como
   "28-11-2026 → 28-12-2026 (estimado)" con gastos por $174.490, el sueldo de $1.520.000 ya no
   existe y el historial del ciclo registra "Abono deshecho" con fecha 27-12-2026 y el motivo
   "Monto equivocado".
7. `@001-US4-E7` **Dado** el contexto común y que registré un sueldo de $1.520.000 con fecha
   27-12-2026, **Cuando** intento deshacer ese abono sin motivo, **Entonces** se rechaza con el
   mensaje "Indica el motivo para deshacer el abono" y el ciclo "28-11-2026 → 27-12-2026" sigue
   cerrado.
8. `@001-US4-E8` **Dado** el contexto común y que registré un sueldo de $1.520.000 con fecha
   27-12-2026, **Cuando** intento cambiar la fecha de ese sueldo a 26-12-2026, **Entonces** se
   rechaza con el mensaje "Para cambiar la fecha, deshaz el abono y regístralo de nuevo".
9. `@001-US4-E9` **Dado** el contexto común, que registré un sueldo de $1.520.000 con fecha
   27-12-2026 y que el ciclo "28-10-2026 → 28-11-2026" está reabierto, **Cuando** intento
   deshacer el abono del 27-12-2026 con el motivo "Monto equivocado", **Entonces** se rechaza con
   el mensaje "Cierra el ciclo reabierto antes de deshacer el abono".

---

### User Story 5 - Reabrir un ciclo cerrado con un motivo (Priority: P5)

Si me olvidé de anotar algo en un ciclo cerrado, lo reabro indicando por qué, hago la corrección
y lo vuelvo a cerrar. Queda registro de cada reapertura.

**Why this priority**: es la única vía para corregir un ciclo cerrado (principio III); sin ella,
un error queda para siempre. Es menos frecuente que el resto.

**Independent Test**: cerrar un ciclo, intentar editarlo (falla), reabrirlo con motivo, corregir
un gasto, volver a cerrarlo y ver el motivo en su historial.

Contexto común de US5: el ciclo "28-11-2026 → 27-12-2026" está cerrado con gastos por $165.990;
hay un ciclo abierto desde 27-12-2026; hoy es 03-01-2027.

**Acceptance Scenarios**:

1. `@001-US5-E1` **Dado** el contexto común, **Cuando** intento reabrir el ciclo
   "28-11-2026 → 27-12-2026" sin motivo, **Entonces** se rechaza con el mensaje "Indica el motivo
   para reabrir el ciclo" y sigue cerrado.
2. `@001-US5-E2` **Dado** el contexto común, **Cuando** reabro el ciclo "28-11-2026 →
   27-12-2026" con el motivo "Faltó la cuenta de luz" y registro un gasto de $38.700 con fecha
   15-12-2026, **Entonces** el ciclo muestra gastos por $204.690 y su historial tiene la
   reapertura con fecha 03-01-2027 y el motivo "Faltó la cuenta de luz".
3. `@001-US5-E3` **Dado** que reabrí el ciclo "28-11-2026 → 27-12-2026" con motivo, **Cuando**
   registro en él un gasto con fecha 28-12-2026, **Entonces** se rechaza con el mensaje "La fecha
   está fuera del ciclo (28-11-2026 → 27-12-2026)".
4. `@001-US5-E4` **Dado** que reabrí el ciclo "28-11-2026 → 27-12-2026" y corregí un gasto,
   **Cuando** lo vuelvo a cerrar, **Entonces** queda cerrado con el mismo rango y no acepta
   cambios.
5. `@001-US5-E5` **Dado** el contexto común, que también está cerrado el ciclo "28-10-2026 →
   28-11-2026" y que reabrí el ciclo "28-11-2026 → 27-12-2026" con motivo, **Cuando** intento
   reabrir el ciclo "28-10-2026 → 28-11-2026" con el motivo "Revisar gasto duplicado",
   **Entonces** se rechaza con el mensaje "Ya hay un ciclo reabierto (28-11-2026 → 27-12-2026).
   Ciérralo antes de reabrir otro" y sigue cerrado.
6. `@001-US5-E6` **Dado** el contexto común y que reabrí el ciclo "28-11-2026 → 27-12-2026" con
   motivo, **Cuando** registro un gasto de $15.000 en "Supermercado" con fecha 02-01-2027,
   **Entonces** el gasto queda en el ciclo abierto desde 27-12-2026, no en el reabierto.

---

### User Story 6 - Transferir entre mis cuentas (Priority: P6)

Muevo plata de una cuenta a otra, por ejemplo pago la tarjeta de crédito desde la cuenta vista.
La transferencia cambia los saldos de ambas cuentas, pero no es gasto ni ingreso: lo que compré
con la tarjeta ya contó como gasto al comprarlo.

**Why this priority**: sin transferencias, pagar la tarjeta obliga a anotarla como gasto y lo
comprado cuenta dos veces. Es menos frecuente que registrar gastos.

**Independent Test**: con dos cuentas y un ciclo abierto, transferir entre ellas y ver ambos
saldos actualizados sin que cambien los gastos ni los ingresos del ciclo.

Contexto común de US6: hay un ciclo abierto desde 28-11-2026 con sueldo $1.500.000 en "Cuenta
Vista Demo"; existe "Tarjeta Crédito Demo" con saldo inicial $0; hay un gasto de $45.990 en
"Supermercado" pagado con "Tarjeta Crédito Demo" (saldo -$45.990, "Cuenta Vista Demo" en
$1.500.000); hoy es 05-12-2026.

**Acceptance Scenarios**:

1. `@001-US6-E1` **Dado** el contexto común, **Cuando** transfiero $45.990 de "Cuenta Vista
   Demo" a "Tarjeta Crédito Demo" con fecha 05-12-2026, **Entonces** el saldo de "Cuenta Vista
   Demo" es $1.454.010, el de "Tarjeta Crédito Demo" es $0, y los gastos del ciclo siguen
   sumando $45.990.
2. `@001-US6-E2` **Dado** el contexto común, **Cuando** transfiero $10.000 de "Cuenta Vista
   Demo" a "Cuenta Vista Demo", **Entonces** se rechaza con el mensaje "Elige dos cuentas
   distintas" y no se guarda.
3. `@001-US6-E3` **Dado** el contexto común, **Cuando** transfiero $10.000 con fecha 27-11-2026,
   **Entonces** se rechaza con el mensaje "La fecha es anterior al inicio del ciclo abierto
   (28-11-2026)" y no se guarda.
4. `@001-US6-E4` **Dado** el contexto común y una transferencia de $45.990 de "Cuenta Vista
   Demo" a "Tarjeta Crédito Demo", **Cuando** la borro, **Entonces** el saldo de "Cuenta Vista
   Demo" vuelve a $1.500.000 y el de "Tarjeta Crédito Demo" a -$45.990.
5. `@001-US6-E5` **Dado** el contexto común y una transferencia de $45.990 de "Cuenta Vista Demo"
   a "Tarjeta Crédito Demo", **Cuando** cambio su monto a $30.000, **Entonces** el saldo de
   "Cuenta Vista Demo" es $1.470.000 y el de "Tarjeta Crédito Demo" es -$15.990.

---

### Edge Cases

- **Mes sin el día del abono**: un sueldo del 31 con periodo mensual estima el próximo abono el
  último día del mes siguiente (`@001-US1-E6`).
- **Abono antes de lo estimado**: el ciclo cierra en la fecha real del abono, no en la estimada;
  la estimación nunca cierra un ciclo por sí sola.
- **Pasa la fecha estimada sin abono**: el ciclo sigue abierto y acepta gastos con fecha
  posterior a la estimada.
- **Gastos con fecha igual o posterior al nuevo abono**: pasan al ciclo nuevo al registrar el
  sueldo (`@001-US4-E2`).
- **Sueldo con fecha igual o anterior al inicio del ciclo abierto**: se rechaza (`@001-US4-E3`).
- **Monto con decimales, cero, negativo o texto**: se rechaza con el mismo mensaje
  (`@001-US1-E3`, `@001-US1-E4`).
- **Fecha futura**: se rechaza en sueldos y gastos (`@001-US1-E5`, `@001-US3-E8`).
- **Saldo de cuenta negativo**: se permite; un gasto no se bloquea por falta de saldo.
- **Cambiar el grupo de una categoría**: no altera ciclos cerrados (`@001-US4-E5`).
- **Reabrir con otro ciclo ya reabierto**: se rechaza; solo puede haber un ciclo reabierto a la
  vez (`@001-US5-E5`).
- **Cambiar la fecha del sueldo del primer ciclo**: se permite solo si no deja transacciones
  con fecha anterior al nuevo inicio (`@001-US1-E10`).
- **Deshacer el abono del primer ciclo**: no aplica; no hay ciclo anterior. El sueldo se
  corrige editando monto, cuenta o fecha.
- **Deshacer abono con transacciones en el ciclo abierto**: vuelven al ciclo anterior, que
  queda abierto (`@001-US4-E6`).
- **Sueldo nuevo mientras hay un ciclo reabierto**: cierra el ciclo abierto y abre el siguiente
  como siempre; el reabierto no cambia.
- **Borrar cuenta o categoría con transacciones**: se rechaza indicando cuántas tiene. Una
  transferencia cuenta como transacción de ambas cuentas.
  (`@001-US3-E7`, `@001-US1-E15`).

## Requirements *(mandatory)*

### Functional Requirements

**Cuentas**

- **FR-001**: Usuarios MUST poder crear una cuenta con nombre (único, sin distinguir mayúsculas
  ni espacios al borde) y saldo inicial entero (puede ser 0).
- **FR-002**: El sistema MUST mostrar el saldo de cada cuenta como saldo inicial + sueldos +
  ingresos + transferencias recibidas − gastos − transferencias enviadas.
- **FR-003**: Usuarios MUST poder renombrar una cuenta y borrarla solo si no tiene
  transacciones.

**Categorías y grupos**

- **FR-004**: Cada categoría MUST pertenecer a exactamente un grupo: necesidades, deseos o
  ahorro. Los grupos son fijos en esta spec.
- **FR-005**: Usuarios MUST poder crear, renombrar, cambiar de grupo y borrar categorías. El
  nombre MUST ser único sin distinguir mayúsculas ni espacios al borde.
- **FR-006**: El sistema MUST rechazar el borrado de una categoría con transacciones, indicando
  cuántas tiene.
- **FR-007**: Cambiar el grupo de una categoría MUST NOT alterar el grupo en que cuentan los
  gastos de ciclos cerrados.

**Ciclo**

- **FR-008**: Registrar un sueldo (monto, fecha, cuenta y periodo) MUST abrir un ciclo cuando no
  hay ciclo abierto, y MUST cerrar el ciclo abierto y abrir el siguiente en una sola operación
  cuando sí lo hay: o pasan ambas cosas o ninguna.
- **FR-009**: MUST existir como máximo un ciclo abierto y como máximo un ciclo reabierto a la
  vez. Un ciclo reabierto no cuenta como abierto.
- **FR-010**: El periodo del ciclo MUST ser mensual (por defecto), quincenal (+15 días) o semanal
  (+7 días), y solo MUST usarse para estimar el próximo abono. Mensual estima el mismo día del
  mes siguiente o, si no existe, el último día de ese mes.
- **FR-011**: Un ciclo abierto MUST mostrarse como "inicio → próximo abono estimado (estimado)";
  un ciclo cerrado, como "inicio → fecha del siguiente abono". Nunca como un mes calendario.
- **FR-012**: La fecha de un nuevo sueldo MUST ser posterior al inicio del ciclo abierto.
- **FR-013**: Al cerrar un ciclo, las transacciones con fecha igual o posterior al nuevo abono
  MUST pasar al ciclo nuevo.
- **FR-014**: Un ciclo cerrado MUST NOT aceptar altas, cambios ni bajas de transacciones salvo
  reabierto (FR-015).
- **FR-015**: Usuarios MUST poder reabrir un ciclo cerrado indicando un motivo obligatorio. El
  ciclo pasa a estado reabierto (distinto de abierto) y el ciclo abierto sigue funcionando igual.
  Reabrir MUST rechazarse si ya hay otro ciclo reabierto. El sistema MUST guardar fecha y motivo
  de cada reapertura y permitir cerrarlo de nuevo con el mismo rango.
- **FR-016**: Un ciclo reabierto MUST aceptar solo transacciones con fecha dentro de su rango.
- **FR-025**: En el ciclo abierto, el monto y la cuenta de su sueldo MUST poder editarse. En un
  ciclo reabierto, solo el monto y la cuenta; su fecha MUST NOT cambiar.
- **FR-026**: La fecha del sueldo MUST poder editarse solo en el primer ciclo, mientras esté
  abierto, y solo si no deja transacciones con fecha anterior al nuevo inicio. En cualquier otro
  ciclo MUST rechazarse indicando que se use "deshacer abono".
- **FR-027**: Usuarios MUST poder deshacer el abono que abrió el ciclo abierto, con motivo
  obligatorio, cuando existe un ciclo anterior. Deshacer MUST borrar ese sueldo, devolver todas
  las transacciones del ciclo abierto al ciclo anterior y dejarlo abierto, en una sola operación,
  y registrar fecha y motivo en el historial del ciclo anterior. MUST rechazarse si hay un ciclo
  reabierto.

**Transacciones**

- **FR-017**: Usuarios MUST poder registrar un gasto con monto, fecha, categoría y cuenta
  (obligatorios) y una nota opcional; editarlo y borrarlo mientras su ciclo esté abierto.
- **FR-018**: Todo gasto, ingreso o transferencia MUST quedar en el ciclo que contiene su fecha. Sin ciclo abierto, o con
  fecha anterior al inicio del ciclo abierto, MUST rechazarse.
- **FR-019**: Usuarios MUST poder registrar ingresos distintos del sueldo con monto, fecha y
  cuenta (obligatorios) y una nota opcional, sin categoría; editarlos y borrarlos mientras su
  ciclo esté abierto. Un ingreso MUST sumar al saldo de su cuenta y MUST NOT cambiar el sueldo
  del ciclo ni la base del reparto 50-30-20.
- **FR-020**: Usuarios MUST poder registrar una transferencia con monto, fecha, cuenta de origen
  y cuenta de destino (distintas) y una nota opcional; editarla y borrarla mientras su ciclo esté
  abierto. Una transferencia MUST restar del saldo de origen y sumar al de destino, queda en el
  ciclo de su fecha y MUST NOT contar como gasto, ingreso ni para el presupuesto.

**Validaciones comunes**

- **FR-021**: Todo monto MUST ser un entero mayor que 0 en CLP; decimales, cero, negativos o
  texto MUST rechazarse con "El monto debe ser un número entero mayor que 0".
- **FR-022**: La fecha de un sueldo, gasto, ingreso o transferencia MUST NOT ser posterior a hoy.
- **FR-023**: Toda transacción MUST guardar su moneda (CLP en v1).
- **FR-024**: Los montos MUST mostrarse en CLP, sin decimales y con separador de miles
  (`$1.454.010`); las fechas en `dd-mm-aaaa`.

### Key Entities *(include if feature involves data)*

- **Cuenta**: lugar donde está el dinero (por ejemplo, "Cuenta Vista Demo"). Nombre, saldo
  inicial, moneda. Su saldo se deriva de sus transacciones.
- **Grupo**: necesidades, deseos o ahorro. Fijo. Base del reparto 50-30-20 (spec 002).
- **Categoría**: clasificación de un gasto. Nombre único y un grupo.
- **Ciclo**: periodo entre un abono de sueldo y el siguiente. Fecha de inicio (abono), periodo,
  próximo abono estimado, fecha de cierre (siguiente abono, si está cerrado), estado (abierto,
  cerrado, reabierto) y sueldo.
- **Transacción**: movimiento de dinero en una cuenta. Tipo (sueldo, gasto, ingreso o
  transferencia), monto entero, moneda, fecha, cuenta, ciclo; los gastos además llevan categoría y el grupo en que cuentan: sigue al grupo de la categoría
  mientras su ciclo está abierto y queda fijo al cerrarse (FR-007, `@001-US4-E5`); las transferencias llevan cuenta de origen y de
  destino en vez de una cuenta. Todas aceptan una nota opcional.
- **Reapertura**: registro de que un ciclo cerrado volvió a aceptar cambios. Ciclo, tipo
  (reapertura o abono deshecho), fecha y motivo. Forma el historial del ciclo.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Registrar un gasto (monto, categoría, cuenta, fecha) toma menos de 20 segundos para
  quien ya tiene su ciclo abierto.
- **SC-002**: Abrir el primer ciclo desde la app vacía (crear cuenta y registrar sueldo) toma
  menos de 2 minutos.
- **SC-003**: El 100 % de las transacciones pertenece a exactamente un ciclo, y nunca hay dos
  ciclos abiertos ni dos ciclos con rangos superpuestos.
- **SC-004**: La suma de las transacciones de una cuenta cuadra con su saldo mostrado al peso,
  en el 100 % de los casos de prueba.
- **SC-005**: Ningún ciclo, en ninguna pantalla, se identifica por un mes calendario: el 100 %
  se muestra con su rango de fechas.
- **SC-006**: Los totales de un ciclo cerrado no cambian por ninguna acción, salvo una
  reapertura con motivo registrado.

## Assumptions

- Usuario único, sin auth (principio I). Moneda única CLP.
- Esta spec no calcula el reparto 50-30-20 ni el restante por grupo, ni aparta el ahorro al abrir
  el ciclo: eso es la spec 002. Acá solo se registra el sueldo y a qué grupo pertenece cada
  categoría.
- Totales por grupo y % ejecutado son de la spec 003; esta spec muestra solo la lista de
  transacciones del ciclo, sus totales de sueldo y gastos, y el saldo por cuenta.
- Gastos recurrentes e importación CSV son de la spec 004.
- No vienen categorías ni cuentas por defecto: el usuario las crea.
- Quincenal = 15 días y semanal = 7 días a partir del abono; solo estiman el próximo abono.
- El saldo de una cuenta puede quedar negativo (por ejemplo, una tarjeta de crédito); no hay aviso
  en esta spec.
- Hoy es un dato que se entrega al sistema, para que los escenarios sean reproducibles.
- El sueldo y los ingresos no llevan categoría ni grupo.
