# Quickstart: validar la 001 (Transacciones y ciclo de sueldo)

Guía para probar que la 001 funciona. No es implementación: comandos, qué se espera y dónde está
el detalle. Contrato: [contracts/openapi.yaml](contracts/openapi.yaml). Modelo:
[data-model.md](data-model.md). Escenarios: [spec.md](spec.md).

## Prerrequisitos

- Node 24 LTS y pnpm 11 (`node --version`, `pnpm --version`).
- Docker, solo para los modos de ejecución; los tests no lo necesitan.
- `cp .env.example .env` (valores locales; sin secretos reales).

Variables de `.env.example`:

| Variable | Ejemplo local | Uso |
| --- | --- | --- |
| `MONGODB_URI` | `mongodb://localhost:27017/finanzas?replicaSet=rs0` | Mongo como replica set |
| `REDIS_URL` | `redis://localhost:6379` | Reservado para 003 y 004; la 001 no lo usa |
| `APP_TIMEZONE` | `America/Santiago` | Calcula "hoy" |
| `API_PORT` | `3000` | |
| `VITE_API_URL` | `http://localhost:3000/api` | |

## 1. Tests (sin Docker)

```bash
pnpm install
pnpm test                      # Jest (api) + Vitest (web, shared) + Cucumber, todo
pnpm --filter api test:acceptance -- --tags @001-US1   # escenarios de un slice
pnpm --filter api test:acceptance -- --tags @001-US4-E2  # un escenario
pnpm --filter api test:contract
pnpm test:coverage             # cobertura; gate ≥ 90 % en dominio
pnpm lint && pnpm typecheck
```

Esperado al cerrar la 001: los 53 escenarios `@001-*` en verde, contrato en verde, cobertura de
`apps/api/src/domain` y `packages/shared/src/{money,dates}` ≥ 90 %, lint y typecheck sin
errores.

## 2. Día a día: infra en Docker + `pnpm dev`

```bash
docker compose up -d mongo redis   # Mongo arranca como replica set rs0
pnpm dev                           # api en :3000 con hot reload, web en :5173
```

- OpenAPI generado por Nest: `http://localhost:3000/api/docs-json`.
- Regenerar tipos de la web tras cambiar la API: `pnpm contract:types`.

## 3. Todo en Docker (como en producción)

```bash
docker compose --profile app up --build
```

api y web se construyen como en producción. La web queda en `http://localhost:8080`.

## 4. Prueba a mano por slice (Independent Test de cada historia)

Datos ficticios. "Hoy" es la fecha real del equipo, así que las fechas absolutas de los
escenarios no aplican: usar fechas relativas a hoy.

| Slice | Pasos | Resultado esperado |
| --- | --- | --- |
| US1 | Crear "Cuenta Vista Demo" con saldo $0 → registrar sueldo $1.500.000 con fecha de hoy, mensual | Ciclo "hoy → hoy+1 mes (estimado)", saldo $1.500.000. Probar "1500000,50": el input lo rechaza |
| US2 | Crear "Supermercado" (Necesidades), "Delivery" (Necesidades) → mover "Delivery" a Deseos | Cada una listada bajo su grupo; "supermercado " duplicado se rechaza |
| US3 | Registrar gasto $45.990 en Supermercado → editar a $52.300 → registrar ingreso $35.000 "Reembolso Demo" | Saldo $1.482.700; sueldo del ciclo sigue en $1.500.000 |
| US4 | Registrar otro sueldo con fecha posterior al inicio | Ciclo anterior cerrado con rango real; uno nuevo abierto; editar un gasto viejo responde "El ciclo está cerrado. Reábrelo indicando un motivo" |
| US5 | Reabrir el cerrado con motivo → agregar un gasto dentro de su rango → cerrarlo | Totales del cerrado cambian; historial con la reapertura |
| US6 | Crear "Tarjeta Crédito Demo" → gasto con tarjeta → transferir desde la cuenta vista | Tarjeta vuelve a $0; gastos del ciclo no cambian |

Para correr los escenarios con un "hoy" fijo, usar los tests de aceptación (sección 1): ahí el
reloj está fijado escenario por escenario.

## 5. Chequeos de la constitución

```bash
npx @google/design.md lint DESIGN.md      # 0 errores, 0 avisos
grep -rn "#[0-9a-fA-F]\{3,6\}" apps/web/src --include=*.tsx   # vacío: sin colores a mano
```

- Todo ciclo se ve como rango de fechas, nunca como "noviembre".
- Montos sin decimales, con punto de miles y `-$` en negativos.

## 6. Criterios de éxito medidos a mano

Se cronometran con `pnpm dev` y datos ficticios, en la Parada 2 del slice que los habilita
(T068 y T114). Se anota el tiempo real; si pasa la meta, se avisa antes de cerrar el slice.

| Criterio | Cómo medir | Meta | Tiempo medido |
| --- | --- | --- | --- |
| SC-002 | Desde la app vacía: crear cuenta y registrar sueldo hasta ver el ciclo abierto | < 2 min | _pendiente (US1)_ |
| SC-001 | Con ciclo abierto: registrar un gasto (monto, categoría, cuenta, fecha) hasta verlo en la lista | < 20 s | _pendiente (US3)_ |
