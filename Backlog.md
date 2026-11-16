# Backlog del producto — MatchPoint

**Cliente:** Nexo Digital Labs
**Producto:** MatchPoint — plataforma de gestión de torneos, pronósticos y créditos virtuales

Este backlog contiene las 26 historias de usuario (HU-01 a HU-26) del [Mapa de historias de usuario](Mapa-de-historias-de-usuario), con los mismos identificadores, para mantener la coherencia entre ambos documentos.

## 1. Convenciones

- **Prioridad (MoSCoW):** Must = indispensable, Should = importante, Could = deseable.
- **Puntos:** estimación relativa de esfuerzo con la escala de Fibonacci (1, 2, 3, 5, 8). Son valores iniciales que el equipo puede ajustar en la planificación.
- **Estado:** Pendiente, En progreso, En revisión o Terminada.
- **Seguimiento:** el avance de cada historia se ve en el [tablero de Trello](https://trello.com/b/gk8V1RAE/matchpoint-equipo-1-nexo-digital-labs).

## 2. Resumen por sprint

| Sprint | Enfoque | Ítems | Puntos | Estado |
|---|---|---|---|---|
| Sprint 1 | Fundamentos mínimos | HU-01, HU-03, HU-07, TT-01, TT-02, TT-03 | 17 | Terminado |
| Sprint 2 | Acceso, eventos, pronósticos y créditos seguros | HU-02, HU-04, HU-05, HU-06, HU-08, HU-09, HU-10, HU-11, HU-12, HU-14, HU-15, HU-26, TT-04, TT-05 | 64 | Terminado |
| Sprint 3 | Resultados, liquidación y auditoría | HU-13, HU-16 a HU-25, TT-06 | 58 | Planeado |
| **Total** | Tres sprints | **26 historias y 6 tareas técnicas** | **139** | 81 puntos terminados |

Los sprints se reorganizaron por dependencias en el Plan de trabajo del 14 de noviembre de 2026. Las secciones 3 a 5 conservan la agrupación por tema del mapa de historias; la columna **Sprint** indica el sprint en que se desarrolla cada historia.

Por prioridad: 20 historias Must y 6 Should.

## 3. Grupo 1 · Fundamentos

Cuentas, torneos y eventos, consulta, saldo inicial y libro de movimientos (base de trazabilidad).

| ID | Épica | Historia | Prioridad | Puntos | Criterio de aceptación | Estado | Sprint | Responsable |
|---|---|---|---|---|---|---|---|---|
| HU-01 | Gestión de cuenta y acceso | **Registrar usuario.** Como usuario nuevo, quiero registrarme con una identificación única para participar en los torneos. | Must | 3 | La cuenta se crea con una identificación única; si la identificación ya existe, el sistema rechaza el registro con un mensaje claro. | Terminada | 1 | Santiago Rondón |
| HU-02 | Gestión de cuenta y acceso | **Iniciar sesión con rol.** Como usuario, quiero iniciar sesión y que el sistema reconozca mi rol para acceder solo a lo que me corresponde. | Must | 5 | Con credenciales válidas se inicia sesión y solo se muestran las opciones del rol; con credenciales inválidas se niega el acceso. | Terminada | 2 | Santiago Rondón |
| HU-03 | Gestión de torneos y eventos | **Crear torneo.** Como organizador, quiero crear un torneo con nombre, deporte y fechas para habilitar la participación de los usuarios. | Must | 3 | El torneo se guarda con nombre, deporte y fechas válidas; la fecha de fin no puede ser anterior a la de inicio. | Terminada | 1 | Johan Camilo Moreno Gómez |
| HU-04 | Gestión de torneos y eventos | **Registrar evento y opciones.** Como organizador, quiero registrar eventos con fecha, modalidad de pronóstico, opciones válidas y hora de cierre para definir qué se puede pronosticar y hasta cuándo. | Must | 5 | El evento se guarda con fecha, modalidad, opciones válidas y hora de cierre; no se permite un evento sin opciones. | Terminada | 2 | Santiago Rondón |
| HU-05 | Consulta de torneos | **Listar torneos y eventos.** Como participante, quiero consultar los torneos disponibles y sus eventos con su estado para elegir en cuáles participar. | Must | 3 | Se listan los torneos con sus eventos y el estado de cada uno (abierto o cerrado). | Terminada | 2 | Johan Camilo Moreno Gómez |
| HU-06 | Consulta de torneos | **Ver opciones de pronóstico.** Como participante, quiero ver las opciones de pronóstico y la fecha de cierre de cada evento para decidir mi pronóstico a tiempo. | Must | 2 | Cada evento muestra sus opciones de pronóstico y su fecha y hora de cierre. | Terminada | 2 | Johan Camilo Moreno Gómez |
| HU-07 | Créditos virtuales | **Asignar créditos iniciales.** Como organizador, quiero asignar un saldo inicial de créditos virtuales a cada usuario para permitirle participar. | Must | 3 | Cada usuario recibe un saldo inicial que queda registrado y visible en su cuenta. | Terminada | 1 | Julian |
| HU-08 | Créditos virtuales | **Consultar saldo.** Como participante, quiero consultar mi saldo de créditos para saber cuánto puedo usar. | Must | 2 | El participante ve su saldo actual y este coincide con la suma de sus movimientos. | Terminada | 2 | Johan Camilo Moreno Gómez |
| HU-09 | Transacciones y trazabilidad | **Registrar movimientos trazables.** Como sistema, quiero guardar cada transacción confirmada (operación, usuario, tipo, cantidad, fecha y origen) para garantizar trazabilidad y que el saldo sea verificable. | Must | 5 | Toda transacción confirmada guarda operación, usuario, tipo, cantidad, fecha y origen, y no se puede eliminar. | Terminada | 2 | Julian |

## 4. Grupo 2 · Pronósticos y créditos seguros

Registro de pronósticos con descuento de créditos, cierre de eventos, idempotencia y concurrencia.

| ID | Épica | Historia | Prioridad | Puntos | Criterio de aceptación | Estado | Sprint | Responsable |
|---|---|---|---|---|---|---|---|---|
| HU-10 | Pronósticos | **Registrar pronóstico.** Como participante, quiero registrar mi pronóstico en un evento habilitado para participar en la dinámica. | Must | 5 | El pronóstico se registra solo en un evento habilitado y con una opción válida. | Terminada | 2 | Santiago Rondón |
| HU-11 | Créditos virtuales | **Descontar créditos al participar.** Como sistema, quiero verificar saldo suficiente y descontar créditos al confirmar un pronóstico, sin permitir saldo negativo para garantizar operaciones válidas. | Must | 5 | Si el saldo es suficiente, se descuentan los créditos al confirmar; si no, se rechaza la operación y el saldo nunca queda negativo. | Terminada | 2 | Julian |
| HU-12 | Pronósticos | **Bloquear pronósticos al cierre.** Como sistema, quiero rechazar pronósticos o cambios cuando el evento está cerrado para proteger la participación original. | Must | 3 | Después de la hora de cierre se rechazan pronósticos nuevos y modificaciones, con un mensaje claro. | Terminada | 2 | Santiago Rondón |
| HU-13 | Pronósticos | **Ver mis pronósticos.** Como participante, quiero consultar mis pronósticos, su estado y resultados asociados para hacer seguimiento de mi participación. | Must | 3 | El participante ve la lista de sus pronósticos con su estado y el resultado asociado. | Pendiente | 3 | Johan Camilo Moreno Gómez |
| HU-14 | Transacciones y trazabilidad | **Evitar operaciones duplicadas.** Como sistema, quiero detectar solicitudes repetidas o reintentos de una misma participación para no generar descuentos duplicados. | Must | 5 | Una solicitud repetida de la misma participación no genera un segundo descuento ni un segundo pronóstico. | Terminada | 2 | Julian |
| HU-15 | Transacciones y trazabilidad | **Controlar concurrencia en saldo.** Como sistema, quiero procesar de forma segura operaciones simultáneas sobre el mismo saldo para evitar saldos incorrectos o negativos. | Must | 8 | Las operaciones simultáneas sobre un mismo saldo se procesan sin generar saldos incorrectos ni negativos. | Terminada | 2 | Julian |
| HU-16 | Créditos virtuales | **Ver mis movimientos.** Como participante, quiero consultar el historial de movimientos de mis créditos para verificar de dónde sale mi saldo. | Should | 3 | El participante ve su historial en orden cronológico y la suma de los movimientos coincide con su saldo. | Pendiente | 3 | Johan Camilo Moreno Gómez |
| HU-17 | Gestión de torneos y eventos | **Administrar participantes.** Como organizador, quiero inscribir y administrar los participantes de un torneo para controlar quién compite. | Should | 5 | El organizador puede inscribir, consultar y retirar participantes de un torneo. | Pendiente | 3 | Johan Camilo Moreno Gómez |
| HU-26 | Gestión de cuenta y acceso | **Acceso solo a datos propios.** Como participante, quiero ver y gestionar únicamente mis participaciones y movimientos para proteger mi información. | Must | 3 | Un participante solo ve y gestiona sus propias participaciones y movimientos; el acceso a datos ajenos es denegado. | Terminada | 2 | Santiago Rondón |

## 5. Grupo 3 · Resultados, liquidación y auditoría

Publicación de resultados, liquidación verificable, correcciones controladas y reportes de consistencia.

| ID | Épica | Historia | Prioridad | Puntos | Criterio de aceptación | Estado | Sprint | Responsable |
|---|---|---|---|---|---|---|---|---|
| HU-18 | Gestión de torneos y eventos | **Modificar programación.** Como organizador, quiero modificar la programación de un evento antes de su cierre para reflejar cambios reales del calendario deportivo. | Should | 3 | El organizador puede modificar fecha, opciones y hora de cierre solo antes del cierre del evento. | Pendiente | 3 | Johan Camilo Moreno Gómez |
| HU-19 | Resultados y liquidación | **Registrar resultado oficial.** Como organizador, quiero registrar o confirmar el resultado de un evento finalizado para iniciar la liquidación. | Must | 3 | El resultado solo se registra en eventos finalizados y, una vez guardado, habilita la liquidación. | Pendiente | 3 | Santiago Rondón |
| HU-20 | Resultados y liquidación | **Liquidar y pagar premios.** Como sistema, quiero determinar pronósticos acertados y acreditar los premios según las reglas para liquidar de forma consistente. | Must | 8 | Se identifican los pronósticos acertados y se acreditan los premios según las reglas, dejando un movimiento por cada premio. | Pendiente | 3 | Julian |
| HU-21 | Resultados y liquidación | **Liquidación idempotente.** Como sistema, quiero impedir que repetir una liquidación genere premios duplicados para mantener saldos confiables. | Must | 5 | Ejecutar de nuevo una liquidación ya realizada no genera premios duplicados. | Pendiente | 3 | Julian |
| HU-22 | Resultados y liquidación | **Corregir resultado publicado.** Como organizador, quiero corregir un resultado ya publicado revirtiendo de forma controlada lo liquidado para mantener coherencia con trazabilidad. | Should | 8 | Al corregir un resultado se revierte lo liquidado mediante movimientos de reversión y se vuelve a liquidar con el resultado correcto. | Pendiente | 3 | Santiago Rondón |
| HU-23 | Transacciones y trazabilidad | **Ajustes y reversiones justificadas.** Como organizador, quiero registrar ajustes y reversiones con justificación, sin borrar movimientos previos para corregir errores conservando el historial. | Must | 5 | Cada ajuste o reversión exige una justificación y los movimientos previos se conservan sin borrarse. | Pendiente | 3 | Julian |
| HU-24 | Reportes y auditoría | **Reporte consolidado.** Como auditor, quiero consultar información consolidada de torneos, eventos, participación, movimientos y liquidaciones para hacer seguimiento a la operación. | Should | 5 | El auditor consulta en una vista consolidada los torneos, eventos, participación, movimientos y liquidaciones. | Pendiente | 3 | Johan Camilo Moreno Gómez |
| HU-25 | Reportes y auditoría | **Detectar inconsistencias.** Como auditor, quiero identificar diferencias entre saldos, movimientos y liquidaciones para atender reclamaciones con evidencia. | Should | 5 | El sistema muestra las diferencias entre saldos, movimientos y liquidaciones con la evidencia correspondiente. | Pendiente | 3 | Johan Camilo Moreno Gómez |

## 6. Trabajo técnico y exclusiones

Además de las historias de usuario, el backlog incluye el trabajo técnico necesario para entregar el MVP.

| ID | Tarea técnica | Prioridad | Puntos | Sprint | Estado | Responsable |
|---|---|---|---|---|---|---|
| TT-01 | Diseñar y crear el esquema de la base de datos (usuarios, torneos, eventos, pronósticos y movimientos). | Must | 5 | 1 | Terminada | Julian |
| TT-02 | Configurar el repositorio Git con una rama por funcionalidad y revisión de código entre pares. | Must | 2 | 1 | Terminada | Santiago Rondón |
| TT-03 | Configurar el tablero Kanban del equipo. | Should | 1 | 1 | Terminada | Santiago Rondón |
| TT-04 | Aplicar y justificar al menos 3 patrones de diseño. | Must | 5 | 2 | Terminada | Santiago Rondón |
| TT-05 | Crear pruebas de saldo, idempotencia y concurrencia (cero descuentos duplicados ni saldos negativos). | Must | 8 | 2 | Terminada | Johan Camilo Moreno Gómez |
| TT-06 | Documentar las decisiones de arquitectura y diseño. | Must | 5 | 3 | Pendiente | Santiago Rondón |

### Fuera del alcance (Won't)

- Retiro o conversión de créditos virtuales a dinero real.
- Pagos con dinero real.

## 7. Reglas de negocio que aplican a todo el backlog

- Los créditos son exclusivamente virtuales: sin valor monetario, retiro ni conversión.
- Ninguna operación puede dejar un saldo negativo (HU-11).
- Fuera del periodo habilitado no se aceptan pronósticos ni modificaciones (HU-12).
- Todo movimiento confirmado conserva trazabilidad y no se borra: las correcciones se hacen con ajustes o reversiones (HU-09, HU-23).
- Las solicitudes repetidas y las operaciones simultáneas no generan duplicados ni inconsistencias (HU-14, HU-15, HU-21).
- Solo los usuarios autorizados administran torneos y resultados, y cada participante ve únicamente lo suyo (HU-02, HU-26).