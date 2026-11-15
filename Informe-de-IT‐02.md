# Informe de seguimiento: IT-02

**Fecha:** 15/11/2026 · **Elaborado por:** Raúl Rosado (DevOps/QA) · **Proyecto:** Lost&Found UEx, Grupo GC05

Iteración anterior: [[Informe de IT‐01]] · Siguiente iteración: [[Informe de IT‐03]]

La IT-02 está cerrada en `main`.

- **Historias:** recuperación de contraseña (US-004), cambio de contraseña (US-006) y publicación de hallazgos (US-008).
- **Cambio respecto al plan:** US-007 (OAuth) se descartó y la sustituyó US-008. US-009, prevista en la IT-02 según `specs/product/goals.md`, pasó a la IT-03.
- **Release:** `2f9bf5b` dejó `main` con el mismo contenido que `develop`. Así queda resuelta la [incidencia INC-01](#inc-01-merges-de-la-it-02-en-ramas-equivocadas).
- **Jira:** todas las tareas están *Finalizada*, pero el sprint IT-02 sigue activo.
- **Qué queda:** completar el sprint en Jira, proteger las ramas y varios ajustes de documentación (ver [Pendientes](#pendientes)).

## Estado de las ramas

Comprobado el 14/11/2026 a las 03:30, al cerrar la iteración.

- `main` = `2f9bf5b` y su contenido es idéntico al de `develop` (`4f60832`).
- Ninguna rama tiene commits sin integrar.
- Sobre `develop`: 304/304 pruebas, `test:db` 21/21 y `test:monolith` correctos.

| Historia | Rama | Integración en `develop` | En `main` |
| --- | --- | --- | --- |
| US-004 · Recuperar la contraseña (SCRUM-13) | `feature/SCRUM-13-recuperar-contrasena` | `05c7ce5` (con título equivocado, INC-01) | Sí, en la release IT-02 |
| US-006 · Cambiar la contraseña (SCRUM-15) | `feature/SCRUM-15-cambiar-contrasena` | `50ff0c4` | Sí, en la release IT-02 |
| US-008 · Publicar un hallazgo (SCRUM-17) | `SCRUM-17-US-008-Publicar-un-hallazgo` | `d67fc7a` y `4f60832` (INC-09) | Sí, en la release IT-02 |
| US-007 · Login con OAuth (SCRUM-16) | `feature/SCRUM-16-login-oauth` | Descartada, sin commits | No aplica |

## US-004 · Recuperar la contraseña (SCRUM-13)

| Subtarea | Contenido | Commit |
| --- | --- | --- |
| SCRUM-96 · Enlace de recuperación | Tokens de un solo uso guardados con hash SHA-256; caducidad de 30 minutos; límite de 3 solicitudes por hora y correo | `6194329` |
| SCRUM-43 · Servidor | API con correo SMTP local de pruebas; consumo del enlace y revocación de sesiones en una transacción | `e6f1e7b` |
| SCRUM-94 · Pantallas | Pantallas de solicitud y restablecimiento, con comprobación del enlace al abrirlo | `f117c9f` |

Todas las subtareas son de Marcos. La historia entró en `develop` en `05c7ce5`.

## US-006 · Cambiar la contraseña desde el perfil (SCRUM-15)

| Subtarea | Contenido | Commit |
| --- | --- | --- |
| SCRUM-45 · Servidor | `POST /api/profile/me/password` con `{ actual, nueva, confirmacion }`. Usa la regla de fortaleza del registro y hash Argon2id. Cierra las demás sesiones y registra el cambio en una sola sentencia SQL | `e9d10bf` |
| SCRUM-97 · Formulario | Sección "Contraseña" en Mi perfil, con validación en cliente, errores por campo y mensajes para 401, 409 y 429. Reasignada de Samuel a Raúl | `4c68d48` |
| SCRUM-99 · Contraseña actual y bloqueo | Verifica la contraseña actual. Bloquea 15 minutos tras 5 fallos consecutivos por cuenta, y limita a 20 peticiones por IP | `aca2b4f` |
| SCRUM-44 · Validación del PO | Validada el 14/11; aclaración del límite de intentos en la spec | `074abb6` |

- **Integración:** al traer `develop` (`96195a7`) se resolvieron los conflictos con US-004.
  - Migraciones renumeradas a `005-cambios-contrasena.sql` y `006-bloqueo-contrasena.sql`.
  - Una única función `validatePassword` para registro, recuperación y cambio.
- **Criterios:** cubre AC-01 a AC-07, AC-09 y AC-10. El AC-08 no aplica al descartarse US-007.
- **Merge en `develop`:** `50ff0c4`.

## US-008 · Publicar un hallazgo (SCRUM-17)

| Subtarea | Contenido | Commit |
| --- | --- | --- |
| SCRUM-49 · Servidor (Marcos) | `GET /api/hallazgos/opciones` y `POST /api/hallazgos` (multipart). Validación de datos y de fotos con Sharp: formato real, sin metadatos y 16 megapíxeles como máximo | `2a77295` |
| SCRUM-105 · Tablas y fotos (Raúl) | Migración `007-hallazgos.sql`. Hallazgo, rasgos privados (tabla aparte) y fotos (BYTEA) se guardan en una sola transacción, que vuelve a comprobar cuenta, facultad y categoría | `05a2b02` |
| SCRUM-103 · Formulario (Raúl) | Pantalla `#publicar-hallazgo` con facultad, categoría, descripción, fecha, coordenadas o ubicación del dispositivo, punto de entrega, rasgos privados y de 1 a 5 fotos. Publicar deja de exigir el rol de Conserje. Añadido `npm run db:seed-dev`. Reasignada de Samuel a Raúl | `95f383d` |

- **Integración:** en dos PR, `d67fc7a` y `4f60832` (ver INC-09).
- **Criterios:** cubre AC-01 a AC-08.
- **Limitación conocida:** el servidor compara la fecha del hallazgo con el día en UTC. Entre las 00:00 y la 01:00 o las 02:00 (hora de España), rechaza la fecha de hoy como si fuera futura.

## US-007 · Login con OAuth (SCRUM-16)

- Descartada por el Product Owner el 14/11.
- Tenía 9 h-p repartidas en 5 subtareas y ninguna tenía trabajo registrado.
- El 15/11 la historia y sus subtareas (SCRUM-46, 47, 100, 101 y 102) se pasaron a *Finalizada* en Jira, sin trabajo realizado.

## Cierre de la IT-02

- **Release `develop` → `main`:** `2f9bf5b`, *"Versión final del sprint IT-02: todos los requisitos integrados"*.
- **Antes del merge** se hizo una prueba de merge sin conflictos y se volvieron a ejecutar todas las pruebas sobre `develop`.
- **Tras desplegar:** `npm run db:migrate`, que aplica las migraciones 004 a 007. En desarrollo, también `npm run db:seed-dev`.
- **Jira:** el 15/11 se pasaron a *Finalizada* las tareas de QA y validación que quedaban: SCRUM-42 y SCRUM-48 (PO), SCRUM-95, SCRUM-98 y SCRUM-104 (QA).

## Decisiones

| Fecha | Decisión | Motivo |
| --- | --- | --- |
| 15/11 | Cerrar en Jira las tareas pendientes de la IT-02, incluidas las subtareas de US-007 (como *Finalizada*) | Dejar el sprint limpio antes del cierre de la IT-03 |
| 14/11 | Publicar hallazgos no exige de momento el rol de Conserje: cualquier usuario autenticado publica y elige la facultad | La gestión de roles y asignaciones (US-024 y US-025) llega en la IT-05. `requireConserje` y `asignaciones_conserje` quedan preparados. Pendiente de anotar en la spec |
| 14/11 | Fotos de los hallazgos en PostgreSQL (BYTEA), no en disco | Hallazgo y fotos se guardan en una transacción: si falla, no queda nada ni hay archivos huérfanos (AC-08) |
| 14/11 | La migración 007 crea el mínimo de `facultades`, `categorias` y `asignaciones_conserje`, sin datos | US-008 los necesita y US-023 y US-025 no llegan hasta la IT-04 y la IT-05 |
| 14/11 | Script `db:seed-dev`, solo para desarrollo, con 4 facultades y 7 categorías | Sin él no se puede probar US-008 hasta que exista la administración de US-023 |
| 14/11 | US-008 sustituye a US-007 en la IT-02 | Es *Must*; con ella la IT-02 sube de 26 a 40 h-p, justo la capacidad |
| 14/11 | Raúl asume SCRUM-97 y SCRUM-103 | Samuel no estaba disponible |
| 14/11 | No reescribir `main` ni `develop` tras INC-01; integrar US-006 en `develop` y cuadrar en el cierre de la IT-02 | Un `revert` del merge en `main` haría que US-006 no volviera a aplicarse en el cierre; un `push --force` reescribe una rama compartida |
| 14/11 | Descartar US-007 (OAuth) | Prioridad *Could*; el proveedor de la UEx exige permisos que el equipo no tiene; la spec lo prevé (AC-06) |
| 14/11 | Quien integre en segundo lugar US-004 o US-006 renumera sus migraciones y unifica la función de fortaleza de contraseña | Las dos ramas crean una migración `004` y extraen la misma regla con nombres distintos |
| 14/11 | Cada historia se integra en `develop` al terminar sus subtareas, sin esperar al resto | Lo pide el guion; solo el cierre a `main` espera a todas |
| 14/11 | Bloqueo de US-006 por cuenta: 5 fallos, 15 minutos, guardado en PostgreSQL, más límite por IP | Un contador por sesión se salta iniciando sesión de nuevo; en memoria se pierde al reiniciar |
| 14/11 | Contrato `POST /api/profile/me/password` fijado antes de programar | Permite hacer el formulario en paralelo; no había subtarea de diseño técnico |
| 13/11 | Ramas de la IT-02 con formato `feature/SCRUM-XX-descripcion`, creadas desde `develop` y sin ñ | El guion exige el prefijo y la clave; la ñ da problemas en PowerShell |

## Incidencias

| ID | Fecha | Incidencia | Estado |
| --- | --- | --- | --- |
| INC-01 | 14/11 | Merges de la IT-02 en ramas equivocadas: US-004 entró en `develop` con el título de US-006, y US-006 entró en `main` | Cerrada: US-006 integrada en `develop` (`50ff0c4`) y `main` cuadrada con la release `2f9bf5b` |
| INC-09 | 14/11 | La PR de US-008 se mergeó (`d67fc7a`) sin el commit de SCRUM-103, que seguía en local | Cerrada: segunda PR (`4f60832`) |
| INC-02 | 14/11 | US-004 entró en `develop` sin el paso de traer `develop` a su rama | Sin efecto: no hubo conflictos |
| INC-04 | 14/11 | SCRUM-96 asignada a Ángel pero commiteada por Marcos | Pendiente de reflejar en Jira |

### INC-01: merges de la IT-02 en ramas equivocadas

**Qué pasó.** El 14/11 se hicieron desde GitHub dos merges con el mismo título, *"SCRUM-15 #comment Requisito integrado en develop #listo"*:

| Hora | Merge | Destino | Rama que entró |
| --- | --- | --- | --- |
| 01:42 | `05c7ce5` | `develop` | `feature/SCRUM-13-recuperar-contrasena` (US-004) |
| 01:49 | `6203f3b` | `main` | `feature/SCRUM-15-cambiar-contrasena` (US-006) |

**Causa.** En las PR no se comprobaron los selectores *base* y *compare*. La primera tenía como origen la rama de US-004 y la segunda tenía `main` como base.

**Impacto.**

- No se perdió código.
- Durante unas horas, `main` contenía US-006 pero no US-004.
- Jira asocia a SCRUM-15 un merge que no es suyo.
- Incumplía el guion (a `main` solo se llega desde `develop`) y el §5.3 de la constitución.

**Corrección.**

1. No se reescribió ninguna rama.
2. US-006 se integró en `develop` siguiendo el guion.
   - Se trajo `develop` a su rama (`96195a7`) y se resolvieron los conflictos con US-004.
   - Después, PR con base `develop` (`50ff0c4`).
3. La release de la IT-02 (`2f9bf5b`) dejó `main` con el mismo contenido que `develop`.

**Prevención.**

- Proteger `main` y `develop` en GitHub (*Settings → Branches*): PR obligatoria con 1 aprobación, sin poder saltarse la regla.
- Antes de pulsar *Merge*, comprobar que *base* es `develop` y *compare* es la rama de la historia.

### INC-09: PR de US-008 mergeada sin una subtarea

**Qué pasó.**

- La PR de US-008 se mergeó en `develop` (`d67fc7a`, 03:06) con solo SCRUM-49 y SCRUM-105.
- El trabajo de SCRUM-103 (formulario, permiso para usuarios normales y `db:seed-dev`) estaba terminado y probado, pero sin commitear.
- Durante ese tiempo, `develop` exigía el rol de Conserje y no tenía pantalla.
- La descripción de la PR mencionaba un formulario que no incluía.

**Corrección.** Se commiteó SCRUM-103 (`95f383d`), se trajo `develop` a la rama (`ed49d77`) y se integró con una segunda PR (`4f60832`, 03:22), antes de la release.

**Prevención.** Antes de aprobar o mergear una PR, revisar en la pestaña *Commits* que están todas las subtareas de la historia. Quien crea la PR comprueba antes `git status` y que tiene la rama subida.

## Pendientes

- [x] Tareas sueltas de QA y validación (SCRUM-42, 48, 95, 98 y 104): *Finalizada* el 15/11
- [x] Historia y subtareas de US-007: *Finalizada* el 15/11
- [ ] Completar el sprint IT-02 en Jira, que sigue activo
- [ ] Proteger `main` y `develop` en GitHub (INC-01)
- [ ] Anotar en `specs/EP-002/spec.md` la decisión de que cualquier usuario autenticado publica hallazgos (PO)
- [ ] Corregir la comparación de la fecha del hallazgo en UTC (limitación de US-008)
- [ ] Registrar el descarte de US-007 y la entrada de US-008 en `specs/product/goals.md` (líneas 185 y 191), en `specs/EP-001/spec.md`, en el ProjectLibre y en el Excel
- [ ] Reflejar en Jira la asignación real de SCRUM-96 (INC-04)
- [ ] Ajustes en Jira: título de SCRUM-97 y de SCRUM-196
