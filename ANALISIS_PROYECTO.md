# Análisis Completo del Proyecto LTI - Talent Tracking System

## 1. Estructura Completa de Carpetas

```
AI4Devs-db-RO-202510/
├── backend/
│   ├── api-spec.yaml                    # Especificación OpenAPI/Swagger
│   ├── jest.config.js                   # Configuración de Jest para tests
│   ├── package.json                     # Dependencias del backend
│   ├── package-lock.json
│   ├── tsconfig.json                    # Configuración TypeScript
│   ├── prisma/
│   │   ├── migrations/                  # Migraciones de base de datos
│   │   │   └── migration_lock.toml
│   │   └── schema.prisma               # Esquema de base de datos Prisma
│   └── src/
│       ├── index.ts                     # Punto de entrada del servidor
│       ├── application/                 # Capa de aplicación
│       │   ├── services/
│       │   │   ├── candidateService.ts
│       │   │   ├── candidateService.test.ts
│       │   │   ├── fileUploadService.ts
│       │   │   └── validator.test.ts
│       │   └── validator.ts             # Validaciones de datos
│       ├── domain/                      # Capa de dominio (lógica de negocio)
│       │   └── models/
│       │       ├── Candidate.ts
│       │       ├── Education.ts
│       │       ├── Education.test.ts
│       │       ├── Resume.ts
│       │       └── WorkExperience.ts
│       ├── presentation/                # Capa de presentación
│       │   └── controllers/
│       │       ├── candidateController.ts
│       │       └── candidateController.test.ts
│       └── routes/                      # Definición de rutas API
│           └── candidateRoutes.ts
│
├── frontend/
│   ├── package.json                     # Dependencias del frontend
│   ├── package-lock.json
│   ├── tsconfig.json                    # Configuración TypeScript
│   ├── README.md
│   ├── public/                          # Archivos estáticos
│   │   ├── favicon.ico
│   │   ├── index.html
│   │   ├── logo192.png
│   │   ├── manifest.json
│   │   └── robots.txt
│   └── src/
│       ├── index.tsx                    # Punto de entrada React
│       ├── App.tsx                      # Componente principal (básico)
│       ├── App.js                       # Componente principal alternativo
│       ├── App.css
│       ├── index.css
│       ├── logo.svg
│       ├── react-app-env.d.ts
│       ├── reportWebVitals.ts
│       ├── assets/
│       │   └── lti-logo.png
│       ├── components/                  # Componentes React
│       │   ├── AddCandidateForm.js      # Formulario para añadir candidatos
│       │   ├── FileUploader.js          # Componente de subida de archivos
│       │   └── RecruiterDashboard.js    # Dashboard del reclutador
│       └── services/
│           └── candidateService.js      # Servicio para comunicación con API
│
├── docker-compose.yml                   # Configuración Docker para PostgreSQL
├── package.json                         # Configuración raíz del proyecto
├── package-lock.json
├── README.md                             # Documentación principal
├── LICENSE.md
└── VERSION                               # Archivo de versión
```

### Arquitectura del Backend

El backend sigue una **arquitectura en capas** (Layered Architecture):

- **Domain Layer** (`domain/`): Modelos de dominio y lógica de negocio
- **Application Layer** (`application/`): Servicios de aplicación y validaciones
- **Presentation Layer** (`presentation/`): Controladores que manejan las peticiones HTTP
- **Routes** (`routes/`): Definición de endpoints y enrutamiento

---

## 2. Qué Hace el Backend

El backend es una **API REST** construida con **Express.js** y **TypeScript** que gestiona el sistema de seguimiento de candidatos (ATS - Applicant Tracking System).

### Funcionalidades Principales:

#### 2.1. Gestión de Candidatos
- **Crear candidatos**: Permite registrar nuevos candidatos con información personal, educativa y laboral
- **Obtener candidatos**: Consulta de candidatos por ID
- **Validación de datos**: Validación exhaustiva de todos los campos antes de guardar

#### 2.2. Gestión de Archivos
- **Subida de CVs**: Endpoint para subir archivos PDF y DOCX
- **Almacenamiento**: Los archivos se guardan en el directorio `../uploads/`
- **Validación de tipos**: Solo acepta PDF y DOCX (máximo 10MB)

#### 2.3. Base de Datos
- **ORM**: Utiliza Prisma como ORM para interactuar con PostgreSQL
- **Modelos**: Gestiona las entidades Candidate, Education, WorkExperience y Resume
- **Relaciones**: Maneja relaciones uno-a-muchos entre candidatos y sus datos relacionados

