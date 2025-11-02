# Protocolo de Pruebas de Usabilidad - InfoSalud

## Información general

**Producto:** InfoSalud - Sistema de seguimiento digital de pacientes crónicos  
**Versión:** MVP Sprint 2  
**Fecha de planificación:** Octubre 2025  
**Fecha de ejecución:** Sprint 3 (Noviembre 2025)  
**Responsables:** 
- Isabella Márquez Cifuentes (Tester - Líder)
- Mariana García Zapata (Diseñadora de Producto)
- Valeria Cardona Urrea (Analista)

---

## Objetivos de las pruebas

### Objetivo general
Evaluar la usabilidad, comprensibilidad y satisfacción de los usuarios finales con las interfaces principales de InfoSalud, identificando problemas de uso, barreras de interacción y oportunidades de mejora antes del despliegue final.

### Objetivos específicos
1. Validar que los médicos pueden visualizar y gestionar eficientemente el panel de pacientes crónicos
2. Verificar que los auxiliares de enfermería pueden registrar información de seguimiento de manera ágil y sin errores
3. Evaluar que los administradores comprenden y utilizan correctamente los filtros y reportes del sistema
4. Medir la satisfacción general de los usuarios con la interfaz y flujos de trabajo
5. Identificar puntos críticos de fricción que afecten la adopción del sistema

---

## Perfil de participantes

### Criterios de selección

| Rol de usuario | Cantidad | Criterios de inclusión | Criterios de exclusión |
|----------------|----------|------------------------|------------------------|
| **Médico general** | 4 | - Trabajo activo en IPS ambulatoria<br>- Manejo de pacientes crónicos<br>- Uso básico de computador<br>- Edad: 28-60 años | - Participación en diseño del sistema<br>- Expertos en tecnología médica |
| **Auxiliar de enfermería** | 4 | - Experiencia en visitas domiciliarias<br>- Registro de signos vitales<br>- Uso de smartphone<br>- Edad: 22-55 años | - Nula experiencia con dispositivos móviles |
| **Coordinador/Administrador** | 3 | - Rol de supervisión médica o administrativa<br>- Generación de reportes<br>- Conocimiento de indicadores de salud | - Personal de sistemas o IT |
| **TOTAL** | **11** | | |

### Reclutamiento
- **Fuente principal:** IPS piloto y 2 IPS adicionales en Medellín
- **Incentivo:** Certificado de participación en pruebas de innovación en salud + refrigerio
- **Consentimiento:** Firma de documento de participación voluntaria y uso de datos anónimos

---

## Metodología

### Tipo de prueba
**Pruebas de usabilidad moderadas presenciales**, con observación directa y protocolo de pensamiento en voz alta (Think Aloud).

### Duración
- **Por sesión:** 60 minutos
- **Distribución:**
  - Introducción y consentimiento: 5 min
  - Ejecución de tareas: 40 min
  - Cuestionario post-prueba: 10 min
  - Entrevista de cierre: 5 min

### Ubicación
- IPS piloto (sala de reuniones)
- Ambiente tranquilo, sin interrupciones
- Computador con InfoSalud en ambiente de staging
- Dispositivo móvil para pruebas con auxiliares

### Materiales y herramientas
- Computadores con acceso a InfoSalud (versión de prueba)
- Smartphones/tablets para interfaz móvil
- Formularios de consentimiento
- Guías de tareas impresas
- Cuestionarios SUS (System Usability Scale)
- Software de grabación de pantalla: OBS Studio o similar
- Cámara para registro de expresiones (opcional, con consentimiento)
- Cronómetro
- Hojas de observación para moderadores

---

## Tareas de evaluación

### Módulo 1: Panel médico (Médicos generales)

#### Tarea 1.1: Acceso y visualización de lista de pacientes
**Descripción:** Ingrese al sistema con sus credenciales y localice la lista de pacientes crónicos asignados a usted.

**Criterios de éxito:**
- Ingreso exitoso en menos de 30 segundos
- Identificación de la lista de pacientes en menos de 20 segundos
- Sin errores de navegación

