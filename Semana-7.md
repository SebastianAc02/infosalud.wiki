# Semana 7

## Objetivos
- Configurar **recordatorios programables** (modelo + UI).
- Inicializar **scheduler/jobs** (simulación/cron o Edge Function).

## Tareas
- Modelo de reglas (ej.: días antes de la cita, canal preferido).
- Jobs que marcan ‘pendiente/enviado/fallido’.
- UI para crear/editar reglas a nivel paciente/encounter.

## Entregables
- Jobs simulados ejecutan y persisten estado; UI de reglas funcional.

## Criterios (DOR/DOD)
- DOR: canales priorizados (WhatsApp/llamada).
- DOD: job corre en entorno dev, registra auditoría de intentos.

## Riesgos
- Tiempos de ejecución → logs y reintentos.