# Sección 1: Generalidades del proyecto

## 1. Descripción del problema y su solución software

###  Descripción del problema:

La IPS ambulatoria en estudio, con seis sedes en el área metropolitana de Medellín, enfrenta una limitación crítica en el seguimiento digital de pacientes con enfermedades crónicas como diabetes, hipertensión y EPOC. Aunque estos pacientes requieren controles periódicos entre 1 y 3 meses, actualmente no existe un sistema automatizado que les recuerde sus citas, confirme asistencia o permita el monitoreo de alertas tempranas entre consultas. Esta brecha provoca la pérdida de entre 800 y 1.200 citas mensuales y una baja adherencia a los controles, con solo el 42% de los pacientes crónicos asistiendo de forma regular.

Además, los médicos generales no cuentan con una visión consolidada del estado del paciente entre controles, lo que impide actuar preventivamente y genera mayores complicaciones clínicas. Esta situación incrementa la presión sobre los servicios de urgencias y hospitalización, y afecta negativamente los indicadores de calidad en la atención crónica.

El problema se ve agravado por dos restricciones clave:
- La baja alfabetización digital de los pacientes (en su mayoría adultos mayores).
- La imposibilidad de intervenir directamente el sistema de historia clínica institucional.

---

###  Resumen de la solución software:

Proponemos el desarrollo de **InfoSalud**, una solución tecnológica externa, modular y no invasiva, diseñada para fortalecer el seguimiento de pacientes crónicos en IPS ambulatorias. InfoSalud opera de forma complementaria a los sistemas actuales y se enfoca en tres componentes estratégicos:

- **Recordatorios automatizados y multicanal**: A través de WhatsApp y llamadas automáticas, el sistema enviará recordatorios de citas, confirmaciones y notificaciones personalizadas, adaptadas al nivel de alfabetización digital y necesidades médicas del paciente. Por otro lado, si el paciente cuenta con una edad igual o mayor a 60 años, sus recordatorios se focalizarán a ser hechos de una manera mucho más amigable y sencilla. 

- **Panel de seguimiento clínico**: Plataforma web para médicos y coordinadores, que consolida información clave de seguimiento (asistencia a controles, alertas por síntomas autorreportados, historial de contacto), permitiendo una visión longitudinal del paciente sin modificar la historia clínica oficial. A partir de esta información, se facilitaría el aprobar los tratamientos designados al paciente en cuestión.

- ** Herramienta para auxiliares de enfermería**: Interfaz sencilla para el registro de visitas domiciliarias o llamadas telefónicas, con detección automatizada de posibles signos de descompensación y generación de alertas tempranas al equipo médico.

InfoSalud busca mejorar la adherencia al tratamiento, prevenir complicaciones y fortalecer la atención centrada en el paciente. Todo esto sin requerir una reestructuración de la infraestructura digital existente, lo que lo hace viable, escalable y efectivo para IPS con recursos limitados y alta carga operativa.

---

## 2. Personas y roles del proyecto

| Nombre                          | Correo institucional         | Rol a desempeñar     |
|---------------------------------|------------------------------|----------------------|
| Mariana García Zapata          | mgarciaz2@eafit.edu.co       | Diseñador de producto|
| Dixon Andres Calderon Ortega   | dacalderoo@eafit.edu.co      | Programador          |
| Valeria Cardona Urrea          | vcardonau@eafit.edu.co       | Analista             |
| Sebastián Acosta Molina        | sdacostam@eafit.edu.co       | Arquitecto           |
| Isabella Márquez Cifuentes     | imarquec@eafit.edu.co        | Tester               |

---

## 3. Público objetivo y contexto

###  Público objetivo:

- **Pacientes crónicos (subsidiados y contributivos)**  
  - pacientes con enfermedades como hipertensión, diabetes y EPOC.  
  - Adultos mayores que cuenten con enfermedades crónicas
  - Nivel medio o bajo de alfabetización digital.  
  - Preferencia por WhatsApp o llamadas.  
  - Interacción pasiva (recibir recordatorios, responder formularios simples).  

- **Médicos generales**  
  - Encargados de los controles periódicos.  
  - Necesitan acceso a reportes y alertas clínicas.  
  - Usan un panel web sencillo y seguro.

