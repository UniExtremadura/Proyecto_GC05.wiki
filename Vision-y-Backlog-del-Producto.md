## 1. Introducción
 
Este documento recoge los artefactos de la Práctica 1 que son responsabilidad del Product Owner: visión, stakeholders, decisiones de producto, alcance, backlog priorizado, criterios de aceptación y plan de releases. Las estimaciones, dependencias técnicas, capacidad y coste corresponden al resto del equipo; el backlog está preparado para recibirlas en H2.
 
Las decisiones de producto D-01 a D-08 han sido aprobadas por el equipo y están registradas en `goals.md`, según su procedimiento de gestión de cambios.
 
## 2. Visión del producto
 
**Para** estudiantes y personal de la UEx **que** han perdido o encontrado un objeto en el campus, **Lost&Found UEx** es una aplicación web **que** centraliza el registro, la búsqueda y la reclamación de objetos. **A diferencia de** los avisos por conserjería, grupos de mensajería o carteles, **ofrece** un proceso único de reclamación verificada, con estado visible en cada paso y trazabilidad para los responsables.
 
**Cliente.** El producto lo encarga, de forma simulada, el servicio de conserjerías de la UEx, que hoy recibe los objetos encontrados. Tener un cliente concreto permite justificar prioridades y criterios de aceptación.
 
**Métrica de valor.** El producto aporta valor cuando un objeto encontrado termina en estado *Devuelto* tras una reclamación aprobada. Todo el backlog se ordena para que ese recorrido funcione cuanto antes.
 
## 3. Stakeholders
 
| ID | Stakeholder | Interés | Influencia | Estrategia |
| --- | --- | --- | --- | --- |
| SH-01 | Estudiantes y personal UEx (Usuario) | Recuperar objetos rápido y con confianza | Media | Pruebas de usabilidad M-01 a M-03 con 5 participantes |
| SH-02 | Personal de conserjería (Responsable) | Menos consultas presenciales y control de devoluciones | Alta | Validar el flujo de reclamación en cada Sprint Review |
| SH-03 | Administrador de la aplicación | Mantener categorías, ubicaciones y roles sin tocar código | Baja | Mantener informado; alcance S-06 |
| SH-04 | Cliente simulado (conserjerías UEx) | Servicio centralizado y trazable | Alta | Aprueba cambios de alcance; revisión al final de cada release |
| SH-05 | Profesorado de GPS | Línea base realista, trazabilidad y calidad | Muy alta | Gestionar de cerca: hitos H1–H4 y entregas en Wiki y Aula Virtual |
| SH-06 | Equipo de desarrollo | Alcance estable y bien especificado | Alta | Refinamiento semanal del backlog |
| SH-07 | Revisor externo (M-06) | Instalar y evaluar sin ayuda | Media | Documentación de instalación en la release 3 |
| SH-08 | Protección de datos UEx | Ningún dato personal real | Media | Cumplir R-03 y A-07 con datos sintéticos |
 
## 4. Decisiones de producto
 
Ocho decisiones cierran los huecos detectados en la primera versión de `goals.md`. Todas están aprobadas y registradas.
 
| ID | Tema | Decisión | Justificación |
| --- | --- | --- | --- |
| D-01 | Información pública | Un objeto encontrado muestra públicamente categoría, ubicación, fecha y descripción genérica. Los rasgos identificativos (marca, color, contenido, número de serie) quedan ocultos y solo los ve el responsable. | Evita reclamaciones fraudulentas: el reclamante demuestra la propiedad describiendo lo oculto. |
| D-02 | Objetos perdidos | Un aviso de pérdida es público y sirve para que otros usuarios y el responsable lo consulten. No hay emparejamiento automático. | Aporta valor sin complejidad; el emparejamiento automático entraría en EX-08. |
| D-03 | Custodia física | Quien registra un objeto encontrado indica el punto de entrega donde lo deposita. El responsable confirma la recepción. | Resuelve dónde está el objeto sin contradecir A-06. |
| D-04 | Roles | Todo usuario nuevo entra como *Usuario*. El administrador asigna el rol *Responsable*, que gestiona todas las ubicaciones. | Cubre S-01 sin gestión por centros, que no cabe en 6 semanas. |
| D-05 | Reclamaciones múltiples | Se permiten varias solicitudes sobre un objeto. Al aprobar una, las demás pasan a *Rechazada* con motivo automático. | Caso realista y fácil de probar. |
| D-06 | Edición y cierre | El autor puede editar su objeto mientras no tenga solicitudes y cerrar un aviso de pérdida propio. No existe borrado. | Mantiene la trazabilidad (R-07). |
| D-07 | Notificaciones | Solo avisos dentro de la aplicación. Sin correo, SMS ni llamadas. | Coherente con EX-10 y con el plazo. |
| D-08 | Historial | Cada cambio de estado de un objeto o solicitud genera un evento con fecha, usuario y motivo, visible para responsable y administrador. | Da contenido medible a G-03 y M-04. |
 
