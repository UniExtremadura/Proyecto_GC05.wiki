# Informe de seguimiento: IT-01 e IT-02

**Fecha:** 14/11/2026 · **Elaborado por:** Raúl Rosado (DevOps/QA) · **Proyecto:** Lost&Found UEx, Grupo GC05

Las dos iteraciones están cerradas en `main`.

- **IT-01:** registro, inicio y cierre de sesión, perfil y CI.
- **IT-02:**
  - Recuperación de contraseña (US-004), cambio de contraseña (US-006) y publicación de hallazgos (US-008).
  - US-007 (OAuth) se descartó y la sustituyó US-008.
  - La release `2f9bf5b` dejó `main` con el mismo contenido que `develop`. Así queda resuelta la [incidencia INC-01](#inc-01-merges-de-la-it-02-en-ramas-equivocadas).
- **Qué queda:** las tareas de QA y de validación del PO que no cuelgan de ninguna historia, la protección de ramas y varios ajustes en Jira (ver [Pendientes](#pendientes)).

## Estado de las ramas

Comprobado el 14/11/2026 a las 03:30.

- `main` = `2f9bf5b` y su contenido es idéntico al de `develop` (`4f60832`).
- Ninguna rama tiene commits sin integrar.
- Sobre `develop`: 304/304 pruebas, `test:db` 21/21 y `test:monolith` correctos.

| Historia | Rama | Integración en `develop` | En `main` |
| --- | --- | --- | --- |
| US-004 · Recuperar la contraseña (SCRUM-13) | `feature/SCRUM-13-recuperar-contrasena` | `05c7ce5` (con título equivocado, INC-01) | Sí, en la release IT-02 |
| US-006 · Cambiar la contraseña (SCRUM-15) | `feature/SCRUM-15-cambiar-contrasena` | `50ff0c4` | Sí, en la release IT-02 |
| US-008 · Publicar un hallazgo (SCRUM-17) | `SCRUM-17-US-008-Publicar-un-hallazgo` | `d67fc7a` y `4f60832` (INC-09) | Sí, en la release IT-02 |
| US-007 · Login con OAuth (SCRUM-16) | `feature/SCRUM-16-login-oauth` | Descartada, sin commits | No aplica |
| US-009 · Búsqueda de objetos (SCRUM-18) | `feature/SCRUM-18-busqueda-objetos` | IT-03, sin commits | No |

## IT-01

### Historias entregadas

| Historia | Contenido principal | Validación |
| --- | --- | --- |
| US-001 · Registro (SCRUM-10) | Alta con nombre, apellidos, correo y contraseña; hash Argon2id; límite de peticiones | QA: 20/20 casos de la API. PO: validada |
| US-002 · Inicio de sesión (SCRUM-11) | Sesiones persistentes en PostgreSQL (tabla `sesiones`), cookie HttpOnly y SameSite=Lax | QA: 9/9 casos, más cuenta desactivada y persistencia. PO: validada el 13/11 |
| US-003 · Cierre de sesión (SCRUM-12) | `POST /api/auth/logout`, portada y botón de cierre | PO: validada el 13/11 |
| US-005 · Perfil (SCRUM-14) | `GET` y `PATCH /api/profile/me`, middleware `requireAuth`, validación de teléfono y pantalla de perfil | QA: 10/10 casos de extremo a extremo |

Las pruebas de QA se hicieron con una instancia temporal de PostgreSQL y solo con datos ficticios (R-03).

### Integración y cierre

- **Integración en `develop`:**
  - 4 PR en orden (US-001, US-002, US-005, US-003), con *Create a merge commit*.
  - Revisión posterior sobre `develop`: 115/115 pruebas, build, `test:db` y `test:monolith` correctos.
- **Cierre en `main`:** merge `a5b42f1`, *"Versión final del sprint IT-01: todos los requisitos integrados"*.
- **CI con GitHub Actions (SCRUM-196):** ejecuta `npm ci`, `npm run build` y `npm test` en cada push y en cada PR a `develop` y `main`.
- **Convenciones del guion documentadas:**
  - Agente de smart commits de Copilot (`.github/agents/jira-smartcommit-generator.agent.md`).
  - Chuleta del procedimiento para el equipo.

## IT-02

### US-004 · Recuperar la contraseña (SCRUM-13)

| Subtarea | Contenido | Commit |
| --- | --- | --- |
| SCRUM-96 · Enlace de recuperación | Tokens de un solo uso guardados con hash SHA-256; caducidad de 30 minutos; límite de 3 solicitudes por hora y correo | `6194329` |
| SCRUM-43 · Servidor | API con correo SMTP local de pruebas; consumo del enlace y revocación de sesiones en una transacción | `e6f1e7b` |
| SCRUM-94 · Pantallas | Pantallas de solicitud y restablecimiento, con comprobación del enlace al abrirlo | `f117c9f` |

Todas las subtareas son de Marcos. La historia entró en `develop` en `05c7ce5`.

### US-006 · Cambiar la contraseña desde el perfil (SCRUM-15)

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

### US-008 · Publicar un hallazgo (SCRUM-17)

| Subtarea | Contenido | Commit |
| --- | --- | --- |
| SCRUM-49 · Servidor (Marcos) | `GET /api/hallazgos/opciones` y `POST /api/hallazgos` (multipart). Validación de datos y de fotos con Sharp: formato real, sin metadatos y 16 megapíxeles como máximo | `2a77295` |
| SCRUM-105 · Tablas y fotos (Raúl) | Migración `007-hallazgos.sql`. Hallazgo, rasgos privados (tabla aparte) y fotos (BYTEA) se guardan en una sola transacción, que vuelve a comprobar cuenta, facultad y categoría | `05a2b02` |
| SCRUM-103 · Formulario (Raúl) | Pantalla `#publicar-hallazgo` con facultad, categoría, descripción, fecha, coordenadas o ubicación del dispositivo, punto de entrega, rasgos privados y de 1 a 5 fotos. Publicar deja de exigir el rol de Conserje. Añadido `npm run db:seed-dev`. Reasignada de Samuel a Raúl | `95f383d` |

- **Integración:** en dos PR, `d67fc7a` y `4f60832` (ver INC-09).
- **Criterios:** cubre AC-01 a AC-08.
- **Limitación conocida:** el servidor compara la fecha del hallazgo con el día en UTC. Entre las 00:00 y la 01:00 o las 02:00 (hora de España), rechaza la fecha de hoy como si fuera futura.

### US-007 · Login con OAuth (SCRUM-16)

- Descartada por el Product Owner el 14/11; la historia está en estado *Cerrada*.
- Tenía 9 h-p repartidas en 5 subtareas y ninguna tenía trabajo registrado.

### Cierre de la IT-02

- **Release `develop` → `main`:** `2f9bf5b`, *"Versión final del sprint IT-02: todos los requisitos integrados"*.
- **Antes del merge** se hizo una prueba de merge sin conflictos y se volvieron a ejecutar todas las pruebas sobre `develop`.
- **Tras desplegar:** `npm run db:migrate`, que aplica las migraciones 004 a 007. En desarrollo, también `npm run db:seed-dev`.

## Decisiones

| Fecha | Decisión | Motivo |
| --- | --- | --- |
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
| 13/11 | `git config merge.ff false` y `git config pull.ff only` en cada repositorio | El primero lo exige el guion; el segundo evita merges accidentales al hacer `git pull` |
| 13/11 | El CI es una tarea propia (SCRUM-196) y entra por `develop` | Nada entra directamente en `main`; el guion pide CI configurado |
| 13/11 | No restaurar los documentos retirados de `develop` | Se borraron a propósito y el equipo tiene copia |
| 13/11 | PR de la IT-01 en orden US-001, US-002, US-005, US-003 con *Create a merge commit* | Las ramas se contenían unas a otras; *Squash* duplicaría commits |
| 12/11 | Pantalla de perfil base, con la integración HTTP en `client/src/api/profile.js` | La pantalla era de Samuel (SCRUM-41); así no tenía que volver a integrar el backend |
| 12/11 | Campos protegidos del perfil (`email`, `rol`, `id`, `activo`) rechazados con 400 | Hace visible cualquier intento de cambiarlos |
| 12/11 | Nombre y apellidos obligatorios en el registro | El perfil necesita esos datos desde el alta |

## Incidencias

| ID | Fecha | Incidencia | Estado |
| --- | --- | --- | --- |
| INC-01 | 14/11 | Merges de la IT-02 en ramas equivocadas: US-004 entró en `develop` con el título de US-006, y US-006 entró en `main` | Cerrada: US-006 integrada en `develop` (`50ff0c4`) y `main` cuadrada con la release `2f9bf5b` |
| INC-09 | 14/11 | La PR de US-008 se mergeó (`d67fc7a`) sin el commit de SCRUM-103, que seguía en local | Cerrada: segunda PR (`4f60832`) |
| INC-02 | 14/11 | US-004 entró en `develop` sin el paso de traer `develop` a su rama | Sin efecto: no hubo conflictos |
| INC-03 | 14/11 | Validaciones del PO de la IT-01 integradas en `develop` después del cierre en `main` | Cerrada: llegaron a `main` en la release de la IT-02 |
| INC-04 | 14/11 | SCRUM-96 asignada a Ángel pero commiteada por Marcos | Pendiente de reflejar en Jira |
| INC-05 | 13/11 | `#listo` no pasa ninguna tarea a Finalizada; `#time` y `#comment` sí se aplican | Abierta: se cierran a mano. Descartados como causa el correo, el mensaje multilínea y el nombre de la transición ("Listo", id 41) |
| INC-06 | 13/11 | Dos merges de cierre de la IT-01 en `main` (`4c9f01d` y `a5b42f1`) | Cerrada: contenido idéntico |
| INC-07 | 13/11 | `git pull` creó un merge innecesario tras configurar `merge.ff false` | Cerrada: añadido `pull.ff only` |
| INC-08 | 13/11 | Desviaciones del guion en la IT-01 (ver detalle) | Cerrada: no se reescribe el historial; procedimiento documentado para la IT-02 |

### INC-08: desviaciones del guion en la IT-01

- Commits sin clave de Jira: `8da461c` y `d892c73`.
- Varios commits para una misma subtarea: SCRUM-35 y SCRUM-93.
- Merges con el título por defecto de GitHub.
- Merges desde otras ramas feature en vez de desde `develop`: `7e70694`, `9d68a55` y `0ecc5a7`.
- `#done` en lugar de `#listo`, y `#time 30` sin unidad.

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

- [ ] Proteger `main` y `develop` en GitHub (INC-01)
- [ ] Anotar en `specs/EP-002/spec.md` la decisión de que cualquier usuario autenticado publica hallazgos (PO)
- [ ] Corregir la comparación de la fecha del hallazgo en UTC (limitación de US-008)
- [ ] Tareas sueltas de la IT-02 que siguen *Por hacer* y no cuelgan de ninguna historia. Hacerlas, engancharlas a su historia o cerrarlas con un comentario:
  - [ ] Validaciones del PO: SCRUM-42 (US-004) y SCRUM-48 (US-008)
  - [ ] QA: SCRUM-95 (US-004), SCRUM-98 (US-006) y SCRUM-104 (US-008)
  - [ ] SCRUM-46 y SCRUM-101 (US-007)
- [ ] Cerrar las subtareas de US-007 que siguen abiertas: SCRUM-47, SCRUM-100 y SCRUM-102
- [ ] Registrar el descarte de US-007 y la entrada de US-008 en `specs/product/goals.md` (líneas 185 y 191), en `specs/EP-001/spec.md`, en el ProjectLibre y en el Excel
- [ ] IT-01: tareas pendientes en Jira, y completar el sprint en Jira, que sigue activo:
  - [ ] SCRUM-87 y SCRUM-89 (QA de inicio y cierre de sesión)
  - [ ] SCRUM-91 (prueba del perfil)
  - [ ] SCRUM-36 (seguimiento del SM)
- [ ] Revisar con quien administre Jira por qué `#listo` no transiciona (INC-05)
- [ ] Ajustes en Jira: título de SCRUM-97, título de SCRUM-196, asignación de SCRUM-96 y fechas de la IT-03 (se solapan con la IT-02)
- [ ] Confirmar la aprobación del PO para pedir nombre y apellidos en el registro