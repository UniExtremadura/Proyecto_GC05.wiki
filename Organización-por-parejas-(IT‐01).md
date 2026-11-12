# Organización por parejas (IT-01)

El 12/11/2026 cambiamos la forma de repartirnos el trabajo de la iteración 1. En esta página contamos qué ha cambiado y por qué.

## Por qué lo hemos cambiado

Al principio cada historia tenía una subtarea para cada rol: el Tech Lead diseñaba, el Developer programaba, DevOps/QA probaba, el Scrum Master hacía el seguimiento y el Product Owner validaba. Sobre el papel estaba bien, pero en la práctica **cada historia dependía de cinco personas**. Nadie podía empezar su parte hasta que el anterior terminaba la suya, y entre esperas y avisos íbamos muy lentos.

Por eso lo hemos hablado en el grupo y hemos decidido trabajar de otra forma. Por ahora solo en esta iteración, y veremos en la retrospectiva si funciona.

## Cómo trabajamos ahora

La iteración tiene dos momentos:

1. **Durante la iteración, por parejas.** Cada historia la hacen **como mucho dos personas**, y cada una se encarga de una parte. Aquí los roles no importan: todos podemos programar, diseñar o probar lo que haga falta.
2. **Al final de la iteración, por roles.** Es cuando se prueban las funcionalidades, se une todo en `develop`, se revisa lo hecho y se planifica la siguiente. Ahí sí cada uno hace lo de su rol.

Además, hemos intentado que **las parejas repitan** en varias historias. Así cada pareja se organiza sola y casi no depende de los demás.

## Las parejas

| Pareja | Historias | Por qué |
|---|---|---|
| Ángel y Marcos | US-001 Registro, US-002 Inicio de sesión y US-003 Cierre de sesión | Ya hicieron juntos el registro. El inicio y el cierre de sesión usan lo mismo (usuarios, contraseñas y sesiones), así que si las hace la misma pareja no se pisan ni tienen que esperar a nadie |
| Raúl y Samuel | US-005 Perfil | Es una parte bastante separada. Solo necesita saber cómo se comprueba que alguien ha iniciado sesión, y eso ya está en el diseño |

| Historia | Quién hace qué |
|---|---|
| US-001 Registro | Marcos lo ha programado (SCRUM-83) |
| US-002 Inicio de sesión | Ángel hace la parte del servidor (SCRUM-38) y Marcos la pantalla (SCRUM-86) |
| US-003 Cierre de sesión | Ángel lo hace en el servidor (SCRUM-39) y Marcos pone el botón (SCRUM-181) |
| US-005 Perfil | Raúl hace la parte del servidor (SCRUM-92) y Samuel la pantalla (SCRUM-41) |

## Lo que se hace al final de la iteración

| Tarea | Quién | Qué es |
|---|---|---|
| Pruebas de las funcionalidades (SCRUM-183) | Raúl (DevOps/QA) | Probar las cuatro historias contra sus criterios de aceptación. El perfil lo prueba Marcos, porque lo ha programado Raúl y así nadie prueba su propio trabajo |
| Integración en develop (SCRUM-184) | Ángel (Tech Lead) | Unir las ramas a `develop` con Pull Requests revisadas por otra persona |
| Revisión del sprint (SCRUM-158) | Luis (Product Owner) | Validar cada historia y decidir cuáles se aceptan |
| Retrospectiva y planificación del IT-02 | Samuel (Scrum Master) | Ver qué ha ido bien y qué no, y preparar la siguiente iteración |

## Qué ha pasado con las subtareas que ya había

No hemos borrado nada. Lo que ya estaba hecho, con sus commits y sus horas, sigue igual. Solo lo hemos colocado donde le toca ahora:

- **Los diseños de Ángel** de las cuatro historias ya estaban terminados. Se hicieron antes de empezar a programar, así que los hemos movido a la planificación del sprint (SCRUM-156).
- **Las pruebas** se han movido a "Pruebas de las funcionalidades" (SCRUM-183).
- **Las validaciones del Product Owner** se han movido a la revisión del sprint (SCRUM-158).
- **Los seguimientos del Scrum Master** que había en cada historia se han convertido en las partes de programación de las parejas, porque ahora cada pareja se organiza sola. El de la US-001, que ya estaba empezado, se ha movido al seguimiento diario (SCRUM-157).

## Subtareas de código y pruebas automáticas

Un poco después, también el 12/11/2026, acordamos dos cosas más:

- **Cada subtarea dentro de una historia es literalmente añadir código**, sin importar el rol. En esta iteración ya era así, porque los diseños los habíamos pasado a la planificación del sprint.
- **Las pruebas del final son automáticas**: cada prueba se escribe como código y se guarda en el repositorio, como las 26 que hizo Marcos para el registro. Así se pueden repetir siempre que cambie algo.

La prueba del registro (SCRUM-84) se cerró ese mismo día. Raúl confirmó al equipo que la había hecho, y ya estaban las pruebas automáticas de Marcos, que cubren lo que pide la historia.

## Horas

Cada historia **mantiene las mismas horas** que tenía (12, 6, 4 y 4 h). Lo único que cambia es quién las hace. La única tarea nueva es la integración en `develop` (1 h 30 min), que antes no estaba planificada y hacía falta.
