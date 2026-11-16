# Resumen de pruebas — MatchPoint

**Responsable de pruebas:** Johan Camilo Moreno Gómez (Scrum Master · Desarrollo / QA)
**Entorno:** Java 17 y JUnit 5 (`mvn test`); Supabase con PostgreSQL 17 (`supabase/tests/tt05_pruebas.sql`).

## Sprint 2 · 17 de noviembre de 2026

### Resultado general

| Historia | Clase o script | Casos | Aprobados | Fallidos | Estado |
|---|---|---|---|---|---|
| HU-01 Registrar usuario | `UsuarioServicioTest` | 10 | 10 | 0 | Aprobada |
| HU-02 Iniciar sesión con rol | `AutenticacionServicioTest` | 5 | 5 | 0 | Aprobada |
| HU-03 Crear torneo | `TorneoServicioTest` | 9 | 9 | 0 | Aprobada |
| HU-04 Registrar evento | `EventoServicioTest` | 16 | 16 | 0 | Aprobada |
| HU-05 y HU-06 Consultas | `ConsultaServicioTest` | 3 | 3 | 0 | Aprobada |
| HU-07 Créditos iniciales | `CreditoServicioTest` | 6 | 6 | 0 | Aprobada |
| HU-08 Consultar saldo | `SaldoServicioTest` | 3 | 3 | 0 | Aprobada |
| HU-09 Libro de movimientos | `LibroMovimientosTest` | 7 | 7 | 0 | Aprobada |
| HU-10 Registrar pronóstico | `PronosticoServicioTest` | 11 | 11 | 0 | Aprobada |
| HU-11 Descontar créditos | `CobroConCreditosTest` | 5 | 5 | 0 | Aprobada |
| HU-12 Bloqueo al cierre | `CambioPronosticoTest` | 5 | 5 | 0 | Aprobada |
| HU-14 y HU-15 Idempotencia y concurrencia | `IdempotenciaConcurrenciaTest` | 3 | 3 | 0 | Aprobada |
| HU-26 Datos propios | `AccesoDatosPropiosTest` | 4 | 4 | 0 | Aprobada |
| Persistencia en archivos | `RepositoriosArchivoTest` | 2 | 2 | 0 | Aprobada |
| TT-05 Concurrencia | `TT05SaldoIdempotenciaConcurrenciaTest` | 6 | 6 | 0 | Aprobada |
| **Total Java** | 15 clases | **95** | **95** | **0** | **Aprobada** |
| TT-05 en Supabase | `supabase/tests/tt05_pruebas.sql` | 22 | 22 | 0 | Aprobada |

### TT-05 · Saldo, idempotencia y concurrencia

| ID | Caso | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|
| P-TT05-01 | 100 débitos simultáneos de 1 crédito sobre un saldo de 50 | 50 aceptados y saldo final 0 | 50 aceptados y saldo final 0 | Aprobado |
| P-TT05-02 | La misma solicitud enviada 50 veces a la vez | Un solo movimiento | Un solo movimiento | Aprobado |
| P-TT05-03 | 20 reintentos simultáneos del mismo pronóstico | 1 pronóstico, 1 cobro y 19 respuestas «repetida» | 1 pronóstico, 1 cobro y 19 respuestas «repetida» | Aprobado |
| P-TT05-04 | 20 pronósticos simultáneos de 10 créditos con 100 de saldo | 10 aceptados y saldo final 0 | 10 aceptados y saldo final 0 | Aprobado |
| P-TT05-05 | 5 usuarios con 200 operaciones simultáneas | Saldos independientes, todos en 0 | Saldos independientes, todos en 0 | Aprobado |
| P-TT05-06 | Operaciones simultáneas con persistencia en archivo | Archivo consistente al releerlo | Saldo releído igual a 0 | Aprobado |
| P-TT05-07 | Supabase: reintento con la misma clave de solicitud | `repetida: true` y sin segundo cobro | `repetida: true` y saldo sin cambios | Aprobado |
| P-TT05-08 | Supabase: pronóstico con saldo insuficiente | Rechazo sin pronóstico ni movimiento | «Saldo insuficiente: tiene 5 créditos y el pronóstico cuesta 10» | Aprobado |
| P-TT05-09 | Supabase: forzar un saldo de -1 en la tabla | Rechazo por la restricción CHECK | Rechazado por la restricción | Aprobado |
| P-TT05-10 | Supabase: modificar o borrar un movimiento | Rechazo | «Los movimientos confirmados no se pueden modificar ni eliminar» | Aprobado |
| P-TT05-11 | Supabase: lectura de tablas con la llave pública | Ninguna tabla accesible | Ninguna tabla accesible | Aprobado |

### Defectos encontrados

| N.º | Descripción | Historia | Gravedad | Estado |
|---|---|---|---|---|
| 1 | La modalidad «opción múltiple» tenía nombres distintos en Java y en la base de datos | HU-04 y TT-01 | Media | Corregido |
| 2 | Si el pronóstico fallaba al guardarse después del cobro, el débito quedaba sin pronóstico en la versión Java | HU-11 | Alta | Corregido con un movimiento de reversión |
| 3 | Carpeta duplicada `MatchPoint-HU01-HU02` en el repositorio | TT-02 | Baja | Corregido |

### Conclusión

Las 95 pruebas JUnit y los 22 casos SQL resultaron aprobados. Se cumple la meta del proyecto para este sprint: **cero descuentos duplicados y cero saldos negativos**, incluso con solicitudes simultáneas y repetidas. Los tres defectos encontrados se corrigieron antes del cierre del sprint.

## Sprint 1

| Historia | Casos | Aprobados | Fallidos | Estado |
|---|---|---|---|---|
| HU-01 Registrar usuario | 7 (P-01-01 a P-01-07) | 7 | 0 | Aprobada |
| HU-03 Crear torneo | 7 (P-03-01 a P-03-07) | 7 | 0 | Aprobada en el Sprint 2 |
| HU-07 Asignar créditos iniciales | 6 (P-07-01 a P-07-06) | 6 | 0 | Aprobada en el Sprint 2 |
| **Total** | **20** | **20** | **0** | **Aprobada** |

Los casos P-03 y P-07 están automatizados en `TorneoServicioTest` y `CreditoServicioTest` con los mismos identificadores.
