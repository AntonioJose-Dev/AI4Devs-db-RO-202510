# 🔍 AUDITORÍA EXHAUSTIVA DEL SCHEMA PRISMA - ATS LTI

**Fecha:** 2025-01-XX  
**Auditor:** Arquitecto Senior de Bases de Datos  
**Sistema:** ATS (Applicant Tracking System)  
**Stack:** Node.js + Prisma 5 + PostgreSQL 14+  
**Escala Esperada:** 50,000+ candidatos, 1,000+ posiciones simultáneas, Multi-tenant

---

## 📊 RESUMEN EJECUTIVO

**SCORE FINAL: 5.5/10**

El schema actual es funcional pero presenta **deficiencias críticas** que impedirán el escalado a producción enterprise. Requiere correcciones inmediatas antes de desplegar.

### TOP 3 CAMBIOS OBLIGATORIOS ANTES DE PRODUCCIÓN:

1. **🔴 CRÍTICO:** Implementar multi-tenancy con `tenantId` en todas las tablas + índices compuestos
2. **🔴 CRÍTICO:** Añadir soft-deletes (`deletedAt`) en tablas críticas (Candidate, Application, Position)
3. **🔴 CRÍTICO:** Corregir constraint UNIQUE faltante en Application (positionId + candidateId) y añadir índices compuestos críticos

---

## 🔴 PROBLEMAS CRÍTICOS (Bloquean Producción)

### 1. FALTA MULTI-TENANCY COMPLETO
**PROBLEMA:** El schema NO soporta multi-tenancy de forma segura. Solo `Company` tiene relación con `Employee` y `Position`, pero `Candidate` y `Application` no tienen forma de filtrar por tenant.

**IMPACTO:** 
- **Fuga de datos entre empresas:** Un candidato podría ver aplicaciones de otras empresas
- **Imposible escalar:** No se puede particionar por tenant
- **Violación de GDPR:** Datos de múltiples empresas mezclados sin aislamiento

**SOLUCIÓN:**
```prisma
model Candidate {
  id              Int               @id @default(autoincrement())
  companyId       Int               // AÑADIR: Relación con Company
  company         Company           @relation(fields: [companyId], references: [id], onDelete: Cascade)
  firstName       String            @db.VarChar(100)
  lastName        String            @db.VarChar(100)
  email           String            @db.VarChar(255)  // Quitar @unique global
  // ... resto de campos
  
  @@unique([companyId, email])  // Email único POR empresa
  @@index([companyId])
  @@index([companyId, email])
  @@index([companyId, firstName, lastName])
}

model Application {
  id             Int              @id @default(autoincrement())
  positionId     Int
  candidateId    Int
  // ... resto de campos
  
  @@unique([positionId, candidateId])  // AÑADIR: Un candidato no puede aplicar dos veces a la misma posición
  @@index([positionId, status])       // AÑADIR: Búsqueda frecuente
  @@index([candidateId, status])      // AÑADIR: Búsqueda frecuente
}
```

---

### 2. FALTA SOFT-DELETE EN TABLAS CRÍTICAS
**PROBLEMA:** No hay `deletedAt` en `Candidate`, `Application`, `Position`, `Employee`. Solo hay `onDelete: Cascade` que elimina físicamente.

**IMPACTO:**
- **Pérdida de datos históricos:** Eliminar un candidato borra todas sus aplicaciones e historial
- **Imposible auditoría:** No se puede rastrear quién eliminó qué y cuándo
- **Violación de compliance:** En muchos países se requiere retención de datos de candidatos

**SOLUCIÓN:**
```prisma
model Candidate {
  id              Int               @id @default(autoincrement())
  // ... campos existentes
  deletedAt       DateTime?         // AÑADIR
  deletedById     Int?              // AÑADIR: Auditoría
  deletedBy       Employee?         @relation("DeletedBy", fields: [deletedById], references: [id])
  
  @@index([deletedAt])  // AÑADIR: Para filtrar activos eficientemente
}

model Application {
  id             Int              @id @default(autoincrement())
  // ... campos existentes
  deletedAt      DateTime?        // AÑADIR
  
  @@index([deletedAt])
}

model Position {
  id                 Int              @id @default(autoincrement())
  // ... campos existentes
  deletedAt           DateTime?        // AÑADIR
  
  @@index([deletedAt])
}

model Employee {
  id        Int            @id @default(autoincrement())
  // ... campos existentes
  deletedAt DateTime?      // AÑADIR
  
  @@index([deletedAt])
}
```

