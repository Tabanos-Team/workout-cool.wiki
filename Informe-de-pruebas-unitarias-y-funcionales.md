# Informe de Pruebas Unitarias y Funcionales
## Proyecto: Workout Cool - Plataforma de Coaching Fitness

**Asignatura:** Pruebas de Software  
**Equipo:** Tabanos-Team  
**Fecha:** Junio 10, 2026  
**Versión:** 2.2

---

## 1. Introducción

### 1.1 Acerca del Proyecto
**Workout Cool** es una plataforma web progresiva (PWA) desarrollada como caso de estudio académico para implementar estrategias de pruebas de software. La aplicación permite a los usuarios crear, administrar y realizar rutinas de ejercicios personalizadas, con funcionalidades de seguimiento de progreso, gestión de programas de entrenamiento, suscripciones premium y herramientas administrativas.

**Tecnologías principales:**
- Frontend: React 19 + Next.js 15
- Lenguaje: TypeScript
- Base de datos: PostgreSQL con Prisma ORM
- Autenticación: Better Auth
- Testing: Vitest
- Arquitectura: Feature-Sliced Design (FSD)

### 1.2 Propósito del Informe
Se realizó un análisis exhaustivo de pruebas unitarias y funcionales en componentes críticos de **Workout Cool**, aplicando pruebas de caja negra mediante el framework **Vitest**. El objetivo fue validar la calidad del código en módulos de utilidad, esquemas de validación y control de acceso, identificar defectos potenciales y documentar la cobertura alcanzada.

### 1.3 Alcance de las Pruebas
El alcance incluye:
- **Pruebas unitarias** de librerías de utilidad compartidas (`shared/lib/`)
- **Validación de esquemas** de autenticación mediante Zod (`loginSchema` y `signUpSchema`)
- **Control de acceso** y gestión de permisos según autenticación y suscripción
- **Conversión de unidades** de peso (kg ↔ lbs) para tracking de entrenamiento
- **Formateo de datos** con manejo correcto de valores nulos
- **Validación de entradas** y análisis de casos límite
- **Componentes SEO** y datos estructurados para optimización de buscadores (metadatos, breadcrumbs, rich snippets)
- **Pruebas de componentes de UI** reutilizables (Toast, Dialog, Select, etc.) para asegurar comportamiento interactivo consistente

Este análisis respalda requerimientos funcionales clave del sistema:
- RF01: Registro de usuarios
- RF03: Inicio de sesión
- RF09: Suscripción premium
- RF13: Búsqueda de ejercicios
- RF18: Registro de series y peso
- RF25: Soporte multilingüe
- RF28: Optimización SEO y datos estructurados

### 1.4 Metodología Aplicada
Se empleó el enfoque de **pruebas de caja negra**, validando salidas esperadas para diferentes entradas sin acceso directo al código durante ejecución. Se utilizaron técnicas estándar de diseño de casos de prueba:
- **Partición de equivalencia:** Agrupación de entradas en categorías válidas e inválidas
- **Análisis de valores límite:** Validación en extremos de rangos permitidos
- **Pruebas de regresión:** Verificación de que correcciones no introduzcan nuevos defectos

---

## 2. Entorno de Pruebas

### 2.1 Stack Tecnológico
| Componente | Especificación |
|-----------|----------------|
| Framework de Pruebas | Vitest |
| Lenguaje | TypeScript 5 |
| Runtime | Node.js |
| Gestor de Paquetes | pnpm |
| Frontend | Next.js |
| ORM | Prisma |
| Validación | Zod |

### 2.2 Archivos de Prueba Analizados
```
src/shared/lib/
├── access-control.test.ts    ✓ 13 casos de prueba
├── date.test.ts              ✓ 9 casos de prueba
├── format.test.ts            ✓ 6 casos de prueba
├── guards.test.ts            ✓ 7 casos de prueba
├── slug.test.ts              ✓ 11 casos de prueba
└── weight-conversion.test.ts ✓ 8 casos de prueba

src/features/auth/
├── signin/schema/signin.schema.test.ts     ✓ 7 casos de prueba
└── signup/schema/signup.schema.test.ts     ✓ 9 casos de prueba

src/features/premium/ui/
├── premium-upgrade-card.test.ts            ✓ 11 casos de prueba
└── feature-comparison-table.test.ts        ✓ 8 casos de prueba

src/features/pwa-404/
└── pwa-not-found.test.ts                   ✓ 10 casos de prueba

src/entities/
└── __tests__/entities-user-exercise.test.ts ✓ 31 casos de prueba

src/components/ui/
└── (Varios componentes interactivos reutilizables) ✓ 273 casos de prueba en total
```

### 2.3 Comandos de Ejecución
```bash
pnpm test                    # Ejecutar todas las pruebas
pnpm test:watch             # Modo watch - reinicia al guardar
pnpm test:coverage          # Reporte de cobertura en HTML
```

### 2.4 Navegadores Utilizados
- Google Chrome: fue el navegador principal por su alto rendimiento y uso generalizado.
### 2.5 Sistema Operativo
 - Linux : la distribución  Fedora Workstation 42 
 - Windows 11 Home Single Language:  utilizado en computadoras modernas de uso doméstico.

---

## 3. Resultados Generales

### 3.1 Métricas de Cobertura Alcanzadas

| Métrica | Resultado Actual (Total Proyecto) | Objetivo Mínimo | Diferencia | Estado |
|---------|-----------------------------------|-----------------|------------|--------|
| **Statements** | 94.02% | 70% | +24.02% | ✓ Cumplido |
| **Branches** | 84.09% | 60% | +24.09% | ✓ Cumplido |
| **Functions** | 91.33% | 70% | +21.33% | ✓ Cumplido |
| **Lines** | 94.63% | 70% | +24.63% | ✓ Cumplido |

> [RESULTADO]
> la cobertura alcanza cifras superiores: **97.22% de Statements**, **92.42% de Branches**, **100% de Functions** y **97.14% de Lines**.

### 3.2 Resumen de Ejecución

| Categoría | Cantidad | Estado |
|-----------|----------|--------|
| Total de pruebas ejecutadas | 402 | ✓ |
| Pruebas exitosas | 402 | ✓ |
| Pruebas fallidas | 0 | ✓ |
| Tasa de éxito | 100% | ✓ |