**Preguntas de observación:**
- ¿El usuario encuentra intuitivamente dónde están sus pacientes?
- ¿Comprende la información mostrada en la lista?
- ¿Identifica rápidamente pacientes prioritarios o con alertas?

---

#### Tarea 1.2: Filtrar pacientes por diagnóstico
**Descripción:** Use los filtros disponibles para mostrar únicamente los pacientes con diagnóstico de "Diabetes Mellitus".

**Criterios de éxito:**
- Localización del filtro en menos de 15 segundos
- Aplicación correcta del filtro en el primer intento
- Comprensión de los resultados filtrados

**Preguntas de observación:**
- ¿El usuario identifica dónde están los filtros?
- ¿La funcionalidad de filtrado es clara?
- ¿Los resultados coinciden con sus expectativas?

---

#### Tarea 1.3: Ver detalle de un paciente específico
**Descripción:** Seleccione el paciente "María González" y revise su historial de asistencia y última cita realizada.

**Criterios de éxito:**
- Acceso al detalle del paciente en menos de 10 segundos
- Localización de información de última cita en menos de 20 segundos
- Comprensión de la información presentada

**Preguntas de observación:**
- ¿La información está organizada de forma clara?
- ¿El usuario identifica rápidamente los datos más relevantes?
- ¿Hay información que esperaba ver y no encuentra?

---

#### Tarea 1.4: Identificar paciente con alerta clínica
**Descripción:** Revise la lista de pacientes e identifique aquellos que tienen alertas clínicas activas.

**Criterios de éxito:**
- Identificación de al menos 2 pacientes con alertas en menos de 30 segundos
- Comprensión del tipo de alerta
- Acción apropiada ante la alerta (revisar detalle)

**Preguntas de observación:**
- ¿Las alertas son visualmente prominentes?
- ¿El usuario comprende la urgencia/prioridad de cada alerta?
- ¿El sistema facilita la toma de decisiones?

---

### Módulo 2: Registro de Seguimiento (Auxiliares de enfermería)

#### Tarea 2.1: Registrar visita domiciliaria
**Descripción:** Registre una visita domiciliaria al paciente "Carlos Ramírez", incluyendo presión arterial 150/95 mmHg y glucemia 180 mg/dL.

**Criterios de éxito:**
- Localización de la opción de registro en menos de 20 segundos
- Completar formulario en menos de 2 minutos
- Guardado exitoso sin errores

**Preguntas de observación:**
- ¿El formulario es intuitivo?
- ¿Los campos están claramente etiquetados?
- ¿El usuario sabe qué información es obligatoria?

---

#### Tarea 2.2: Registrar síntomas de descompensación
**Descripción:** Durante una llamada telefónica, la paciente "Ana Pérez" reporta disnea (dificultad para respirar) y edema en piernas. Registre esta información.

**Criterios de éxito:**
- Selección correcta de síntomas en menos de 1 minuto
- Generación automática de alerta al médico
- Confirmación de registro exitoso

**Preguntas de observación:**
- ¿El usuario encuentra fácilmente los síntomas en el sistema?
- ¿Comprende que se generará una alerta?
- ¿El sistema da feedback claro sobre la acción realizada?

---

#### Tarea 2.3: Consultar historial de seguimiento de un paciente
**Descripción:** Busque el paciente "Jorge Martínez" y revise las últimas 3 visitas o llamadas registradas.

**Criterios de éxito:**
- Búsqueda del paciente en menos de 30 segundos
- Acceso al historial en menos de 20 segundos
- Comprensión de la cronología de eventos

**Preguntas de observación:**
- ¿La búsqueda de pacientes es eficiente?
- ¿El historial se presenta de forma clara?
- ¿Se distinguen fácilmente los diferentes tipos de seguimiento?

---

### Módulo 3: Panel Administrativo (Coordinadores/Administradores)

#### Tarea 3.1: Visualizar panel general de pacientes
**Descripción:** Ingrese al panel administrativo y observe la información general de todos los pacientes crónicos de la IPS.

