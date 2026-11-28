# Quickstart: validar la 003 (Dashboard del ciclo)

Guía para probar que la 003 funciona. No es implementación: trae comandos, qué se espera y dónde
está el detalle. Contrato: [contracts/openapi.yaml](contracts/openapi.yaml), que se combina con
el de la [001](../001-transacciones/contracts/openapi.yaml) y el de la
[002](../002-presupuesto/contracts/openapi.yaml). Modelo: [data-model.md](data-model.md).
Escenarios: [spec.md](spec.md).

## Prerrequisitos

- La 001 y la 002 cerradas, con sus escenarios en verde. La 003 se construye encima.
- Lo mismo que la [quickstart de la 001](../001-transacciones/quickstart.md): Node 24, pnpm 11 y
  `.env` desde `.env.example`.
- La 003 empieza a usar `REDIS_URL`, que ya estaba en `.env.example`. Sin él, la API corre sin
  cache (research R7).

## 1. Tests (sin Docker)

```bash
pnpm test                                                # suite completa: 001 + 002 + 003
pnpm --filter api test:acceptance -- --tags @003-US1     # escenarios de un slice
pnpm --filter api test:acceptance -- --tags @003-US4-E3  # un escenario
pnpm --filter api test:contract                          # contrato combinado 001 + 002 + 003
pnpm --filter api test -- dashboard-cache                # invalidación de la cache, una fila por operación
pnpm --filter api test -- dashboard-performance          # SC-005: 300 gastos en < 1 s
pnpm test:coverage                                       # gate ≥ 90 % en domain/dashboard.ts y shared/src/dashboard
pnpm lint && pnpm typecheck
```

Los escenarios corren con la cache en memoria (`MemorySummaryCache`): una invalidación olvidada
hace fallar el escenario.

Esperado al cerrar la 003:

- los 21 escenarios `@003-*`, los 23 `@002-*` y los 53 `@001-*` en verde;
- contrato en verde;
- cobertura ≥ 90 % en el dominio;
- lint y typecheck sin errores.

## 2. Cache en Redis

```bash
docker compose up -d mongo redis
pnpm dev
```

| Paso | Esperado |
| --- | --- |
| Abrir el dashboard con un ciclo abierto | `docker compose exec redis redis-cli KEYS 'summary:*'` muestra una clave `summary:<id del ciclo>` |
| Registrar un gasto | La clave del ciclo desaparece. Al volver a abrir el dashboard, se ve el gasto y la clave vuelve |
| `docker compose stop redis` y abrir el dashboard | Se ve igual, con los datos al día. La API registra un `warn` y no responde error |
| `docker compose start redis` | La cache vuelve a llenarse sin reiniciar la API |

## 3. Prueba a mano por slice (Independent Test de cada historia)

Con `pnpm dev`, datos ficticios y fechas relativas a hoy (el reloj es el real). La app abre en
el dashboard: `http://localhost:5173/` (FR-015).

| Slice | Pasos | Resultado esperado |
| --- | --- | --- |
| US1 | Sin ciclo, abrir la app. Registrar sueldo $1.500.000 en "Cuenta Vista Demo". Registrar gastos de $150.000 en "Supermercado", $90.000 en "Delivery" y $300.000 en "Fondo de emergencia", más un ingreso de $35.000 "Reembolso Demo". Después, un gasto de $400.000 en "Delivery" | Sin ciclo: "Abre el ciclo registrando tu sueldo". Con datos: "Gastado $240.000 (16 % del sueldo)", "Ahorrado $300.000 (20 % del sueldo)", "Otros ingresos $35.000", necesidades 20 %, deseos 20 %, ahorro 100 %. Con el último gasto, deseos 108 % en ámbar con "Te pasaste del tope de Deseos por $40.000". Ahorro nunca en ámbar |
| US2 | Gastos en "Supermercado" y "Transporte". Mover "Delivery" a necesidades | Las categorías de cada grupo van de mayor a menor gastado, con su %. "Streaming" no aparece sin gastos. "Delivery" pasa al detalle de necesidades |
| US3 | Con un ciclo cerrado: elegirlo en el selector. Reabrirlo y registrar un gasto en él | La lista muestra primero el abierto, elegido, y después los cerrados del más reciente al más antiguo. El cerrado muestra sus números. Tras la corrección, su dashboard la refleja |
| US4 | Abrir el dashboard del ciclo abierto y después el de un cerrado | "Día X de Y" y "Faltan N días para el próximo abono (estimado)" solo en el abierto. Los casos de abono atrasado se prueban con los escenarios (`@003-US4-E2`, `E3`), que fijan "hoy" |

## 4. Chequeos de la constitución

```bash
npx @google/design.md lint DESIGN.md                           # 0 errores, 0 avisos
grep -rn "#[0-9a-fA-F]\{3,6\}" apps/web/src --include=*.tsx    # vacío: sin colores a mano
grep -rln "from 'ioredis'" apps/api/src                        # solo apps/api/src/dashboard/summary-cache.ts
grep -rniE "enero|febrero|marzo|abril|mayo|junio|julio|agosto|septiembre|octubre|noviembre|diciembre" apps/web/src/features/dashboard  # vacío: ciclos por rango, no por mes
```

- El dashboard muestra el ciclo con su rango de fechas, nunca como "diciembre".
- Pasarse de un tope es un aviso en ámbar, no en rojo (`error`). El % de una categoría nunca
  avisa solo.
- La señal de necesidades sobre 50 % se ve en el dashboard igual que en Presupuesto.
- No se muestra el "% del ciclo consumido" ni el "Disponible Real" (research R9).

## 5. Criterios de éxito medidos

| Criterio | Cómo medir | Meta | Medido |
| --- | --- | --- | --- |
| SC-004 | Con `pnpm dev`, un ciclo abierto y gastos: desde abrir la app hasta leer el % de Deseos, cronometrado a mano en la Parada 2 de US1 | < 5 s | _pendiente (US1)_ |
| SC-005 | `dashboard-performance.spec.ts`, sin cache, en la Parada 2 de US2. Mide la respuesta de la API, el peor caso; lo que tarda la pantalla lo cubre SC-004 | < 1 s | _pendiente (US2)_ |

Si alguno no cumple la meta, se avisa antes de cerrar el slice.
