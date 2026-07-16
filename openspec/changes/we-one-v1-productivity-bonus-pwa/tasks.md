# Tasks — We One v1

## 1. Prueba de fuego y fundaciones

- [x] 1.1 Obtener el reglamento completo de Hotel Mariposa y mapear cada regla a una plantilla del catálogo; cerrar la lista definitiva de rule_types — hecho 2026-07-16 con los documentos reales: 7 tipos base (se agregaron nth_occurrence_action_flag y manager_scored_rubro); pendientes con Daniel: ciclo quincenal y reparto por bolsas
- [x] 1.2 Confirmar con Daniel: prorrateo de bono en semana parcial y anonimato asimétrico de pares — confirmado 2026-07-16 (prorrateo como default; anonimato validado)
- [ ] 1.3 Crear proyecto Next.js con configuración PWA (manifest, service worker base) y proyecto Supabase (dev + prod); conectar despliegue en Vercel
- [ ] 1.4 Extraer de Chekly el código reusable (check-in geolocalizado, patrones de auth/estructura), limpio de branding y modelo de negocio de Chekly
- [x] 1.5 Módulo central de strings en español mexicano (es-MX): diccionario único para UI, notificaciones, errores y reportes; formato de fechas/números/moneda con locale es-MX (D14)

## 2. Tenancy, identidad y organigrama

- [ ] 2.1 Esquema base: companies, areas, positions, employees (con jefe directo), roles; RLS por company_id en todas las tablas de dominio
- [ ] 2.2 Rol super_admin de plataforma: crear/gestionar empresas con auditoría de acciones
- [ ] 2.3 Alta por invitación (admin/jefe crea empleado y envía link) y login OTP por SMS/email con Supabase Auth; elegir y configurar proveedor de SMS para México
- [ ] 2.4 Desactivación de cuentas con conservación de historial
- [ ] 2.5 Pantallas de gestión de organigrama para admin/jefe (áreas, puestos, empleados)

## 3. Horarios y asistencia

- [ ] 3.1 Esquema de horarios semanales versionados por vigencia (effective_from, solo hacia adelante) + tolerancia y timezone por empresa
- [ ] 3.2 Check-in con geolocalización (adaptado de Chekly): online-only, timestamp de servidor, geocerca por sucursal, registro de precisión del fix
- [ ] 3.3 Clasificación determinista diaria (puntual/retardo/falta) como función de servidor
- [ ] 3.4 Ausencias justificadas tipificadas (carga por jefe/RH, con autor y timestamp) y su exclusión del denominador
- [ ] 3.5 UI de check-in del colaborador y vista de asistencia del equipo para el jefe

## 4. Checklists

- [ ] 4.1 Esquema de actividades estructuradas por puesto (diaria/semanal-con-día/mensual) y pantalla de configuración para admin
- [ ] 4.2 Vista diaria del colaborador: marcar/desmarcar actividades del día con cálculo de avance en vivo
- [ ] 4.3 Cola offline (IndexedDB + service worker): encolado, sincronización, doble timestamp, ventana de aceptación (día en curso o anterior)
- [ ] 4.4 Auditoría del jefe: ver checklists del equipo y revertir marcas durante la ventana de firma como eventos compensatorios con motivo
- [ ] 4.5 Métrica cruda de cumplimiento (día/semana) como vista SQL separada del cálculo valorativo

## 5. Metas semanales

- [ ] 5.1 Esquema y UI de asignación de metas con cantidad + unidad obligatorias (validación dura en servidor)
- [ ] 5.2 Reporte de avance en unidades por el colaborador con % calculado por el sistema
- [ ] 5.3 Validación/corrección del jefe en la firma con registro de ajuste (valor original, corregido, motivo)

## 6. Evaluación de pares

- [ ] 6.1 Derivación automática de la matriz evaluador→evaluado desde área + jefe directo, con excepciones editables y bloqueo de autoevaluación
- [ ] 6.2 UI de evaluación semanal (<1 minuto): escala 1–5 por criterio configurable, observación obligatoria si ≤3
- [ ] 6.3 Visibilidad asimétrica: promedio agregado para el evaluado; detalle con autores para jefe/RH (enforced en RLS/vistas)
- [ ] 6.4 Inyección de "enviar tus evaluaciones" como actividad semanal del checklist propio; promedio sobre respuestas recibidas

