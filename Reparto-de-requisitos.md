# Reparto de requisitos en Jira

Para la práctica de Jira, cada requisito del backlog tiene a una persona del equipo como responsable. Esa persona se encarga de que su épica y sus historias estén bien metidas en Jira: código, nombre, descripción, criterios de aceptación, etiquetas, prioridad, estimación, sprint y precedencias. También es quien las revisa si algo cambia.

Ser responsable de un requisito no quiere decir hacerlo todo solo. Las horas de cada historia se reparten entre los cinco roles, tal y como aparece en la planificación de ProjectLibre y en la página de [Coste de Producción](Coste-de-Producción).

## Criterio que hemos seguido

Hemos dado una épica a cada persona. Así cada uno tiene un bloque de funcionalidad completo y las precedencias quedan casi siempre dentro de la misma épica, lo que hace más fácil revisarlas. Para elegir quién llevaba cada épica hemos tenido en cuenta el rol de cada uno (ver [Constitución, apartado 5.2](03.-Constitution)):

- **EP-001 (cuenta, identidad y perfil)** es la parte más técnica y con más peso de seguridad, así que la lleva el Tech Lead.
- **EP-002 (hallazgos)** tiene muchas validaciones de datos e imágenes y la historia de validar solicitudes, que necesita una buena estrategia de pruebas. La lleva DevOps/QA.
- **EP-003 (avisos de pérdida)** está muy pegada a lo que pide el usuario final, por eso la lleva el Product Owner.
- **EP-004 (solicitudes y trazabilidad)** es sobre todo flujo de estados y seguimiento, y encaja con el Scrum Master.
- **EP-005 (administración)** es la parte de gestión de datos y permisos, y la lleva el Developer.

## Tabla de responsables

| Responsable | Rol | Épica | Historias | Nº historias | Horas (h-p) |
|---|---|---|---|---|---|
| Ángel Parra | Tech Lead | EP-001 Gestión de cuenta, identidad y perfil | US-001, US-002, US-003, US-004, US-005, US-006, US-007 | 7 | 46 |
| Raúl Rosado | DevOps/QA | EP-002 Gestión y exploración de objetos perdidos | US-008, US-009, US-010, US-011 | 4 | 46 |
| Luis Caballero | Product Owner | EP-003 Avisos independientes de objetos perdidos | US-013, US-014, US-015, US-016, US-017 | 5 | 24 |
| Samuel Gomes | Scrum Master | EP-004 Solicitudes de recuperación y trazabilidad | US-018, US-019, US-020, US-021, US-022 | 5 | 31 |
| Marcos Escribano | Developer | EP-005 Administración y asignación de facultades | US-023, US-024, US-025, US-026 | 4 | 31 |
| **Total** | | | | **25** | **178** |

En Jira, cada épica y cada historia tiene como persona asignada a su responsable, así que el reparto se puede comprobar filtrando el backlog por persona.

> **Cambio del 12/11/2026:** en las iteraciones 1 y 2 las historias se han asignado en Jira a las parejas que las programan, y no al responsable de la épica. Está explicado en [Organización por parejas (IT-01)](Organización-por-parejas-(IT‐01)) y [Organización por parejas (IT-02)](Organización-por-parejas-(IT‐02)). El reparto de esta página sigue valiendo para saber quién revisa y mantiene cada requisito.

> **Cambio del 14/11/2026:** de la iteración 3 a la 6 cada historia está asignada en Jira a la persona que más horas tiene en ella. Está explicado en [Organización por parejas (IT-03 a IT-06)](Organización-por-parejas-(IT‐03-a-IT‐06)).
