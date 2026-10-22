# Informe de la práctica de Jira

**Proyecto en Jira:** [GC05-GPS26](https://alumnos-team-kjmp6man.atlassian.net/jira/software/projects/SCRUM/boards/1)

## 1. Qué había que hacer

En esta práctica teníamos que pasar a Jira la planificación que hicimos en la primera entrega. No se trata de empezar a programar, sino de dejar en la herramienta el backlog, las épicas, los sprints y el reparto del trabajo, para poder seguir el progreso del proyecto a partir de ahora.

## 2. Proceso que hemos seguido

**Organización y proyecto.** Creamos la organización y el proyecto con el nombre GC05-GPS26, usando la plantilla Scrum en modo "gestionado por el equipo". Después invitamos al resto del grupo, así que los cinco tenemos acceso al tablero. Raúl Rosado figura como administrador del proyecto.

**Épicas.** Creamos una épica por cada una de las cinco que tenemos definidas en la Wiki (EP-001 a EP-005). En cada una pusimos su descripción y sus datos de planificación: objetivos, alcance e indicador relacionados, prioridad, estimación, incertidumbre, predecesoras y las iteraciones en las que está prevista.

**Historias de usuario.** Metimos las 25 historias (de US-001 a US-026) y colgamos cada una de su épica. Cada historia lleva:

- El código y el nombre en el título, por ejemplo "US-001 — Registro de usuarios".
- La descripción en formato "Como… quiero… para…".
- Sus criterios de aceptación y el apartado de verificación y restricciones, tal cual están en la Wiki.
- La prioridad. Pasamos MoSCoW a las prioridades de Jira: Must es Alta, Should es Media y Could es Baja.
- Etiquetas con la prioridad MoSCoW y la iteración (por ejemplo `Must` e `IT-01`), para poder filtrar rápido.
- La estimación en horas-persona, en el campo de estimación de Jira.

**Precedencias.** Las dependencias entre historias las pusimos con enlaces de tipo "bloquea" de Jira. Si una historia necesita que otra esté hecha antes, la primera aparece como bloqueada por la segunda. Se ven al final de cada historia, en el apartado "Actividades vinculadas". En total son 40 enlaces y salen directamente de las predecesoras de cada historia en la Wiki.

**Sprints.** Creamos un sprint por iteración, de IT-01 a IT-06. Cada uno dura una semana, de lunes a viernes, igual que en la planificación de ProjectLibre:

| Sprint | Fechas | Historias | Horas (h-p) |
|---|---|---|---|
| IT-01 | 26/10 – 30/10 | US-001, US-002, US-003, US-005 | 25 |
| IT-02 | 02/11 – 06/11 | US-004, US-006, US-007, US-008 | 35 |
| IT-03 | 09/11 – 13/11 | US-009, US-010, US-013, US-014 | 31 |
| IT-04 | 16/11 – 20/11 | US-015, US-016, US-017, US-018, US-019, US-023 | 35 |
| IT-05 | 23/11 – 27/11 | US-011, US-020, US-024, US-025 | 34 |
| IT-06 | 30/11 – 04/12 | US-021, US-022, US-026 | 18 |
| **Total** | | **25 historias** | **178** |

**Subtareas.** El desglose de cada historia en tareas de implementación lo dejamos para la siguiente fase del proyecto, que es cuando toca hacer el trabajo.

## 3. Cómo nos hemos repartido el trabajo

Primero el Product Owner cargó el backlog en Jira a partir de lo que ya teníamos en la Wiki, para que todo partiera de la misma base. Luego dimos a cada persona una épica, y es ella la responsable de revisar y mantener en Jira esa épica y sus historias. El detalle está en la página [Reparto de requisitos](Reparto-de-requisitos).

| Responsable | Rol | Épica | Historias | Horas (h-p) |
|---|---|---|---|---|
| Ángel Parra | Tech Lead | EP-001 | 7 | 46 |
| Raúl Rosado | DevOps/QA | EP-002 | 4 | 46 |
| Luis Caballero | Product Owner | EP-003 | 5 | 24 |
| Samuel Gomes | Scrum Master | EP-004 | 5 | 31 |
| Marcos Escribano | Developer | EP-005 | 4 | 31 |

## 4. Análisis de la asignación con los informes de Jira

> [Captura: vista Resumen de Jira, gráfico de carga de trabajo por persona]

> [Captura: Backlog con los sprints IT-01 a IT-06 desplegados y el total de cada uno]

> [Captura: Cronograma con las cinco épicas]

**Carga por sprint.** Según el backlog de Jira, ningún sprint pasa de 35 h-p. Como el equipo tiene una capacidad de 40 h-p por semana, siempre queda algo de margen. Los sprints más cargados son IT-02 e IT-04, con 35 h-p, que es el 87,5 % de la capacidad. IT-06 se queda en 18 h-p a propósito: esa semana la queremos usar también para integrar, hacer pruebas globales, preparar datos de demostración y terminar la documentación.

**Carga por responsable.** Las cifras no son iguales para todos, y es normal. Ángel y Raúl llevan las dos épicas más grandes (46 h-p cada una), y son también los que tienen más horas disponibles a la semana (10 h). Luis y Marcos tienen 5 h por semana y llevan épicas más pequeñas (24 y 31 h-p). Además, ser responsable de una épica no significa hacer solo esas horas: según la planificación, el trabajo de cada historia se reparte entre los cinco roles.

**Cómo se mueve el trabajo en el tiempo.** Mirando qué historias caen en cada sprint, se ve que la responsabilidad va pasando de una persona a otra. IT-01 es entero de Ángel (la base de cuentas y login), en IT-02 e IT-03 entra Raúl con los hallazgos, en IT-04 se juntan Luis, Samuel y Marcos, y las dos últimas semanas son sobre todo de Samuel y Marcos, más la US-011 de Raúl. Esto sale de las precedencias: primero tiene que existir la cuenta, luego los hallazgos, y al final las solicitudes y la administración.

**Prioridades.** De las 25 historias, 12 son Must (93 h-p), 12 son Should (76 h-p) y solo una es Could (US-007, el login con cuenta de Microsoft, 9 h-p). Todas las Must están planificadas antes de IT-06, y esa última semana solo tiene historias Should. Así, si nos retrasamos, lo que se quedaría fuera sería lo menos importante. La única Could va en IT-02 porque está muy ligada al resto del login.

Cuando empiecen los sprints usaremos el informe de sprint y el gráfico de velocidad de Jira para comparar lo planificado con lo que de verdad completamos en cada semana.

## 5. Conclusiones

Tener la planificación en Jira nos ha obligado a revisarla a fondo. Al meter las precedencias vimos que la US-020 depende de una US-012 que no está definida en la Wiki, así que tenemos pendiente decidir si hay que escribirla o quitar esa dependencia.

Lo que más nos ha costado ha sido decidir cómo pasar nuestro formato (MoSCoW, horas-persona, iteraciones) a los campos de Jira. Las etiquetas nos han venido muy bien para no perder información que Jira no tiene como campo propio.

El reparto por épicas nos parece razonable para la capacidad de cada uno, aunque Ángel y Raúl van más cargados al principio. Lo iremos revisando en cada sprint review con los informes de Jira y, si hace falta, moveremos historias o responsables, dejándolo siempre registrado en la herramienta.
