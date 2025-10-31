# Semana 6

## Objetivos
- Crear/leer **observaciones** (signos vitales) y asociarlas a **encounters**.
- Construir un **timeline clínico** en el detalle del paciente.

## Tareas
- CRUD de observaciones: TA, FC, T°, peso/altura/IMC, etc.
- Relación con encounter activo y visualización cronológica.
- Búsqueda/filtrado por tipo/fecha.

## Entregables
- Observaciones visibles en timeline y persistidas con permisos correctos.

## Criterios
- DOR: catálogo simple de códigos (p.ej. 'BP', 'HR', 'TEMP').
- DOD: escritura/lectura protegidas, paginación/orden correctos.

## Riesgos
- Volumen de datos → índices por `patient_id`/`observed_at`.
