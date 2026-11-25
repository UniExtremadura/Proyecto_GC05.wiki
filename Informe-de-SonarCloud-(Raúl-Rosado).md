# Informe de la práctica de SonarCloud

**Alumno:** Raúl Rosado Refolio (DevOps/QA) · **Proyecto:** Lost&Found UEx, Grupo GC05 · **Fecha:** 18/11/2026, actualizado el 25/11/2026

## Enlaces

| Recurso | Enlace |
| --- | --- |
| Fork del repositorio | https://github.com/Rauul321/Proyecto_GC05 |
| Panel de SonarCloud (rama `develop`) | https://sonarcloud.io/summary/overall?id=Rauul321_Proyecto_GC05&branch=develop |
| Repositorio original del equipo | https://github.com/UniExtremadura/Proyecto_GC05 |

## Resumen

- **Componente analizado:** C5 · Avisos de pérdida, ampliado el 25/11 con el código de la IT-04. Son 12 archivos y 1.589 líneas de código.
- **Incidencias:** se encontraron y corrigieron **5**, todas de fiabilidad y de severidad media, en dos rondas:
  - **Ronda 1 (18/11):** 3 incidencias sobre el componente inicial (691 líneas), corregidas por separado.
  - **Ronda 2 (25/11):** se amplió el alcance del análisis con `MyFindingsPage.jsx` y con el código de avisos de la IT-04. Para tener ese código en el fork, en el mismo commit se hizo un merge del `develop` del equipo. Aparecieron 2 incidencias nuevas, las dos en `MyFindingsPage.jsx`, que también se corrigieron.
- **Proceso:** cada incidencia se corrigió en el fork, en su propia rama creada desde `develop` y con su PR.
- **Resultado final:** 0 incidencias abiertas, nota **A** en seguridad, fiabilidad y mantenibilidad, y *quality gate* **Passed**.

| Métrica | Inicial (18/11) | Fin ronda 1 (18/11) | Ampliación (25/11) | Final (25/11) |
| --- | ---: | ---: | ---: | ---: |
| Archivos analizados | 7 | 7 | 12 | 12 |
| Líneas de código | 691 | 691 | 1.589 | 1.589 |
| Seguridad (incidencias / nota) | 0 / A | 0 / A | 0 / A | 0 / A |
| Fiabilidad (incidencias / nota) | 3 / C | 0 / A | 2 / C | 0 / A |
| Mantenibilidad (incidencias / nota) | 1 / A | 0 / A | 0 / A | 0 / A |
| Duplicación | 0,0 % | 0,0 % | 2,6 % | 2,6 % |
| Esfuerzo estimado de las incidencias abiertas | 27 min | 0 min | 10 min | 0 min |
| *Quality gate* | No calculado (primer análisis) | Passed | Passed | Passed |

## 1. Componente analizado

El proyecto se dividió en cinco componentes, uno por integrante. A cada uno le tocó una parte del código que no había programado él, siguiendo la regla de la Definition of Done de que nadie prueba su propio trabajo.

El componente **C5 · Avisos de pérdida** reunía al principio la publicación de avisos (US-013) y su feed (US-014), con servidor y cliente.

El 25/11, en la ronda 2, se añadió el código de avisos de la IT-04:
- La búsqueda y los filtros del feed (US-015).
- La edición de avisos propios (US-016).
- El cierre de avisos propios (US-017).

También se añadió la pantalla **Mis hallazgos** (US-010), aunque no es de avisos, para ampliar el código analizado y llegar al mínimo de 5 incidencias por integrante.

