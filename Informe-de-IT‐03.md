# Informe de seguimiento: IT-03

**Fecha:** 15/11/2026 · **Elaborado por:** Raúl Rosado (DevOps/QA) · **Proyecto:** Lost&Found UEx, Grupo GC05

Iteración anterior: [[Informe de IT‐02]]

La IT-03 está cerrada en `main`. La release (`2011388`) se hizo el 15/11, y las pruebas de QA, la integración y las ceremonias del sprint están completadas. El sprint termina en Jira el 18/11.

- **Historias:** búsqueda de hallazgos (US-009), gestión de hallazgos propios (US-010), publicación de avisos de pérdida (US-013) y feed de avisos (US-014). Todas *Finalizada* en Jira.
- **Cambio respecto al plan:** `specs/product/goals.md` preveía US-009 en la IT-02 y US-011 en la IT-03. US-009 se hizo en la IT-03 (la IT-02 incorporó US-008 en su lugar) y US-011 (SCRUM-20) sigue sin empezar.
- **Qué queda:** ajustes de documentación, de Jira y de GitHub (ver [Pendientes](#pendientes)).

## Estado de las ramas

Comprobado el 15/11/2026, tras la release.

- `main` = `2011388` (release de la IT-03) y su contenido es idéntico al de `develop` (`01e3c03`).
- Ninguna rama feature tiene commits sin integrar.
- Sobre `develop`: 496/496 pruebas, `test:db` 65/65 y `test:monolith` correctos.
- Migraciones hasta `009-avisos.sql`. Tras traer `develop` o `main` hay que ejecutar `npm run db:migrate` (ver [INC-11](#incidencias)).

| Historia | Rama | Integración en `develop` | En `main` |
| --- | --- | --- | --- |
| US-009 · Búsqueda de objeto perdido (SCRUM-18) | `feature/SCRUM-18-US-009-Busqueda-Objeto-Perdido` | `10c9af5` | Sí, en la release IT-03 |
| US-010 · Gestionar un hallazgo propio (SCRUM-19) | `feature/SCRUM-19-US-010-Gestionar-Hallazgo-Propio` | `8722a82` | Sí, en la release IT-03 |
| US-013 · Publicar un aviso de pérdida (SCRUM-21) | `feature/SCRUM-21-US-013-Publicar-Aviso-Perdida` | `fa5bf3b` | Sí, en la release IT-03 |
| US-014 · Consultar el feed de avisos (SCRUM-22) | `feature/SCRUM-22-US-014-Consultar-Feed-Avisos` | `01e3c03` | Sí, en la release IT-03 |

## US-009 · Búsqueda de objeto perdido (SCRUM-18)

| Subtarea | Contenido | Commit |
| --- | --- | --- |
| SCRUM-107 · API de búsqueda y filtros (Raúl, 6 h) | `GET /api/hallazgos` con sesión: solo hallazgos *Activos*, filtros por texto, categoría, facultad y rango de fechas. Paginación con corte fijo (sin duplicados ni huecos si se publica mientras se pagina). Mensajes para cero resultados y página inexistente. Fotos públicas por posición y límite de 120 búsquedas por minuto | `a287738` |
| SCRUM-51 · Pantalla de búsqueda y resultados (Samuel, 4 h) | Pantalla `#buscar-hallazgos` con filtros, paginación y mensajes de estado | `cfcc59e` |

- **Merge en `develop`:** `10c9af5`.
- La búsqueda nunca devuelve rasgos privados, datos del autor ni hallazgos en otro estado. Las coordenadas se redondean a 3 decimales.

## US-010 · Gestionar un hallazgo propio (SCRUM-19)

| Subtarea | Contenido | Commit |
| --- | --- | --- |
| SCRUM-114 · Estados y API de gestión (Ángel, 8 h) | Migración `008-historial-hallazgos.sql`. Detalle, fotos privadas, edición de hallazgos activos y paso a *Devuelto* o *Retirado* con historial | `c8c4b76` (sin formato Smart Commit, INC-10) |
| SCRUM-113 · Pantalla de mis hallazgos (Raúl, 2 h) | Pantalla `#mis-hallazgos`: listado propio en cualquier estado, detalle con fotos, rasgos privados e historial, edición enviando solo los cambios, y devolver o retirar con motivo y confirmación. Añadido `GET /api/hallazgos/mios` | `b6cf409` |

- **Integración:** al traer `develop` (`87b399f`) se resolvieron conflictos en 4 archivos con US-009 y una ruta duplicada de fotos (INC-12).
- **Corrección incluida:** la fecha del detalle se desplazaba un día por la zona horaria. Ahora se devuelve como texto `AAAA-MM-DD`.
- **Merge en `develop`:** `8722a82`.

## US-013 · Publicar un aviso de pérdida (SCRUM-21)

| Subtarea | Contenido | Commit |
| --- | --- | --- |
| SCRUM-109 · API y tabla de avisos (Marcos, 3,5 h) | Migración `009-avisos.sql` (`centros`, `avisos` y `aviso_datos_privados`). `GET /api/avisos/opciones` y `POST /api/avisos` con validación, sesión y guardado en una transacción. Rasgos y contacto en tabla aparte | `ec0341e` |
| SCRUM-52 · Formulario de aviso (Luis, 3,5 h) | Formulario conectado a la API, con centros filtrados por facultad, contacto voluntario y aviso de AC-07 | `08a3a4d` |

- **Integración:** `develop` traído a la rama en `bca3d79`; merge en `develop` en `fa5bf3b`.

## US-014 · Consultar el feed de avisos (SCRUM-22)

| Subtarea | Contenido | Commit |
| --- | --- | --- |
| SCRUM-57 · Feed de avisos, API y pantalla (Samuel, 4 h) | `GET /api/avisos` paginado con avisos activos y pantalla del feed. Nunca devuelve los datos privados del aviso | `c975333` |

- **Merge en `develop`:** `01e3c03`. La rama partía del último `develop`, así que no hizo falta el merge previo.
- Las 6 pruebas de PostgreSQL que Samuel dejó sin ejecutar se ejecutaron el 15/11 sobre `develop`: correctas.

## Comprobaciones de QA

- **Automáticas sobre `develop` (15/11):** 496/496 pruebas, `test:db` 65/65 y `test:monolith` correctos.
- **Manuales (SCRUM-187):** completadas el 15/11 sobre `main` = `develop` (`2011388`), sin errores en las funcionalidades de la IT-03. Prueba previa de avisos contra el servidor de desarrollo con un usuario ficticio: publicar (201) y consultar el feed (200) correctos, después de aplicar las migraciones (INC-11).
- **Hallazgo de QA:** el desplegable de centros sale vacío, porque ni la migración 009 ni `db:seed-dev` crean centros. El centro es opcional y se puede publicar, pero no se puede probar la selección de un centro.

## Cierre de la IT-03

1. **Hecho:** pruebas de las funcionalidades (SCRUM-187, 3 h registradas).
2. **Hecho:** release `develop` → `main` el 15/11 a las 21:56: `2011388`, *"Versión final del sprint IT-03: todos los requisitos integrados"*. Antes se hizo un merge de prueba sin conflictos y se ejecutaron todas las pruebas sobre `develop`.
3. **Hecho:** integración (SCRUM-188), seguimiento diario (SCRUM-165) y retrospectiva (SCRUM-167).
4. Tras desplegar: `npm run db:migrate`, que aplica las migraciones 008 y 009.

## Decisiones

| Fecha | Decisión | Motivo |
| --- | --- | --- |
| 15/11 | Datos privados de los avisos (rasgos y contacto) en una tabla aparte, que el feed nunca consulta | Igual que los rasgos privados de los hallazgos: no se pueden filtrar por error |
| 14/11 | Paginación de la búsqueda con un corte fijo (instante de la primera página) y orden estable por fecha de publicación e id | Si alguien publica mientras otro pagina, no aparecen duplicados ni se saltan resultados |
| 14/11 | Fotos públicas de la búsqueda por posición (1-5), solo de hallazgos *Activos*; fotos privadas de US-010 por UUID. Se mantiene la misma forma de URL y la ruta pública cede a la privada si recibe un UUID | Conservar los contratos de las dos historias sin cambiar el cliente |
| 14/11 | La búsqueda no muestra rasgos privados ni datos del autor y redondea las coordenadas a 3 decimales | Los rasgos sirven para verificar al dueño; la ubicación exacta no es necesaria para buscar |
| 14/11 | Las fechas (`DATE`) se devuelven como texto `AAAA-MM-DD` desde SQL | El driver de PostgreSQL las convierte a medianoche local y en España se desplazaban un día |
| 14/11 | Editar un hallazgo envía solo los campos modificados | Evita sobrescribir cambios y reduce errores de validación en campos no tocados |

## Incidencias

| ID | Fecha | Incidencia | Estado |
| --- | --- | --- | --- |
| INC-10 | 14/11 | El commit de SCRUM-114 (`c8c4b76`) no sigue el formato Smart Commit: sin `#time`, `#comment` ni `#listo` | Las horas de Ángel (8 h) no están registradas en Jira; la tarea se cerró a mano |
| INC-11 | 15/11 | En las pruebas manuales, publicar y consultar avisos fallaban: la base de datos local no tenía aplicadas las migraciones 008 y 009 | Cerrada: `npm run db:migrate`. Prevención: ejecutarlo siempre tras traer `develop` |
| INC-12 | 14/11 | Al integrar US-010 con US-009 había dos rutas `GET /api/hallazgos/:id/imagenes/...` (foto pública por posición y foto privada por UUID); la primera tapaba a la segunda y fallaban 4 pruebas | Cerrada en `87b399f`: la ruta pública cede a la privada cuando recibe un UUID |
| INC-13 | 15/11 | Una prueba de inicio de sesión superó el límite de 5 s con toda la suite en paralelo (el hash Argon2 es lento a propósito) | Abierta: pasó al repetirla. Si falla en el CI, ampliar su tiempo límite |
| INC-05 | 15/11 | `#listo` volvió a no transicionar: SCRUM-113 quedó *En curso* (ver [[Informe de IT‐01]]) | Abierta: se cerró a mano |

## Pendientes

- [x] Pruebas de las funcionalidades de la IT-03 (SCRUM-187, Raúl, 3 h)
- [x] Release `develop` → `main` (`2011388`, 15/11)
- [x] Integración en `develop` (SCRUM-188, Ángel)
- [x] Seguimiento diario y retrospectiva (SCRUM-165 y SCRUM-167, Samuel)
- [ ] Completar el sprint IT-03 en Jira al terminar (18/11)
- [ ] Registrar en `specs/product/goals.md` (tabla de la línea 186) el traslado de US-009 a la IT-03 y decidir la iteración de US-011 (SCRUM-20)
- [ ] Añadir centros de ejemplo a `db:seed-dev` para poder probar la selección de centro en US-013
- [ ] Registrar en Jira las 8 h de SCRUM-114 (INC-10)
- [ ] Borrar en GitHub las ramas feature ya integradas, incluida la de subtarea `feature/SCRUM-51-US-009-Busqueda`
- [ ] Corregir en Jira las fechas de la IT-03, que se solapan con la IT-02