**Criterios de éxito:**
- Acceso al panel en menos de 15 segundos
- Comprensión de las métricas principales mostradas
- Identificación de información relevante para gestión

**Preguntas de observación:**
- ¿El dashboard presenta información de valor?
- ¿Los indicadores son comprensibles?
- ¿Falta alguna métrica que el usuario esperaba ver?

---

#### Tarea 3.2: Filtrar pacientes por médico tratante
**Descripción:** Use los filtros para ver únicamente los pacientes asignados a la Dra. Laura Gómez.

**Criterios de éxito:**
- Aplicación del filtro en menos de 30 segundos
- Resultados correctos y comprensibles
- Facilidad para remover o cambiar filtro

**Preguntas de observación:**
- ¿Los filtros administrativos son intuitivos?
- ¿El usuario puede combinar múltiples filtros?
- ¿Los resultados se actualizan de forma clara?

---

#### Tarea 3.3: Generar reporte de asistencia mensual
**Descripción:** Genere un reporte que muestre la tasa de asistencia a citas del último mes.

**Criterios de éxito:**
- Localización de opción de reportes en menos de 30 segundos
- Generación exitosa del reporte
- Comprensión de la información presentada

**Preguntas de observación:**
- ¿El usuario sabe dónde buscar reportes?
- ¿El proceso de generación es claro?
- ¿El formato del reporte es útil y legible?

---

#### Tarea 3.4: Ordenar lista de pacientes por última atención
**Descripción:** Ordene la lista de pacientes para ver primero aquellos que tienen más tiempo sin atención médica.

**Criterios de éxito:**
- Aplicación del ordenamiento en menos de 20 segundos
- Comprensión del resultado
- Sin confusión con otras opciones

**Preguntas de observación:**
- ¿La función de ordenamiento es visible?
- ¿El usuario comprende cómo funciona?
- ¿Los resultados son los esperados?

---

## Hipótesis de usabilidad

### Hipótesis 1: Claridad visual
**H1:** Los médicos identificarán pacientes con alertas clínicas en menos de 30 segundos gracias al uso de códigos de color (rojo=urgente, amarillo=precaución, verde=estable).

**Métricas:**
- Tiempo promedio de identificación de alertas
- Tasa de éxito en identificación correcta
- Nivel de confianza del usuario (escala 1-5)

---

### Hipótesis 2: Eficiencia en registro
**H2:** Los auxiliares completarán el registro de visita domiciliaria en menos de 2 minutos debido a formularios pre-estructurados y campos con autocompletado.

**Métricas:**
- Tiempo promedio de completar registro
- Número de errores cometidos
- Satisfacción con el proceso (SUS)

---

### Hipótesis 3: Comprensibilidad de filtros
**H3:** El 80% de los administradores aplicarán correctamente filtros múltiples en su primer intento, gracias a etiquetas claras y feedback visual inmediato.

**Métricas:**
- Tasa de éxito en primer intento
- Número de intentos hasta lograr objetivo
- Frustración reportada (escala 1-5)

---

### Hipótesis 4: Navegación intuitiva
**H4:** Los usuarios encontrarán las funciones principales (lista, filtros, detalle) sin ayuda externa en el 90% de los casos, debido al diseño basado en patrones conocidos de aplicaciones web médicas.

**Métricas:**
- Porcentaje de tareas completadas sin ayuda
- Número de veces que solicitan ayuda
- Confianza en navegación autónoma

---

### Hipótesis 5: Satisfacción general
**H5:** InfoSalud obtendrá un puntaje SUS superior a 70 puntos (por encima del promedio), indicando buena usabilidad general.

**Métricas:**
- Puntaje SUS promedio por rol
- Puntaje SUS general del sistema
- Intención de uso continuo (%)

---

## Preguntas de investigación

### Sobre funcionalidad
1. ¿Qué funcionalidades son más utilizadas y cuáles son ignoradas?
2. ¿Existen funciones críticas que los usuarios no encuentran?
3. ¿Hay pasos innecesarios en los flujos principales?
4. ¿Los usuarios comprenden todas las opciones disponibles?

