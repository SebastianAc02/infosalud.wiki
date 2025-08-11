# Sección 3: User Story Mapping y Backlog del Producto 

## Story Mapping:
[Story Mapping](https://miro.com/app/board/uXjVJWrXKBo=)

![User Story Mapping for Product Teams (5)](https://github.com/user-attachments/assets/7a959873-3ace-44df-a989-0ac9fdbfa8a9)

## Backlog:
[Backlog](https://github.com/users/SebastianAc02/projects/2)

## Sprint 1 Planning: 
### Historias de usuario asignadas para el Sprint 1: 

1. Registrar pacientes crónicos
HU:
Como auxiliar de enfermería, quiero registrar pacientes crónicos en el sistema para poder hacerles seguimiento.

Tareas a cumplir:
- Crear formulario de registro.
- Conectar con la base de datos de pacientes.
- Validar campos requeridos (nombre, documento, EPS, diagnóstico).
- Almacenar datos en el sistema.
- Mostrar mensaje de confirmación.
Criterios de aceptación:
- El sistema permite ingresar los datos básicos del paciente.
- Se valida que el paciente no esté duplicado.
- Se muestra confirmación del registro exitoso.
Estimación de esfuerzo: 3
Responsable: Auxiliar de enfermería

## --------------------------------------------------------------------------------------------------------------

2. Actualizar datos de contacto del paciente
Historia:
Como auxiliar de enfermería, quiero poder actualizar los datos de contacto del paciente.

Tareas a cumplir:
- Habilitar edición de campos de contacto.
- Mostrar datos actuales.
- Validar campos antes de guardar.
- Registrar cambios en el historial.
Criterios de aceptación:
- Teléfono, dirección y correo se pueden editar.
- El sistema guarda historial de cambios.
- Solo personal autorizado puede modificar datos.
Estimación de esfuerzo: 2
Responsable: Auxiliar de enfermería

## --------------------------------------------------------------------------------------------------------------

3. Validar afiliación del paciente
Historia:
Como auxiliar de enfermería, quiero validar la afiliación del paciente antes de registrarlo.

Tareas a cumplir:
- Conectar con sistema externo de EPS (simulado en esta fase).
- Mostrar el resultado de la validación.
- Permitir continuar sólo si la afiliación está activa.
Criterios de aceptación:
- Se puede verificar la afiliación.
- El botón de registro se desactiva si la afiliación no es válida.
- Se notifica al usuario si hay error o inactividad.
Estimación de esfuerzo: 3
Responsable: Auxiliar de enfermería

## --------------------------------------------------------------------------------------------------------------

4. Registrar diagnóstico y plan de tratamiento
Historia:
Como médico, quiero registrar el diagnóstico y plan de tratamiento del paciente para hacer seguimiento clínico.

Tareas a cumplir:
- Crear campos para diagnóstico y plan.
- Asociar plan con fechas de control.
- Proteger edición para que solo médicos accedan.
- Guardar en el historial clínico del paciente.
Criterios de aceptación:
- Se registra diagnóstico y tratamiento por el médico.
- Los datos quedan ligados al historial del paciente.
- Solo el médico puede editar esta información.
Estimación de esfuerzo: 4
Responsable: Médico

## --------------------------------------------------------------------------------------------------------------

5. Programar recordatorios automáticos
Historia:
Como coordinador, quiero programar recordatorios automáticos para mejorar la asistencia a los controles.

Tareas a cumplir:
- Crear interfaz de configuración.
- Definir canales y fechas de envío.
- Guardar programación por grupo o paciente.
- Integrar con módulo de mensajería.
Criterios de aceptación:
- Se pueden programar recordatorios por rol, canal y fecha.
- El sistema envía automáticamente según configuración.
- Se puede revisar el historial de recordatorios enviados.
Estimación de esfuerzo: 4
Responsable: Coordinador

## --------------------------------------------------------------------------------------------------------------

6. Enviar mensaje por WhatsApp (3 días antes)
Historia:
Como administrador, quiero enviar mensajes por WhatsApp 3 días antes de la cita.

Tareas a cumplir:
- Integrar con servicio de WhatsApp.
- Crear plantilla del mensaje.
- Validar número de contacto.
- Registrar entrega o falla.
Criterios de aceptación:
- El mensaje se envía con plantilla oficial.
- Se registra si el mensaje fue entregado.
- Se notifica si el número no es válido.
Estimación de esfuerzo: 3
Responsable: Administrador

## --------------------------------------------------------------------------------------------------------------

7. Enviar segundo recordatorio (1 día antes)
Historia:
Como administrador, quiero enviar un segundo recordatorio un día antes de la cita.

Tareas a cumplir:
- Verificar si el paciente no ha confirmado.
- Enviar segundo mensaje automático.
- Registrar evento en sistema.
Criterios de aceptación:
- Solo se envía si no hay confirmación previa.
- El mensaje es diferente al primero.
- Se refleja en el panel del coordinador.
Estimación de esfuerzo: 2
Responsable: Administrador

## --------------------------------------------------------------------------------------------------------------

8. Llamar a pacientes sin WhatsApp
Historia:
Como administrador, quiero llamar al paciente si no tiene WhatsApp.

Tareas a cumplir:
- Detectar automáticamente si el número no tiene WhatsApp.
- Generar llamada manual o automatizada.
- Registrar resultado de la llamada.
Criterios de aceptación:
- El sistema identifica pacientes sin WhatsApp.
- Ejecuta una llamada.
- Se registra si fue exitosa o no.
Estimación de esfuerzo: 3
Responsable: Administrador
