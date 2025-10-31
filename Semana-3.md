# Semana 3 

## Objetivos
- Implementar **HU: Registrar paciente** con validación y auditoría.
- Cubrir Casos de Prueba del registro (OK/errores/duplicado).

## Tareas
- Formulario de registro (documento único; nombres, fecha de nacimiento, sexo).
- Validación de duplicados por documento previo a guardar.
- Acciones/llamadas al backend y auditoría del evento.

## Entregables
- Pantalla de registro + listado mínimo para ver el nuevo paciente.
- Pruebas manuales/automáticas de la HU.

## Criterios
- DOR: campos obligatorios y reglas de negocio definidas.
- DOD: crear paciente funciona, bloquea duplicados, queda traza en `audit_log`.

## Riesgos
- Inconsistencia de datos personales → validaciones y máscaras de entrada.
