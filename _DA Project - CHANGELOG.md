# [[02 01 2027]]

## DA: el reporte ya está en Overleaf

- Sesión: 78499c76-ed8c-481d-af10-2239f8b535eb
- Hora: 07:12
- Duración: 3 min
- MODIFICADA `[[DA Project - Customer Preference Clusters]]`: enlace al proyecto de Overleaf, donde el grupo edita el reporte.
- En Overleaf, el reporte compila en 9 páginas con XeLaTeX y con otras fuentes que el local. El enlace de edición se envió al grupo del proyecto.

___

# [[30 12 2026]]

## El roadmap de DA, con barras de avance

- Sesión: 015167b4-86d0-4cd6-a323-fafe0ff05aa8
- Hora: 22:36
- Duración: 15 min
- MODIFICADO `[[DA Project Roadmap.pdf]]` y su `.tex`: barras de avance en vez de etiquetas de estado, y una línea breve por fase y por subfase. 5 páginas.
- MODIFICADA `[[DA Project - Customer Preference Clusters]]`: la línea del roadmap.
- A confirmar: los porcentajes intermedios son estimaciones, como el 35 % de 1.3 y de 1.5, que un miembro de tres tiene hechas.

___

# [[29 12 2026]]

## Proyecto de DA: fuera los textos sobre el uso de IA

- Sesión: b0d3efaa-d8e1-4b37-9456-a8d87a21f0b4
- Hora: 09:09
- Duración: 2 min
- MODIFICADO `[[DA Project Report.pdf]]` y su `.tex`: sin el párrafo sobre el uso de IA.
- Quitada la misma línea del bloque anterior de DA en el registro y en los changelogs.

## Proyecto de DA: los dos modelos, los coches y el reporte

- Sesión: b0d3efaa-d8e1-4b37-9456-a8d87a21f0b4
- Hora: 22:20
- Duración: 2 h 21 min
- CREADO el código de la entrega en `DA/DA Project/Code`: el MIP con Gurobi y la heurística en `python/models.py`, `python/cars.py`, `test_models.py`, `experiments.py` y `results/`. `evaluation.py`, el script de los profesores, termina sin error y no cambió.
- CREADOS `[[DA Project Report.pdf]]` y su `.tex`: 9 páginas en inglés con los modelos, la elección de ε, los coches, las ideas que fallaron y los límites.
- MODIFICADO `[[DA Project Roadmap.pdf]]` y su `.tex`: estados al día, Gantt en la primera página y 5 páginas.
- MODIFICADA `[[DA Project - Customer Preference Clusters]]`: los modelos, el reporte, la carpeta `Code` y qué recordar en la defensa.
- HALLAZGO: el fichero de los coches tiene intercambiados los nombres `methanol` y `electric`. `cars.py` lo corrige, y con la corrección sale el resultado publicado de McFadden y Train.
- Tres auditorías independientes. La primera versión describía al revés los grupos de compradores y decía que el MIP no escala. Las dos cosas están corregidas.
- A confirmar: Pierre y Henrik no han revisado nada. Los datos no prueban que existan dos grupos de compradores, y el reporte lo dice.

___

# [[28 12 2026]]

## Informes de estado de los proyectos de SO y de DA

- Sesión: 6edf46b5-3b06-4c81-b8ea-d89051925d5f
- Hora: 23:36
- Duración: 8 min
- CREADOS `[[Informe de estado SO 28-12-2026.pdf]]` y `[[Informe de estado DA 28-12-2026.pdf]]`, con sus `.tex`, en `001 INBOX`, y enviados por Telegram con los dos roadmaps y `[[SO Project Report.pdf]]`.

## Proyecto de DA: el código pasa a un fork del repositorio del curso

- Sesión: 6edf46b5-3b06-4c81-b8ea-d89051925d5f
- Hora: 23:31
- Duración: 12 min
- CREADO el fork público `osmaza17/orra-dm-2026-27`, rama `main`, con nuestro código en la raíz, a petición de Óscar. `evaluation.py` termina sin error desde él.
- La carpeta `DA/DA Project/Code` es ahora el clon de ese fork, sin ningún archivo cambiado.
- El repositorio `osmaza17/da-customer-preference-clusters` se queda con el informe, el roadmap y las notas, sin `Code`.

## Proyecto de DA: repositorio público en GitHub

