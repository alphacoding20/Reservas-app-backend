# CanchaYa — Backend de Reservas de Espacios Deportivos

Sistema distribuido para la gestión y reserva de escenarios deportivos en el municipio de Fusagasugá, construido bajo una arquitectura de microservicios y principios de **Clean Architecture**.

> **Demo desplegada:** [https://mi-canchaya.onrender.com/app](https://mi-canchaya.onrender.com/app)  
> *Nota: El backend está alojado en infraestructura gratuita de Render, por lo que la primera petición tras un periodo de inactividad puede tardar ~40 segundos mientras despiertan los contenedores (cold start).*

---

## Arquitectura y Microservicios

El repositorio está organizado como un monorepo con cuatro servicios independientes que se comunican vía **HTTP/REST**:

| Servicio | Carpeta | Responsabilidad principal |
| :--- | :--- | :--- |
| **Autenticación** | `auth-service/` | Registro, inicio de sesión, gestión de roles y seguridad de usuarios. |
| **Espacios Deportivos** | `canchas-service/` | Administración de canchas, horarios, disponibilidad y características de cada escenario. |
| **Reservas** | `reservas-service/` | Lógica central de agendamiento, validación de cruces de horario, estados de reserva y reglas de negocio. |
| **Notificaciones** | `notificaciones-service/` | Envío de alertas automáticas vía Telegram e integración con pronóstico climático y días festivos. |

### Integraciones externas
* **Telegram Bot API:** Notificaciones instantáneas de confirmación y alertas al usuario.
* **Open-Meteo API:** Consulta de pronóstico meteorológico y alertas de lluvia para los horarios reservados.
* **Nager.Date API:** Validación automática de días festivos en Colombia.

---

## Stack Tecnológico

* **Lenguaje y Framework:** Java 17+, Spring Boot
* **Arquitectura:** Microservicios, Clean Architecture, REST APIs
* **Base de datos:** PostgreSQL
* **Calidad y Pruebas:** JUnit 5, Mockito, JaCoCo (cobertura), Postman, pruebas de carga y estrés
* **Infraestructura y Despliegue:** Docker, Render, Git/GitHub

---

## Mi Rol y Aportes Principales

* **Desarrollo del microservicio de reservas (`reservas-service`):** Implementación completa siguiendo Clean Architecture para desacoplar las reglas de dominio de los frameworks y la persistencia[cite: 14].
* **Diseño de datos:** Colaboración en el modelado relacional y validación de disponibilidad entre servicios.
* **Pruebas y calidad de código:** Desarrollo de pruebas unitarias con JUnit 5 y Mockito, verificación de cobertura con JaCoCo, pruebas funcionales en Postman y pruebas de carga y estrés.
* **Despliegue:** Contenerización con Docker y configuración de despliegue continuo en Render.

---

## Ejecución Local

Cada microservicio cuenta con su propio `Dockerfile` y configuración independiente de Spring Boot. Para levantar cualquiera de los servicios localmente:

1. Clona el repositorio:
   ```bash
   git clone [https://github.com/alphacoding20/Reservas-app-backend.git](https://github.com/alphacoding20/Reservas-app-backend.git)
   cd Reservas-app-backend
