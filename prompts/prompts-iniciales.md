# Prompts Utilizados - Módulo 8

**Estudiante:** Antonio José
**Fecha:** 15/12/2025
**Ejercicio:** Modelo de datos de LTI

---

## Prompt 1: Conversión de ERD a Schema Prisma

**Prompt usado con la IA:**

Eres un arquitecto senior de bases de datos con más de 20 años de experiencia especializado en:

Diseño de sistemas ATS/CRM de alta escala

Prisma ORM y migraciones complejas

PostgreSQL: optimización, índices, particionamiento

Normalización hasta 3FN y desnormalización estratégica

Modelado de datos para aplicaciones enterprise

CONTEXTO DEL PROYECTO:

Sistema: ATS (Applicant Tracking System) llamado LTI

Stack: Node.js + TypeScript + Prisma ORM + PostgreSQL

Estado actual: 4 modelos básicos (Candidate, Education, WorkExperience, Resume)

TAREA:
Convierte este ERD en formato Mermaid a un schema Prisma profesional:

[ERD COMPLETO AQUÍ - lo pego debajo]

REQUISITOS TÉCNICOS OBLIGATORIOS:

Provider: postgresql con binaryTargets ["native", "debian-openssl-3.0.x"]

Mantener los 4 modelos existentes sin modificar estructura

Tipos de dato PostgreSQL específicos:

string → @db.VarChar(X) con longitud apropiada

text → @db.Text

numeric → @db.Decimal(10, 2)

date → DateTime

boolean → Boolean

ÍNDICES OBLIGATORIOS:

Todas las Foreign Keys

Campos de búsqueda frecuente (email, status, name)

Campos de ordenamiento (dates, order_index)

Índices compuestos donde aplique

RELACIONES:

onDelete: Cascade para dependencias fuertes

onDelete: Restrict para referencias de catálogo

Definir ambos lados de la relación

ENUMS:

role → EmployeeRole (valores del ERD)

status (Position) → PositionStatus

status (Application) → ApplicationStatus

employment_type → EmploymentType

result (Interview) → InterviewResult

AUDITORÍA:

Añadir createdAt DateTime @default(now())

Añadir updatedAt DateTime @updatedAt

En TODOS los modelos

NAMING CONVENTIONS:

Modelos: PascalCase (singular)

Campos: camelCase

Relaciones: plural para uno-a-muchos

ERD A CONVERTIR:
erDiagram
COMPANY {
int id PK
string name
}
EMPLOYEE {
int id PK
int company_id FK
string name
string email
string role
boolean is_active
}
POSITION {
int id PK
int company_id FK
int interview_flow_id FK
string title
text description
string status
boolean is_visible
string location
text job_description
text requirements
text responsibilities
numeric salary_min
numeric salary_max
string employment_type
text benefits
text company_description
date application_deadline
string contact_info
}
INTERVIEW_FLOW {
int id PK
string description
}
INTERVIEW_STEP {
int id PK
int interview_flow_id FK
int interview_type_id FK
string name
int order_index
}
INTERVIEW_TYPE {
int id PK
string name
text description
}
CANDIDATE {
int id PK
string firstName
string lastName
string email
string phone
string address
}
APPLICATION {
int id PK
int position_id FK
int candidate_id FK
date application_date
string status
text notes
}
INTERVIEW {
int id PK
int application_id FK
int interview_step_id FK
int employee_id FK
date interview_date
string result
int score
text notes
}

