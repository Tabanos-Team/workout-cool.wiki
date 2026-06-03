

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

## 6. Roles, Actividades y Responsabilidades

La ejecución de las pruebas unitarias será responsabilidad del equipo de desarrollo durante la etapa de construcción del software. Cada integrante deberá participar en la implementación, revisión y mantenimiento de las pruebas asociadas a los módulos asignados.

### Roles y Responsabilidades

| Rol | Integrante| Actividades | Responsabilidades |
|------|-----------|------------|------------------|
| Líder de Pruebas |Condo Zamata Richard Alberto| Planificar y coordinar las actividades de pruebas unitarias. | Supervisar el cumplimiento del plan, realizar seguimiento de métricas de cobertura y validar los entregables del sprint. |
| Desarrolladores |Equipo Tábano|Implementar y ejecutar pruebas unitarias sobre los módulos asignados. | Garantizar que el código desarrollado cuente con pruebas unitarias y corregir defectos detectados durante la ejecución. |
| Revisor de Código |Chilo Huillca Oscar Raul| Revisar la calidad de las pruebas implementadas mediante Pull Requests. | Verificar que las pruebas cubran los escenarios definidos y cumplan los estándares establecidos. |
| Responsable de CI/CD |Zapana Romero Pedro Luis Christian| Configurar y mantener la automatización de pruebas. | Gestionar GitHub Actions, verificar la ejecución automática de pruebas y generar reportes de cobertura. |
| Equipo de Proyecto |Equipo Tábano| Participar en la validación de resultados y seguimiento de incidencias. | Registrar defectos en GitHub Issues y mantener actualizada la documentación del proyecto. |

### Distribución de Actividades

| Actividad | Responsable |
|------------|------------|
| Elaboración del Plan de Pruebas Unitarias | Líder de Pruebas |
| Configuración de Vitest y Coverage | Responsable de CI/CD |
| Implementación de casos de prueba | Desarrolladores |
| Configuración de mocks y fixtures | Desarrolladores |
| Ejecución de pruebas locales | Desarrolladores |
| Integración con GitHub Actions | Responsable de CI/CD |
| Revisión de Pull Requests | Revisor de Código |
| Seguimiento de defectos | Equipo de Proyecto |
| Elaboración del Informe de Pruebas Unitarias | Líder de Pruebas |
| Actualización de GitHub Wiki | Equipo de Proyecto |

## 7. Cronograma

El presente plan será ejecutado durante el Sprint 2 del proyecto, comprendido entre el 01 de junio de 2026 y el 10 de junio de 2026.

| Actividad | Fecha Inicio | Fecha Fin |
|------------|------------|------------|
| Revisión de la arquitectura y análisis de módulos candidatos a pruebas | 01/06/2026 | 01/06/2026 |
| Configuración del entorno de pruebas (Vitest, Coverage y Mocks) | 01/06/2026 | 02/06/2026 |
| Elaboración y actualización del Plan de Pruebas Unitarias | 01/06/2026 | 03/06/2026 |
| Diseño de casos de prueba unitarios | 02/06/2026 | 04/06/2026 |
| Implementación de pruebas para funciones utilitarias y validaciones | 03/06/2026 | 05/06/2026 |
| Implementación de pruebas para Server Actions y lógica de negocio | 04/06/2026 | 07/06/2026 |
| Configuración de integración continua mediante GitHub Actions | 05/06/2026 | 07/06/2026 |
| Ejecución y análisis de cobertura de código | 06/06/2026 | 08/06/2026 |
| Corrección de defectos encontrados durante las pruebas | 07/06/2026 | 09/06/2026 |
| Elaboración del Informe de Pruebas Unitarias | 08/06/2026 | 09/06/2026 |
| Elaboración del Informe de Casos de Pruebas Funcionales | 06/06/2026 | 09/06/2026 |
| Elaboración del Plan de Pruebas de Integración | 08/06/2026 | 09/06/2026 |
| Revisión final de entregables y cierre del Sprint | 10/06/2026 | 10/06/2026 |

