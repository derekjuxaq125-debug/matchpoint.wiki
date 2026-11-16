# Sprint 2 Backlog — MatchPoint

**Cliente:** Nexo Digital Labs · **Equipo:** Equipo 1 · **Fechas:** 14 al 17 de noviembre de 2026

| Enlace | URL |
|---|---|
| Código fuente | https://github.com/derekjuxaq125-debug/matchpoint |
| Tablero de Trello (sprint y retrospectiva Starfish) | https://trello.com/b/gk8V1RAE/matchpoint-equipo-1-nexo-digital-labs |
| Orden de integración | [Reparto del Sprint 2](Reparto-del-Sprint-2) |

**Meta del sprint:** acceso por rol, eventos, pronósticos y créditos seguros. Un participante pronostica en un evento abierto, se le descuentan los créditos una sola vez aunque repita la solicitud, nunca queda con saldo negativo y cada operación queda en un libro de movimientos verificable. Además, el sprint incorpora la versión web del sistema.

## 1. Equipo Scrum

| Integrante | Rol Scrum | Rol técnico |
|---|---|---|
| Santiago Rondón | Product Owner | Líder / Analista |
| Johan Camilo Moreno Gómez | Scrum Master | Desarrollo / QA |
| Julian | Developer | Arquitecto / Backend |

## 2. Reparto de historias

| Integrante | Historias y tareas | Puntos |
|---|---|---|
| Santiago Rondón | HU-02, HU-04, HU-10, HU-12, HU-26, TT-04 | 26 |
| Julian | HU-09, HU-11, HU-14, HU-15 (además de HU-07 y TT-01, que venían del Sprint 1) | 23 |
| Johan Camilo Moreno Gómez | HU-05, HU-06, HU-08, TT-05 (además de HU-03, que venía del Sprint 1) | 15 |
| **Total** | 17 ítems | **64** |

## 3. Detalle

| ID | Nombre | Pts | Responsable | Revisor | Archivo principal | Rama | Estado |
|---|---|---|---|---|---|---|---|
| HU-02 | Iniciar sesión con rol | 5 | Santiago Rondón | Julian | `servicio/AutenticacionServicio.java`, `web/src/vistas/acceso.js` | `feature/HU-02-web-acceso` | Terminada |
| HU-04 | Registrar evento y opciones | 5 | Santiago Rondón | Julian | `servicio/EventoServicio.java`, `web/src/vistas/eventos-organizador.js` | `feature/HU-10-web-pronosticos` | Terminada |
| HU-10 | Registrar pronóstico | 5 | Santiago Rondón | Julian | `servicio/PronosticoServicio.java`, `web/src/vistas/pronosticar.js` | `feature/HU-10-web-pronosticos` | Terminada |
| HU-12 | Bloquear pronósticos al cierre | 3 | Santiago Rondón | Julian | `PronosticoServicio.cambiar`, `web/src/vistas/mis-pronosticos.js` | `feature/HU-12-bloquear-cierre` | Terminada |
| HU-26 | Acceso solo a datos propios | 3 | Santiago Rondón | Julian | `servicio/AccesoDatos.java`, migración 012 | `feature/HU-26-datos-propios` | Terminada |
| TT-04 | Patrones de diseño | 5 | Santiago Rondón | Julian | `docs/TT-04-patrones-diseno.md` | `tarea/TT-04-patrones-diseno` | Terminada |
| TT-01 | Esquema de base de datos | 5 | Julian | Johan Moreno | `supabase/migrations/20261116000100_tt01_esquema.sql` | `tarea/TT-01-esquema-bd` | Terminada |
| HU-07 | Asignar créditos iniciales | 3 | Julian | Johan Moreno | `servicio/CreditoServicio.java`, `web/src/vistas/creditos.js` | `feature/HU-07-creditos-iniciales` | Terminada |
| HU-09 | Registrar movimientos trazables | 5 | Julian | Johan Moreno | `servicio/LibroMovimientos.java` | `feature/HU-09-libro-movimientos` | Terminada |
| HU-11 | Descontar créditos al participar | 5 | Julian | Johan Moreno | `servicio/CobroConCreditos.java` | `feature/HU-11-descontar-creditos` | Terminada |
| HU-14 | Evitar operaciones duplicadas | 5 | Julian | Johan Moreno | `LibroMovimientos` (clave de idempotencia), migración 008 | `feature/HU-14-HU-15-idempotencia-concurrencia` | Terminada |
| HU-15 | Controlar concurrencia en saldo | 8 | Julian | Johan Moreno | `LibroMovimientos` (candado por usuario), migración 008 | `feature/HU-14-HU-15-idempotencia-concurrencia` | Terminada |
| HU-03 | Crear torneo | 3 | Johan Moreno | Santiago Rondón | `servicio/TorneoServicio.java`, `web/src/vistas/torneos-organizador.js` | `feature/HU-03-crear-torneo` | Terminada |
| HU-05 | Listar torneos y eventos | 3 | Johan Moreno | Santiago Rondón | `servicio/ConsultaServicio.java`, `web/src/vistas/torneos.js` | `feature/HU-05-HU-06-consultar-torneos` | Terminada |
| HU-06 | Ver opciones de pronóstico | 2 | Johan Moreno | Santiago Rondón | `ConsultaServicio.detalleEvento`, `web/src/vistas/torneos.js` | `feature/HU-05-HU-06-consultar-torneos` | Terminada |
| HU-08 | Consultar saldo | 2 | Johan Moreno | Santiago Rondón | `servicio/SaldoServicio.java`, `web/src/vistas/saldo.js` | `feature/HU-08-consultar-saldo` | Terminada |
| TT-05 | Pruebas de saldo, idempotencia y concurrencia | 8 | Johan Moreno | Santiago Rondón | `TT05SaldoIdempotenciaConcurrenciaTest.java`, `supabase/tests/tt05_pruebas.sql` | `tarea/TT-05-pruebas-saldo-concurrencia` | Terminada |

