# tenancy-and-roles

## ADDED Requirements

### Requirement: Aislamiento multi-tenant por empresa
Toda entidad de dominio SHALL pertenecer a exactamente una empresa (`company_id`) y el sistema SHALL impedir, mediante Row Level Security en la base de datos, que un usuario lea o escriba datos de una empresa distinta a la suya.

#### Scenario: Usuario intenta acceder a datos de otra empresa
- **WHEN** un usuario autenticado de la empresa A consulta cualquier recurso de la empresa B (directamente por API o manipulando identificadores)
- **THEN** el sistema no devuelve ninguna fila de la empresa B, como si no existiera

#### Scenario: Consultas normales dentro de la propia empresa
- **WHEN** un usuario autenticado consulta recursos de su propia empresa según su rol
- **THEN** el sistema devuelve solo los datos permitidos para su rol dentro de esa empresa

### Requirement: Jerarquía organizacional
El sistema SHALL modelar la estructura `empresa → área → puesto → colaborador`, donde cada colaborador pertenece a un área, ocupa un puesto y tiene un jefe directo. La configuración de medición (tabla valorativa, checklist, reglas) SHALL anclarse al puesto, con overrides puntuales por empleado donde la spec correspondiente lo permita.

#### Scenario: Alta de un colaborador en la estructura
- **WHEN** un admin o jefe da de alta a un colaborador
- **THEN** el sistema exige asignarle área, puesto y jefe directo antes de completar el alta

#### Scenario: Colaboradores del mismo puesto comparten configuración
- **WHEN** dos colaboradores ocupan el mismo puesto en la misma empresa
- **THEN** ambos quedan sujetos a la misma tabla valorativa, checklist y reglas del puesto, salvo overrides individuales explícitos

### Requirement: Cuatro roles con permisos diferenciados
El sistema SHALL implementar cuatro roles: `super_admin` (plataforma: crear y gestionar empresas, entrar a configurarlas, con acciones auditadas), `company_admin` (RH/dirección: configuración completa de su empresa y visibilidad total dentro de ella), `area_manager` (jefe: gestión y visibilidad de su equipo), `employee` (colaborador: solo sus propios datos y las capturas que le corresponden).

#### Scenario: Super-admin crea una empresa nueva
- **WHEN** un super_admin crea una empresa y su primer company_admin
- **THEN** la empresa queda aislada como tenant nuevo y la acción queda registrada en la auditoría de plataforma

#### Scenario: Jefe intenta configurar la tabla valorativa de otra área
- **WHEN** un area_manager intenta modificar configuración de un área que no es la suya
- **THEN** el sistema rechaza la operación

#### Scenario: Colaborador consulta datos de un compañero
- **WHEN** un employee intenta ver los resultados, bono o evaluaciones individuales de otro employee
- **THEN** el sistema rechaza la consulta
