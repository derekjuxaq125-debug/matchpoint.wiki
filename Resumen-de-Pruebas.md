# Resumen de pruebas — Sprint 1

**Fecha de ejecución:** [completar]
**Responsable de pruebas:** [completar]
**Entorno:** [navegador o sistema, versión de la aplicación]

## Resultado general

| Historia | Casos | Aprobados | Fallidos | Estado |
|---|---|---|---|---|
| HU-01 Registrar usuario | 7 | | | |
| HU-03 Crear torneo | 7 | | | |
| HU-07 Asignar créditos iniciales | 6 | | | |
| **Total** | **20** | | | |

## HU-01 — Registrar usuario

| ID | Caso | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|
| P-01-01 | Registro con datos válidos | Se crea la cuenta y se muestra confirmación | | Pendiente |
| P-01-02 | Identificación ya registrada | Mensaje "La identificación ya está registrada"; no se crea cuenta | | Pendiente |
| P-01-03 | Campo obligatorio vacío | Indica cuál campo falta; no se guarda | | Pendiente |
| P-01-04 | Contraseña de 7 caracteres | Se rechaza e indica el motivo | | Pendiente |
| P-01-05 | Identificación con espacios o fuera de 5 a 15 caracteres | Se rechaza; no se guarda | | Pendiente |
| P-01-06 | Revisar la contraseña en la base de datos | Aparece cifrada, no en texto plano | | Pendiente |
| P-01-07 | Error al guardar | Se notifica y no queda un registro incompleto | | Pendiente |

## HU-03 — Crear torneo

| ID | Caso | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|
| P-03-01 | Datos válidos | Se guarda, se confirma y aparece en la lista | | Pendiente |
| P-03-02 | Fecha de fin anterior a la de inicio | Mensaje "La fecha de fin no puede ser anterior a la de inicio" | | Pendiente |
| P-03-03 | Fecha de inicio igual a la de fin | Se permite la creación | | Pendiente |
| P-03-04 | Fecha de inicio anterior a la actual | Se rechaza con mensaje claro | | Pendiente |
| P-03-05 | Nombre de torneo repetido | Se rechaza e informa que el nombre ya está en uso | | Pendiente |
| P-03-06 | Campo obligatorio vacío | Indica cuál falta; no se guarda | | Pendiente |
| P-03-07 | Botón Cancelar | No se guarda nada y vuelve a la lista | | Pendiente |

## HU-07 — Asignar créditos iniciales

| ID | Caso | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|
| P-07-01 | Cantidad válida y confirmar | Se registra el saldo y se muestra en la cuenta del usuario | | Pendiente |
| P-07-02 | Cantidad cero, negativa, vacía o no numérica | Se rechaza con mensaje claro; no se registra | | Pendiente |
| P-07-03 | Usuario con saldo inicial ya asignado | Se rechaza; el saldo no cambia | | Pendiente |
| P-07-04 | Elegir "No" en el diálogo de confirmación | No se registra y se mantienen los datos del formulario | | Pendiente |
| P-07-05 | Error al guardar | Se notifica y el saldo no se modifica | | Pendiente |
| P-07-06 | Cantidad mayor al máximo definido | Se rechaza (solo si el equipo definió un máximo) | | Pendiente |

## Defectos encontrados

| N.º | Descripción | Historia | Gravedad | Estado |
|---|---|---|---|---|
| | | | | |

## Conclusión
[Resumen en 2 o 3 líneas: cuántos casos pasaron, qué falló y qué se corrigió.]