### 3.3 Distribución por Módulo

| Módulo | Archivo/Herramienta | Casos | Estado |
|--------|---------|-------|--------|
| Utilidades de fecha | `date.test.ts` | 9 | ✓ Exitoso |
| Generación de slugs | `slug.test.ts` | 11 | ✓ Exitoso |
| Conversión de peso | `weight-conversion.test.ts` | 8 | ✓ Exitoso |
| Formateo de datos | `format.test.ts` | 6 | ✓ Exitoso |
| Control de acceso | `access-control.test.ts` | 13 | ✓ Exitoso |
| Guardias de ruta | `guards.test.ts` | 7 | ✓ Exitoso |
| Schema de Login | `signin.schema.test.ts` | 7 | ✓ Exitoso |
| Schema de Registro | `signup.schema.test.ts` | 9 | ✓ Exitoso |
| Comparador de Planes | `feature-comparison-table.test.ts` | 8 | ✓ Exitoso |
| Tarjeta Premium | `premium-upgrade-card.test.ts` | 11 | ✓ Exitoso |
| Estado PWA Offline | `pwa-not-found.test.ts` | 10 | ✓ Exitoso |
| Lógica Entidades | `entities-user-exercise.test.ts` | 31 | ✓ Exitoso |
| Componentes UI | `src/components/ui/` | 273 | ✓ Exitoso |
| Calculador IMC (Métrico) | Funcionales Manuales | 13 | ✓ Exitoso |
| Calculador IMC (Imperial) | Funcionales Manuales | 8 | ✓ Exitoso |
| Zonas Frecuencia Cardíaca | Funcionales Manuales | 28 | ✓ Exitoso |
| Calculador de Calorías | Funcionales Manuales | 15 | ✓ Exitoso |

---

## 4. Pruebas Unitarias: Librerías de Utilidad y Entidades

A continuación, se detallan las unidades de código testeadas en los módulos utilitarios y de lógica de entidades, especificando las funciones bajo prueba y el comportamiento validado en cada una:

| Módulo / Archivo | Funciones Probadas | Descripción y Comportamiento Validado |
| :--- | :--- | :--- |
| **Manejo de Fechas**<br>`date.test.ts` | `formatDate`<br>`formatDateShort`<br>`getCurrentDate`<br>`parseDate`<br>`formatRelativeTime` | Valida el formateo correcto de objetos de fecha a strings localizados según el idioma (`en`, `es`, `fr`, etc.), el parseo defensivo de strings de fecha y el cálculo preciso de tiempos relativos (ej. "hace 2 horas"). |
| **Generación de Slugs**<br>`slug.test.ts` | `generateSlug`<br>`generateSlugsForAllLanguages`<br>`ensureUniqueSlug` | Evalúa la normalización de títulos de ejercicios eliminando tildes y caracteres especiales, la traducción/generación automática en lote para 6 idiomas y la resolución de conflictos añadiendo sufijos incrementales. |
| **Conversión de Peso**<br>`weight-conversion.test.ts` | `convertWeight`<br>`formatWeight`<br>`convertVolumeToUnit` | Asegura la precisión matemática en la conversión bidireccional entre kilogramos y libras (kg ↔ lbs), el redondeo con decimales dinámicos y el cálculo correcto del volumen total cargado en una sesión de entrenamiento. |
| **Formateo de Datos**<br>`format.test.ts` | `nullToUndefined` | Valida de forma segura y defensiva la conversión de propiedades de objetos con valor `null` a `undefined`, previniendo excepciones lógicas durante el renderizado de componentes de React. |
| **Control de Acceso**<br>`access-control.test.ts` | `getSessionAccess`<br>`canStartSession` | Comprueba si un usuario puede iniciar una sesión de entrenamiento específica evaluando si el ejercicio requiere autenticación o suscripción premium activa. |
| **Guardias de Ruta**<br>`guards.test.ts` | `authGuard`<br>`premiumGuard`<br>`adminGuard` | Evalúa el redireccionamiento seguro del lado del servidor ante intentos de acceso a rutas protegidas por parte de usuarios no autenticados, no premium o que no poseen el rol `admin`. |
| **Lógica de Membresía**<br>`premium-upgrade-card.test.ts` | `getCurrentPlan`<br>`getSavingsPercentage`<br>`buildRedirectUrl` | Valida la selección del plan (mensual/anual), la construcción segura de la ruta de redireccionamiento tras el checkout y la exactitud del cálculo de porcentaje de ahorro anual. |
| **Integridad PWA**<br>`pwa-not-found.test.ts` | `isValidManifest`<br>`hasRequiredIconSizes` | Verifica la validez estructural de los metadatos PWA obligatorios para el modo offline y la existencia de los tamaños mínimos obligatorios para iconos de aplicación móvil. |
| **Entidades de Dominio**<br>`entities-user-exercise.test.ts` | `isProfileComplete`<br>`isUserBanned`<br>`hasActivePremium`<br>`getSetDisplayValue` | Valida si un perfil de usuario tiene todos sus campos completos, la expiración de bans lógicos temporales, y el formato de visualización en la UI de las series de entrenamiento (`REPS`, `TIME`, `BODYWEIGHT`). |

---

## 5. Pruebas Funcionales: Esquemas de Autenticación e Interacciones