| Capa | Archivo | Desde |
| --- | --- | --- |
| Servidor | `server/src/controllers/avisos.js` | Ronda 1 |
| Servidor | `server/src/services/avisos.js` | Ronda 1 |
| Servidor | `server/src/repositories/avisos.js` | Ronda 1 |
| Servidor | `server/src/validation/avisos.js` | Ronda 1 |
| Cliente | `client/src/PublishLostNoticePage.jsx` | Ronda 1 |
| Cliente | `client/src/FeedAvisosPage.jsx` | Ronda 1 |
| Cliente | `client/src/api/avisos.js` | Ronda 1 |
| Cliente | `client/src/LostNoticeFields.jsx` | Ronda 2 (US-016) |
| Cliente | `client/src/EditLostNoticeForm.jsx` | Ronda 2 (US-016) |
| Cliente | `client/src/MyLostNoticesPage.jsx` | Ronda 2 (US-016) |
| Cliente | `client/src/CloseNoticesPage.jsx` | Ronda 2 (US-017) |
| Cliente | `client/src/MyFindingsPage.jsx` | Ronda 2 (US-010) |

Las pruebas del componente (`server/tests/avisos*.test.js` y las `.test.jsx` de esas pantallas) se declararon como código de pruebas, así que no cuentan como código analizado.

## 2. Configuración

1. **Fork:** fork del repositorio del equipo en la cuenta personal (`Rauul321/Proyecto_GC05`).
2. **Alcance del análisis:** un archivo `.sonarcloud.properties` en la raíz del fork limita el análisis al componente.
   - Se creó en la ronda 1 (commit `a980a55`).
   - Se amplió en la ronda 2 (commit `9bd9547`).
   - Su contenido actual está debajo de esta lista.
3. **SonarCloud:**
   - Inicio de sesión con GitHub y una organización personal (`rauul321`) en el plan gratuito.
   - Proyecto `Rauul321_Proyecto_GC05`, público como indica el guion.
   - *Automatic Analysis* sobre la rama `develop`, que analiza cada push.

Contenido actual de `.sonarcloud.properties`:

```properties
# C5 · Avisos de pérdida (Raúl)
# IT-04: se añaden la búsqueda (US-015), la edición (US-016) y el cierre (US-017) de avisos.
sonar.sources=\
    server/src/controllers/avisos.js,\
    server/src/services/avisos.js,\
    server/src/repositories/avisos.js,\
    server/src/validation/avisos.js,\
    client/src/PublishLostNoticePage.jsx,\
    client/src/FeedAvisosPage.jsx,\
    client/src/LostNoticeFields.jsx,\
    client/src/EditLostNoticeForm.jsx,\
    client/src/MyLostNoticesPage.jsx,\
    client/src/CloseNoticesPage.jsx,\
    client/src/MyFindingsPage.jsx,\
    client/src/api/avisos.js
sonar.tests=\
    server/tests/avisos.test.js,\
    server/tests/avisos.postgres.test.js,\
    client/src/PublishLostNoticePage.test.jsx,\
    client/src/FeedAvisosPage.test.jsx,\
    client/src/EditLostNoticeForm.test.jsx,\
    client/src/MyLostNoticesPage.test.jsx,\
    client/src/CloseNoticesPage.test.jsx,\
    client/src/MyFindingsPage.test.jsx,\
    client/src/api/avisos.test.jsx
sonar.sourceEncoding=UTF-8
```

## 3. Análisis

### 3.1 Análisis inicial (ronda 1)

El primer análisis válido, del 18/11/2026 a las 18:39 sobre el commit `a980a55`, dio 3 incidencias:

![Resumen del análisis inicial: 691 líneas, fiabilidad C con 3 incidencias y mantenibilidad A con 1](images/sonarcloud-raul-resumen-inicial.png)

![Incidencias abiertas en el análisis inicial](images/sonarcloud-raul-incidencias-iniciales.png)

| # | Regla | Archivo y línea | Calidad afectada | Esfuerzo estimado |
| --- | --- | --- | --- | ---: |
| 1 | `javascript:S9383` · Promesas sin gestionar | `client/src/FeedAvisosPage.jsx:74` | Fiabilidad (media) | 5 min |
| 2 | `javascript:S7773` · Preferir `Number.NaN` | `server/src/services/avisos.js:28` | Fiabilidad (media) y mantenibilidad (baja) | 2 min |
| 3 | `javascript:S8786` · Expresión regular con backtracking super-lineal | `client/src/PublishLostNoticePage.jsx:8` | Fiabilidad (media) | 20 min |

