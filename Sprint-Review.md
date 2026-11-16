# Sprint Review — MatchPoint

## Sprint 2 · 17 de noviembre de 2026

**Duración máxima:** 8 minutos · **Participantes:** Santiago Rondón (Product Owner), Johan Camilo Moreno Gómez (Scrum Master) y Julian (Developer). Todos los integrantes aparecen en el video.
**Producto demostrado:** versión web (Vercel + Supabase) con las mismas reglas de negocio de la versión de escritorio en Java.

### Meta del sprint

Acceso por rol, eventos, pronósticos y créditos seguros, con la versión web del sistema.

### Agenda de la presentación

| Tiempo | Integrante | Contenido | Historias |
|---|---|---|---|
| 0:00–0:45 | Santiago Rondón | Meta del sprint, tablero de Trello y alcance comprometido (64 puntos) | Introducción |
| 0:45–2:45 | Santiago Rondón | Inicio de sesión con los tres roles y menú por rol; registro de un evento; pronóstico; cambio antes del cierre y rechazo después; protección de los datos de cada participante | HU-02, HU-04, HU-10, HU-12, HU-26 |
| 2:45–4:45 | Julian | Asignación de 100 créditos y rechazo de una segunda asignación; descuento al pronosticar; saldo insuficiente; doble clic sin doble cobro; libro de movimientos que no se puede borrar | HU-07, HU-09, HU-11, HU-14, HU-15 |
| 4:45–6:45 | Johan Camilo Moreno Gómez | Creación de un torneo y validación de fechas; torneos y eventos con estado, opciones y hora de cierre; saldo verificado contra los movimientos; resultados de las pruebas de TT-05 | HU-03, HU-05, HU-06, HU-08, TT-05 |
| 6:45–8:00 | Johan Camilo Moreno Gómez | Patrones de diseño aplicados, conclusiones de la retrospectiva y alcance del Sprint 3 | TT-04 |

### Estructura de cada demostración

1. **Historia:** objetivo y criterios de aceptación.
2. **Funcionamiento:** demostración con datos válidos.
3. **Validación:** un caso de error y el mensaje que muestra el sistema.
4. **Pruebas:** número de pruebas automatizadas y su resultado.

### Resultado del sprint

| Historia | Responsable | Estado final |
|---|---|---|
| HU-02 Iniciar sesión con rol | Santiago Rondón | Terminada |
| HU-04 Registrar evento y opciones | Santiago Rondón | Terminada |
| HU-10 Registrar pronóstico | Santiago Rondón | Terminada |
| HU-12 Bloquear pronósticos al cierre | Santiago Rondón | Terminada |
| HU-26 Acceso solo a datos propios | Santiago Rondón | Terminada |
| TT-04 Patrones de diseño | Santiago Rondón | Terminada |
| TT-01 Esquema de base de datos | Julian | Terminada |
| HU-07 Asignar créditos iniciales | Julian | Terminada |
| HU-09 Registrar movimientos trazables | Julian | Terminada |
| HU-11 Descontar créditos al participar | Julian | Terminada |
| HU-14 Evitar operaciones duplicadas | Julian | Terminada |
| HU-15 Controlar concurrencia en saldo | Julian | Terminada |
| HU-03 Crear torneo | Johan Camilo Moreno Gómez | Terminada |
| HU-05 Listar torneos y eventos | Johan Camilo Moreno Gómez | Terminada |
| HU-06 Ver opciones de pronóstico | Johan Camilo Moreno Gómez | Terminada |
| HU-08 Consultar saldo | Johan Camilo Moreno Gómez | Terminada |
| TT-05 Pruebas de saldo, idempotencia y concurrencia | Johan Camilo Moreno Gómez | Terminada |

**Velocidad:** 64 puntos comprometidos y 64 terminados, además de HU-03, HU-07 y TT-01, que venían del Sprint 1.

## Sprint 1

| Historia | Responsable | Estado final |
|---|---|---|
| HU-01 Registrar usuario | Santiago Rondón | Terminada |
| HU-03 Crear torneo | Johan Camilo Moreno Gómez | Definida y revisada; código integrado en el Sprint 2 |
| HU-07 Asignar créditos iniciales | Julian | Definida y revisada; código integrado en el Sprint 2 |
