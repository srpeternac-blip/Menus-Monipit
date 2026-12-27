# Menús Monipit
Un solo `index.html`, sin compilar, en GitHub Pages. Los datos de la semana y los platos viven en la hoja de Drive de los usuarios, a través de su Apps Script. La dirección del script se guarda en cada aparato: no escribirla nunca aquí, porque el repositorio es público.

## Añadir el menú del cole de un mes
El usuario pasa una foto del menú mensual. Transcribirla y añadir los días a `menu-r.json`, sin borrar los meses anteriores:
`{"2027-01-08": "Lentejas estofadas, merluza al horno con ensalada, fruta"}`
- Una clave por día lectivo, con fecha AAAA-MM-DD. Primero, segundo y postre separados por comas.
- Sin calorías, alérgenos ni el nombre del colegio.
- Comprobar que cada fecha cae en el día de la semana de la foto. Lo que no se lea bien se pregunta, no se inventa.

## Categorías de los platos
- Las pone la app (`clasifica`, en `index.html`). Lo que confirma el usuario se guarda en las etiquetas del plato, con la marca `fijo`: entonces manda eso y ya no se deduce.
- Las categorías propias (`cat:Nombre=palabra`) y las parejas que no son repetidas (`dis:a+b`) van en la lista de etiquetas de la hoja, con `saveTags`.
- Los platos repetidos se preguntan siempre; la app no borra ninguno sola.
- Las sugerencias salen de la lista `IDEAS`. Si el usuario pide más, añadirlas ahí, sin repetir platos que ya tenga.
- Los sándwiches se ven en Platos, pero no entran al generar la semana.
