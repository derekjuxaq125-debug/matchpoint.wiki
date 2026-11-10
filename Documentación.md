# Documentación del proyecto — MatchPoint

## 1. Descripción
MatchPoint es una plataforma de gestión de torneos, pronósticos y créditos virtuales. El Sprint 1 entrega las funciones base: registrar usuarios, crear torneos y asignar el saldo inicial de créditos.

## 2. Tecnologías
| Componente | Tecnología |
|---|---|
| Lenguaje | [completar] |
| Base de datos | [completar] |
| Control de versiones | Git y GitHub |
| Gestión del trabajo | GitHub Projects |

## 3. Arquitectura y patrones
- Estructura del proyecto: [capas o paquetes, completar].
- Patrones de diseño aplicados y su justificación: [completar o escribir "No se aplicaron en este sprint"].

## 4. Modelo de datos
| Tabla | Campos |
|---|---|
| usuarios | identificación (única), nombre, contraseña cifrada, rol |
| torneos | id, nombre (único), deporte, fecha de inicio, fecha de fin |
| saldos | usuario, cantidad, fecha de asignación |

Ajusta esta tabla a los nombres reales de tu base de datos.

## 5. Instalación y ejecución
1. Clonar el repositorio: `git clone [URL del repositorio de código]`
2. Crear la base de datos con el script [nombre del archivo].
3. Configurar la conexión en [archivo de configuración].
4. Ejecutar la aplicación: [comando o pasos].

## 6. Funcionalidades implementadas
| ID | Funcionalidad | Cómo se usa | Responsable |
|---|---|---|---|
| HU-01 | Registrar usuario | Opción "Registrarse": se ingresan identificación, nombre y contraseña. | Santiago |
| HU-03 | Crear torneo | Opción "Crear torneo": se ingresan nombre, deporte y fechas. | Camilo |
| HU-07 | Asignar créditos iniciales | Opción "Asignar créditos": se elige un usuario y una cantidad. | Julian |

## 7. Supuestos y decisiones
- El organizador es una cuenta precargada; el inicio de sesión con rol (HU-02) queda para el Sprint 2.
- La contraseña se guarda cifrada, nunca en texto plano.
- El saldo inicial se guarda de forma que luego pueda registrarse como primer movimiento del libro (HU-09).

## 8. Enlaces
- [Sprint 1 Backlog](Sprint‐1‐Backlog)
- [Seguimiento Sprint 1](Seguimiento-Sprint-1)
- [Resumen de pruebas](Resumen-de-pruebas)
- [Sprint Review](Sprint-Review)
- [Retrospectiva](Retrospectiva)