#### 2.4. Validaciones Implementadas
- **Nombres**: Regex para nombres válidos (solo letras, espacios y caracteres especiales en español)
- **Email**: Validación de formato de email
- **Teléfono**: Validación de teléfono español (9 dígitos, empezando por 6, 7 o 9)
- **Fechas**: Validación de formato YYYY-MM-DD
- **Direcciones**: Validación de longitud máxima
- **Educación y Experiencia**: Validación de campos requeridos y longitudes máximas

#### 2.5. Tecnologías Utilizadas
- **Express.js**: Framework web para Node.js
- **TypeScript**: Lenguaje de programación tipado
- **Prisma**: ORM para PostgreSQL
- **Multer**: Middleware para manejo de archivos multipart/form-data
- **CORS**: Configurado para permitir peticiones desde `http://localhost:3000`
- **Jest**: Framework de testing

---

## 3. Qué Hace el Frontend

El frontend es una **aplicación React** construida con **Create React App** que proporciona una interfaz de usuario para gestionar candidatos.

### Funcionalidades Principales:

#### 3.1. Dashboard del Reclutador (`RecruiterDashboard`)
- Pantalla principal con logo de LTI
- Botón para navegar al formulario de añadir candidatos
- Interfaz básica con Bootstrap

#### 3.2. Formulario de Añadir Candidato (`AddCandidateForm`)
- **Información Personal**:
  - Nombre y apellido (requeridos)
  - Email (requerido)
  - Teléfono (opcional)
  - Dirección (opcional)

- **Gestión de Educación**:
  - Añadir múltiples registros educativos
  - Campos: Institución, Título, Fecha de inicio, Fecha de fin
  - Selector de fechas con `react-datepicker`
  - Posibilidad de eliminar registros

- **Gestión de Experiencia Laboral**:
  - Añadir múltiples experiencias laborales
  - Campos: Empresa, Puesto, Descripción, Fecha de inicio, Fecha de fin
  - Selector de fechas
  - Posibilidad de eliminar registros

- **Subida de CV**:
  - Componente integrado para subir archivos
  - Validación de tipos de archivo
  - Feedback visual del estado de carga

#### 3.3. Componente de Subida de Archivos (`FileUploader`)
- Selección de archivo desde el sistema
- Subida asíncrona al servidor
- Indicador de carga durante la subida
- Mensajes de éxito/error

#### 3.4. Servicios
- **candidateService.js**: Servicio para comunicación con la API
  - `uploadCV()`: Sube archivos CV al servidor
  - `sendCandidateData()`: Envía datos del candidato al servidor

#### 3.5. Tecnologías Utilizadas
- **React 18**: Biblioteca de UI
- **React Router DOM**: Enrutamiento de la aplicación
- **React Bootstrap**: Componentes UI basados en Bootstrap
- **React Bootstrap Icons**: Iconos
- **React DatePicker**: Selector de fechas
- **Axios**: Cliente HTTP (aunque también usa fetch nativo)

### Estado Actual del Frontend

El componente `App.tsx` principal está en estado básico (template de Create React App). La aplicación real parece estar usando `App.js` o necesita configuración de rutas adicional.

---

## 4. Estado Actual del Schema Prisma

El esquema de Prisma define **4 modelos principales**:

### 4.1. Modelo `Candidate`
```prisma
model Candidate {
  id                Int               @id @default(autoincrement())
  firstName         String            @db.VarChar(100)
  lastName          String            @db.VarChar(100)
  email             String            @unique @db.VarChar(255)
  phone             String?           @db.VarChar(15)
  address           String?           @db.VarChar(100)
  educations        Education[]
  workExperiences   WorkExperience[]
  resumes           Resume[]
}
```

**Características**:
- ID autoincremental
- Email único (constraint de unicidad)
- Campos opcionales: phone, address
- Relaciones uno-a-muchos con Education, WorkExperience y Resume

### 4.2. Modelo `Education`
```prisma
model Education {
  id            Int       @id @default(autoincrement())
  institution   String    @db.VarChar(100)
  title         String    @db.VarChar(250)
  startDate     DateTime
  endDate       DateTime?
  candidateId   Int
  candidate     Candidate @relation(fields: [candidateId], references: [id])
}
```

**Características**:
- Relación muchos-a-uno con Candidate
- endDate opcional (permite educación en curso)
- Campos con límites de longitud según DB