**Estados resultantes**
 
| Elemento | Estados |
| --- | --- |
| Objeto encontrado | Pendiente de entrega → Disponible → En reclamación → Devuelto |
| Aviso de pérdida | Activo → Cerrado |
| Solicitud de recuperación | Pendiente → Aprobada / Rechazada; Cancelada si el reclamante la retira antes de su revisión |
 
## 5. Cambios aplicados a goals.md
 
| Apartado | Cambio | Origen |
| --- | --- | --- |
| S-01 | Rol *Usuario* por defecto; roles Usuario, Responsable y Administrador | D-04 |
| S-02 | Punto de entrega, descripción pública frente a rasgos ocultos, edición de objeto propio sin solicitudes, cierre de aviso de pérdida | D-01, D-03, D-06 |
| S-03 | La información pública excluye los rasgos identificativos | D-01 |
| S-04 | Aviso en la aplicación al cambiar el estado; cancelar solicitud pendiente | D-05, D-07 |
| S-05 | Confirmar recepción en el punto de entrega; motivo obligatorio al aprobar o rechazar | D-03, D-05 |
| S-06 | Gestión de puntos de entrega; asignar y retirar el rol Responsable | D-03, D-04 |
| EX-08, EX-10 | Precisados (sin emparejamiento automático; sin notificaciones fuera de la aplicación) | D-02, D-07 |
| EX-11, EX-12 | Nuevas: sin borrado; sin responsables por centro | D-06, D-04 |
| A-09, R-11 | Nuevos: depósito en punto de entrega; visibilidad de rasgos ocultos | D-03, D-01 |
| Secciones 3, 8 y 10 | Stakeholders, tabla de épicas y registro de decisiones | Requisito de la práctica |
 
## 6. Épicas y trazabilidad
 
Ocho épicas cubren todo el alcance S-01 a S-07 y cada una contribuye al menos a un objetivo.
 
| Épica | Nombre | Alcance | Objetivos | Indicadores |
| --- | --- | --- | --- | --- |
| EP-01 | Autenticación y roles | S-01 | G-04 | M-05 |
| EP-02 | Registro de objetos | S-02 | G-01 | M-01 |
| EP-03 | Búsqueda y consulta | S-03 | G-01 | M-02 |
| EP-04 | Solicitud de recuperación | S-04 | G-02 | M-03 |
| EP-05 | Gestión de reclamaciones y devoluciones | S-05 | G-02, G-03 | M-03, M-04 |
| EP-06 | Administración | S-06 | G-04 | M-05 |
| EP-07 | Trazabilidad e historial | S-05, R-07 | G-03 | M-04 |
| EP-08 | Producto revisable | S-07, R-08, R-09 | G-05 | M-06, M-07 |
 
## 7. Product Backlog priorizado
 
El backlog tiene 26 historias ordenadas por valor: primero todo lo que hace posible el recorrido registrar → reclamar → devolver, después lo que lo mejora. La prioridad usa MoSCoW; la estimación en puntos la añade el equipo en H2.
 
