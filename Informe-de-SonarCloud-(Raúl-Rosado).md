# Informe de la práctica de SonarCloud

**Raúl Rosado Refolio | DevOps/QA | Lost&Found UEx, Grupo GC05**

Fecha de entrega: 18/11/2026 (actualizado el 25/11/2026)

## 1. Introducción y objetivos

SonarCloud es una plataforma de análisis estático de código que permite detectar de forma automática problemas de fiabilidad, seguridad y mantenibilidad en un proyecto, sin necesidad de ejecutarlo. El objetivo de esta práctica consiste en analizar con esta herramienta una parte del código del proyecto Lost&Found UEx, sobre un fork personal del repositorio del equipo, y corregir al menos cinco de las incidencias detectadas, cada una de ellas en su propia rama y con su correspondiente Pull Request.

Los enlaces necesarios para la revisión de la práctica son los siguientes:

- Fork del repositorio: https://github.com/Rauul321/Proyecto_GC05
- Panel de SonarCloud (rama `develop`): https://sonarcloud.io/summary/overall?id=Rauul321_Proyecto_GC05&branch=develop
- Repositorio original del equipo: https://github.com/UniExtremadura/Proyecto_GC05

## 2. Componente analizado

Para la realización de la práctica, el proyecto se dividió en cinco componentes, uno por cada integrante del equipo. A cada uno se le asignó una parte del código que no había programado él mismo, siguiendo así la norma de nuestra Definition of Done de que nadie revisa ni prueba su propio trabajo.

El componente que me corresponde es el **C5 · Avisos de pérdida**, que en un principio incluía la publicación de avisos (US-013) y el feed de avisos (US-014), tanto la parte del servidor como la del cliente. El análisis se realizó en dos rondas:

- **Ronda 1 (18/11):** sobre los 7 archivos iniciales del componente.
- **Ronda 2 (25/11):** tras la primera ronda no quedaba ninguna incidencia abierta, y eran necesarias al menos cinco, por lo que se amplió el alcance del análisis con 5 archivos más. Los detalles se explican en el apartado 6.

| Capa | Archivo | Ronda |
| --- | --- | --- |
| Servidor | `server/src/controllers/avisos.js` | 1 |
| Servidor | `server/src/services/avisos.js` | 1 |
| Servidor | `server/src/repositories/avisos.js` | 1 |
| Servidor | `server/src/validation/avisos.js` | 1 |
| Cliente | `client/src/PublishLostNoticePage.jsx` | 1 |
| Cliente | `client/src/FeedAvisosPage.jsx` | 1 |
| Cliente | `client/src/api/avisos.js` | 1 |
| Cliente | `client/src/LostNoticeFields.jsx` | 2 (US-016) |
| Cliente | `client/src/EditLostNoticeForm.jsx` | 2 (US-016) |
| Cliente | `client/src/MyLostNoticesPage.jsx` | 2 (US-016) |
| Cliente | `client/src/CloseNoticesPage.jsx` | 2 (US-017) |
| Cliente | `client/src/MyFindingsPage.jsx` | 2 (US-010) |

Los archivos de pruebas del componente (`server/tests/avisos*.test.js` y los `.test.jsx` de cada pantalla) se han declarado como código de pruebas, por lo que no se cuentan como código analizado.

## 3. Configuración del entorno

En primer lugar, se ha realizado un fork del repositorio del equipo en mi cuenta personal de GitHub (`Rauul321/Proyecto_GC05`). Todo el trabajo de esta práctica se ha hecho sobre este fork, sin modificar en ningún momento el repositorio común.

Posteriormente, se ha iniciado sesión en SonarCloud con la cuenta de GitHub y se ha creado una organización personal (`rauul321`) en el plan gratuito. Dentro de ella se ha importado el proyecto `Rauul321_Proyecto_GC05`, que se ha dejado público tal como indica el guion de la práctica. Para el análisis se ha utilizado el *Automatic Analysis* de SonarCloud sobre la rama `develop`, de forma que cada push a esta rama lanza un análisis nuevo de forma automática.