### 3.2 Análisis de la ampliación (ronda 2)

En la ronda 2 se amplió `.sonarcloud.properties` con dos grupos de archivos:

- **`MyFindingsPage.jsx`**, que ya estaba en el fork desde la IT-03 pero no entraba en el análisis.
- **Los archivos de avisos de la IT-04** (US-015, US-016 y US-017), que todavía no existían en el fork. Para incluirlos, en el mismo commit (`9bd9547`) se hizo un merge del `develop` del equipo en el `develop` del fork. El merge fue solo del repositorio del equipo al fork; el repositorio del equipo no se modificó.

El análisis del 25/11/2026 a las 17:52, sobre el commit `9bd9547`, subió a 1.589 líneas:

- Las 3 incidencias de la ronda 1 siguieron cerradas.
- Aparecieron 2 nuevas, las dos en `MyFindingsPage.jsx`. Proceden del código que ya estaba en el fork y aparecieron al incluir ese archivo en el análisis, no por el merge. Los archivos de avisos de la IT-04 no dieron ninguna incidencia.

![Incidencias nuevas tras ampliar el análisis: dos promesas sin gestionar en MyFindingsPage.jsx (L155 y L164)](images/sonarcloud-raul-incidencias-ampliacion.png)

| # | Regla | Archivo y línea | Calidad afectada | Esfuerzo estimado |
| --- | --- | --- | --- | ---: |
| 4 | `javascript:S9383` · Promesas sin gestionar | `client/src/MyFindingsPage.jsx:155` | Fiabilidad (media) | 5 min |
| 5 | `javascript:S9383` · Promesas sin gestionar | `client/src/MyFindingsPage.jsx:164` | Fiabilidad (media) | 5 min |

## 4. Corrección de las incidencias

Para cada incidencia se siguió el mismo proceso en el fork:

1. Una rama `bugfix/sonar-<regla>-<descripción>` creada desde `develop`.
2. Un commit con la corrección.
3. Las pruebas del archivo afectado, ejecutadas en local.
4. Una PR hacia `develop` del fork, mergeada con *Create a merge commit*.
5. La comprobación en SonarCloud de que la incidencia pasaba a *Closed (Fixed)*.

### 4.1 S9383 · Promesa sin gestionar en el feed de avisos

- **Problema:** dentro del `useEffect`, `loadAvisos()` devolvía una promesa que no se esperaba ni se marcaba como ignorada. Si fallara, el rechazo quedaría sin tratar.
- **Corrección:** `loadAvisos();` pasa a ser `void loadAvisos();`, con un comentario. La función ya captura sus errores con `try/catch/finally` y los muestra en pantalla, así que la promesa se puede ignorar a propósito.
- **Pruebas:** `FeedAvisosPage.test.jsx`, 10/10 correctas.
- **Rama:** `bugfix/sonar-S9383-feed-avisos-promesa`. **Commit:** `83fe38f`. **Merge:** `705d032`.
- **Cerrada en SonarCloud:** 18/11 a las 19:05.

### 4.2 S7773 · `Number.NaN` en el servicio de avisos

- **Problema:** la función `parseInteger`, que valida la página y el tamaño del feed, devolvía el `NaN` global.
- **Corrección:** `return NaN;` pasa a ser `return Number.NaN;`. Es el mismo valor, y coincide con el resto del código, que ya usa `Number.isSafeInteger`.
- **Pruebas:** `server/tests/avisos.test.js`, 67/67 correctas, incluidas las de página y tamaño no válidos.
- **Rama:** `bugfix/sonar-S7773-number-nan`. **Commit:** `01d675c`. **Merge:** `75d913d`.
- **Cerrada en SonarCloud:** 18/11 a las 19:08.

### 4.3 S8786 · Expresión regular del correo de contacto