### 4.3. Modelo `WorkExperience`
```prisma
model WorkExperience {
  id          Int       @id @default(autoincrement())
  company     String    @db.VarChar(100)
  position    String    @db.VarChar(100)
  description String?   @db.VarChar(200)
  startDate   DateTime
  endDate     DateTime?
  candidateId Int
  candidate   Candidate @relation(fields: [candidateId], references: [id])
}
```

**Características**:
- Relación muchos-a-uno con Candidate
- description y endDate opcionales
- Permite experiencia laboral actual (sin endDate)

### 4.4. Modelo `Resume`
```prisma
model Resume {
  id          Int       @id @default(autoincrement())
  filePath    String    @db.VarChar(500)
  fileType    String    @db.VarChar(50)
  uploadDate  DateTime
  candidateId Int
  candidate   Candidate @relation(fields: [candidateId], references: [id])
}
```

**Características**:
- Relación muchos-a-uno con Candidate
- Almacena ruta del archivo y tipo MIME
- Permite múltiples CVs por candidato
- **Nota**: Falta el campo `uploadDate` en el código actual (no se está guardando)

### 4.5. Configuración de Base de Datos
- **Provider**: PostgreSQL
- **URL**: Configurada mediante variable de entorno `DATABASE_URL`
- **Binary Targets**: Configurado para native y debian-openssl-3.0.x

---

## 5. Endpoints Existentes

### 5.1. Endpoints de Candidatos

#### `POST /candidates`
- **Descripción**: Crea un nuevo candidato en el sistema
- **Método**: POST
- **Content-Type**: `application/json`
- **Body**:
```json
{
  "firstName": "string (2-100 caracteres)",
  "lastName": "string (2-100 caracteres)",
  "email": "string (email válido, único)",
  "phone": "string (opcional, formato español)",
  "address": "string (opcional, máx 100 caracteres)",
  "educations": [
    {
      "institution": "string (máx 100)",
      "title": "string (máx 250)",
      "startDate": "YYYY-MM-DD",
      "endDate": "YYYY-MM-DD (opcional)"
    }
  ],
  "workExperiences": [
    {
      "company": "string (máx 100)",
      "position": "string (máx 100)",
      "description": "string (opcional, máx 200)",
      "startDate": "YYYY-MM-DD",
      "endDate": "YYYY-MM-DD (opcional)"
    }
  ],
  "cv": {
    "filePath": "string",
    "fileType": "string (MIME type)"
  }
}
```
- **Respuestas**:
  - `201 Created`: Candidato creado exitosamente
  - `400 Bad Request`: Datos inválidos o email duplicado
  - `500 Internal Server Error`: Error del servidor

#### `GET /candidates/:id` (Implementado en controller pero no enrutado)
- **Descripción**: Obtiene un candidato por su ID
- **Método**: GET
- **Parámetros**: `id` (número)
- **Respuestas**:
  - `200 OK`: Candidato encontrado
  - `400 Bad Request`: ID inválido
  - `404 Not Found`: Candidato no encontrado
  - `500 Internal Server Error`: Error del servidor

**Nota**: Este endpoint está implementado en el controller pero **no está registrado en las rutas**, por lo que no es accesible actualmente.

### 5.2. Endpoints de Archivos

#### `POST /upload`
- **Descripción**: Sube un archivo (CV) al servidor
- **Método**: POST
- **Content-Type**: `multipart/form-data`
- **Body**: 
  - `file`: Archivo (PDF o DOCX, máx 10MB)
- **Respuestas**:
  - `200 OK`: Archivo subido exitosamente
    ```json
    {
      "filePath": "ruta/del/archivo",
      "fileType": "application/pdf"
    }
    ```
  - `400 Bad Request`: Tipo de archivo inválido
  - `500 Internal Server Error`: Error durante la subida

### 5.3. Endpoints Adicionales

#### `GET /`
- **Descripción**: Endpoint raíz
- **Método**: GET
- **Respuesta**: `200 OK` - "Hola LTI!"

### 5.4. Documentación API

- **Swagger/OpenAPI**: Existe un archivo `api-spec.yaml` con la especificación OpenAPI 3.0.0
- **Nota**: No hay integración de Swagger UI en el servidor actualmente (aunque las dependencias están instaladas)

---

## 6. Qué Falta para Tener un ATS Completo

Un ATS (Applicant Tracking System) completo requiere funcionalidades adicionales que actualmente **no están implementadas**. A continuación se detalla lo que falta:

### 6.1. Gestión de Ofertas de Trabajo (Jobs/Positions)

