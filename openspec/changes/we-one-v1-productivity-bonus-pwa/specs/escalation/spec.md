# escalation

## ADDED Requirements

### Requirement: Máquina de estados de escalación por colaborador
El sistema SHALL llevar por colaborador una máquina de estados fija en código: `normal → grace_week → commitment_letter_pending → bonus_suspended → termination_flagged`, con umbrales y duraciones parametrizables por empresa (default del reglamento de Daniel: semana <95% → semana de gracia; segunda semana <95% → carta de compromiso; tercera → suspensión de bonos por 8 semanas; si persiste → alerta de rescisión). Las transiciones SHALL evaluarse automáticamente con cada snapshot semanal firmado. Las semanas completamente ausentes MUST NOT avanzar ni resetear el estado.

#### Scenario: Primera semana bajo el umbral
- **WHEN** un colaborador en estado normal firma una semana con 92%
- **THEN** pasa a grace_week y se le notifica que tiene la siguiente semana para recuperarse

#### Scenario: Recuperación en la semana de gracia
- **WHEN** un colaborador en grace_week firma una semana ≥95%
- **THEN** regresa a estado normal

### Requirement: Automatización solo del efecto económico
Mientras un colaborador esté en `bonus_suspended`, el cálculo de su bono semanal SHALL dar cero automáticamente durante la duración configurada. Este SHALL ser el único efecto que el sistema ejecuta por sí mismo.

#### Scenario: Semana durante la suspensión de bonos
- **WHEN** un colaborador en bonus_suspended firma una semana con 98%
- **THEN** su resultado se registra normalmente pero el monto de bono reportado es $0, con la suspensión como causa visible

### Requirement: Acciones de empleo requieren confirmación humana auditada
Para carta de compromiso, suspensión de días laborales y rescisión, el sistema SHALL únicamente notificar que corresponde la acción según reglamento y esperar que un area_manager o company_admin la confirme, posponga o descarte explícitamente. Cada decisión SHALL quedar registrada con autor, fecha y motivo. El sistema MUST NOT ejecutar ninguna acción de empleo automáticamente.

#### Scenario: Corresponde carta de compromiso
- **WHEN** un colaborador transiciona a commitment_letter_pending
- **THEN** el sistema notifica a jefe y RH "corresponde carta de compromiso según reglamento" y el estado no avanza hasta que un humano registre la decisión

#### Scenario: RH decide no aplicar la consecuencia
- **WHEN** RH descarta la carta de compromiso para un caso particular
- **THEN** la escalación queda pausada por decisión humana y el registro documenta quién y por qué

### Requirement: Transparencia del estado hacia el colaborador
El colaborador SHALL ver en todo momento su estado de escalación vigente, la razón (qué semanas lo causaron) y qué necesita para regresar a normal.

#### Scenario: Colaborador en semana de gracia consulta su situación
- **WHEN** un colaborador en grace_week abre su panel
- **THEN** ve su estado, la semana que lo originó y el umbral que debe alcanzar esta semana para volver a normal
