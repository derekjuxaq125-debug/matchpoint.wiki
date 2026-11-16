# Retrospectiva — MatchPoint

## Sprint 2 · Técnica Starfish

**Herramienta:** Trello, en el mismo tablero del sprint ([MatchPoint · Equipo 1](https://trello.com/b/gk8V1RAE/matchpoint-equipo-1-nexo-digital-labs)), en las listas «Retro» ubicadas a la derecha de «Hecho».
**Facilita:** Johan Camilo Moreno Gómez (Scrum Master) · **Participan:** Santiago Rondón (Product Owner) y Julian (Developer) · **Duración:** 45 minutos

### 1. Técnicas investigadas

| Técnica | Cómo funciona | Cuándo conviene |
|---|---|---|
| **Starfish (estrella de mar)** | Cinco categorías: Empezar a hacer, Dejar de hacer, Seguir haciendo, Hacer más y Hacer menos. | Primera retrospectiva con código de todo el equipo: ofrece más matices que «bien / mal» y conduce directamente a acciones. |
| **Sailboat (velero)** | La isla es la meta, el viento impulsa, las anclas frenan y las rocas representan riesgos. | Alinear al equipo con el objetivo al inicio o a mitad del proyecto. |
| **4L** | Liked, Learned, Lacked y Longed for (me gustó, aprendí, me faltó y deseé). | Cierre de un proyecto o de un ciclo largo. |

**Técnica elegida: Starfish.** Es la primera retrospectiva con código de los tres integrantes y sus cinco categorías convierten las ideas en acciones concretas sin necesidad de explicar una metáfora.

Fuente de consulta: Retrium, *10 retrospective techniques to try with your agile team* — https://www.retrium.com/blog/10-retrospective-techniques-to-try-with-your-agile-team

### 2. Organización del tablero

1. 🟢 Retro · Empezar a hacer
2. 🔴 Retro · Dejar de hacer
3. 🔵 Retro · Seguir haciendo
4. ⬆️ Retro · Hacer más
5. ⬇️ Retro · Hacer menos
6. ✅ Retro · Acuerdos (máximo 3), con responsable y fecha

### 3. Desarrollo de la sesión (45 minutos)

| Minuto | Paso | Actividad |
|---|---|---|
| 0–5 | Apertura | El Scrum Master recuerda la meta del Sprint 2 y la regla de la sesión: se analiza el proceso, no a las personas. |
| 5–15 | Escritura individual | Cada integrante agrega tarjetas en las cinco listas, con al menos una por lista. |
| 15–25 | Lectura y agrupación | Se leen las tarjetas y se unen las que expresan la misma idea. |
| 25–35 | Votación | Cada integrante dispone de tres votos. |
| 35–43 | Acuerdos | Con las tres ideas más votadas se definen acciones con responsable y fecha. |
| 43–45 | Cierre | Cada integrante resume en una palabra la sesión. |

Preguntas orientadoras: ¿qué faltó para entregar con menos presión?, ¿qué se hizo bien y debe repetirse?, ¿qué consumió tiempo sin aportar valor?

### 4. Resultados

| Categoría | Idea | Hecho que la sustenta |
|---|---|---|
| 🟢 Empezar a hacer | Abrir el Pull Request el mismo día en que se crea la rama | El código de HU-03 y HU-07 del Sprint 1 solo se integró en el Sprint 2. |
| 🟢 Empezar a hacer | Acordar los nombres de los datos antes de programar | La modalidad «opción múltiple» tenía un nombre en Java y otro en la base de datos. |
| 🔴 Dejar de hacer | Subir archivos con «Add files via upload» | Los commits de octubre se subieron sin rama propia ni Pull Request. |
| 🔴 Dejar de hacer | Dejar carpetas y archivos duplicados en el repositorio | Permanecieron la carpeta `MatchPoint-HU01-HU02` y dos imágenes repetidas. |
| 🔴 Dejar de hacer | Concentrar el trabajo al final del sprint | La mayor parte del código se desarrolló el 16 de noviembre. |
| 🔵 Seguir haciendo | Definir puntos de enlace entre historias | La interfaz `CobroPronostico` permitió desarrollar HU-10 y HU-11 por separado. |
| 🔵 Seguir haciendo | Probar cada historia contra sus criterios de aceptación | El sprint cerró con 95 pruebas JUnit y 22 casos SQL aprobados. |
| 🔵 Seguir haciendo | Mantener una rama por historia | Cada historia del Sprint 2 tiene su rama con el identificador en el nombre (TT-02). |
| ⬆️ Hacer más | Pruebas automáticas de concurrencia | TT-05 detectó un débito que podía quedar sin pronóstico; se corrigió con una reversión. |
| ⬆️ Hacer más | Documentar en la wiki los resultados reales | Las páginas del Sprint 1 quedaron incompletas hasta el cierre del Sprint 2. |
| ⬇️ Hacer menos | Agrupar varias historias en un solo commit | Un único commit integró HU-01, HU-02, HU-04 y HU-10. |
| ⬇️ Hacer menos | Modificar archivos de otro integrante sin coordinarlo | `Aplicacion.java` y `PronosticoServicio.java` fueron modificados por tres personas. |

### 5. Acuerdos para el Sprint 3

| N.º | Acción | Responsable | Fecha |
|---|---|---|---|
| 1 | Cada Pull Request lo revisa otro integrante (Santiago revisa a Johan, Johan a Julian y Julian a Santiago). | Todo el equipo | Desde el primer Pull Request del Sprint 3 |
| 2 | Actualizar la wiki y Trello al terminar cada historia. | Responsable de cada historia; verifica el Product Owner | El mismo día en que se une cada Pull Request |
| 3 | Definir el reparto y la fecha del video del Review desde el primer día. | Johan Camilo Moreno Gómez (Scrum Master) | Primer día del Sprint 3 |

### 6. Revisión de los acuerdos del Canvas de Equipo

| Acuerdo | Cumplimiento | Observación |
|---|---|---|
| Reuniones semanales de seguimiento | Cumplido | Planeación el 14 de noviembre y cierre el 17 de noviembre |
| Dedicación de 6 a 8 horas semanales por integrante | Parcial | El trabajo se concentró al final del sprint |
| Git: ramas por funcionalidad y revisión entre pares | Cumplido | Una rama por historia y ciclo de revisión fijo |
| Decisiones por consenso o votación | Cumplido | Longitudes máximas, máximo de créditos, costo por evento y cambio de pronósticos |

### 7. Seguimiento

En la planeación del Sprint 3, el Scrum Master verifica el cumplimiento de estos acuerdos antes de abrir la siguiente retrospectiva.

## Sprint 1

| Categoría | Conclusión |
|---|---|
| Aspecto positivo | HU-01, HU-03 y HU-07 quedaron definidas con mockup y revisión INVEST. |
| Aspecto por mejorar | No se creó el tablero y el código de HU-03 y HU-07 no se alcanzó a integrar. |
| Acción | Crear el tablero (TT-03) y ordenar el Sprint 2 por dependencias. Cumplida. |
