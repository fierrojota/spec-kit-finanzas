# Quickstart: validar la 004 (Recurrentes e importación CSV)

Guía para probar que la 004 funciona. No es implementación: trae comandos, qué se espera y dónde
está el detalle. Contrato: [contracts/openapi.yaml](contracts/openapi.yaml), que se combina con
los de la [001](../001-transacciones/contracts/openapi.yaml), la
[002](../002-presupuesto/contracts/openapi.yaml) y la [003](../003-dashboard/contracts/openapi.yaml).
Modelo: [data-model.md](data-model.md). Escenarios: [spec.md](spec.md).

## Prerrequisitos

- La 001, la 002 y la 003 cerradas, con sus escenarios en verde. La 004 se construye encima.
- Lo mismo que la [quickstart de la 001](../001-transacciones/quickstart.md): Node 24, pnpm 11 y
  `.env` desde `.env.example`.
- La 004 usa `REDIS_URL` para la cola del registro diario. Sin él, la API corre sin cola: el
  registro corre solo al arrancar y al crear un recurrente que empieza hoy (research R3).

## 1. Tests (sin Docker)

```bash
pnpm test                                                # suite completa: 001 + 002 + 003 + 004
pnpm --filter api test:acceptance -- --tags @004-US1     # escenarios de un slice
pnpm --filter api test:acceptance -- --tags @004-US1-E5  # un escenario
pnpm --filter api test:contract                          # contrato combinado 001 + 002 + 003 + 004
pnpm --filter api test -- recurring-idempotency          # SC-002: registro repetido y en paralelo
pnpm --filter api test -- import-performance             # SC-005: vista previa de 500 filas en < 2 s
pnpm --filter api test -- recurring-integrity            # FR-011: borrar categoría o cuenta con recurrentes
pnpm --filter api test -- import-confirm                 # FR-018: todas o ninguna
pnpm --filter api test -- dashboard-cache                # con las filas nuevas de la 004
pnpm test:coverage                                       # gate ≥ 90 % en domain/ y shared/src/money
pnpm lint && pnpm typecheck
```

Qué se espera:

- Los 27 escenarios `@004-*` en verde, y los `@001-*`, `@002-*` y `@003-*` también.
- En `recurring-idempotency`, como máximo una transacción por recurrente y fecha.
- El tiempo de `import-performance` se anota en la Parada 2 de US3.

## 2. Registro diario con Redis (a mano, Docker)

```bash
docker compose up -d mongo redis
pnpm dev
```

1. En la pantalla Recurrentes, crear un gasto recurrente mensual que empiece hoy: el gasto
   aparece al instante en Transacciones y el saldo de la cuenta baja (Clarificación Q1).
2. Crear otro que empiece mañana: queda activo con próxima fecha mañana.
3. Ver el job programado:
   `docker compose exec redis redis-cli KEYS 'bull:recurrings:*'` → aparece el scheduler
   `daily-recurrings`.
4. Reiniciar la API (`pnpm dev` de nuevo): el registro corre al arrancar y no duplica el gasto
   de hoy.
5. Detener Redis (`docker compose stop redis`) y reiniciar la API: arranca con un `warn` y sin
   error; el registro sigue corriendo al arrancar.

## 3. Importar un CSV (a mano)

Archivo de prueba con datos ficticios (principio IV), `movimientos-demo.csv`:

```text
fecha;detalle;monto
02-12-2026;Supermercado Demo;-45.990
03-12-2026;Reembolso Demo;12.000
04-12-2026;Feria Demo;-8.500
04-12-2026;Feria Demo;-8.500
03-12-2026;Kiosco Demo;-1.234,50
```

1. En Transacciones, abrir "Importar CSV", elegir la cuenta y el archivo.
2. Se espera: tres filas listas y seleccionadas, la cuarta como "Posible duplicado" sin
   seleccionar y la quinta con "El monto debe ser un número entero mayor que 0".
3. Confirmar sin categorías: "Asigna una categoría a cada gasto", y no se registra nada.
4. Asignar categorías y confirmar: los movimientos aparecen en el ciclo, el saldo cambia y el
   dashboard muestra el gasto nuevo (la cache se invalidó).
5. Volver a importar el mismo archivo: todas las filas válidas aparecen como "Posible duplicado".

## 4. Chequeos de la constitución

```bash
grep -rln "from 'bullmq'" apps/api/src        # solo apps/api/src/recurrings/
grep -rln "from 'ioredis'" apps/api/src       # solo dashboard/summary-cache.ts y recurrings/
grep -rn "recurringId: 1, date: 1" apps/api/src/db/schemas   # índice único (regla, fecha)
```

- Ninguna dependencia de IA (principio II); `bullmq` es la única dependencia nueva (research
  R16).
- Las fechas de prueba y los nombres son ficticios ("Demo").

## 5. Criterios de éxito

| Criterio | Cómo se mide | Dónde |
| --- | --- | --- |
| SC-001: crear un recurrente en < 1 min | a mano, con la pantalla Recurrentes | Parada 2 de US1 |
| SC-002: 0 duplicados por recurrente y fecha | `recurring-idempotency.spec.ts` y `@004-US1-E3`, `E4` | Parada 2 de US1 |
| SC-003: ninguna fecha vencida se pierde sin aviso | `@004-US1-E5`, `E7` | Parada 2 de US1 |
| SC-004: importar 50 movimientos en < 5 min | a mano, con un archivo de 50 filas ficticias | Parada 2 de US3 |
| SC-005: vista previa de 500 filas en < 2 s | `import-performance.spec.ts` (mide la respuesta de la API) | Parada 2 de US3 |
| SC-006: 100 % de filas con error con su motivo | `@004-US3-E2`, `E3` y tests de `parseImportCsv` | Parada 2 de US3 |