---

### 3. CONSTRAINT UNIQUE FALTANTE EN APPLICATION
**PROBLEMA:** No hay constraint que impida que un candidato aplique dos veces a la misma posición.

**IMPACTO:**
- **Datos duplicados:** Un candidato puede tener múltiples aplicaciones a la misma posición
- **Problemas de negocio:** Confusión en el proceso de selección
- **Queries complejas:** Necesidad de DISTINCT o GROUP BY innecesarios

**SOLUCIÓN:**
```prisma
model Application {
  id             Int              @id @default(autoincrement())
  positionId     Int
  candidateId    Int
  // ... resto de campos
  
  @@unique([positionId, candidateId])  // AÑADIR: Un candidato solo puede aplicar una vez por posición
}
```

---

### 4. FALTAN ÍNDICES COMPUESTOS CRÍTICOS
**PROBLEMA:** Faltan índices compuestos para queries frecuentes en producción.

**IMPACTO:**
- **Queries lentas:** Búsquedas por posición + estado, candidato + estado serán lentas
- **Full table scans:** PostgreSQL hará scans completos en tablas grandes
- **Timeout en producción:** Con 50K+ registros, queries sin índices adecuados fallarán

**SOLUCIÓN:**
```prisma
model Application {
  // ... campos existentes
  
  @@index([positionId, status])        // AÑADIR: "Dame todas las aplicaciones PENDING de esta posición"
  @@index([candidateId, status])       // AÑADIR: "Dame todas las aplicaciones ACCEPTED de este candidato"
  @@index([positionId, applicationDate])  // AÑADIR: Ordenar aplicaciones por fecha
}

model Position {
  // ... campos existentes
  
  @@index([companyId, status])         // AÑADIR: "Dame todas las posiciones OPEN de esta empresa"
  @@index([companyId, isVisible])      // AÑADIR: "Dame posiciones visibles por empresa"
  @@index([status, applicationDeadline])  // AÑADIR: Posiciones abiertas ordenadas por deadline
}

model Interview {
  // ... campos existentes
  
  @@index([applicationId, result])     // AÑADIR: "Dame entrevistas PASSED de esta aplicación"
  @@index([employeeId, interviewDate]) // AÑADIR: "Dame entrevistas de este empleado ordenadas por fecha"
  @@index([interviewDate, result])    // AÑADIR: Análisis de resultados por fecha
}

model Employee {
  // ... campos existentes
  
  @@index([companyId, isActive, role])  // AÑADIR: "Dame RECRUITERS activos de esta empresa"
}
```

---

### 5. TAMAÑO DE DECIMAL INSUFICIENTE PARA SALARIOS
**PROBLEMA:** `Decimal(10, 2)` solo permite hasta 99,999,999.99. Insuficiente para salarios en USD/EUR de ejecutivos senior.

**IMPACTO:**
- **Overflow:** Salarios de C-level (500K+) no cabrán
- **Pérdida de precisión:** Redondeos incorrectos
- **Error en producción:** Insert fallará silenciosamente o truncará

**SOLUCIÓN:**
```prisma
model Position {
  // ... campos existentes
  salaryMin       Decimal?         @db.Decimal(12, 2)  // Cambiar de 10,2 a 12,2
  salaryMax       Decimal?         @db.Decimal(12, 2)  // Permite hasta 9,999,999,999.99
}
```

---

### 6. FALTA VALIDACIÓN DE RANGO SALARIAL
**PROBLEMA:** No hay constraint CHECK que valide que `salaryMin <= salaryMax`.

**IMPACTO:**
- **Datos inválidos:** Posiciones con salario mínimo mayor que máximo
- **Errores en frontend:** UI mostrará rangos imposibles
- **Problemas de negocio:** Confusión en candidatos

