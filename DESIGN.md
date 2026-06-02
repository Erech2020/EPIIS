# DESIGN.md - Sistema de Aseguramiento de Calidad Curricular (SACC-UNAMBA)

Este documento detalla la arquitectura, el modelo de datos y el flujo de despliegue para el sistema web de la **Escuela Profesional de Ingeniería Informática y Sistemas de la Universidad Nacional Micaela Bastidas de Apurímac (UNAMBA)**. El objetivo es resolver las brechas de acreditación del Estándar 9 mediante la automatización de evidencias curriculares.

---

## 1. Objetivos del Sistema

*   **Centralizar evidencias:** Almacenar de forma organizada resoluciones, actas, planes de estudio e informes.
*   **Garantizar la trazabilidad:** Controlar los cambios e históricos de los planes de estudio de la escuela (2006, 2017, 2022).
*   **Monitorear el cumplimiento:** Automatizar el registro de avance de sílabos, horas lectivas y fichas de supervisión docente.

---

## 2. Arquitectura Tecnológica

El sistema se diseña bajo una arquitectura desacoplada basada en la nube:

*   **Frontend (Cliente):** Next.js (React) alojado en **Vercel**. Aprovecha el renderizado en el servidor (SSR) para paneles administrativos rápidos.
*   **Backend & Base de Datos (Servidor):** **Supabase** (PostgreSQL). Maneja la autenticación, base de datos en tiempo real y almacenamiento de archivos físicos (PDFs de evidencias).
*   **Control de Versiones & CI/CD:** **GitHub** conectado de forma directa con Vercel para despliegues automáticos al hacer `git push`.

---

## 3. Arquitectura del Frontend (Next.js)

Se utilizará la estructura moderna de `App Router` para mantener el código limpio y modular:

```text
src/
├── app/
│   ├── layout.tsx             # Proveedores globales (Auth, Temas)
│   ├── page.tsx               # Landing / Login del sistema
│   ├── dashboard/             # Panel principal
│   │   ├── documentos/        # Módulo 1: Repositorio y Directivas
│   │   ├── equivalencias/     # Módulo 2: Actas y Tablas de Equivalencia
│   │   └── supervision/       # Módulo 3: Monitoreo Docente y Sílabos
├── components/                # Componentes UI reutilizables (Tablas, Botones)
└── lib/                       # Configuración y cliente de Supabase
```

---

## 4. Modelo de Datos (Esquema SQL para Supabase)

Ejecuta este código SQL en el editor de consultas de tu panel de Supabase para estructurar la base de datos de manera relacional:

```sql
-- 1. Tabla de Usuarios (Roles de la Escuela)
CREATE TABLE usuarios (
    id UUID REFERENCES auth.users NOT NULL PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    rol VARCHAR(20) CHECK (rol IN ('director', 'comision', 'docente')) NOT NULL,
    correo VARCHAR(100) UNIQUE NOT NULL
);

-- MÓDULO 1: REPOSITORIO Y DIRECTIVAS (Criterio 9.1 / 9.2)
CREATE TABLE planes_y_directivas (
    id BIGSERIAL PRIMARY KEY,
    titulo VARCHAR(255) NOT NULL,
    tipo VARCHAR(50) CHECK (tipo IN ('Directiva', 'Plan Curricular', 'Matriz Trazabilidad')) NOT NULL,
    anio_version VARCHAR(10) NOT NULL, -- Ej: '2006', '2017', '2022'
    documento_url TEXT NOT NULL, -- Enlace al almacenamiento de Supabase Storage
    creado_por UUID REFERENCES usuarios(id),
    fecha_creacion TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- MÓDULO 2: ACTAS Y EQUIVALENCIAS (Criterio 9.1 / 9.2)
CREATE TABLE tablas_equivalencia (
    id BIGSERIAL PRIMARY KEY,
    plan_origen VARCHAR(10) NOT NULL,
    plan_destino VARCHAR(10) NOT NULL,
    curso_origen_codigo VARCHAR(20) NOT NULL,
    curso_origen_nombre VARCHAR(150) NOT NULL,
    curso_destino_codigo VARCHAR(20) NOT NULL,
    curso_destino_nombre VARCHAR(150) NOT NULL,
    acta_resolucion_url TEXT NOT NULL, -- Documento de sustento legal
    fecha_registro TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- MÓDULO 3: SUPERVISIÓN ACADÉMICA (Criterio 9.3)
CREATE TABLE monitoreo_docente (
    id BIGSERIAL PRIMARY KEY,
    docente_id UUID REFERENCES usuarios(id),
    semestre VARCHAR(10) NOT NULL, -- Ej: '2026-I'
    mes VARCHAR(20) NOT NULL,     -- Ej: 'Mayo'
    curso_nombre VARCHAR(150) NOT NULL,
    porcentaje_avance_silabo INT CHECK (porcentaje_avance_silabo BETWEEN 0 AND 100) NOT NULL,
    horas_lectivas_cumplidas INT NOT NULL,
    ficha_monitoreo_url TEXT,     -- Archivo PDF firmado
    informe_final_url TEXT,       -- Evidencia final para la dirección
    fecha_envio TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

---

## 5. Flujo de Integración Continua (CI/CD)

1.  **Desarrollo Local:** El código se escribe en tu entorno local.
2.  **Commit y Push:** Los cambios se suben a tu repositorio de **GitHub**.
3.  **Despliegue Automático:** **Vercel** detecta el cambio en la rama principal (`main` / `master`), compila la aplicación Next.js y actualiza la web pública en menos de un minuto.
