<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Sprint 1 Backlog — MatchPoint</h1>
<p><strong>Cliente:</strong> Nexo Digital Labs <strong>Equipo:</strong> Equipo 1</p>
<p><strong>Enlace al tablero del Sprint 1:</strong> <em>(pegar aquí el enlace del tablero de GitHub Projects / Trello)</em></p>
<p>Este sprint backlog contiene únicamente las historias <strong>estrictamente necesarias</strong> para que, al final del Sprint 1, exista un entregable funcional básico: poder <strong>registrar usuarios</strong>, <strong>crear torneos</strong> y <strong>asignar el saldo inicial</strong> de créditos. Las demás historias del <a href="https://github.com/derekjuxaq125-debug/matchpoint/wiki/Backlog">Backlog</a> del producto quedan para sprints posteriores.</p>
<h2>1. Convenciones</h2>
<ul>
<li><strong>Prioridad (MoSCoW):</strong> Must = indispensable, Should = importante, Could = deseable.</li>
<li><strong>Puntos:</strong> estimación relativa de esfuerzo con la escala de Fibonacci (1, 2, 3, 5, 8). Son valores iniciales que el equipo ajusta con la velocidad real del sprint.</li>
<li><strong>Estado:</strong> Pendiente, En progreso, En revisión o Terminada.</li>
<li><strong>Responsable:</strong> integrante del equipo a cargo de la historia, asignado según su rol en el <a href="https://github.com/derekjuxaq125-debug/matchpoint/wiki/Canvas-de-Equipo">Canvas de Equipo</a>.</li>
</ul>
<h2>2. Resumen del sprint</h2>

Sprint | Enfoque | Historias | Puntos
-- | -- | -- | --
Sprint 1 | Fundamentos mínimos: usuarios, torneos y saldo inicial | 3 (HU-01, HU-03 y HU-07) | 9


<h2>5. Fuera del Sprint 1</h2>
<p>Quedan en el backlog del producto, para sprints posteriores: inicio de sesión con rol (HU-02), eventos y opciones (HU-04), consulta de torneos y eventos (HU-05 y HU-06), consulta de saldo (HU-08), libro de movimientos (HU-09) y todas las historias de los Sprints 2 y 3.</p></body></html><!--EndFragment-->
</body>
</html># Sprint 1 Backlog — MatchPoint

**Cliente:** Nexo Digital Labs **Equipo:** Equipo 1

**Enlace al tablero del Sprint 1:** _(pegar aquí el enlace del tablero de GitHub Projects / Trello)_

