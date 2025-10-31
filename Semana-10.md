# Semana 10

## Objetivos
- **Cerrar encounters** (regla: requiere nota firmada).
- **Storage seguro** con URLs firmadas y permisos por paciente/rol.

## Tareas
- Route Handler `POST /api/encounters/close` con validación (Zod).
- Endpoint `POST /api/files/sign` para firmas temporales.
- UI para subir/ver adjuntos respetando RLS.

## Entregables
- Encounter se cierra sólo si cumple reglas; adjuntos operan con firma.

## Criterios
- DOR: definición de ‘nota firmada’.
- DOD: reglas probadas, 403 cuando no cumple; storage sin público.

## Riesgos
- Exposición accidental de archivos → revisar políticas del bucket.