## 8. Registro de Riesgos

La siguiente tabla identifica los principales riesgos asociados a la implementación de las pruebas unitarias, la integración continua (CI/CD) y las actividades de calidad definidas para el proyecto **Workout Cool** durante el Hito 2.

La probabilidad y el impacto se valoran en una escala de 1 a 5, donde 5 representa el nivel más alto. La severidad se obtiene multiplicando la probabilidad por el impacto.

| N° | Riesgo | Probabilidad (1-5) | Impacto (1-5) | Severidad | Plan de Mitigación |
|----|---------|--------------------|---------------|------------|-------------------|
| 1 | Ausencia inicial de infraestructura de pruebas (Vitest, mocks y coverage) | 5 | 5 | 25 | Instalar y configurar Vitest, cobertura V8 y entorno de pruebas durante los primeros días del sprint. |
| 2 | No alcanzar la cobertura mínima requerida del 85% | 4 | 5 | 20 | Priorizar módulos críticos, monitorear cobertura continuamente y revisar métricas en cada iteración. |
| 3 | Dificultad para realizar pruebas unitarias sobre Server Actions dependientes de Prisma y Better Auth | 4 | 4 | 16 | Implementar mocks de Prisma, autenticación y servicios externos para aislar la lógica de negocio. |
| 4 | Cambios en el repositorio original que generen conflictos con el fork académico | 3 | 4 | 12 | Sincronizar periódicamente el fork y validar los cambios antes de integrarlos. |
| 5 | Configuración incorrecta de GitHub Actions que impida la ejecución automática de pruebas | 3 | 5 | 15 | Validar los workflows localmente y realizar pruebas de ejecución antes de habilitar las reglas de protección. |
| 6 | Fallos de compilación debido a incompatibilidades entre dependencias del proyecto y herramientas de testing | 3 | 4 | 12 | Mantener versiones estables y documentar las dependencias utilizadas para pruebas. |
| 7 | Dependencia de servicios externos (Stripe, RevenueCat, SMTP) durante las pruebas | 4 | 4 | 16 | Utilizar mocks y simulaciones para evitar conexiones reales a servicios externos. |
| 8 | Retraso en la implementación de casos de prueba por complejidad del código heredado | 4 | 4 | 16 | Priorizar módulos críticos y dividir las tareas de pruebas entre los integrantes del equipo. |
| 9 | Defectos detectados sin tiempo suficiente para corrección antes del cierre del sprint | 3 | 5 | 15 | Registrar incidencias en GitHub Issues y priorizar la corrección según severidad. |
| 10 | Cobertura alta pero con pruebas de baja calidad o poco representativas | 3 | 4 | 12 | Revisar los casos de prueba mediante peer review y validar escenarios positivos y negativos. |
| 11 | Configuración incorrecta de variables de entorno durante las pruebas | 3 | 4 | 12 | Mantener archivos de configuración específicos para testing y documentar las variables requeridas. |
| 12 | Errores en la configuración de mocks que produzcan falsos positivos | 3 | 4 | 12 | Revisar los mocks utilizados y contrastar resultados con el comportamiento real del sistema. |
| 13 | Falta de trazabilidad entre Issues, Pull Requests y actividades del sprint | 2 | 3 | 6 | Utilizar GitHub Projects, etiquetas, milestones y vinculación obligatoria entre PR e Issues. |
| 14 | Retraso de algún integrante en las actividades asignadas | 3 | 4 | 12 | Realizar seguimiento periódico mediante GitHub Projects y redistribuir tareas cuando sea necesario. |
| 15 | Pérdida de evidencia de ejecución de pruebas o reportes de cobertura | 2 | 4 | 8 | Publicar automáticamente los reportes en GitHub Actions y almacenar los artefactos generados. |

