# Informe de seguimiento: IT-01 e IT-02

**Fecha:** 14/11/2026 · **Elaborado por:** Raúl Rosado (DevOps/QA) · **Proyecto:** Lost&Found UEx, Grupo GC05

La IT-01 está cerrada en `main`, con registro, inicio y cierre de sesión, perfil y CI. En la IT-02, US-004 está integrada en `develop` y US-006 está terminada, pero falta integrarla en `develop`: por error se mergeó en `main` (ver [incidencia INC-01](#inc-01-merges-de-la-it-02-en-ramas-equivocadas)). US-007 se ha descartado.

## Estado de las ramas

A fecha 14/11/2026: `develop` = `05c7ce5`, `main` = `6203f3b`.

| Historia | Rama | Estado | ¿En `develop`? | ¿En `main`? |
| --- | --- | --- | --- | --- |
| US-004 · Recuperar la contraseña (SCRUM-13) | `feature/SCRUM-13-recuperar-contrasena` | 3 subtareas hechas | Sí (`05c7ce5`) | No |
| US-006 · Cambiar la contraseña (SCRUM-15) | `feature/SCRUM-15-cambiar-contrasena` | 3 subtareas hechas y validada por el PO | **No** | Sí, por error (`6203f3b`) |
| US-007 · Login con OAuth (SCRUM-16) | `feature/SCRUM-16-login-oauth` | Descartada por el PO, sin commits | No aplica | No aplica |
| US-009 · Búsqueda de objetos (SCRUM-18) | `feature/SCRUM-18-busqueda-objetos` | Sin commits todavía | No | No |
| US-008 · Publicar un hallazgo (SCRUM-17) | Sin rama | En estudio para sustituir a US-007 | No | No |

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

- Integración en `develop` mediante 4 PR en orden (US-001, US-002, US-005, US-003) con *Create a merge commit*. Revisión posterior sobre `develop`: 115/115 pruebas, build, `test:db` y `test:monolith` correctos.
- Cierre en `main` con el merge `a5b42f1`, *"Versión final del sprint IT-01: todos los requisitos integrados"*.
- CI con GitHub Actions (SCRUM-196): `npm ci`, `npm run build` y `npm test` en cada push y PR a `develop` y `main`.
- Convenciones del guion documentadas: agente de smart commits de Copilot (`.github/agents/jira-smartcommit-generator.agent.md`) y chuleta del procedimiento para el equipo.

## IT-02

### US-006 · Cambiar la contraseña desde el perfil (SCRUM-15)

| Subtarea | Contenido | Commit |
| --- | --- | --- |
| SCRUM-45 · Servidor | `POST /api/profile/me/password` con `{ actual, nueva, confirmacion }`. Regla de fortaleza del registro, hash Argon2id, y cierre de las demás sesiones y registro del cambio en una sola sentencia SQL (migración `cambios-contrasena`) | `e9d10bf` |
| SCRUM-97 · Formulario | Sección "Contraseña" en Mi perfil con validación en cliente, errores por campo y mensajes para 401, 409 y 429. Reasignada de Samuel a Raúl | `4c68d48` |
| SCRUM-99 · Contraseña actual y bloqueo | Verificación de la contraseña actual; bloqueo de 15 minutos tras 5 fallos consecutivos por cuenta (migración `bloqueo-contrasena`) y límite de 20 peticiones por IP | `aca2b4f` |
| SCRUM-44 · Validación del PO | Validada el 14/11; aclaración del límite de intentos en la spec | `074abb6` |

Cubre AC-01 a AC-07, AC-09 y AC-10. AC-08 no aplica al descartarse US-007. Verificación: 151 pruebas, `test:db`, `test:monolith` y dos pruebas de extremo a extremo con sesiones reales.

### US-004 · Recuperar la contraseña (SCRUM-13)

Subtareas SCRUM-96 (tokens de un solo uso con hash SHA-256), SCRUM-43 (API con correo SMTP local de pruebas) y SCRUM-94 (pantallas de recuperación), de Marcos. Integrada en `develop` en `05c7ce5`; sobre `develop` pasan 195/195 pruebas y el build compila. QA pendiente (SCRUM-95).

### US-007 · Login con OAuth (SCRUM-16)

Descartada por el Product Owner el 14/11. Tenía 9 h-p en 5 subtareas, sin trabajo registrado: SCRUM-46 y SCRUM-101 cuelgan de las tareas de review y de pruebas de la IT-02, no de la historia.

## Decisiones

| Fecha | Decisión | Motivo |
| --- | --- | --- |
| 14/11 | No reescribir `main` ni `develop` tras INC-01; integrar US-006 en `develop` y cuadrar en el cierre de la IT-02 | Un `revert` del merge en `main` haría que US-006 no volviera a aplicarse en el cierre; un `push --force` reescribe una rama compartida |
| 14/11 | Descartar US-007 (OAuth) | Prioridad *Could*; el proveedor de la UEx exige permisos que el equipo no tiene; la spec lo prevé (AC-06) |
| 14/11 | Estudiar US-008 como sustituta en la IT-02 | Es *Must*; con ella la IT-02 sube de 26 a 40 h-p, justo la capacidad |
| 14/11 | Quien integre en segundo lugar US-004 o US-006 renumera sus migraciones y unifica la función de fortaleza de contraseña | Las dos ramas crean una migración `004` y extraen la misma regla con nombres distintos |
| 14/11 | Cada historia se integra en `develop` al terminar sus subtareas, sin esperar al resto | Lo pide el guion; solo el cierre a `main` espera a todas |
| 14/11 | Bloqueo de US-006 por cuenta: 5 fallos, 15 minutos, guardado en PostgreSQL, más límite por IP | Un contador por sesión se salta iniciando sesión de nuevo; en memoria se pierde al reiniciar |
| 14/11 | Raúl asume SCRUM-97 | Samuel no estaba disponible |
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
| INC-01 | 14/11 | Merges de la IT-02 en ramas equivocadas: US-004 entró en `develop` con el título de US-006, y US-006 entró en `main` | Abierta: ver detalle |
| INC-02 | 14/11 | US-004 entró en `develop` sin el paso de traer `develop` a su rama | Sin efecto: no hubo conflictos |
| INC-03 | 14/11 | Validaciones del PO de la IT-01 integradas en `develop` después del cierre en `main` | Llegan a `main` en el cierre de la IT-02 |
| INC-04 | 14/11 | SCRUM-96 asignada a Ángel pero commiteada por Marcos | Pendiente de reflejar en Jira |
| INC-05 | 13/11 | `#listo` no pasa ninguna tarea a Finalizada; `#time` y `#comment` sí se aplican | Abierta: cierre manual. Descartados como causa el correo, el mensaje multilínea y el nombre de la transición ("Listo", id 41) |
| INC-06 | 13/11 | Dos merges de cierre de la IT-01 en `main` (`4c9f01d` y `a5b42f1`) | Cerrada: contenido idéntico |
| INC-07 | 13/11 | `git pull` creó un merge innecesario tras configurar `merge.ff false` | Cerrada: añadido `pull.ff only` |
| INC-08 | 13/11 | Desviaciones del guion en la IT-01: commits sin clave (`8da461c`, `d892c73`), varios commits por subtarea (SCRUM-35, SCRUM-93), merges con el título por defecto de GitHub, merges de otras ramas feature en vez de `develop` (`7e70694`, `9d68a55`, `0ecc5a7`), `#done` en vez de `#listo` y `#time 30` sin unidad | Cerrada: no se reescribe el historial; procedimiento documentado para la IT-02 |

### INC-01: merges de la IT-02 en ramas equivocadas

**Qué pasó.** El 14/11 se hicieron desde GitHub dos merges con el mismo título, *"SCRUM-15 #comment Requisito integrado en develop #listo"*:

| Hora | Merge | Destino | Rama que entró |
| --- | --- | --- | --- |
| 01:42 | `05c7ce5` | `develop` | `feature/SCRUM-13-recuperar-contrasena` (US-004) |
| 01:49 | `6203f3b` | `main` | `feature/SCRUM-15-cambiar-contrasena` (US-006) |

**Causa.** En las PR no se comprobaron los selectores *base* y *compare*: la primera tenía como origen la rama de US-004, y la segunda tenía `main` como base.

**Impacto.**

- No se ha perdido código, y `develop` funciona (195/195 pruebas, build correcto).
- `main` ya no representa solo la versión de la IT-01: contiene US-006 pero no US-004.
- Jira asocia a SCRUM-15 un merge que no es suyo, y SCRUM-13 no tiene el suyo.
- Incumple el guion (a `main` solo se llega desde `develop`) y el §5.3 de la constitución (no hay cambios directos en la rama principal).

**Corrección.**

1. No se reescribe ninguna rama.
2. US-006 se integra en `develop` siguiendo el guion: se trae `develop` a su rama, se resuelven los conflictos con US-004 (renumerando sus migraciones a `005` y `006` y unificando la función de contraseña) y se abre una PR revisada con base `develop`.
3. En el cierre de la IT-02, el merge de `develop` a `main` deja las dos ramas con el mismo contenido.
4. Comentarios en SCRUM-13 y SCRUM-15 con los dos hashes.

**Prevención.**

- Proteger `main` y `develop` en GitHub (*Settings → Branches*): PR obligatoria con 1 aprobación, sin poder saltarse la regla.
- Antes de pulsar *Merge*, comprobar que *base* es `develop` y *compare* es la rama de la historia.
- Llevar la incidencia a la retrospectiva de la IT-02.

## Pendientes

- [ ] Integrar US-006 en `develop` (INC-01, pasos 2 y 4)
- [ ] Proteger `main` y `develop` en GitHub
- [ ] Decidir si US-008 entra en la IT-02 y actualizar `specs/product/goals.md` (líneas 185 y 191), el ProjectLibre y el Excel
- [ ] Registrar el descarte de US-007 en Jira (historia y sus 5 subtareas, incluidas SCRUM-46 y SCRUM-101) y en `specs/EP-001/spec.md`
- [ ] QA de US-004 (SCRUM-95) y pasada de QA de US-006 por otra persona
- [ ] QA pendiente de la IT-01 en Jira: SCRUM-87 (inicio de sesión) y SCRUM-89 (cierre de sesión)
- [ ] Revisar con quien administre Jira por qué `#listo` no transiciona (INC-05)
- [ ] Ajustes en Jira: título de SCRUM-97 (Raúl), título de SCRUM-196 (IT-01), tarea duplicada SCRUM-195 y asignación de SCRUM-96
- [ ] Confirmar la aprobación del PO para pedir nombre y apellidos en el registro
