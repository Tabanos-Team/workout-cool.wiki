# Plan de Pruebas de Integración - Hito 2
## Proyecto: Workout Cool - Plataforma de Coaching Fitness

### Control de Versiones
| Versión | Autor | Descripción | Fecha |
| :---: | :--- | :--- | :---: |
| 1.0 | Oscar Chilo | Versión inicial del plan de pruebas de integración. | 10/06/2026 |
| 1.1 | Richard Condo | Incorporación de flujos de integración para autenticación y base de datos. | 10/06/2026 |
| 2.0 | Tabanos-Team | Reestructuración conforme a la plantilla oficial y consistencia con 6 integrantes. | 10/06/2026 |
| 2.1 | Oscar Chilo | Refinamiento de coherencia final y referencias cruzadas con el Informe de Pruebas. | 10/06/2026 |


---

## 1. Introducción
El presente documento define el plan de pruebas de integración para la plataforma **Workout Cool**, estableciendo la estrategia y actividades necesarias para validar el flujo de datos y las interfaces lógicas entre los módulos internos del sistema (servidor, base de datos y Service Worker) y las APIs externas (Stripe pasarela y Better Auth).

### 1.1. Alcance
*   **Elementos en el Alcance (Hito 3 - Ejecución):**
    *   Integración del middleware de autenticación de **Better Auth** con el control de acceso en las rutas de membresía premium.
    *   Consistencia y persistencia de las relaciones de base de datos entre las tablas de `User` y `WorkoutSet` usando **Prisma ORM** y **PostgreSQL**.
    *   Recepción, procesamiento y actualización asíncrona de membresías a través de webhooks HTTP de **Stripe** (`/api/webhooks/stripe`).
    *   Sincronización offline entre el Next.js App Router y el caché local gestionado por el Service Worker de la PWA.
*   **Elementos Fuera del Alcance:**
    *   Cargos bancarios o transacciones de dinero reales en entornos de producción de Stripe.
    *   Pruebas de carga, concurrencia o denegación de servicio (DoS) sobre el servidor de base de datos PostgreSQL.
    *   Validación de componentes aislados sin interacciones de base de datos o red (cubierto por las 125 pruebas unitarias y 41 pruebas funcionales documentadas en el Informe de Pruebas Unitarias y Funcionales).

### 1.2. Referencias
*   Documento de Requisitos de Software de **Workout Cool** (Hito 1).
*   Plan de Pruebas Unitarias de **Workout Cool** (Hito 2).
*   Informe de Pruebas Unitarias y Funcionales de **Workout Cool** (Hito 2, Versión 2.0).
*   Documentación de Stripe API Webhooks y Better Auth Middleware.


### 1.3. Glosario
*   **Webhook:** Dirección HTTP expuesta por nuestro servidor para recibir notificaciones asíncronas de eventos externos.
*   **Better Auth:** Módulo de autenticación que gestiona las sesiones de usuario en cliente y servidor.
*   **ORM (Prisma):** Capa de abstracción que mapea los objetos TypeScript de la aplicación con la base de datos relacional.
*   **Service Worker:** Script en segundo plano que intercepta peticiones de red para habilitar la navegación offline en PWAs.

---

## 2. Contexto de las Pruebas

### 2.1. Proyecto / Subprocesos de Prueba
Las pruebas de integración se estructuran en tres flujos críticos:
1.  **Flujo de Autenticación y Autorización:** Interacción entre el cliente Next.js, Better Auth y el control de acceso a rutas protegidas.
2.  **Flujo de Facturación y Suscripción:** Recepción de payloads de Stripe, procesamiento en el webhook local y actualización del estado del usuario en la base de datos PostgreSQL.
3.  **Flujo de Persistencia y Caché:** Sincronización de datos lógicos del usuario con el motor de base de datos y soporte offline de la aplicación progresiva.

### 2.2. Elementos de Prueba
Los puntos de integración específicos a probar son:
*   Controlador de Webhooks: `app/api/webhooks/stripe/route.ts`
*   Middleware de Seguridad: `src/middleware.ts`
*   Esquema y Relaciones de Base de Datos: `prisma/schema.prisma`
*   API Endpoints de Autenticación: `app/api/auth/[...better-auth]/route.ts`
*   Registro y Ciclo de Vida del Service Worker en PWA.

### 2.3. Alcance de la Prueba
Consiste en verificar la comunicación segura y consistente entre múltiples capas del sistema (Base de Datos, Servidor local, Cliente Web) y servicios externos de terceros (sandbox de Stripe).

### 2.4. Suposiciones y Restricciones
*   **Suposiciones:**
    *   El motor PostgreSQL local y Prisma ORM están configurados y con migraciones aplicadas.
    *   El CLI de Stripe local está autenticado con una cuenta de desarrollador en modo sandbox.