| Orden | ID | Épica | Historia de usuario | Prioridad | Release |
| --- | --- | --- | --- | --- | --- |
| 1 | US-01 | EP-01 | Como usuario, quiero iniciar sesión con un proveedor externo para no crear otra contraseña | Must | R1 |
| 2 | US-02 | EP-01 | Como usuario nuevo, quiero que se cree mi cuenta al primer acceso con rol Usuario | Must | R1 |
| 3 | US-03 | EP-01 | Como usuario, quiero cerrar sesión para proteger mi cuenta en equipos compartidos | Must | R1 |
| 4 | US-04 | EP-08 | Como equipo, queremos un conjunto de datos sintéticos (usuarios, categorías, ubicaciones, objetos) para demostrar el producto | Must | R1 |
| 5 | US-05 | EP-02 | Como usuario, quiero registrar un objeto encontrado con categoría, ubicación, fecha, descripción pública, rasgos ocultos y punto de entrega | Must | R1 |
| 6 | US-06 | EP-02 | Como usuario, quiero registrar un aviso de objeto perdido | Must | R1 |
| 7 | US-07 | EP-03 | Como usuario, quiero ver el listado de objetos registrados | Must | R1 |
| 8 | US-08 | EP-03 | Como usuario, quiero ver el detalle público de un objeto sin sus rasgos ocultos | Must | R1 |
| 9 | US-09 | EP-01 | Como sistema, debo restringir cada operación al rol del usuario y mostrar un mensaje claro si no está permitida | Must | R1 |
| 10 | US-10 | EP-05 | Como responsable, quiero confirmar la recepción de un objeto en el punto de entrega para que pase a Disponible | Must | R2 |
| 11 | US-11 | EP-04 | Como usuario, quiero solicitar la recuperación de un objeto disponible aportando rasgos que prueben que es mío | Must | R2 |
| 12 | US-12 | EP-05 | Como responsable, quiero ver las solicitudes pendientes con los rasgos ocultos del objeto al lado | Must | R2 |
| 13 | US-13 | EP-05 | Como responsable, quiero aprobar o rechazar una solicitud indicando un motivo | Must | R2 |
| 14 | US-14 | EP-04 | Como usuario, quiero consultar el estado de mis solicitudes | Must | R2 |
| 15 | US-15 | EP-05 | Como responsable, quiero marcar un objeto como devuelto tras la entrega física | Must | R2 |
| 16 | US-16 | EP-03 | Como usuario, quiero buscar objetos por texto | Must | R2 |
| 17 | US-17 | EP-03 | Como usuario, quiero filtrar por categoría, ubicación y estado | Must | R2 |
| 18 | US-18 | EP-07 | Como responsable, quiero ver el historial de cambios de estado de un objeto y sus solicitudes | Should | R3 |
| 19 | US-19 | EP-02 | Como usuario, quiero consultar mis objetos registrados | Should | R3 |
| 20 | US-20 | EP-06 | Como administrador, quiero gestionar categorías | Should | R3 |
| 21 | US-21 | EP-06 | Como administrador, quiero gestionar ubicaciones y puntos de entrega | Should | R3 |
| 22 | US-22 | EP-06 | Como administrador, quiero asignar y retirar el rol Responsable | Should | R3 |
| 23 | US-23 | EP-08 | Como revisor externo, quiero una guía de instalación y ejecución que funcione sin ayuda | Must | R3 |
| 24 | US-24 | EP-02 | Como usuario, quiero editar mi objeto o cerrar mi aviso de pérdida | Could | R3 |
| 25 | US-25 | EP-04 | Como usuario, quiero un aviso en la aplicación cuando cambie el estado de mi solicitud, y poder cancelarla si sigue pendiente | Could | R3 |
| 26 | US-26 | EP-08 | Como usuario con diversidad funcional, quiero navegar con teclado y lector de pantalla | Should | R3 |
 
**Won't (esta versión):** todo lo listado en EX-01 a EX-12, emparejamiento automático perdido–encontrado, notificaciones por correo y responsables por centro.
 
**Dependencia principal.** Con datos sintéticos (US-04) en R1, las historias que dependen de categorías y ubicaciones no esperan a la administración de R3.
 
## 8. Criterios de aceptación (muestra representativa)
 
Se detallan cinco historias, una por cada parte crítica del recorrido, en formato Gherkin para que QA pueda convertirlas directamente en pruebas.
 
### US-05 · Registrar objeto encontrado
 
```gherkin
Escenario: Registro correcto
  Dado que he iniciado sesión como Usuario
  Cuando registro un objeto encontrado con categoría, ubicación, fecha, descripción pública, rasgos ocultos y punto de entrega
  Entonces el objeto se guarda en estado "Pendiente de entrega"
  Y veo un mensaje que indica dónde debo depositarlo
 
Escenario: Campos obligatorios vacíos
  Dado que he iniciado sesión como Usuario
  Cuando envío el formulario sin categoría o sin ubicación
  Entonces el objeto no se guarda
  Y cada campo que falta muestra un mensaje explicativo sin perder lo ya escrito
 
Escenario: Fecha futura
  Cuando indico una fecha posterior a hoy
  Entonces el sistema rechaza la fecha con un mensaje comprensible
```
 
### US-08 · Detalle público
 
```gherkin
Escenario: Rasgos ocultos protegidos
  Dado un objeto encontrado con rasgos ocultos
  Cuando un Usuario que no es responsable consulta su detalle
  Entonces ve categoría, ubicación, fecha y descripción pública
  Y no ve los rasgos ocultos ni en pantalla ni en la respuesta de la API
```
 
### US-11 · Solicitar recuperación
 
```gherkin
Escenario: Solicitud correcta
  Dado un objeto en estado "Disponible"
  Cuando envío una solicitud con una descripción de los rasgos de al menos 20 caracteres
  Entonces la solicitud queda en estado "Pendiente"
  Y el objeto pasa a "En reclamación"
  Y la solicitud aparece en "Mis solicitudes"
 
Escenario: Objeto propio
  Dado un objeto que yo mismo registré
  Cuando intento solicitar su recuperación
  Entonces el sistema lo impide con un mensaje claro
 
Escenario: Objeto ya devuelto
  Dado un objeto en estado "Devuelto"
  Entonces no se muestra la opción de solicitar recuperación
```
 
