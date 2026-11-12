# Implementación: trabajo del Product Owner (IT-01 e IT-02)

En esta página explico lo que me toca hacer como Product Owner en las dos primeras iteraciones y por qué lo he decidido así. Cada uno del equipo hace solo sus subtareas, y estas son las mías.

## Cómo me he organizado

Casi todas mis subtareas se llaman "Aclarar y validar", porque tienen dos partes que no pasan a la vez:

1. **Aclarar**, al principio. En las especificaciones quedaban algunas cosas sin concretar, como cuántos caracteres tiene que tener una contraseña o cuántas fotos se pueden subir. Si no lo decido yo, cada compañero lo haría a su manera. Por eso esta parte va primero: el Tech Lead, el Developer y DevOps/QA la necesitan para empezar.
2. **Validar**, al final. Es comprobar que la historia terminada hace lo que pedimos y darla por buena. Esta parte tiene que esperar a que el resto termine: primero se diseña, luego se programa, luego se prueba, y lo último es mi validación.

Por eso cada subtarea va a tener **dos commits**. El primero sube las aclaraciones a la especificación de la historia y deja la subtarea abierta. El segundo, cuando valide, la cierra.

Las aclaraciones las subo a la especificación de cada historia, en su rama, en un apartado llamado "Aclaraciones del Product Owner". Así quien trabaje en esa rama las tiene a mano.

## Iteración 1

> **Cambio del 12/11/2026:** en esta iteración pasamos a trabajar por parejas (ver [Organización por parejas (IT-01)](Organización-por-parejas-(IT‐01))). Mis validaciones ya no están dentro de cada historia: ahora están dentro de la **revisión del sprint (SCRUM-158)**, porque se hacen todas al final de la iteración. Mis aclaraciones y mis commits siguen igual.

| Subtarea | Historia | Qué me toca | Aclarar | Validar |
|---|---|---|---|---|
| SCRUM-35 | US-001 Registro | Aclarar y validar | Hecho | Hecho (12/11/2026) |
| SCRUM-37 | US-002 Inicio de sesión | Validar | No hace falta | Pendiente |
| SCRUM-182 | US-003 Cierre de sesión | Validar | No hace falta | Pendiente |
| SCRUM-40 | US-005 Perfil | Aclarar y validar | Hecho | Pendiente |
| SCRUM-158 | Revisión del sprint IT-01 | Dirigir la reunión | No hace falta | Pendiente |

### SCRUM-35 · US-001 Registro de usuarios

**Qué faltaba por decidir:** el criterio dice que la contraseña tiene que tener una "fortaleza mínima", pero no dice cuál. Tampoco estaba claro si solo se aceptan correos de la UEx.

**Qué he decidido:**
- La contraseña tiene que tener **8 caracteres como mínimo, con al menos una letra y un número**.
- Se acepta **cualquier correo válido**, no solo los de la UEx.

**Por qué:** 8 caracteres con letra y número es lo que piden casi todas las webs. Es fácil de recordar y ya no vale una contraseña tan simple como "1234". Con los correos, mucha gente usa su correo personal para todo, y si solo dejáramos los de la UEx podríamos dejar fuera a alguien que ha perdido algo en la facultad.

**Una aclaración más (11/11/2026):** al leer el diseño técnico de Ángel (SCRUM-85) vi que quedaba una duda que era mía: si alguien con una cuenta desactivada puede volver a registrarse con el mismo correo. He decidido que **no**. El registro se rechaza y esa persona tiene que pedir al administrador que le reactive la cuenta. Así nunca hay dos cuentas con el mismo correo, y al reactivarla recupera sus publicaciones y su historial, que se conservan al desactivar (US-024). Lo dejé como comentario en SCRUM-35 para que lo viera el equipo, y la añadí a la especificación en el commit de validación.

**Validación (12/11/2026):** comprobé el registro que programó Marcos (SCRUM-83) y las pruebas automáticas, que pasan todas. La contraseña pide 8 caracteres con letra y número, se acepta cualquier correo válido y no deja registrar un correo que ya tiene cuenta, aunque esté desactivada. Cumple los criterios de aceptación, así que la doy por buena. SCRUM-35 está cerrada y la US-001 terminada.

