# schedules-attendance

## ADDED Requirements

### Requirement: Horario semanal simple por colaborador
Cada colaborador SHALL tener un horario semanal: hora de entrada por día de la semana y día(s) de descanso, editable por su jefe o admin. Los cambios de horario SHALL tener vigencia únicamente hacia adelante (`effective_from`); el sistema MUST NOT permitir modificar el horario aplicable a semanas ya calculadas o firmadas.

#### Scenario: Jefe cambia el horario de un colaborador
- **WHEN** un area_manager modifica la hora de entrada del lunes de un colaborador
- **THEN** el cambio aplica a partir de la fecha de vigencia indicada (nunca pasada) y las semanas anteriores conservan el horario con el que fueron calculadas

#### Scenario: Intento de cambio retroactivo
- **WHEN** un jefe intenta fijar una vigencia anterior a la semana en curso
- **THEN** el sistema rechaza el cambio

### Requirement: Check-in de puntualidad online con timestamp de servidor
El sistema SHALL registrar la llegada mediante check-in manual del colaborador con captura de geolocalización. El timestamp del check-in MUST ser asignado por el servidor; el check-in MUST requerir conexión (no se acepta check-in offline ni diferido). El sistema SHALL registrar las coordenadas y la precisión del fix, y validar que caen dentro del radio de geocerca configurado para la sucursal.

#### Scenario: Check-in puntual dentro de la geocerca
- **WHEN** un colaborador hace check-in con conexión, dentro del radio de su sucursal, antes de su hora de entrada más la tolerancia
- **THEN** el sistema registra el check-in con timestamp del servidor y el día cuenta como puntual

#### Scenario: Check-in fuera de la geocerca
- **WHEN** el fix de geolocalización cae fuera del radio configurado de la sucursal
- **THEN** el sistema rechaza el check-in e indica al colaborador que debe estar en su lugar de trabajo

#### Scenario: Intento de check-in sin conexión
- **WHEN** el colaborador intenta hacer check-in sin conectividad
- **THEN** la app informa que el check-in requiere conexión y no encola el intento

### Requirement: Cálculo determinista de retardo y falta
El sistema SHALL clasificar cada día laborable así: "puntual" si el check-in del servidor ≤ hora de entrada + tolerancia (tolerancia configurable por empresa, default 10 minutos); "retardo" si el check-in es posterior; "falta" si no hay check-in y no existe ausencia justificada. Los días de descanso y los días con ausencia justificada MUST NOT clasificarse.

#### Scenario: Llegada dentro de la tolerancia
- **WHEN** la entrada es 07:00, la tolerancia 10 minutos y el check-in del servidor marca 07:09
- **THEN** el día se clasifica como puntual

#### Scenario: Día sin check-in con ausencia justificada
- **WHEN** un colaborador no hace check-in pero tiene una ausencia justificada registrada para ese día
- **THEN** el día no se clasifica como falta ni entra al denominador de puntualidad

### Requirement: Ausencias justificadas tipificadas
El sistema SHALL permitir que jefe o admin registren ausencias justificadas con motivo tipificado (incapacidad, vacaciones, permiso, festivo). El colaborador MUST NOT poder registrar sus propias justificaciones. Cada registro SHALL guardar autor y timestamp.

#### Scenario: RH registra una incapacidad de tres días
- **WHEN** un company_admin registra incapacidad para lunes–miércoles de un colaborador
- **THEN** esos tres días quedan excluidos del denominador de todos los rubros de esa semana

#### Scenario: Colaborador intenta auto-justificarse
- **WHEN** un employee intenta registrar una ausencia justificada propia
- **THEN** el sistema rechaza la operación
