# 02-bases

Bases de Node con TypeScript: patrones de funciones, adaptadores y testing.

## Stack

- TypeScript 5.8.2
- Axios 1.8.2
- Jest 29.7.0

## Arquitectura

- Las dependencias externas se envuelven en `plugins/` e inyectan por factory.

### Estructura

| Ruta | Contenido |
|---|---|
| `src/js-foundation/` | Ejercicios numerados |
| `src/plugins/` | Adaptadores de librerías (id, edad, http, logger) |
| `src/app.ts` | Punto de entrada |

## Puesta en marcha

```bash
pnpm install
pnpm run dev
```

## Scripts

| Comando | Ejecuta |
|---|---|
| `pnpm test` | `jest` |
| `pnpm run test:watch` | `jest --watchAll` |
| `pnpm run test:coverage` | `jest --coverage` |
| `pnpm run dev` | `nodemon` |
| `pnpm run build` | `npm run test && rimraf ./dist && tsc` |
| `pnpm start` | `node dist/app.js` |

## Notas

- `logger.plugin` escribe `combined.log` y `error.log`.