**SOLUCIÓN:**
```prisma
model Position {
  // ... campos existentes
  salaryMin       Decimal?         @db.Decimal(12, 2)
  salaryMax       Decimal?         @db.Decimal(12, 2)
  
  // Nota: Prisma no soporta CHECK directamente, usar migración SQL raw:
  // ALTER TABLE "Position" ADD CONSTRAINT "check_salary_range" 
  // CHECK (salaryMin IS NULL OR salaryMax IS NULL OR salaryMin <= salaryMax);
}
```

---

## 🟠 PROBLEMAS DE ALTA PRIORIDAD (Impactan Performance/Seguridad)

### 7. ÍNDICE INNECESARIO EN INTERVIEWFLOW.description
**PROBLEMA:** `@@index([description])` en `InterviewFlow` es innecesario. `description` es un campo largo (500 chars) y no se busca por él.

**IMPACTO:**
- **Overhead de escritura:** Cada INSERT/UPDATE actualiza un índice innecesario
- **Espacio desperdiciado:** Índices ocupan espacio en disco
- **Mantenimiento innecesario:** PostgreSQL mantiene índices en cada cambio

**SOLUCIÓN:**
```prisma
model InterviewFlow {
  id          Int            @id @default(autoincrement())
  description String         @db.VarChar(500)
  positions   Position[]
  steps       InterviewStep[]
  createdAt   DateTime       @default(now())
  updatedAt   DateTime       @updatedAt
  
  // ELIMINAR: @@index([description])
}
```

---

### 8. FALTA ÍNDICE EN CANDIDATE.phone PARA BÚSQUEDA
**PROBLEMA:** `phone` no tiene índice pero es campo de búsqueda frecuente.

**IMPACTO:**
- **Búsquedas lentas:** Buscar candidato por teléfono hará full table scan
- **UX degradada:** Tiempos de respuesta altos en búsquedas

**SOLUCIÓN:**
```prisma
model Candidate {
  // ... campos existentes
  
  @@index([phone])  // AÑADIR: Búsqueda por teléfono
  @@index([companyId, phone])  // AÑADIR: Búsqueda por teléfono dentro de empresa
}
```

---

### 9. FALTA ÍNDICE PARCIAL PARA POSICIONES VISIBLES
**PROBLEMA:** No hay índice parcial para `Position.isVisible = true`, que es el caso más común.

**IMPACTO:**
- **Queries lentas:** "Dame todas las posiciones visibles" escanea todas las posiciones
- **Escalabilidad:** Con miles de posiciones (muchas DRAFT/CLOSED), query será lenta

**SOLUCIÓN:**
```prisma
model Position {
  // ... campos existentes
  
  // AÑADIR índice parcial (requiere migración SQL raw):
  // CREATE INDEX idx_position_visible_active 
  // ON "Position"(companyId, status, applicationDeadline) 
  // WHERE isVisible = true AND status = 'OPEN';
}
```

---

### 10. FALTA VALIDACIÓN DE FECHAS EN EDUCATION/WORKEXPERIENCE
**PROBLEMA:** No hay constraint que valide que `endDate >= startDate`.

**IMPACTO:**
- **Datos inválidos:** Experiencias con fecha fin anterior a inicio
- **Errores en cálculos:** Cálculo de años de experiencia incorrecto

**SOLUCIÓN:**
```prisma
// Migración SQL raw necesaria:
// ALTER TABLE "Education" ADD CONSTRAINT "check_education_dates" 
// CHECK (endDate IS NULL OR endDate >= startDate);
//
// ALTER TABLE "WorkExperience" ADD CONSTRAINT "check_work_dates" 
// CHECK (endDate IS NULL OR endDate >= startDate);
```

---

### 11. FALTA ÍNDICE EN APPLICATION.applicationDate PARA ORDENAMIENTO
**PROBLEMA:** Aunque hay `@@index([applicationDate])`, falta índice compuesto para ordenar por fecha dentro de una posición.

**IMPACTO:**
- **Ordenamiento lento:** "Dame aplicaciones de esta posición ordenadas por fecha" será lenta

**SOLUCIÓN:**
```prisma
model Application {
  // ... campos existentes
  
  @@index([positionId, applicationDate])  // Ya está, pero verificar que esté DESC
}
```

---

