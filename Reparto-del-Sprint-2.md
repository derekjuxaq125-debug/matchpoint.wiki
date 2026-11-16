# Reparto del Sprint 2 — MatchPoint

**Repositorio:** https://github.com/derekjuxaq125-debug/matchpoint

Cada integrante sube **solo sus propios commits, con su cuenta de GitHub**, en la rama de su historia y mediante un Pull Request revisado por otro integrante. Así el historial del repositorio refleja quién desarrolló cada parte.

## 1. Orden de integración

Los commits se integran en este orden porque varios dependen del anterior; por ejemplo, HU-08 usa el libro de movimientos de HU-09 y HU-11 usa el pronóstico de HU-10. Un paso se sube cuando el Pull Request del paso anterior ya está unido a `main`.

| Paso | Integrante | Rama | Commit |
|---|---|---|---|
| 01 | Santiago Rondón | `chore/limpieza-repositorio` | Limpieza: elimina la carpeta duplicada MatchPoint-HU01-HU02 e imágenes repetidas |
| 02 | Julian | `tarea/TT-01-esquema-bd` | TT-01: esquema de base de datos en Supabase con restricciones y RLS |
| 03 | Julian | `feature/HU-09-libro-movimientos` | HU-09: libro de movimientos inmutable con trazabilidad y saldo verificable |
| 04 | Santiago Rondón | `feature/HU-02-web-acceso` | HU-01/HU-02 web: estructura Vite + Supabase, registro e inicio de sesión con menú por rol |
| 05 | Julian | `feature/HU-07-creditos-iniciales` | HU-07: asignar créditos iniciales una sola vez (Java + función en Supabase) |
| 06 | Johan Camilo Moreno Gómez | `feature/HU-03-crear-torneo` | HU-03: crear torneo con nombre único, deporte y fechas válidas (Java + Supabase) |
| 07 | Johan Camilo Moreno Gómez | `feature/HU-03-crear-torneo` | HU-03 web: formulario Crear torneo y lista de torneos del organizador |
| 08 | Santiago Rondón | `feature/HU-10-web-pronosticos` | HU-04/HU-10 web: registrar eventos y pronosticar en eventos abiertos (funciones en Supabase) |
| 09 | Julian | `feature/HU-11-descontar-creditos` | HU-11: verificar saldo y descontar créditos al confirmar el pronóstico, sin saldo negativo |
| 10 | Julian | `feature/HU-14-HU-15-idempotencia-concurrencia` | HU-14/HU-15: solicitudes repetidas sin doble cobro y candado por usuario sobre el saldo |
| 11 | Julian | `feature/HU-07-creditos-iniciales` | HU-07 web: pantalla de asignación de créditos iniciales con confirmación |
| 12 | Johan Camilo Moreno Gómez | `feature/HU-05-HU-06-consultar-torneos` | HU-05/HU-06: listar torneos y eventos con estado, opciones de pronóstico y hora de cierre |
| 13 | Johan Camilo Moreno Gómez | `feature/HU-08-consultar-saldo` | HU-08: consultar saldo y verificar que coincide con la suma de los movimientos |
| 14 | Santiago Rondón | `feature/HU-12-bloquear-cierre` | HU-12: rechazar pronósticos y cambios después del cierre; cambio de opción antes del cierre |
| 15 | Santiago Rondón | `feature/HU-26-datos-propios` | HU-26: cada participante ve y gestiona solo sus participaciones y movimientos |
| 16 | Johan Camilo Moreno Gómez | `tarea/TT-05-pruebas-saldo-concurrencia` | TT-05: pruebas de saldo, idempotencia y concurrencia (JUnit, SQL y script HTTP) |
| 17 | Santiago Rondón | `tarea/TT-04-patrones-diseno` | TT-04: documenta y justifica los patrones Repository, Strategy y Facade |
| 18 | Johan Camilo Moreno Gómez | `tarea/despliegue-vercel-supabase` | Despliegue: configuración de Vercel, guía de Supabase y README del Sprint 2 |
| 19 | Santiago Rondón | `chore/backlog-sprint-2` | Backlog: actualiza estados del Sprint 1 y Sprint 2 a Terminada y enlaza el tablero Trello |

## 2. Resumen por integrante

| Integrante | Rol Scrum | Pasos | Commits |
|---|---|---|---|
| Santiago Rondón | Product Owner | 01, 04, 08, 14, 15, 17 y 19 | 7 |
| Julian | Developer | 02, 03, 05, 09, 10 y 11 | 6 |
| Johan Camilo Moreno Gómez | Scrum Master | 06, 07, 12, 13, 16 y 18 | 6 |

## 3. Flujo de cada Pull Request

1. Actualizar `main` y crear (o retomar) la rama del paso.
2. Copiar los archivos del paso, crear el commit con el mensaje de la tabla y subir la rama.
3. Abrir el Pull Request hacia `main` con la plantilla del repositorio y asignarlo al revisor.
4. El revisor comprueba los criterios de aceptación y que `mvn test` pase; luego aprueba.
5. El Product Owner une el Pull Request y corre `mvn test` en `main` (deben pasar las 95 pruebas).
6. El responsable mueve la tarjeta en Trello y actualiza el estado en el backlog.

## 4. Ciclo de revisión entre pares

| Quien programa | Quien revisa |
|---|---|
| Johan Camilo Moreno Gómez | Santiago Rondón |
| Julian | Johan Camilo Moreno Gómez |
| Santiago Rondón | Julian |
