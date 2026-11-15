# Informe de seguimiento: IT-01

**Fecha:** 15/11/2026 · **Elaborado por:** Raúl Rosado (DevOps/QA) · **Proyecto:** Lost&Found UEx, Grupo GC05

Siguiente iteración: [[Informe de IT‐02]]

La IT-01 está cerrada en `main` y su sprint está completado en Jira (14/11).

- **Historias:** registro (US-001), inicio de sesión (US-002), cierre de sesión (US-003) y perfil (US-005).
- **Además:** integración continua con GitHub Actions (SCRUM-196) y convenciones del guion documentadas.
- **Qué queda:** nada propio de la iteración; las incidencias abiertas se siguen en los informes posteriores (ver [Pendientes](#pendientes)).

## Historias entregadas

| Historia | Contenido principal | Validación |
| --- | --- | --- |
| US-001 · Registro (SCRUM-10) | Alta con nombre, apellidos, correo y contraseña; hash Argon2id; límite de peticiones | QA: 20/20 casos de la API. PO: validada |
| US-002 · Inicio de sesión (SCRUM-11) | Sesiones persistentes en PostgreSQL (tabla `sesiones`), cookie HttpOnly y SameSite=Lax | QA: 9/9 casos, más cuenta desactivada y persistencia. PO: validada el 13/11 |
| US-003 · Cierre de sesión (SCRUM-12) | `POST /api/auth/logout`, portada y botón de cierre | PO: validada el 13/11 |
| US-005 · Perfil (SCRUM-14) | `GET` y `PATCH /api/profile/me`, middleware `requireAuth`, validación de teléfono y pantalla de perfil | QA: 10/10 casos de extremo a extremo |

Las pruebas de QA se hicieron con una instancia temporal de PostgreSQL y solo con datos ficticios (R-03).

## Ramas

| Historia | Rama |
| --- | --- |
| US-001 · Registro | `feature/SCRUM-10-US-001-Registro` |
| US-002 · Inicio de sesión | `feature/SCRUM-11-US-002-Inicio-Sesion` |
| US-003 · Cierre de sesión | `feature/SCRUM-12-US-003-Cierre-Sesion` |
| US-005 · Perfil | `feature/SCRUM-14-US-005-Gestion-Perfil` |
| CI (SCRUM-196) | `feature/SCRUM-196-CI-integracion-continua` |

Todas están integradas en `develop` y en `main`, sin commits pendientes.

## Integración y cierre

- **Integración en `develop`:**
  - 4 PR en orden (US-001, US-002, US-005, US-003), con *Create a merge commit*.
  - Revisión posterior sobre `develop`: 115/115 pruebas, build, `test:db` y `test:monolith` correctos.
- **Cierre en `main`:** merge `a5b42f1`, *"Versión final del sprint IT-01: todos los requisitos integrados"*.
- **CI con GitHub Actions (SCRUM-196):** ejecuta `npm ci`, `npm run build` y `npm test` en cada push y en cada PR a `develop` y `main`.
- **Convenciones del guion documentadas:**
  - Agente de smart commits de Copilot (`.github/agents/jira-smartcommit-generator.agent.md`).
  - Chuleta del procedimiento para el equipo.
- **Jira:** las tareas que quedaban (SCRUM-36, SCRUM-87, SCRUM-89 y SCRUM-91) están *Finalizada* y el sprint IT-01 se completó el 14/11.

## Decisiones

| Fecha | Decisión | Motivo |
| --- | --- | --- |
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
| INC-05 | 13/11 | `#listo` no pasa todas las tareas a Finalizada; `#time` y `#comment` sí se aplican | Abierta: se cierran a mano. Descartados como causa el correo, el mensaje multilínea y el nombre de la transición ("Listo", id 41). Volvió a pasar en la IT-03 |
| INC-06 | 13/11 | Dos merges de cierre de la IT-01 en `main` (`4c9f01d` y `a5b42f1`) | Cerrada: contenido idéntico |
| INC-07 | 13/11 | `git pull` creó un merge innecesario tras configurar `merge.ff false` | Cerrada: añadido `pull.ff only` |
| INC-08 | 13/11 | Desviaciones del guion en la IT-01 (ver detalle) | Cerrada: no se reescribe el historial; procedimiento documentado para la IT-02 |
| INC-03 | 14/11 | Validaciones del PO de la IT-01 integradas en `develop` después del cierre en `main` | Cerrada: llegaron a `main` en la release de la IT-02 |

### INC-08: desviaciones del guion en la IT-01

- Commits sin clave de Jira: `8da461c` y `d892c73`.
- Varios commits para una misma subtarea: SCRUM-35 y SCRUM-93.
- Merges con el título por defecto de GitHub.
- Merges desde otras ramas feature en vez de desde `develop`: `7e70694`, `9d68a55` y `0ecc5a7`.
- `#done` en lugar de `#listo`, y `#time 30` sin unidad.

## Pendientes

- [x] Tareas de la IT-01 (SCRUM-36, 87, 89 y 91): *Finalizada*
- [x] Completar el sprint IT-01 en Jira (14/11)
- [ ] Confirmar la aprobación del PO para pedir nombre y apellidos en el registro
- [ ] Revisar con quien administre Jira por qué `#listo` no transiciona (INC-05)
