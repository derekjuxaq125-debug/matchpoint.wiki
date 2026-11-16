# Documentación del proyecto — MatchPoint

## 1. Descripción

MatchPoint es una plataforma de gestión de torneos, pronósticos y créditos virtuales para Nexo Digital Labs. Al cierre del Sprint 2 permite registrar usuarios, iniciar sesión según el rol, crear torneos y eventos, asignar créditos iniciales, pronosticar con descuento de créditos, cambiar el pronóstico antes del cierre y consultar el saldo verificado contra el libro de movimientos.

## 2. Equipo

| Integrante | Rol Scrum | Rol técnico |
|---|---|---|
| Santiago Rondón | Product Owner | Líder / Analista |
| Johan Camilo Moreno Gómez | Scrum Master | Desarrollo / QA |
| Julian | Developer | Arquitecto / Backend |

## 3. Tecnologías

| Componente | Tecnología |
|---|---|
| Versión de escritorio | Java 17, Swing, Maven y JUnit 5 (NetBeans) |
| Versión web | Vite y JavaScript con `@supabase/supabase-js` |
| Base de datos | Supabase (PostgreSQL 17), funciones PL/pgSQL y RLS |
| Despliegue | Vercel para la web y Supabase para los datos |
| Control de versiones | Git y GitHub, con una rama por historia y revisión entre pares |
| Gestión del trabajo | Trello (tablero MatchPoint · Equipo 1) |

## 4. Arquitectura y patrones

```
Escritorio:  ui (Swing) ──► servicio (reglas) ──► repositorio (interfaces) ──► archivos / memoria
Web:         vistas (JS) ──► api.js rpc() ──► funciones RPC en Supabase ──► tablas con RLS
```

- **Paquetes Java:** `modelo` (records y enums), `servicio` (reglas de cada historia), `repositorio` (interfaces e implementaciones) y `ui` (pantallas). La clase `Aplicacion` construye y conecta todos los componentes.
- **Web:** cada historia es una vista en `web/src/vistas/`; las reglas de negocio residen en la base de datos, de modo que no pueden omitirse desde el navegador.
- **Patrones (TT-04):** Repository, Strategy (`CobroPronostico`, `ModalidadPronostico`) y Facade (`Aplicacion`, `api.js`). El detalle está en `docs/TT-04-patrones-diseno.md`.

## 5. Modelo de datos

| Tabla | Campos | Reglas |
|---|---|---|
| usuarios | identificacion (PK), nombre, rol, clave_hash, creado | De 5 a 15 caracteres alfanuméricos, única sin distinguir mayúsculas; contraseña con bcrypt |
| sesiones | token, usuario_id, creada, expira | Vigencia de 8 horas |
| torneos | id, nombre (único), deporte, fecha_inicio, fecha_fin, creado_por | La fecha de fin no es anterior a la de inicio |
| eventos | id, torneo_id, nombre, inicio, modalidad, opciones[], cierre, costo_creditos | De 2 a 10 opciones; cierre no posterior al inicio; costo mayor que cero |
| pronosticos | id, usuario_id, evento_id, opcion, clave_solicitud, registrado, actualizado | Uno por usuario y evento; clave de solicitud única |
| cuentas_credito | usuario_id, saldo, inicial_asignado | Saldo mayor o igual a cero |
| movimientos | id, operacion, usuario_id, tipo, cantidad, saldo_resultante, origen_tipo, origen_id, clave_idempotencia, justificacion, registrado_por, registrado | No se modifica ni se elimina |

En todo momento se cumple que el saldo de cada usuario es igual a la suma de sus movimientos. El diagrama entidad-relación está en `docs/TT-01-modelo-datos.md`.

## 6. Instalación y ejecución

**Escritorio:** clonar `https://github.com/derekjuxaq125-debug/matchpoint`, abrir el proyecto en NetBeans (*File > Open Project*) y ejecutar `com.matchpoint.cuentas.Main`. Las pruebas se ejecutan con `mvn test`.

**Web en el computador:** `cd web && npm install && npm run dev`, y abrir http://localhost:5173.

**Base de datos nueva:** ejecutar en orden los archivos de `supabase/migrations/` en el *SQL Editor* de Supabase y configurar la URL y la llave pública en `web/.env.local`.

**Publicación:** importar el repositorio en Vercel; el archivo `vercel.json` define la construcción. El procedimiento completo está en `docs/DESPLIEGUE.md`.

## 7. Funcionalidades implementadas

| ID | Funcionalidad | Cómo se usa | Responsable |
|---|---|---|---|
| HU-01 | Registrar usuario | Pantalla de inicio → «Registrarse» | Santiago Rondón |
| HU-02 | Iniciar sesión con rol | Identificación y contraseña; el menú depende del rol | Santiago Rondón |
| HU-03 | Crear torneo | Organizador → Torneos | Johan Camilo Moreno Gómez |
| HU-04 | Registrar evento | Organizador → Eventos | Santiago Rondón |
| HU-05 y HU-06 | Torneos, eventos, opciones y cierre | Participante → Torneos y eventos | Johan Camilo Moreno Gómez |
| HU-07 | Asignar créditos iniciales | Organizador → Créditos iniciales | Julian |
| HU-08 | Consultar saldo | Participante → Mi saldo | Johan Camilo Moreno Gómez |
| HU-09 | Libro de movimientos | Automático en cada operación | Julian |
| HU-10 y HU-11 | Pronosticar con descuento de créditos | Participante → Pronosticar | Santiago Rondón y Julian |
| HU-12 | Cambiar el pronóstico antes del cierre | Participante → Mis pronósticos | Santiago Rondón |
| HU-14 y HU-15 | Sin cobros duplicados ni saldos negativos | Automático (clave de solicitud y bloqueo del saldo) | Julian |
| HU-26 | Acceso solo a datos propios | Automático (sesión y RLS) | Santiago Rondón |

## 8. Supuestos y decisiones

- El registro público solo crea participantes; el organizador (`ORG0001`) y el auditor (`AUD0001`) vienen precargados.
- Las contraseñas se guardan con SHA-256 y sal en la versión de escritorio y con bcrypt en la web; nunca en texto plano.
- Los créditos son virtuales: no tienen valor monetario y no se pueden retirar ni convertir.
- Toda corrección se hace con un movimiento nuevo (ajuste o reversión); ningún movimiento se borra.
- La llave pública de Supabase puede estar en el repositorio porque la seguridad depende de RLS y de las funciones; la llave `service_role` nunca se publica.

## 9. Enlaces

- [Sprint 1 Backlog](Sprint‐1‐Backlog) · [Sprint 2 Backlog](Sprint-2-Backlog) · [Reparto del Sprint 2](Reparto-del-Sprint-2)
- [Resumen de pruebas](Resumen-de-Pruebas) · [Sprint Review](Sprint-Review) · [Retrospectiva](Retrospectiva)
- [Tablero de Trello](https://trello.com/b/gk8V1RAE/matchpoint-equipo-1-nexo-digital-labs)