**Falta**:
- Modelo `Job` o `Position` en Prisma
- CRUD completo de ofertas de trabajo
- Campos necesarios:
  - Título del puesto
  - Descripción
  - Requisitos
  - Ubicación
  - Salario
  - Tipo de contrato (full-time, part-time, freelance)
  - Estado (abierta, cerrada, en pausa)
  - Fecha de publicación
  - Fecha de cierre

**Endpoints necesarios**:
- `GET /jobs` - Listar todas las ofertas
- `GET /jobs/:id` - Obtener oferta específica
- `POST /jobs` - Crear nueva oferta
- `PUT /jobs/:id` - Actualizar oferta
- `DELETE /jobs/:id` - Eliminar oferta

### 6.2. Sistema de Aplicaciones (Applications)

**Falta**:
- Modelo `Application` que relacione Candidatos con Ofertas
- Estados de aplicación:
  - Aplicado
  - En revisión
  - Entrevista programada
  - Entrevista completada
  - Oferta extendida
  - Aceptado
  - Rechazado
  - Retirado
- Historial de cambios de estado
- Notas y comentarios sobre cada aplicación

**Endpoints necesarios**:
- `POST /applications` - Crear nueva aplicación
- `GET /applications` - Listar aplicaciones (con filtros)
- `GET /applications/:id` - Obtener aplicación específica
- `PUT /applications/:id/status` - Cambiar estado de aplicación
- `POST /applications/:id/notes` - Añadir notas

### 6.3. Sistema de Búsqueda y Filtrado

**Falta**:
- Búsqueda de candidatos por:
  - Nombre
  - Email
  - Habilidades
  - Experiencia
  - Educación
- Filtros avanzados:
  - Por experiencia laboral
  - Por nivel educativo
  - Por ubicación
  - Por fecha de aplicación
- Ordenamiento (por fecha, relevancia, etc.)
- Paginación de resultados

**Endpoints necesarios**:
- `GET /candidates?search=...&filter=...&sort=...&page=...`

### 6.4. Gestión de Habilidades (Skills)

**Falta**:
- Modelo `Skill` en Prisma
- Relación muchos-a-muchos entre Candidatos y Habilidades
- Categorías de habilidades (técnicas, blandas, idiomas)
- Niveles de competencia (principiante, intermedio, avanzado)

**Endpoints necesarios**:
- `GET /skills` - Listar habilidades disponibles
- `POST /candidates/:id/skills` - Añadir habilidades a candidato
- `DELETE /candidates/:id/skills/:skillId` - Eliminar habilidad

### 6.5. Sistema de Evaluación y Puntuación

**Falta**:
- Sistema de puntuación de candidatos
- Criterios de evaluación:
  - Experiencia relevante
  - Educación
  - Habilidades técnicas
  - Compatibilidad cultural
- Comparación entre candidatos
- Rankings automáticos

### 6.6. Sistema de Entrevistas

**Falta**:
- Modelo `Interview` en Prisma
- Programación de entrevistas:
  - Fecha y hora
  - Tipo (presencial, remota, telefónica)
  - Entrevistadores asignados
  - Ubicación/URL
- Recordatorios y notificaciones
- Feedback de entrevistas
- Evaluación post-entrevista

**Endpoints necesarios**:
- `POST /interviews` - Programar entrevista
- `GET /interviews` - Listar entrevistas
- `PUT /interviews/:id` - Actualizar entrevista
- `POST /interviews/:id/feedback` - Añadir feedback

### 6.7. Sistema de Usuarios y Autenticación

**Falta**:
- Modelo `User` en Prisma
- Autenticación (JWT, OAuth, etc.)
- Roles y permisos:
  - Administrador
  - Reclutador
  - Gerente de contratación
  - Entrevistador
- Autorización basada en roles
- Gestión de sesiones

**Endpoints necesarios**:
- `POST /auth/login` - Iniciar sesión
- `POST /auth/logout` - Cerrar sesión
- `POST /auth/register` - Registrar usuario
- `GET /auth/me` - Obtener usuario actual

### 6.8. Notificaciones y Comunicación

**Falta**:
- Sistema de notificaciones:
  - Email
  - Notificaciones en la aplicación
  - SMS (opcional)
- Plantillas de email:
  - Confirmación de aplicación
  - Invitación a entrevista
  - Rechazo
  - Oferta de trabajo
- Historial de comunicaciones con candidatos

### 6.9. Dashboard y Reportes

**Falta**:
- Dashboard con métricas:
  - Total de candidatos
  - Ofertas abiertas
  - Aplicaciones por estado
  - Tiempo promedio de contratación
  - Tasa de conversión
- Gráficos y visualizaciones
- Reportes exportables (PDF, Excel)
- Análisis de tendencias