Es **IMPORTANTE** mencionar que, por defecto, SonarCloud analiza todo el repositorio. Para limitar el análisis únicamente a los archivos del componente, se ha creado un archivo `.sonarcloud.properties` en la raíz del fork (commit `a980a55`), que posteriormente se amplió en la segunda ronda (commit `9bd9547`). Su contenido actual es el siguiente:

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

La propiedad `sonar.sources` indica los archivos que se analizan, mientras que `sonar.tests` indica cuáles son de pruebas. Las líneas largas se han partido con una barra invertida (`\`) al final de cada una para que el archivo sea más fácil de leer.

## 4. Análisis inicial (Ronda 1)

El primer análisis válido se realizó el 18/11/2026 a las 18:39 sobre el commit `a980a55`. Sobre las 691 líneas de código del componente, SonarCloud detectó 3 incidencias, todas ellas de fiabilidad y de severidad media, lo que dejaba la fiabilidad del componente con una nota **C**.

![Resumen del análisis inicial: 691 líneas, fiabilidad C con 3 incidencias y mantenibilidad A con 1](images/sonarcloud-raul-resumen-inicial.png)

![Incidencias abiertas en el análisis inicial](images/sonarcloud-raul-incidencias-iniciales.png)

| # | Regla | Archivo y línea | Calidad afectada | Esfuerzo |
| --- | --- | --- | --- | ---: |
| 1 | `javascript:S9383` · Promesas sin gestionar | `client/src/FeedAvisosPage.jsx:74` | Fiabilidad (media) | 5 min |
| 2 | `javascript:S7773` · Preferir `Number.NaN` | `server/src/services/avisos.js:28` | Fiabilidad (media) y mantenibilidad (baja) | 2 min |
| 3 | `javascript:S8786` · Expresión regular con backtracking super-lineal | `client/src/PublishLostNoticePage.jsx:8` | Fiabilidad (media) | 20 min |

## 5. Resolución de las incidencias

Para la corrección de cada una de las incidencias se ha seguido siempre el mismo procedimiento dentro del fork:

1. Creación de una rama `bugfix/sonar-<regla>-<descripción>` a partir de `develop`.
2. Corrección del código y commit de los cambios.
3. Ejecución en local de las pruebas del archivo afectado, para comprobar que la corrección no rompe nada.
4. Pull Request hacia la rama `develop` del fork, que se integra con *Create a merge commit*.
5. Comprobación en SonarCloud de que la incidencia pasa a estado *Closed (Fixed)* tras el nuevo análisis.

### Incidencia 1: S9383 · Promesa sin gestionar en el feed de avisos

**Descripción del problema**

Dentro del `useEffect` de la pantalla del feed, se llamaba a la función `loadAvisos()`, que es asíncrona y por tanto devuelve una promesa. Esta promesa no se esperaba con `await` ni se marcaba como ignorada, por lo que, en caso de fallar, el error quedaría sin tratar.

**Solución**

Se ha sustituido la llamada `loadAvisos();` por `void loadAvisos();`, añadiendo un comentario que lo explica.

**Justificación**

La función `loadAvisos()` ya captura internamente sus propios errores mediante un bloque `try/catch/finally` y los muestra en pantalla, por lo que no es necesario esperar a la promesa. El operador `void` indica de forma explícita que la promesa se ignora a propósito, que es justo lo que pide la regla, sin cambiar el comportamiento de la pantalla.

**Verificación**

- Pruebas de `FeedAvisosPage.test.jsx`: 10/10 correctas.
- Rama `bugfix/sonar-S9383-feed-avisos-promesa`, commit `83fe38f`, merge `705d032`.
- Incidencia cerrada en SonarCloud el 18/11 a las 19:05.

### Incidencia 2: S7773 · Uso de `Number.NaN` en el servicio de avisos

**Descripción del problema**

La función `parseInteger`, que se encarga de validar los parámetros de página y tamaño del feed, devolvía el valor global `NaN` cuando el dato recibido no era un número válido.

**Solución**

Se ha cambiado `return NaN;` por `return Number.NaN;`.

**Justificación**

El valor devuelto es exactamente el mismo, pero `Number.NaN` es la forma recomendada de usarlo y además es coherente con el resto del código, que ya utiliza `Number.isSafeInteger` para las comprobaciones.

**Verificación**

- Pruebas de `server/tests/avisos.test.js`: 67/67 correctas, incluidas las que comprueban página y tamaño no válidos.
- Rama `bugfix/sonar-S7773-number-nan`, commit `01d675c`, merge `75d913d`.
- Incidencia cerrada en SonarCloud el 18/11 a las 19:08.

### Incidencia 3: S8786 · Expresión regular del correo de contacto

**Descripción del problema**

El correo de contacto de los avisos se validaba en el cliente con la expresión regular `/^[^\s@]+@[^\s@]+\.[^\s@]+$/`. En ella, las dos partes del dominio pueden contener puntos, por lo que se solapan entre sí. Ante un texto preparado a propósito, con muchos puntos seguidos, el motor de expresiones regulares tiene que probar muchísimas combinaciones (*backtracking*), y el tiempo de comprobación crece al cuadrado. En el peor caso, esto podría llegar a bloquear la pantalla.

**Solución**

Se ha sustituido por la expresión `/^[^\s@]+@[^\s@.]+(?:\.[^\s@.]+)+$/`.

**Justificación**

En la nueva expresión, cada parte del dominio no puede contener puntos y va separada de la siguiente por uno solo, de modo que ya no hay solapamiento posible y el tiempo de comprobación pasa a ser lineal. Como efecto añadido, ahora se rechazan también correos como `a@b..es` o `a@b.es.`, que el servidor (`validator.isEmail`) ya rechazaba, por lo que cliente y servidor quedan alineados.

Para comprobar la mejora, se ha medido el tiempo de validación con ambas expresiones:

| Comprobación | Antes | Después |
| --- | ---: | ---: |
| Texto malicioso con 10.000 puntos | 106 ms | 0,1 ms |
| Texto malicioso con 40.000 puntos | 1.727 ms | < 1 ms |
| Correos válidos (`contacto@example.com`, `nombre.apellido@alumnos.unex.es`, `a+b@sub.dominio.org`) | Aceptados | Aceptados |

**Verificación**

- Pruebas de `PublishLostNoticePage.test.jsx`: 19/19 correctas. Se ha añadido además un caso nuevo que comprueba que `contacto@example..com` se rechaza.
- Rama `bugfix/sonar-S8786-regex-correo`, commit `d132bb9`, merge `f613f39`.
- Incidencia cerrada en SonarCloud el 18/11 a las 19:11.

Tras estas tres correcciones, el análisis del 18/11 a las 19:11 dejó el componente sin incidencias abiertas, con nota **A** en todas las categorías y el *quality gate* en **Passed**.

## 6. Ampliación del análisis (Ronda 2)

Al terminar la primera ronda no quedaba ninguna incidencia abierta, y la práctica exige corregir al menos cinco. Por este motivo, el 25/11 se amplió el `.sonarcloud.properties` con dos grupos de archivos:

- **`MyFindingsPage.jsx`** (gestión de hallazgos propios, US-010), que ya estaba en el fork desde la IT-03 pero no entraba en el análisis. Aunque no pertenece a los avisos, se incluyó para ampliar el código analizado.
- **Los archivos de avisos de la IT-04** (búsqueda, edición y cierre de avisos, US-015, US-016 y US-017), que todavía no existían en el fork. Para poder incluirlos, en el mismo commit (`9bd9547`) se hizo un merge del `develop` del equipo en el `develop` del fork.

Es **IMPORTANTE** mencionar que este merge se hizo únicamente en un sentido, del repositorio del equipo hacia el fork, y que el repositorio común no se modificó.

El análisis del 25/11/2026 a las 17:52 sobre el commit `9bd9547` subió a 1.589 líneas de código. Las tres incidencias de la primera ronda siguieron cerradas, y aparecieron 2 incidencias nuevas, ambas en `MyFindingsPage.jsx`. Estas dos incidencias proceden del código que ya estaba en el fork, y aparecieron al incluir ese archivo en el análisis, no por el merge. Los archivos de avisos de la IT-04 no dieron ninguna incidencia.

![Incidencias nuevas tras ampliar el análisis: dos promesas sin gestionar en MyFindingsPage.jsx (L155 y L164)](images/sonarcloud-raul-incidencias-ampliacion.png)

| # | Regla | Archivo y línea | Calidad afectada | Esfuerzo |
| --- | --- | --- | --- | ---: |
| 4 | `javascript:S9383` · Promesas sin gestionar | `client/src/MyFindingsPage.jsx:155` | Fiabilidad (media) | 5 min |
| 5 | `javascript:S9383` · Promesas sin gestionar | `client/src/MyFindingsPage.jsx:164` | Fiabilidad (media) | 5 min |

Durante este merge se detectó además un problema con la incidencia 3. En la IT-04, el equipo había movido la validación del correo de `PublishLostNoticePage.jsx` a un archivo nuevo, `LostNoticeFields.jsx`, pero con la expresión regular antigua. Si se hubiera aceptado el merge tal cual, la incidencia habría vuelto a aparecer, por lo que al resolver el merge se volvió a aplicar la corrección en el archivo nuevo.

### Incidencia 4: S9383 · Promesa sin gestionar al guardar la edición en Mis hallazgos

**Descripción del problema**

Al enviar el formulario de edición de un hallazgo propio, la función `saveEdit` llamaba a `run(...)`, que es una función asíncrona, sin esperar a la promesa ni marcarla como ignorada.

**Solución**

Se ha sustituido `run(...)` por `void run(...)`, añadiendo un comentario que lo explica.

**Justificación**

Al igual que en la incidencia 1, la función `run` ya captura sus propios errores con un bloque `try/catch/finally` y los muestra en pantalla. Además, si otra pestaña ha cambiado mientras tanto el estado del hallazgo (error 409), recarga el detalle para mostrar la situación real. Por tanto, la promesa se puede ignorar a propósito sin que cambie el comportamiento.

**Verificación**

- Pruebas de `MyFindingsPage.test.jsx`: 13/13 correctas.
- Rama `bugfix/sonar-S9383-mis-hallazgos-editar`, commit `acbad80`, merge `b46550f` (PR #4).
- Incidencia cerrada en SonarCloud el 25/11 a las 17:57.

### Incidencia 5: S9383 · Promesa sin gestionar al cambiar el estado en Mis hallazgos

**Descripción del problema**

Se trata del mismo caso que la incidencia anterior, pero en la función `saveState`, que guarda el cambio de estado de un hallazgo a Devuelto o Retirado.

**Solución y justificación**

Nuevamente, se ha marcado la llamada como `void run(...)`, por el mismo motivo explicado en la incidencia 4.

**Verificación**

- Pruebas de `MyFindingsPage.test.jsx`: 13/13 correctas.
- Rama `bugfix/sonar-S9383-mis-hallazgos-estado`, commit `ecdc635`, merge `08ac9a7`.
- Incidencia cerrada en SonarCloud el 25/11 a las 18:02.

## 7. Resultado final

El último análisis se realizó el 25/11/2026 a las 18:02 sobre el commit `08ac9a7`. Las 5 incidencias se encuentran en estado *Closed (Fixed)*, y todas ellas han sido cerradas por el propio análisis de SonarCloud tras las correcciones, no a mano. El componente queda con nota **A** en seguridad, fiabilidad y mantenibilidad, sin *security hotspots*, sin deuda técnica y con el *quality gate* (*Sonar way*) en **Passed**.

Cabe destacar que la duplicación de código ha pasado del 0 % al 2,6 % al incluir el código nuevo de la IT-04, aunque sigue estando por debajo del límite que marca el *quality gate*.

En la siguiente tabla se resume la evolución de las métricas a lo largo de la práctica:

| Métrica | Inicial (18/11) | Fin ronda 1 (18/11) | Ampliación (25/11) | Final (25/11) |
| --- | ---: | ---: | ---: | ---: |
| Archivos analizados | 7 | 7 | 12 | 12 |
| Líneas de código | 691 | 691 | 1.589 | 1.589 |
| Seguridad (incidencias / nota) | 0 / A | 0 / A | 0 / A | 0 / A |
| Fiabilidad (incidencias / nota) | 3 / C | 0 / A | 2 / C | 0 / A |
| Mantenibilidad (incidencias / nota) | 1 / A | 0 / A | 0 / A | 0 / A |
| Duplicación | 0,0 % | 0,0 % | 2,6 % | 2,6 % |
| Esfuerzo de las incidencias abiertas | 27 min | 0 min | 10 min | 0 min |
| *Quality gate* | No calculado | Passed | Passed | Passed |

El historial completo de la rama `develop` del fork, del commit más reciente al más antiguo, es el siguiente:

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

## 8. Problemas encontrados durante la práctica

A lo largo de la práctica han surgido varios problemas, que se detallan a continuación junto con la solución adoptada en cada caso:

- **El primer análisis incluía todo el proyecto (unas 12.000 líneas).**
  - Causa: el `.sonarcloud.properties` todavía no estaba en la rama que SonarCloud analizó.
  - Solución: se borró el proyecto en SonarCloud y se volvió a importar con el archivo ya subido al fork. El análisis bajó a las 691 líneas del componente.
- **No se podía hacer público el fork.**
  - Causa: en GitHub, un fork de un repositorio privado sigue siendo privado.
  - Solución: el plan gratuito de SonarCloud también permite analizar repositorios privados, así que se mantuvo el fork privado y se dejó público el proyecto de SonarCloud, como pide el guion.
- **La primera corrección se subió y se propuso por Pull Request al repositorio del equipo.**
  - Causa: la práctica exige trabajar sobre el fork, y no se tuvo en cuenta al crear la primera rama.
  - Solución: se añadió el fork como remoto (`fork`) y las ramas se subieron allí. La Pull Request del repositorio del equipo no llegó a integrarse.
- **El merge de la primera Pull Request entró en el fork con el título de otra regla (S7773).**
  - Causa: error al escribir el título del merge.
  - Solución: antes de integrar nada más, se rehízo el merge con el título correcto (`705d032`).
- **Tras la primera ronda no quedaban incidencias, y hacían falta al menos cinco.**
  - Causa: el componente inicial era pequeño (691 líneas).
  - Solución: se amplió el `.sonarcloud.properties` con `MyFindingsPage.jsx`, que dio las dos incidencias que faltaban, y con el código de avisos de la IT-04, que se trajo al fork con un merge del `develop` del equipo.
- **Al actualizar el fork, la corrección de la incidencia 3 se perdía.**
  - Causa: el equipo había movido la validación del correo a `LostNoticeFields.jsx` con la expresión antigua.
  - Solución: al resolver el merge se tomó la versión del equipo y se volvió a aplicar la corrección en el archivo nuevo.
- **El merge de la Pull Request #4 entró con el título por defecto de GitHub.**
  - Causa: no se cambió el título al confirmar el merge.
  - Solución: se dejó como estaba, ya que estaba integrado en `develop`, y en este informe se identifica por su número de Pull Request.

## 9. Conclusiones

Como se ha podido observar, las cinco incidencias detectadas eran reales, aunque de poca envergadura. La más relevante de todas es la S8786, ya que un texto preparado a propósito podía hacer que la comprobación del correo tardara varios segundos en el navegador, lo cual podría aprovecharse para bloquear la pantalla.

Tres de las cinco incidencias corresponden a la misma regla (S9383), y en todos los casos se trataba de funciones asíncronas llamadas desde manejadores de eventos o desde efectos sin usar `await`. Como en todos ellos la función ya trataba sus propios errores, el operador `void` ha permitido dejar clara la intención sin modificar el comportamiento. Al ser un patrón que se repite, sería conveniente revisarlo también en el resto del cliente.

Por otro lado, la práctica ha demostrado que una corrección se puede perder cuando el código se reorganiza en otra rama, como ocurrió con la S8786. Volver a analizar el código tras cada integración permite detectar este tipo de situaciones a tiempo.

Además, limitar el análisis a un único componente mediante `sonar.sources` y `sonar.tests` ha permitido que cada integrante del equipo trabaje sobre su parte sin interferir en el trabajo de los demás.

Sin embargo, cabe mencionar que el *Automatic Analysis* de SonarCloud no mide la cobertura de las pruebas. Para obtener esta métrica, sería necesario realizar el análisis desde GitHub Actions y generar el informe de cobertura con `vitest --coverage`.