*   **Restricciones:**
    *   Las llamadas reales a las pasarelas de pago de producción están estrictamente bloqueadas para evitar cargos monetarios reales.
    *   La emulación local del webhook de Stripe requiere conectividad activa a internet a través del túnel `stripe listen`.

### 2.5. Partes Interesadas
*   **Docente:** Ing. Robert Edison Arisaca Mamani (Evaluador).
*   **Equipo:** Tabanos-Team (6 integrantes).

---

## 3. Comunicación de las Pruebas
*   **Reporte de Integración:** Los reportes de endpoints HTTP (ej. respuestas HTTP 200/400) se comunicarán en el canal interno de desarrollo de Discord y las solicitudes de cambio se documentarán como Pull Requests en GitHub.
*   **Manejo de Errores de API:** Se registrarán los payloads conflictivos o caídas de comunicación en base de datos directamente en GitHub Issues con la etiqueta de "Bug Integración".

---

## 4. Registro de Riesgos
La severidad evalúa la Probabilidad (1-5) por el Impacto (1-5) de ocurrencia en la integración del Sprint 3.

| N° | Riesgo de Integración | Prob. (1-5) | Imp. (1-5) | Severidad | Plan de Mitigación |
|:---:|:---|:---:|:---:|:---:|:---|
| 1 | Fallos en la recepción de Webhooks de Stripe en entorno local | 3 | 4 | **12** | Configurar y versionar el túnel local con el Stripe CLI (`stripe listen --to localhost:3000/api/webhooks/stripe`). |
| 2 | Inconsistencias en las queries de Prisma tras migraciones | 2 | 5 | **10** | Forzar la regeneración del cliente de Prisma (`prisma generate`) y validación de tipos antes de cada despliegue de integración. |
| 3 | Pérdida de estado de sesión en la PWA en transiciones offline | 3 | 3 | **9** | Implementar almacenamiento local temporal persistente y sincronización en cola al reconectar la red. |
| 4 | Rechazo inesperado de payloads válidos de auth por Zod en DB | 2 | 4 | **8** | Validar exhaustivamente las validaciones de Zod contra los esquemas relacionales de base de datos en local. |
| 5 | Fallas de comunicación en el middleware de Better Auth | 2 | 4 | **8** | Probar de forma aislada las llamadas de redirección HTTP usando Postman o Thunder Client. |
| 6 | Inestabilidad en la replicación local de la base de datos Postgres | 2 | 5 | **10** | Mantener scripts de contenedores Docker específicos para levantar Postgres local con configuraciones estables. |

---

## 5. Estrategia de Prueba

### 5.1. Subprocesos de prueba
*   **Pruebas de API Endpoints:** Validación de llamadas de red simuladas e inyección de payloads JSON structured en endpoints locales.
*   **Pruebas de Persistencia Relacional:** Inserción y consulta en base de datos local usando semillas controladas para verificar triggers y consistencia.
*   **Simulación Offline PWA:** Desconexión y reconexión manual y emulada en Chrome DevTools para medir la respuesta del Service Worker.

### 5.2. Entregables de Prueba
*   Plan de Pruebas de Integración (`Plan_de_Pruebas_de_Integracion.md`).
*   Scripts de configuración de entorno y Stripe CLI local.
*   Colección de llamadas y payloads mock en formato Postman/Thunder Client.
*   Reporte final de integración (Hito 3).

### 5.3. Técnicas de diseño de Prueba
*   **Inyección de Payloads estructurados:** Para simular eventos de pago y registro.
*   **Transición de Estados (TE):** Para medir la alternancia de estados de red (Online ↔ Offline) en la PWA.
*   **Muestreo Relacional:** Para comprobar la integridad referencial en cascada tras borrado de usuarios o series.

### 5.5. Criterio de Finalización y Prueba
*   El 100% de los endpoints de integración deben responder de manera exitosa (HTTP 200/201) ante payloads válidos.
*   La base de datos relacional debe actualizar el rol del usuario a premium en menos de 1.5 segundos tras la confirmación simulada de Stripe webhook.
*   La aplicación debe ser navegable y mostrar datos cacheados sin caídas del App Router en modo offline.

### 5.6. Requisitos del entorno de Pruebas

#### 5.6.1. Ambiente de pruebas
*   **Sistemas Operativos:** Windows 11 Home / Linux Fedora 42.
*   **Navegadores:** Google Chrome (DevTools Network offline emulation).

#### 5.6.2. Herramientas de Pruebas
*   **Stripe CLI:** Para redirección local de eventos sandbox.
*   **Postman / Thunder Client:** Para la inyección y envío de peticiones HTTP locales.

### 5.7. Re-testing y regresión de las Pruebas
*   **Re-testing:** Pruebas de confirmación sobre endpoints locales tras solucionar errores de base de datos o middleware.
*   **Regresión:** Ejecución de migraciones limpias y carga de semillas (`prisma db seed`) antes de integrar nuevas rutas de API.

