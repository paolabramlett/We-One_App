# bonuses

## ADDED Requirements

### Requirement: La app calcula y reporta, nunca paga
El sistema SHALL calcular montos de bono y producir reportes; MUST NOT ejecutar, iniciar ni integrar pagos o transferencias de dinero en v1.

#### Scenario: Cierre de semana con bonos calculados
- **WHEN** todas las semanas del equipo quedan firmadas
- **THEN** el sistema produce el reporte de montos por colaborador para que la empresa lo procese en su nómina, sin ningún movimiento de dinero

### Requirement: Bono individual semanal
El monto base del bono SHALL configurarse por puesto, con override opcional por empleado. El bono semanal SHALL calcularse como monto base × porcentaje total del snapshot firmado. En semanas parciales por ausencia justificada, el sistema SHALL aplicar la política configurada por empresa (default: prorrateo por días trabajados / días laborables).

#### Scenario: Cálculo estándar
- **WHEN** el bono del puesto es $100 semanales y el snapshot firmado es 62.5%
- **THEN** el reporte indica $62.50 para esa semana

#### Scenario: Semana parcial con prorrateo (default)
- **WHEN** el colaborador trabajó 4 de 6 días con 100% de cumplimiento y la empresa usa la política default
- **THEN** el reporte indica monto × 100% × 4/6

### Requirement: Bono grupal trimestral
El sistema SHALL determinar la elegibilidad al bono trimestral: promedio ≥95% en las 12 semanas del trimestre, calculado solo sobre semanas efectivamente trabajadas. El monto total a repartir SHALL cargarlo manualmente el company_admin al cierre del trimestre (directo o vía tabla configurable de puntos de utilidad → monto). El reparto entre elegibles SHALL ponderarse por sueldo o por participación, según configuración de la empresa. Los trimestres SHALL ser configurables por empresa (meses de inicio).

#### Scenario: Reparto entre elegibles
- **WHEN** 3 de 5 colaboradores cierran el trimestre con promedio ≥95% y el admin carga $60,000
- **THEN** el sistema reparte los $60,000 solo entre esos 3, ponderado según la configuración, y genera el reporte del reparto

#### Scenario: Colaborador con vacaciones en el trimestre
- **WHEN** un colaborador tuvo 2 semanas de vacaciones justificadas en el trimestre
- **THEN** su promedio se calcula sobre las 10 semanas trabajadas

### Requirement: Visibilidad restringida de montos
Cada colaborador SHALL ver únicamente su propio bono y su desglose. El area_manager SHALL ver los bonos de su equipo. El company_admin SHALL ver todos los de su empresa. Los sueldos (usados para ponderar el reparto grupal) SHALL ser visibles solo para el company_admin.

#### Scenario: Colaborador intenta ver el bono de un compañero
- **WHEN** un employee consulta información de bonos
- **THEN** solo obtiene la propia; no existe vista ni endpoint que exponga montos de terceros a su rol

### Requirement: Export CSV para nómina
El sistema SHALL exportar en CSV el reporte semanal de bonos (colaborador, puesto, % firmado, monto, ajustes) y el reporte trimestral del reparto grupal, generables por el company_admin.

#### Scenario: Admin exporta la semana para nómina
- **WHEN** el company_admin solicita el export de una semana cerrada
- **THEN** descarga un CSV con una fila por colaborador incluyendo cualquier ajuste auditado como línea identificada