### 12. FALTA CAMPO DE AUDITORÍA createdBy/updatedBy
**PROBLEMA:** No hay campos que registren quién creó/modificó cada registro.

**IMPACTO:**
- **Imposible auditoría:** No se puede rastrear cambios
- **Compliance:** Requisitos legales de trazabilidad no cumplidos
- **Debugging:** Difícil identificar origen de datos erróneos

**SOLUCIÓN:**
```prisma
model Candidate {
  // ... campos existentes
  createdById    Int?
  createdBy      Employee?  @relation("CreatedBy", fields: [createdById], references: [id])
  updatedById    Int?
  updatedBy      Employee?  @relation("UpdatedBy", fields: [updatedById], references: [id])
}

model Application {
  // ... campos existentes
  createdById    Int?
  createdBy      Employee?  @relation("ApplicationCreatedBy", fields: [createdById], references: [id])
}

model Position {
  // ... campos existentes
  createdById    Int?
  createdBy      Employee?  @relation("PositionCreatedBy", fields: [createdById], references: [id])
}
```

---

### 13. FALTA ÍNDICE GIN PARA FULL-TEXT SEARCH
**PROBLEMA:** No hay soporte para búsqueda full-text en campos `Text` (description, jobDescription, requirements).

**IMPACTO:**
- **Búsquedas lentas:** Buscar "JavaScript developer" en descripciones hará LIKE '%javascript%' (muy lento)
- **Escalabilidad:** Con miles de posiciones, búsquedas de texto serán inaceptables

**SOLUCIÓN:**
```prisma
model Position {
  // ... campos existentes
  
  // AÑADIR migración SQL raw para índices GIN:
  // CREATE INDEX idx_position_description_gin ON "Position" 
  // USING gin(to_tsvector('spanish', coalesce(description, '') || ' ' || coalesce("jobDescription", '')));
  //
  // CREATE INDEX idx_position_requirements_gin ON "Position" 
  // USING gin(to_tsvector('spanish', coalesce(requirements, '')));
}
```

---

## 🟡 PROBLEMAS DE PRIORIDAD MEDIA (Mejoras Recomendadas)

### 14. ENUMS PODRÍAN SER TABLAS PARA ESCALABILIDAD
**PROBLEMA:** Los enums (`EmployeeRole`, `PositionStatus`, etc.) están hardcodeados. Si necesitas añadir valores, requiere migración.

**IMPACTO:**
- **Rigidez:** Cambios requieren deploy
- **Multi-idioma:** Difícil internacionalizar valores de enum
- **Metadata:** No se puede añadir descripción, color, orden a enums

**SOLUCIÓN (Opcional):**
```prisma
model EmployeeRole {
  id          Int        @id @default(autoincrement())
  code        String     @unique @db.VarChar(50)  // RECRUITER, ADMIN, etc.
  name        String     @db.VarChar(100)
  description String?    @db.Text
  employees   Employee[]
  createdAt   DateTime   @default(now())
  updatedAt   DateTime   @updatedAt
  
  @@index([code])
}
```

**Nota:** Para MVP, los enums están bien. Considerar tablas solo si necesitas flexibilidad extrema.

---

### 15. FALTA TABLA DE CATÁLOGO PARA TIPOS DE ARCHIVO
**PROBLEMA:** `Resume.fileType` es String libre. Debería ser enum o tabla de catálogo.

**IMPACTO:**
- **Inconsistencias:** "application/pdf" vs "pdf" vs "PDF"
- **Validación difícil:** No hay lista centralizada de tipos permitidos

**SOLUCIÓN:**
```prisma
enum ResumeFileType {
  PDF
  DOCX
  DOC
  TXT
}

model Resume {
  id          Int            @id @default(autoincrement())
  filePath    String         @db.VarChar(500)
  fileType    ResumeFileType  // Cambiar de String a Enum
  // ... resto de campos
}
```

---

### 16. FALTA VALIDACIÓN DE SCORE EN INTERVIEW
**PROBLEMA:** `Interview.score` es `Int?` sin rango. No hay constraint que valide 0-100 o similar.

**IMPACTO:**
- **Datos inválidos:** Scores negativos o > 100
- **Inconsistencia:** Diferentes escalas entre entrevistas

