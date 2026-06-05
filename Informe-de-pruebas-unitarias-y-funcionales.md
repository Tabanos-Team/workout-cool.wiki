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

- **Pruebas unitarias** de 6 librerías de utilidad compartidas (`shared/lib/`)
- **Validación de esquemas** de autenticación mediante Zod (`loginSchema` y `signUpSchema`)
- **Control de acceso** y gestión de permisos según autenticación y suscripción
- **Conversión de unidades** de peso (kg ↔ lbs) para tracking de entrenamiento
- **Formateo de datos** con manejo correcto de valores nulos
- **Validación de entradas** y análisis de casos límite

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
```

### 2.3 Comandos de Ejecución
```bash
pnpm test                    # Ejecutar todas las pruebas
pnpm test:watch             # Modo watch - reinicia al guardar
pnpm test:coverage          # Reporte de cobertura en HTML
```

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
| Total de pruebas ejecutadas | 65+ | ✓ |
| Pruebas exitosas | 64 | ✓ |
| Pruebas fallidas | 0 | ✓ |
| Tasa de éxito | 99%+ | ✓ |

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

---

## 4. Pruebas Unitarias: Librerías de Utilidad

### 4.1 Manejo de Fechas (date.test.ts)

**Funciones probadas:**
- `formatDate(date, locale)` - Formatea fecha según idioma
- `formatDateShort(date, locale)` - Formato corto de fecha
- `getCurrentDate()` - Obtiene fecha actual del sistema
- `parseDate(dateString)` - Convierte string a objeto fecha
- `formatRelativeTime(date)` - Calcula tiempo relativo

**Casos de prueba (9 total):**

| # | Caso | Validación | Resultado |
|---|------|-----------|-----------|
| 1 | Formatea fecha en inglés | Incluye año 2026 | ✓ Exitoso |
| 2 | Idioma no soportado usa formato por defecto | Fallback funciona | ✓ Exitoso |
| 3 | Formatea fecha corta en inglés | Formato comprimido | ✓ Exitoso |
| 4 | Obtiene fecha actual válida | isValid() retorna true | ✓ Exitoso |
| 5 | Convierte string ISO a fecha válida | isValid() retorna true | ✓ Exitoso |
| 6 | Retorna nulo si no hay fecha | Resultado: null | ✓ Exitoso |
| 7 | Fecha actual muestra "just now" | Tiempo relativo correcto | ✓ Exitoso |
| 8 | Fecha futura muestra "just now" | Manejo correcto | ✓ Exitoso |
| 9 | Fecha pasada (2 días) muestra tiempo relativo | No es "just now" | ✓ Exitoso |

---

### 4.2 Generación de Slugs (slug.test.ts)

**Funciones probadas:**
- `generateSlug(text)` - Genera slug amigable desde texto
- `generateSlugsForAllLanguages(titles)` - Crea slugs para múltiples idiomas
- `ensureUniqueSlug(slug, existingSlugs)` - Garantiza unicidad

**Casos de prueba (12 total):**

| # | Caso | Entrada Ejemplo | Salida Esperada | Resultado |
|---|------|-----------------|-----------------|-----------|
| 1 | Slug básico | "Rutina de Fuerza para Principiantes" | "rutina-de-fuerza-para-principiantes" | ✓ Exitoso |
| 2 | Elimina caracteres especiales | "Entrenamiento Full Body: Nivel Intermedio!" | "entrenamiento-full-body-nivel-intermedio" | ✓ Exitoso |
| 3 | Elimina espacios múltiples | "   Plan   de   Hipertrofia   " | "plan-de-hipertrofia" | ✓ Exitoso |
| 4 | Slug en español | "Guía de Nutrición Deportiva" | "guia-de-nutricion-deportiva" | ✓ Exitoso |
| 5 | Slug en portugués | "Treinamento para Ganho de Massa Muscular" | "treinamento-para-ganho-de-massa-muscular" | ✓ Exitoso |
| 6 | Slug en ruso | "Тренировка для набора мышечной массы" | Valor truthy generado | ✓ Exitoso |
| 7 | Slug en chino | "力量训练基础" | Contiene guiones | ✓ Exitoso |
| 8 | Slugs multilingües generados | Objeto con 5 idiomas | slugEn, slugEs, slugPt, etc. válidos | ✓ Exitoso |
| 9 | Slug único no duplicado | "rutina-full-body" no existe | Retorna igual | ✓ Exitoso |
| 10 | Slug duplicado agregua número | "rutina-full-body" ya existe | "rutina-full-body-1" | ✓ Exitoso |
| 11 | Incrementa número en duplicados | Existe "rutina-full-body-1" y "rutina-full-body-2" | "rutina-full-body-3" | ✓ Exitoso |
| 12 | Slugs para todos idiomas generados correctamente | 5 idiomas diferentes | Todos con valores truthy | ✓ Exitoso |

---

### 4.3 Conversión de Unidades de Peso (weight-conversion.test.ts)

**Funciones probadas:**
- `convertWeight(value, fromUnit, toUnit)` - Convierte kg ↔ lbs
- `formatWeight(value, unit, decimals)` - Formatea con unidades
- `convertVolumeToUnit(exercises, unit)` - Calcula volumen total

**Casos de prueba (9 total):**

| # | Caso | Entrada | Salida Esperada | Resultado |
|---|------|---------|-----------------|-----------|
| 1 | Convierte lbs a kg | 100 lbs → kg | 45.3592 kg | ✓ Exitoso |
| 2 | Convierte kg a lbs | 100 kg → lbs | 220.462 lbs | ✓ Exitoso |
| 3 | Misma unidad sin cambio | 50 kg → kg | 50 kg | ✓ Exitoso |
| 4 | Formatea peso con decimales por defecto | 80.567 kg | "80.6 kg" | ✓ Exitoso |
| 5 | Formatea peso con decimales personalizados | 80.567 kg (2 decimales) | "80.57 kg" | ✓ Exitoso |
| 6 | Calcula volumen simple (series × reps × peso) | 10 reps × 50 kg × 1 serie | 500 kg | ✓ Exitoso |
| 7 | Ignora series incompletas en volumen | Serie con completed: false | 0 kg (ignora) | ✓ Exitoso |
| 8 | Convierte volumen de lbs a kg | 10 reps × 100 lbs | 453.6 kg | ✓ Exitoso |
| 9 | Múltiples ejercicios agregados | Varios ejercicios sumados | Suma total correcta | ✓ Exitoso |

---

### 4.4 Formateo de Datos (format.test.ts)

**Función probada:**
- `nullToUndefined(value)` - Convierte null a undefined, preserva otros valores

**Casos de prueba (6 total):**

| # | Caso | Entrada | Salida Esperada | Resultado |
|---|------|---------|-----------------|-----------|
| 1 | Convierte null a undefined | null | undefined | ✓ Exitoso |
| 2 | Preserva string sin modificar | "Rutina Full Body" | "Rutina Full Body" | ✓ Exitoso |
| 3 | Preserva número sin modificar | 12 | 12 | ✓ Exitoso |
| 4 | Preserva booleano sin modificar | true | true | ✓ Exitoso |
| 5 | Preserva objeto sin modificar | {id: 1, name: "Rutina"} | Mismo objeto | ✓ Exitoso |
| 6 | Retorna undefined cuando recibe undefined | undefined | undefined | ✓ Exitoso |

---

### 4.5 Control de Acceso (access-control.test.ts)

**Funciones probadas:**
- `getSessionAccess(context)` - Determina nivel de acceso (allow / require_auth / require_premium)
- `canStartSession(context)` - Booleano que refleja getSessionAccess

**Contexto:** Parámetros `isAuthenticated`, `isPremium`, `isSessionPremium`

**Matriz de casos (13 casos documentados):**

**Usuario no autenticado (4 casos):**
- `false/false/false` → require_auth ✓
- `false/false/true` → require_auth (sesión premium no importa) ✓
- `false/true/false` → require_auth (isPremium no importa sin auth) ✓
- `false/true/true` → require_auth (ambas flags ignoradas) ✓

**Usuario autenticado, sesión gratuita (2 casos):**
- `true/false/false` → allow ✓
- `true/true/false` → allow (isPremium irrelevante en sesión gratuita) ✓

**Usuario autenticado, sesión premium, sin suscripción (1 caso):**
- `true/false/true` → require_premium ✓

**Usuario autenticado, sesión premium, con suscripción (1 caso):**
- `true/true/true` → allow ✓

**Fallback defensivo (1 caso):**
- Todas las 8 combinaciones retornan valores válidos ✓

**Consistencia canStartSession (4 casos):**
- Retorna true solo cuando access es "allow" ✓
- Retorna false cuando require_auth ✓
- Retorna false cuando require_premium ✓
- Consistencia con getSessionAccess en todas combinaciones ✓

---

## 4. Pruebas Funcionales: Esquemas de Autenticación

### 4.1 Schema de Sign In (signin.schema.test.ts)

**Schema testeado:** `loginSchema`

**Validaciones implementadas:**
- Email: Requerido, formato válido
- Password: Requerido, mínimo 6 caracteres

**Casos de prueba (7 total):**

| # | Email | Contraseña | Esperado | Descripción | Resultado |
|---|-------|-----------|----------|-------------|-----------|
| 1 | test@test.com | 123456 | ✓ Válido | Datos correctos | ✓ Exitoso |
| 2 | correo-invalido | 123456 | ✗ Inválido | Email sin @ | ✓ Exitoso |
| 3 | test@test.com | 12345 | ✗ Inválido | Password < 6 | ✓ Exitoso |
| 4 | (vacío) | 123456 | ✗ Inválido | Email vacío | ✓ Exitoso |
| 5 | test@test.com | (vacío) | ✗ Inválido | Password vacío | ✓ Exitoso |
| 6 | (falta campo) | 123456 | ✗ Inválido | Email falta | ✓ Exitoso |
| 7 | test@test.com | (falta campo) | ✗ Inválido | Password falta | ✓ Exitoso |

---

### 4.2 Schema de Sign Up (signup.schema.test.ts)

**Schema testeado:** `signUpSchema`

**Validaciones implementadas:**
- firstName: Requerido
- lastName: Requerido
- email: Requerido, formato válido
- password: Requerido, mínimo 8 caracteres
- verifyPassword: Requerido, mínimo 8 caracteres

**Casos de prueba (9 total):**

| # | Caso | Validación | Resultado |
|---|------|-----------|-----------|
| 1 | Registro completo correcto | Richard/Perez/richard@test.com/12345678/12345678 | ✓ Exitoso |
| 2 | Email inválido | correo-invalido | ✗ Rechazado |
| 3 | Password < 8 caracteres | 1234567 | ✗ Rechazado |
| 4 | verifyPassword < 8 caracteres | 1234567 | ✗ Rechazado |
| 5 | Falta firstName | Vacío | ✗ Rechazado |
| 6 | Falta lastName | Vacío | ✗ Rechazado |
| 7 | Falta email | Vacío | ✗ Rechazado |
| 8 | Falta password | Vacío | ✗ Rechazado |
| 9 | Falta verifyPassword | Vacío | ✗ Rechazado |

---

## 5. Resumen de Resultados

### 5.1 Estadísticas Generales

| Métrica | Valor |
|---------|-------|
| **Total de casos de prueba** | 64+ casos |
| **Pruebas exitosas** | 64 ✓ |
| **Pruebas fallidas** | 0 |
| **Tasa de éxito** | 100% |
| **Archivos de prueba** | 6 módulos |
| **Esquemas probados** | 2 schemas |

### 5.2 Cobertura por Módulo

| Módulo | Casos | Estado |
|--------|-------|--------|
| date.test.ts | 9 | ✓ Completo |
| slug.test.ts | 12 | ✓ Completo |
| weight-conversion.test.ts | 9 | ✓ Completo |
| format.test.ts | 6 | ✓ Completo |
| access-control.test.ts | 13 | ✓ Completo |
| signin.schema.test.ts | 7 | ✓ Completo |
| signup.schema.test.ts | 9 | ✓ Completo |

### 5.3 Validaciones Clave Verificadas

✓ Funciones de fecha con múltiples idiomas funcionan correctamente  
✓ Generación de slugs maneja caracteres especiales y duplicados  
✓ Conversiones de peso precisas (kg ↔ lbs)  
✓ Cálculo de volumen de entrenamiento correcto  
✓ Formateo de valores nulos funciona adecuadamente  
✓ Control de acceso implementa 8 combinaciones correctamente  
✓ Esquema de Sign In valida email y contraseña mínima  
✓ Esquema de Sign Up valida todos los campos requeridos  

---

## 6. Conclusiones

### 6.1 Veredicto General

Se concluye que el proyecto **Workout Cool** cumple satisfactoriamente con los estándares de calidad en los módulos testeados. Se ejecutaron exitosamente 64+ pruebas sin fallos, validando funcionalidad crítica en utilidades, control de acceso y autenticación.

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

**Documento elaborado:** Junio 5, 2026  
**Proyecto:** Workout Cool - Plataforma de Coaching Fitness  
**Asignatura:** Pruebas de Software  
**Repositorio:** https://github.com/Tabanos-Team/workout-cool
