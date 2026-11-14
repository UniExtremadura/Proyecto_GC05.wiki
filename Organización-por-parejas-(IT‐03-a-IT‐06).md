# Organización por parejas (IT-03 a IT-06)

El 14/11/2026 repasamos las subtareas de las iteraciones 3, 4, 5 y 6 para que sigan la misma forma de trabajar que ya usamos en las dos primeras: cada historia la hacen como mucho dos personas y todas las subtareas son de programar. El porqué de esta forma de trabajar está en [Organización por parejas (IT-01)](Organización-por-parejas-(IT‐01)) y [Organización por parejas (IT-02)](Organización-por-parejas-(IT‐02)). En esta página contamos qué hemos cambiado en el resto de iteraciones.

## Por qué hacía falta

Estas cuatro iteraciones seguían con la planificación del principio: cada historia tenía una subtarea por rol (validar, hacer el seguimiento, diseñar, probar y programar). Aparte de hacernos depender unos de otros, había otro problema: **las subtareas sumaban más horas de las que tiene cada historia en ProjectLibre**. Por ejemplo, la US-009 tiene 10 h, pero sus subtareas sumaban 14,5 h.

| Iteración | Horas de las historias (ProjectLibre) | Lo que sumaban las subtareas antes |
|---|---|---|
| IT-03 | 31 h | 48 h |
| IT-04 | 35 h | 56 h |
| IT-05 | 34 h | 53 h |
| IT-06 | 18 h | 29 h |

Como las horas de la planificación hay que respetarlas tal cual, había que dejar solo lo que de verdad es programar.

## Qué subtareas hemos quitado

Hemos borrado 52 subtareas. Ninguna estaba empezada ni tenía horas registradas.

| Tipo | Por qué sobraba |
|---|---|
| Validar (Product Owner) | Las historias se validan en la revisión del sprint, igual que en IT-01 e IT-02 |
| Seguimiento (Scrum Master) | Cada pareja se organiza sola, y el seguimiento se hace en el daily |
| Diseñar (Tech Lead) | No es código. Cada uno decide el diseño de su parte mientras la programa |
| Probar (DevOps/QA) | Las pruebas se hacen al final de la iteración y son automáticas |
| "Programar..." genéricas | Repetían lo que ya hacen las subtareas concretas (la API, la pantalla...) y sus horas no cabían en la historia |

Las subtareas borradas son:

- **IT-03:** SCRUM-50, 53, 54, 55, 56, 106, 108, 110, 111, 112, 115, 116 y 117
- **IT-04:** SCRUM-58, 59, 61, 63, 65, 66, 67, 68, 118, 120, 121, 123, 124, 125, 126, 128, 129 y 133
- **IT-05:** SCRUM-69, 71, 72, 74, 75, 135, 136, 139, 141, 142, 144 y 146
- **IT-06:** SCRUM-78, 79, 81, 82, 147, 148, 150, 152 y 155

La US-007 (login con Microsoft) también se ha quitado del proyecto, pero era de la iteración 2, así que no cambia nada de lo que se cuenta aquí.

## Horas

Al quitar esas subtareas, las que quedan suman **exactamente** las horas de cada historia. No ha hecho falta tocar ninguna hora: las iteraciones siguen teniendo 31, 35, 34 y 18 h, 118 h en total.

Así queda cada persona:

| | IT-03 | IT-04 | IT-05 | IT-06 | Total | Máximo por semana |
|---|---|---|---|---|---|---|
| Luis | 3,5 h | 4,5 h | 4 h | 2 h | 14 h | 5 h |
| Marcos | 3,5 h | 4 h | 4,5 h | 2 h | 14 h | 5 h |
| Raúl | 8 h | 9 h | 8,5 h | 4,5 h | 30 h | 10 h |
| Ángel | 8 h | 9 h | 8,5 h | 5 h | 30,5 h | 10 h |
| Samuel | 8 h | 8,5 h | 8,5 h | 4,5 h | 29,5 h | 10 h |
| **Total** | **31 h** | **35 h** | **34 h** | **18 h** | **118 h** | |

Nadie pasa de las horas que tiene para historias cada semana (ver [Coste de Producción](Coste-de-Producción)). Y si a estas horas se les suman las de IT-01 e IT-02, salen los totales de cada persona en ProjectLibre.

## Quién hace qué

Hemos mantenido quién hacía cada parte, porque las horas de cada uno ya cuadraban con la planificación. A diferencia de IT-01 e IT-02, aquí las parejas no son siempre las mismas, pero se cumple lo importante: **ninguna historia la hacen más de dos personas** y todos programamos.

