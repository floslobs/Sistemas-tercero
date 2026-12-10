# 🏫 Sis80 | Sistema de gestión escolar

[← Volver al índice](../README.md)

<div align="center">

![PHP](https://img.shields.io/badge/PHP-MVC%20Propio-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-25%20Tablas-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![jQuery](https://img.shields.io/badge/jQuery-AJAX-0769AD?style=for-the-badge&logo=jquery&logoColor=white)
![Apache](https://img.shields.io/badge/Apache-mod__rewrite-D22128?style=for-the-badge&logo=apache&logoColor=white)

</div>

> **Proyecto en equipo, código privado.** Esta carpeta es solo una vitrina: describe el proyecto y mis aportes. El código vive en un repositorio privado de la organización por tratarse de un proyecto institucional.

## 👩‍💻 Sobre el proyecto

Sis80 es un sistema web de **autogestión para un instituto de formación técnica**. Reemplaza trámites que se hacían en papel o por mensajes: los alumnos se inscriben a cursadas y a exámenes, los profesores cargan notas y los administradores gestionan materias, mesas de examen, avisos y certificados.

Está hecho sobre un **framework MVC propio** en PHP, sin framework externo. Esa decisión nos obligó a entender cada pieza: cómo se resuelve una ruta, cómo se protege un formulario y cómo se conecta una vista con la base de datos.

---

## 📸 Capturas

| Panel de administración | Turnos de examen | Acta Volante |
|---|---|---|
| ![Panel admin](capturas/admin-dashboard.png) | ![Turnos](capturas/admin-turnos.png) | ![Acta volante](capturas/admin-acta-volante.png) |

| Avisos (admin) | Panel del alumno | Versión móvil |
|---|---|---|
| ![Avisos](capturas/admin-avisos.png) | ![Alumno](capturas/alumno-dashboard.png) | ![Móvil](capturas/mobile-menu.png) |

---

## 👥 Roles y funcionalidades

| Rol | Qué puede hacer |
|---|---|
| **Alumno** | Ver su plan de estudios y el estado de sus materias, inscribirse a cursadas y a mesas de examen con validación de correlatividades, consultar notas y avisos. Ve un indicador cuando hay avisos nuevos |
| **Profesor** | Ver sus cursadas, configurar las evaluaciones (los porcentajes deben sumar 100%) y cargar notas por alumno |
| **Admin** | Gestionar alumnos, materias y correlatividades, turnos y mesas de examen, actas volantes, avisos y certificados |

---

## 🧱 Arquitectura

```
Navegador → Apache (.htaccess) → public/index.php → Router → Controller → Model → MySQL
                                                                 ↓
                                                    Vista dentro del layout (Bootstrap)
```

| Pieza | Responsabilidad |
|---|---|
| **Router** | Mapea verbo y URL a un controlador y un método. Gana la primera ruta que coincide, por eso las rutas fijas (`/admin/mesas/nueva`) van antes que las dinámicas (`/admin/mesas/:id`) |
| **Controller base** | Control de rol, lectura de entradas, vistas, redirecciones, respuestas JSON y mensajes flash |
| **Model base** | Operaciones comunes sobre PDO: buscar, insertar, actualizar y baja lógica, siempre con consultas preparadas |
| **Session** | Usuario logueado, token CSRF y mensajes flash |
| **Layout** | Menú lateral por rol, barra superior y pie compartidos por todas las vistas |

---

## 🔐 Seguridad

- Control de acceso por rol en cada controlador.
- Token CSRF en todos los formularios que modifican datos.
- Consultas preparadas contra SQL injection y escape de salida contra XSS.
- Contraseñas con bcrypt y cambio de clave obligatorio en el primer ingreso.
- Baja lógica con `deleted_at`, para conservar el historial.

---

## 🗄️ Base de datos

25 tablas en MySQL (InnoDB) con claves foráneas:

- **Personas y accesos:** personas, usuarios, alumnos, profesores.
- **Estructura académica:** carreras, materias, plan de estudios, correlatividades.
- **Cursado:** períodos, inscripciones, cursadas, evaluaciones y notas.
- **Exámenes:** turnos, mesas, inscripciones y tribunales.
- **Comunicación y trámites:** avisos y solicitudes de certificados.
- **Encuestas:** preguntas, opciones, encuestas y respuestas.

### Carga masiva de datos

Dos scripts permiten poblar una base vacía sin carga manual:

| Script | Qué hace |
|---|---|
| Plan de estudios | Carga carreras, materias, plan y correlatividades desde un CSV, dentro de una transacción y de forma idempotente (correrlo dos veces no duplica registros) |
| Alumnos | Crea persona, alumno y usuario desde un CSV, con el DNI como usuario y clave inicial |

Se ejecutan con `composer run cargar-datos` y `composer run generar-usuarios`.

---

## 🛠️ Tecnologías

<div align="center">

![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![jQuery](https://img.shields.io/badge/jQuery-0769AD?style=for-the-badge&logo=jquery&logoColor=white)
![Composer](https://img.shields.io/badge/Composer-885630?style=for-the-badge&logo=composer&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

</div>

- **Backend:** PHP con MVC propio, PDO, Composer (autoload PSR-4)
- **Base de datos:** MySQL (InnoDB)
- **Frontend:** Bootstrap 5.3, Bootstrap Icons, jQuery (AJAX)
- **Servidor:** Apache con `mod_rewrite` (WampServer en desarrollo)
- **Calidad y documentación:** PHPUnit, PHP_CodeSniffer (PSR-12), Swagger
- **Equipo:** Git y GitHub, una rama por issue, Pull Requests con revisión, Conventional Commits, tablero Scrum

---

## ✋ Mis aportes

### Funcionalidades

| Aporte | Detalle |
|---|---|
| **ABM de turnos de examen** | Alta, edición y baja lógica. Valida que la fecha de inicio no sea posterior a la de fin y bloquea la baja si el turno tiene mesas activas |
| **Acta Volante (admin)** | Vista con selector de carrera y listado de mesas vigentes, accesible desde el menú del administrador |
| **Avisos** | Vistas de administración (listado y formulario) e indicador de avisos nuevos en el panel del alumno, que desaparece al visitar la pantalla de avisos |
| **Listado de materias** | Pantalla del panel de administración |

### Problemas que resolví

| Problema | Causa | Solución |
|---|---|---|
| El sistema no se veía desde el celular | La URL base estaba fija en `localhost` | `APP_URL` se calcula a partir del host de cada petición |
| Error al crear avisos | Se enviaba `usuario_id` vacío a una columna obligatoria | Se toma el id del usuario de la sesión |
| El alumno veía siempre los mismos avisos | La vista tenía contenido escrito a mano | La vista recorre los avisos reales de la base |
| Error por argumento de más al dar de alta alumnos | Quedó un parámetro de una versión anterior del esquema | Se alineó la llamada con la firma del modelo |
| Una ruta nueva devolvía 404 | Estaba registrada después de la ruta dinámica `:id` o de la línea que despacha | Se reordenaron las rutas |
| Errores de sintaxis en modelos | Cambios sin probar | Se corrigieron y se verificó cada consulta |

### Organización y documentación

- Redacción de issues con causa identificada, archivos afectados y criterios de aceptación.
- Documentación de los scripts de carga masiva.
- Informes de avance para el equipo y la cátedra.

---

## 🧭 Decisiones de diseño que me dejaron aprendizaje

- **Router de primera coincidencia:** simple de implementar, pero obliga a ordenar las rutas con cuidado. Me costó un 404 entenderlo y ahora lo reviso siempre.
- **Baja lógica en lugar de borrado:** conserva el historial y evita romper relaciones, a cambio de filtrar `deleted_at IS NULL` en cada consulta.
- **Datos de prueba reproducibles:** los scripts de carga masiva hicieron que cualquiera del equipo pudiera armar una base de prueba en minutos.

---

## 🔮 Estado y próximos pasos

- Endpoint de materias por carrera para la inscripción a cursadas.
- Generación del PDF del acta volante.
- Despliegue en servidor con dominio y certificado SSL.

---

## 💡 Reflexión

Sis80 fue mi primer proyecto grande en equipo. Aprendí que un sistema se sostiene por sus convenciones tanto como por su código: una rama por issue, commits claros y documentación al día evitan más problemas que cualquier truco técnico.

<div align="center">

### 🚀 De pantallas sueltas a un sistema completo.

</div>
