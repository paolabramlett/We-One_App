# checklists

## ADDED Requirements

### Requirement: Checklist estructurado por puesto
Cada puesto SHALL tener un checklist de actividades como datos estructurados: cada actividad con texto, frecuencia (diaria, semanal con día asignado, o mensual) y puesto al que pertenece. El sistema MUST NOT almacenar el checklist como texto libre en bloque. Las actividades mensuales SHALL integrarse a la métrica de la semana en que caen.

#### Scenario: Configuración del checklist de un puesto
- **WHEN** un admin configura el puesto "camarista" con actividades diarias, semanales (con su día) y mensuales
- **THEN** cada colaborador con ese puesto ve, cada día, exactamente las actividades que le corresponden ese día

#### Scenario: Actividad mensual cae en la semana
- **WHEN** una actividad mensual está programada para un día de la semana en curso
- **THEN** aparece en el checklist de ese día y cuenta en la métrica semanal como una actividad más

### Requirement: Marcado por el colaborador con soporte offline
El colaborador SHALL poder marcar actividades como cumplidas desde la PWA, incluso sin conexión: las marcas offline se encolan localmente y se sincronizan al recuperar conectividad. El sistema SHALL registrar el timestamp del dispositivo y el de llegada al servidor, y SHALL aceptar marcas offline únicamente para el día en curso o el día anterior.

#### Scenario: Marcado sin señal en zona muerta
- **WHEN** una camarista marca actividades sin señal y recupera conexión horas después
- **THEN** las marcas se sincronizan con ambos timestamps y se reflejan en su avance del día correspondiente

#### Scenario: Marca offline demasiado vieja
- **WHEN** llega en la sincronización una marca cuyo día es anterior al día previo
- **THEN** el sistema la rechaza y notifica al colaborador que esa actividad requiere corrección del jefe

### Requirement: Auditoría del jefe
El area_manager SHALL poder ver el checklist marcado de cada miembro de su equipo y, durante la ventana de firma semanal, revertir marcas que compruebe falsas. Toda reversión SHALL registrarse como evento compensatorio con autor y motivo, sin borrar la marca original.

#### Scenario: Jefe detecta actividad marcada pero no hecha
- **WHEN** el jefe audita y revierte una marca durante la ventana de firma
- **THEN** la actividad cuenta como no cumplida en el cálculo, la penalización del reglamento aplica, y queda registro de la marca original y de la reversión con motivo

### Requirement: Métrica cuantitativa cruda del checklist
El sistema SHALL calcular, separado del cálculo valorativo, el porcentaje crudo de cumplimiento del checklist (actividades cumplidas / actividades del período) por día y por semana, para las vistas cuantitativas.

#### Scenario: Cumplimiento parcial del día
- **WHEN** un colaborador cumple 29 de 30 actividades del día
- **THEN** la métrica cruda registra 96.7% ese día, independientemente de la penalización valorativa que el reglamento aplique
