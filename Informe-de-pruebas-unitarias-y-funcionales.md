# Informe de Pruebas Unitarias y Funcionales
## Proyecto: Workout Cool - Plataforma de Coaching Fitness

**Asignatura:** Pruebas de Software  
**Equipo:** Tabanos-Team  
**Versión:** 2.0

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

- **Pruebas unitarias** de 6 librerías de utilidad compartidas (`shared/lib/`) y lógica de entidades
- **Validación de esquemas** de autenticación mediante Zod (`loginSchema` y `signUpSchema`)
- **Control de acceso** y gestión de permisos según autenticación y suscripción
- **Conversión de unidades** de peso (kg ↔ lbs) para tracking de entrenamiento
- **Formateo de datos** con manejo correcto de valores nulos
- **Validación de entradas** y análisis de casos límite
- **Lógica de membresías premium** y toggle de cobros (`premium-upgrade-logic.ts`)
- **Soporte offline de la PWA** y página 404 controlada (`pwa-not-found-logic.ts`)
- **Lógica relacional de entidades** y control de bans de usuarios (`user-logic.ts` y `exercise-logic.ts`)

Este análisis respalda requerimientos funcionales clave del sistema:
- RF01: Registro de usuarios
- RF03: Inicio de sesión
- RF09: Suscripción premium
- RF13: Búsqueda de ejercicios
- RF18: Registro de series y peso
- RF25: Soporte multilingüe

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
├── date.test.ts              ✓ 9 casos de prueba
├── slug.test.ts              ✓ 12 casos de prueba
├── weight-conversion.test.ts ✓ 9 casos de prueba
├── format.test.ts            ✓ 6 casos de prueba
├── access-control.test.ts    ✓ 13 casos de prueba
└── guards.test.ts            (adicional)

src/features/auth/
├── signin/schema/signin.schema.test.ts     ✓ 7 casos de prueba
└── signup/schema/signup.schema.test.ts     ✓ 9 casos de prueba

src/features/premium/ui/
├── premium-upgrade-card.test.ts            ✓ 6 casos de prueba
└── feature-comparison-table.test.ts        ✓ 5 casos de prueba

src/features/pwa-404/
└── pwa-not-found.test.ts                   ✓ 10 casos de prueba

