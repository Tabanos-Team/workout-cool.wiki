

<div align="center">

# Tábano Team

<img width="225" height="225" alt="image" src="https://github.com/user-attachments/assets/6824f0d3-7657-410f-a611-07823765f76a" />

</div>

# Workout Cool

# 1. Información General del Proyecto

| Propiedad | Valor |
|------------|---------|
| Nombre del producto | Workout Cool |
| Tipo de aplicación | Aplicación Web Progresiva (PWA) |
| Licencia | MIT |
| Lenguaje principal | TypeScript |
| Framework principal | Next.js 15 |
| Repositorio original | github.com/Snouzy/workout-cool |
| Fork académico | github.com/CZrich/workout-cool |

## Descripción

Workout Cool es una plataforma web orientada al entrenamiento físico que permite a los usuarios crear, administrar y realizar rutinas de ejercicios personalizadas. Además, ofrece funcionalidades de seguimiento de progreso, gestión de programas de entrenamiento, suscripciones premium y herramientas administrativas para la gestión del sistema.

El proyecto es utilizado como caso de estudio para la implementación de una estrategia de pruebas unitarias dentro del curso de Pruebas de Software.

---

# 2. Tecnologías Principales

| Categoría | Tecnología |
|------------|------------|
| Frontend | React 19 |
| Framework | Next.js 15 |
| Lenguaje | TypeScript |
| Base de Datos | PostgreSQL |
| ORM | Prisma |
| Autenticación | Better Auth |
| Validación | Zod |
| Estado Global | Zustand |
| Estado Servidor | TanStack React Query |
| Pagos | Stripe, RevenueCat |
| Testing | Vitest |
| CI/CD | GitHub Actions |

---

# 3. Arquitectura y Componentes del Sistema

Workout Cool implementa una arquitectura basada en **Feature-Sliced Design (FSD)**, la cual organiza el sistema en módulos independientes para facilitar el mantenimiento, la escalabilidad y las pruebas.

## Módulos principales

- Auth
- Premium
- Programs
- Workout Builder
- Workout Session
- Statistics
- Leaderboard
- Admin

## Entidades principales

- User
- Exercise
- Program
- ProgramSession

## Diagrama de Uml
```mermaid
flowchart LR

    Usuario[👤 Usuario]
    Admin[👨‍💼 Administrador]

    UC1([Registrarse])
    UC2([Iniciar sesión])
    UC3([Cambiar contraseña])
    UC4([Buscar ejercicios])
    UC5([Crear programa de entrenamiento])
    UC6([Acceder a programas predefinidos])
    UC7([Registrar sesión de entrenamiento])
    UC8([Visualizar estadísticas])
    UC9([Consultar ranking global])
    UC10([Suscribirse a Premium])

    UC11([Gestionar ejercicios])
    UC12([Gestionar programas])
    UC13([Gestionar usuarios])

    Usuario --> UC1
    Usuario --> UC2
    Usuario --> UC3
    Usuario --> UC4
    Usuario --> UC5
    Usuario --> UC6
    Usuario --> UC7
    Usuario --> UC8
    Usuario --> UC9
    Usuario --> UC10

    Admin --> UC2
    Admin --> UC11
    Admin --> UC12
    Admin --> UC13
```

# 4. Requerimientos Funcionales Principales

Los requerimientos funcionales representan las funcionalidades más importantes del sistema y sirven como base para la estrategia de pruebas.

| ID | Requerimiento |
|----|--------------|
| RF01 | El usuario puede registrarse proporcionando email y contraseña. |
| RF03 | El usuario puede iniciar sesión con sus credenciales. |
| RF06 | El usuario puede cambiar su contraseña desde su perfil. |
| RF09 | El usuario puede suscribirse al plan premium. |
| RF10 | El sistema procesa pagos mediante Stripe. |
| RF11 | El sistema procesa suscripciones mediante RevenueCat. |
| RF13 | El usuario puede buscar ejercicios por nombre, grupo muscular o tipo. |
| RF16 | El usuario puede crear programas de entrenamiento personalizados. |
| RF17 | El usuario puede acceder a programas de entrenamiento predefinidos. |
| RF18 | El usuario puede registrar series, repeticiones y peso por ejercicio. |
| RF20 | El usuario puede visualizar estadísticas de progreso. |
| RF21 | El usuario puede consultar el ranking global de usuarios. |
| RF22 | El administrador puede gestionar ejercicios. |
| RF23 | El administrador puede gestionar programas de entrenamiento. |
| RF24 | El administrador puede gestionar usuarios del sistema. |
| RF25 | El sistema soporta múltiples idiomas. |

---

# 5. Interfaces Externas

| Sistema | Propósito |
|----------|------------|
| Stripe | Procesamiento de pagos premium |
| RevenueCat | Gestión de suscripciones |
| SMTP | Envío de correos electrónicos |
| YouTube | Videos demostrativos de ejercicios |
| OpenPanel | Analíticas de uso |
| Vercel | Despliegue y hosting |

---

> Siguiente página **Plan de Pruebas Unitarias**.