Este sprint backlog contiene únicamente las historias **estrictamente necesarias** para que, al final del Sprint 1, exista un entregable funcional básico: poder **registrar usuarios**, **crear torneos** y **asignar el saldo inicial** de créditos. Las demás historias del [[Backlog](https://github.com/derekjuxaq125-debug/matchpoint/wiki/Backlog)](https://github.com/derekjuxaq125-debug/matchpoint/wiki/Backlog) del producto quedan para sprints posteriores.

## 1. Convenciones

- **Prioridad (MoSCoW):** Must = indispensable, Should = importante, Could = deseable.
- **Puntos:** estimación relativa de esfuerzo con la escala de Fibonacci (1, 2, 3, 5, 8). Son valores iniciales que el equipo ajusta con la velocidad real del sprint.
- **Estado:** Pendiente, En progreso, En revisión o Terminada.
- **Responsable:** integrante del equipo a cargo de la historia, asignado según su rol en el [[Canvas de Equipo](https://github.com/derekjuxaq125-debug/matchpoint/wiki/Canvas-de-Equipo)](https://github.com/derekjuxaq125-debug/matchpoint/wiki/Canvas-de-Equipo).

## 2. Resumen del sprint

| Sprint | Enfoque | Historias | Puntos |
|--------|---------|-----------|--------|
| Sprint 1 | Fundamentos mínimos: usuarios, torneos y saldo inicial | 3 (HU-01, HU-03 y HU-07) | 9 |

**Por qué estas tres:** cada una cubre una de las tres entidades base del sistema (usuario, torneo y saldo). Sin ellas no se puede construir nada de los siguientes sprints (pronósticos, liquidación y auditoría), y con ellas ya existe un entregable que se puede demostrar.

## 3. Sprint 1 · Fundamentos

Registro de usuarios, creación de torneos y asignación del saldo inicial de créditos.

| ID | Épica | Historia | Prioridad | Puntos | Criterio de aceptación | Estado | Responsable |
|----|-------|----------|-----------|--------|------------------------|--------|-------------|
| HU-01 | Gestión de cuenta y acceso | **Registrar usuario.** Como usuario nuevo, quiero registrarme con una identificación única para participar en los torneos. | Must | 3 | El sistema muestra un formulario con identificación, nombre y contraseña (todos obligatorios). Si la identificación no existe y los datos son válidos, crea la cuenta y confirma el registro. Si la identificación ya existe, hay un campo vacío o la contraseña tiene menos de 8 caracteres, rechaza el registro con un mensaje claro y no guarda nada. | Pendiente | Santiago |
| HU-03 | Gestión de torneos y eventos | **Crear torneo.** Como organizador, quiero crear un torneo con nombre, deporte y fechas para habilitar la participación de los usuarios. | Must | 3 | El sistema muestra un formulario con nombre, deporte, fecha de inicio y fecha de fin (todos obligatorios). Con datos válidos guarda el torneo, confirma la creación y lo muestra en la lista de torneos. Rechaza con un mensaje claro si la fecha de fin es anterior a la de inicio, si la fecha de inicio ya pasó, si el nombre ya existe o si falta un campo. | Pendiente | Camilo |
| HU-07 | Créditos virtuales | **Asignar créditos iniciales.** Como organizador, quiero asignar un saldo inicial de créditos virtuales a un usuario para permitirle participar. | Must | 3 | El organizador selecciona un usuario registrado, escribe una cantidad entera mayor que cero y confirma la operación en un cuadro de diálogo. El sistema registra el saldo inicial (usuario, cantidad y fecha) y lo muestra en la cuenta del usuario. Rechaza con un mensaje claro si la cantidad no es válida o si el usuario ya tiene saldo inicial asignado. | Pendiente | Julian |

**Total del sprint:** 9 puntos.

**Estimación:** relativa, por comparación con la escala de Fibonacci. Las tres historias son formularios con validaciones simples y un solo guardado, por eso comparten el mismo tamaño (3 puntos). Se tomó HU-01 como historia de referencia y las otras dos se compararon contra ella.

**Orden sugerido de trabajo:** HU-01 y HU-03 se pueden trabajar en paralelo; HU-07 depende de que existan usuarios registrados (HU-01).

## 4. Detalle de cada historia de usuario

### HU-01 — Registrar usuario

| Identificador | HU-01 |
|---|---|
| Nombre | Registrar usuario |
| Descripción | Como usuario nuevo, quiero registrarme con una identificación única para participar en los torneos. La HU corresponde a la funcionalidad principal del sistema. |
| Criterios de aceptación | · Al seleccionar la opción "Registrarse", el sistema mostrará un formulario con los campos Identificación, Nombre y Contraseña, todos obligatorios, y el botón "Registrarse". |
| | · La identificación debe ser alfanumérica, sin espacios y con una longitud entre 5 y 15 caracteres. Si no cumple, el sistema lo indicará y no guardará el registro. |
| | · La contraseña debe tener mínimo 8 caracteres. Si no cumple, el sistema indicará el motivo y no guardará el registro. |
| | · Al presionar "Registrarse" con todos los campos diligenciados, el sistema validará si la identificación ya existe. |
| | · Si la identificación no existe, el sistema creará la cuenta, guardará la contraseña de forma cifrada (nunca en texto plano) y mostrará un mensaje de confirmación. |
| | · Si la identificación ya existe, el sistema rechazará el registro, mostrará el mensaje "La identificación ya está registrada" y no creará ni modificará ninguna cuenta. |
| | · Si falta algún campo obligatorio, el sistema indicará cuál falta, lo resaltará y no guardará el registro. |
| | · En caso de error al guardar, el sistema notificará al usuario y no dejará un registro incompleto en la base de datos. |
| Mockups | ![[Mockup HU-01](https://github.com/derekjuxaq125-debug/matchpoint/raw/main/Mockup-HU-01.png)](https://github.com/derekjuxaq125-debug/matchpoint/raw/main/Mockup-HU-01.png) |
| Autor | Santiago |

**Revisión**

| Criterio | Comentario | Realizado por |
|---|---|---|
| Completo | Tiene descripción, criterios de aceptación y mockup, e incluye los casos de error. Falta definir si el nombre tiene una longitud máxima. | Julian |
| Consistente | Es coherente con el backlog y con la regla de identificación única; los mensajes del mockup coinciden con los criterios. | Julian |
| Negociable | Los campos del formulario y las reglas de longitud se pueden ajustar sin cambiar el objetivo de la historia. | Julian |
| Valiosa | Sin registro nadie puede participar; es la base de las demás historias. | Julian |
| Estimable | Está claro qué construir: un formulario, tres validaciones y un guardado. 3 puntos es razonable. | Julian |
| Pequeña | Se puede terminar en pocos días dentro del sprint sin dividirla. | Julian |
| Comprobable | Se prueba con casos concretos: registro válido, identificación repetida, campo vacío, contraseña corta y error al guardar. | Julian |

### HU-03 — Crear torneo

| Identificador | HU-03 |
|---|---|
| Nombre | Crear torneo |
| Descripción | Como organizador, quiero crear un torneo con nombre, deporte y fechas para habilitar la participación de los usuarios. La HU corresponde a la funcionalidad principal del sistema. |
| Criterios de aceptación | · Al seleccionar la opción "Crear torneo", el sistema mostrará un formulario con Nombre, Deporte (lista desplegable), Fecha de inicio y Fecha de fin, todos obligatorios, y los botones "Crear" y "Cancelar". |
| | · Al presionar "Crear" con datos válidos, el sistema guardará el torneo y mostrará un mensaje de confirmación. |
| | · El torneo creado aparecerá en la lista de torneos con su nombre, deporte y fechas. |
| | · Si la fecha de fin es anterior a la fecha de inicio, el sistema rechazará el registro con el mensaje "La fecha de fin no puede ser anterior a la de inicio" y no guardará el torneo. Se permite que ambas fechas sean iguales. |
| | · Si la fecha de inicio es anterior a la fecha actual, el sistema rechazará el registro y lo informará con un mensaje claro. |
| | · Si ya existe un torneo con el mismo nombre, el sistema no lo creará e informará que el nombre ya está en uso. |
| | · Si falta algún campo obligatorio, el sistema indicará cuál falta, lo resaltará y no guardará el torneo. |
| | · Si el organizador presiona "Cancelar", no se guardará nada y el sistema volverá a la lista de torneos. |
| | · En caso de error al guardar, el sistema notificará al organizador y no se creará ningún torneo. |
| Mockups | ![[Mockup HU-03](https://github.com/derekjuxaq125-debug/matchpoint/raw/main/Mockup-HU-03.png)](https://github.com/derekjuxaq125-debug/matchpoint/raw/main/Mockup-HU-03.png) |
| Autor | Camilo |

**Revisión**

| Criterio | Comentario | Realizado por |
|---|---|---|
| Completo | Incluye los casos de error y el caso de nombre repetido. Falta definir la longitud máxima del nombre. | Santiago |
| Consistente | Alineada con el backlog y con la regla de que la fecha de fin no puede ser anterior a la de inicio. | Santiago |
| Negociable | Se pueden agregar campos (por ejemplo, descripción) sin romper la historia. | Santiago |
| Valiosa | Sin torneos no hay eventos ni pronósticos; es la base del negocio. | Santiago |
| Estimable | Es un formulario con validación de fechas y nombre único; 3 puntos es razonable. | Santiago |
| Pequeña | Se puede terminar en pocos días dentro del sprint. | Santiago |
| Comprobable | Se prueba con datos válidos, fecha de fin anterior a la de inicio, fecha pasada, nombre repetido, campo vacío y cancelación. | Santiago |

### HU-07 — Asignar créditos iniciales

| Identificador | HU-07 |
|---|---|
| Nombre | Asignar créditos iniciales |
| Descripción | Como organizador, quiero asignar un saldo inicial de créditos virtuales a un usuario para permitirle participar. La HU corresponde a la funcionalidad principal del sistema. |
| Criterios de aceptación | · Al seleccionar la opción "Asignar créditos", el sistema mostrará la lista de usuarios registrados con su identificación, nombre y saldo inicial (o "Sin asignar"), y un campo "Cantidad de créditos". |
| | · El organizador deberá seleccionar un usuario e ingresar una cantidad antes de presionar "Asignar". |
| | · La cantidad debe ser un número entero mayor que cero. Si es cero, negativa, vacía o no numérica, el sistema la rechazará con un mensaje claro y no registrará nada. |
| | · Si el usuario seleccionado ya tiene saldo inicial asignado, el sistema no permitirá asignarlo de nuevo, mostrará el motivo y el saldo no cambiará. |
| | · Si los datos son válidos, el sistema presentará un cuadro de diálogo pidiendo confirmar la operación ("¿Asignar X créditos a [usuario]?"). |
| | · Al confirmar, el sistema registrará el saldo inicial con el usuario, la cantidad y la fecha, y mostrará el saldo actualizado en la cuenta del usuario. |
| | · Si el organizador elige "No" en el cuadro de diálogo, no se registrará nada y el sistema mantendrá los datos del formulario. |
| | · En caso de error al guardar, el sistema notificará al organizador y el saldo del usuario no se modificará. |
| Mockups | ![[Mockup HU-07](https://github.com/derekjuxaq125-debug/matchpoint/raw/main/Mockup-HU-07.png)](https://github.com/derekjuxaq125-debug/matchpoint/raw/main/Mockup-HU-07.png) |
| Autor | Julian |

**Revisión**

| Criterio | Comentario | Realizado por |
|---|---|---|
| Completo | Cubre cantidad inválida, saldo ya asignado, confirmación y error al guardar. Falta definir si existe una cantidad máxima permitida. | Camilo |
| Consistente | Coherente con el backlog y con la regla de que ningún saldo puede ser negativo. | Camilo |
| Negociable | La cantidad puede ser libre o un valor fijo sin cambiar el objetivo de la historia. | Camilo |
| Valiosa | Permite que los usuarios puedan participar en los pronósticos en los siguientes sprints. | Camilo |
| Estimable | Está claro qué construir; depende de HU-01 (usuarios registrados), lo cual se considera al planificar. | Camilo |
| Pequeña | Un formulario, dos validaciones y un diálogo de confirmación; cabe en el sprint. | Camilo |
| Comprobable | Se prueba con cantidad válida, cantidad cero o negativa, usuario con saldo ya asignado y cancelación en el diálogo. | Camilo |

## 5. Fuera del Sprint 1

Quedan en el backlog del producto, para sprints posteriores: inicio de sesión con rol (HU-02), eventos y opciones (HU-04), consulta de torneos y eventos (HU-05 y HU-06), consulta de saldo (HU-08), libro de movimientos (HU-09) y todas las historias de los Sprints 2 y 3.

## 6. Cómo se recopila el seguimiento

| Qué se registra | Fuente | Frecuencia | Responsable | Dónde queda |
|---|---|---|---|---|
| Estado de las tareas | Tablero de GitHub Projects (Pendiente, En progreso, En revisión, Terminada) | Cada integrante actualiza su tarjeta al cambiar de estado | Cada responsable | Tablero |
| Avance del código | Commits y ramas por funcionalidad en GitHub | En cada entrega de código | Julian (Git) | Repositorio |
| Puntos pendientes (burndown) | Suma de puntos de las historias no terminadas | En cada reunión semanal | Santiago | Sección 2 de esta página |
| Acuerdos y avances | Acta de la reunión semanal | Semanal | Santiago | Sección 3 de esta página |
| Riesgos e impedimentos | Lo que reporta cada integrante en la reunión | Semanal | Santiago | Sección 4 de esta página |
| Resultados de pruebas | Casos ejecutados por historia | Al terminar cada historia | Camilo (QA) | [Resumen de pruebas](Resumen-de-pruebas) |
| Lecciones aprendidas | Reunión de cierre del sprint | Una vez por sprint | Todo el equipo | [Retrospectiva](Retrospectiva) |

**Regla:** una historia pasa a "Terminada" solo cuando cumple sus criterios de aceptación, tiene pruebas ejecutadas y fue revisada por un compañero.