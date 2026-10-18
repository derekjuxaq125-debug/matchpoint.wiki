# Mapa de historias de usuario — MatchPoint

**Cliente:** Nexo Digital Labs  
**Producto:** MatchPoint — plataforma de gestión de torneos, pronósticos y créditos virtuales

[![Mapa de historias de usuario](Mapa-de-historias-MatchPoint.png)](https://github.com/derekjuxaq125-debug/matchpoint/raw/main/Mapa-de-historias-MatchPoint.png)

> El mapa se lee de izquierda a derecha por el recorrido del usuario (épicas → actividades) y de arriba hacia abajo por prioridad de entrega (Sprint 1 → 3). Cada sprint es un incremento que ya aporta valor: el Sprint 1 deja la base de datos y trazabilidad, el 2 habilita la participación, el 3 cierra el ciclo con liquidación.

## 1. Usuarios (personas)

| Persona | Descripción |
|---|---|
| **Participante** | Usuario final que consulta torneos, registra pronósticos con créditos virtuales y revisa su saldo y resultados. |
| **Organizador** | Responsable autorizado que crea torneos y eventos, administra participantes, publica y corrige resultados y ajusta créditos. |
| **Auditor / Soporte** | Responsable de la plataforma que consulta información consolidada y verifica la consistencia de saldos para atender reclamaciones. |

Además interviene el **Sistema** como actor para reglas automáticas (validar saldo, bloquear cierres, liquidar, evitar duplicados).

## 2. Estructura del mapa (columna vertebral)

Cada épica indica qué usuario(s) la utilizan; en la imagen se representa con el ícono de color del usuario sobre la épica: azul = Participante, naranja = Organizador, rosado = Auditor / Soporte.

| Épica | Actividades | Usuario principal |
|---|---|---|
| Gestión de cuenta y acceso | Registro y acceso | Participante / Organizador |
| Gestión de torneos y eventos | Crear torneos, Programar eventos, Administrar participantes | Organizador |
| Consulta de torneos | Explorar torneos y eventos | Participante |
| Pronósticos | Pronosticar, Seguimiento | Participante |
| Créditos virtuales | Asignar y consultar saldo, Usar créditos, Historial de movimientos | Participante / Organizador |
| Transacciones y trazabilidad | Libro de movimientos, Integridad de operaciones, Ajustes y reversiones | Sistema / Organizador |
| Resultados y liquidación | Publicar resultado, Liquidar premios, Corregir resultados | Organizador / Sistema |
| Reportes y auditoría | Información consolidada, Verificar consistencia | Auditor / Soporte |

## 3. Historias por release / sprint

Prioridad (MoSCoW): **Must** = indispensable, **Should** = importante, **Could** = deseable.

### Sprint 1 · Fundamentos
_Cuentas, torneos y eventos, consulta, saldo inicial y libro de movimientos (base de trazabilidad)._

| ID | Épica / Actividad | Historia | Prioridad |
|---|---|---|---|
| HU-01 | Gestión de cuenta y acceso / Registro y acceso | **Registrar usuario** — Como usuario nuevo, quiero registrarme con una identificación única para participar en los torneos. | Must |
| HU-02 | Gestión de cuenta y acceso / Registro y acceso | **Iniciar sesión con rol** — Como usuario, quiero iniciar sesión y que el sistema reconozca mi rol para acceder solo a lo que me corresponde. | Must |
| HU-03 | Gestión de torneos y eventos / Crear torneos | **Crear torneo** — Como organizador, quiero crear un torneo con nombre, deporte y fechas para habilitar la participación de los usuarios. | Must |
| HU-04 | Gestión de torneos y eventos / Programar eventos | **Registrar evento y opciones** — Como organizador, quiero registrar eventos con fecha, modalidad de pronóstico, opciones válidas y hora de cierre para definir qué se puede pronosticar y hasta cuándo. | Must |
| HU-05 | Consulta de torneos / Explorar torneos y eventos | **Listar torneos y eventos** — Como participante, quiero consultar los torneos disponibles y sus eventos con su estado para elegir en cuáles participar. | Must |
| HU-06 | Consulta de torneos / Explorar torneos y eventos | **Ver opciones de pronóstico** — Como participante, quiero ver las opciones de pronóstico y la fecha de cierre de cada evento para decidir mi pronóstico a tiempo. | Must |
| HU-07 | Créditos virtuales / Asignar y consultar saldo | **Asignar créditos iniciales** — Como organizador, quiero asignar un saldo inicial de créditos virtuales a cada usuario para permitirle participar. | Must |
| HU-08 | Créditos virtuales / Asignar y consultar saldo | **Consultar saldo** — Como participante, quiero consultar mi saldo de créditos para saber cuánto puedo usar. | Must |
| HU-09 | Transacciones y trazabilidad / Libro de movimientos | **Registrar movimientos trazables** — Como sistema, quiero guardar cada transacción confirmada (operación, usuario, tipo, cantidad, fecha y origen) para garantizar trazabilidad y que el saldo sea verificable. | Must |

### Sprint 2 · Pronósticos y créditos seguros
_Registro de pronósticos con descuento de créditos, cierre de eventos, idempotencia y concurrencia._

| ID | Épica / Actividad | Historia | Prioridad |
|---|---|---|---|
| HU-10 | Pronósticos / Pronosticar | **Registrar pronóstico** — Como participante, quiero registrar mi pronóstico en un evento habilitado para participar en la dinámica. | Must |
| HU-11 | Créditos virtuales / Usar créditos | **Descontar créditos al participar** — Como sistema, quiero verificar saldo suficiente y descontar créditos al confirmar un pronóstico, sin permitir saldo negativo para garantizar operaciones válidas. | Must |
| HU-12 | Pronósticos / Pronosticar | **Bloquear pronósticos al cierre** — Como sistema, quiero rechazar pronósticos o cambios cuando el evento está cerrado para proteger la participación original. | Must |
| HU-13 | Pronósticos / Seguimiento | **Ver mis pronósticos** — Como participante, quiero consultar mis pronósticos, su estado y resultados asociados para hacer seguimiento de mi participación. | Must |
| HU-14 | Transacciones y trazabilidad / Integridad de operaciones | **Evitar operaciones duplicadas** — Como sistema, quiero detectar solicitudes repetidas o reintentos de una misma participación para no generar descuentos duplicados. | Must |
| HU-15 | Transacciones y trazabilidad / Integridad de operaciones | **Controlar concurrencia en saldo** — Como sistema, quiero procesar de forma segura operaciones simultáneas sobre el mismo saldo para evitar saldos incorrectos o negativos. | Must |
| HU-16 | Créditos virtuales / Historial de movimientos | **Ver mis movimientos** — Como participante, quiero consultar el historial de movimientos de mis créditos para verificar de dónde sale mi saldo. | Should |
| HU-17 | Gestión de torneos y eventos / Administrar participantes | **Administrar participantes** — Como organizador, quiero inscribir y administrar los participantes de un torneo para controlar quién compite. | Should |
| HU-26 | Gestión de cuenta y acceso / Registro y acceso | **Acceso solo a datos propios** — Como participante, quiero ver y gestionar únicamente mis participaciones y movimientos para proteger mi información. | Must |

### Sprint 3 · Resultados, liquidación y auditoría
_Publicación de resultados, liquidación verificable, correcciones controladas y reportes de consistencia._

| ID | Épica / Actividad | Historia | Prioridad |
|---|---|---|---|
| HU-18 | Gestión de torneos y eventos / Programar eventos | **Modificar programación** — Como organizador, quiero modificar la programación de un evento antes de su cierre para reflejar cambios reales del calendario deportivo. | Should |
| HU-19 | Resultados y liquidación / Publicar resultado | **Registrar resultado oficial** — Como organizador, quiero registrar o confirmar el resultado de un evento finalizado para iniciar la liquidación. | Must |
| HU-20 | Resultados y liquidación / Liquidar premios | **Liquidar y pagar premios** — Como sistema, quiero determinar pronósticos acertados y acreditar los premios según las reglas para liquidar de forma consistente. | Must |
| HU-21 | Resultados y liquidación / Liquidar premios | **Liquidación idempotente** — Como sistema, quiero impedir que repetir una liquidación genere premios duplicados para mantener saldos confiables. | Must |
| HU-22 | Resultados y liquidación / Corregir resultados | **Corregir resultado publicado** — Como organizador, quiero corregir un resultado ya publicado revirtiendo de forma controlada lo liquidado para mantener coherencia con trazabilidad. | Should |
| HU-23 | Transacciones y trazabilidad / Ajustes y reversiones | **Ajustes y reversiones justificadas** — Como organizador, quiero registrar ajustes y reversiones con justificación, sin borrar movimientos previos para corregir errores conservando el historial. | Must |
| HU-24 | Reportes y auditoría / Información consolidada | **Reporte consolidado** — Como auditor, quiero consultar información consolidada de torneos, eventos, participación, movimientos y liquidaciones para hacer seguimiento a la operación. | Should |
| HU-25 | Reportes y auditoría / Verificar consistencia | **Detectar inconsistencias** — Como auditor, quiero identificar diferencias entre saldos, movimientos y liquidaciones para atender reclamaciones con evidencia. | Should |

## 4. Reglas de negocio que atraviesan el mapa

- Los créditos son exclusivamente virtuales: sin valor monetario, retiro ni conversión.
- Ninguna operación puede dejar un saldo negativo (HU-11).
- Fuera del periodo habilitado no se aceptan pronósticos ni modificaciones (HU-12).
- Todo movimiento confirmado conserva trazabilidad y no se borra: las correcciones se hacen con ajustes o reversiones (HU-09, HU-23).
- Solicitudes repetidas y operaciones simultáneas no generan duplicados ni inconsistencias (HU-14, HU-15, HU-21).
- Solo usuarios autorizados administran torneos y resultados; cada participante ve solo lo suyo (HU-02, HU-26).

## 5. Cobertura del enunciado

| Requisito del enunciado | Historias |
|---|---|
| Gestión de torneos y eventos | HU-03, HU-04, HU-17, HU-18 |
| Registro de usuarios y participación | HU-01, HU-05, HU-06, HU-10, HU-12, HU-13 |
| Administración de créditos virtuales | HU-07, HU-08, HU-11, HU-16 |
| Transacciones y trazabilidad | HU-09, HU-14, HU-15, HU-23 |
| Publicación de resultados y liquidación | HU-19, HU-20, HU-21, HU-22 |
| Consulta y seguimiento de la información | HU-08, HU-13, HU-16, HU-24, HU-25 |
| Condiciones de operación (permisos) | HU-02, HU-26 |