text
 COMPANY ||--o{ EMPLOYEE : employs
 COMPANY ||--o{ POSITION : offers
 POSITION ||--|| INTERVIEW_FLOW : assigns
 INTERVIEW_FLOW ||--o{ INTERVIEW_STEP : contains
 INTERVIEW_STEP ||--|| INTERVIEW_TYPE : uses
 POSITION ||--o{ APPLICATION : receives
 CANDIDATE ||--o{ APPLICATION : submits
 APPLICATION ||--o{ INTERVIEW : has
 INTERVIEW ||--|| INTERVIEW_STEP : consists_of
 EMPLOYEE ||--o{ INTERVIEW : conducts
FORMATO DE SALIDA:
Dame SOLO el código del schema.prisma completo, sin explicaciones adicionales.
Incluye comentarios en el código explicando cada sección.

text

**Herramienta usada:** Claude (via Cursor)

**Fecha de ejecución:** 15/12/2025

---
RESULTADO -----------------


---

## Resultado de la Ejecución

**Fecha:** 15/12/2025 14:52
**Comando ejecutado:** `npx prisma@5 migrate dev --name add-ats-complete-models`

**Migración generada:**
- Archivo: `backend/prisma/migrations/20251215135143_add_ats_complete_models/migration.sql`
- Estado: ✅ Aplicada exitosamente

**Modelos creados:**
- Company
- Employee  
- InterviewFlow
- InterviewStep
- InterviewType
- Position
- Application
- Interview

**Modelos actualizados:**
- Candidate (añadidos: createdAt, updatedAt, índices)
- Education (añadidos: createdAt, updatedAt, índice FK)
- WorkExperience (añadidos: createdAt, updatedAt, índice FK)
- Resume (añadidos: createdAt, updatedAt, índice FK)

**Enums creados:**
- EmployeeRole
- PositionStatus
- ApplicationStatus
- EmploymentType
- InterviewResult

**Índices creados:** 18 índices en total para optimización de queries

**Base de datos:** PostgreSQL 14+ (Docker)
**Prisma Client:** v5.22.0 generado exitosamente

---

## Verificación

Para verificar la estructura creada, se puede usar PGAdmin conectando a:
- Host: localhost
- Puerto: 5432
- Database: LTIdb
- Usuario: LTIdbUser


LIMPIAR EL CODIGO--

Eres un arquitecto senior especializado en code quality y clean code para Prisma ORM.

TAREA:
Limpia y optimiza este schema Prisma SIN cambiar funcionalidad.

REGLAS ESTRICTAS:
1. NO añadas campos nuevos (companyId, deletedAt, etc.)
2. NO cambies tipos de dato (Decimal, VarChar, etc.)
3. NO añadas/elimines relaciones
4. NO añadas/elimines tablas

PERMITIDO:
1. Reorganizar el orden de los modelos (más lógico)
2. Mejorar comentarios (más claros y concisos)
3. Agrupar índices de forma más legible
4. Ordenar campos dentro de cada modelo (id, campos, relaciones, timestamps, índices)
5. Eliminar índice innecesario en InterviewFlow.description (problema #7 de auditoría)
6. Mejorar nombres de relaciones para mayor claridad
7. Añadir comentarios de sección

SCHEMA ACTUAL:
[PEGAR AQUÍ EL SCHEMA COMPLETO]

FORMATO DE SALIDA:
Dame SOLO el código del schema.prisma limpio, sin explicaciones.
Usa comentarios de sección para agrupar modelos relacionados.

----------------------------------------------

**Resultado:**
- ✅ Schema reorganizado con orden lógico (Empresa → Candidatos → Entrevistas → Posiciones)
- ✅ Campos ordenados (id → datos → relaciones → timestamps → índices)
- ✅ Eliminado índice innecesario en `InterviewFlow.description`
- ✅ Comentarios mejorados y más concisos
- ✅ Estructura más legible con secciones claras
- ✅ Mantiene 100% de funcionalidad original

**Herramienta usada:** Claude (via Cursor)

---

## Resumen Final del Ejercicio

### Archivos Entregables:
1. ✅ `backend/prisma/schema.prisma` - Schema expandido y optimizado
2. ✅ `backend/prisma/migrations/20251215135143_add_ats_complete_models/migration.sql` - Migración SQL
3. ✅ `prompts/prompts-iniciales.md` - Documentación completa de prompts

### Verificación:
- ✅ 12 tablas creadas exitosamente
- ✅ 5 enums implementados
- ✅ 18+ índices para optimización
- ✅ Verificado con PGAdmin
- ✅ Auditoría completa realizada (score 5.5/10 - adecuado para MVP)
- ✅ Código limpio y legible

### Mejoras Futuras Identificadas:
- Multi-tenancy con `companyId` en todas las tablas
- Soft-deletes con `deletedAt`
- Campos de auditoría (`createdBy`, `updatedBy`)
- Índices compuestos adicionales para queries frecuentes

**Estado:** ✅ Listo para Pull Request