| It. | Historia | Quién hace qué |
|---|---|---|
| IT-03 | US-009 Búsqueda (10 h) | Samuel hace la pantalla de búsqueda (SCRUM-51, 4 h, ya empezada) y Raúl la API de búsqueda y filtros (SCRUM-107, 6 h) |
| | US-010 Gestionar un hallazgo (10 h) | Ángel hace los estados del hallazgo y la API (SCRUM-114, 8 h) y Raúl la pantalla de mis hallazgos (SCRUM-113, 2 h) |
| | US-013 Aviso de pérdida (7 h) | Luis hace el formulario (SCRUM-52, 3,5 h) y Marcos la API y la tabla de avisos (SCRUM-109, 3,5 h) |
| | US-014 Feed de avisos (4 h) | Samuel hace la API y la pantalla (SCRUM-57, 4 h) |
| IT-04 | US-015 Buscar avisos (4 h) | Raúl hace la búsqueda y los filtros (SCRUM-119, 4 h) |
| | US-016 Editar un aviso (6 h) | Luis hace la pantalla (SCRUM-60, 4,5 h) y Raúl la API y los permisos (SCRUM-122, 1,5 h) |
| | US-017 Cerrar un aviso (3 h) | Samuel hace la API y el botón (SCRUM-62, 3 h) |
| | US-018 Solicitar la recuperación (8 h) | Samuel hace la API y la tabla de solicitudes (SCRUM-64, 5,5 h) y Raúl el formulario (SCRUM-127, 2,5 h) |
| | US-019 Estado de una solicitud (5 h) | Ángel hace la API (SCRUM-131, 4 h) y Raúl la pantalla de mis solicitudes (SCRUM-130, 1 h) |
| | US-023 Facultades y categorías (9 h) | Ángel hace el modelo y la API (SCRUM-134, 5 h) y Marcos las pantallas de administración (SCRUM-132, 4 h) |
| IT-05 | US-011 Revisar solicitudes (12 h) | Raúl hace la API de revisión (SCRUM-145, 8,5 h) y Samuel el panel para Conserjería (SCRUM-76, 3,5 h) |
| | US-020 Notificar la decisión (6 h) | Samuel hace el envío de la notificación (SCRUM-70, 5 h) y Ángel configura el correo (SCRUM-137, 1 h) |
| | US-024 Cuentas y roles (8 h) | Marcos hace las pantallas (SCRUM-138, 4,5 h) y Ángel la API y los permisos por rol (SCRUM-140, 3,5 h) |
| | US-025 Asignar Conserjes (8 h) | Luis hace la pantalla (SCRUM-73, 4 h) y Ángel la API (SCRUM-143, 4 h) |
| IT-06 | US-021 Historial de recuperación (7 h) | Ángel hace la API (SCRUM-149, 5 h) y Luis la pantalla (SCRUM-77, 2 h) |
| | US-022 Reportar una publicación (5 h) | Samuel hace los reportes, la API y la moderación (SCRUM-80, 4,5 h) y Raúl el botón de reportar (SCRUM-151, 0,5 h) |
| | US-026 Auditoría (6 h) | Raúl hace el registro de auditoría y la API (SCRUM-154, 4 h) y Marcos la pantalla (SCRUM-153, 2 h) |

## A quién está asignada cada historia en Jira

Cada historia está asignada a **la persona que más horas tiene en ella**. Casi todas ya lo estaban; solo han cambiado tres:

| Historia | Antes | Ahora | Por qué |
|---|---|---|---|
| US-010 Gestionar un hallazgo | Raúl | Ángel | Ángel tiene 8 h y Raúl 2 h |
| US-023 Facultades y categorías | Marcos | Ángel | Ángel tiene 5 h y Marcos 4 h |
| US-026 Auditoría | Marcos | Raúl | Raúl tiene 4 h y Marcos 2 h |

En las dos historias en las que hay empate de horas la hemos dejado como estaba: la US-013 sigue en Luis (3,5 h él y 3,5 h Marcos) y la US-025 sigue en Ángel (4 h él y 4 h Luis).

El reparto de [Reparto de requisitos](Reparto-de-requisitos) sigue valiendo para saber quién revisa y mantiene cada épica.

## Títulos sin nombres

También hemos quitado de los títulos de **todas las subtareas del proyecto** (de IT-01 a IT-06) el nombre de la persona o del rol. Por ejemplo, "US-013 · Luis: Formulario de aviso de pérdida (3,5 h)" ahora es "US-013 · Formulario de aviso de pérdida (3,5 h)". Quién hace cada subtarea se ve en la persona asignada en Jira, y así, si algún día cambia, no hay que renombrar nada.

## Lo que se hace al final de cada iteración

Esto no cambia: se hace igual que en IT-01 e IT-02, cada uno con su rol.

| Tarea | Quién | IT-03 | IT-04 | IT-05 | IT-06 |
|---|---|---|---|---|---|
| Pruebas de las funcionalidades (automáticas) | Raúl (DevOps/QA) | SCRUM-187 | SCRUM-189 | SCRUM-191 | SCRUM-193 |
| Integración en develop | Ángel (Tech Lead) | SCRUM-188 | SCRUM-190 | SCRUM-192 | SCRUM-194 |
| Revisión del sprint | Luis (Product Owner) | SCRUM-166 | SCRUM-170 | SCRUM-174 | SCRUM-178 |
| Retrospectiva y planificación | Samuel (Scrum Master) | SCRUM-167 | SCRUM-171 | SCRUM-175 | SCRUM-179 |
