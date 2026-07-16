# We One v1 — PWA multi-tenant de productividad y bonos

## Why

Las empresas de la cartera de consultoría de Daniel miden hoy la productividad de sus colaboradores (checklists, puntualidad, metas, evaluación de pares) en hojas de Excel dispersas, y el cálculo de bonos semanales/trimestrales es manual, lento y difícil de auditar. We One convierte esa metodología ya probada (Hotel Mariposa la opera completa en Excel) en una PWA multi-tenant donde el colaborador ve su resultado en vivo y se vuelve autogestionable, y la empresa obtiene un cálculo de bonos determinista, inmutable tras firma y defendible ante reclamos. Hotel Mariposa es el piloto y hay más empresas listas en corto plazo.

## What Changes

Proyecto greenfield: no existe código previo. Se construye la v1 completa:

- App PWA instalable (Next.js + Supabase), Android-first, con checklist offline-first y sincronización.
- Multi-tenant desde el día uno: toda entidad cuelga de `company_id`; onboarding asistido (Daniel/Paola configuran cada empresa), sin self-service.
- Cuatro niveles de rol: super-admin de plataforma (mínimo: crear/gestionar empresas), admin de empresa (RH/dirección), jefe de área, colaborador.
- Autenticación por invitación: el jefe/admin da de alta al empleado y le envía invitación; login por OTP SMS o email personal. Nadie se auto-registra.
- Tabla valorativa semanal configurable por puesto (rubros con pesos que suman 100%) + motor de reglas por catálogo: ~10–12 plantillas parametrizables (retardos escalonados, evento único, contador con umbral, escalación entre semanas). Sin constructor genérico de reglas.
- Check-in de puntualidad con geolocalización, online-only con timestamp de servidor (reuso adaptado del código de Chekly, licenciado como aportación de Paola).
- Checklists diarias/semanales/mensuales por puesto como datos estructurados; el colaborador marca (offline capaz), el jefe audita.
- Metas semanales obligatoriamente cuantificadas (descripción + cantidad + unidad); avance en unidades; validación del jefe al cierre.
- Evaluación de pares 1–5 derivada del organigrama, anonimato asimétrico (evaluado ve solo su promedio; jefe/RH ven autores), observación obligatoria si ≤3; enviar evaluaciones es actividad del checklist propio.
- Ciclo semanal: resultado preliminar visible en vivo; ventana de firma del jefe (lunes–martes) para auditar; tras firma o vencimiento el resultado es inmutable; correcciones posteriores solo como ajustes auditados.
- Ausencias justificadas: día justificado se excluye del denominador; semana completa ausente se excluye de promedios y congela escalación; justificación tipificada cargada por jefe/RH.
- Bonos: la app calcula y reporta, nunca paga. Bono individual semanal por puesto (con override por empleado); bono grupal trimestral con monto/utilidades de carga manual y reparto ponderado configurable. Export CSV para nómina.
- Escalación de consecuencias: la app automatiza solo efectos sobre el bono (máquina de estados: normal → gracia → carta pendiente → bonos suspendidos → alerta de rescisión); las acciones sobre el empleo las confirma un humano con registro auditado.
- Horarios: horario semanal simple por colaborador (hora de entrada por día + descansos), vigencia solo hacia adelante, tolerancia de retardo configurable por empresa. Sin gestor de turnos.
- Alertas proactivas push (avance de checklist/meta bajo umbral a cierta hora, check-in faltante) + jobs programados (cierre semanal, ventana de firma).
- Dashboards fijos por rol (colaborador/jefe/admin) sobre datos ya capturados; métricas cuantitativas crudas separadas del cálculo valorativo. Sin constructor de reportes.

Fuera de alcance v1 (roadmap registrado): portal super-admin completo (v2), self-service de empresas (v2), templates comunitarios de checklists (v2/v3), gestor de turnos (v2/v3), pagos in-app (v3/v4), extracción de manuales PDF (v3/v4), app móvil nativa (v2/v3 — por eso toda la lógica de negocio vive del lado del servidor).

Decisiones confirmadas por Daniel (2026-07-16): prorrateo del bono en semana parcial (configurable por empresa, default prorrateado) y anonimato asimétrico de la evaluación de pares. Pendiente único: reglamento real de Mariposa para la prueba de fuego del catálogo de reglas antes de codear el motor.

Idioma: toda la plataforma (UI, notificaciones, mensajes de error, reportes) SHALL estar en español mexicano (es-MX). La v1 no incluye otros idiomas; los textos se centralizan para habilitar locales futuros sin reescritura.

## Capabilities

### New Capabilities

- `tenancy-and-roles`: multi-tenancy por `company_id`, aislamiento entre empresas, jerarquía organizacional (empresa → área → puesto → colaborador) y los cuatro roles con sus permisos.
- `identity-invitations`: alta por invitación, login OTP SMS/email, ciclo de vida de cuentas de colaborador.
- `schedules-attendance`: horarios semanales simples, tolerancia configurable, check-in geolocalizado online-only con timestamp de servidor.
- `checklists`: definición estructurada de actividades diarias/semanales/mensuales por puesto, marcado por el colaborador con soporte offline y sincronización, auditoría del jefe.
- `weekly-goals`: metas cuantificadas obligatorias (cantidad + unidad), reporte de avance en unidades, validación al cierre.
- `peer-evaluation`: matriz de evaluación derivada del organigrama, escala 1–5, observaciones obligatorias ≤3, anonimato asimétrico, integración con checklist propio.
- `rules-engine`: catálogo de plantillas de reglas parametrizables que traducen eventos (retardos, incidencias, actividades no hechas) en penalizaciones sobre rubros de la tabla valorativa; configuración por empresa/puesto.
- `weekly-cycle`: cálculo del resultado semanal en vivo, ventana de firma del jefe, inmutabilidad post-firma, ajustes auditados, manejo de ausencias justificadas.
- `bonuses`: cálculo del bono individual semanal y grupal trimestral, elegibilidad ≥95%/12 semanas, reparto ponderado, reportes y export CSV. Sin movimiento de dinero.
- `escalation`: máquina de estados de consecuencias con automatización solo del efecto económico y confirmación humana auditada para acciones de empleo.
- `notifications`: alertas push proactivas y notificaciones de sistema (firma pendiente, estado de escalación, invitaciones).
- `dashboards`: vistas fijas por rol de métricas cuantitativas crudas e historia, separadas del cálculo valorativo.

### Modified Capabilities

(Ninguna — proyecto greenfield, no existen specs previas.)

## Impact

- **Código:** repositorio nuevo en este proyecto (`We One_App`). Se adapta código de Chekly (check-in geolocalizado y patrones base) sin su branding ni modelo de negocio; licenciado como aportación de Paola al revenue share con Daniel.
- **Stack/dependencias:** Next.js (PWA con service worker y cola de sincronización offline), Supabase (Postgres + Auth OTP + RLS por tenant + funciones/RPC para toda la lógica de cálculo), web push, jobs programados (cron de Supabase o equivalente).
- **Restricción arquitectónica transversal:** ningún cálculo de negocio en el cliente; todo en servidor (Postgres/RPC/API routes) para habilitar la futura app nativa sin reescritura.
- **Sistemas externos:** ninguno en v1 (sin nómina, sin pagos). Proveedor de SMS para OTP como única integración de terceros además de push.
- **Operación:** piloto con Hotel Mariposa; onboarding manual de empresas por Daniel/Paola. Sin fecha comprometida: se lanza cuando esté listo para probar.
