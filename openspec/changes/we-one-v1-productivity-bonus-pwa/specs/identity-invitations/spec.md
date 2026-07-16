# identity-invitations

## ADDED Requirements

### Requirement: Alta solo por invitación
El sistema SHALL permitir crear cuentas de usuario únicamente mediante invitación emitida por un company_admin o area_manager (o super_admin para admins de empresa). El sistema MUST NOT ofrecer auto-registro público.

#### Scenario: Jefe invita a un colaborador nuevo
- **WHEN** un area_manager da de alta a un colaborador con su teléfono o email personal
- **THEN** el sistema crea el registro del empleado y envía una invitación con link de activación a ese contacto

#### Scenario: Intento de registro sin invitación
- **WHEN** una persona sin invitación intenta crear una cuenta desde la app
- **THEN** el sistema no ofrece ningún flujo de registro y solo permite login de cuentas existentes

### Requirement: Login por OTP (SMS o email)
El sistema SHALL autenticar mediante código de un solo uso enviado por SMS o por email, a elección del usuario según el contacto registrado en su invitación. El sistema MUST NOT usar contraseñas.

#### Scenario: Login con teléfono
- **WHEN** un colaborador ingresa su número de teléfono registrado y el OTP recibido por SMS
- **THEN** el sistema inicia sesión y emite un token con su `company_id` y rol

#### Scenario: OTP incorrecto o expirado
- **WHEN** el usuario ingresa un código incorrecto o vencido
- **THEN** el sistema rechaza el acceso y permite reintentar con límite de intentos

### Requirement: Ciclo de vida de la cuenta
El sistema SHALL permitir a company_admin y area_manager desactivar la cuenta de un colaborador (baja de la empresa), conservando su historial de resultados y evaluaciones. Una cuenta desactivada MUST NOT poder iniciar sesión.

#### Scenario: Baja de un colaborador
- **WHEN** un admin desactiva a un colaborador
- **THEN** el colaborador pierde acceso de inmediato, sale de las matrices de evaluación y checklists activos, y su historial permanece consultable para jefe/admin
