# Lost&Found UEx — Visión y Backlog

## 1. Introducción

Este documento recoge la visión del producto, los stakeholders, las decisiones de producto, el alcance, el backlog priorizado, los criterios de aceptación y la planificación inicial de releases del proyecto Lost&Found UEx.

El documento se mantiene alineado con `goals.md` y con las especificaciones de las épicas disponibles en `specs/EP-001` a `specs/EP-005`.

Las estimaciones, dependencias y planificación detallada se revisan conjuntamente por el equipo durante el refinamiento y la planificación de las iteraciones.

---

## 2. Visión del producto

**Para** estudiantes y personal de la UEx **que** hayan perdido o encontrado un objeto en el campus, **Lost&Found UEx** es una aplicación web **que** centraliza la publicación, consulta, búsqueda y recuperación de objetos perdidos y encontrados.

**A diferencia de** la gestión mediante conserjerías, grupos de mensajería o avisos informales, **ofrece** un espacio común en el que los objetos encontrados y los avisos de pérdida pueden consultarse de forma organizada, las solicitudes de recuperación pueden ser gestionadas por los responsables y las operaciones relevantes mantienen trazabilidad.

El producto diferencia entre los usuarios que utilizan la aplicación para buscar o publicar avisos, los responsables encargados de gestionar los hallazgos y los administradores encargados de mantener la configuración y los permisos del sistema.

### Cliente

El cliente del proyecto es simulado y representa a las conserjerías de la UEx, como responsables de la gestión de los objetos encontrados y de su proceso de recuperación.

### Métrica de valor

El producto aporta valor cuando un Usuario puede localizar un posible objeto perdido, solicitar su recuperación y obtener una respuesta del responsable correspondiente, manteniendo el estado del proceso y su trazabilidad.

---

## 3. Stakeholders

| ID | Stakeholder | Interés | Influencia | Estrategia |
| --- | --- | --- | --- | --- |
| SH-01 | Estudiantes y personal UEx | Buscar y recuperar objetos perdidos de forma sencilla y segura | Media | Validar los flujos de consulta, búsqueda, avisos y recuperación |
| SH-02 | Personal de conserjería | Registrar y gestionar objetos encontrados y solicitudes de recuperación | Alta | Validar los flujos de gestión de hallazgos y recuperación |
| SH-03 | Administrador de la aplicación | Mantener usuarios, roles y configuración del sistema | Alta | Validar las operaciones administrativas |
| SH-04 | Cliente simulado — Conserjerías UEx | Disponer de un sistema centralizado y trazable | Alta | Revisar el alcance y los incrementos del producto |
| SH-05 | Profesorado de GPS | Trazabilidad, planificación y calidad del proyecto | Muy alta | Revisar hitos, documentación y entregas |
| SH-06 | Equipo de desarrollo | Disponer de requisitos claros y realizables | Alta | Refinamiento periódico del backlog |
| SH-07 | Revisor externo | Poder instalar, ejecutar y evaluar el producto | Media | Revisar la documentación y el producto final |

---

## 4. Decisiones de producto

Las siguientes decisiones definen las principales características y límites del producto.

| ID | Tema | Decisión | Justificación |
| --- | --- | --- | --- |
| D-01 | Información pública | La información pública de un hallazgo no incluye los rasgos identificativos privados del objeto. | Permite que el Usuario demuestre la propiedad sin exponer información que pueda facilitar reclamaciones fraudulentas. |
| D-02 | Avisos de pérdida | Los avisos de pérdida constituyen un flujo independiente de los hallazgos registrados por los responsables. | Permite diferenciar claramente entre objetos encontrados y objetos que los usuarios están buscando. |
| D-03 | Recuperación | La recuperación se gestiona mediante una solicitud dentro de la aplicación y requiere revisión del responsable correspondiente. | Permite mantener un flujo controlado y trazable. |
| D-04 | Roles | El sistema diferencia entre Usuario, Conserje y Administrador. | Permite aplicar permisos diferentes según las responsabilidades de cada tipo de usuario. |
| D-05 | Múltiples solicitudes | Un hallazgo puede recibir varias solicitudes de recuperación. | Permite gestionar situaciones en las que diferentes usuarios reclaman un mismo objeto. |
| D-06 | Edición y cierre | Los usuarios pueden gestionar sus propias publicaciones mientras las condiciones de estado lo permitan. No existe borrado físico de información histórica. | Permite mantener la trazabilidad de las publicaciones. |
| D-07 | Notificaciones | Las decisiones y cambios relevantes se comunican mediante mecanismos definidos dentro de la aplicación. | Evita depender de servicios externos para el flujo principal. |
| D-08 | Historial | Los cambios relevantes de estado quedan registrados con fecha, usuario y acción realizada. | Permite mantener la trazabilidad del proceso de recuperación. |

---

## 5. Estados principales

| Elemento | Estados |
| --- | --- |
| Hallazgo | Activo → Devuelto / Retirado |
| Solicitud de recuperación | Pendiente → Validada / Rechazada |
| Aviso de pérdida | Activo → Cerrado |
| Cuenta | Activa → Desactivada |

Los cambios de estado relevantes generan información de historial que permite conocer qué operación se realizó, cuándo se realizó y qué usuario la realizó.

---

## 6. Épicas y trazabilidad

El producto se estructura en cinco épicas que cubren el alcance funcional definido para el proyecto.

| Épica | Nombre | Alcance | Objetivos | Indicadores |
| --- | --- | --- | --- | --- |
| EP-001 | Acceso y perfiles | S-01 | G-05 | M-05 |
| EP-002 | Gestión y consulta de hallazgos | S-02, S-03 | G-01, G-02 | M-01, M-02 |
| EP-003 | Feed de solicitudes de búsqueda | S-05 | G-04 | M-04 |
| EP-004 | Contacto y trazabilidad | S-04 | G-03 | M-03, M-04 |
| EP-005 | Administración | S-06 | G-05 | M-05 |

