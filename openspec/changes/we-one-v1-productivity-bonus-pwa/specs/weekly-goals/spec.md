# weekly-goals

## ADDED Requirements

### Requirement: Toda meta nace cuantificada
El sistema SHALL exigir que toda meta semanal se defina con descripción, cantidad objetivo y unidad al momento de asignarla. El sistema MUST NOT permitir guardar una meta sin cantidad y unidad. Las metas cualitativas SHALL formularse como entregable binario (cantidad 1, unidad "entregable").

#### Scenario: Jefe asigna una meta medible
- **WHEN** un area_manager asigna "seguimiento a clientes, 30, clientes" a un colaborador para la semana
- **THEN** el sistema la registra y el avance se expresa como contador sobre 30

#### Scenario: Jefe intenta asignar una meta blanda
- **WHEN** un jefe intenta guardar una meta sin cantidad o sin unidad ("mejorar la atención al cliente")
- **THEN** el sistema no permite guardarla y solicita cantidad y unidad

### Requirement: Avance reportado en unidades por el colaborador
El colaborador SHALL reportar su avance en unidades (no en porcentaje) cuantas veces quiera durante la semana. El porcentaje de avance SHALL calcularlo el sistema (unidades reportadas / cantidad objetivo, con tope en 100% para el rubro valorativo).

#### Scenario: Actualización diaria de avance
- **WHEN** el colaborador reporta 15 de 30 clientes el miércoles
- **THEN** el sistema muestra 50% de avance de la meta y ese valor alimenta el resultado preliminar y las alertas

### Requirement: Validación del jefe al cierre
El area_manager SHALL validar el número final de la meta durante la ventana de firma semanal. Si corrige la cifra reportada, la corrección SHALL registrarse como ajuste con autor, valor original, valor corregido y motivo.

#### Scenario: Jefe corrige avance sobre-reportado
- **WHEN** el colaborador reportó 30 pero el jefe verifica 25 durante la ventana de firma
- **THEN** el rubro se calcula con 25/30 y queda registrado el ajuste con ambos valores y el motivo