**SOLUCIÓN:**
```prisma
// Migración SQL raw:
// ALTER TABLE "Interview" ADD CONSTRAINT "check_score_range" 
// CHECK (score IS NULL OR (score >= 0 AND score <= 100));
```

---

### 17. FALTA ÍNDICE EN INTERVIEW.interviewDate PARA RANGOS
**PROBLEMA:** Aunque hay índice en `interviewDate`, falta índice compuesto para queries de rango por empleado.

**IMPACTO:**
- **Queries lentas:** "Dame entrevistas de este empleado entre fecha X e Y" será lenta

**SOLUCIÓN:**
```prisma
model Interview {
  // ... campos existentes
  
  @@index([employeeId, interviewDate])  // Ya existe, verificar
}
```

---

### 18. FALTA VALIDACIÓN DE orderIndex EN INTERVIEWSTEP
**PROBLEMA:** `InterviewStep.orderIndex` no tiene constraint que valide que sea único dentro de un `interviewFlowId` (aunque hay `@@unique([interviewFlowId, orderIndex])`).

**IMPACTO:**
- **Datos inválidos:** Aunque hay unique constraint, no valida que orderIndex sea >= 0

**SOLUCIÓN:**
```prisma
// Migración SQL raw:
// ALTER TABLE "InterviewStep" ADD CONSTRAINT "check_order_index" 
// CHECK (orderIndex >= 0);
```

---

### 19. FALTA TABLA DE HISTORIAL DE CAMBIOS DE ESTADO
**PROBLEMA:** No hay forma de rastrear cambios de estado en `Application` o `Position`.

**IMPACTO:**
- **Pérdida de historial:** No se sabe cuándo cambió una aplicación de PENDING a REVIEWING
- **Analytics imposibles:** No se puede calcular tiempo promedio en cada estado

**SOLUCIÓN:**
```prisma
model ApplicationStatusHistory {
  id            Int              @id @default(autoincrement())
  applicationId Int
  application   Application       @relation(fields: [applicationId], references: [id], onDelete: Cascade)
  oldStatus     ApplicationStatus?
  newStatus     ApplicationStatus
  changedById   Int
  changedBy     Employee          @relation(fields: [changedById], references: [id])
  changedAt     DateTime          @default(now())
  notes          String?          @db.Text
  
  @@index([applicationId])
  @@index([changedAt])
}
```

---

### 20. FALTA VALIDACIÓN DE EMAIL ÚNICO GLOBAL (CON MULTI-TENANCY)
**PROBLEMA:** Con multi-tenancy, el email debe ser único POR empresa, no globalmente.

**IMPACTO:**
- **Ya cubierto en problema #1:** Con `@@unique([companyId, email])` se resuelve

---

## 🟢 PROBLEMAS DE PRIORIDAD BAJA (Nice-to-Have)

### 21. FALTA CAMPO version PARA OPTIMISTIC LOCKING
**PROBLEMA:** No hay campo `version` para prevenir race conditions en updates concurrentes.

**IMPACTO:**
- **Race conditions:** Dos usuarios actualizando el mismo registro simultáneamente pueden sobrescribir cambios

**SOLUCIÓN:**
```prisma
model Candidate {
  // ... campos existentes
  version       Int       @default(1)  // AÑADIR: Para optimistic locking
}
```

---

### 22. FALTA TABLA DE TAGS/SKILLS
**PROBLEMA:** No hay forma de etiquetar candidatos o posiciones con habilidades/tags.

**IMPACTO:**
- **Búsqueda limitada:** No se puede buscar "candidatos con Python y React"
- **Matching imposible:** No se puede hacer matching automático candidato-posición

**SOLUCIÓN:**
```prisma
model Skill {
  id          Int            @id @default(autoincrement())
  name        String         @unique @db.VarChar(100)
  category    String?        @db.VarChar(50)  // TECHNICAL, SOFT, LANGUAGE
  candidates  CandidateSkill[]
  positions   PositionSkill[]
  createdAt   DateTime       @default(now())
  
  @@index([name])
  @@index([category])
}

model CandidateSkill {
  id          Int       @id @default(autoincrement())
  candidateId Int
  candidate   Candidate @relation(fields: [candidateId], references: [id], onDelete: Cascade)
  skillId     Int
  skill       Skill     @relation(fields: [skillId], references: [id], onDelete: Restrict)
  level       Int?      // 1-5 o similar
  verified    Boolean   @default(false)
  
  @@unique([candidateId, skillId])
  @@index([candidateId])
  @@index([skillId])
}
```

