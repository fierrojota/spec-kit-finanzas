# Quickstart: validar la 002 (Presupuesto 50-30-20 del ciclo)

Guía para probar que la 002 funciona. No es implementación: comandos, qué se espera y dónde está
el detalle. Contrato: [contracts/openapi.yaml](contracts/openapi.yaml) (se combina con el de la
[001](../001-transacciones/contracts/openapi.yaml), research R9). Modelo:
[data-model.md](data-model.md). Escenarios: [spec.md](spec.md).

## Prerrequisitos

- La 001 cerrada: sus 53 escenarios en verde. La 002 se construye encima.
- Lo mismo que la [quickstart de la 001](../001-transacciones/quickstart.md): Node 24, pnpm 11,
  `.env` desde `.env.example`. La 002 no agrega variables.

## 1. Tests (sin Docker)

```bash
pnpm test                                               # suite completa: 001 + 002
pnpm --filter api test:acceptance -- --tags @002-US1    # escenarios de un slice
pnpm --filter api test:acceptance -- --tags @002-US3-E7 # un escenario
pnpm --filter api test:contract                         # contrato combinado 001 + 002
pnpm test:coverage                                      # gate ≥ 90 % en domain/budget.ts y shared/src/budget
pnpm lint && pnpm typecheck
```

Esperado al cerrar la 002: los 23 escenarios `@002-*` y los 53 `@001-*` en verde, contrato en
verde, cobertura ≥ 90 % en el dominio, lint y typecheck sin errores.

## 2. Migración de ciclos existentes

Con datos creados antes de la 002 (por ejemplo, la base local usada al probar la 001):

```bash
docker compose up -d mongo redis
pnpm dev        # la API corre las migraciones al arrancar (research R5)
```

Esperado: todo ciclo que no tenía `allocation` queda con 50/30/20, y el presupuesto de esos ciclos
se ve sin errores. Arrancar dos veces no cambia nada: la migración es idempotente. Lo cubre el
test de integración de la migración.

## 3. Prueba a mano por slice (Independent Test de cada historia)

Con `pnpm dev`, datos ficticios y fechas relativas a hoy (el reloj es el real). Pantalla
Presupuesto: `http://localhost:5173/#/presupuesto`.

| Slice | Pasos | Resultado esperado |
| --- | --- | --- |
| US1 | Registrar sueldo $1.500.000 en "Cuenta Vista Demo" → abrir Presupuesto. Sin ciclo abierto, abrir Presupuesto antes | Rango "hoy → hoy+1 mes (estimado)"; primero "Ahorro apartado $300.000", luego "Disponible para gastar $1.200.000"; topes $750.000 / $450.000 / $300.000. Sin ciclo: "Abre el ciclo registrando tu sueldo" |
| US2 | Gasto $45.990 en "Supermercado" → ingreso $35.000 "Reembolso Demo" → mover "Delivery" de grupo con un gasto suyo | Necesidades: gastado $45.990, restante $704.010; el ingreso no cambia nada; el gastado de "Delivery" cambia de grupo |
| US3 | Gasto $430.000 en "Delivery" → otro de $35.000 → editarlo a $15.000. Gasto $320.000 en "Fondo de emergencia" | Al guardar el de $35.000: "Te pasaste del tope de Deseos por $15.000" en el formulario y en Presupuesto; al editar, desaparece. Ahorro: "Ahorraste $20.000 más de lo planeado", en verde, no en ámbar |
| US4 | Cambiar porcentajes a 60/20/20 → probar 50/30/15 y "50,5" → ver un ciclo cerrado | Topes $900.000 / $300.000 / $300.000; "Los porcentajes deben sumar 100 % (suman 95 %)"; "Cada porcentaje debe ser un número entero entre 0 y 100"; el cerrado conserva sus topes |

Para correr los escenarios con un "hoy" fijo, usar los tests de aceptación (sección 1).

## 4. Chequeos de la constitución

```bash
npx @google/design.md lint DESIGN.md                                          # 0 errores, 0 avisos
grep -rn "#[0-9a-fA-F]\{3,6\}" apps/web/src --include=*.tsx                   # vacío: sin colores a mano
grep -n "Over Budget" DESIGN.md                                               # en la línea de advertencia (ámbar), no en la roja (research R12)
```

- El presupuesto muestra el ciclo con su rango de fechas, nunca como "diciembre".
- Pasarse de un tope nunca impide guardar el gasto; el aviso es ámbar, no rojo (`error`).
- La señal de necesidades sobre 50 % se ve aunque el tope de necesidades sea mayor.

## 5. Criterio de éxito medido a mano

Se cronometra con `pnpm dev` y datos ficticios, en la Parada 2 de US2. Se anota el tiempo real;
si pasa la meta, se avisa antes de cerrar el slice.

| Criterio | Cómo medir | Meta | Tiempo medido |
| --- | --- | --- | --- |
| SC-004 | Con ciclo abierto y gastos: desde abrir la app hasta leer el restante de Deseos | < 5 s | _pendiente (US2)_ |