### SCRUM-37 · US-002 Inicio de sesión

Esta subtarea es solo de validar, así que de momento no hay nada que hacer. Cuando esté terminada comprobaré sobre todo los mensajes de error: si el correo o la contraseña están mal, el mensaje tiene que ser el mismo en los dos casos, para no dar pistas de qué correos están registrados.

### SCRUM-40 · US-005 Perfil

**Qué faltaba por decidir:** qué datos del perfil se pueden cambiar y qué formato tiene el teléfono.

**Qué he decidido:**
- Se pueden editar el **nombre, los apellidos y el teléfono**. El **correo no se puede cambiar**.
- El teléfono tiene **9 cifras**, y se puede poner **+34** delante si se quiere.

**Por qué:** el correo es lo que identifica la cuenta. Se usa para entrar y para recuperar la contraseña, así que si se pudiera cambiar sin más se complicaría mucho. El teléfono lo dejamos en formato español porque la aplicación es para la UEx y casi todo el mundo tendrá un número de aquí.

**Qué falta:** validar el perfil cuando esté terminado.

### SCRUM-182 · US-003 Cierre de sesión

Esta subtarea no estaba en la planificación inicial. Al repasar la iteración 1 vimos que la US-003 solo tenía diseño, pruebas y seguimiento: nadie la programaba y nadie la validaba, así que no se podía terminar. El 12/11/2026 añadimos dos subtareas en Jira: SCRUM-181, para que Marcos la programe, y esta, para validarla yo. Cada una es de media hora, así que la historia pasa de 3 h a 4 h.

Cuando esté programada y probada, comprobaré que después de cerrar sesión no se puede volver a entrar en las zonas privadas sin iniciar sesión otra vez.

### SCRUM-158 · Revisión del sprint IT-01

Es la reunión del final del sprint, en la que el equipo enseña lo que ha terminado y yo decido qué historias se aceptan. Se hará cuando estén terminadas las historias de la iteración.

## Iteración 2

> **Cambio del 12/11/2026:** esta iteración también se organiza por parejas (ver [Organización por parejas (IT-02)](Organización-por-parejas-(IT‐02))). Mis validaciones están dentro de la **revisión del sprint (SCRUM-162)**, y mis aclaraciones siguen igual: las subiré a cada rama cuando exista.

| Subtarea | Historia | Qué me toca | Aclarar | Validar |
|---|---|---|---|---|
| SCRUM-42 | US-004 Recuperar la contraseña | Aclarar y validar | Hecho | Pendiente |
| SCRUM-44 | US-006 Cambiar la contraseña | Validar | Hecho (límite de intentos) | Pendiente |
| SCRUM-46 | US-007 Login con Microsoft | Aclarar y validar | Hecho | Pendiente |
| SCRUM-48 | US-008 Publicar un hallazgo | Aclarar y validar | Hecho | Pendiente |
| SCRUM-162 | Revisión del sprint IT-02 | Dirigir la reunión | No hace falta | Pendiente |

### SCRUM-42 · US-004 Recuperar la contraseña

**Qué faltaba por decidir:** cuánto dura el enlace que llega al correo y cuántas veces se puede pedir.

**Qué he decidido:**
- El enlace dura **30 minutos**.
- Se pueden pedir como mucho **3 enlaces por hora** para el mismo correo.

**Por qué:** media hora da tiempo de sobra para abrir el correo y cambiar la contraseña. Y si alguien se deja el enlace olvidado, deja de servir pronto. El límite de 3 por hora evita que alguien llene de correos la bandeja de otra persona pidiendo enlaces sin parar.

### SCRUM-44 · US-006 Cambiar la contraseña

Esta subtarea es sobre todo de validar, pero había una cosa abierta que el equipo necesita saber antes de programar: el límite de intentos fallidos. Lo dejo decidido: **después de 5 intentos seguidos con la contraseña actual mal, hay que esperar 15 minutos**. Así una persona puede equivocarse alguna vez sin problema, pero se frena a quien intente adivinar la contraseña.