### 6.10. Integraciones

**Falta**:
- Integración con portales de empleo (LinkedIn, Indeed, etc.)
- Integración con calendarios (Google Calendar, Outlook)
- Integración con herramientas de videoconferencia (Zoom, Teams)
- API para integraciones de terceros
- Webhooks para eventos del sistema

### 6.11. Mejoras en Funcionalidades Existentes

#### Candidatos:
- ✅ Crear candidato (implementado)
- ❌ Listar candidatos (falta)
- ❌ Actualizar candidato (falta)
- ❌ Eliminar candidato (falta)
- ⚠️ Obtener por ID (implementado pero no enrutado)
- ❌ Exportar candidatos (falta)
- ❌ Importar candidatos desde CSV/Excel (falta)

#### CVs:
- ✅ Subir CV (implementado)
- ❌ Descargar CV (falta)
- ❌ Vista previa de CV (falta)
- ❌ Extracción automática de datos del CV (OCR/parsing) (falta)
- ❌ Comparación de CVs (falta)

### 6.12. Mejoras Técnicas Necesarias

#### Backend:
- ❌ Manejo de errores más robusto
- ❌ Logging estructurado
- ❌ Rate limiting
- ❌ Validación de entrada más exhaustiva
- ❌ Documentación API con Swagger UI integrado
- ❌ Tests de integración
- ❌ Tests end-to-end
- ❌ Configuración de variables de entorno más completa
- ❌ Manejo de migraciones de base de datos en producción
- ❌ Backup automático de base de datos

#### Frontend:
- ❌ Lista de candidatos con paginación
- ❌ Vista detallada de candidato
- ❌ Edición de candidatos
- ❌ Eliminación de candidatos
- ❌ Búsqueda y filtrado en frontend
- ❌ Manejo de errores más robusto
- ❌ Loading states mejorados
- ❌ Confirmaciones antes de acciones destructivas
- ❌ Validación de formularios en frontend
- ❌ Manejo de rutas (React Router configurado pero no usado completamente)
- ❌ Estado global (Context API o Redux)
- ❌ Tests de componentes

#### Base de Datos:
- ❌ Índices para mejorar rendimiento de búsquedas
- ❌ Soft deletes (eliminación lógica)
- ❌ Auditoría (campos created_at, updated_at, created_by, updated_by)
- ❌ Campos de timestamps en todos los modelos

### 6.13. Seguridad

**Falta**:
- ❌ Autenticación y autorización
- ❌ Validación de entrada en todos los endpoints
- ❌ Sanitización de datos
- ❌ Protección contra CSRF
- ❌ Protección contra XSS
- ❌ Encriptación de datos sensibles
- ❌ HTTPS en producción
- ❌ Política de CORS más restrictiva
- ❌ Rate limiting por IP/usuario

### 6.14. DevOps y Despliegue

**Falta**:
- ❌ Configuración de CI/CD
- ❌ Dockerización completa (solo DB está dockerizada)
- ❌ Configuración de staging/producción
- ❌ Monitoreo y alertas
- ❌ Health checks
- ❌ Documentación de despliegue

---

## Resumen Ejecutivo

### Estado Actual
El proyecto es un **MVP (Minimum Viable Product)** que permite:
- ✅ Crear candidatos con información personal, educativa y laboral
- ✅ Subir CVs (PDF/DOCX)
- ✅ Validación básica de datos
- ✅ Interfaz básica para añadir candidatos

### Porcentaje de Completitud Estimado
- **Funcionalidades Core**: ~15%
- **Gestión de Candidatos**: ~20%
- **Gestión de Ofertas**: 0%
- **Sistema de Aplicaciones**: 0%
- **Búsqueda y Filtrado**: 0%
- **Autenticación**: 0%
- **Reportes**: 0%

### Prioridades Recomendadas para Completar el ATS

1. **Alta Prioridad**:
   - Sistema de autenticación y usuarios
   - CRUD completo de candidatos (listar, actualizar, eliminar)
   - Modelo y CRUD de ofertas de trabajo
   - Modelo de aplicaciones (relación candidato-oferta)
   - Búsqueda básica de candidatos

2. **Media Prioridad**:
   - Sistema de entrevistas
   - Dashboard con métricas básicas
   - Notificaciones por email
   - Filtros avanzados

3. **Baja Prioridad**:
   - Integraciones externas
   - Reportes avanzados
   - Extracción automática de CVs
   - Análisis predictivo

---

*Análisis generado el: $(date)*
*Versión del proyecto: Ver archivo VERSION*

