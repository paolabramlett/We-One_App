# Design — We One v1

## Context

Proyecto greenfield. La metodología de medición de productividad y compensación de Daniel ya opera manualmente (Excel) en Hotel Mariposa: tabla valorativa semanal por puesto, checklists diarias/semanales/mensuales, metas cuantificadas, evaluación de pares, reglamento de penalizaciones, bono individual semanal y bono grupal trimestral. We One la convierte en una PWA multi-tenant. Paola construye sola, reusando en esencia código de su proyecto Chekly (Next.js + Supabase, check-in geolocalizado ya resuelto), adaptado al diseño propio de We One y sin referencia a su branding/modelo de negocio.

Stakeholders: Daniel (dueño del producto, consultor de onboarding, aporta metodología y cartera de clientes), Paola (construcción, aporta código licenciado de Chekly; revenue share acordado), Hotel Mariposa (piloto), colaboradores/jefes/RH de cada empresa (usuarios finales).

Restricciones no negociables surgidas del grilling:
1. Todo cálculo debe ser determinista y matemático — cero interpretación subjetiva por la máquina.
2. Los resultados firmados son inmutables — hay dinero calculado sobre ellos.
3. Toda lógica de negocio vive en el servidor — el cliente (PWA hoy, app nativa en v2/v3) solo presenta y captura.
4. La app decide sobre dinero del bono; los humanos deciden sobre el empleo.

## Goals / Non-Goals

**Goals:**
- Piloto operable por Hotel Mariposa: ciclo semanal completo de captura → cálculo en vivo → firma → bono reportado.
- Multi-tenant real desde el día uno (aislamiento por empresa vía RLS), con onboarding asistido.
- Catálogo de reglas parametrizables que cubra el reglamento real de Mariposa (prueba de fuego previa al desarrollo del motor).
- Colaborador autogestionable: ve su resultado preliminar en vivo, recibe alertas proactivas, entiende cada descuento.
- Cálculo de bonos auditable y defendible: desglose por rubro, registro de ajustes, export CSV para nómina.

**Non-Goals:**
- Self-service de empresas, portal super-admin completo, templates comunitarios, gestor de turnos, pagos in-app, extracción de PDF, app nativa (todos en roadmap v2–v4).
- Constructor genérico de reglas o de reportes.
- Integración con nómina o sistemas externos de RH.
- Soporte iOS optimizado (Android-first; iOS funciona como PWA instalada pero no es el objetivo del piloto).

## Decisions

### D1. Stack: Next.js + Supabase, lógica en el servidor
Mismo stack que Chekly para máxima velocidad de una desarrolladora sola y reuso directo del check-in geolocalizado. Toda la lógica de cálculo (tabla valorativa, reglas, estados de escalación, bonos) se implementa en funciones de Postgres (RPC de Supabase) y/o API routes de Next.js — nunca en componentes React. Alternativa considerada: lógica en el cliente con sync de resultados — rechazada porque bloquearía la app nativa futura y haría los cálculos manipulables.

### D2. Multi-tenancy: `company_id` + RLS de Postgres
Toda tabla de dominio lleva `company_id` y una policy de Row Level Security que aísla por empresa según el JWT del usuario. El rol super-admin de plataforma (Paola/Daniel) opera por encima de RLS mediante rol de servicio con auditoría. Alternativa: esquema por tenant — rechazada por sobrecosto operativo para una persona sola y sin necesidad a esta escala.

### D3. Jerarquía organizacional
`company → area → position (puesto) → employee`. Configuración (tabla valorativa, checklist, reglas) se ancla al **puesto**; overrides puntuales al empleado (ej. monto de bono). El organigrama (área + jefe directo) deriva la matriz de evaluación de pares. Los cuatro roles: `super_admin` (plataforma), `company_admin` (RH/dirección), `area_manager` (jefe), `employee` (colaborador).