### Sobre diseño de interfaz
5. ¿La jerarquía visual facilita la identificación de información prioritaria?
6. ¿Los iconos y etiquetas son comprensibles sin explicación?
7. ¿Los colores y alertas visuales comunican efectivamente la urgencia?
8. ¿El diseño responsivo funciona correctamente en dispositivos móviles?

### Sobre flujos de trabajo
9. ¿Los flujos de trabajo se alinean con las prácticas reales de los usuarios?
10. ¿Existen puntos de fricción que retrasen tareas rutinarias?
11. ¿El sistema reduce o aumenta la carga de trabajo percibida?
12. ¿Los usuarios pueden recuperarse fácilmente de errores?

### Sobre adopción y satisfacción
13. ¿Los usuarios perciben valor inmediato en el uso del sistema?
14. ¿Qué barreras perciben para adoptar InfoSalud en su trabajo diario?
15. ¿Qué aspectos generan mayor satisfacción o frustración?
16. ¿Recomendarían el sistema a colegas de otras IPS?

---

## Criterios de evaluación

### Criterios cuantitativos

| Métrica | Objetivo | Aceptable | Inaceptable |
|---------|----------|-----------|-------------|
| **Tasa de éxito en tareas** | >90% | 75-90% | <75% |
| **Tiempo promedio por tarea** | Dentro del estimado | +20% del estimado | >+50% del estimado |
| **Errores por sesión** | 0-1 | 2-3 | >3 |
| **Puntaje SUS** | >80 | 70-80 | <70 |
| **Tareas completadas sin ayuda** | >85% | 70-85% | <70% |
| **Nivel de confianza (1-5)** | >4.0 | 3.5-4.0 | <3.5 |

### Criterios ualitativos

**Severidad de problemas identificados:**

| Nivel | Descripción | Acción requerida |
|-------|-------------|------------------|
| **Crítico** | Impide completar tarea principal, causa pérdida de datos | Corrección inmediata antes del lanzamiento |
| **Alto** | Genera frustración significativa, múltiples intentos necesarios | Corrección prioritaria en Sprint 3 |
| **Medio** | Causa confusión temporal, impacta eficiencia | Corrección antes del lanzamiento si es posible |
| **Bajo** | Molestia menor, no impacta funcionalidad | Registro para mejora futura |

---

## Instrumentos de medición

### 1. System Usability Scale (SUS)

Cuestionario estandarizado de 10 preguntas con escala Likert 1-5:

1. Creo que me gustaría utilizar este sistema frecuentemente
2. Encontré el sistema innecesariamente complejo
3. Pensé que era fácil utilizar el sistema
4. Creo que necesitaría del apoyo de un experto para utilizar este sistema
5. Encontré que las funciones del sistema estaban bien integradas
6. Pensé que había demasiada inconsistencia en el sistema
7. Me imagino que la mayoría de las personas aprenderían a utilizar el sistema rápidamente
8. Encontré el sistema muy complicado de utilizar
9. Me sentí muy confiado/a utilizando el sistema
10. Necesité aprender muchas cosas antes de poder utilizar el sistema

**Cálculo del puntaje:** [(suma ítems impares - 5) + (25 - suma ítems pares)] × 2.5

---

### 2. Cuestionario de satisfacción Post-Tarea

Escala Likert 1-5 (1=Muy difícil, 5=Muy fácil):

1. ¿Qué tan fácil fue completar esta tarea?
2. ¿Qué tan claro fue el objetivo de la tarea?
3. ¿Qué tan confiado/a se sintió realizando la tarea?
4. ¿Qué tan satisfecho/a está con el resultado?

---

### 3. Entrevista semi-estructurada de cierre

**Preguntas generales:**
1. ¿Qué fue lo que más le gustó del sistema?
2. ¿Qué fue lo que más le frustró o complicó?
3. ¿Hay alguna funcionalidad que esperaba encontrar y no estaba?
4. Si pudiera cambiar una cosa del sistema, ¿qué sería?
5. ¿Cómo compara InfoSalud con otras herramientas que usa en su trabajo?
6. ¿Usaría este sistema en su trabajo diario? ¿Por qué sí o por qué no?

