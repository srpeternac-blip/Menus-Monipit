# PMR app (Menús y Limpieza)
App familiar en GitHub Pages, sin compilar. `index.html` es el inicio, con las dos opciones; `menus.html` es Menús Monipit y `limpieza.html` la limpieza de los findes. Los datos viven en la hoja de Drive de los usuarios, a través de su Apps Script. La dirección del script se guarda en cada aparato (se pone una vez en Menús y vale para las dos): no escribirla nunca aquí, porque el repositorio es público.

## Aspecto (lo pidió el usuario, vale para las dos)
- Mismo formato: arriba, botón de casa, Tolo (`tolo-come.webp`, `tolo-limpia.webp`) y el título en mayúsculas; debajo, las flechas con la fecha y nada más («Del 2 al 8 de enero», «2 y 3 de enero»); abajo, la barra de pestañas. El inicio, en morado degradado con dos botones en relieve.
- Sin textos de instrucciones ni explicaciones. De Drive solo se avisa si no se puede guardar.

## Limpieza
- Cada finde se nombra por su domingo. Lo no hecho pasa el lunes al finde siguiente, en rojo, y con «!!» a las dos semanas. En amarillo, solo las extras.
- Crear o editar desde Finde cambia solo el texto de esa vez (al añadir también se puede elegir una de la lista, solo para ese finde); desde Tareas, la tarea entera, con categoría y periodicidad.
- Se guarda entera en una fila de la pestaña Menus con weekId `limpieza`. No es una fecha y por eso Menús no la mira: no ponerle una.
- Solo las tareas que han dicho los usuarios: no inventar ninguna. Cuándo toca cada una lo organizan ellos: lo que no tenga fecha dicha va «Sin fecha» (p vacía) y no sale en ningún finde.
- La lista de partida es `inicial()`. Una clave nueva se añade sola a lo ya guardado (`alDia`); cambiar una que ya existe no cambia la guardada.

## Añadir el menú del cole de un mes
El usuario pasa una foto del menú mensual. Transcribirla y añadir los días a `menu-r.json`, sin borrar los meses anteriores:
`{"2027-01-08": "Lentejas estofadas, merluza al horno con ensalada, fruta"}`
- Una clave por día lectivo, con fecha AAAA-MM-DD. Primero, segundo y postre separados por comas.
- Sin calorías, alérgenos ni el nombre del colegio.
- Comprobar que cada fecha cae en el día de la semana de la foto. Lo que no se lea bien se pregunta, no se inventa.

## Categorías de los platos
- Las pone la app (`clasifica`, en `menus.html`). Lo que confirma el usuario se guarda en las etiquetas del plato, con la marca `fijo`: entonces manda eso y ya no se deduce.
- Las categorías propias (`cat:Nombre=palabra`) y las parejas que no son repetidas (`dis:a+b`) van en la lista de etiquetas de la hoja, con `saveTags`.
- Los platos repetidos se preguntan siempre; la app no borra ninguno sola.
- Las sugerencias salen de la lista `IDEAS`. Si el usuario pide más, añadirlas ahí, sin repetir platos que ya tenga.
- Los sándwiches se ven en Platos, pero no entran al generar la semana.
