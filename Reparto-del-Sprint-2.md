# Reparto del Sprint 2 — MatchPoint

**Repositorio:** https://github.com/derekjuxaq125-debug/matchpoint

Cada integrante sube **solo sus propios commits, con su cuenta de GitHub**, en la rama de su historia y mediante un Pull Request revisado por otro integrante. Así el historial del repositorio refleja quién desarrolló cada parte.

## 1. Integración en el repositorio

Cada integrante integró su bloque completo de historias, en este orden: primero Derek Julián Acuña López, luego Santiago Rondón y por último Johan Camilo Moreno Gómez. Dentro de cada bloque los Pull Requests se unieron a `main` uno tras otro, de modo que el proyecto compila y sus pruebas pasan después de cada unión.

| Pull Request | Integrante | Rama | Commit |
|---|---|---|---|
| [#8](https://github.com/derekjuxaq125-debug/matchpoint/pull/8) | Derek Julián Acuña López | `tarea/TT-01-esquema-bd` | TT-01: esquema de base de datos en Supabase con restricciones y RLS |
| [#9](https://github.com/derekjuxaq125-debug/matchpoint/pull/9) | Derek Julián Acuña López | `feature/HU-09-libro-movimientos` | HU-09: libro de movimientos inmutable con trazabilidad y saldo verificable |
| [#10](https://github.com/derekjuxaq125-debug/matchpoint/pull/10) | Derek Julián Acuña López | `feature/HU-07-creditos-iniciales` | HU-07: asignar créditos iniciales una sola vez (Java + función en Supabase) |
| [#11](https://github.com/derekjuxaq125-debug/matchpoint/pull/11) | Derek Julián Acuña López | `feature/HU-11-descontar-creditos` | HU-11: verificar saldo y descontar créditos al confirmar el pronóstico, sin saldo negativo |
| [#12](https://github.com/derekjuxaq125-debug/matchpoint/pull/12) | Derek Julián Acuña López | `feature/HU-14-HU-15-idempotencia-concurrencia` | HU-14/HU-15: solicitudes repetidas sin doble cobro y candado por usuario sobre el saldo |
| [#13](https://github.com/derekjuxaq125-debug/matchpoint/pull/13) | Derek Julián Acuña López | `feature/HU-07-web-creditos` | HU-07 web: pantalla de asignación de créditos iniciales con confirmación |
| [#14](https://github.com/derekjuxaq125-debug/matchpoint/pull/14) | Santiago Rondón | `chore/limpieza-repositorio` | Limpieza: elimina las carpetas duplicadas MatchPoint-HU01-HU02 y MatchPoint-HU03 e imágenes repetidas |
| [#15](https://github.com/derekjuxaq125-debug/matchpoint/pull/15) | Santiago Rondón | `feature/HU-01-HU-02-web-acceso` | HU-01/HU-02 web: estructura Vite + Supabase, registro e inicio de sesión con menú por rol |
| [#16](https://github.com/derekjuxaq125-debug/matchpoint/pull/16) | Santiago Rondón | `feature/HU-04-HU-10-web-pronosticos` | HU-04/HU-10 web: registrar eventos y pronosticar en eventos abiertos (funciones en Supabase) |
| [#17](https://github.com/derekjuxaq125-debug/matchpoint/pull/17) | Santiago Rondón | `feature/HU-12-bloquear-cierre` | HU-12: rechazar pronósticos y cambios después del cierre; cambio de opción antes del cierre |
| [#18](https://github.com/derekjuxaq125-debug/matchpoint/pull/18) | Santiago Rondón | `feature/HU-26-datos-propios` | HU-26: cada participante ve y gestiona solo sus participaciones y movimientos |
| [#19](https://github.com/derekjuxaq125-debug/matchpoint/pull/19) | Santiago Rondón | `tarea/TT-04-patrones-diseno` | TT-04: documenta y justifica los patrones Repository, Strategy y Facade |
| [#20](https://github.com/derekjuxaq125-debug/matchpoint/pull/20) | Santiago Rondón | `chore/backlog-sprint-2` | Backlog: actualiza estados del Sprint 1 y Sprint 2 a Terminada y enlaza el tablero Trello |
| [#21](https://github.com/derekjuxaq125-debug/matchpoint/pull/21) | Johan Camilo Moreno Gómez | `feature/HU-03-crear-torneo-sprint-2` | HU-03: crear torneo con nombre único, deporte y fechas válidas (Java + Supabase) |
| [#22](https://github.com/derekjuxaq125-debug/matchpoint/pull/22) | Johan Camilo Moreno Gómez | `feature/HU-03-web-torneos` | HU-03 web: formulario Crear torneo y lista de torneos del organizador |
| [#23](https://github.com/derekjuxaq125-debug/matchpoint/pull/23) | Johan Camilo Moreno Gómez | `feature/HU-05-HU-06-consultar-torneos` | HU-05/HU-06: listar torneos y eventos con estado, opciones de pronóstico y hora de cierre |
| [#24](https://github.com/derekjuxaq125-debug/matchpoint/pull/24) | Johan Camilo Moreno Gómez | `feature/HU-08-consultar-saldo` | HU-08: consultar saldo y verificar que coincide con la suma de los movimientos |
| [#25](https://github.com/derekjuxaq125-debug/matchpoint/pull/25) | Johan Camilo Moreno Gómez | `tarea/TT-05-pruebas-saldo-concurrencia` | TT-05: pruebas de saldo, idempotencia y concurrencia (JUnit, SQL y script HTTP) |
| [#26](https://github.com/derekjuxaq125-debug/matchpoint/pull/26) | Johan Camilo Moreno Gómez | `tarea/despliegue-vercel-supabase` | Despliegue: configuración de Vercel, guía de Supabase y README del Sprint 2 |
| [#27](https://github.com/derekjuxaq125-debug/matchpoint/pull/27) | Johan Camilo Moreno Gómez | `fix/vercel-root-web` | Despliegue: mueve la configuración de Vercel a web/vercel.json |

## 2. Resumen por integrante

| Integrante | Rol Scrum | Pull Requests | Commits |
|---|---|---|---|
| Santiago Rondón | Product Owner | #14 a #20 | 7 |
| Derek Julián Acuña López | Developer | #8 a #13 | 6 |
| Johan Camilo Moreno Gómez | Scrum Master | #21 a #27 | 7 |

## 3. Flujo de cada Pull Request

1. Actualizar `main` y crear la rama de la historia.
2. Crear el commit con el mensaje de la tabla y subir la rama con la cuenta propia de GitHub.
3. Abrir el Pull Request hacia `main` con la plantilla del repositorio y asignarlo al revisor.
4. El revisor comprueba los criterios de aceptación y que `mvn test` pase; luego aprueba.
5. El Product Owner une el Pull Request y corre `mvn test` en `main` (deben pasar las 95 pruebas).
6. El responsable mueve la tarjeta en Trello y actualiza el estado en el backlog.

## 4. Ciclo de revisión entre pares

| Quien programa | Quien revisa |
|---|---|
| Johan Camilo Moreno Gómez | Santiago Rondón |
| Derek Julián Acuña López | Johan Camilo Moreno Gómez |
| Santiago Rondón | Derek Julián Acuña López |
