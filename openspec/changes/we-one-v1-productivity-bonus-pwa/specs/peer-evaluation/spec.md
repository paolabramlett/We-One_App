# peer-evaluation

## ADDED Requirements

### Requirement: Matriz de evaluación derivada del organigrama
El sistema SHALL derivar automáticamente quién evalúa a quién: cada colaborador evalúa a los miembros de su área y a su jefe directo, y es evaluado por ellos. El area_manager SHALL poder ajustar excepciones (agregar o quitar pares). Nadie SHALL evaluarse a sí mismo ni elegir libremente a quién calificar.

#### Scenario: Colaborador abre su evaluación semanal
- **WHEN** un colaborador entra a la evaluación de la semana
- **THEN** ve exactamente la lista de compañeros de su área y su jefe directo (con excepciones aplicadas), sin poder agregar personas

#### Scenario: Autoevaluación bloqueada
- **WHEN** el sistema genera la matriz de la semana
- **THEN** ningún colaborador aparece como evaluador de sí mismo

### Requirement: Escala 1–5 con observación obligatoria en calificaciones bajas
La evaluación SHALL usar escala entera 1–5 por criterio (criterios configurables por empresa, ej. respeto, colaboración, comunicación, productividad). Toda calificación ≤3 SHALL exigir una observación de texto explicando el hecho. El texto de las observaciones MUST NOT participar en ningún cálculo: es evidencia para jefe/RH.

#### Scenario: Calificación baja sin observación
- **WHEN** un evaluador asigna 3 o menos en un criterio y no escribe observación
- **THEN** el sistema no permite enviar la evaluación hasta que la observación esté escrita

### Requirement: Anonimato asimétrico
El colaborador evaluado SHALL ver únicamente su promedio agregado, nunca calificaciones ni autores individuales. El area_manager y el company_admin SHALL ver las calificaciones individuales con autor y sus observaciones. Esta política SHALL comunicarse en el onboarding de cada empresa.

#### Scenario: Colaborador consulta su resultado de pares
- **WHEN** un employee consulta su rubro de trabajo en equipo
- **THEN** ve solo el promedio agregado de la semana, sin desglose por evaluador

#### Scenario: Jefe consulta las evaluaciones de su equipo
- **WHEN** un area_manager revisa las evaluaciones de un colaborador con calificaciones bajas
- **THEN** ve quién calificó qué y las observaciones escritas

### Requirement: Enviar evaluaciones es actividad del checklist propio
El sistema SHALL inyectar "enviar tus evaluaciones de la semana" como actividad semanal del checklist de cada colaborador con pares asignados, de modo que no enviarlas penalice por el mecanismo estándar del checklist. El promedio del evaluado SHALL calcularse solo sobre las respuestas efectivamente recibidas.

#### Scenario: Compañero no envía sus evaluaciones
- **WHEN** uno de los cuatro evaluadores de un colaborador no envía su evaluación
- **THEN** el promedio del evaluado se calcula sobre las tres respuestas recibidas, y el omiso recibe la penalización de actividad de checklist no cumplida
