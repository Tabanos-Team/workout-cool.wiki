# Informe de pruebas unitarias y funcionales

## 1. Introducción
### Propósito

El presente informe tiene como objetivo documentar la ejecución de pruebas funcionales y unitarias realizadas sobre el sistema Workout Cool, con la finalidad de validar el cumplimiento de los requisitos funcionales, verificar la estabilidad de los componentes críticos y evaluar la calidad del código mediante métricas de cobertura.

### Alcance

Las pruebas realizadas abarcan:

- Gestión de autenticación y autorización.
- Gestión de entrenamientos.
- Gestión de programas de ejercicio.
- Control de acceso basado en roles.
- Conversión de unidades de peso.
- Utilidades compartidas del sistema.
- Persistencia de datos mediante Prisma.
- Componentes frontend desarrollados con Next.js.

### Referencias
- Información general del proyecto
- Plan de pruebas unitarias.
- Repositorio Workout Cool.
- Documentación de Vitest.

## 2. Entorno de Pruebas

Con el objetivo de garantizar la validez y reproducibilidad de los resultados obtenidos, las pruebas funcionales y unitarias del sistema Workout Cool fueron ejecutadas en un entorno controlado que replica las condiciones normales de operación de la aplicación. Este entorno permitió verificar tanto el comportamiento de los componentes de interfaz de usuario como la correcta ejecución de la lógica de negocio implementada en el backend.

La aplicación se encuentra desarrollada bajo una arquitectura basada en Next.js, utilizando TypeScript como lenguaje principal de programación y Prisma ORM como capa de acceso a datos para la comunicación con la base de datos PostgreSQL. Para la validación automatizada del código se empleó el framework Vitest, complementado con la herramienta @vitest/coverage-v8 para la generación de métricas de cobertura.

Las pruebas se ejecutaron localmente sobre un entorno Windows, utilizando los mismos paquetes y dependencias definidos por el proyecto mediante el gestor de paquetes pnpm, garantizando consistencia entre los distintos integrantes del equipo de desarrollo.
### 2.1 Configuración

- Configuracion de entorno

| Componente | Descripción |
|------|------|
|Sistema Operativo | Windows 11 |
|Lenguaje de Programación | TypeScript |
|Framework Frontend | Next.js |
|Base de Datos | PostgreSQL |
|ORM | Prisma |
|Sistema de Autenticación | Better Auth |
|Framework de Pruebas | Vitest |
|Herramienta de Cobertura | @vitest/coverage-v8 |
|Gestor de Dependencias | pnpm |
|Control de Versiones | Git y GitHub |
- Nevegadores untilzados:
- Sistemas Operativos Uilizados
- Herramientas de registro de prubas manuales
   - Sistema workout-cook
   - Hojas de calculo de google
- Heramientas de pruebas tuomatizadas

### 2.2 Limitaciones
- El acceso a servicios externos (correo electrónico, autenticación de Google) está limitado a lo observable en la interfaz.
- Las pruebas no incluyen validaciones sobre la infraestructura subyacente (Google App Engine, Google Cloud Datastore).
- Las correcciones de errores no forman parte del alcance del equipo de pruebas, ya que no se tiene intervención en el código fuente.


### 2.3 Estrategia de Método de Prueba Aplicados
Durante la ejecución de pruebas se aplicaron distintos métodos de validación para asegurar que el sistema se comporte correctamente bajo diferentes condiciones. Estos enfoques permiten evaluar no solo que una funcionalidad funcione, sino que también responda bien ante datos inesperados o situaciones límite. Los principales métodos aplicados fueron:
- ** Partición de Equivalencia **: se dividieron los posibles datos de entrada en grupos válidos e inválidos para reducir la cantidad de pruebas necesarias sin perder cobertura funcional. Por ejemplo, se probaron diferentes tipos de usuarios (estudiante, instructor, invitado) para ver cómo responde el sistema.

- ** Análisis de Valores Límite **: se probaron valores cercanos a los extremos permitidos, como límites de caracteres en campos de texto, fechas cercanas a hoy 

