# weekly-cycle

## ADDED Requirements

### Requirement: Resultado preliminar visible en vivo
Durante la semana en curso, el sistema SHALL calcular y mostrar al colaborador su resultado preliminar (por rubro y total) actualizado con cada evento nuevo, marcado claramente como preliminar.

#### Scenario: Colaborador consulta su avance a mitad de semana
- **WHEN** un colaborador abre la app el miércoles
- **THEN** ve su porcentaje preliminar por rubro y total con los eventos registrados hasta el momento, y el impacto de cada descuento ya aplicado

### Requirement: Ventana de firma del jefe
Al terminar la semana laboral, el sistema SHALL abrir una ventana de firma (default lunes–martes, configurable por empresa) en la que el area_manager audita checklists, registra eventos tardíos, valida metas y firma el resultado de cada miembro de su equipo. Si la ventana vence sin firma, el sistema SHALL cerrar automáticamente con el cálculo vigente y notificar al company_admin.

#### Scenario: Jefe firma dentro de la ventana
- **WHEN** el jefe revisa y firma el resultado de un colaborador el lunes
- **THEN** el resultado queda cerrado y firmado con autor y timestamp

#### Scenario: Ventana vence sin firma
- **WHEN** el plazo de firma expira sin acción del jefe
- **THEN** el sistema cierra la semana con el cálculo vigente, lo marca como auto-cerrado y notifica al admin

### Requirement: Inmutabilidad post-cierre por snapshot
Al firmar o auto-cerrar, el sistema SHALL generar un snapshot inmutable del resultado semanal: desglose por rubro, total, referencia a los eventos fuente y monto de bono resultante. El sistema MUST NOT permitir modificar un snapshot ni los eventos crudos de una semana cerrada. Toda corrección posterior SHALL registrarse como ajuste separado con autor, motivo, timestamp y efecto económico explícito.

#### Scenario: Intento de editar una semana cerrada
- **WHEN** cualquier usuario (incluido admin) intenta modificar eventos o resultados de una semana firmada
- **THEN** el sistema rechaza la edición y ofrece el flujo de ajuste auditado

#### Scenario: Ajuste posterior por reclamo procedente
- **WHEN** se comprueba tras el cierre que una actividad sí fue realizada y el admin registra un ajuste con motivo
- **THEN** el snapshot original permanece intacto y el ajuste aparece como línea separada en el reporte de bono con autor y motivo

### Requirement: Ausencias justificadas en el cálculo semanal
El cálculo semanal SHALL excluir del denominador de cada rubro los días con ausencia justificada. Una semana completamente ausente SHALL excluirse de los promedios multi-semana (elegibilidad trimestral) y SHALL congelar el estado de escalación (ni avanza ni se resetea).

#### Scenario: Semana parcial por incapacidad
- **WHEN** un colaborador trabajó 4 de 6 días por incapacidad justificada y cumplió todo en los 4 días
- **THEN** sus rubros calculan 100% sobre los 4 días trabajados

#### Scenario: Semana completa de vacaciones
- **WHEN** un colaborador está de vacaciones toda la semana
- **THEN** la semana no genera snapshot evaluable, no cuenta en el promedio de 12 semanas y su estado de escalación permanece congelado
