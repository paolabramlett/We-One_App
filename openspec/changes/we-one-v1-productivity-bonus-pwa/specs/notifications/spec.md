# notifications

## ADDED Requirements

### Requirement: Alertas proactivas de avance
El sistema SHALL enviar alertas push al colaborador cuando su avance esté bajo un umbral a una hora dada, con umbral y hora configurables por empresa: avance de checklist del día (ej. "<80% a las 13:00" para turno de 07:00–15:00) y avance de meta semanal (ej. "<50% al inicio del jueves"). Toda alerta push SHALL reflejarse también en un centro de notificaciones in-app.

#### Scenario: Checklist rezagado a media jornada
- **WHEN** a la hora configurada el colaborador lleva menos del umbral de su checklist del día
- **THEN** recibe push e in-app indicando su porcentaje actual y las actividades pendientes

#### Scenario: Push no entregado
- **WHEN** el dispositivo no recibe el push (permiso revocado, sin conexión)
- **THEN** la notificación está disponible en el centro in-app al abrir la app

### Requirement: Recordatorio de check-in
El sistema SHALL notificar al colaborador si no ha hecho check-in llegada su hora de entrada (más tolerancia), en días laborables sin ausencia justificada.

#### Scenario: Sin check-in tras la tolerancia
- **WHEN** pasan la hora de entrada y la tolerancia sin check-in registrado
- **THEN** el colaborador recibe la notificación de check-in pendiente

### Requirement: Notificaciones de flujo
El sistema SHALL notificar: al jefe, la apertura y próximo vencimiento de su ventana de firma; al admin, los auto-cierres por ventana vencida; al colaborador, su resultado firmado, cambios de estado de escalación e invitación de alta; a jefe/RH, las acciones de empleo que corresponden según reglamento.

#### Scenario: Ventana de firma por vencer
- **WHEN** faltan ~24 horas para que venza la ventana de firma y hay resultados sin firmar
- **THEN** el jefe recibe recordatorio con la lista de pendientes

### Requirement: Registro de envío
Toda notificación SHALL registrarse (destinatario, tipo, contenido, timestamp, canal) para auditoría y para el centro in-app.

#### Scenario: Auditoría de una alerta pasada
- **WHEN** un admin revisa por qué un colaborador alega no haber sido avisado
- **THEN** el registro muestra qué notificaciones se generaron, cuándo y por qué canal
