# 🐾 PetBook | Red social para mascotas

[← Volver al índice](../README.md)

<div align="center">

![PHP](https://img.shields.io/badge/PHP-8.1%2B-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-fetch%20y%20Geolocalización-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Composer](https://img.shields.io/badge/Composer-PSR--4-885630?style=for-the-badge&logo=composer&logoColor=white)

</div>

> **Proyecto en equipo, código privado.** Esta carpeta es solo una vitrina: describe el proyecto y mis aportes. El proyecto quedó con parte de las funciones sin terminar, y esa situación está explicada más abajo.

## 👩‍💻 Sobre el proyecto

PetBook es una red social para **reportar mascotas perdidas, encontradas y en adopción**. Cada reporte genera una publicación en un feed, con ubicación y estado, para que la comunidad ayude a reencontrar a los animales con sus dueños.

Lo desarrollamos reutilizando la arquitectura MVC de Sis80. Eso nos permitió arrancar rápido y concentrarnos en conceptos nuevos: **transacciones**, **geolocalización**, **catálogos dinámicos** y un modelo de datos más amplio.

---

## 📸 Capturas

| Inicio de sesión | Feed | Mis mascotas |
|---|---|---|
| ![Login](capturas/login.png) | ![Feed](capturas/feed.png) | ![Mascotas](capturas/mascotas.png) |

| Reportar una mascota | Detalle de un reporte | Registro |
|---|---|---|
| ![Crear reporte](capturas/evento-crear.png) | ![Detalle](capturas/evento-detalle.png) | ![Registro](capturas/registro.png) |

---

## ✅ Qué hace

### Implementado

- Registro, inicio y cierre de sesión, con contraseñas hasheadas.
- Alta, edición y listado de **mascotas**, con selección de especie y raza.
- **Reportes** de mascota perdida, encontrada o en adopción, con ubicación manual o por geolocalización del navegador.
- Cambio de estado de un reporte (resuelto o cancelado), con **historial** de cada cambio.
- Baja lógica de reportes, que elimina también su publicación.
- **Feed** de publicaciones y listado de las publicaciones propias.
- Páginas de error (403, 404 y 500) y validación del tipo de reporte contra el catálogo.

### Definido pero sin terminar

- Recuperación de contraseña por email.
- Comentarios y reacciones en las publicaciones.
- Reporte de contenido y panel de moderación.
- Perfil de usuario y administración de roles.

Las rutas y las tablas de estas funciones ya están definidas, pero faltan los controladores y las vistas.

---

## 🧱 Arquitectura

```
Navegador → Apache → public/index.php → Router → Controller → Model → MySQL
                                                      ↓
                                                    Vista
```

Hereda el MVC de Sis80 y suma tres decisiones propias de este proyecto:

| Decisión | Por qué |
|---|---|
| **Transacciones** con `Database::transactional()` | Crear un reporte escribe en cinco tablas y no puede quedar a medias: un reporte sin publicación está prohibido por la regla de negocio. Si algo falla, se hace rollback |
| **Catálogos en la base de datos** | Los tipos de evento, los estados y las especies viven en tablas y se validan contra ellas, no contra texto libre de la URL. Una URL inválida responde 404 y no un error de SQL |
| **Registro de decisiones** | Las decisiones transversales están documentadas con su motivo y las alternativas descartadas |

---

## 🔐 Seguridad

- Acceso restringido a usuarios autenticados.
- Token CSRF en los formularios que modifican datos.
- Solo el dueño de un reporte puede cambiar su estado o eliminarlo.
- Consultas preparadas con PDO y escape de salida.
- Baja lógica en lugar de borrado físico.

---

## 🗄️ Base de datos

25 tablas en MySQL 8 (InnoDB), organizadas en:

- **Personas y accesos:** personas, usuarios, roles y tokens de recuperación.
- **Mascotas:** especies, razas, mascotas y sus responsables.
- **Reportes:** tipos y estados de evento, eventos con su historial de estados, ubicaciones y posibles coincidencias.
- **Comunidad:** publicaciones, comentarios, reacciones y reportes de contenido.
- **Imágenes:** imágenes de mascotas y de publicaciones.

---

## 🎨 Detalles de interfaz

- Selector de razas que se actualiza según la especie elegida, con AJAX (`fetch`).
- Captura de ubicación con la API de geolocalización del navegador.
- Un gato animado en la pantalla de inicio de sesión: sus ojos siguen el cursor.

---

## 🛠️ Tecnologías

<div align="center">

![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Composer](https://img.shields.io/badge/Composer-885630?style=for-the-badge&logo=composer&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

</div>

- **Backend:** PHP 8.1+, MVC propio, PDO, Composer (autoload PSR-4)
- **Configuración:** variables de entorno con `vlucas/phpdotenv`
- **Base de datos:** MySQL 8 (InnoDB)
- **Frontend:** Bootstrap 5.3, Bootstrap Icons y JavaScript con `fetch`
- **Servidor:** Apache (WampServer en desarrollo)
- **Calidad:** PHPUnit y PHP_CodeSniffer (PSR-12)
- **Equipo:** Git y GitHub, Pull Requests, Conventional Commits, historias de usuario y guías técnicas

---

## ✋ Mis aportes

<!-- Completá esta sección con lo que hiciste vos en PetBook. -->

| Aporte | Detalle |
|---|---|
| [Completar] | [Completar] |
| [Completar] | [Completar] |
| [Completar] | [Completar] |

---

## 🧭 Qué aprendí con este proyecto

- Reutilizar una arquitectura en un proyecto nuevo muestra rápido qué decisiones eran generales y cuáles estaban atadas al primer proyecto.
- Las **transacciones** no son un detalle: sin ellas, un error a mitad de camino deja datos inconsistentes.
- **Planificar el alcance** es parte del trabajo. Definimos más funciones de las que pudimos terminar, y eso me enseñó a priorizar un núcleo que funcione antes de sumar módulos.

---

## 🔮 Estado y próximos pasos

El proyecto quedó con la base funcionando y varias funciones sin terminar. Los próximos pasos serían:

1. Recuperación de contraseña por email.
2. Comentarios y reacciones en el feed.
3. Reportes de contenido y panel de moderación.
4. Perfil de usuario.

---

## 💡 Reflexión

PetBook me mostró la diferencia entre empezar un proyecto y cerrarlo. Dejarlo inconcluso también fue un aprendizaje: hoy sé que conviene entregar un núcleo chico y completo antes que muchas funciones a medias.

<div align="center">

### 🚀 Un buen núcleo vale más que muchas ideas a medias.

</div>