**Preguntas específicas por rol:**

**Para médicos:**
- ¿El sistema le ayudaría a tomar mejores decisiones sobre sus pacientes?
- ¿Cómo impactaría InfoSalud en su carga de trabajo?

**Para auxiliares:**
- ¿El registro móvil es práctico para uso en campo?
- ¿Qué tan rápido cree que aprendería a usar el sistema sin entrenamiento?

**Para administradores:**
- ¿Los reportes le dan la información que necesita para gestionar la IPS?
- ¿Qué indicadores adicionales le gustaría ver?

---

### 4. Hoja de observación del moderador

Registro durante cada tarea:

```
Participante: ___________ | Rol: ___________ | Fecha: ___________
Tarea: ___________

[  ] Inicio de tarea: HH:MM:SS
[  ] Fin de tarea: HH:MM:SS
[  ] Duración total: _____ segundos

Éxito: [  ] Completo  [  ] Parcial  [  ] Fallido

Errores cometidos:
- __________________________________________
- __________________________________________

Solicitudes de ayuda: [  ] Sí  [  ] No
Cantidad: _____

Expresiones verbales destacadas:
__________________________________________
__________________________________________

Lenguaje corporal (frustración, confusión, satisfacción):
__________________________________________

Observaciones adicionales:
__________________________________________
__________________________________________
```

---

## Guion para el moderador

### Introducción (5 minutos)

"Buenos días/tardes. Mi nombre es [nombre] y le agradezco por participar en esta sesión de pruebas de usabilidad para InfoSalud, un nuevo sistema para el seguimiento de pacientes crónicos.

Esta sesión durará aproximadamente una hora. Durante este tiempo, le pediré que realice algunas tareas usando el sistema mientras piensa en voz alta, es decir, que nos cuente lo que está pensando mientras lo usa.

Es importante que sepa que:
- **Estamos evaluando el sistema, no a usted.** No hay respuestas correctas o incorrectas.
- **Cualquier dificultad que encuentre nos ayuda a mejorar** el sistema.
- **Puede abandonar la prueba en cualquier momento** sin ninguna consecuencia.
- **Sus datos serán anónimos** y solo se usarán para mejorar InfoSalud.

¿Tiene alguna pregunta antes de comenzar?

Por favor, lea y firme este consentimiento informado si está de acuerdo en participar."

---

### Durante las tareas

**Instrucciones generales:**
"Le voy a entregar una tarjeta con una tarea. Por favor, léala en voz alta y luego intente completarla. Mientras lo hace, por favor piense en voz alta: díganos qué está buscando, qué espera que suceda, si algo le sorprende o confunde.

Recuerde: no hay respuestas incorrectas. Si tiene dificultades, es información valiosa para nosotros.

Yo estaré aquí observando y tomando notas, pero no podré ayudarle a menos que esté completamente bloqueado/a."

**Si el participante se bloquea:**
- Nivel 1 (30 seg bloqueado): "¿Qué está buscando hacer ahora?"
- Nivel 2 (60 seg bloqueado): "¿Qué esperaba encontrar aquí?"
- Nivel 3 (90 seg bloqueado): "¿Le gustaría un pequeño consejo?" → Dar pista mínima
- Nivel 4 (2 min bloqueado): "Pasemos a la siguiente tarea"

**Después de cada tarea:**
"Muy bien, gracias. ¿Podría calificar qué tan fácil o difícil fue completar esta tarea?" [Entregar cuestionario post-tarea]

---

### Cierre (5 minutos)

"Excelente, hemos terminado con las tareas. Para finalizar, me gustaría hacerle algunas preguntas generales sobre su experiencia con InfoSalud."

[Realizar entrevista semi-estructurada]

"Muchas gracias por su tiempo y sus valiosos comentarios. Nos serán de gran ayuda para mejorar InfoSalud. ¿Tiene alguna pregunta final?"

[Entregar certificado de participación]

---

## Plan de análisis de datos

### Análisis cuantitativo

