# rules-engine

## ADDED Requirements

### Requirement: Tabla valorativa configurable por puesto
Cada puesto SHALL tener una tabla valorativa semanal: lista de rubros (ej. puntualidad, imagen, checklist, meta semanal, trabajo en equipo, incidencias) con peso porcentual cada uno. El sistema SHALL validar que los pesos suman exactamente 100% antes de activar la tabla.

#### Scenario: Configuración válida
- **WHEN** un admin configura puntualidad 15%, imagen 15%, checklist 30%, meta 30%, trabajo en equipo 10%
- **THEN** el sistema activa la tabla (suma 100%)

#### Scenario: Pesos que no suman 100
- **WHEN** los pesos configurados suman 95% o 105%
- **THEN** el sistema rechaza la activación e indica la diferencia

### Requirement: Catálogo cerrado de plantillas de reglas parametrizables
El sistema SHALL implementar las penalizaciones del reglamento exclusivamente mediante un catálogo fijo en código de tipos de regla (~10–12), cada uno con schema de parámetros validado y función de evaluación determinista. Las empresas configuran instancias de regla (tipo + parámetros + rubro afectado + alcance empresa/puesto). El sistema MUST NOT ofrecer condiciones o fórmulas de texto libre. El catálogo inicial SHALL incluir como mínimo: penalización por N-ésima ocurrencia (retardos escalonados), penalización por evento único (sin uniforme), penalización por contador sobre umbral (incidencias), penalización por actividad de checklist no cumplida, y escalación entre semanas.

#### Scenario: Regla de retardos escalonados
- **WHEN** una empresa configura "retardo #1 → −50% del rubro puntualidad; retardo #2 → −50% restante" y un colaborador acumula dos retardos en la semana
- **THEN** el rubro puntualidad calcula 0% esa semana, con cada descuento trazable a su regla y evento

#### Scenario: Evento único de imagen
- **WHEN** está configurado "sin uniforme → −100% del rubro imagen" y el jefe registra el evento un día
- **THEN** el rubro imagen calcula 0% esa semana

#### Scenario: Contador de incidencias bajo el umbral
- **WHEN** la regla es "más de 3 incidencias → −50% del rubro" y el colaborador registra 2 incidencias
- **THEN** el rubro no recibe penalización por esa regla

#### Scenario: Regla que no cabe en el catálogo
- **WHEN** durante un onboarding una regla del reglamento del cliente no corresponde a ningún tipo del catálogo
- **THEN** la regla no se configura en el sistema; la adaptación del reglamento al catálogo es proceso de consultoría, no cambio de código ad-hoc

### Requirement: Cálculo determinista y trazable
Dado el mismo conjunto de eventos de una semana, el motor SHALL producir siempre el mismo resultado. Cada descuento aplicado SHALL ser trazable: regla que lo generó, evento que lo disparó, rubro afectado y monto porcentual.

#### Scenario: Colaborador consulta el desglose de su resultado
- **WHEN** un colaborador con 62.5% consulta su detalle
- **THEN** ve cada rubro con su valor obtenido y, por cada descuento, qué regla y qué evento lo causaron

### Requirement: Eventos de entrada registrados por actor autorizado
Los eventos que alimentan las reglas SHALL provenir solo de su fuente autorizada: retardos del módulo de asistencia (automático), marcas de checklist del colaborador, eventos de imagen/incidencias registrados por el jefe, avance de meta del colaborador con validación del jefe, y evaluación de pares de los evaluadores. Todo evento SHALL registrar autor y timestamp.

#### Scenario: Jefe registra una incidencia
- **WHEN** un area_manager registra una incidencia a un colaborador de su equipo con descripción
- **THEN** el evento queda registrado con autor y timestamp y alimenta las reglas de contador de la semana en curso
