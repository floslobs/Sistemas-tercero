# 🩺 VitalSense | Monitoreo de signos vitales (Seminario de Actualización)

[← Volver al índice](../README.md)

<div align="center">

![ESP32](https://img.shields.io/badge/ESP32-Firmware%20C%2B%2B-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-Tiempo%20Real-660066?style=for-the-badge&logo=mqtt&logoColor=white)
![Python](https://img.shields.io/badge/Python-Flask-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Base%20de%20Datos-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

</div>

> **Proyecto en equipo, código privado.** Esta carpeta es solo una vitrina: describe el proyecto y mis aportes.

## 👩‍💻 Sobre el proyecto

VitalSense es un **sistema autónomo de monitoreo de signos vitales** para uso **voluntario y anónimo** en entornos educativos. Nació en el seminario de actualización como una iniciativa **interdisciplinaria** entre la carrera de Analista en Sistemas y la de Enfermería.

Integra tres mundos en un solo producto: **hardware embebido** (un ESP32 con un oxímetro), una **API REST** en Python y un **panel web** accesible desde cualquier dispositivo con navegador.

### El problema

El instituto no tiene una forma sistemática de registrar indicadores de salud de su comunidad estudiantil. Sin datos, no se pueden detectar tendencias como picos de estrés o brotes de enfermedades respiratorias.

### La solución

Un **tótem físico** con un ESP32 y sensores, conectado a una PC que funciona como servidor local. Cualquier estudiante puede acercarse, completar un formulario mínimo y medirse la saturación de oxígeno (SpO₂) y la frecuencia cardíaca, **sin login ni instalar ninguna aplicación**.

Todo funciona en la red local del instituto, sin conexión a internet.

---

## 📸 Capturas

| Formulario del voluntario | Medición en tiempo real | Resultados de la sesión |
|---|---|---|
| ![Formulario](capturas/formulario.png) | ![Medición](capturas/medicion.png) | ![Resultados](capturas/resultados.png) |

| Panel de estadísticas | El tótem (hardware) | Esquema del sistema |
|---|---|---|
| ![Panel](capturas/panel.png) | ![Totem](capturas/totem.png) | ![Esquema](capturas/esquema.png) |

---

## ⚙️ Cómo funciona

```
Voluntario (celular o PC) ──► Formulario web (edad y sexo obligatorios, el resto opcional)
                                      │
                                      ▼
                              ESP32 + sensor MAX30102
                                      │  MQTT
                                      ▼
                    Servidor local (Flask + SQLite + Mosquitto)
                                      │
                      ┌───────────────┴───────────────┐
                      ▼                               ▼
          Resultados en tiempo real            Panel de estadísticas
          (WebSocket al navegador)             (por sexo y rango etario)
```

1. El voluntario completa el formulario y se crea una **sesión** de medición.
2. El servidor publica el identificador de sesión al ESP32 por MQTT.
3. El ESP32 mide SpO₂ y frecuencia cardíaca, **valida cada lectura** y la publica.
4. El servidor guarda las lecturas válidas y el navegador las muestra en vivo por WebSocket, sin recargar la página.
5. Al terminar, el voluntario ve un resumen con promedios y valores extremos.

---

## 🔌 Hardware

| Componente | Función | Estado |
|---|---|---|
| ESP32 NodeMCU | Microcontrolador principal | ✅ Implementado |
| MAX30102 | SpO₂ y frecuencia cardíaca (I2C) | ✅ Implementado |
| PC con Linux Mint | Servidor local | ✅ Operativo |
| MLX90614 | Temperatura corporal sin contacto | 🔄 Pendiente |
| DHT22 / SHT31 | Temperatura y humedad ambiente | 🔄 Pendiente |
| Tensiómetro BLE | Presión arterial | 🔮 Futuro |

---

## 🔐 Privacidad y decisiones éticas

- El uso es **voluntario y anónimo**: el nombre es opcional y solo la edad y el sexo son obligatorios.
- Los campos que el voluntario no completa se guardan como `NULL`.
- El sistema **no realiza diagnósticos** ni comparte datos individuales fuera del entorno institucional.
- Los dispositivos se autentican con una **clave de API** y el servidor valida los rangos de cada dato recibido.
- Todo corre en la red local, por lo que ningún dato sale del instituto.

---

## 🗄️ Base de datos

Cuatro tablas en SQLite:

| Tabla | Contenido |
|---|---|
| `volunteers` | Datos del voluntario. El IMC se calcula automáticamente si hay peso y altura |
| `sessions` | Una sesión de medición por voluntario |
| `readings` | Lecturas del sensor, con un indicador de validez y la versión del firmware |
| `devices` | Dispositivos ESP32 autorizados, con su clave de API |

```
volunteers ──< sessions ──< readings
devices ────────────────< readings
devices ────────────────< sessions
```

---

## 🌐 API REST

| Método | Endpoint | Función |
|---|---|---|
| POST | `/api/volunteers` | Registrar un voluntario con validación de rangos |
| POST | `/api/sessions` | Abrir una sesión de medición |
| GET | `/api/estado_sesion` | Consultar el estado de la sesión |
| POST | `/api/sessions/<id>/close` | Cerrar una sesión |
| GET | `/api/sessions/<id>/readings` | Obtener las lecturas de una sesión |
| POST | `/api/readings` | Registrar una lectura |
| GET | `/api/stats/overview` | Totales, promedios y distribución por sexo y rango etario |

Además, un **watchdog** en segundo plano cierra automáticamente las sesiones abiertas que no reciben lecturas durante 10 minutos.

---

## 🛠️ Tecnologías

<div align="center">

![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=for-the-badge&logo=mqtt&logoColor=white)
![Linux](https://img.shields.io/badge/Linux%20Mint-87CF3E?style=for-the-badge&logo=linuxmint&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

</div>

| Capa | Tecnología |
|---|---|
| Firmware | C++ en Arduino IDE, librerías MAX30105, PubSubClient y ArduinoJson |
| Comunicación | MQTT con Mosquitto (puerto 1883) y WebSocket para el navegador (puerto 9001) |
| API | Python 3.11+, Flask 3, Flask-SQLAlchemy, Flask-CORS, paho-mqtt |
| Base de datos | SQLite |
| Frontend | HTML, CSS y JavaScript sin dependencias de compilación; la librería MQTT se sirve de forma local porque la red no tiene internet |
| Despliegue | Instructivos para Windows, Linux, Linux Mint y Raspberry Pi 3B+, con arranque automático de servicios |

---

## 📂 Estructura del proyecto

```text
vitalsense/
├── firmware/      # Código del ESP32 (MQTT y algoritmo de SpO₂)
├── backend/       # API Flask y cliente MQTT
├── frontend/      # Formulario del voluntario y pantalla de resultados
├── docs/          # Instructivos de instalación, API y hardware
├── legado/        # Pruebas y versiones anteriores del hardware
└── config.ini     # Configuración central
```

---

## ✋ Mis aportes

<!-- Completá esta sección con lo que hiciste vos en VitalSense. El README del repositorio no tiene la lista de integrantes completa. -->

| Aporte | Detalle |
|---|---|
| [Completar] | [Completar] |
| [Completar] | [Completar] |
| [Completar] | [Completar] |

---

## 🧭 Qué aprendí con este proyecto

- **Integrar hardware y software:** un dato recorre un sensor, un microcontrolador, un broker, una API, una base de datos y un navegador, y un fallo puede estar en cualquiera de esos pasos.
- **Validar en origen y en destino:** el firmware descarta lecturas fuera de rango y el servidor vuelve a validarlas.
- **Diseñar con la privacidad en mente:** pedir pocos datos y hacerlos opcionales mejora la participación y reduce el riesgo.
- **Trabajar con otra disciplina:** definir con Enfermería qué indicadores importan obliga a traducir una necesidad real en requisitos técnicos.
- **Documentar el despliegue:** un sistema que corre en una PC del instituto necesita instructivos para que otra persona pueda instalarlo.

---

## 🔮 Estado y próximos pasos

- Incorporar el sensor de temperatura corporal y los sensores de temperatura y humedad ambiente.
- Exportación de datos en CSV o XML para análisis externo.
- Código QR de acceso al formulario, cuando esté definida la IP fija.
- Completar la documentación de la API y los diagramas de hardware.

---

## 💡 Reflexión

VitalSense fue el proyecto que más me sacó de la zona de comodidad: tuve que pensar en sensores, redes, bases de datos e interfaces a la vez, y en personas que no son del área de sistemas.

<div align="center">

### 🚀 Del sensor al dato, y del dato a la decisión.

</div>
