# MatchPoint — Wiki del proyecto

**Cliente:** Nexo Digital Labs
**Equipo:** Equipo 1

Para las comunidades deportivas y los organizadores de competencias que hoy administran torneos, pronósticos y créditos con hojas de cálculo y registros manuales, MatchPoint es una plataforma que centraliza la gestión de torneos, el registro de pronósticos y el control de créditos virtuales no monetarios. Cada movimiento de créditos queda en un libro que no se puede modificar ni borrar, las solicitudes repetidas u operaciones simultáneas no generan descuentos duplicados y cada saldo puede verificarse a partir de su historial.

## Contenido de la wiki

| Página | Descripción |
|---|---|
| [Mapa de historias de usuario](Mapa-de-historias-de-usuario) | Recorrido del usuario, personas, épicas y las 26 historias de usuario distribuidas en 3 sprints. |
| [Backlog](Backlog) | Lista priorizada de las historias HU-01 a HU-26, con estimación, criterios de aceptación, sprint, responsable y estado. |
| [Sprint 1 Backlog](Sprint‐1‐Backlog) | Historias del Sprint 1 con detalle, mockups y revisión INVEST. |
| [Sprint 2 Backlog](Sprint-2-Backlog) | Reparto, responsables, revisores, archivos, ramas, entregables y criterios del Sprint 2. |
| [Reparto del Sprint 2](Reparto-del-Sprint-2) | Orden de integración de los commits de cada integrante y ciclo de revisión. |
| [Sprint Review](Sprint-Review) | Agenda de la presentación del Sprint 2 y resultado por historia. |
| [Retrospectiva](Retrospectiva) | Retrospectiva Starfish del Sprint 2 y acuerdos para el Sprint 3. |
| [Canvas de Equipo](Canvas-de-Equipo) | Propósito, metas, roles, valores y reglas de trabajo del equipo. |
| [Documentación](Documentación) | Arquitectura, modelo de datos, instalación y funcionalidades implementadas. |
| [Resumen de pruebas](Resumen-de-Pruebas) | Casos de prueba por historia y resultados de los Sprints 1 y 2. |

## Equipo

| Integrante | Rol Scrum | Rol técnico |
|---|---|---|
| Santiago Rondón | Product Owner | Líder / Analista |
| Johan Camilo Moreno Gómez | Scrum Master | Desarrollo / QA |
| Derek Julián Acuña López | Developer | Arquitecto / Backend |

- **Product Owner:** prioriza el backlog, acuerda los criterios de aceptación con Nexo Digital Labs, integra los Pull Requests y publica la entrega.
- **Scrum Master:** facilita las ceremonias (planeación, review y retrospectiva), mantiene el tablero actualizado y remueve impedimentos.
- **Developer:** construye y prueba las historias. Los tres integrantes desarrollan historias y cada Pull Request lo revisa otro integrante.

## Objetivos del proyecto

- Entregar un MVP funcional de MatchPoint en el semestre.
- Aplicar y justificar 3 o más patrones de diseño.
- Lograr cero descuentos duplicados y cero saldos negativos, comprobado con pruebas.
- Documentar las decisiones de arquitectura y diseño.

## Organización por sprints

| Sprint | Enfoque | Historias | Puntos | Estado |
|---|---|---|---|---|
| Sprint 1 | Fundamentos mínimos | HU-01, HU-03, HU-07, TT-01, TT-02, TT-03 | 17 | Terminado |
| Sprint 2 | Acceso, eventos, pronósticos y créditos seguros | HU-02, HU-04, HU-05, HU-06, HU-08, HU-09, HU-10, HU-11, HU-12, HU-14, HU-15, HU-26, TT-04, TT-05 | 64 | Terminado |
| Sprint 3 | Resultados, liquidación y auditoría | HU-13, HU-16 a HU-25, TT-06 | 58 | Planeado |

Los sprints se reorganizaron por dependencias en el Plan de trabajo del 14 de noviembre de 2026.

## Tecnología

Java 17, Swing, Maven y JUnit 5 para la versión de escritorio; Vite, JavaScript, Supabase (PostgreSQL) y Vercel para la versión web.

## Enlaces

| Recurso | URL |
|---|---|
| Código fuente | https://github.com/derekjuxaq125-debug/matchpoint |
| Aplicación web desplegada | https://matchpoint-navy-alpha.vercel.app |
| Tablero de Trello (sprint y retrospectiva Starfish) | https://trello.com/b/gk8V1RAE/matchpoint-equipo-1-nexo-digital-labs |

## Videos de sustentación del Sprint 2

Cada integrante explica en un video individual las historias de usuario que desarrolló.

| Integrante | Historias que explica | Video |
|---|---|---|
| Santiago Rondón | HU-01/HU-02 web, HU-04/HU-10 web, HU-12, HU-26, TT-04 | https://youtu.be/CQI4LN3VskQ |
| Derek Julián Acuña López | TT-01, HU-09, HU-07, HU-11, HU-14/HU-15 | Enlace pendiente de publicación |
| Johan Camilo Moreno Gómez | HU-03, HU-05/HU-06, HU-08, TT-05, despliegue | [MatchPoint Sprint 1-2](https://youtu.be/usgulEp3T8g) |
