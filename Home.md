
<div align="center">

# Equipo Tábano

<img width="225" height="225" alt="image" src="https://github.com/user-attachments/assets/6824f0d3-7657-410f-a611-07823765f76a" />

</div>


# Plan de Pruebas Unitarias

## Objetivo

Implementar una estrategia de pruebas unitarias para Workout Cool que valide la lógica crítica del producto, reduzca regresiones en flujos principales y permita medir cobertura de forma continua en CI.

El proyecto actualmente no tiene framework de pruebas configurado. Este plan propone introducir una base moderna para Next.js, React 19, TypeScript, Server Actions, React Query, Zustand, Zod, Prisma y componentes UI.

## 1. Alcance (Scope)
Las pruebas unitarias cubrirán:

- Funciones puras en `shared/lib`, `features/*/lib` y helpers.
- Server Actions con dependencias mockeadas.
- Manejo de errores, permisos, loading states y estados vacíos.

Fuera de alcance inicial:

- Interfaces de UI
- Pruebas visuales/regresión por screenshot.
- Pruebas reales contra Stripe, RevenueCat, OpenPanel, SMTP o APIs externas.
- Pruebas de carga/performance.



## 2. Entorno y Herramientas


### Framework principal

**Vitest**

- Compatible con TypeScript y Vite-style tooling.
- API similar a Jest.
- Buen soporte para mocks, spies y coverage.
- Rápido para ejecución local y CI.

### Coverage

**@vitest/coverage-v8**

- Reportes en consola, HTML y CI.
- Permite umbrales por líneas, ramas, funciones y statements.


## 3. Casos de Prueba (Diseño de Casos)
Las prubas unitarias se enfocaran en los modulos de  entidades (Domain entities)  y features ( Business units)


### entidades
- excercise
- users
### features


Archivos principales:

- `src/shared/lib/premium/*.ts`
- `src/shared/lib/premium/providers/*.ts`
- `src/shared/lib/revenuecat/*.ts`
- `src/features/premium/ui/*.tsx`
- `app/api/webhooks/stripe/route.ts`
- `app/api/webhooks/revenuecat/route.ts`



Las Server Actions deben probarse aislando sus dependencias:

- Prisma mockeado.
- Sesión/usuario mockeado.
- Safe action client mockeado cuando aplique.
- Servicios externos mockeados.

Casos mínimos:

- Usuario autorizado.
- Usuario no autenticado.
- Usuario sin permisos.
- Input inválido.
- Operación exitosa.
- Error de base de datos.
- Error controlado devuelto al cliente.

Acciones críticas:

- `src/features/auth/signup/model/signup.action.ts`
- `src/features/programs/actions/*.ts`
- `src/features/workout-builder/actions/*.ts`
- `src/features/workout-session/actions/*.ts`
- `src/features/admin/programs/actions/*.ts`
- `src/entities/user/model/get-users.actions.ts`
- `src/features/update-password/model/update-password.action.ts`


Helpers y lógica pura



Archivos principales:

- `src/shared/lib/date.ts`
- `src/shared/lib/format.ts`
- `src/shared/lib/slug.ts`
- `src/shared/lib/weight-conversion.ts`
- `src/shared/lib/guards.ts`
- `src/shared/lib/access-control.ts`
- `src/shared/lib/i18n-mapper.ts`
- `src/shared/lib/locale-slug.ts`
- `src/shared/lib/premium/premium.service.ts`
- `src/features/programs/lib/*.ts`
- `src/features/leaderboard/lib/utils.ts`
- `src/features/release-notes/lib/date-utils.ts`
- `src/features/update-password/lib/validate-password.ts`

Casos a probar:

- Entradas normales.
- Entradas límite.
- Entradas nulas o vacías cuando el tipo lo permita.
- Errores esperados.
- Formatos por locale cuando aplique.

### Convenciones de archivos

Colocar las pruebas junto al archivo probado:

```text
src/features/auth/signin/schema/signin.schema.ts
src/features/auth/signin/schema/signin.schema.test.ts
```

Para componentes:

```text
src/features/admin/users/list/ui/users-table.tsx
src/features/admin/users/list/ui/users-table.test.tsx
```

Para helpers de testing:

```text
src/test/setup.ts
src/test/render.tsx
src/test/mocks/
src/test/fixtures/
```


## 4. Criterios de Aceptación y Éxito Cobertura de código (Code Coverage): 


## Estrategia de cobertura

### Umbral inicial

Para iniciar sin bloquear el desarrollo por deuda existente:

- Líneas: 70%
- Statements: 70%
- Funciones: 70%
- Branches: 60%

### Meta a mediano plazo

Después de cubrir los módulos críticos:

- Líneas: 80%
- Statements: 80%
- Funciones: 80%
- Branches: 70%



## 5. Automatización y Reportes Integración Continua (CI):
### Integración con CI

En GitHub Actions o pipeline equivalente:

```bash
pnpm lint
pnpm test:run
pnpm test:coverage
pnpm build
```



- Bloquear PR si falla `lint`, `test:run` o `build`.
- Reportar coverage sin bloquear durante la primera fase.
- Activar bloqueo por coverage cuando los módulos Prioridad 1 estén cubiertos.
- Ejecutar tests en cada PR.
- Publicar reporte de coverage.
- Exigir tests nuevos para cambios en módulos críticos.
- Revisar umbrales cada sprint hasta llegar a la meta.