### Datos de Prueba

Para la ejecución de los casos de prueba se utilizaron conjuntos de datos previamente preparados que permitieron validar escenarios normales, alternativos y excepcionales.

Los datos empleados incluyeron:

- Usuarios con distintos niveles de acceso.
- Programas de entrenamiento registrados.
- Rutinas de ejercicios con diferentes configuraciones.
- Datos inválidos o incompletos para validar mecanismos de control de errores.

## 3. Estrategia de Pruebas

La estrategia de pruebas definida para el proyecto Workout Cool tuvo como finalidad verificar la calidad del software desde dos perspectivas complementarias: la validación funcional de los requisitos del sistema y la validación técnica de los componentes internos mediante pruebas unitarias.

Para ello, se adoptó un enfoque de pruebas multinivel que permitió evaluar tanto el comportamiento observable por el usuario final como la correcta ejecución de la lógica implementada en el código fuente. Esta estrategia se encuentra alineada con las prácticas recomendadas por el estándar IEEE 29119 y con los lineamientos establecidos en el Plan de Pruebas del proyecto.

Las actividades de prueba fueron ejecutadas durante el Sprint 2, priorizando aquellos módulos considerados críticos para la operación del sistema, tales como autenticación, control de acceso, generación de contenido, gestión de programas de entrenamiento y procesamiento de datos.

### Pruebas Funcionales

Las pruebas funcionales tuvieron como objetivo comprobar que el sistema satisface los requisitos funcionales definidos durante la etapa de análisis y diseño. Estas pruebas se enfocaron en verificar que cada funcionalidad produzca los resultados esperados cuando es utilizada por los usuarios bajo diferentes condiciones de operación.

### Pruebas Unitarias

Las pruebas unitarias estuvieron orientadas a validar de manera aislada los componentes de lógica de negocio y funciones utilitarias que constituyen la base del sistema. El objetivo principal fue asegurar que cada unidad de código produzca resultados correctos para diferentes entradas y condiciones de ejecución.

Para la implementación de estas pruebas se utilizó el framework Vitest, debido a su integración nativa con proyectos desarrollados en TypeScript y Next.js. Asimismo, se empleó la herramienta @vitest/coverage-v8 para obtener métricas de cobertura y evaluar el nivel de calidad alcanzado por los módulos analizados.

#### Módulos Evaluados

| Código | Archivo | Objetivo |
| -- | -- | -- |
| UT-01 | date.ts | Validar operaciones de formateo, conversión y cálculo de fechas. |
| UT-02 | slug.ts | Verificar la generación de URLs amigables y slugs multilingües. |
| UT-03 | format.ts | Comprobar la conversión segura de valores nulos y opcionales. |
| UT-04 | weight-conversion.ts | Validar conversiones entre diferentes unidades de peso utilizadas en el sistema. |
| UT-05 | access-control.ts | Verificar la correcta aplicación de reglas de autorización y permisos. |
| UT-06 | guards.ts | Validar mecanismos de protección y control de acceso a funcionalidades. |

Cada módulo fue sometido a múltiples escenarios de prueba que incluyeron entradas válidas, entradas inválidas, valores límite y condiciones excepcionales, con el propósito de garantizar la robustez del comportamiento implementado.

### Criterios de Aceptación

Para considerar satisfactoria la ejecución de las pruebas se establecieron los siguientes criterios:

- Todos los casos de prueba críticos deben ejecutarse correctamente.
- No deben existir defectos de severidad alta pendientes de resolución.
- La cobertura de código debe mantenerse por encima del 70%.
- Las funcionalidades principales del sistema deben completar exitosamente sus flujos de negocio.
- Los componentes evaluados deben producir resultados consistentes ante condiciones normales y excepcionales.

El cumplimiento de estos criterios permite asegurar que el sistema posee un nivel adecuado de calidad para continuar con las siguientes etapas del ciclo de desarrollo.

## 4. Ejecución de las Pruebas

