# Informe de la práctica de SonarCloud

**Alumno:** Raúl Rosado Refolio (DevOps/QA) · **Proyecto:** Lost&Found UEx, Grupo GC05 · **Fecha:** 18/11/2026

## Enlaces

| Recurso | Enlace |
| --- | --- |
| Fork del repositorio | https://github.com/Rauul321/Proyecto_GC05 |
| Panel de SonarCloud (rama `develop`) | https://sonarcloud.io/summary/overall?id=Rauul321_Proyecto_GC05&branch=develop |
| Repositorio original del equipo | https://github.com/UniExtremadura/Proyecto_GC05 |

## Resumen

- **Componente analizado:** C5 · Avisos de pérdida (US-013 y US-014), 7 archivos y 691 líneas de código.
- **Análisis inicial:** 3 incidencias abiertas, todas de fiabilidad y de severidad media. Una de ellas también afecta a la mantenibilidad. La fiabilidad tenía nota **C**.
- **Corrección:** las 3 se corrigieron en el fork, cada una en su propia rama creada desde `develop` y con su PR.
- **Resultado final:** 0 incidencias abiertas, nota **A** en seguridad, fiabilidad y mantenibilidad, 0 % de duplicación y *quality gate* **Passed**.

| Métrica | Análisis inicial | Análisis final |
| --- | ---: | ---: |
| Líneas de código | 691 | 691 |
| Seguridad (incidencias / nota) | 0 / A | 0 / A |
| Fiabilidad (incidencias / nota) | 3 / C | 0 / A |
| Mantenibilidad (incidencias / nota) | 1 / A | 0 / A |
| Duplicación | 0,0 % | 0,0 % |
| Deuda técnica estimada | 27 min | 0 min |
| *Quality gate* | No calculado (primer análisis) | Passed |

## 1. Componente analizado

El proyecto se dividió en cinco componentes, uno por integrante. A cada uno le tocó una parte del código que no había programado él, siguiendo la regla de la Definition of Done de que nadie prueba su propio trabajo.

El componente **C5 · Avisos de pérdida** reúne la publicación de avisos (US-013) y su feed (US-014), con servidor y cliente.

| Capa | Archivo |
| --- | --- |
| Servidor | `server/src/controllers/avisos.js` |
| Servidor | `server/src/services/avisos.js` |
| Servidor | `server/src/repositories/avisos.js` |
| Servidor | `server/src/validation/avisos.js` |
| Cliente | `client/src/PublishLostNoticePage.jsx` |
| Cliente | `client/src/FeedAvisosPage.jsx` |
| Cliente | `client/src/api/avisos.js` |

Las pruebas del componente (`server/tests/avisos*.test.js` y las `.test.jsx` de esas pantallas) se declararon como código de pruebas, así que no cuentan como código analizado.

## 2. Configuración

1. **Fork:** fork del repositorio del equipo en la cuenta personal (`Rauul321/Proyecto_GC05`).
2. **Alcance del análisis:** se creó un archivo `.sonarcloud.properties` en la raíz del fork (commit `a980a55`) que limita el análisis a los 7 archivos del componente. Su contenido está debajo de esta lista.
3. **SonarCloud:**
   - Inicio de sesión con GitHub y una organización personal (`rauul321`) en el plan gratuito.
   - Proyecto `Rauul321_Proyecto_GC05`, público como indica el guion.
   - *Automatic Analysis* sobre la rama `develop`, que analiza cada push.

Contenido de `.sonarcloud.properties`:

```properties
sonar.sources=\
    server/src/controllers/avisos.js,\
    server/src/services/avisos.js,\
    server/src/repositories/avisos.js,\
    server/src/validation/avisos.js,\
    client/src/PublishLostNoticePage.jsx,\
    client/src/FeedAvisosPage.jsx,\
    client/src/api/avisos.js
sonar.tests=\
    server/tests/avisos.test.js,\
    server/tests/avisos.postgres.test.js,\
    client/src/PublishLostNoticePage.test.jsx,\
    client/src/FeedAvisosPage.test.jsx,\
    client/src/api/avisos.test.jsx
sonar.sourceEncoding=UTF-8
```

## 3. Análisis inicial

El primer análisis válido, del 18/11/2026 a las 18:39 sobre el commit `a980a55`, dio 3 incidencias:

![Resumen del análisis inicial: 691 líneas, fiabilidad C con 3 incidencias y mantenibilidad A con 1](images/sonarcloud-raul-resumen-inicial.png)

![Incidencias abiertas en el análisis inicial](images/sonarcloud-raul-incidencias-iniciales.png)

| # | Regla | Archivo y línea | Calidad afectada | Esfuerzo estimado |
| --- | --- | --- | --- | ---: |
| 1 | `javascript:S9383` · Promesas sin gestionar | `client/src/FeedAvisosPage.jsx:74` | Fiabilidad (media) | 5 min |
| 2 | `javascript:S7773` · Preferir `Number.NaN` | `server/src/services/avisos.js:28` | Fiabilidad (media) y mantenibilidad (baja) | 2 min |
| 3 | `javascript:S8786` · Expresión regular con backtracking super-lineal | `client/src/PublishLostNoticePage.jsx:8` | Fiabilidad (media) | 20 min |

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

## 5. Resultado final

Último análisis: 18/11/2026 a las 19:11, sobre el commit `f613f39`.

- 0 incidencias abiertas. Las 3 están en estado *Closed (Fixed)*, cerradas por el propio análisis, no a mano.
- Nota **A** en seguridad, fiabilidad y mantenibilidad.
- 0 *security hotspots*, 0 % de duplicación y 0 minutos de deuda técnica.
- *Quality gate* (*Sonar way*): **Passed**.

Historial del `develop` del fork:

| Commit | Descripción |
| --- | --- |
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

## 7. Conclusiones

- Las tres incidencias eran reales y pequeñas, unos 27 minutos de esfuerzo estimado. La más relevante es la S8786: un texto preparado podía hacer que la comprobación del correo tardara segundos en el navegador.
- Limitar el análisis a un componente con `sonar.sources` y `sonar.tests` permite que cada integrante trabaje sobre su parte sin interferir con los demás.
- El *Automatic Analysis* no mide la cobertura de pruebas. Para medirla habría que analizar desde GitHub Actions y generar el informe con `vitest --coverage`.