- **Problema:** en la expresión `/^[^\s@]+@[^\s@]+\.[^\s@]+$/`, las dos partes del dominio podían contener puntos y se solapaban. Con un texto preparado, el tiempo de comprobación crece al cuadrado, y eso puede bloquear la pantalla.
- **Corrección:** nueva expresión `/^[^\s@]+@[^\s@.]+(?:\.[^\s@.]+)+$/`. Cada parte del dominio va sin puntos y separada por uno, así que el tiempo es lineal.
- **Efecto añadido:** ahora se rechazan `a@b..es` y `a@b.es.`, que el servidor (`validator.isEmail`) ya rechazaba. Cliente y servidor quedan alineados.

| Comprobación | Antes | Después |
| --- | ---: | ---: |
| Texto malicioso con 10.000 puntos | 106 ms | 0,1 ms |
| Texto malicioso con 40.000 puntos | 1.727 ms | < 1 ms |
| Correos válidos (`contacto@example.com`, `nombre.apellido@alumnos.unex.es`, `a+b@sub.dominio.org`) | Aceptados | Aceptados |

- **Pruebas:** `PublishLostNoticePage.test.jsx`, 19/19 correctas. Se añadió un caso nuevo: `contacto@example..com` se rechaza.
- **Rama:** `bugfix/sonar-S8786-regex-correo`. **Commit:** `d132bb9`. **Merge:** `f613f39`.
- **Cerrada en SonarCloud:** 18/11 a las 19:11.
- **Ronda 2:** en la IT-04 el equipo movió esta validación a `client/src/LostNoticeFields.jsx` con la expresión antigua. Al hacer el merge en el fork, la corrección se volvió a aplicar en el archivo nuevo para que la incidencia no reapareciera.

### 4.4 S9383 · Promesa sin gestionar al guardar la edición en Mis hallazgos