## 7. Motor de reglas y tabla valorativa

- [ ] 7.1 Esquema de tabla valorativa por puesto (rubros + pesos, validación suma=100%) y pantalla de configuración
- [ ] 7.2 Esquema de instancias de regla (rule_type enum + params jsonb validado + rubro + alcance) y pantalla de configuración por empresa/puesto
- [ ] 7.3 Funciones de evaluación deterministas por rule_type (las del catálogo cerrado en 1.1), con registro de trazabilidad descuento→regla→evento
- [ ] 7.4 Registro de eventos por actor autorizado (incidencias e imagen por el jefe, con autor/timestamp)
- [ ] 7.5 Tests de cálculo: fixtures del reglamento de Mariposa reproduciendo los ejemplos reales (62.5%, retardos escalonados, etc.) con resultados exactos esperados

## 8. Ciclo semanal

- [ ] 8.1 Cálculo del resultado preliminar en vivo (función/vista SQL sobre eventos crudos) y su pantalla en la app del colaborador con desglose por rubro y causa de cada descuento
- [ ] 8.2 Ventana de firma: apertura al cierre de semana, pantalla de auditoría y firma del jefe por colaborador
- [ ] 8.3 Snapshot inmutable al firmar/auto-cerrar (desglose, total, monto, referencia a eventos) con bloqueo de edición a nivel de base de datos
- [ ] 8.4 Auto-cierre al vencer la ventana + notificación al admin
- [ ] 8.5 Flujo de ajustes auditados post-cierre (autor, motivo, efecto económico como línea separada)
- [ ] 8.6 Integración de ausencias justificadas en el cálculo (exclusión de denominador, semana completa fuera de promedios, congelación de escalación)

## 9. Bonos

- [ ] 9.1 Configuración de bono por puesto con override por empleado; sueldos visibles solo para admin
- [ ] 9.2 Cálculo del bono semanal (monto × % firmado) con política de semana parcial configurable (default prorrateo)
- [ ] 9.3 Bono grupal trimestral: trimestres configurables, elegibilidad ≥95%/12 semanas trabajadas, carga manual de monto/tabla de puntos, reparto ponderado configurable
- [ ] 9.4 Reportes por rol con visibilidad restringida y export CSV (semanal y trimestral, ajustes como líneas identificadas)

## 10. Escalación

- [ ] 10.1 Máquina de estados por colaborador con umbrales/duraciones parametrizables; avance automático en cada firma; congelación por ausencia
- [ ] 10.2 Efecto económico automático: bono en cero durante bonus_suspended
- [ ] 10.3 Flujo de confirmación humana para acciones de empleo (confirmar/posponer/descartar, auditado)
- [ ] 10.4 Vista del colaborador: estado vigente, causa y camino de regreso a normal

## 11. Notificaciones y jobs

- [ ] 11.1 Infraestructura de web push + centro de notificaciones in-app con registro de envíos
- [ ] 11.2 Jobs programados (pg_cron o equivalente): alertas de avance de checklist/meta con umbral y hora configurables, recordatorio de check-in
- [ ] 11.3 Notificaciones de flujo: ventana de firma (apertura/por vencer), auto-cierres, resultado firmado, cambios de escalación, invitaciones

## 12. Dashboards

- [ ] 12.1 Dashboard del colaborador: historia de métricas crudas + resultados firmados
- [ ] 12.2 Dashboard del jefe: agregados de equipo, ranking, comparativa semanal
- [ ] 12.3 Dashboard del admin: agregados por área + elegibilidad del bono trimestral en curso
- [ ] 12.4 Etiquetado visual consistente que separa métrica cruda de resultado valorativo

## 13. Piloto Hotel Mariposa

- [ ] 13.1 Flujo de instalación de la PWA a pantalla de inicio como parte del onboarding del colaborador
- [ ] 13.2 Cargar configuración completa de Mariposa (puestos, tablas, reglas, checklists, horarios, usuarios) vía onboarding asistido
- [ ] 13.3 Operación en paralelo con el Excel de Mariposa 2–3 semanas; verificar que los números coinciden semana a semana
- [ ] 13.4 Corte a la app como fuente de verdad y retro de piloto para alimentar el backlog v2