### 5.8. Criterios de Suspensión y Reanudación
*   **Suspensión:** Caídas del motor local de base de datos Postgres o inestabilidad persistente en la conexión externa con Stripe sandbox.
*   **Reanudación:** Restauración de la base de datos Postgres mediante scripts Docker y reconexión con credenciales sandbox actualizadas.

---

## 6. Actividades y Estimados de Prueba
Las actividades descritas en la sección 8 se estiman en las siguientes jornadas de trabajo técnico para el Sprint 3:
1.  **Configuración de emulación local:** Conexión y túnel de Stripe CLI sandbox local (4h).
2.  **Ejecución de payloads simulados:** Inyección de payloads de eventos Stripe y Better Auth a endpoints locales (4h).
3.  **Verificación relacional:** Pruebas de integridad referencial de base de datos relacional (5h).
4.  **Validación del SW Offline PWA:** Comprobación del ciclo offline y Service Worker (3h).
5.  **Cierre e Informe de Integración:** Redacción de resultados y métricas del Hito 3 (2h).

---

## 7. Personal, Roles y Responsabilidades

### 7.1. Estructura de Personal y Responsabilidades
| Rol | Integrante | Actividades de Integración | Responsabilidades |
| :--- | :--- | :--- | :--- |
| **Líder de Pruebas** | Condo Zamata Richard Alberto | Coordinación del ciclo de integración. | Supervisar el flujo de datos lógicos entre auth y base de datos, y validar reportes. |
| **Revisor de Código** | Chilo Huillca Oscar Raul | Revisión de middleware y webhooks locales. | Verificar la calidad y seguridad del código del webhook de Stripe y cookies de sesión. |
| **Responsable de CI/CD** | Zapana Romero Pedro Luis Christian | Automatización de pipelines de integración. | Configurar workflows locales y GitHub Actions para ejecuciones automáticas de pruebas. |
| **Desarrollador / QA** | Cruz Gallegos Jeremy | Diseño de payloads mock para webhooks. | Elaborar y documentar los casos de prueba de integración de Stripe. |
| **Desarrollador / QA** | Almanza Raul | Persistencia y semillas de base de datos. | Validar la consistencia relacional mediante cargas controladas con Prisma. |
| **Desarrollador / QA** | Ramírez, M. | Validación de SW Offline en PWA. | Ejecutar la emulación de red offline y verificar la respuesta del Service Worker. |

### 7.2. Matriz RACI
| Actividad de Integración | Richard Condo | Oscar Chilo | Christian Zapana | Jeremy Cruz | Raul Almanza | M. Ramírez |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Planificación de Integración** | **R / A** | **C** | **C** | **C** | **C** | **C** |
| **Diseño de Payloads Mock** | **R / A** | **C** | **I** | **R** | **C** | **I** |
| **Validación de Persistencia DB** | **C** | **I** | **C** | **I** | **R / A** | **I** |
| **Automatización Pipelines** | **C** | **C** | **R / A** | **I** | **I** | **I** |
| **Pruebas de SW Offline PWA** | **I** | **C** | **I** | **I** | **I** | **R / A** |
| **Aprobación de Reporte Final** | **R / A** | **A** | **R** | **I** | **I** | **I** |

*R = Responsable, A = Accountable, C = Consultado, I = Informado.*

### 7.3. Necesidades de Contratación y Entrenamiento
*   **Contrataciones:** No se requieren.
*   **Entrenamiento:** Capacitación en el uso del Stripe CLI para retransmisión de webhooks y emulación offline del navegador.

---

## 8. Cronograma
El ciclo de pruebas de integración se ejecutará a lo largo del Sprint 3 (Hito 3) en las siguientes fechas estimadas:

| Actividad de Integración | Fecha Inicio | Fecha Fin | Responsables |
|:---|:---:|:---:|:---|
| Sincronización y configuración de Stripe CLI local sandbox | 12/06/2026 | 13/06/2026 | Oscar Chilo / Jeremy Cruz |
| Ejecución e inyección de payloads de prueba en endpoints locales | 14/06/2026 | 15/06/2026 | Oscar Chilo / Jeremy Cruz |
| Validación de la consistencia relacional User/Sets en base de datos | 16/06/2026 | 17/06/2026 | Oscar Chilo / Raul Almanza |
| Pruebas offline de Service Worker y Next.js App Router | 18/06/2026 | 19/06/2026 | Oscar Chilo / M. Ramírez |
| Automatización del pipeline de integración en GitHub Actions | 15/06/2026 | 17/06/2026 | Christian Zapana |
| Elaboración de reporte final de integración y cierre del Sprint 3 | 20/06/2026 | 21/06/2026 | Todo el Equipo |