- Sesión: 6edf46b5-3b06-4c81-b8ea-d89051925d5f
- Hora: 23:25
- Duración: 8 min
- CREADO el repositorio público `osmaza17/da-customer-preference-clusters` con la carpeta `DA/DA Project` entera, a petición de Óscar. La carpeta es ahora un repositorio git.
- A CONFIRMAR: para la entrega, los profesores clonan un repositorio y ejecutan `evaluation.py` en su raíz, y aquí el código está en `Code`.

___

# [[26 12 2026]]

## Proyecto de DA: el roadmap por objetivos

- Sesión: abb4ac09-ed7c-4704-bf4f-fc84af4bb4fe
- Hora: 19:55
- Duración: 4 min
- CREADOS `[[DA Project Roadmap.pdf]]` y su `.tex`, en `DA/DA Project`: 4 páginas en inglés, con ocho fases, sus subfases y el estado de cada una, lo que falta para terminar y las decisiones abiertas.
- MODIFICADA `[[DA Project - Customer Preference Clusters]]`: sección nueva `# OUR DOCUMENTS`, con el enlace al roadmap y a su fuente.
- A confirmar: los estados salen de las notas del proyecto y de una prueba de la licencia de Gurobi de Óscar, que resuelve un modelo de 5000 variables. Las subfases con la marca P son propuestas que el grupo no ha acordado.

___

# [[23 12 2026]]

## Proyecto de DA: la nota del enunciado y el changelog

- Sesión: 3c29f14e-94e0-4a9d-aa02-00d0e0b0b0cc
- Hora: 05:23
- Duración: 3 min
- CREADA `[[DA Project - Brief]]`, en `DA/DA Project`: el enunciado explicado, con la página de cada punto, y sus fuentes.
- MODIFICADA `[[DA Project - Customer Preference Clusters]]`: enlaza la nota del enunciado en su primera línea, y se queda con el orden de trabajo, la primera versión del MIP y las ideas para la heurística.
- CREADO `_DA Project - CHANGELOG.md`, en `DA/DA Project`, con los bloques anteriores de hoy que ya tocaban el proyecto.

## Fuera el PDF que explicaba los proyectos de DA y de SO

- Sesión: 3c29f14e-94e0-4a9d-aa02-00d0e0b0b0cc
- Hora: 05:12
- Duración: 2 min
- BORRADOS `[[Qué hay que hacer en los proyectos de DA y de SO.pdf]]` y su `.tex`, de la raíz del vault a `.trash/`, a petición de Óscar.
- MODIFICADAS `[[DA Project - Customer Preference Clusters]]`, `[[SO Project - LLMs and Decisions under Uncertainty]]`, `[[DA - Decision Aid]]` y `[[SO - Stochastic Optimization]]`: ya no enlazan ese PDF.
- CORREGIDA `[[DA Project - Customer Preference Clusters]]`: los datasets vienen con un clon normal, sin `git lfs`.
- MODIFICADA `[[Practical Information for SO]]`: el enunciado no da fecha de defensa, ni hora para las dos entregas.

## Notas índice de los proyectos de DA y de SO

- Sesión: 3c29f14e-94e0-4a9d-aa02-00d0e0b0b0cc
- Hora: 05:05
- Duración: 5 min
- CREADAS las carpetas `DA/DA Project` y `SO/SO Project`, dentro de `ORRA MENTION IN 3A - PROJECT FOLDER`.
- CREADA `[[DA Project - Customer Preference Clusters]]`, en `DA/DA Project`: el enunciado, el código de partida, el material del curso que sirve al proyecto y las entregas.
- CREADA `[[SO Project - LLMs and Decisions under Uncertainty]]`, en `SO/SO Project`: el enunciado, de dónde salen los problemas, las entregas y las lecturas.
- MODIFICADAS `[[DA - Decision Aid]]` y `[[SO - Stochastic Optimization]]`: su sección PROJECT enlaza la nota índice nueva.
- MODIFICADA `[[Practical Information for SO]]`: el enunciado no da de dónde sacar los problemas, y el kit de partida que promete no está publicado el [[23 12 2026]].
- Los enunciados y `[[Qué hay que hacer en los proyectos de DA y de SO.pdf]]` se quedan donde estaban, y las dos notas los enlazan.
- A confirmar: las situaciones propias para los problemas de SO son una propuesta, y las notas van en inglés, como las de los cursos.