### D4. Motor de reglas: catálogo de plantillas con parámetros (sin DSL)
Cada regla es una fila: `(company_id, position_id opcional, rule_type, params jsonb, rubro_afectado)`. Los `rule_type` son un enum fijo en código (~10–12), cada uno con su función de evaluación determinista y su schema de parámetros validado. Tipos iniciales derivados de la llamada: `nth_occurrence_penalty` (retardo #N → −X% del rubro), `single_event_penalty` (sin uniforme → −X%), `counter_threshold_penalty` (>N incidencias/semana → −X%), `checklist_miss_penalty` (actividad no hecha → −X% del rubro), `weekly_escalation` (total <U% por S semanas → avanzar estado). Prueba de fuego corrida el 2026-07-16 contra los documentos reales (PLAN DE COMPENSACIÓN, checklist camarista, objetivos Alex Montealbán): el catálogo cubre todo el reglamento agregando dos tipos — `nth_occurrence_action_flag` (evento #N → acción humana a confirmar, ej. 3er retardo → suspensión de un día) y `manager_scored_rubro` (el jefe asigna directamente el valor del rubro, ej. imagen, capacitación, ambiente laboral). Catálogo cerrado en 7 tipos base. Si una regla de un cliente futuro no cabe: Daniel adapta el reglamento, no se extiende el motor ad-hoc.

### D5. Ciclo semanal: cálculo en vivo + firma + inmutabilidad por snapshot
Durante la semana, el resultado preliminar se calcula on-demand (vista/función SQL sobre los eventos crudos). Al cierre (fin del último día laboral), inicia la ventana de firma del jefe (default lunes–martes, configurable). La firma —o el vencimiento de la ventana— genera un **snapshot inmutable** (`weekly_results`): fila con el desglose por rubro, total, monto de bono y hash de los eventos fuente. Correcciones posteriores = filas de ajuste (`adjustments`) con autor, motivo y timestamp; nunca UPDATE del snapshot. Los eventos crudos (check-ins, marcas de checklist) tampoco se editan: se corrigen con eventos compensatorios durante la ventana de firma.

### D6. Offline: checklist sí, check-in no
Service worker con cola de sincronización (IndexedDB) solo para marcas de checklist y avance de metas — granularidad "día", tolerante a demora. El check-in de puntualidad exige conexión y el timestamp lo pone el servidor (reloj del dispositivo no confiable; la puntualidad penaliza dinero al minuto). La sync de checklist registra tanto el timestamp del dispositivo como el de llegada al servidor, y las marcas offline solo se aceptan para el día en curso o el anterior.

### D7. Semana, horarios y puntualidad
Cada empleado tiene un `weekly_schedule`: hora de entrada por día de semana + días de descanso, con versionado por vigencia (`effective_from`) — cambios solo hacia adelante. Tolerancia de retardo configurable por empresa (default 10 min). "Retardo" = check-in del servidor > entrada + tolerancia; "falta" = sin check-in en día laborable sin justificación. Timezone por empresa (México inicialmente). Ausencias justificadas (`justified_absences`, cargadas por jefe/RH con motivo tipificado): el día se excluye del denominador de todos los rubros; semana completa ausente se excluye de promedios de 12 semanas y congela la escalación. Prorrateo del bono en semana parcial: parámetro por empresa, default prorrateado (confirmado por Daniel, 2026-07-16).

### D8. Evaluación de pares
La matriz evaluador→evaluado se deriva del área + jefe directo, con excepciones editables por el jefe. Escala 1–5 por criterio configurable; observación de texto obligatoria si ≤3 (el texto es evidencia para humanos, jamás entra al cálculo). Anonimato asimétrico: el evaluado ve solo su promedio agregado; jefe y RH ven autores y observaciones. Enviar tus evaluaciones se inyecta como actividad de tu propio checklist (reusa la penalización existente). El promedio del evaluado se calcula sobre respuestas recibidas.

### D9. Bonos: cálculo y reporte, sin dinero
`bonus_config` por puesto (+ override por empleado). Bono semanal = monto × % del snapshot firmado. Bono grupal trimestral: el admin carga manualmente el monto (o puntos de utilidad con tabla puntos→monto configurable); elegibles = promedio ≥95% en las 12 semanas trabajadas del trimestre; reparto ponderado por sueldo o participación (configurable). Reportes por rol con visibilidad restringida (cada quien ve solo su bono; sueldos solo el admin) y export CSV para nómina.

### D10. Escalación: máquina de estados con frontera dinero/empleo
Estados fijos en código: `normal → grace_week → commitment_letter_pending → bonus_suspended(8w) → termination_flagged`. Umbrales y duraciones parametrizables por empresa. Transiciones avanzan automáticamente con cada snapshot firmado; el único efecto automático es económico (en `bonus_suspended` el bono calcula cero). Carta de compromiso, suspensión de días y rescisión: la app notifica "corresponde X según reglamento" y un humano confirma, pospone o descarta — todo auditado. El colaborador ve su estado y su porqué.

### D11. Identidad
Alta solo por invitación (admin/jefe crea al empleado y envía link); login OTP por SMS o email personal a elección (Supabase Auth nativo). Sin auto-registro. Proveedor de SMS = única integración de terceros junto a web push.

### D12. Notificaciones y jobs
Web push (Android primario; en iOS requiere PWA instalada — la instalación a pantalla de inicio es paso obligatorio del onboarding). Jobs programados (pg_cron de Supabase o scheduler equivalente): evaluación de alertas de avance (umbral/hora configurables, ej. "<80% del checklist a las 13:00"), apertura/cierre de ventana de firma, auto-cierre con aviso al admin, avance de escalación, recordatorios de check-in.

### D13. Dashboards: set fijo por rol
Vistas SQL sobre datos ya capturados. Colaborador: su historia (checklist crudo, puntualidad, metas, promedio de pares). Jefe: agregados y ranking de su equipo, comparativa semanal. Admin: por área + elegibilidad del bono trimestral. Las métricas cuantitativas crudas (sin penalizaciones de reglamento) se calculan separadas de la tabla valorativa — son "dos ecuaciones" por diseño. Sin constructor de reportes; la válvula de escape es el export CSV.

### D14. Idioma: español mexicano (es-MX) como único locale de v1
Todo texto visible (UI, notificaciones push e in-app, mensajes de error, reportes y exports) se escribe en español mexicano — vocabulario y tono del dominio tal como lo usan Daniel y sus empresas (colaborador, jefe inmediato, retardo, checklist, bono). Sin framework de i18n completo en v1, pero los strings se centralizan (diccionario/módulo único, nunca literales sueltos en componentes) para poder agregar locales en v2+ sin reescritura. Fechas, números y moneda con formato es-MX (`Intl` con locale `es-MX`, timezone por empresa según D7). La comunicación del proyecto (artefactos, documentación) también en español mexicano.

## Risks / Trade-offs

- **[El catálogo de reglas no cubre el reglamento real de Mariposa]** → Prueba de fuego obligatoria antes de codear el motor: mapear cada regla del reglamento a una plantilla. 2–3 huecos = agregar tipos; muchos más = rediseñar el enfoque antes de escribir código.
- **[GPS falsificable / check-in remoto]** → v1 acepta el riesgo con mitigación básica: radio de geocerca por sucursal + registro de precisión del fix; detección de mock-location queda para app nativa (v2/v3). El jefe ve los check-ins de su equipo y puede auditarlos.
- **[Jefe no firma a tiempo]** → Auto-cierre al vencer la ventana con el cálculo vigente + notificación al admin. La app no queda rehén de un jefe desidioso.
- **[Reloj/latencia en sync offline permite marcar actividades "ayer"]** → Ventana de aceptación limitada (día en curso o anterior), doble timestamp registrado, y la auditoría del jefe en la firma es el control final.
- **[Push poco confiable en iOS]** → Android-first declarado; en iOS la instalación de la PWA es obligatoria en onboarding y las alertas también se reflejan in-app.
- **[Una sola desarrolladora]** → Alcance v1 deliberadamente recortado (sin self-service, sin dashboards configurables); catálogo de reglas cerrado; reuso de Chekly para el módulo más riesgoso (geolocalización).
- **[Anonimato asimétrico percibido como vigilancia]** → Se comunica explícitamente en el onboarding de cada empresa (responsabilidad de Daniel); validado por Daniel el 2026-07-16.
- **[Snapshot inmutable con bug de cálculo descubierto después]** → Los ajustes auditados permiten corregir el efecto económico sin tocar el snapshot; el hash de eventos fuente permite reproducir y diagnosticar el cálculo original.

## Migration Plan

Greenfield, sin migración de datos. Despliegue: Vercel (Next.js) + proyecto Supabase; entornos dev y producción. Piloto: (1) cargar configuración completa de Mariposa (puestos, tablas, reglas, checklists, horarios, usuarios) vía onboarding asistido, (2) 2–3 semanas de operación en paralelo con su Excel para validar que los números coinciden, (3) corte a la app como fuente de verdad. Rollback del piloto = volver al Excel; los datos capturados se conservan.

## Open Questions

1. Proveedor de SMS para OTP en México (costo/entregabilidad) — decidir al implementar `identity-invitations`.
2. **Ciclo quincenal** — el ejemplo real de Alex Montealbán mide quincenal, no semanal. Recomendación: v1 solo semanal; quincenal como parámetro en v2 si los clientes lo piden. Validar con Daniel.
3. **Reparto del bono grupal por bolsas** — el documento real muestra dos bolsas (administrativos 40% ponderado a sueldo / ventas 60% por participación). Recomendación: generalizar a "peso por empleado" configurable. Validar con Daniel.

Resueltas (2026-07-16, confirmación de Daniel): prorrateo del bono en semana parcial (default prorrateado, configurable por empresa) y anonimato asimétrico de la evaluación de pares.