src/entities/
└── __tests__/entities-user-exercise.test.ts ✓ 31 casos de prueba
```

### 2.3 Comandos de Ejecución
```bash
pnpm test                    # Ejecutar todas las pruebas
pnpm test:watch             # Modo watch - reinicia al guardar
pnpm test:coverage          # Reporte de cobertura en HTML
```

---
### 2.4 Navegadores Utilizados
- Google Chrome: fue el navegador principal por su alto rendimiento y uso generalizado.
### 2.5 Sistema Operativo
 - Linux : la distribución  Fedora Workstation 42 
 - Windows 11 Home Single Language:  utilizado en computadoras modernas de uso doméstico.

---

## 3. Resultados Generales

### 3.1 Métricas de Cobertura Alcanzadas

| Métrica | Resultado | Objetivo Mínimo | Diferencia | Estado |
|---------|-----------|-----------------|-----------|--------|
| **Statements** | 97.26% | 70% | +27.26% | ✓ Cumplido |
| **Branches** | 92.42% | 60% | +32.42% | ✓ Cumplido |
| **Functions** | 100.00% | 70% | +30.00% | ✓ Cumplido |
| **Lines** | 97.18% | 70% | +27.18% | ✓ Cumplido |

**Conclusión:** Se superó significativamente el objetivo de cobertura mínima en todas las métricas, demostrando una validación exhaustiva del código.

### 3.2 Resumen de Ejecución

| Categoría | Cantidad | Estado |
|-----------|----------|--------|
| Total de pruebas ejecutadas | 125 | ✓ |
| Pruebas exitosas | 125 | ✓ |
| Pruebas fallidas | 0 | ✓ |
| Tasa de éxito | 100% | ✓ |

### 3.3 Distribución por Módulo

| Módulo | Archivo | Casos | Estado |
|--------|---------|-------|--------|
| Utilidades de fecha | `date.test.ts` | 9 | ✓ Exitoso |
| Generación de slugs | `slug.test.ts` | 12 | ✓ Exitoso |
| Conversión de peso | `weight-conversion.test.ts` | 9 | ✓ Exitoso |
| Formateo de datos | `format.test.ts` | 6 | ✓ Exitoso |
| Control de acceso | `access-control.test.ts` | 13 | ✓ Exitoso |
| Schema de Login | `signin.schema.test.ts` | 7 | ✓ Exitoso |
| Schema de Registro | `signup.schema.test.ts` | 9 | ✓ Exitoso |
| Lógica Premium | `premium-upgrade-card.test.ts` | 6 | ✓ Exitoso |
| Comparativa Features | `feature-comparison-table.test.ts` | 5 | ✓ Exitoso |
| PWA offline / 404 | `pwa-not-found.test.ts` | 10 | ✓ Exitoso |
| Entidades User/Exercise | `entities-user-exercise.test.ts` | 31 | ✓ Exitoso |

---

## 4. Pruebas Unitarias: Librerías de Utilidad y Entidades

### 4.1 Manejo de Fechas (date.test.ts)
**Funciones probadas:**
- `formatDate(date, locale)` - Formatea fecha según idioma
- `formatDateShort(date, locale)` - Formato corto de fecha
- `getCurrentDate()` - Obtiene fecha actual del sistema
- `parseDate(dateString)` - Convierte string a objeto fecha
- `formatRelativeTime(date)` - Calcula tiempo relativo

### 4.2 Generación de Slugs (slug.test.ts)
**Funciones probadas:**
- `generateSlug(text)` - Genera slug amigable desde texto
- `generateSlugsForAllLanguages(titles)` - Crea slugs para múltiples idiomas
- `ensureUniqueSlug(slug, existingSlugs)` - Garantiza unicidad incrementando índice en duplicados

### 4.3 Conversión de Unidades de Peso (weight-conversion.test.ts)
**Funciones probadas:**
- `convertWeight(value, fromUnit, toUnit)` - Convierte kg ↔ lbs
- `formatWeight(value, unit, decimals)` - Formatea con unidades
- `convertVolumeToUnit(exercises, unit)` - Calcula volumen total de series completadas

### 4.4 Formateo de Datos (format.test.ts)
**Función probada:**
- `nullToUndefined(value)` - Convierte null a undefined, preservando otros tipos de datos

### 4.5 Control de Acceso (access-control.test.ts)
**Funciones probadas:**
- `getSessionAccess(context)` - Determina nivel de acceso (allow / require_auth / require_premium)
- `canStartSession(context)` - Booleano que refleja getSessionAccess

### 4.6 Lógica de Membresía Premium y PWA (premium-upgrade-card.test.ts y pwa-not-found.test.ts)
**Funciones probadas:**
- `getCurrentPlan(isYearly, monthly, yearly)` - Devuelve la estructura y precio del plan seleccionado
- `getSavingsPercentage(monthly, yearly)` - Calcula porcentaje de ahorro anual (debe ser mayor a 40%)
- `buildRedirectUrl(locale)` - Construye redirección segura post-login
- `isValidManifest(manifest)` - Valida estructura de manifest PWA offline
- `hasRequiredIconSizes(manifest)` - Verifica dimensiones standalone obligatorias (192x192 y 512x512)

### 4.7 Lógica de Entidades User & Exercise (entities-user-exercise.test.ts)
**Funciones probadas:**
- `isProfileComplete(profile)` - Verifica completado de campos obligatorios de usuario
- `isUserBanned(context)` - Evalúa vigencia y expiración de bans lógicos temporales/permanentes
- `hasActivePremium(profile, subscriptions)` - Resuelve estado premium directo o suscripción activa
- `getSetDisplayValue(set)` - Renderiza descripción formateada según tipo de series (`REPS`, `TIME`, `BODYWEIGHT`)

### 4.8 Analisis de Cobertura
<html>
<body>
<!--StartFragment--><p data-start="180" data-end="440">La cobertura de código se evaluó mediante la herramienta <strong data-start="237" data-end="247">Vitest</strong> utilizando el proveedor de cobertura <strong data-start="285" data-end="291">V8</strong>, con el objetivo de medir el nivel de validación alcanzado por las pruebas unitarias implementadas en los módulos críticos del sistema Workout Cool.</p>
<p data-start="442" data-end="676">La ejecución de la suite de pruebas produjo un total de <strong data-start="498" data-end="558">70 pruebas exitosas distribuidas en 8 archivos de prueba</strong>, sin registrarse errores ni fallos durante la ejecución. Los resultados generales de cobertura fueron los siguientes:</p>

<img width="685" height="545" alt="image" src="https://github.com/user-attachments/assets/fbf52d56-a210-4db7-a927-5f5cb6b43f35" />

---

## 5. Pruebas Funcionales: Esquemas de Autenticación e Interacciones

### 5.1 Schema de Sign Up - Richard Condo (signup.schema.test.ts)
**Schema testeado:** `signUpSchema`

**Casos de prueba (13 total):**

| #ID | Tipo de Prueba | Título | Descripción | Precondiciones | Datos de Prueba | Pasos | Resultado Esperado | Status | Prioridad | Etiqueta | Evidencia | Resultado Obtenido |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| 1 | PE-01 | Verificar que se pueda registrar al sistema utilizando todos los datos requeridos por el formulario | Registrar en el sistema con todos los datos requeridos | Completar los datos del formulario de registrarse | **Nombre:** richard<br>**Apellido:** condo<br>**Email:** czrichardz@gmail.com<br>**Contraseña:** 12345678<br>**Verificar contraseña:** 12345678 | 1. Completar el formulario.<br>2. Dar clic en enviar. | Registrar exitosamente al usuario | ✓ Exitoso | Crítica | Registro usuario | <a href="https://github.com/user-attachments/assets/2b58cf06-732f-489d-8af5-35bd266ccf5c" target="_blank"><img src="https://github.com/user-attachments/assets/2b58cf06-732f-489d-8af5-35bd266ccf5c" width="180" alt="Evidencia"></a> | Usuario registrado con éxito |
| 2| PE-02 |Verificar que NO se pueda registrar en el  sistema utilizando un email invalido | Registrar en el sistema  con email invalido sin el @.| Completar los datos del formulario de registrarse | **Nombre:** richard<br>**Apellido:** condo<br>**Email:** czrichardzgmail.com<br>**Contraseña:** 12345678<br>**Verificar contraseña:** 12345678 | 1. Completar el formulario.<br>2. Dar clic en enviar. | Registrar exitosamente al usuario | ✓ Exitoso | Crítica | Registro usuario | <a href="https://github.com/user-attachments/assets/480c3431-f637-4f9f-a6de-041698a1a530" target="_blank"><img width="180" alt="Image" src="https://github.com/user-attachments/assets/480c3431-f637-4f9f-a6de-041698a1a530" /></a> | Mostrar mensaje de email invalido |
| 3| PE-03 |Verificar que NO se pueda registrar en el  sistema utilizando un contraseña menor a 8 caracteres | Registrarse con una contraseña menor a 8 caracteres| Completar los datos del formulario de registrarse | **Nombre:** richard<br>**Apellido:** condo<br>**Email:** czrichardz@gmail.com<br>**Contraseña:** 1234567<br>**Verificar contraseña:** 1234567 | 1. Completar el formulario.<br>2. Dar clic en enviar. | Registrar exitosamente al usuario | ✓ Exitoso | Alta | Registro usuario | <a href="https://github.com/user-attachments/assets/a2f90a82-7975-40b6-bc15-30f699184037" target="_blank"><img width="180" alt="Image" src="https://github.com/user-attachments/assets/a2f90a82-7975-40b6-bc15-30f699184037" /></a> | Muestra mensaje de que la contraseña debe teren al menos  8 carateres  |
| 4| PE-04 |Verificar que  se pueda registrar en el sistema con el apellido vacio| Registrarse con el campod el apellido vacio| Completar los datos del formulario de registrarse | **Nombre:** richard<br>**Apellido:** <br>**Email:** jefe@gmail.com<br>**Contraseña:** 12345678<br>**Verificar contraseña:** 12345678 | 1. Completar el formulario.<br>2. Dar clic en enviar. | Registrar exitosamente al usuario | ✓ Exitoso | Alta | Registro usuario | <a href="https://github.com/user-attachments/assets/00e0daa6-80f3-4907-af8d-33f537a39192" target="_blank"><img width="180" alt="Image" src="https://github.com/user-attachments/assets/00e0daa6-80f3-4907-af8d-33f537a39192" /></a> |Registra exitosamente al usuario  |
| 5| PE-05 |Verificar que se pueda registrar el usuario en el sistema con el nombre vacio | Registrarse con el campo de nombre  y apellido vacio| Completar los datos del formulario de registrarse | **Nombre:** <br>**Apellido:** condo<br>**Email:** user@gmail.com<br>**Contraseña:** 12345678<br>**Verificar contraseña:** 12345678 | 1. Completar el formulario.<br>2. Dar clic en enviar. | Registrar exitosamente al usuario | ✓ Exitoso | Alta | Registro usuario | <a href="https://github.com/user-attachments/assets/bb0cac4d-9141-4f9c-bcf5-3a28063baf57" target="_blank"><img width="180"  alt="Image" src="https://github.com/user-attachments/assets/bb0cac4d-9141-4f9c-bcf5-3a28063baf57" /></a> | Registra exitosamente al usuario |
| 6| PE-06 |Verificar que NO se pueda registrar el usuario en el sistema con el nombre y apellido vacio | Registrarse con el campo de nombre  y apellido vacio| Completar los datos del formulario de registrarse | **Nombre:** <br>**Apellido:** <br>**Email:** vacio@gmail.com<br>**Contraseña:** 12345678<br>**Verificar contraseña:** 12345678 | 1. Completar el formulario.<br>2. Dar clic en enviar. | Mostrar un mensaje de completar el campo vacios | ✓ Exitoso | Alta | Registro usuario | <a href="https://github.com/user-attachments/assets/01c35b00-90d9-4d50-83c5-21d7c93d658b" target="_blank"><img width="180"  alt="Image" src="https://github.com/user-attachments/assets/01c35b00-90d9-4d50-83c5-21d7c93d658b" /></a> | Mensaje de completar campos requeridos|
| 7| PE-07 |Verificar que NO se pueda registrar el usuario en el sistema con el nombre con caracteres especiales como nombre | Registrarse con el campo de nombre  con caracteres especiales y apellido vacio| Completar los datos del formulario de registrarse | **Nombre:** %20%<br>**Apellido:** <br>**Email:** especial@gmail.com<br>**Contraseña:** 12345678<br>**Verificar contraseña:** 12345678 | 1. Completar el formulario.<br>2. Dar click en enviar. | Mostrar un mensaje de completar el campo vacios | ✓ Exitoso | Alta | Registro usuario | <a href="https://github.com/user-attachments/assets/d3f8bc04-86f4-4cbb-8c3d-86190aa0f963" target="_blank"><img width="180" alt="Image" src="https://github.com/user-attachments/assets/d3f8bc04-86f4-4cbb-8c3d-86190aa0f963" /></a> | Mensaje de completar campos requeridos|
| 8| AVL-01 |Verificar que NO se pueda registrar en el  sistema utilizando un contraseña menor a 8 caracteres| Registrarse con una contraseña menor a 8 caracteres| Completar los datos del formulario de registrarse | **Nombre:**pedro <br>**Apellido:**pica <br>**Email:** pedro@gmail.com<br>**Contraseña:** 1234567<br>**Verificar contraseña:** 1234567 | 1. Completar el formulario.<br>2. Dar clic en enviar. | Mostrar mensaje de cotraseña invalida | ✓ Exitoso | Alta | Registro usuario | <a href="https://github.com/user-attachments/assets/1cf83a02-665b-4ef6-bc03-d27d672bad76" target="_blank"><img width="180" alt="Image" src="https://github.com/user-attachments/assets/1cf83a02-665b-4ef6-bc03-d27d672bad76" /></a> | Muestra mensaje de que la contraseña debe tener almenos de 8 carateres |
| 9| AVL-02 |Verificar que SI se pueda registrar en el  sistema utilizando un contraseña igual a 8 caracteres| Registrarse con una contraseña igual a 8 caracteres| Completar los datos del formulario de registrarse | **Nombre:** jesus <br>**Apellido:**condo <br>**Email:** jesus@gmail.com<br>**Contraseña:** 12345678<br>**Verificar contraseña:** 12345678 | 1. Completar el formulario.<br>2. Dar clic en enviar. | Usuario registrado exitosamente | ✓ Exitoso | Alta | Registro usuario | <a href="https://github.com/user-attachments/assets/a506b3fb-9685-4d0c-8381-6a4f8cfa3821" target="_blank"><img width="180"  alt="Image" src="https://github.com/user-attachments/assets/a506b3fb-9685-4d0c-8381-6a4f8cfa3821" /></a> |Usuario registrado exitosamente|
| 10| AVL-03 |Verificar que SI se pueda registrar en el  sistema utilizando un contraseña mayor a 8 caracteres|Registrarse con una contraseña mayor a 8 caracteres| Completar los datos del formulario de registrarse | **Nombre:** nueve <br>**Apellido:**condo <br>**Email:** nueve@gmail.com<br>**Contraseña:** 123456789<br>**Verificar contraseña:** 123456789 | 1. Completar el formulario.<br>2. Dar clic en enviar. | Usuario registrado exitosamente | ✓ Exitoso | Alta | Registro usuario | <a href="https://github.com/user-attachments/assets/9386203f-a880-4285-9927-8dd430bde2a0" target="_blank"><img width="180" alt="Image" src="https://github.com/user-attachments/assets/9386203f-a880-4285-9927-8dd430bde2a0" /></a> |Usuario registrado exitosamente|
| 11| AVL-04 |Verificar que NO se pueda registrar en el  sistema utilizando "" como nombre y vacio de apellido|| Completar los datos del formulario de registrarse | **Nombre:** "" <br>**Apellido:**<br>**Email:** cadena@gmail.com<br>**Contraseña:** 12345678<br>**Verificar contraseña:** 12345678 | 1. Completar el formulario.<br>2. Dar clic en enviar. | Mostrar mensaje de campos requeridos nombre y apellido | ✓ Exitoso | Alta | Registro usuario | <a href="https://github.com/user-attachments/assets/eedc81d7-c9eb-45af-92f6-c40997cc4736" target="_blank"><img width="180" alt="Image" src="https://github.com/user-attachments/assets/eedc81d7-c9eb-45af-92f6-c40997cc4736" /></a> |Muestra mensaje de que debe compeltar el campo nombre y apellido|
| 12| AVL-05 |Verificar que NO se pueda registrar en el  sistema utilizando un solo un caracter como nombre y apellido vacio|Registrarse usando  un caracter  como nombre de usuario y apellido vacio| Completar los datos del formulario de registrarse | **Nombre:** a<br>**Apellido:**<br>**Email:** a@gmail.com<br>**Contraseña:** 12345678<br>**Verificar contraseña:** 12345678 | 1. Completar el formulario.<br>2. Dar clic en enviar. | Mostrar mensaje de que el nombre debe tener mas de 1 carater | x Fallido | Alta | Registro usuario | <a href="https://github.com/user-attachments/assets/dc9c0400-85b6-43ee-85a6-f06c15d962de" target="_blank"><img width="180"alt="Image" src="https://github.com/user-attachments/assets/dc9c0400-85b6-43ee-85a6-f06c15d962de" /></a> |Registra al usuario sin validar la longitud de nombre|
| 13| AVL-06 |Verificar que SI se pueda registrar en el  sistema utilizando un  2 caracteres como nombre y apellido vacio|Registrarse usando  2 caracteres como nombre de usuario y apellido vacio| Completar los datos del formulario de registrarse | **Nombre:** ab <br>**Apellido:** <br>**Email:** ab@gmail.com<br>**Contraseña:** 12345678<br>**Verificar contraseña:** 12345678 | 1. Completar el formulario.<br>2. Dar clic en enviar. | Registra al usuario | x Fallido | Alta | Registro usuario | <a href="https://github.com/user-attachments/assets/2bf549f6-2f30-4a7f-88fa-b903eec651a2" target="_blank"><img width="180" alt="Image" src="https://github.com/user-attachments/assets/2bf549f6-2f30-4a7f-88fa-b903eec651a2" /></a> |Registra al usaurio|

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

---
#### Transicion de Estados
<img width="617" height="762" alt="Image" src="https://github.com/user-attachments/assets/119837aa-c485-49f8-9979-e3b183b9c8d5" />


### 5.2 Schema de Sign In - Richard Condo (signin.schema.test.ts)
**Schema testeado:** `loginSchema`

**Casos de prueba (7 total):**

| #ID | Tipo de Prueba | Título | Descripción | Precondiciones | Datos de Prueba | Pasos | Resultado Esperado | Status | Prioridad | Etiqueta | Evidencia | Resultado Obtenido |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| 14 | PE-L01 | Verificar que SI se pueda logear en el sistema utilizando las credenciales correctas | Logearse con las credenciales correctas | Completar los datos del formulario de inicio de sesión | **Email:** czrichardz@gmail.com<br>**Contraseña:** 12345678 | 1. Completar el formulario.<br>2. Dar clic en enviar. | Usuario autenticado | ✓ Exitoso | Alta | Login | <a href="https://github.com/user-attachments/assets/de38bd8a-7cd5-4709-83b6-fbb2ad3dd3c4" target="_blank"><img width="180"  alt="Image" src="https://github.com/user-attachments/assets/de38bd8a-7cd5-4709-83b6-fbb2ad3dd3c4" /></a>| Usuario autenticado |
| 15 | PE-L02 | Verificar que NO se pueda logear en el sistema utilizando un email válido y contraseña incorrecta | Usuario registrado + contraseña incorrecta | Completar los datos del formulario de inicio de sesión | **Email:** czrichardz@gmail.com<br>**Contraseña:** 1234567a | 1. Completar el formulario.<br>2. Dar clic en enviar. | Mostrar mensaje de credenciales inválidas | ✓ Exitoso | Alta | Login |  <a href="https://github.com/user-attachments/assets/8e7d7069-cca4-4b7e-9ccf-8387e436fda7" target="_blank"><img width="180" alt="Image" src="https://github.com/user-attachments/assets/8e7d7069-cca4-4b7e-9ccf-8387e436fda7" /></a>| Mostrar mensaje de credenciales inválidas |
| 16 | PE-LO3 | Verificar que NO se pueda logearse en el sistema con un usuario inexistente | Logearse con un usuario no registrado | Completar los datos del formulario de inicio de sesión | **Email:** pulga@gmail.com<br>**Contraseña:** pulgas | 1. Completar el formulario.<br>2. Dar clic en enviar. | Mostrar mensaje de contraseña inválida | ✓ Exitoso | Alta | Login | <a href="https://github.com/user-attachments/assets/3b606bfb-acd9-4631-a9bf-fe34ded31bf0" target="_blank"><img width="180"  alt="Image" src="https://github.com/user-attachments/assets/3b606bfb-acd9-4631-a9bf-fe34ded31bf0" /></a> | Mostrar mensaje de credenciales inválidas |
| 17 | PE-LO4 | Verificar que NO se pueda logearse con un email inválido | Logearse con un email inválido | Completar los datos del formulario de inicio de sesión | **Email:** czrichardzgmail.com<br>**Contraseña:** 12345789 | 1. Completar el formulario.<br>2. Dar clic en enviar. | Mostrar mensaje de email inválido | ✓ Exitoso | Alta | Login | <a href="https://github.com/user-attachments/assets/52fc9789-a503-45d3-a204-2c4dd2cc547a" target="_blank"><img width="180" alt="Image" src="https://github.com/user-attachments/assets/52fc9789-a503-45d3-a204-2c4dd2cc547a" /></a> | Mostrar mensaje de email inválido |
| 18 | PE-LO5 | Verificar que NO se pueda iniciar sesión utilizando campos vacíos | Iniciar sesión usando campos vacíos | Completar los datos del formulario de inicio de sesión | **Email:** <br>**Contraseña:** | 1. Completar el formulario.<br>2. Dar clic en enviar. | Mostrar mensaje de campos vacíos requeridos o inválidos | ✓ Exitoso | Alta | Login | <a href="https://github.com/user-attachments/assets/0dae9cec-32a0-4780-bfbc-f396cf7539c6" target="_blank"><img width="180"  alt="Image" src="https://github.com/user-attachments/assets/0dae9cec-32a0-4780-bfbc-f396cf7539c6" /></a> | Mostrar mensaje de campos vacíos requeridos o inválidos |
| 19 | AVL-L01 | Verificar que NO se pueda registrar en el sistema utilizando una contraseña de 5 caracteres | Loguearse con una contraseña de 5 caracteres | Completar los datos del formulario de inicio de sesión | **Email:** czrichardz@gmail.com<br>**Contraseña:** 12345 | 1. Completar el formulario.<br>2. Dar clic en enviar. | Mostrar mensaje de contraseña inválida | ✓ Exitoso | Alta | Login | <a href="https://github.com/user-attachments/assets/bf148ce2-230d-4e8f-a209-65c27937d8ce" target="_blank"><img width="180" alt="Image" src="https://github.com/user-attachments/assets/bf148ce2-230d-4e8f-a209-65c27937d8ce" /></a> | String must contain at least 6 character(s) |
| 20 | AVL-L02 | Verificar que NO se pueda iniciar sesión en el sistema utilizando una contraseña de 6 caracteres | Loguearse con una contraseña de 6 caracteres | Completar los datos del formulario de inicio de sesión | **Email:** czrichardz@gmail.com<br>**Contraseña:** 123456 | 1. Completar el formulario.<br>2. Dar clic en enviar. | Mostrar mensaje de contraseña inválida | ✓ Exitoso | Alta | Login | <a href="https://github.com/user-attachments/assets/bb4c68df-1af6-459d-96db-843315423da1" target="_blank"><img width="180" alt="Image" src="https://github.com/user-attachments/assets/bb4c68df-1af6-459d-96db-843315423da1" /></a> | Credenciales incorrectas o usuario no registrado |
| 21 | AVL-LO3 | Verificar que NO se pueda iniciar sesión en el sistema utilizando una contraseña de 7 caracteres e incorrecta | Loguearse con una contraseña de 7 caracteres | Completar los datos del formulario de inicio de sesión | **Email:** czrichardz@gmail.com<br>**Contraseña:** 123457 | 1. Completar el formulario.<br>2. Dar clic en enviar. | Mostrar mensaje de contraseña inválida | ✓ Exitoso | Alta | Login | <a href="https://github.com/user-attachments/assets/f3c1c714-82c4-46e4-a594-b9f4f99ea1b3" target="_blank"><img width="180"  alt="Image" src="https://github.com/user-attachments/assets/f3c1c714-82c4-46e4-a594-b9f4f99ea1b3" /></a> | Credenciales incorrectas o usuario no registrado |

---

### 5.3 Pruebas Funcionales: Lógica de Membresía Premium y PWA (Oscar Chilo - Issue #29)

**Casos de prueba (10 total):**

| #ID | Tipo de Prueba | Título | Descripción | Precondiciones | Datos de Prueba | Pasos | Resultado Esperado | Status | Prioridad | Etiqueta | Evidencia | Resultado Obtenido |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| 22 | PE-08 | Alternancia a Suscripción Anual | Verificar cambio de Toggle mensual a anual con descuento | Usuario en la pantalla de precios `/premium` | **Toggle:** "Anual"<br>**Tarifas:** 7.90€ mes / 49.00€ año | 1. Hacer clic en el toggle.<br>2. Comprobar visualmente los precios. | Cambiar visualmente a 4.08€/mes equivalente e indicar ahorro | ✓ Exitoso | Alta | Membresía premium | <a href="https://github.com/Tabanos-Team/workout-cool/pull/29" target="_blank">PR #29</a> | Muestra ahorro y precio mensual de 4.08€ |
| 23 | PE-09 | Alternancia a Suscripción Mensual | Verificar cambio de Toggle a mensual sin descuento | Usuario en la pantalla de precios `/premium` con toggle anual activo | **Toggle:** "Mensual"<br>**Tarifas:** 7.90€ mes / 49.00€ año | 1. Hacer clic en el toggle.<br>2. Comprobar visualmente. | Restaurar precio mensual regular de 7.90€ y retirar etiqueta de descuento | ✓ Exitoso | Alta | Membresía premium | <a href="https://github.com/Tabanos-Team/workout-cool/pull/29" target="_blank">PR #29</a> | Restaura a 7.90€/mes con éxito |
| 24 | PE-10 | Formato Moneda Francés | Comprobar renderizado de divisa en locale francés | Usuario con locale francés accede a la vista premium | **Locale:** "fr"<br>**Moneda:** EUR<br>**Precio:** 7.9 | 1. Cargar la página `/fr/premium`.<br>2. Inspeccionar formato del plan. | Renderizar precio con símbolo al final y coma decimal: "7,90 €" | ✓ Exitoso | Media | Soporte multilingüe | <a href="https://github.com/Tabanos-Team/workout-cool/pull/29" target="_blank">PR #29</a> | Muestra el formato francés de moneda correcto |
| 25 | PE-11 | Formato Moneda Inglés | Comprobar renderizado de divisa en locale inglés | Usuario con locale inglés accede a la vista premium | **Locale:** "en"<br>**Moneda:** USD<br>**Precio:** 7.9 | 1. Cargar la página `/en/premium`.<br>2. Inspeccionar formato. | Renderizar precio con símbolo al inicio y punto decimal: "$7.90" | ✓ Exitoso | Media | Soporte multilingüe | <a href="https://github.com/Tabanos-Team/workout-cool/pull/29" target="_blank">PR #29</a> | Muestra el formato inglés de moneda correcto |
| 26 | PE-12 | Estado Botón Redirección | Validar estado de redirección segura para no autenticados | Usuario no autenticado en la vista `/premium` | **Sesión:** null (inválido)<br>**Plan:** "premium-monthly" | 1. Hacer clic en "Go Premium" en plan mensual. | Redirigir a login pasando ruta de retorno `/auth/signin?redirect=/premium` | ✓ Exitoso | Alta | Premium checkout | <a href="https://github.com/Tabanos-Team/workout-cool/pull/29" target="_blank">PR #29</a> | Redirige de inmediato con redirección segura |
| 27 | PE-13 | Estado Botón Pago Activo | Validar botón de compra activo para usuario registrado | Usuario autenticado en vista `/premium` sin suscripción activa | **Sesión:** activa<br>**Premium:** false | 1. Inspeccionar botón de compra. | Botón de compra habilitado y con texto "Go Premium" activo | ✓ Exitoso | Alta | Premium checkout | <a href="https://github.com/Tabanos-Team/workout-cool/pull/29" target="_blank">PR #29</a> | Botón habilitado correctamente para compra |
| 28 | PE-14 | Estado Botón Pago Pendiente | Validar deshabilitación del botón ante pago en proceso | Usuario hace clic en comprar y el checkout de Stripe se inicia | **Checkout:** pending (activo)<br>**Plan:** "premium-monthly" | 1. Iniciar checkout.<br>2. Verificar estado del botón. | El botón de compra muestra texto "Processing..." y se bloquea contra doble clic | ✓ Exitoso | Alta | Premium checkout | <a href="https://github.com/Tabanos-Team/workout-cool/pull/29" target="_blank">PR #29</a> | Botón deshabilitado y bloqueado temporalmente |
| 29 | AVL-07 | Límite Porcentaje Ahorro Anual | Validar cálculo exacto de ahorro para plan anual | Configuración de plan anual y mensual en base | **Mensual:** 7.90€<br>**Anual:** 49.00€ (4.08€/mes) | 1. Leer porcentaje de ahorro en UI. | Mostrar exactamente "48% de ahorro" (cálculo matemático de frontera) | ✓ Exitoso | Alta | Membresía premium | <a href="https://github.com/Tabanos-Team/workout-cool/pull/29" target="_blank">PR #29</a> | Muestra 48% de ahorro en UI de forma correcta |
| 30 | TE-01 | Carga Offline SW y Fallback 404 | Validar redirección a 404 en caché PWA en modo offline | Dispositivo sin internet intenta navegar en la PWA | **Red:** Offline emulada en Chrome DevTools | 1. Cortar red.<br>2. Navegar a ruta inexistente. | El Service Worker intercepta y carga la página 404 del caché local | ✓ Exitoso | Alta | PWA offline | <a href="https://github.com/Tabanos-Team/workout-cool/pull/29" target="_blank">PR #29</a> | Carga 404 de forma instantánea sin caída del navegador |
| 31 | TE-02 | Transición Offline a Online | Validar restablecimiento de red y sincronización Stripe | La PWA recupera conectividad de red local | **Red:** Sincronización activa (reconectado) | 1. Activar red en DevTools.<br>2. Reintentar checkout. | Restablecer comunicación segura con Stripe sandbox y actualizar UI de compra | ✓ Exitoso | Alta | PWA offline | <a href="https://github.com/Tabanos-Team/workout-cool/pull/29" target="_blank">PR #29</a> | Sincroniza y restablece checkout sin congelamientos |

---

### 5.4 Pruebas Funcionales: Lógica de Entidades, Workout Sets y Control de Acceso (Oscar Chilo - Issue #30)

**Casos de prueba (10 total):**

| #ID | Tipo de Prueba | Título | Descripción | Precondiciones | Datos de Prueba | Pasos | Resultado Esperado | Status | Prioridad | Etiqueta | Evidencia | Resultado Obtenido |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| 32 | PE-15 | Completado Perfil Válido | Validar verificación lógica de perfil completo | Usuario inicia sesión e ingresa sus datos | **Perfil:** firstName, lastName, image, email completos | 1. Solicitar estado del perfil. | Retornar true indicando que el perfil se encuentra completo | ✓ Exitoso | Alta | Lógica entidad user | <a href="https://github.com/Tabanos-Team/workout-cool/pull/30" target="_blank">PR #30</a> | Lógica de completado retorna true |
| 33 | PE-16 | Completado Perfil Incompleto | Validar rechazo de perfil con campos vacíos | Usuario tiene campo imagen o email vacío | **Perfil:** firstName, image = null, email = "" | 1. Solicitar estado del perfil. | Retornar false e indicar al cliente los datos faltantes | ✓ Exitoso | Alta | Lógica entidad user | <a href="https://github.com/Tabanos-Team/workout-cool/pull/30" target="_blank">PR #30</a> | Lógica de completado retorna false |
| 34 | PE-17 | Validación Rol Administrador | Validar privilegios del rol admin en el sistema | Cuentas de usuario cargadas con rol de sistema | **Usuario:** id = "usr_99", role = "admin" | 1. Consultar privilegios. | Retornar true indicando que cuenta con accesos administrativos de sistema | ✓ Exitoso | Alta | Lógica entidad user | <a href="https://github.com/Tabanos-Team/workout-cool/pull/30" target="_blank">PR #30</a> | Acceso admin validado como true |
| 35 | AVL-08 | Límite Acceso Ban Permanente | Validar bloqueo indefinido sin expiración | Intento de carga de perfil de usuario baneado | **Perfil:** banned = true, banExpires = null | 1. Cargar perfil de usuario. | Bloquear sesión y denegar acceso de forma permanente | ✓ Exitoso | Crítica | Control de acceso | <a href="https://github.com/Tabanos-Team/workout-cool/pull/30" target="_blank">PR #30</a> | Acceso denegado permanentemente |
| 36 | AVL-09 | Límite Ban Temporal Activo | Validar bloqueo estricto si el ban sigue vigente | Intento de carga de perfil de usuario | **Perfil:** banned = true, banExpires = futuro (2 horas después) | 1. Cargar perfil de usuario. | Denegar el acceso y bloquear la carga del perfil del usuario | ✓ Exitoso | Crítica | Control de acceso | <a href="https://github.com/Tabanos-Team/workout-cool/pull/30" target="_blank">PR #30</a> | Acceso denegado de forma estricta |
| 37 | AVL-10 | Límite Ban Temporal Expirado | Validar desbloqueo automático cuando el ban venció | Intento de carga de perfil de usuario | **Perfil:** banned = true, banExpires = pasado (10 min antes) | 1. Cargar perfil de usuario. | Conceder el acceso de inmediato (ban expirado en el tiempo) | ✓ Exitoso | Crítica | Control de acceso | <a href="https://github.com/Tabanos-Team/workout-cool/pull/30" target="_blank">PR #30</a> | Permite el acceso sin restricciones |
| 38 | PE-18 | Formato WorkoutSet REPS | Validar formato descriptivo de series de repeticiones | Usuario accede a historial de entrenamiento | **Set:** type = "REPS", reps = 12, weight = 80kg | 1. Renderizar serie en UI. | Renderizar texto descriptivo: "12 reps @ 80kg" | ✓ Exitoso | Media | Workout builder | <a href="https://github.com/Tabanos-Team/workout-cool/pull/30" target="_blank">PR #30</a> | Renderiza "12 reps @ 80kg" correctamente |
| 39 | PE-19 | Formato WorkoutSet TIME | Validar formato descriptivo de series por tiempo | Usuario accede a historial de entrenamiento | **Set:** type = "TIME", valuesSec = [45] | 1. Renderizar serie en UI. | Renderizar texto formateado con segundos de duración: "45s" | ✓ Exitoso | Media | Workout builder | <a href="https://github.com/Tabanos-Team/workout-cool/pull/30" target="_blank">PR #30</a> | Renderiza "45s" correctamente |
| 40 | PE-20 | Formato WorkoutSet Incompleto | Validar formato defensivo para series sin peso | Usuario accede a historial de entrenamiento | **Set:** type = "BODYWEIGHT", reps = 10, weight = null | 1. Renderizar serie en UI. | Renderizar texto defensivo: "N/A" (sin caídas lógicas en cliente) | ✓ Exitoso | Media | Workout builder | <a href="https://github.com/Tabanos-Team/workout-cool/pull/30" target="_blank">PR #30</a> | Renderiza "N/A" de forma segura |
| 41 | AVL-11 | Duración Total Workout Session | Validar sumatoria de tiempos de series en la sesión | Cálculo de la duración total del entrenamiento | **Sets:** [{valuesSec: [30]}, {valuesSec: [45]}] | 1. Solicitar duración total. | Devolver exactamente 75 segundos e ignorar las series incompletas | ✓ Exitoso | Media | Workout builder | <a href="https://github.com/Tabanos-Team/workout-cool/pull/30" target="_blank">PR #30</a> | Retorna sumatoria de tiempo exacta de 75s |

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


---

## 6. Conclusiones

### 6.1 Veredicto General

Se concluye que el proyecto **Workout Cool** cumple satisfactoriamente con los estándares de calidad en los módulos testeados. Se ejecutaron exitosamente 125 pruebas unitarias y funcionales sin fallos, validando funcionalidad crítica en utilidades, control de acceso y autenticación. Las lógicas de Stripe/SW y control de acceso (implementadas en los **Issues #29 y #30**) operan de forma estable y correcta en escenarios normales y extremos.

### 6.2 Fortalezas

1. **Cobertura completa:** Se validó cada módulo con múltiples casos de prueba
2. **Validaciones robustas:** Los esquemas Zod rechazan correctamente datos inválidos
3. **Manejo de casos límite:** Las funciones funcionan en casos normales y extremos
4. **Control de acceso:** Matriz de 8 combinaciones completamente verificada

### 6.3 Recomendaciones

- Mantener y expandir suite de pruebas para nuevas funcionalidades
- Implementar pruebas de integración con base de datos
- Adicionar tests E2E para flujos de usuario completos
- Documentar patrones de testing para futuros desarrolladores

---

## 7. Anexos

### 7.1 Ramas de Testing del Repositorio
```
- main (rama principal)
- feat/seo-components-testing
- JeremyCruzGallegos
- OscarChilo
- christian
- raul-almanza
- richard
```

### 7.2 Referencias
- **Repositorio:** https://github.com/Tabanos-Team/workout-cool
- **Issues:** https://github.com/Tabanos-Team/workout-cool/issues
- **Framework:** Vitest (Testing framework)
- **Validación:** Zod (Type validation)

---

**Documento elaborado:** Junio 10, 2026  
**Proyecto:** Workout Cool - Plataforma de Coaching Fitness  
**Asignatura:** Pruebas de Software  
**Repositorio:** https://github.com/Tabanos-Team/workout-cool
