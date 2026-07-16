# dashboards

## ADDED Requirements

### Requirement: Set fijo de vistas por rol
El sistema SHALL ofrecer dashboards predefinidos y no configurables. Colaborador: su historia de métricas crudas (cumplimiento de checklist por día/semana, racha de puntualidad, avance de metas, promedio de evaluación de pares) y sus resultados valorativos firmados. Jefe: las mismas métricas agregadas por su equipo, ranking y comparativa semana contra semana. Admin: agregados por área de su empresa y vista de elegibilidad al bono trimestral (quién está arriba/abajo de 95% y cuántas semanas lleva). El sistema MUST NOT incluir constructor de reportes ni filtros arbitrarios en v1.

#### Scenario: Colaborador revisa su historia
- **WHEN** un colaborador abre su dashboard
- **THEN** ve su evolución semanal de métricas crudas y sus resultados firmados, solo los propios

#### Scenario: Admin revisa la elegibilidad trimestral
- **WHEN** el company_admin abre la vista trimestral a mitad del trimestre
- **THEN** ve por colaborador el promedio acumulado sobre semanas trabajadas y si va en curso de elegibilidad

### Requirement: Separación entre métricas crudas y resultado valorativo
Los dashboards SHALL presentar las métricas cuantitativas crudas (sin penalizaciones de reglamento) separadas y etiquetadas de forma distinta al resultado valorativo (con reglamento aplicado), sin mezclarlas en un mismo indicador.

#### Scenario: Checklist con penalización de reglamento
- **WHEN** un colaborador cumplió 29/30 actividades (96.7% crudo) pero la regla aplicó −50% al rubro checklist
- **THEN** el dashboard muestra 96.7% como métrica cruda y el valor penalizado solo dentro del resultado valorativo, cada uno identificado como lo que es