---

### 23. FALTA TABLA DE NOTIFICACIONES
**PROBLEMA:** No hay forma de registrar notificaciones enviadas a candidatos.

**IMPACTO:**
- **Duplicados:** Se pueden enviar múltiples emails de invitación
- **Sin historial:** No se sabe qué se comunicó a quién

**SOLUCIÓN:**
```prisma
model Notification {
  id            Int            @id @default(autoincrement())
  candidateId   Int?
  candidate     Candidate?     @relation(fields: [candidateId], references: [id], onDelete: Cascade)
  employeeId    Int?
  employee      Employee?      @relation(fields: [employeeId], references: [id], onDelete: Cascade)
  type          String         @db.VarChar(50)  // EMAIL, SMS, IN_APP
  subject       String?        @db.VarChar(255)
  body          String         @db.Text
  sentAt        DateTime       @default(now())
  status        String         @db.VarChar(20)  // SENT, FAILED, PENDING
  errorMessage  String?        @db.Text
  
  @@index([candidateId])
  @@index([employeeId])
  @@index([sentAt])
  @@index([status])
}
```

---

### 24. FALTA TABLA DE COMENTARIOS/NOTAS COMPARTIDAS
**PROBLEMA:** `Application.notes` es un campo simple. No hay forma de tener múltiples notas con autor y timestamp.

**IMPACTO:**
- **Colaboración limitada:** Múltiples reclutadores no pueden añadir notas independientes
- **Sin historial:** No se sabe quién escribió qué y cuándo

**SOLUCIÓN:**
```prisma
model ApplicationNote {
  id            Int            @id @default(autoincrement())
  applicationId Int
  application   Application    @relation(fields: [applicationId], references: [id], onDelete: Cascade)
  employeeId    Int
  employee      Employee       @relation(fields: [employeeId], references: [id], onDelete: Restrict)
  note          String         @db.Text
  isPrivate     Boolean        @default(false)
  createdAt     DateTime       @default(now())
  updatedAt     DateTime       @updatedAt
  
  @@index([applicationId])
  @@index([employeeId])
  @@index([createdAt])
}
```

---

### 25. FALTA TABLA DE ARCHIVOS ADJUNTOS
**PROBLEMA:** Solo hay `Resume` para CVs. No hay forma de adjuntar otros documentos (certificados, portfolios, etc.).

**IMPACTO:**
- **Funcionalidad limitada:** No se pueden adjuntar documentos adicionales a aplicaciones

**SOLUCIÓN:**
```prisma
enum DocumentType {
  RESUME
  COVER_LETTER
  PORTFOLIO
  CERTIFICATE
  OTHER
}

model Document {
  id            Int            @id @default(autoincrement())
  candidateId   Int
  candidate     Candidate      @relation(fields: [candidateId], references: [id], onDelete: Cascade)
  applicationId Int?
  application   Application?   @relation(fields: [applicationId], references: [id], onDelete: Cascade)
  filePath      String         @db.VarChar(500)
  fileType      String         @db.VarChar(50)
  documentType  DocumentType
  name          String         @db.VarChar(255)
  uploadedAt    DateTime       @default(now())
  
  @@index([candidateId])
  @@index([applicationId])
  @@index([documentType])
}
```

---

## 📈 ANÁLISIS DE NORMALIZACIÓN

### ✅ CUMPLE 3FN (Tercera Forma Normal)
El schema está bien normalizado:
- No hay dependencias transitivas
- Cada tabla tiene una clave primaria única
- Las relaciones están correctamente definidas

### ⚠️ REDUNDANCIAS MENORES
- `Position.description` y `Position.jobDescription` podrían ser redundantes (verificar uso)
- `Position.companyDescription` podría estar en tabla `Company` (pero aceptable para denormalización estratégica)