### SCRUM-46 · US-007 Inicio de sesión con OAuth

**Qué faltaba por decidir:** en la especificación había una contradicción. El texto de la historia dice Microsoft, pero la tabla del final dice Google o GitHub.

**Qué he decidido:** el inicio de sesión alternativo será con **cuenta de Microsoft**, mejor si es la de la UEx.

**Por qué:** en la UEx todos los alumnos y el personal tienen cuenta de Microsoft con el correo de la universidad. Así la mayoría puede entrar con la cuenta que ya usa cada día, sin crear otra contraseña. He corregido también la tabla del final de la especificación para que ya no haya dos versiones.

### SCRUM-48 · US-008 Publicar un hallazgo

**Qué faltaba por decidir:** cuántas fotos se pueden subir, en qué formato y quién puede publicar.

**Qué he decidido:**
- Se pueden subir **de 1 a 5 fotos**, en **JPG o PNG**, de **5 MB como máximo** cada una.
- **Solo el Conserje** puede publicar hallazgos.

**Por qué:** con hasta 5 fotos se puede ver el objeto desde varios lados, y JPG y PNG son los formatos que saca cualquier móvil. El límite de 5 MB es para que la página no vaya lenta. Lo de que solo publique el Conserje ya lo decidimos en la decisión D-05 de "Objetivos y Alcance". Algunos criterios de la historia decían "el usuario", así que lo he aclarado para que nadie se líe.

### SCRUM-162 · Revisión del sprint IT-02

Igual que en la iteración 1: se hará al final del sprint, cuando estén terminadas sus historias.

## Qué depende de qué

Dentro de cada historia el orden es siempre el mismo:

**Tech Lead (diseña) → Developer (programa) → DevOps/QA (prueba) → Product Owner (valida)**

Mis aclaraciones van antes que todo eso, porque los demás las necesitan para empezar. Mi validación va después de todo, porque no se puede dar por buena una historia que aún no está programada ni probada.

A día 11/11/2026, las ramas de la iteración 1 están creadas pero todavía no tienen trabajo, y las de la iteración 2 aún no existen. Por eso, de momento, solo están hechas las aclaraciones. Las aclaraciones de la iteración 2 las subiré a cada rama en cuanto se cree.

## Registro

| Fecha | Qué se ha hecho |
|---|---|
| 11/11/2026 | Aclaraciones de US-001, US-005, US-004, US-006, US-007 y US-008 |
| 11/11/2026 | Subidas las aclaraciones de US-001 (commit de SCRUM-35, 45 min) y US-005 (commit de SCRUM-40, 15 min) a sus ramas. Las dos subtareas quedan En curso hasta que pueda validar. |
| 11/11/2026 | Decidido qué pasa con el correo de una cuenta desactivada en US-001 (pendiente en el diseño de SCRUM-85). Avisado al equipo con un comentario en SCRUM-35. |
| 12/11/2026 | Revisado el diseño del perfil (SCRUM-93). Pedí a Ángel que añadiera los apellidos y dejara el teléfono en 9 cifras con +34 opcional, y ya lo ha corregido. |
| 12/11/2026 | Añadidas en Jira las subtareas que le faltaban a la US-003: programarla (SCRUM-181, Marcos) y validarla (SCRUM-182, yo). La historia pasa de 3 h a 4 h. |
| 12/11/2026 | Pasamos a trabajar por parejas en la IT-01. Mis validaciones (SCRUM-35, 37, 40 y 182) se mueven a la revisión del sprint (SCRUM-158). |
| 12/11/2026 | La IT-02 también pasa a trabajar por parejas. Mis validaciones (SCRUM-42, 44, 46 y 48) se mueven a la revisión del sprint (SCRUM-162). |
| 12/11/2026 | Validado el registro (US-001), commit de SCRUM-35 (30 min). Añadida a la especificación la aclaración de las cuentas desactivadas. La subtarea queda cerrada. |
