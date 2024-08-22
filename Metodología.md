**DOD / DOR**
**DOR**
> * Cada US debe tener su título descriptivo.
> * Cada US debe tener su ID único.
> * Cada US debe tener  una etiqueta de prioridad asignada:
> * High
> * Medium
> * Low
> * Tener una estimación de esfuerzo específica del esfuerzo para cada User Story.
> * Las US deben tener identificadas todas sus dependencias de otras partes del programa.
> * Las US deben tener una funcionalidad.
> * Cada US debe tener sus criterios de aceptación.
> * Aprobación del PO

**DOD**
> * Las User Story deben estar con su respectiva documentación.
> * Las User Story deben cumplir con todas los criterios de aceptación
> * Las User Story no deben tener ningún bug asociado.
> * Las User Story deben pasar la aprobación de su review.
> * Los cambios de UML, debe ser aprobado por todo el Team.

***

**Gitflow** 
En cuanto a la política de ramas en el desarrollo del proyecto:

> * Main: Es la rama principal del proyecto y contiene el código de producción. Nunca se trabaja directamente en esta rama, excepto para hotfixes (correcciones urgentes).
> * Develop: Es la rama de desarrollo principal. Tampoco se trabaja directamente en ella. Todas las ramas de feature se crean a partir de esta rama. 
> * Feature: Son ramas donde se trabaja normalmente en las nuevas características. Se crean a partir de la rama develop y se eliminan cuando se integran.
> * Cada rama feature deberá ser nombrada con el ID y el título de la tarjeta correspondiente, ej. feature/ID-01/TiutloTarjeta
> * Hotfix: Se usan para corregir errores críticos en la producción. Se crean desde master y se fusionan tanto con master como con develop para implementar el hotfix en producción y mantenerlo disponible para nuevos desarrollos. ej. hotfix/ID-01/TiutloTarjeta
> * Bugfix: Son ramas para corregir errores que aún no han llegado a producción. Se crean desde develop. ej. bugfix/ID-01/TiutloTarjeta

**Las ramas principales son:**
* Main: Contiene el código de producción y se fusiona con el código de desarrollo a través de releases.
* Develop: Contiene código de preproducción y recibe las integraciones de las features cuando están completadas.

**Durante el ciclo de desarrollo se utilizan varios tipos de ramas:**
* Feature: Para cada tarea se crea una nueva rama que parte de develop.
* Hotfix: Rama para corregir incidencias críticas en producción, parte de main.

**Pull Request**

![image](https://github.com/user-attachments/assets/06b9c226-0c7d-4c74-827f-46532859803f)

 El nombre del pull request debe ser el mismo que el de la tarjeta asociada en el tablero. ej. Feature/ID-NroID/Titulo-De-La-Tarjeta
Descripción del pull request:
> * Descripción de lo que se hizo
> * Debe tener el link de la tarjeta asociada a la rama que se está solicitando fusionar.
> * (Opcional) Notas: Comentarios que tenga que tomar en cuenta los code reviews  sobre el pull request
> * Developer: Mencionar al developer que realizó el feature
> * Code Reviews: Mencionar a los code reviews asignados al pull request, mínimo tiene se tiene que asignar a uno a dos code reviews y el pull request debe ser aprobado por ese review. 
> * Etiqueta: Mencionar a través de una etiqueta si es bugFix, feature, uml, hotFix y release.
> * Convención de los commits
> * Es necesario que existan ciertas reglas para que el historial sea legible. Por eso añadiremos prefijos para darle significado a los commits teniendo así commits semánticos. 

**Formato:**

**<tipo-de-commit>: <descripción>**

**Tipo de commit:** Prefijos predeterminados.
**Descripción: **Específica lo que se realizó, una pequeña descripción clara y corta.


**Ejemplo:**

> feat: add new search feature
> ^--^  ^--------------------^
> │     │
> │     └--> # Descripción de los cambios
> │
> └──------> # Tipo del cambio

**Estos serían los prefijos:**

> feat: Una nueva característica para el usuario.
> fix: Arregla un bug que afecta al usuario.
> perf: Cambios que mejoran el rendimiento.
> revert: Revertir cambios de un commit.
> ci: Cambios en la integración continua.
> docs: Cambios en la documentación.
> refactor: Refactorización del código como cambios de nombre de variables o funciones.
> style: Cambios de formato, tabulaciones, espacios o puntos y coma, etc; no afectan al usuario.
> chore: Tareas de mantenimiento, configuración, o actualizaciones que son necesarias para el proyecto.
> test: Añade tests o refactoriza uno existente.

**GIT FLOW APP**

![image](https://github.com/user-attachments/assets/da4a6411-381a-4e34-99fc-1e33f26f7e3c)