### ✅ TABLAS DE CATÁLOGO ADECUADAS
- `InterviewType` está correctamente separado
- `InterviewFlow` y `InterviewStep` están bien estructurados

---

## 🔗 ANÁLISIS DE RELACIONES

### ✅ onDelete APROPIADOS
- `Cascade` en dependencias fuertes (Education → Candidate) ✓
- `Restrict` en referencias de catálogo (Position → InterviewFlow) ✓

### ⚠️ RELACIONES BIDIRECCIONALES
Todas las relaciones están correctamente definidas en ambos lados.

### ⚠️ RIESGO DE CASCADAS PELIGROSAS
- `Application.onDelete: Cascade` desde `Position` y `Candidate` es correcto
- `Interview.onDelete: Cascade` desde `Application` es correcto
- **CUIDADO:** Eliminar un `Candidate` eliminará todas sus `Application` e `Interview`. Con soft-delete se mitiga.

---

## 📏 ANÁLISIS DE TIPOS DE DATO

### ✅ VarChar ADECUADOS
- `email`: 255 ✓
- `firstName/lastName`: 100 ✓
- `phone`: 15 (suficiente para internacional) ✓
- `address`: 100 (podría ser corto para direcciones internacionales, pero aceptable)

### ⚠️ DECIMAL INSUFICIENTE
- `salaryMin/Max`: `Decimal(10,2)` → Cambiar a `Decimal(12,2)` (ver problema #5)

### ✅ FALTAN CONSTRAINTS CHECK
- Validación de rangos salariales (ver problema #6)
- Validación de fechas (ver problema #10)
- Validación de scores (ver problema #16)

---

## ⚡ ANÁLISIS DE PERFORMANCE

### 🔴 QUERIES QUE SERÁN LENTAS:

1. **"Dame todas las posiciones visibles de una empresa"**
   - **Problema:** Falta índice compuesto `[companyId, isVisible, status]`
   - **Solución:** Ver problema #9

2. **"Buscar candidatos por nombre dentro de una empresa"**
   - **Problema:** Con multi-tenancy, falta índice `[companyId, firstName, lastName]`
   - **Solución:** Ver problema #1

3. **"Búsqueda full-text en descripciones de posiciones"**
   - **Problema:** Sin índices GIN, LIKE será muy lento
   - **Solución:** Ver problema #13

4. **"Dame aplicaciones de una posición ordenadas por fecha"**
   - **Problema:** Índice existe pero verificar orden DESC
   - **Solución:** Ver problema #11

### ✅ OPTIMIZACIONES CRÍTICAS RECOMENDADAS:

1. **Particionamiento por tenant:**
   ```sql
   -- Particionar Application por companyId (después de añadir companyId)
   CREATE TABLE "Application_tenant_1" PARTITION OF "Application" 
   FOR VALUES WITH (companyId = 1);
   ```

2. **Índices parciales para estados comunes:**
   ```sql
   CREATE INDEX idx_application_active 
   ON "Application"(positionId, applicationDate) 
   WHERE deletedAt IS NULL AND status IN ('PENDING', 'REVIEWING', 'SHORTLISTED');
   ```

3. **Materialized Views para dashboards:**
   ```sql
   CREATE MATERIALIZED VIEW mv_company_stats AS
   SELECT 
     companyId,
     COUNT(DISTINCT candidateId) as total_candidates,
     COUNT(*) FILTER (WHERE status = 'ACCEPTED') as accepted_applications
   FROM "Application"
   WHERE deletedAt IS NULL
   GROUP BY companyId;
   ```

---

## 📊 ANÁLISIS DE ESCALABILIDAD

### ✅ SOPORTA MULTI-TENANCY (Después de correcciones)
Con los cambios del problema #1, el schema soportará multi-tenancy.

### ⚠️ SOFT-DELETES NECESARIOS
Ver problema #2. Crítico para escalabilidad.

### 📈 TABLAS QUE CRECERÁN MÁS RÁPIDO:

1. **`Application`:** ~50K candidatos × promedio 3 aplicaciones = 150K registros
2. **`Interview`:** ~150K aplicaciones × promedio 2 entrevistas = 300K registros
3. **`Candidate`:** 50K registros

### ✅ PARTICIONAMIENTO RECOMENDADO:

```sql
-- Particionar Application por año (range partitioning)
CREATE TABLE "Application_2024" PARTITION OF "Application"
FOR VALUES FROM ('2024-01-01') TO ('2025-01-01');

CREATE TABLE "Application_2025" PARTITION OF "Application"
FOR VALUES FROM ('2025-01-01') TO ('2026-01-01');
```

---

## 🔒 ANÁLISIS DE SEGURIDAD

### 🔴 FALTAN CAMPOS DE AUDITORÍA
Ver problema #12. Crítico para compliance.

### ⚠️ ROW LEVEL SECURITY (RLS) NECESARIO
Con multi-tenancy, PostgreSQL RLS sería ideal:

```sql
-- Después de añadir companyId a todas las tablas
ALTER TABLE "Candidate" ENABLE ROW LEVEL SECURITY;

CREATE POLICY candidate_tenant_isolation ON "Candidate"
  FOR ALL
  USING (companyId = current_setting('app.current_company_id')::int);
```

### ⚠️ VERSIONADO DE DATOS
No hay versionado histórico. Considerar:
- Tabla de auditoría separada
- Temporal tables de PostgreSQL
- Event sourcing (overkill para MVP)

---

## 🎯 BEST PRACTICES PRISMA

### ✅ CONVENCIONES DE NOMBRES
- Modelos: PascalCase ✓
- Campos: camelCase ✓
- Enums: PascalCase ✓

### ⚠️ ANTI-PATTERNS DETECTADOS:

1. **Índice innecesario:** `InterviewFlow.description` (ver problema #7)
2. **Falta @@map:** Si necesitas nombres de tabla legacy, usar `@@map("legacy_table_name")`
3. **Falta @db.Index:** Para índices con opciones específicas (parciales, únicos con condiciones)

### ✅ RELACIONES BIEN DEFINIDAS
Todas las relaciones tienen `fields` y `references` correctos.

---

## 📋 CHECKLIST DE CORRECCIONES PRIORITARIAS

### 🔴 CRÍTICO (Hacer ANTES de producción):
- [ ] Añadir `companyId` a `Candidate` y `Application`
- [ ] Implementar soft-deletes (`deletedAt`) en tablas críticas
- [ ] Añadir `@@unique([positionId, candidateId])` en `Application`
- [ ] Cambiar `Decimal(10,2)` a `Decimal(12,2)` en salarios
- [ ] Añadir índices compuestos críticos (ver problema #4)
- [ ] Añadir campos de auditoría (`createdBy`, `updatedBy`)

### 🟠 ALTO (Hacer en primera iteración):
- [ ] Eliminar índice innecesario en `InterviewFlow.description`
- [ ] Añadir índices parciales para posiciones visibles
- [ ] Añadir constraints CHECK para validaciones
- [ ] Implementar índices GIN para full-text search

### 🟡 MEDIO (Planificar para siguientes sprints):
- [ ] Tabla de historial de cambios de estado
- [ ] Sistema de tags/skills
- [ ] Tabla de notificaciones
- [ ] Tabla de comentarios compartidos

### 🟢 BAJO (Nice-to-have):
- [ ] Optimistic locking con `version`
- [ ] Tabla de documentos adicionales
- [ ] Materialized views para dashboards
- [ ] Particionamiento por año

---

## 🎯 SCORE FINAL: 5.5/10

### Desglose:
- **Normalización:** 8/10 (Bien estructurado)
- **Índices:** 4/10 (Faltan críticos)
- **Relaciones:** 7/10 (Bien definidas, falta multi-tenancy)
- **Tipos de Dato:** 6/10 (Decimal insuficiente)
- **Performance:** 4/10 (Faltan índices compuestos)
- **Escalabilidad:** 3/10 (Sin multi-tenancy, sin soft-deletes)
- **Seguridad:** 4/10 (Falta auditoría)
- **Best Practices:** 7/10 (Buenas convenciones)

### Conclusión:
El schema es **funcional para MVP** pero **NO está listo para producción enterprise**. Requiere las correcciones críticas antes de escalar.

---

**Fin del Informe de Auditoría**

