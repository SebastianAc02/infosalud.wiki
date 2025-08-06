## Dimensiones del sistema & Requisitos No Funcionales

### 1 ▪︎ Demanda prevista

| Métrica                       | Valor                                  |
|-------------------------------|----------------------------------------|
| **Pacientes crónicos activos**| ≈ **7 000**                            |
| **Usuarios internos**         | Médicos/enfermería → 30 (≤ 10 concurrentes)<br>Staff adm./dirección → 20 (≤ 5 concurrentes) |

---

### 2 ▪︎ Volumen de tráfico

| Ítem (24 h)                          | Pico            | Promedio   | Nota de cálculo                           |
|--------------------------------------|-----------------|------------|-------------------------------------------|
| Recordatorios (WA/voz/e-mail)        | **10 000 / día** → **0,83 req/s** | 0,12 req/s | 3 × cita con riesgo                       |
| Llamadas simultáneas (voz Twilio)    | **≤ 40**        | —          | 800–1 200 citas perdidas/mes              |
| Peticiones API (dashboard)           | **≤ 5 RPS**     | 1 RPS      | 50 usuarios • refresh cada 10 s           |

---

### 3 ▪︎ Objetivos de rendimiento

| Métrica            | Objetivo                | Motivo                          |
|--------------------|-------------------------|---------------------------------|
| Latencia UI        | **< 200 ms** (p95)      | UX para adultos mayores         |
| Latencia API       | **< 100 ms** (p95)      | Interacciones en tiempo real    |
| Orquestar envío    | **< 60 s** (regla → envío) | Sensación “instantánea”        |

---

### 4 ▪︎ Calidad de servicio

| Atributo        | Objetivo |
|-----------------|----------|
| **Disponibilidad** | 99,9 % mensual |
| **Escalabilidad**  | Auto-scale (Functions + Service Bus) |
| **Seguridad**      | TLS 1.2+, AES-256, RBAC; Ley 1581/12 CO |
| **Privacidad**     | Datos residente en **Azure Colombia Central** |
| **Accesibilidad**  | WCAG 2.1 AA (contraste, teclado, screen-reader) |
| **Usabilidad**     | Crear regla ≤ 1 min (NLP + plantillas) |
| **Observabilidad** | Azure Monitor + App Insights (MTTD < 5 min) |
| **Mantenibilidad** | CI/CD con despliegue blue-green; MTTR < 1 h |

---

### 5 ▪︎ Escenarios de carga

| Escenario                               | API (RPS) | Twilio (req/s) | Conexiones DB |
|-----------------------------------------|-----------|----------------|---------------|
| **Uso normal** (lun-vie 08-18 h)        | 1-2       | 0,12           | 10            |
| **Pico recordatorios** (lun 07-10 h)    | **5**     | **0,83**       | 40            |
| **Cierre de mes** (reportes)            | 0,5       | —              | **60**        |

