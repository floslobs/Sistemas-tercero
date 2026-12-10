# 🎓 Tercer Año | Analista en Sistemas | Desarrollo web, IoT y trabajo en equipo

<div align="center">

![PHP](https://img.shields.io/badge/PHP-Desarrollo%20Web-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Bases%20de%20Datos-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Python](https://img.shields.io/badge/Python-Flask%20y%20APIs-3776AB?style=for-the-badge&logo=python&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-IoT%20y%20MQTT-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-Trabajo%20en%20Equipo-181717?style=for-the-badge&logo=github&logoColor=white)

</div>

## 👩‍💻 Sobre esta experiencia

Este repositorio reúne los proyectos que desarrollé durante el **tercer y último año de la carrera de Analista en Sistemas**.

Si en segundo año el foco estuvo en aplicaciones de escritorio con C# y SQL Server, en este año di un paso más: pasé a **construir sistemas completos con un equipo**, con las reglas de un trabajo real. Eso incluye una arquitectura definida, un repositorio compartido, issues, Pull Requests revisados por otra persona y documentación.

Trabajé en tres proyectos:

- **Sis80:** un sistema de gestión escolar con tres roles, hecho sobre un framework MVC propio en PHP.
- **PetBook:** una red social para mascotas perdidas, encontradas y en adopción, que reutiliza la arquitectura de Sis80.
- **VitalSense:** un sistema de monitoreo de signos vitales que integra un ESP32, MQTT y una API en Python, desarrollado junto con la carrera de Enfermería.

> Los tres proyectos se hicieron en equipo y su código es privado. Cada carpeta contiene la descripción, las decisiones técnicas y las capturas, no el código fuente.

---

## 🚀 Mi recorrido de aprendizaje

### 01. Arquitectura MVC desde adentro

En lugar de usar un framework como caja negra, trabajé sobre un **MVC propio** con su router, su controlador base, su modelo y su manejo de sesión.

- Ruteo por verbo y URL, y el orden de las rutas como fuente de errores.
- Controladores con control de acceso por rol.
- Modelos con consultas preparadas sobre PDO.
- Vistas dentro de un layout compartido.
- Autoload con Composer (PSR-4).

### 02. Bases de datos relacionales con MySQL

Pasé de SQL Server a MySQL y modelé esquemas más grandes: dos de los proyectos tienen **25 tablas** con claves foráneas.

- Diseño y normalización de esquemas.
- Baja lógica con `deleted_at` para conservar el historial.
- Transacciones para operaciones que tocan varias tablas.
- Scripts de carga masiva idempotentes desde CSV.

### 03. Seguridad web

- Roles y permisos por controlador.
- Token **CSRF** en formularios.
- Consultas preparadas contra **SQL injection**.
- Escape de salida contra **XSS**.
- Contraseñas con bcrypt y cambio obligatorio en el primer ingreso.
- Manejo de secretos con variables de entorno.

### 04. Frontend y experiencia de uso

- Interfaces con **Bootstrap 5** y diseño responsive, con menú lateral adaptado al celular.
- **AJAX** con `fetch` y jQuery (selects dependientes, guardado sin recargar).
- Geolocalización del navegador.
- Visualización de datos en tiempo real por WebSocket.

### 05. APIs REST con Python y Flask

- Diseño de endpoints, validaciones del lado del servidor y autenticación por clave de API.
- Persistencia con Flask-SQLAlchemy.
- Procesos en segundo plano, por ejemplo un *watchdog* que cierra sesiones abandonadas.

### 06. IoT y sistemas embebidos

- Programación de un **ESP32** en C++ con sensor de oxímetro MAX30102.
- Comunicación en tiempo real con **MQTT** y un broker Mosquitto.
- Filtrado y validación de lecturas antes de enviarlas.
- Despliegue de un servidor local en Linux, Windows y Raspberry Pi.

### 07. Trabajo colaborativo con Git y Scrum

- Una rama por issue y **Pull Requests con revisión**.
- **Conventional Commits** y commits atómicos.
- Tablero Scrum en GitHub Projects.
- Resolución de conflictos y de errores de integración entre compañeros.

### 08. Análisis y documentación

- Redacción de **historias de usuario** y de **issues** con causa, archivos afectados y criterios de aceptación.
- Guías técnicas, instructivos de instalación y registro de decisiones de diseño.
- Informes de avance.

---

## 💻 Proyectos destacados

| Proyecto | Descripción | Conceptos aplicados | Documentación |
|---|---|---|---|
| **Sis80** | Gestión escolar con roles de alumno, profesor y administrador: cursadas, exámenes, notas y avisos | PHP, MVC propio, MySQL, Bootstrap, jQuery, seguridad web | [Ver](sis80/) |
| **PetBook** | Red social de mascotas perdidas, encontradas y en adopción, con ubicación y feed | PHP 8, MVC, transacciones, geolocalización, AJAX | [Ver](petbook/) |
| **VitalSense** | Tótem de monitoreo de signos vitales, voluntario y anónimo, con panel de estadísticas | ESP32, MQTT, Python, Flask, SQLite, JavaScript | [Ver](vitalsense/) |

---

## 🛠️ Tecnologías y herramientas

<div align="center">

![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![jQuery](https://img.shields.io/badge/jQuery-0769AD?style=for-the-badge&logo=jquery&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=for-the-badge&logo=mqtt&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![Apache](https://img.shields.io/badge/Apache-D22128?style=for-the-badge&logo=apache&logoColor=white)
![Composer](https://img.shields.io/badge/Composer-885630?style=for-the-badge&logo=composer&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

</div>

| Área | Herramientas |
|---|---|
| Backend web | PHP 8, MVC propio, PDO, Composer |
| Backend de datos y APIs | Python, Flask, Flask-SQLAlchemy, Flask-CORS |
| Bases de datos | MySQL (InnoDB), SQLite |
| Frontend | HTML, CSS, JavaScript, Bootstrap 5, Bootstrap Icons, jQuery |
| IoT | ESP32, sensor MAX30102, C++ (Arduino IDE), MQTT, Mosquitto, paho-mqtt |
| Servidores | Apache con `mod_rewrite`, WampServer, Linux Mint, Raspberry Pi |
| Calidad | PHPUnit, PHP_CodeSniffer (PSR-12), Swagger |
| Equipo | Git, GitHub, Pull Requests, Conventional Commits, GitHub Projects |

---

## 📂 Estructura del repositorio

```text
Sistemas-Tercero/
│
├── README.md          # Este documento
│
├── sis80/             # Sistema de gestión escolar
│   ├── README.md
│   └── capturas/
│
├── petbook/           # Red social de mascotas
│   ├── README.md
│   └── capturas/
│
└── vitalsense/        # Monitoreo de signos vitales
    ├── README.md
    └── capturas/
```

---

## 🤝 Cómo trabajamos en equipo

- **Issues:** cada tarea se describe con el problema, la causa, los archivos afectados y los criterios de aceptación.
- **Ramas:** una rama por issue, con un Pull Request hacia `dev`.
- **Revisión:** ningún Pull Request se une sin la aprobación de otra persona.
- **Commits:** Conventional Commits en español, con un cambio lógico por commit.
- **Seguimiento:** tablero Scrum con las tareas pendientes, en curso y terminadas.

---

## 🧭 Lo que aprendí

- Que **la arquitectura importa más que el código suelto**: cuando un proyecto crece, las decisiones de diseño se sostienen o se vuelven un problema.
- Que **la mayoría de los errores tienen una causa concreta y rastreable**: una ruta en el orden equivocado, un parámetro de más, un dato escrito a mano. Aprendí a leer el error, aislar la causa y corregirla.
- Que **un proyecto terminado también se documenta**: sin issues claras ni guías, el equipo pierde tiempo.
- Que **un sistema real no vive solo en el código**: hay servidores, redes, hardware y personas que lo usan, y todo eso condiciona las decisiones.
- Que trabajar con otras carreras, como Enfermería, obliga a **traducir necesidades reales a requisitos técnicos**.

---

## 🔮 Próximos pasos

- Terminar las funciones pendientes de PetBook: recuperación de contraseña, comentarios, reacciones y moderación.
- Completar el hardware de VitalSense: temperatura corporal y ambiente, y el código QR de acceso.
- Desplegar Sis80 en un servidor con dominio y certificado SSL.

---

## 💡 Reflexión final

El tercer año cerró mi formación como Analista en Sistemas con lo que más se parece al trabajo real: equipos, plazos, errores de integración y proyectos que no siempre se terminan, pero de los que se aprende igual.

Pasé de escribir programas que funcionan a **diseñar, organizar y mantener sistemas** junto con otras personas.

<div align="center">

### 🚀 De las aplicaciones individuales a los sistemas en equipo.

**Analizar, diseñar, desarrollar y seguir creciendo.**

</div>

---

## 📫 Contacto

Florencia — [LinkedIn](https://www.linkedin.com/) · [GitHub](https://github.com/)
