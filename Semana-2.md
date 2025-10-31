# Semana 2

## Objetivos
- Crear el **esquema de base de datos** y activar **RLS** por rol.
- Habilitar **auditoría** con triggers.

## Tareas
- Tablas: `user_profiles`, `patients`, `encounters`, `observations`, `appointments`, `notes`, `attachments`, `audit_log`.
- Función `current_role()` y políticas RLS (lectura/escritura por rol).
- Triggers de auditoría en tablas clave.

## Entregables
- Script SQL versionado.
- Prueba con 2 usuarios (médico/paciente) validando RLS y auditoría.

## Criterios
- DOR: diccionario de datos consensuado.
- DOD: migración aplicada, RLS activa, auditoría registra INSERT/UPDATE/DELETE.

## Riesgos
- RLS permisiva o demasiado restrictiva → pruebas con usuarios reales.