La ejecución de las pruebas se llevó a cabo durante el Sprint 2 del proyecto Workout Cool, siguiendo la planificación establecida en el Plan de Pruebas. El proceso incluyó tanto la validación funcional de los requerimientos del sistema como la ejecución automatizada de pruebas unitarias sobre los componentes críticos de la aplicación.

### Ejecución de Pruebas Funcionales

Las pruebas funcionales fueron ejecutadas manualmente a partir de los casos de prueba diseñados para cada requisito funcional. Durante esta etapa se verificó el correcto comportamiento de los procesos principales del sistema desde la perspectiva del usuario final.

Los escenarios evaluados incluyeron:

- Registro e inicio de sesión de usuarios.
- Gestión y edición de perfiles.
- Navegación entre módulos del sistema.
- Creación y administración de programas de entrenamiento.
- Gestión de ejercicios y rutinas.
- Validación de formularios y campos obligatorios.
- Control de acceso según permisos y roles.
- Visualización y actualización de información almacenada.

Para cada caso de prueba se registraron:

- Identificador del caso.
- Objetivo de la prueba.
- Datos de entrada.
- Resultado esperado.
- Resultado obtenido.
- Estado final (Aprobado/Rechazado).
- Observaciones relevantes.

La ejecución permitió verificar el cumplimiento de los requerimientos funcionales definidos para el Sprint, identificando incidencias menores que fueron corregidas durante el proceso de desarrollo.

### Ejecución de Pruebas Unitarias

Las pruebas unitarias fueron implementadas utilizando el framework Vitest y ejecutadas mediante scripts automatizados definidos en el proyecto.

El objetivo de estas pruebas fue validar el comportamiento individual de las funciones y componentes de lógica de negocio sin depender de otros módulos del sistema.

Los módulos evaluados fueron:

| Código | Archivo |
| --- | --- |
| UT-01 | date.ts |
| UT-02 | slug.ts |
| UT-03 | format.ts |
| UT-04 | weight-conversion.ts |
| UT-05 | access-control.ts |
| UT-06 | guards.ts |

La ejecución se realizó mediante comandos automatizados de Vitest, permitiendo verificar rápidamente el correcto funcionamiento de cada unidad de código y detectar posibles regresiones.

#### Resultados Iniciales

Durante las primeras ejecuciones se identificaron conflictos de integración provenientes de procesos de merge no resueltos, los cuales impedían la ejecución correcta de la suite de pruebas.

Una vez solucionados dichos conflictos, las pruebas fueron ejecutadas nuevamente obteniéndose resultados satisfactorios para los módulos implementados.

## 5. Cobertura de Código
Con el objetivo de medir la efectividad de las pruebas unitarias, se generó un reporte de cobertura utilizando la herramienta @vitest/coverage-v8.

<img width="647" height="267" alt="image" src="https://github.com/user-attachments/assets/521ea8c1-22fe-423f-90b6-78902092d666" />

| Métrica | Resultado |
| -- | -- |
| Statements | 97.26% |
| Branches | 92.42% |
| Functions | 100% |
| Lines | 97.18% |

### Evaluación General

Considerando los resultados obtenidos, se concluye que el sistema presenta un nivel satisfactorio de calidad para las funcionalidades evaluadas durante el Sprint 2.

Las pruebas funcionales evidencian el cumplimiento de los principales requerimientos del sistema, mientras que las pruebas unitarias muestran una cobertura superior al umbral mínimo establecido por el proyecto.

No se identificaron defectos críticos que impidan la continuidad del desarrollo ni comprometan la estabilidad de los módulos actualmente implementados.

## 6. Conclusiones
Se ejecutaron satisfactoriamente las pruebas funcionales y unitarias planificadas para el Sprint 2.
La tasa de éxito funcional alcanzó aproximadamente el 90%, evidenciando estabilidad en los principales flujos de negocio del sistema.
La cobertura global de código alcanzó:

- 97.26% Statements
- 92.42% Branches
- 100% Functions
- 97.18% Lines

Los módulos utilitarios críticos (date, slug y format) obtuvieron cobertura completa y no presentaron defectos durante la ejecución.
