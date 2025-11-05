# Despliegue de la Aplicación

**URL pública:** [http://34.10.6.123](http://34.10.6.123)

---

### Despliegue

La aplicación **InfoSalud** está desplegada correctamente en una **nube pública (Google Cloud Platform)** utilizando contenedores **Docker**.  
El proceso de despliegue es **automático**, implementado mediante un flujo integrado entre:

- **GitHub Actions**, que ejecuta el *pipeline* de construcción e integración continua (CI/CD).  
- **DockerHub**, que almacena la imagen más reciente del contenedor.  
- **Watchtower**, encargado de monitorear y actualizar automáticamente el contenedor en ejecución en la instancia de Google Cloud cuando se publica una nueva versión en DockerHub.  

Este enfoque permite un proceso **mantenible, escalable y resiliente**, ya que las actualizaciones se aplican sin intervención manual, garantizando la disponibilidad continua del servicio.

---

### Accesibilidad

La aplicación es **accesible públicamente desde Internet** mediante la dirección [http://34.10.6.123](http://34.10.6.123).  
El contenedor expone el puerto correspondiente a través del servicio de red de **Google Cloud**, permitiendo el acceso al frontend y backend desde cualquier ubicación.

---

### Documentación

El proceso de despliegue se encuentra documentado en la **Wiki** y en el archivo **`README.md`** del repositorio, incluyendo:

- Instrucciones para la construcción local del contenedor (`docker build` y `docker run`).  
- Configuración del despliegue automatizado mediante **GitHub Actions** y **Watchtower**.   
- Procedimiento de actualización automática a través de **DockerHub**.  

La documentación es clara, reproducible y garantiza que el entorno de despliegue pueda replicarse fácilmente.