**1. Métricas de desempeño:**
- Calcular promedios y desviaciones estándar de tiempos por tarea
- Calcular tasas de éxito por tarea y por rol de usuario
- Contar errores totales y por tipo
- Calcular puntajes SUS individuales y promedios por rol

**2. Análisis comparativo:**
- Comparar métricas entre diferentes roles de usuario
- Identificar tareas con mayores tasas de fracaso
- Identificar tareas que exceden tiempos esperados

**3. Validación de hipótesis:**
- Comparar resultados contra criterios definidos en hipótesis
- Determinar si se aceptan o rechazan las hipótesis planteadas

---

### Análisis cualitativo

**1. Análisis de comentarios:**
- Transcribir comentarios relevantes del think-aloud
- Categorizar comentarios por: positivos, negativos, sugerencias, confusiones
- Identificar patrones comunes entre participantes

**2. Análisis de problemas:**
- Listar todos los problemas identificados
- Clasificar por severidad (crítico, alto, medio, bajo)
- Priorizar según frecuencia de ocurrencia y impacto
- Asociar problemas con componentes específicos de la interfaz

**3. Análisis de satisfacción:**
- Sintetizar respuestas de entrevistas de cierre
- Identificar aspectos más valorados y más criticados
- Extraer insights sobre expectativas vs. realidad

---

### Formato de reporte de hallazgos

**Para cada problema identificado:**

```
ID: US-P-001
Título: [Descripción breve del problema]
Severidad: [Crítico / Alto / Medio / Bajo]
Frecuencia: [X de Y participantes]
Ubicación: [Módulo, pantalla, componente específico]
Descripción detallada:
[Qué ocurre, contexto, pasos para reproducir]

Impacto en el usuario:
[Cómo afecta la experiencia y objetivos del usuario]

Evidencia:
- Cita participante 1: "..."
- Cita participante 2: "..."
- Captura de pantalla adjunta

Recomendación:
[Propuesta de solución específica]

Prioridad para corrección: [Inmediata / Sprint 3 / Backlog futuro]
```

---

## Cronograma de ejecución (Sprint 3)

| Semana | Actividad | Responsable | Duración |
|--------|-----------|-------------|----------|
| **Semana 1** | | | |
| Lunes | Reclutamiento de participantes | Isabella | 2 días |
| Miércoles | Preparación de materiales y ambiente | Mariana / Isabella | 1 día |
| Jueves | Piloto con 1 participante interno | Equipo completo | 2 horas |
| Viernes | Ajustes al protocolo según piloto | Isabella / Mariana | 4 horas |
| **Semana 2** | | | |
| Lunes-Miércoles | Sesiones con médicos (4 participantes) | Isabella (moderador)<br>Valeria (observador) | 4 horas |
| Jueves | Sesiones con auxiliares (2 participantes) | Isabella / Mariana | 2 horas |
| Viernes | Sesiones con auxiliares (2 participantes) | Isabella / Mariana | 2 horas |
| **Semana 3** | | | |
| Lunes | Sesiones con administradores (3 participantes) | Isabella / Valeria | 3 horas |
| Martes-Miércoles | Análisis de datos y compilación | Isabella / Valeria | 2 días |
| Jueves | Elaboración de reporte de hallazgos | Isabella | 1 día |
| Viernes | Presentación de resultados al equipo | Isabella | 2 horas |
| **Semana 4** | | | |
| Lunes-Viernes | Implementación de correcciones críticas | Dixon / Sebastián | 5 días |

---

## Recursos necesarios

### Recursos humanos
- Moderador principal: Isabella Márquez (Tester)
- Moderador de apoyo: Mariana García (para sesiones móviles)
- Observador/tomador de notas: Valeria Cardona
- Apoyo técnico en standby: Dixon Calderón / Sebastián Acosta

### Recursos tecnológicos
- 2 computadores con InfoSalud instalado (ambiente staging)
- 2 smartphones con app móvil (Android/iOS)
- Software de grabación: OBS Studio
- Cronómetro/timer
- Formularios digitales (Google Forms o similar)
- Espacio de almacenamiento para videos: Google Drive (50GB)