### US-13 · Aprobar o rechazar
 
```gherkin
Escenario: Aprobación con otras solicitudes abiertas
  Dado un objeto con dos solicitudes "Pendiente"
  Cuando como Responsable apruebo una de ellas
  Entonces esa solicitud pasa a "Aprobada"
  Y la otra pasa a "Rechazada" con el motivo "Otra solicitud aprobada"
  Y ambos cambios quedan en el historial con fecha y usuario
 
Escenario: Rechazo sin motivo
  Cuando rechazo una solicitud sin indicar motivo
  Entonces el sistema no permite completar la acción
 
Escenario: Usuario sin permiso
  Dado que he iniciado sesión como Usuario
  Cuando intento acceder a la revisión de solicitudes
  Entonces recibo un mensaje de operación no permitida
```
 
### US-17 · Filtrar objetos
 
```gherkin
Escenario: Filtros combinados
  Dado el conjunto de datos de demostración
  Cuando filtro por categoría "Electrónica" y ubicación "Biblioteca"
  Entonces solo veo objetos que cumplen ambos filtros
 
Escenario: Sin resultados
  Cuando aplico filtros que no coinciden con ningún objeto
  Entonces veo un mensaje de lista vacía y una opción para limpiar los filtros
```
 
## 9. Plan de releases
 
El recorrido completo registrar → reclamar → devolver queda operativo al final de R2 (semana 4); R3 se reserva para administración, calidad y entregabilidad. Si algo se retrasa, lo que cae es lo de menor valor.
 
| Release | Semanas | Objetivo de release | Historias | Hito de valor |
| --- | --- | --- | --- | --- |
| R1 | 1–2 | Usuarios identificados pueden registrar y consultar objetos | US-01 a US-09 | M-01 medible |
| R2 | 3–4 | Un objeto encontrado puede reclamarse y devolverse | US-10 a US-17 | M-02, M-03 y M-04 medibles |
| R3 | 5–6 | Producto administrable, trazable y revisable por terceros | US-18 a US-26 | M-05, M-06 y M-07 medibles |
 
Cada release equivale a dos sprints de una semana que empiezan en miércoles. Las fechas concretas se fijarán cuando se conozca el inicio del periodo de ejecución.
 
| Sprint | Objetivo |
| --- | --- |
| S1 | Autenticación y datos de demostración |
| S2 | Registro y consulta de objetos |
| S3 | Reclamación y revisión de solicitudes |
| S4 | Devolución, búsqueda y filtros |
| S5 | Administración e historial |
| S6 | Accesibilidad, documentación y corrección de defectos |
 
## 10. Definition of Ready y Definition of Done
 
Una historia solo entra en un sprint si cumple la Definition of Ready; el PO la verifica en el refinamiento semanal.
 
**Definition of Ready**
 
- Sigue el formato «Como… quiero… para…» y pertenece a una épica.
- Está vinculada a un objetivo G-xx y, si procede, a un indicador M-xx.
- Tiene criterios de aceptación verificables, incluidos los casos de error.
- Está estimada por el equipo y cabe en un sprint.
- Sus dependencias están resueltas o planificadas en un sprint anterior.
**Aportación del PO a la Definition of Done** (la completan QA y Tech Lead)
 
- Todos los criterios de aceptación pasan.
- El PO la ha aceptado en la Sprint Review.
- Los mensajes de error cumplen R-08.
- Solo usa datos sintéticos (R-03).
## 11. Checklist del PO por hito
 
Entrega final: 16 de octubre.
 
**H1 · Marco del proyecto**
 
- [x] Aprobar en equipo las decisiones D-01 a D-08 y anotar la fecha
- [x] Actualizar goals.md con los cambios y la tabla de stakeholders
- [ ] Publicar visión, misión y goals.md en la Wiki de GitHub
**H2 · Bases de planificación**
 
- [ ] Revisar el backlog con el equipo y confirmar el orden
- [ ] Obtener estimaciones del equipo para las 26 historias
- [ ] Pasar la muestra de criterios de aceptación a un agente revisor y registrar qué recomendaciones se aceptan y por qué
**H3 · Primera planificación**
 
- [ ] Ajustar el plan de releases a la capacidad real calculada por el Scrum Master
- [ ] Mover historias Could o Should si no caben, justificando cada cambio
**H4 · Línea base final**
 
- [ ] Validar que el Gantt respeta el orden de valor del backlog
- [ ] Redactar la parte de visión, alcance y priorización del informe