- **Coordinadores médicos**  
  - Monitorean indicadores de atención crónica y alertas globales.  
  - Acceden a dashboards y reportes por sede/paciente.

- **Auxiliares de enfermería**  
  - Realizan visitas domiciliarias o llamadas de seguimiento.  
  - Registran signos vitales y síntomas en una interfaz móvil responsiva.

- **Personal administrativo**  
  - Apoyan en la programación de citas y confirmaciones.  
  - Acceso limitado al sistema.

---

###  Sistemas de hardware y software involucrados:

#### **Hardware:**
- Teléfonos móviles de los pacientes (Android/iPhone).
- Computadores en sedes médicas.
- Tabletas o celulares del personal auxiliar.

#### **Software:**
- Sistema de historia clínica (no se modifica ni se integra).
- Plataforma web InfoSalud (acceso por navegador)
  - Backend: FastAPI.
  - Frontend: REACT, NextJs.
- API de WhatsApp Business o Twilio para comunicación.
- Sistema de llamadas automáticas (DTMF).
- Base de datos externa (PostgreSQL, MySQL, etc.).

### Diagrama de conexto
<img width="1045" height="730" alt="image" src="https://github.com/user-attachments/assets/9e28edd2-7841-4a5c-80ce-8a498cf45016" />

---

## 4. Descripción del proceso de interacción

###  Paciente crónico

- El sistema identifica que tiene una cita próxima.  
- Se envía un recordatorio por WhatsApp o llamada automática.  
- El paciente puede confirmar, cancelar o reprogramar.  
- Si no responde, se reintenta.  
- En días intermedios, puede recibir formularios breves de síntomas.  
- Los datos se almacenan y se analizan para generar alertas clínicas si aplica.

###  Médico general

- Inicia sesión en la plataforma web.  
- Consulta su panel de pacientes.  
- Visualiza historial de asistencias, alertas recientes.  
- Consulta reportes individuales previo a la cita.  
- Puede registrar observaciones adicionales (sin duplicar historia clínica).

###  Coordinador médico

- Accede al panel administrativo.  
- Visualiza métricas por sede:  
  - Citas asistidas vs. perdidas.  
  - Pacientes sin seguimiento.  
  - Alertas generadas.  
- Filtra casos críticos y toma decisiones operativas.

### Auxiliar de enfermería

- Inicia sesión en la plataforma móvil.
- Consulta su lista de pacientes asignados.
- Registra signos vitales y síntomas (visita o llamada).
- El sistema analiza los datos y emite alertas si detecta riesgo.
- Las alertas se notifican al médico tratante.

---

## 5. Glosario de términos

| Término                         | Definición                                                                 |
|----------------------------------|----------------------------------------------------------------------------|
| **InfoSalud**                    | Sistema de seguimiento digital para pacientes crónicos en IPS ambulatorias. |
| **Paciente crónico**             | Persona con enfermedades de curso prolongado como diabetes, hipertensión o EPOC. |
| **Seguimiento clínico**          | Acciones para monitorear y controlar el estado de salud entre consultas.   |
| **Recordatorio de cita**         | Notificación enviada al paciente para recordar una cita médica próxima.   |
| **Alerta clínica**               | Notificación automática cuando se detectan síntomas de descompensación.   |
| **Descompensación**              | Empeoramiento clínico de una condición crónica.                           |
| **Plataforma web**               | Interfaz accesible por navegador para médicos y coordinadores.            |
| **Interfaz móvil**               | Versión optimizada para tabletas o celulares, usada por auxiliares.       |
| **Panel de control médico**      | Vista web para médicos que muestra reportes y alertas clínicas.           |
| **Cita de control**              | Consulta médica programada para seguimiento de enfermedades crónicas.     |
| Auxiliar de enfermería           | Profesional de apoyo que realiza visitas o llamadas a pacientes crónicos. |
| **Tasa de adherencia**           | Porcentaje de pacientes que asisten puntualmente a sus controles.         |
| **WhatsApp API**                 | Herramienta para enviar mensajes automáticos desde InfoSalud por WhatsApp. |
| **Sistema de llamadas automáticas** | Servicio de llamadas pregrabadas o interactivas para contacto con pacientes. |
| **Indicadores de calidad en salud** | Métricas sobre el desempeño de la atención médica en una IPS.            |
