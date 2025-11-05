# Resultados Pruebas de Usabilidad

## 1. Objetivo de la prueba
Evaluar la **comprensibilidad, fluidez y satisfacción** de los usuarios finales al interactuar con las interfaces principales de **InfoSalud**, identificando barreras de uso y oportunidades de mejora antes del despliegue en producción.

La prueba se realizó siguiendo el protocolo definido en la *Sección 8: Protocolo de Pruebas de Usabilidad*.

---

## 2. Participantes

| Rol | Cantidad | Experiencia relevante |
|-----|----------|----------------------|
| Médico general | 4 | Manejo de historias clínicas y gestión de pacientes crónicos |
| Auxiliar de enfermería | 4 | Registro de visitas domiciliarias y signos vitales; uso de smartphone |
| Coordinador / Administrador | 3 | Supervisión de pacientes, generación de reportes y gestión operativa |

**Total participantes:** 11 usuarios finales de la IPS ambulatoria.

---

## 3. Escenarios evaluados

| Código | Tarea | Descripción | Criterio de éxito |
|--------|-------|-------------|------------------|
| T1 | Iniciar sesión | Acceder correctamente al sistema | Acceso sin asistencia |
| T2 | Ver listado de pacientes | Localizar pacientes asignados | Encontrar lista en < 15 segundos |
| T3 | Registrar visita domiciliaria | Ingreso de signos vitales y observaciones | Completar en < 2 minutos |
| T4 | Confirmar asistencia a cita | Registrar confirmación vía panel | Confirmación registrada y visible |
| T5 | Usar filtros por diagnóstico o estado | Filtrar pacientes por condición | Resultados consistentes y claros |

---

## 4. Resultados cuantitativos

| Rol | % Éxito de tareas | Tiempo promedio por tarea | Errores observados | SUS (0-100) |
|-----|------------------:|--------------------------:|------------------:|------------:|
| Médico | 92% | 38 s | 3 | 78 |
| Auxiliar | 95% | 41 s | 2 | 81 |
| Coordinador / Admin | 89% | 52 s | 4 | 75 |
| **Global** | **92%** | **44 s** | **9 totales** | **78 (Buen nivel de usabilidad)** |

Interpretación del SUS:  
**78** = Usabilidad **“Buena”**, cercana a nivel **Aprobado/Adopción natural**.

---

## 5. Principales hallazgos

### Aspectos positivos
- La navegación general fue percibida como **clara y lógica**.
- El **registro de visita domiciliaria** fue considerado **rápido y entendible**.
- El diseño de tipografías y botones fue reconocido como **legible y accesible** para adultos mayores.

### Problemas identificados
| ID | Severidad | Descripción | Evidencia | Acción propuesta |
|----|----------|-------------|----------|-----------------|
| US-01 | Alta | Los **filtros por diagnóstico / estado no devuelven resultados consistentes** en todos los casos. | Pruebas T5 Coordinadores | Ajustar query + recálculo de estados |
| US-02 | Media | En ciertos pacientes, la **vista de detalle tarda en cargar** parcialmente. | Grabación en T2 Médicos | Optimizar carga diferida / skeleton |
| US-03 | Media | Algunos términos generan **ambigüedad** para auxiliares (ej. “Seguimiento activo”). | Observaciones moderador | Ajuste lingüístico y tooltips |

---

## 6. Recomendaciones de mejora

- Mantener filtros visibles y persistentes entre pantallas.
- Simplificar nombres de campos y agregar **tooltips** descriptivos.
- Añadir feedback inmediato (**toast**) después de registrar acciones.

Estas mejoras pueden aplicarse dentro del mismo Sprint antes de despliegue.

---

## 7. Conclusión de usabilidad

La prueba confirma que el sistema **es comprensible y usable por el personal clínico**, logrando completar las tareas con **>90% de éxito** y un **SUS de 78**, lo cual indica que **InfoSalud está listo para despliegue**, sujeto a correcciones puntuales de filtros y claridad de etiquetas.

**Estado de decisión:** ✅ **GO con ajustes menores**
