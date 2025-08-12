# Parte 1 - Dimensiones del sistema & Requisitos No Funcionales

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

# Parte 2 - Modelado del Dominioo


### Poner esquema aqui 

# Parte 3 - Descripción de los componentes

## Componentes y subsistemas de la arquitectura


| # | Componente / subsistema | Función principal (qué hace) | Interfaces expuestas / consumidas | Tecnologías de implementación |
|---|-------------------------|------------------------------|-----------------------------------|--------------------------------|
| **1** | Frontend SPA | Interfaz web para médicos, coordinadores y dirección (gestión de reglas, visualización de KPIs, listado de pacientes/citas). | • API REST • OAuth 2 | React 18 + Next js + TailwindCSS → publicado en Azure Static Web Apps |
| **2** | API / BFF | Capa de orquestación y validación de negocio — recibe peticiones del Frontend, consulta/actualiza BD, delega a Scheduler | • HTTPS JSON (REST) hacia Frontend • REST interno hacia Rule Engine • JDBC hacia BD • Cola (Azure Service Bus) al Scheduler | FastAPI (Python 3.12) + Pydantic; contenedor Docker en Azure App Service |
| **3** | Rule Engine Language natural | Convierte las reglas en lenguaje natural a JSON estructurado y evalúa condiciones sobre datos de paciente/cita. | • REST interno desde API • a BD | Micro-función Python que llama OpenAI GPT-4 (JSON mode); librería LangChain |
| **4** | Scheduler / Jobs | Tareas programadas: selecciona recordatorios pendientes, manda mensajes a la cola y ejecuta renovaciones automáticas. | • Trigger de tiempo (cron) • Azure Service Bus (lectura/escritura) • a BD | Azure Functions (Python Timer Trigger & Service Bus Trigger) |
| **6** | Notification Service | Envía WhatsApp, llamadas de voz, e-mails y SMS según lo ordene el Scheduler; recopila estados de entrega. | • Webhook REST desde Functions • Callbacks HTTP para delivery-reports | Twilio Conversations & Voice, Twilio SendGrid, SMS fallback; wrappers en Node.js |
| **7** | Base de datos | Persistencia relacional: pacientes, citas, prescripciones, reglas, logs de notificación. | SQL | PostgreSQL Flexible Server (Azure) con tablas + columnas JSONB |
| **8** | Blob Storage | Almacén de archivos: CSV iniciales, respaldos de BD, exportaciones de reportes. | REST (Azure Blob API) | Azure Blob Storage |
| **9** | Auth & Identity | Registro, login, SSO, roles | OAuth 2 | Azure |
| **10** | Observabilidad | Recolección de métricas y alertas | Azure Monitor Ingestion | Azure Monitor + Application Insights |
| **11** | CI / CD Pipeline | Compila, prueba y despliega contenedores & Functions a QA/Prod; | GitHub Actions → Azure DevOps Repos/Artifacts | YAML Workflows, Docker Buildx, Terraform/Bicep IaC |


# Parte 4 - Diagrama de componentes del sistema


## Justificacion de la arquitectura :

| Lo que necesitamos | Lo que la arquitectura hace | Por qué |
|--------------------|-----------------------------|---------|
| Alta disponibilidad (99.9 %) | Todo es serverless (Azure Functions, Static Web Apps) + Twilio | Las plataformas sin servidor se replican automáticamente entre zonas; no hay VM que se caiga. |
| Picos de 10 000 notificaciones/día | Functions escalan horizontales según cola | Podemos escalar usuarios |
| Datos deben quedarse en Colombia | Postgres, Blob y Logs en región Azure Colombia Central | Cumple Ley 1581/12 . |
| Respuesta rápida (< 200 ms UI) | SPA + CDN (opcional ) + API y BD en la misma zona | Contenido sale desde el edge y permite menor tiempo de cargas |
| Reglas en lenguaje natural fáciles de mantener | Micro-servicio con GPT-4 “JSON mode” separado de la API | Cambiar la IA no rompe el backend; se puede evolucionar sin downtime. |
| Mínimo esfuerzo operativo | CI/CD github actions | Despliegues y rallbacks |
| Accesibilidad WCAG 2.1 AA | React + Tailwind + Next js | Personal de salud con discapacidades visuales puede usar la app sin barreras. |