---

# 7. Product Backlog priorizado

El backlog está ordenado según el valor que aporta cada historia al producto y siguiendo la prioridad MoSCoW.

Las historias se han refinado progresivamente, incorporando criterios de aceptación, estimaciones, incertidumbre y dependencias.

| Orden | ID | Épica | Historia de usuario | Prioridad | h-p | Incertidumbre | Predecesoras | Planificación |
| --- | --- | --- | --- | --- | ---: | --- | --- | --- |
| 1 | US-001 | EP-001 | Como usuario, quiero iniciar sesión mediante un proveedor externo para acceder a la aplicación sin que esta almacene directamente mis credenciales. | Must | 5 | Media | — | IT-01 |
| 2 | US-002 | EP-001 | Como usuario que accede por primera vez, quiero que la aplicación cree mi perfil automáticamente con el rol Usuario. | Must | 4 | Media | US-001 | IT-01 |
| 3 | US-003 | EP-001 | Como usuario autenticado, quiero cerrar mi sesión para impedir que otra persona utilice mi acceso desde el mismo dispositivo. | Must | 2 | Baja | US-001 | IT-01 |
| 4 | US-004 | EP-001 | Como responsable de la aplicación, quiero que el sistema diferencie las operaciones de Usuario y Administrador. | Must | 3 | Media | US-001, US-002 | IT-01 |
| 5 | US-005 | EP-002 | Como usuario autorizado, quiero publicar un hallazgo con la información necesaria para que pueda ser consultado y gestionado. | Must | 5 | Media | US-001, US-002 | IT-01 |
| 6 | US-006 | EP-002 | Como usuario, quiero consultar el feed de hallazgos para comprobar si se ha encontrado un objeto que estoy buscando. | Must | 4 | Baja | US-005 | IT-01 |
| 7 | US-007 | EP-002 | Como usuario, quiero buscar y filtrar hallazgos para localizar más fácilmente objetos relacionados con mi pérdida. | Should | 4 | Media | US-006 | IT-01 |
| 8 | US-008 | EP-002 | Como usuario, quiero gestionar un hallazgo propio para mantener actualizada la información y su estado. | Should | 3 | Media | US-005 | IT-01 |
| 9 | US-009 | EP-003 | Como usuario autenticado, quiero publicar una solicitud de búsqueda detallando la categoría, ubicación y fecha aproximada de la pérdida. | Must | 10 | Media | US-001, US-002 | IT-02 |
| 10 | US-010 | EP-003 | Como usuario de la plataforma, quiero consultar el feed público de solicitudes de búsqueda mediante filtros combinados y paginación. | Must | 9 | Baja | US-009 | IT-02 |
| 11 | US-012 | EP-003 | Como usuario creador de una solicitud, quiero disponer de un panel de gestión para editar el contenido o cambiar el estado del aviso. | Should | 9 | Media | US-009 | IT-02 |
| 12 | US-013 | EP-004 | Como usuario autenticado, quiero iniciar un contacto asociado a un hallazgo activo para comunicar que busco ese objeto y aportar información que ayude a identificarlo. | Must | 5 | Alta | US-006, US-009 | IT-02 |
| 13 | US-014 | EP-004 | Como usuario autenticado, quiero comunicar la posesión de un objeto cuando una solicitud de recuperación se corresponda con la descripción de dicho objeto. | Should | 5 | Alta | US-008, US-012 | IT-02 |
| 14 | US-015 | EP-004 | Como usuario autenticado, quiero consultar el historial básico de mis publicaciones y contactos para conocer las acciones realizadas. | Should | 4 | Media | US-013, US-014 | IT-02 |
| 15 | US-016 | EP-005 | Como Administrador, quiero gestionar las categorías, ubicaciones y puntos de entrega utilizados por la aplicación. | Must | 8 | Media | US-004, US-005, US-009, US-013 | IT-02 |
| 16 | US-017 | EP-005 | Como Administrador, quiero gestionar usuarios y su rol dentro de la aplicación para controlar quién puede acceder a funciones administrativas. | Should | 4 | Media | US-004, US-016 | IT-02 |

---

## 8. Priorización MoSCoW

La priorización se realiza mediante el método MoSCoW:

- **Must:** funcionalidades imprescindibles para que el producto cumpla su objetivo principal.
- **Should:** funcionalidades importantes que aportan valor, pero cuya ausencia no impide utilizar el producto.
- **Could:** funcionalidades deseables que se implementarían si existe capacidad suficiente.
- **Won't:** funcionalidades excluidas de la versión actual.

### Distribución actual

| Prioridad | Historias |
| --- | --- |
| Must | US-001, US-002, US-003, US-004, US-005, US-006, US-009, US-010, US-013, US-016 |
| Should | US-007, US-008, US-012, US-014, US-015, US-017 |
| Could | — |
| Won't | Funcionalidades explícitamente excluidas del alcance |

La prioridad podrá revisarse durante la planificación si la capacidad real del equipo obliga a modificar el alcance, registrando cualquier cambio mediante el procedimiento definido en `goals.md`.

---

## 9. Dependencias principales

Las principales dependencias entre historias son:

```text
US-001
   ↓
US-002
   ↓
US-004

US-005
   ↓
US-006
   ↓
US-007

US-005
   ↓
US-008

US-001 + US-002
   ↓
US-009
   ↓
US-010
   ↓
US-012

US-006 + US-009
   ↓
US-013

US-008 + US-012
   ↓
US-014
   ↓
US-015

US-004 + US-005 + US-009 + US-013
   ↓
US-016
   ↓
US-017