### Recursos físicos
- Sala privada en IPS piloto (reservar 3 semanas)
- Mesa y sillas cómodas
- Iluminación adecuada
- Conexión a internet estable
- Refrigerios para participantes

### Recursos documentales
- 15 copias de consentimiento informado
- 15 copias de guías de tareas
- 15 copias de cuestionario SUS
- 15 certificados de participación
- Hojas de observación (30 unidades)

### Presupuesto estimado
| Ítem | Costo |
|------|-------|
| Refrigerios para participantes | $300.000 |
| Impresiones y papelería | $150.000 |
| Certificados de participación | $100.000 |
| Transporte del equipo evaluador | $200.000 |
| Contingencia | $100.000 |
| **TOTAL** | **$850.000 COP** |

---

## Criterios de éxito del protocolo

El protocolo de pruebas se considerará exitoso si:

1. Se completan sesiones con al menos 10 de los 11 participantes planeados
2. Se identifican al menos 15 problemas de usabilidad específicos
3. Se obtiene puntaje SUS promedio que permita decisiones informadas
4. Se documentan al menos 10 insights cualitativos accionables
5. El 80% de las grabaciones son de calidad suficiente para análisis
6. El reporte de hallazgos se entrega máximo 3 días después de última sesión
7. El equipo de desarrollo recibe recomendaciones priorizadas y claras

---

## Consideraciones éticas

### Consentimiento informado
Todos los participantes deben firmar un documento que incluya:
- Propósito de la prueba
- Duración estimada
- Uso de grabaciones (video/audio)
- Anonimización de datos
- Derecho a retirarse en cualquier momento
- Ausencia de riesgos
- Contacto para preguntas

### Privacidad y confidencialidad
- Los datos personales se mantendrán en archivo separado de los resultados
- Las grabaciones se identificarán solo por código (P01, P02, etc.)
- Los videos se almacenarán en carpeta protegida con acceso solo al equipo
- Los datos se eliminarán 6 meses después del proyecto

### Bienestar del participante
- El moderador debe detectar signos de estrés excesivo y ofrecer pausas
- No se debe presionar al participante para continuar si desea detenerse
- Se debe mantener tono amable y neutral, sin juicios
- Se agradece sinceramente la participación al finalizar

---

## Entregables finales

1. **Reporte ejecutivo de usabilidad** (máx. 10 páginas)
   - Resumen de hallazgos principales
   - Puntaje SUS y métricas clave
   - Top 10 problemas priorizados
   - Recomendaciones de alto nivel

2. **Reporte detallado de problemas** (formato especificado)
   - Listado completo de problemas con severidad
   - Evidencia para cada problema
   - Recomendaciones específicas de corrección

3. **Anexos**
   - Transcripciones relevantes
   - Capturas de pantalla de problemas
   - Resultados de cuestionarios (raw data)
   - Videos destacados (clips de 2-3 min)

4. **Presentación para stakeholders** (20 slides)
   - Visualización de datos cuantitativos
   - Quotes destacados de participantes
   - Demos de problemas críticos
   - Roadmap de correcciones

---

## Aprobaciones

| Rol | Nombre | Firma | Fecha |
|-----|--------|-------|-------|
| Tester - Líder del protocolo | Isabella Márquez Cifuentes | _________ | _______ |
| Diseñadora de producto | Mariana García Zapata | _________ | _______ |
| Analista | Valeria Cardona Urrea | _________ | _______ |
| Arquitecto de software | Sebastián Acosta Molina | _________ | _______ |
| Coordinador IPS Piloto | __________________ | _________ | _______ |

---

## Notas adicionales

- Este protocolo está sujeto a ajustes menores según disponibilidad de participantes
- En caso de emergencia o imposibilidad de sesión presencial, se evaluará modalidad remota con adaptaciones
- Los resultados de las pruebas serán insumo para priorización del backlog post-lanzamiento
- Se recomienda realizar pruebas de usabilidad de seguimiento cada 6 meses post-lanzamiento