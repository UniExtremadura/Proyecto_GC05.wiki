## Justificación de tarifas y coste de personal

> **Coste total del proyecto: 7.508,25 €** (248 h-p): 5.418,75 € de historias de usuario (178 h-p) + 2.089,50 € de gestión y reuniones Scrum (70 h-p).
> Coincide en el Excel `Planificación_Viabilidad.xlsx` (hoja *Coste*) y en ProjectLibre (`PlanificacionIteraciones_v2.pod` y `PlanificacionEpicas_v2.pod`).

### 1. Fórmula de coste

Coste de personal = Σ (horas asignadas × tarifa justificada)

Las horas asignadas incluyen **dos tipos de actividad**:

- **Historias de usuario**: en ProjectLibre cada historia es una tarea con las horas por rol estimadas en el Excel; el desglose en tareas TK por rol está en el Excel (hoja *Tareas TK*) y en Jira (decisión D-17).
- **Gestión del proyecto**: las ceremonias Scrum (Sprint Planning, Seguimiento, Sprint Review y Retrospectiva), celebradas con todo el equipo en la clase de prácticas de los miércoles (decisión D-16).

En ProjectLibre cada recurso tiene su tarifa en *Tasa Estándar*. La tasa de sobretiempo y el costo por uso están a 0 €, por lo que el coste calculado por la herramienta coincide con esta fórmula.

### 2. Disponibilidad del equipo

Horas efectivas para historias/día = 9 h − otros proyectos − tiempo personal y otras asignaturas − clase de prácticas (2 h/semana = 0,4 h/día).
La gestión y las reuniones Scrum se realizan en la clase de prácticas (miércoles 17:30-19:30).

| Rol | Persona | Historias/día | Franja historias L-V | Historias/semana | Clase (gestión y reuniones)/semana | Dedicación total/semana |
|---|---|---|---|---|---|---|
| Product Owner | Luis Caballero | 1 | 09:00-10:00 | 5 | 2 | 7 |
| Developer | Marcos Escribano | 1 | 09:00-10:00 | 5 | 2 | 7 |
| DevOps/QA | Raúl Rosado | 2 | 09:00-11:00 | 10 | 2 | 12 |
| Tech Lead | Ángel Parra | 2 | 09:00-11:00 | 10 | 2 | 12 |
| Scrum Master | Samuel Gomes | 2 | 09:00-11:00 | 10 | 2 | 12 |
| **Total** | | **8** | | **40** | **10** | **50** |

En ProjectLibre cada recurso tiene un calendario propio (franja de historias + clase de los miércoles, festivo el 08/12) con unidades máximas al 100 %.

### 3. Tarifas por rol

tarifa/hora = (salario bruto anual × 1,32) / 1.760 h

- 1,32: cuota patronal de la Seguridad Social, aproximadamente el 32 % sobre el bruto.
- 1.760 h: horas productivas al año (220 días laborables × 8 h, descontando
  fines de semana, festivos y vacaciones).
