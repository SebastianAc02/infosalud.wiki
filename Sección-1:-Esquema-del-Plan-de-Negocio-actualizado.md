# Esquema del Plan de Negocio actualizado 

## 1. Introducción

El presente documento actualiza el Plan de Negocio del proyecto **InfoSalud**, consolidando los avances realizados durante los Sprints anteriores. La actualización abarca la caracterización del problema, validación de la solución, análisis de mercado, propuesta de valor, implementación y modelo de sostenibilidad, integrando los resultados operativos y aprendizajes derivados del proceso de desarrollo y pruebas.

---

## 2. Descripción del Problema

La IPS ambulatoria en estudio, con seis sedes en el área metropolitana de Medellín, enfrenta dificultades para realizar seguimiento continuo a pacientes con enfermedades crónicas como **diabetes, hipertensión y EPOC**. 

Actualmente:
- No existe un sistema automatizado de recordatorios de citas.
- No hay mecanismo de confirmación de asistencia.
- Los médicos no cuentan con información consolidada entre consultas.
- Los pacientes presentan **baja alfabetización digital**.

Esto causa:
- Pérdida de **800 a 1.200 citas mensuales**.
- Solo **42% de adherencia** a los controles.
- Mayor presión sobre urgencias y hospitalización por descompensaciones prevenibles.

---

## 3. Solución Propuesta: InfoSalud

**InfoSalud** es una plataforma externa, modular y no invasiva que mejora el seguimiento de pacientes crónicos en IPS ambulatorias mediante:

| Componente | Funcionalidad |
|-----------|---------------|
| Motor de notificaciones | Recordatorios automatizados por WhatsApp y llamadas DTMF. |
| Panel Web Clínico | Visualización del estado del paciente, alertas y seguimiento. |
| Aplicación para auxiliares | Registro de signos vitales y visitas domiciliarias. |
| Dashboard de gestión | Indicadores de adherencia y seguimiento poblacional. |

---

## 4. Propuesta de Valor

| Actores | Beneficios |
|--------|------------|
| Pacientes | Mayor adherencia, acompañamiento continuo y accesibilidad. |
| Médicos | Visión consolidada de evolución del paciente y riesgo. |
| IPS | Menos citas perdidas, menos reingresos y mejor indicador de calidad. |

Diferenciadores clave:
- No requiere modificar la historia clínica institucional.
- Diseñado para adultos mayores y baja alfabetización digital.
- Escalable para múltiples sedes.

---

## 5. Análisis del Mercado

Según la **Cuenta de Alto Costo 2023**:
- 5.6 millones de hipertensos.
- 1.98 millones de diabéticos.
- Prevalencia EPOC entre 5% y 9%.

El problema de adherencia es **nacional** y constante en el sistema de salud.

**Segmento objetivo:**  
IPS de primer nivel con 1.000 – 10.000 pacientes crónicos bajo seguimiento.

---

## 6. Estrategia de Implementación

| Fase | Actividades | Tiempo |
|------|------------|--------|
| Diseño | Arquitectura, flujos, interfaz | 2 semanas |
| Desarrollo | Backend + Frontend | 4–6 semanas |
| Pruebas | Usabilidad + funcionalidad | 2 semanas |
| Despliegue | Capacitación y puesta en marcha | 2 semanas |

Tecnologías utilizadas:
- Backend: **FastAPI**
- Frontend: **React / Next.js**
- Nube: **Azure**
- Mensajería: **WhatsApp Business API / Twilio**
- Base de datos: **PostgreSQL**

---

## 7. Modelo de Ingresos (Sostenibilidad)

El modelo se basa en **suscripción mensual por paciente activo**.

| Concepto | Valor estimado |
|----------|----------------|
| Costo de operación mensual | Bajo por uso de servicios escalables |
| Punto de equilibrio | Alrededor de 7.400 pacientes |
| Margen estimado primer año | ≈ 27% |

---

## 8. Riesgos y Contingencias

| Riesgo | Prob. | Impacto | Mitigación |
|--------|------|---------|------------|
| Baja alfabetización digital | Media | Alta | Interfaces simplificadas, capacitación guiada |
| Caída o restricciones de WhatsApp/Twilio | Media | Alta | Fallback a SMS/llamada automática |
| Resistencia al cambio del personal | Media | Media | Acompañamiento y entrenamiento inicial |
| Falta de datos actualizados del paciente | Media | Media | Proceso de verificación en campo por auxiliares |

---

## 9. Conclusión y Viabilidad del Proyecto

La evaluación técnica, operativa y financiera demuestra que **InfoSalud es viable**:

- **Técnicamente**, la arquitectura es escalable, segura y modular.
- **Operativamente**, el flujo se adapta a los roles reales de la IPS.
- **Económicamente**, el modelo permite sostenibilidad y crecimiento progresivo.

👉 Se recomienda proceder a expansión progresiva después del piloto controlado.