Las rutas Java son relativas a `src/main/java/com/matchpoint/cuentas/`. Ciclo de revisión: Santiago revisa a Johan, Johan revisa a Julian y Julian revisa a Santiago.

## 4. Entregables del Sprint 2

| Entregable | Responsable | Estado |
|---|---|---|
| Código fuente en GitHub, un Pull Request por historia ([orden de integración](Reparto-del-Sprint-2)) | Cada desarrollador; integra el Product Owner | En revisión |
| Base de datos en Supabase (12 migraciones aplicadas y datos de demostración) | Julian | Terminada |
| Aplicación web en Vercel | Johan Moreno | En revisión |
| Review: video de máximo 8 minutos con todos los integrantes ([agenda](Sprint-Review)) | Todos | Pendiente |
| Retrospectiva Starfish en las listas «Retro» del tablero de Trello ([detalle](Retrospectiva)) | Johan Moreno (Scrum Master) | Pendiente |
| Wiki del Sprint 2 | Johan Moreno (Scrum Master) | Terminada |

## 5. Tecnología

Java 17, Swing, Maven y JUnit 5 para la versión de escritorio; Vite, JavaScript, Supabase (PostgreSQL) y Vercel para la versión web. Los créditos se registran en un libro de movimientos que no se puede editar ni borrar; las correcciones se hacen con movimientos nuevos.

## 6. Criterios de aceptación detallados

| ID | Criterios | Evidencia |
|---|---|---|
| HU-02 | Con credenciales válidas el usuario entra y ve solo las opciones de su rol (Participante, Organizador o Auditor); con credenciales inválidas se muestra «Identificación o contraseña incorrectas.», el mismo mensaje si la cuenta no existe; el campo vacío se resalta y cerrar sesión vuelve al inicio. | `AutenticacionServicioTest`, `vistas/acceso.js` |
| HU-04 | Torneo, nombre (máx. 60), fecha futura dentro del torneo, modalidad (2, 3 o de 2 a 10 opciones), opciones sin repetir, cierre futuro y no posterior al inicio, y costo mayor que cero; sin eventos duplicados. | `EventoServicioTest` |
| HU-05 | Lista de torneos con sus eventos y el estado de cada uno (abierto hasta la hora de cierre y cerrado desde ese instante). | `ConsultaServicioTest` |
| HU-06 | Cada evento muestra sus opciones, su fecha y hora de cierre y su costo. | `ConsultaServicioTest` |
| HU-08 | El participante ve su saldo y si coincide con la suma de sus movimientos. | `SaldoServicioTest`, caso SQL HU-08 |
| HU-09 | Cada movimiento guarda operación, usuario, tipo, cantidad, saldo resultante, fecha y origen, y no se puede modificar ni borrar. | `LibroMovimientosTest`, casos SQL HU-09 |
| HU-10 | Solo participantes, solo eventos abiertos, solo opciones válidas y un pronóstico por evento. | `PronosticoServicioTest` |
| HU-11 | Con saldo suficiente se descuenta el costo al confirmar; si no alcanza, se rechaza y no se registra nada. El saldo nunca queda negativo. | `CobroConCreditosTest` |
| HU-12 | Antes del cierre se puede cambiar la opción sin un nuevo cobro; desde el cierre se rechazan pronósticos y cambios con un mensaje claro. | `CambioPronosticoTest` |
| HU-14 | Una solicitud repetida (misma clave) devuelve el resultado original y no cobra de nuevo. | `IdempotenciaConcurrenciaTest`, TT-05 |
| HU-15 | Las operaciones simultáneas sobre el mismo saldo no dejan saldos incorrectos ni negativos. | `TT05SaldoIdempotenciaConcurrenciaTest` |
| HU-26 | Un participante solo ve y gestiona lo suyo; el acceso a datos ajenos se niega. | `AccesoDatosPropiosTest`, casos SQL HU-26 |

## 7. Definiciones tomadas en el sprint

| Duda | Decisión |
|---|---|
| Longitud máxima de nombres (usuario, torneo y evento) | 60 caracteres |
| Máximo de créditos iniciales | 10 000 |
| Costo de cada pronóstico | Lo fija cada evento (10 créditos por defecto) |
| Cambio de un pronóstico | Permitido antes del cierre, sin un nuevo cobro |
| Operación fallida | No deja rastro parcial (transacción); en escritorio, si el pronóstico no se guarda se registra una reversión |

## 8. Orden de trabajo por dependencias

TT-01 → HU-09 → HU-07 → HU-03 → HU-04 y HU-10 → HU-11 → HU-14 y HU-15 → HU-05 y HU-06 → HU-08 → HU-12 → HU-26 → TT-04 → TT-05.