- **Problema:** al enviar el formulario de edición de un hallazgo propio, `saveEdit` llamaba a `run(...)`, una función `async`, sin esperar ni marcar como ignorada la promesa.
- **Corrección:** `run(...)` pasa a ser `void run(...)`, con un comentario. `run` ya captura sus errores con `try/catch/finally`, los muestra en pantalla y, si otra pestaña cambió el estado (409), recarga el detalle. No cambia el comportamiento.
- **Pruebas:** `MyFindingsPage.test.jsx`, 13/13 correctas.
- **Rama:** `bugfix/sonar-S9383-mis-hallazgos-editar`. **Commit:** `acbad80`. **Merge:** `b46550f` (PR #4).
- **Cerrada en SonarCloud:** 25/11 a las 17:57.

### 4.5 S9383 · Promesa sin gestionar al cambiar el estado en Mis hallazgos

- **Problema:** el mismo caso en `saveState`, que guarda el cambio de estado de un hallazgo a Devuelto o Retirado.
- **Corrección:** `void run(...)`, por el mismo motivo que en la 4.4.
- **Pruebas:** `MyFindingsPage.test.jsx`, 13/13 correctas.
- **Rama:** `bugfix/sonar-S9383-mis-hallazgos-estado`. **Commit:** `ecdc635`. **Merge:** `08ac9a7`.
- **Cerrada en SonarCloud:** 25/11 a las 18:02.

## 5. Resultado final

Último análisis: 25/11/2026 a las 18:02, sobre el commit `08ac9a7`.

- 0 incidencias abiertas. Las 5 están en estado *Closed (Fixed)*, cerradas por el propio análisis, no a mano.
- Nota **A** en seguridad, fiabilidad y mantenibilidad.
- 0 *security hotspots* y 0 minutos de deuda técnica.
- Duplicación del 2,6 %, por debajo del límite del *quality gate*.
- *Quality gate* (*Sonar way*): **Passed**.

Historial del `develop` del fork:

| Commit | Descripción |
| --- | --- |
| `08ac9a7` | SonarCloud S9383: corrección de Mis hallazgos (estado) integrada en develop |
| `ecdc635` | SonarCloud S9383: marcar como ignorada la promesa al cambiar el estado en Mis hallazgos |
| `b46550f` | Merge pull request #4 from Rauul321/bugfix/sonar-S9383-mis-hallazgos-editar |
| `acbad80` | SonarCloud S9383: marcar como ignorada la promesa al guardar la edición en Mis hallazgos |
| `9bd9547` | SonarCloud: develop actualizado con la IT-04 y componente C5 ampliado con la búsqueda, edición y cierre de avisos y la pantalla de mis hallazgos |
| `f613f39` | SonarCloud S8786: corrección integrada en develop |
| `d132bb9` | SonarCloud S8786: expresión regular del correo de contacto sin backtracking super-lineal |
| `75d913d` | SonarCloud S7773: corrección integrada en develop |
| `705d032` | SonarCloud S9383: corrección integrada en develop |
| `01d675c` | SonarCloud S7773: usar Number.NaN en la validación de la paginación del feed de avisos |
| `83fe38f` | SonarCloud S9383: marcar como ignorada la promesa de carga del feed de avisos |
| `a980a55` | Create .sonarcloud.properties |

## 6. Problemas encontrados y cómo se resolvieron

| Problema | Causa | Solución |
| --- | --- | --- |
| El primer análisis incluía todo el proyecto (unas 12.000 líneas) en vez del componente | El `.sonarcloud.properties` no estaba en la rama que SonarCloud analizó | Se borró el proyecto en SonarCloud y se volvió a importar con el archivo ya en el fork. El análisis bajó a 691 líneas |
| No se podía hacer público el fork | Un fork de un repositorio privado sigue siendo privado en GitHub | El plan gratuito de SonarCloud analiza también repositorios privados. El proyecto de SonarCloud se dejó público, como pide el guion |
| La primera corrección se subió y se propuso por PR al repositorio del equipo | La práctica exige trabajar en el fork | Se añadió el fork como remoto (`fork`) y las ramas se subieron allí. La PR del repositorio del equipo no se mergeó |
| El merge de la primera PR entró en el fork con el título de otra regla (S7773) | Error al escribir el título | Antes de integrar nada más, se rehízo el merge con el título correcto (`705d032`) en el fork |
| Tras la ronda 1 no quedaban incidencias y hacían falta al menos 5 | El componente inicial era pequeño (691 líneas) | Se amplió `.sonarcloud.properties` con la pantalla Mis hallazgos, que dio las 2 incidencias que faltaban, y con el código de avisos de la IT-04, que se trajo al fork con un merge del `develop` del equipo |
| Al actualizar el fork, la corrección de S8786 se perdía | El equipo había movido la validación del correo a `LostNoticeFields.jsx` con la expresión antigua | En la resolución del merge se tomó la versión del equipo y se volvió a aplicar la corrección en el archivo nuevo |
| El merge de la PR #4 entró con el título por defecto de GitHub | No se cambió el título al confirmar el merge | Se dejó como estaba, porque ya estaba en `develop`. En este informe se identifica por su número de PR |

## 7. Conclusiones

- Las cinco incidencias eran reales y pequeñas. La más relevante es la S8786: un texto preparado podía hacer que la comprobación del correo tardara segundos en el navegador.
- Tres de las cinco son de la misma regla (S9383): funciones `async` llamadas desde manejadores de eventos o efectos sin `await`. En todos los casos la función ya trataba sus errores, así que `void` deja clara la intención sin cambiar el comportamiento. Es un patrón que conviene revisar en el resto del cliente.
- Una corrección se puede perder cuando el código se reorganiza en otra rama, como pasó con S8786. Volver a analizar después de cada integración lo detecta.
- Limitar el análisis a un componente con `sonar.sources` y `sonar.tests` permite que cada integrante trabaje sobre su parte sin interferir con los demás.
- El *Automatic Analysis* no mide la cobertura de pruebas. Para medirla habría que analizar desde GitHub Actions y generar el informe con `vitest --coverage`.
