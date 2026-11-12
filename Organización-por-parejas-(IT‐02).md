# Organización por parejas (IT-02)

Después de cambiar la forma de trabajar en la iteración 1, decidimos hacer lo mismo en la iteración 2. El porqué está explicado en [Organización por parejas (IT-01)](Organización-por-parejas-(IT‐01)). En resumen: cada historia dependía de cinco personas, íbamos muy lentos y ahora cada historia la hacen como mucho dos.

En esta iteración no había nada empezado, así que el cambio ha sido más fácil: no había trabajo hecho que mover.

## Las parejas

Hemos mantenido las mismas parejas que en la iteración 1, porque ya saben trabajar juntas y conocen el código que hicieron.

| Pareja | Historias | Por qué |
|---|---|---|
| Ángel y Marcos | US-004 Recuperar la contraseña y US-007 Login con Microsoft | Las dos van sobre entrar en la aplicación, y usan lo que esta pareja hizo en la iteración 1: usuarios, contraseñas y sesiones |
| Raúl y Samuel | US-008 Publicar un hallazgo y US-006 Cambiar la contraseña desde el perfil | La US-008 es una parte nueva y separada del resto. La US-006 se hace dentro de la pantalla del perfil, que es justo lo que esta pareja hizo en la iteración 1 |

Así el trabajo queda bastante equilibrado: cada pareja tiene unas 11 horas de trabajo en sus historias.

| Historia | Quién hace qué |
|---|---|
| US-004 Recuperar la contraseña | Ángel programa el enlace de recuperación (SCRUM-96). Marcos programa el resto del servidor (SCRUM-43) y las pantallas (SCRUM-94) |
| US-007 Login con Microsoft | Ángel configura Microsoft en el servidor (SCRUM-102) y une la cuenta de Microsoft con la local (SCRUM-47). Marcos pone el botón (SCRUM-100) |
| US-008 Publicar un hallazgo | Raúl programa la tabla de hallazgos y la subida de fotos (SCRUM-105). Samuel programa la publicación en el servidor (SCRUM-49) y la pantalla (SCRUM-103) |
| US-006 Cambiar la contraseña | Raúl programa la comprobación de la contraseña actual y el bloqueo (SCRUM-99) y el cambio en el servidor (SCRUM-45). Samuel añade el formulario en el perfil (SCRUM-97) |

### Todas las subtareas son de programar

El 12/11/2026 acordamos que **cada subtarea dentro de una historia tiene que ser literalmente añadir código**, sin importar el rol de quien la haga. Al principio había cuatro subtareas de "diseñar" (en US-004, US-007, US-008 y US-006). Las hemos cambiado por la parte del código que salía de ese diseño. El diseño no desaparece: cada uno lo decide mientras programa su parte. Las horas son las mismas.

## Lo que se hace al final de la iteración

| Tarea | Quién | Qué es |
|---|---|---|
| Pruebas de las funcionalidades (SCRUM-185) | Raúl (DevOps/QA) | Probar las cuatro historias. Raúl prueba US-004 y US-007. La US-008 la prueba Ángel y la US-006 Marcos, porque esas dos las hace la pareja de Raúl y así nadie prueba su propio trabajo |
| Integración en develop (SCRUM-186) | Ángel (Tech Lead) | Unir las ramas a `develop` con Pull Requests revisadas por otra persona |
| Revisión del sprint (SCRUM-162) | Luis (Product Owner) | Validar cada historia y decidir cuáles se aceptan |
| Retrospectiva y planificación del IT-03 | Samuel (Scrum Master) | Ver qué ha ido bien y qué no, y preparar la siguiente iteración |

### Las pruebas son automáticas

También acordamos que las pruebas del final sean **automáticas**: cada prueba se escribe como código y se guarda en el repositorio, igual que las 26 que hizo Marcos para el registro. Así se pueden repetir siempre que cambie algo, y probar también es añadir código.

## Horas

Las cuatro historias **mantienen sus horas** (8, 9, 14 y 4 h, 35 h en total). Las horas que antes eran de seguimiento dentro de cada historia ahora son de programar, porque cada pareja se organiza sola. Igual que en la iteración 1, la única tarea nueva es la integración en `develop` (1 h 30 min).