- Fuentes salariales:
  1. [Tecnoempleo](https://www.tecnoempleo.com/informe-empleo-informatica.php), Informe de Empleo Informática (octubre 2026);
  2. [Manfred](https://www.getmanfred.com/blog/guia-salarial-2026-salarios-en-tecnologia-espana-manfred), Guía Salarial 2026;
  3. [iTalenters](https://www.italenters.com/actualidad/salarios-it/), Guía Salarial IT (otoño 2026).

Se toman valores de referencia ajustados al perfil junior-medio del equipo.

| Rol | Salario bruto anual | Coste empresa | Tarifa (€/h) |
|---|---|---|---|
| Product Owner | 42.000 € | 55.440 € | 31,50 |
| Developer | 32.000 € | 42.240 € | 24,00 |
| DevOps/QA | 35.000 € | 46.200 € | 26,25 |
| Tech Lead | 50.000 € | 66.000 € | 37,50 |
| Scrum Master | 40.000 € | 52.800 € | 30,00 |
| **Coste/hora del equipo completo** | | | **149,25** |

### 4. Horas de gestión: reuniones Scrum

Todas las reuniones se celebran en la clase de prácticas (miércoles 17:30-19:30) y asiste todo el equipo (5 personas al 100 %).

| Clase | Reuniones | Horas por persona | Horas-persona | Coste |
|---|---|---|---|---|
| 28/10 | Sprint Planning IT-01 (17:30-19:20) · Seguimiento IT-01 (19:20-19:30) | 2 | 10 | 298,50 € |
| 04/11 | Review IT-01 (17:30-18:10) · Retrospectiva IT-01 (18:10-18:40) · Planning IT-02 (18:40-19:20) · Seguimiento IT-02 (19:20-19:30) | 2 | 10 | 298,50 € |
| 11/11 | Review IT-02 · Retrospectiva IT-02 · Planning IT-03 · Seguimiento IT-03 | 2 | 10 | 298,50 € |
| 18/11 | Review IT-03 · Retrospectiva IT-03 · Planning IT-04 · Seguimiento IT-04 | 2 | 10 | 298,50 € |
| 25/11 | Review IT-04 · Retrospectiva IT-04 · Planning IT-05 · Seguimiento IT-05 | 2 | 10 | 298,50 € |
| 02/12 | Review IT-05 · Retrospectiva IT-05 · Planning IT-06 · Seguimiento IT-06 | 2 | 10 | 298,50 € |
| 09/12 | Sprint Review IT-06 (17:30-18:30) · Retrospectiva IT-06 (18:30-19:30) | 2 | 10 | 298,50 € |
| **Total** | **24 reuniones** | **14** | **70** | **2.089,50 €** |

### 5. Coste resultante por rol

| Rol | Horas historias | Horas gestión | Horas totales | Tarifa | Coste historias | Coste gestión | Coste total |
|---|---|---|---|---|---|---|---|
| Product Owner | 21 | 14 | 35 | 31,50 € | 661,50 € | 441,00 € | 1.102,50 € |
| Developer | 21,5 | 14 | 35,5 | 24,00 € | 516,00 € | 336,00 € | 852,00 € |
| DevOps/QA | 45 | 14 | 59 | 26,25 € | 1.181,25 € | 367,50 € | 1.548,75 € |
| Tech Lead | 46 | 14 | 60 | 37,50 € | 1.725,00 € | 525,00 € | 2.250,00 € |
| Scrum Master | 44,5 | 14 | 58,5 | 30,00 € | 1.335,00 € | 420,00 € | 1.755,00 € |
| **Total** | **178** | **70** | **248** | | **5.418,75 €** | **2.089,50 €** | **7.508,25 €** |

La gestión supone el 28,2 % de las horas y el 27,8 % del coste del proyecto.

### 6. Coste por iteración

Cada iteración va de miércoles a miércoles. La gestión de cada sprint incluye su Sprint Planning y su Seguimiento (al inicio) y su Sprint Review y Retrospectiva (al final).

| Iteración | Fechas | Horas historias | Horas gestión | Coste historias | Coste gestión | Coste total |
|---|---|---|---|---|---|---|
| IT-01 | 28/10 - 04/11 | 25 | 15,83 | 760,13 € | 472,63 € | 1.232,75 € |
| IT-02 | 04/11 - 11/11 | 35 | 10 | 1.065,38 € | 298,50 € | 1.363,88 € |
| IT-03 | 11/11 - 18/11 | 31 | 10 | 944,25 € | 298,50 € | 1.242,75 € |
| IT-04 | 18/11 - 25/11 | 35 | 10 | 1.066,50 € | 298,50 € | 1.365,00 € |
| IT-05 | 25/11 - 02/12 | 34 | 10 | 1.030,88 € | 298,50 € | 1.329,38 € |
| IT-06 | 02/12 - 09/12 | 18 | 14,17 | 551,63 € | 422,88 € | 974,50 € |
| **Total** | | **178** | **70** | **5.418,75 €** | **2.089,50 €** | **7.508,25 €** |

IT-01 incluye la Planning inicial completa (28/10) e IT-06 la Review y Retrospectiva finales (09/12); por eso tienen más horas de gestión. Importes redondeados al céntimo; los totales están calculados sin redondeo.

### 7. Coste por épica

| Épica | Nombre | Horas | Coste |
|---|---|---|---|
| EP-001 | Gestión de cuenta, identidad y perfil | 46 | 1.399,50 € |
| EP-002 | Gestión y exploración de objetos perdidos | 34 | 1.037,63 € |
| EP-003 | Avisos independientes de objetos perdidos | 24 | 728,25 € |
| EP-004 | Solicitudes de recuperación y trazabilidad | 43 | 1.309,88 € |
| EP-005 | Administración y asignación de facultades | 31 | 943,50 € |
| Gestión | Reuniones Scrum en la clase de prácticas | 70 | 2.089,50 € |
| **Total** | | **248** | **7.508,25 €** |

### 8. Variación respecto a la estimación inicial

| Concepto | Estimación inicial | Estimación actual | Diferencia |
|---|---|---|---|
| Historias de usuario | 178 h · 5.418,75 € | 178 h · 5.418,75 € | — |
| Gestión y reuniones | No incluida | 70 h · 2.089,50 € | +2.089,50 € |
| **Total** | **5.418,75 €** | **7.508,25 €** | **+38,6 %** |

La estimación inicial solo consideraba las horas de las historias de usuario. Siguiendo la revisión del profesor, se incorporan las actividades de gestión del proyecto (decisiones D-15 y D-16). La tarifa de DevOps/QA se fija en 26,25 €/h según el cálculo de la sección 3 (la planificación anterior en ProjectLibre usaba 26,75 €/h por error).

### 9. Fuentes y trazabilidad

- **Excel** `Planificación_Viabilidad.xlsx`: hojas *Coste* (tarifas y coste por rol, iteración y épica), *Tareas TK* (121 tareas con horas, fechas y coste) y *Reuniones* (24 reuniones). Las tres formas de agregar el coste dan 7.508,25 €.
- **ProjectLibre** `PlanificacionIteraciones_v2.pod` y `PlanificacionEpicas_v2.pod`: mismas 49 tareas (25 historias y 24 reuniones), asignaciones y coste en ambas vistas.
- **Decisiones**: D-15 (dedicación y disponibilidad), D-16 (reuniones en la clase de prácticas), D-17 (historias con dedicación proporcional, sin sobreasignaciones) y D-18 (coherencia entre vistas), registradas en [[Objetivos y Alcance|Objetivos-y-Alcance]].
- No se incluyen horas extra, costes por uso ni costes indirectos (equipos, licencias o espacios), ya que el proyecto se desarrolla con medios de la universidad y herramientas gratuitas.