### 5.1 Schema de Sign Up - Richard Condo (signup.schema.test.ts)
**Schema testeado:** `signUpSchema` (Ubicado en [signup.schema.ts](file:///d:/2026-A/TEORIA/PS/hito2/workout-cool/src/features/auth/signup/schema/signup.schema.ts))

**Casos de prueba (13 total):**

| #ID | Tipo de Prueba | Título | Descripción | Precondiciones | Datos de Prueba | Pasos | Resultado Esperado | Status | Prioridad | Etiqueta | Evidencia | Resultado Obtenido |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| 1 | PE-01 | Registrar en el sistema con todos los datos requeridos | Registrar con datos completos | Completar los datos del formulario | **Nombre:** richard<br>**Apellido:** condo<br>**Email:** czrichardz@gmail.com<br>**Contraseña:** 12345678<br>**Verificar contraseña:** 12345678 | 1. Completar el formulario.<br>2. Dar clic en enviar. | Registrar exitosamente al usuario | ✓ Exitoso | Crítica | Registro | [Ver Evidencia](https://github.com/user-attachments/assets/2b58cf06-732f-489d-8af5-35bd266ccf5c) | Usuario registrado con éxito |
| 2 | PE-02 | Registrar en el sistema con email inválido sin el @ | Prevenir registro con correo inválido | Completar los datos del formulario | **Nombre:** richard<br>**Apellido:** condo<br>**Email:** czrichardzgmail.com<br>**Contraseña:** 12345678<br>**Verificar contraseña:** 12345678 | 1. Completar el formulario.<br>2. Dar clic en enviar. | Mostrar mensaje de error por formato de correo | ✓ Exitoso | Crítica | Registro | [Ver Evidencia](https://github.com/user-attachments/assets/480c3431-f637-4f9f-a6de-041698a1a530) | Muestra error de email inválido |
| 3 | PE-03 | Registrarse con contraseña menor a 8 caracteres | Prevenir contraseñas cortas | Completar los datos del formulario | **Nombre:** richard<br>**Apellido:** condo<br>**Email:** czrichardz@gmail.com<br>**Contraseña:** 1234567<br>**Verificar contraseña:** 1234567 | 1. Completar el formulario.<br>2. Dar clic en enviar. | Mostrar error de contraseña muy corta (min 8) | ✓ Exitoso | Alta | Registro | [Ver Evidencia](https://github.com/user-attachments/assets/a2f90a82-7975-40b6-bc15-30f699184037) | Muestra error de contraseña |
| 4 | PE-04 | Registrarse con el campo de apellido vacío | Permitir registro sin apellido | Completar los datos del formulario | **Nombre:** richard<br>**Apellido:** <br>**Email:** jefe@gmail.com<br>**Contraseña:** 12345678<br>**Verificar contraseña:** 12345678 | 1. Completar el formulario.<br>2. Dar clic en enviar. | Registrar exitosamente al usuario | ✓ Exitoso | Alta | Registro | [Ver Evidencia](https://github.com/user-attachments/assets/00e0daa6-80f3-4907-af8d-33f537a39192) | Usuario registrado con éxito |
| 5 | PE-05 | Registrarse con el campo de nombre vacío | Registrarse con nombre vacío | Completar los datos del formulario | **Nombre:** <br>**Apellido:** condo<br>**Email:** user@gmail.com<br>**Contraseña:** 12345678<br>**Verificar contraseña:** 12345678 | 1. Completar el formulario.<br>2. Dar clic en enviar. | Registrar exitosamente al usuario | ✓ Exitoso | Alta | Registro | [Ver Evidencia](https://github.com/user-attachments/assets/bb0cac4d-9141-4f9c-bcf5-3a28063baf57) | Registra exitosamente al usuario |
| 6 | PE-06 | Registrarse con nombre y apellido vacíos | Prevenir nombre y apellido vacíos | Completar los datos del formulario | **Nombre:** <br>**Apellido:** <br>**Email:** vacio@gmail.com<br>**Contraseña:** 12345678<br>**Verificar contraseña:** 12345678 | 1. Completar el formulario.<br>2. Dar clic en enviar. | Mostrar mensaje de error por campos vacíos | ✓ Exitoso | Alta | Registro | [Ver Evidencia](https://github.com/user-attachments/assets/01c35b00-90d9-4d50-83c5-21d7c93d658b) | Muestra mensaje de completar campos |
| 7 | PE-07 | Registrarse con nombre con caracteres especiales | Permitir caracteres especiales | Completar los datos del formulario | **Nombre:** %20%<br>**Apellido:** <br>**Email:** especial@gmail.com<br>**Contraseña:** 12345678<br>**Verificar contraseña:** 12345678 | 1. Completar el formulario.<br>2. Dar clic en enviar. | Registrar exitosamente al usuario | ✓ Exitoso | Alta | Registro | [Ver Evidencia](https://github.com/user-attachments/assets/d3f8bc04-86f4-4cbb-8c3d-86190aa0f963) | Registra exitosamente al usuario |
| 8 | AVL-01 | Registrarse con contraseña menor a 8 caracteres (caso límite) | Límite inferior de contraseña (7) | Completar los datos del formulario | **Nombre:** pedro<br>**Apellido:** pica<br>**Email:** pedro@gmail.com<br>**Contraseña:** 1234567<br>**Verificar contraseña:** 1234567 | 1. Completar el formulario.<br>2. Dar clic en enviar. | Mostrar error de contraseña | ✓ Exitoso | Alta | Registro | [Ver Evidencia](https://github.com/user-attachments/assets/1cf83a02-665b-4ef6-bc03-d27d672bad76) | Muestra error de contraseña |
| 9 | AVL-02 | Registrarse con contraseña de 8 caracteres (frontera exacta) | Valor de frontera exacto (8) | Completar los datos del formulario | **Nombre:** jesus<br>**Apellido:** condo<br>**Email:** jesus@gmail.com<br>**Contraseña:** 12345678<br>**Verificar contraseña:** 12345678 | 1. Completar el formulario.<br>2. Dar clic en enviar. | Registrar exitosamente al usuario | ✓ Exitoso | Alta | Registro | [Ver Evidencia](https://github.com/user-attachments/assets/a506b3fb-9685-4d0c-8381-6a4f8cfa3821) | Usuario registrado con éxito |
| 10 | AVL-03 | Registrarse con contraseña de 9 caracteres | Límite superior inmediato (9) | Completar los datos del formulario | **Nombre:** nueve<br>**Apellido:** condo<br>**Email:** nueve@gmail.com<br>**Contraseña:** 123456789<br>**Verificar contraseña:** 123456789 | 1. Completar el formulario.<br>2. Dar clic en enviar. | Registrar exitosamente al usuario | ✓ Exitoso | Alta | Registro | [Ver Evidencia](https://github.com/user-attachments/assets/9386203f-a880-4285-9927-8dd430bde2a0) | Usuario registrado con éxito |
| 11 | AVL-04 | Registrarse utilizando "" como nombre | Validar cadena vacía explícita | Completar los datos del formulario | **Nombre:** ""<br>**Apellido:** <br>**Email:** cadena@gmail.com<br>**Contraseña:** 12345678<br>**Verificar contraseña:** 12345678 | 1. Completar el formulario.<br>2. Dar clic en enviar. | Registrar al usuario (z.string() permite vacío) | ✓ Exitoso | Alta | Registro | [Ver Evidencia](https://github.com/user-attachments/assets/eedc81d7-c9eb-45af-92f6-c40997cc4736) | Registra al usuario con nombre "" |
| 12 | AVL-05 | Registrarse usando 1 carácter como nombre | Validar restricción de longitud mínima | Completar los datos del formulario | **Nombre:** a<br>**Apellido:** <br>**Email:** a@gmail.com<br>**Contraseña:** 12345678<br>**Verificar contraseña:** 12345678 | 1. Completar el formulario.<br>2. Dar clic en enviar. | Fallar si hay lógica de longitud mínima. En versión actual: Exitoso | **Comportamiento Actual** | Alta | Registro | [Ver Evidencia](https://github.com/user-attachments/assets/dc9c0400-85b6-43ee-85a6-f06c15d962de) | Registra al usuario con nombre "a" |
| 13 | AVL-06 | Registrarse usando 2 caracteres como nombre | Validar límite de aceptación (2) | Completar los datos del formulario | **Nombre:** ab<br>**Apellido:** <br>**Email:** ab@gmail.com<br>**Contraseña:** 12345678<br>**Verificar contraseña:** 12345678 | 1. Completar el formulario.<br>2. Dar clic en enviar. | Registrar exitosamente al usuario | ✓ Exitoso | Alta | Registro | [Ver Evidencia](https://github.com/user-attachments/assets/2bf549f6-2f30-4a7f-88fa-b903eec651a2) | Registra al usuario |


---

#### Tabla de Decisión de Caja Negra (Registro) - Richard Condo

| Condiciones (Entradas) / Acciones (Salidas) | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 | R9 | R10 | R11 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Condiciones** | | | | | | | | | | | |
| ¿Nombre es válido? (No vacío / > 1 car. / sin esp.) | Sí | Sí | Sí | Sí | Vacío | Vacío | Especial| Sí | Sí | "" | 1 car. |
| ¿Apellido está presente? | Sí | Sí | Sí | Vacío | Sí | Vacío | Vacío | Sí | Sí | Vacío | Vacío |
| ¿Email es válido? (Contiene @) | Sí | No | Sí | Sí | Sí | Sí | Sí | Sí | Sí | Sí | Sí |
| ¿Contraseña es válida? (>= 8 caracteres) | Sí | Sí | No | Sí | Sí | Sí | Sí | No | Sí | Sí | Sí |
| **Acciones / Resultados** | | | | | | | | | | | |
| **Resultado Esperado:** Registro Exitoso | X | | | X | X | | | | X | | |
| **Resultado Esperado:** Mensaje de Error | | X | X | | | X | X | X | | X | X |
| **Estado de la Prueba (Status)** | **OK** | **OK** | **OK** | **OK** | **OK** | **OK** | **OK** | **OK** | **OK** | **OK** | **BUG** |
| #ID Caso de Prueba Asociado | PE-01 | PE-02 | PE-03 | PE-04 | PE-05 | PE-06 | PE-07 | AVL-01 | AVL-02 | AVL-04 | AVL-05 |

#### Transicion de Estados
<img width="617" height="762" alt="Image" src="https://github.com/user-attachments/assets/119837aa-c485-49f8-9979-e3b183b9c8d5" />
---

### 5.2 Schema de Sign In - Richard Condo (signin.schema.test.ts)
**Schema testeado:** `loginSchema` (Ubicado en [signin.schema.ts](file:///d:/2026-A/TEORIA/PS/hito2/workout-cool/src/features/auth/signin/schema/signin.schema.ts))

**Casos de prueba (8 total):**

| #ID | Tipo de Prueba | Título | Descripción | Precondiciones | Datos de Prueba | Pasos | Resultado Esperado | Status | Prioridad | Etiqueta | Evidencia | Resultado Obtenido |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| 14 | PE-L01 | Logearse con las credenciales correctas | Validar inicio de sesión exitoso | Completar los datos del formulario | **Email:** czrichardz@gmail.com<br>**Contraseña:** 12345678 | 1. Completar el formulario.<br>2. Dar clic en enviar. | Usuario autenticado | ✓ Exitoso | Alta | Login | [Ver Evidencia](https://github.com/user-attachments/assets/de38bd8a-7cd5-4709-83b6-fbb2ad3dd3c4) | Usuario autenticado |
| 15 | PE-L02 | Logearse con email válido y contraseña incorrecta | Prevenir contraseña incorrecta | Completar los datos del formulario | **Email:** czrichardz@gmail.com<br>**Contraseña:** 1234567a | 1. Completar el formulario.<br>2. Dar clic en enviar. | Mostrar mensaje de credenciales inválidas | ✓ Exitoso | Alta | Login | [Ver Evidencia](https://github.com/user-attachments/assets/8e7d7069-cca4-4b7e-9ccf-8387e436fda7) | Mensaje de credenciales inválidas |
| 16 | PE-LO3 | Iniciar sesión con un usuario inexistente | Prevenir accesos no registrados | Completar los datos del formulario | **Email:** pulga@gmail.com<br>**Contraseña:** pulgas | 1. Completar el formulario.<br>2. Dar clic en enviar. | Mostrar mensaje de credenciales inválidas | ✓ Exitoso | Alta | Login | [Ver Evidencia](https://github.com/user-attachments/assets/3b606bfb-acd9-4631-a9bf-fe34ded31bf0) | Mensaje de credenciales inválidas |
| 17 | PE-LO4 | Iniciar sesión con un email inválido | Prevenir formato de correo incorrecto | Completar los datos del formulario | **Email:** czrichardzgmail.com<br>**Contraseña:** 12345789 | 1. Completar el formulario.<br>2. Dar clic en enviar. | Mostrar mensaje de error por formato de correo | ✓ Exitoso | Alta | Login | [Ver Evidencia](https://github.com/user-attachments/assets/52fc9789-a503-45d3-a204-2c4dd2cc547a) | Mensaje de email inválido |
| 18 | PE-LO5 | Iniciar sesión utilizando campos vacíos | Prevenir campos vacíos | Completar los datos del formulario | **Email:** <br>**Contraseña:** | 1. Completar el formulario.<br>2. Dar clic en enviar. | Mostrar mensaje de campos vacíos | ✓ Exitoso | Alta | Login | [Ver Evidencia](https://github.com/user-attachments/assets/0dae9cec-32a0-4780-bfbc-f396cf7539c6) | Mensaje de campos requeridos |
| 19 | AVL-L01 | Loguearse con una contraseña de 5 caracteres | Límite inferior de contraseña (5) | Completar los datos del formulario | **Email:** czrichardz@gmail.com<br>**Contraseña:** 12345 | 1. Completar el formulario.<br>2. Dar clic en enviar. | Mostrar mensaje de error (mínimo 6) | ✓ Exitoso | Alta | Login | [Ver Evidencia](https://github.com/user-attachments/assets/bf148ce2-230d-4e8f-a209-65c27937d8ce) | Error de longitud de contraseña |
| 20 | AVL-L02 | Loguearse con una contraseña de 6 caracteres | Valor de frontera exacto (6) | Completar los datos del formulario | **Email:** czrichardz@gmail.com<br>**Contraseña:** 123456 | 1. Completar el formulario.<br>2. Dar clic en enviar. | Intentar autenticar al usuario | ✓ Exitoso | Alta | Login | [Ver Evidencia](https://github.com/user-attachments/assets/bb4c68df-1af6-459d-96db-843315423da1) | Intento de autenticación procesado |
| 21 | AVL-LO3 | Loguearse con una contraseña de 7 caracteres | Límite superior inmediato (7) | Completar los datos del formulario | **Email:** czrichardz@gmail.com<br>**Contraseña:** 123457 | 1. Completar el formulario.<br>2. Dar clic en enviar. | Intentar autenticar al usuario | ✓ Exitoso | Alta | Login | [Ver Evidencia](https://github.com/user-attachments/assets/f3c1c714-82c4-46e4-a594-b9f4f99ea1b3) | Intento de autenticación procesado |

---

### 5.3 Pruebas Funcionales: Lógica de Membresía Premium y PWA (Oscar Chilo - Issue #29)
**Módulo testeado:** Visualización de planes, toggle de facturación, formato de moneda e interoperabilidad offline.

**Casos de prueba (10 total):**

| #ID | Tipo de Prueba | Título | Descripción | Precondiciones | Datos de Prueba | Pasos | Resultado Esperado | Status | Prioridad | Etiqueta | Evidencia | Resultado Obtenido |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| 22 | PE-08 | Alternancia a Suscripción Anual | Verificar cambio de Toggle mensual a anual con descuento | Usuario en la pantalla de precios `/premium` | **Toggle:** "Anual"<br>**Tarifas:** 7.90€ mes / 49.00€ año | 1. Hacer clic en el toggle.<br>2. Comprobar visualmente los precios. | Cambiar visualmente a 4.08€/mes equivalente e indicar ahorro | ✓ Exitoso | Alta | Membresía | [PR #29](https://github.com/Tabanos-Team/workout-cool/pull/29) | Muestra ahorro y precio mensual de 4.08€ |
| 23 | PE-09 | Alternancia a Suscripción Mensual | Verificar cambio de Toggle a mensual sin descuento | Usuario en la pantalla de precios `/premium` con toggle anual activo | **Toggle:** "Mensual"<br>**Tarifas:** 7.90€ mes / 49.00€ año | 1. Hacer clic en el toggle.<br>2. Comprobar visualmente. | Restaurar precio mensual regular de 7.90€ y retirar ahorro | ✓ Exitoso | Alta | Membresía | [PR #29](https://github.com/Tabanos-Team/workout-cool/pull/29) | Restaura a 7.90€/mes con éxito |
| 24 | PE-10 | Formato Moneda Francés | Comprobar renderizado de divisa en locale francés | Usuario con locale francés accede a la vista premium | **Locale:** "fr"<br>**Moneda:** EUR<br>**Precio:** 7.9 | 1. Cargar la página `/fr/premium`.<br>2. Inspeccionar formato del plan. | Renderizar precio con símbolo al final y coma decimal: "7,90 €" | ✓ Exitoso | Media | Multilingüe | [PR #29](https://github.com/Tabanos-Team/workout-cool/pull/29) | Muestra el formato francés de moneda correcto |
| 25 | PE-11 | Formato Moneda Inglés | Comprobar renderizado de divisa en locale inglés | Usuario con locale inglés accede a la vista premium | **Locale:** "en"<br>**Moneda:** USD<br>**Precio:** 7.9 | 1. Cargar la página `/en/premium`.<br>2. Inspeccionar formato. | Renderizar precio con símbolo al inicio y punto decimal: "$7.90" | ✓ Exitoso | Media | Multilingüe | [PR #29](https://github.com/Tabanos-Team/workout-cool/pull/29) | Muestra el formato inglés de moneda correcto |
| 26 | PE-12 | Estado Botón Redirección | Validar estado de redirección segura para no autenticados | Usuario no autenticado en la vista `/premium` | **Sesión:** null (inválido)<br>**Plan:** "premium-monthly" | 1. Hacer clic en "Go Premium" en plan mensual. | Redirigir a login pasando ruta de retorno `/auth/signin?redirect=/premium` | ✓ Exitoso | Alta | Checkout | [PR #29](https://github.com/Tabanos-Team/workout-cool/pull/29) | Redirige de inmediato con redirección segura |
| 27 | PE-13 | Estado Botón Pago Activo | Validar botón de compra activo para usuario registrado | Usuario autenticado en vista `/premium` sin suscripción activa | **Sesión:** activa<br>**Premium:** false | 1. Inspeccionar botón de compra. | Botón de compra habilitado y con texto "Go Premium" activo | ✓ Exitoso | Alta | Checkout | [PR #29](https://github.com/Tabanos-Team/workout-cool/pull/29) | Botón habilitado correctamente para compra |
| 28 | PE-14 | Estado Botón Pago Pendiente | Validar deshabilitación del botón ante pago en proceso | Usuario hace clic en comprar y el checkout de Stripe se inicia | **Checkout:** pending (activo)<br>**Plan:** "premium-monthly" | 1. Iniciar checkout.<br>2. Verificar estado del botón. | El botón de compra muestra texto "Processing..." y se bloquea | ✓ Exitoso | Alta | Checkout | [PR #29](https://github.com/Tabanos-Team/workout-cool/pull/29) | Botón deshabilitado y bloqueado temporalmente |
| 29 | AVL-07 | Límite Porcentaje Ahorro Anual | Validar cálculo exacto de ahorro para plan anual | Configuración de plan anual y mensual en base | **Mensual:** 7.90€<br>**Anual:** 49.00€ (4.08€/mes) | 1. Leer porcentaje de ahorro en UI. | Mostrar exactamente "48% de ahorro" (cálculo matemático de frontera) | ✓ Exitoso | Alta | Membresía | [PR #29](https://github.com/Tabanos-Team/workout-cool/pull/29) | Muestra 48% de ahorro en UI de forma correcta |
| 30 | TE-01 | Carga Offline SW y Fallback 404 | Validar redirección a 404 en caché PWA en modo offline | Dispositivo sin internet intenta navegar en la PWA | **Red:** Offline emulada en Chrome DevTools | 1. Cortar red.<br>2. Navegar a ruta inexistente. | El Service Worker intercepta y carga la página 404 del caché local | ✓ Exitoso | Alta | PWA Offline | [PR #29](https://github.com/Tabanos-Team/workout-cool/pull/29) | Carga 404 de forma instantánea sin caída del navegador |
| 31 | TE-02 | Transición Offline a Online | Validar restablecimiento de red y sincronización Stripe | La PWA recupera conectividad de red local | **Red:** Sincronización activa (reconectado) | 1. Activar red en DevTools.<br>2. Reintentar checkout. | Restablecer comunicación segura con Stripe sandbox y actualizar UI de compra | ✓ Exitoso | Alta | PWA Offline | [PR #29](https://github.com/Tabanos-Team/workout-cool/pull/29) | Sincroniza y restablece checkout sin congelamientos |

---

### 5.4 Pruebas Funcionales: Lógica de Entidades, Workout Sets y Control de Acceso (Oscar Chilo - Issue #30)
**Módulo testeado:** Control de accesos por ban, finalización de perfiles y formateo dinámico de series de entrenamiento.

**Casos de prueba (10 total):**

| #ID | Tipo de Prueba | Título | Descripción | Precondiciones | Datos de Prueba | Pasos | Resultado Esperado | Status | Prioridad | Etiqueta | Evidencia | Resultado Obtenido |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| 32 | PE-15 | Completado Perfil Válido | Validar verificación lógica de perfil completo | Usuario inicia sesión e ingresa sus datos | **Perfil:** firstName, lastName, image, email completos | 1. Solicitar estado del perfil. | Retornar true indicando que el perfil se encuentra completo | ✓ Exitoso | Alta | Entidad User | [PR #30](https://github.com/Tabanos-Team/workout-cool/pull/30) | Lógica de completado retorna true |
| 33 | PE-16 | Completado Perfil Incompleto | Validar rechazo de perfil con campos vacíos | Usuario tiene campo imagen o email vacío | **Perfil:** firstName, image = null, email = "" | 1. Solicitar estado del perfil. | Retornar false e indicar al cliente los datos faltantes | ✓ Exitoso | Alta | Entidad User | [PR #30](https://github.com/Tabanos-Team/workout-cool/pull/30) | Lógica de completado retorna false |
| 34 | PE-17 | Validación Rol Administrador | Validar privilegios del rol admin en el sistema | Cuentas de usuario cargadas con rol de sistema | **Usuario:** id = "usr_99", role = "admin" | 1. Consultar privilegios. | Retornar true indicando que cuenta con accesos administrativos de sistema | ✓ Exitoso | Alta | Entidad User | [PR #30](https://github.com/Tabanos-Team/workout-cool/pull/30) | Acceso admin validado como true |
| 35 | AVL-08 | Límite Acceso Ban Permanente | Validar bloqueo indefinido sin expiración | Intento de carga de perfil de usuario baneado | **Perfil:** banned = true, banExpires = null | 1. Cargar perfil de usuario. | Bloquear sesión y denegar acceso de forma permanente | ✓ Exitoso | Crítica | Acceso | [PR #30](https://github.com/Tabanos-Team/workout-cool/pull/30) | Acceso denegado permanentemente |
| 36 | AVL-09 | Límite Ban Temporal Activo | Validar bloqueo estricto si el ban sigue vigente | Intento de carga de perfil de usuario | **Perfil:** banned = true, banExpires = futuro (2 horas después) | 1. Cargar perfil de usuario. | Denegar el acceso y bloquear la carga del perfil del usuario | ✓ Exitoso | Crítica | Acceso | [PR #30](https://github.com/Tabanos-Team/workout-cool/pull/30) | Acceso denegado de forma estricta |
| 37 | AVL-10 | Límite Ban Temporal Expirado | Validar desbloqueo automático cuando el ban venció | Intento de carga de perfil de usuario | **Perfil:** banned = true, banExpires = pasado (10 min antes) | 1. Cargar perfil de usuario. | Conceder el acceso de inmediato (ban expirado en el tiempo) | ✓ Exitoso | Crítica | Acceso | [PR #30](https://github.com/Tabanos-Team/workout-cool/pull/30) | Permite el acceso sin restricciones |
| 38 | PE-18 | Formato WorkoutSet REPS | Validar formato descriptivo de series de repeticiones | Usuario accede a historial de entrenamiento | **Set:** type = "REPS", reps = 12, weight = 80kg | 1. Renderizar serie en UI. | Renderizar texto descriptivo: "12 reps @ 80kg" | ✓ Exitoso | Media | Workout | [PR #30](https://github.com/Tabanos-Team/workout-cool/pull/30) | Renderiza "12 reps @ 80kg" correctamente |
| 39 | PE-19 | Formato WorkoutSet TIME | Validar formato descriptivo de series por tiempo | Usuario accede a historial de entrenamiento | **Set:** type = "TIME", valuesSec = [45] | 1. Renderizar serie en UI. | Renderizar texto formateado con segundos de duración: "45s" | ✓ Exitoso | Media | Workout | [PR #30](https://github.com/Tabanos-Team/workout-cool/pull/30) | Renderiza "45s" correctamente |
| 40 | PE-20 | Formato WorkoutSet Incompleto | Validar formato defensivo para series sin peso | Usuario accede a historial de entrenamiento | **Set:** type = "BODYWEIGHT", reps = 10, weight = null | 1. Renderizar serie en UI. | Renderizar texto defensivo: "N/A" (sin caídas lógicas en cliente) | ✓ Exitoso | Media | Workout | [PR #30](https://github.com/Tabanos-Team/workout-cool/pull/30) | Renderiza "N/A" de forma segura |
| 41 | AVL-11 | Duración Total Workout Session | Validar sumatoria de tiempos de series en la sesión | Cálculo de la duración total del entrenamiento | **Sets:** [{valuesSec: [30]}, {valuesSec: [45]}] | 1. Solicitar duración total. | Devolver exactamente 75 segundos e ignorar las series incompletas | ✓ Exitoso | Media | Workout | [PR #30](https://github.com/Tabanos-Team/workout-cool/pull/30) | Retorna sumatoria de tiempo exacta de 75s |

---

#### Tabla de Decisión de Caja Negra (Acceso al Entrenamiento) - Oscar Chilo

| Condiciones (Entradas) / Acciones (Salidas) | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Condiciones** | | | | | | | | |
| ¿Usuario está autenticado? | No | Sí | Sí | Sí | Sí | Sí | Sí | Sí |
| ¿Ban vigente o permanente activo? | - | Sí | No | No | No | No | No | No |
| ¿Rol del usuario es Administrador? | - | - | Sí | No | No | No | No | No |
| ¿Usuario tiene membresía Premium activa? | - | - | - | Sí | Sí | No | No | No |
| ¿La sesión seleccionada requiere Premium? | - | - | - | Sí | No | Sí | No | Sí (Admin)|
| **Acciones / Resultados** | | | | | | | | |
| **Resultado:** Acceso Permitido | | | X | X | X | | X | |
| **Resultado:** Redirección a Login (B) | X | | | | | | | |
| **Resultado:** Bloqueo de Cuenta (C) | | X | | | | | | |
| **Resultado:** Redirección a Premium (D) | | | | | | X | | X |
| **Estado de la Prueba (Status)** | **OK** | **OK** | **OK** | **OK** | **OK** | **OK** | **OK** | **OK** |
| #ID Caso de Prueba Asociado | PE-12 | AVL-08, AVL-09 | PE-17 | PE-13 | PE-15 | PE-12 | PE-16 | PE-12 |



## 7. Pruebas Funcionales: Herramientas de Cálculo

### 7.1 Calculador de IMC (Body Mass Index)

#### 7.1.1 Casos de Prueba - Sistema Métrico (Metric)
- **MT-01 (Normal):** Altura: 170cm, Peso: 70kg → IMC: 24.2. Rango ideal: 53.5 - 72.0 kg. (✓ Exitoso)
- **MT-02 (Normal Bajo):** Altura: 160cm, Peso: 48kg → IMC: 18.8. (✓ Exitoso)
- **MT-03 (Obeso Clase I):** Altura: 180cm, Peso: 130kg → IMC: 40.1. (✓ Exitoso)
- **MT-04 (Normal):** Altura: 165cm, Peso: 55kg → IMC: 20.2. (✓ Exitoso)
- **MT-05 (Bajo Peso):** Altura: 175cm, Peso: 45kg → IMC: 14.7. (✓ Exitoso)

**Casos Límite y de Entrada Inválida:**
- **MT-BV01 (Frontera delgadez):** Altura: 170cm, Peso: 50.0kg → IMC: 17.2 (Bajo Peso). (✓ Exitoso)
- **MT-BV02 (Límite normalidad):** Altura: 170cm, Peso: 72.2kg → IMC: 24.9 (Peso Normal). (✓ Exitoso)
- **MT-BV03 (Frontera sobrepeso):** Altura: 170cm, Peso: 72.3kg → IMC: 25.0 (Sobrepeso). (✓ Exitoso)
- **MT-INV01 (Altura muy baja):** Altura: 49cm → Error: Altura debe estar entre 50 y 300 cm. (✓ Rechazado)
- **MT-INV02 (Peso muy alto):** Peso: 501kg → Error: Peso debe estar entre 30 y 500 kg. (✓ Rechazado)
- **MT-INV03 (Texto no numérico):** Altura: "abc" → Error de tipo de datos. (✓ Rechazado)

#### 7.1.2 Casos de Prueba - Sistema Imperial (Imperial)
- **IM-01 (Normal):** Altura: 5.58ft (67in), Peso: 154lbs → IMC: 24.2. (✓ Exitoso)
- **IM-02 (Bajo Peso):** Altura: 5.74ft (69in), Peso: 99lbs → IMC: 14.7. (✓ Exitoso)

---

### 7.2 Calculador de Zonas de Frecuencia Cardíaca
**Propósito:** Validar el cálculo de las 5 zonas de frecuencia cardíaca basado en la edad (`FCM = 220 - edad`).

#### 7.2.1 Casos de Prueba - Cálculo de Zonas
- **HZ-01 (Edad 30 → FCM: 190):**
  - Warm Up (60%): 114 bpm (Rango: 95-114 bpm)
  - Fat Burn (70%): 133 bpm (Rango: 114-133 bpm)
  - Aerobic (80%): 152 bpm (Rango: 133-152 bpm)
  - Anaerobic (90%): 171 bpm (Rango: 152-171 bpm)
  - VO2 Max (100%): 190 bpm (Rango: 171-190 bpm) (✓ Exitoso)

#### 7.2.2 Casos Límite y de Entrada Inválida
- **HZ-BV01 (Edad Mínima 1 año):** FCM: 219. VO2 Max: 219 bpm. (✓ Exitoso)
- **HZ-BV02 (Edad Máxima 120 años):** FCM: 100. VO2 Max: 100 bpm. (✓ Exitoso)
- **HZ-INV01 (Edad cero):** Edad: 0 → Error: Edad debe estar entre 1 y 120 años. (✓ Rechazado)
- **HZ-INV02 (Edad negativa):** Edad: -30 → Error. (✓ Rechazado)

#### 7.2.3 Renderización y Visualización (Completado)

| Aspecto | Verificación | Resultado Esperado | Estado |
|--------|---|---|:---:|
| Ícono de zona | Cada zona con ícono específico | ✓ Visible | OK |
| Descripción | Texto descriptivo por zona | ✓ Legible | OK |
| Barra visual | Barra de progreso coloreada por zona | ✓ Visible | OK |
| Porcentaje | Muestra % de FCM (60%, 70%, 80%, 90%, 100%) | ✓ Correcto | OK |
| Rango BPM | Muestra "min-max bpm" en cada zona | ✓ Correcto | OK |
| Orden de zonas | Orden ascendente por intensidad | ✓ Correcto | OK |

---

### 7.3 Calculador de Calorías (Metabolismo Basal y Gasto Energético)

**Propósito:** Validar que la herramienta del calculador de calorías (ubicada en [calorie-calculator.utils.ts](file:///d:/2026-A/TEORIA/PS/hito2/workout-cool/app/%5Blocale%5D/%28app%29/tools/calorie-calculator/calorie-calculator.utils.ts)) calcule correctamente la Tasa Metabólica Basal (BMR) usando la ecuación de **Mifflin-St Jeor**, el Gasto Energético Diario Total (TDEE) a partir de los niveles de actividad, y la distribución sugerida de macronutrientes.

#### 7.3.1 Fórmulas Aplicadas
- **BMR Hombres:** $10 \times \text{peso (kg)} + 6.25 \times \text{altura (cm)} - 5 \times \text{edad (años)} + 5$
- **BMR Mujeres:** $10 \times \text{peso (kg)} + 6.25 \times \text{altura (cm)} - 5 \times \text{edad (años)} - 161$
- **TDEE:** $\text{BMR} \times \text{Multiplicador de Actividad}$
  - *Sedentario:* 1.2 | *Ligero:* 1.375 | *Moderado:* 1.55 | *Activo:* 1.725 | *Muy Activo:* 1.9
- **Macros sugeridas (Balanceado 30% Prot / 40% Carb / 30% Grasas):**
  - *Proteínas/Carbohidratos:* 4 kcal por gramo.
  - *Grasas:* 9 kcal por gramo.
- **Calorías mínimas por seguridad:** 1200 kcal diarios.

#### 7.3.2 Casos de Prueba - Calculador de Calorías

| Caso # | Datos de Entrada | BMR Esp. | TDEE Esp. | Objetivo (Ajuste) | Calorías Objetivo | Macros Sugeridas (P / C / G) | Resultado |
|--------|------------------|:---:|:---:|---|:---:|:---:|:---:|
| CC-01 | Hombre, 30 años, 180cm, 80kg, Actividad Moderada | 1780 | 2759 | Mantenimiento (0) | 2759 kcal | 207g Prot / 276g Carb / 92g Grasa | ✓ Exitoso |
| CC-02 | Mujer, 25 años, 165cm, 60kg, Sedentaria | 1345 | 1614 | Perder peso lento (-500) | 1200 kcal (Mínimo Seguro) | 90g Prot / 120g Carb / 40g Grasa | ✓ Exitoso |
| CC-03 | Hombre, 40 años, 175cm, 90kg, Actividad Ligera | 1819 | 2501 | Perder peso rápido (-1000) | 1501 kcal | 113g Prot / 150g Carb / 50g Grasa | ✓ Exitoso |
| CC-04 | Mujer, 35 años, 170cm, 65kg, Activa | 1419 | 2447 | Ganar peso lento (+500) | 2947 kcal | 221g Prot / 295g Carb / 98g Grasa | ✓ Exitoso |

**Casos Límite y Restricciones (Boundary Value Analysis):**
- **CC-BV01 (Límite inferior de calorías):** Mujer, 50 años, 150cm, 45kg, Sedentaria, Objetivo: Perder rápido (-1000). BMR Calculado: 1044 kcal. TDEE: 1253 kcal. Ajuste -1000 daría 253 kcal. El calculador debe forzar el umbral de seguridad de **1200 kcal** diarios. (✓ Exitoso)
- **CC-INV01 (Edad inválida):** Edad: -5 → Error en validación de entrada de formulario. (✓ CV)
- **CC-INV02 (Valores vacíos):** Peso: "" → El formulario de cálculo solicita completar todos los campos obligatorios antes de procesar. (✓ CV)

---

## 8. Conclusiones y Recomendaciones

1. **Robustez del Sistema de Pruebas:** La ejecución de **402 pruebas unitarias y de componentes** con una cobertura de statements superior al **94%** indica que la lógica central y los elementos clave de la interfaz de usuario de Workout Cool están altamente protegidos contra regresiones.
2. **Importancia del Testeo de Componentes de UI:** La inclusión de 273 casos de prueba específicos en la carpeta `src/components/ui/` garantiza que componentes críticos como modales (Dialogs), menús desplegables (Selects/Dropdowns) y alertas mantengan su accesibilidad (cumpliendo pautas ARIA de Radix) y propaguen correctamente estilos y eventos interactivos.
3. **Observación sobre Validación en Esquemas:** Se recomienda agregar en futuros sprints restricciones de longitud mínima en campos de texto de usuario (como `firstName` y `lastName`) dentro de `signUpSchema` para evitar registros de cuentas con nombres vacíos o de un solo carácter, mejorando la integridad de datos desde la entrada.
4. **Validación del Módulo de Utilidades:** Las calculadoras (IMC, Frecuencia Cardíaca y Calorías) están implementadas con lógica puramente funcional e inmutable, lo que facilita su mantenimiento y asegura que los resultados de salud y entrenamiento mostrados a los usuarios finales sean consistentes y matemáticamente precisos.
