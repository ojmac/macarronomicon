# Macarronomicón — instrucciones para Claude

Recetario personal de Óscar (PWA estática en GitHub Pages: https://ojmac.github.io/macarronomicon/).
Sin build ni dependencias: `index.html`, `app.css`, `app.js`, `sw.js`, `manifest.webmanifest`, datos en `recetas.json`, fotos en `fotos/`.

## Regla principal
Toda receta que salga en un chat con Óscar se añade aquí (commit + push a `main`) sin que tenga que pedirlo.
Si la receta ya existe con otro enfoque, actualiza la existente o crea una variante con id distinto; pregúntale si dudas.

## Añadir una receta
Añade un objeto al array `recetas` de `recetas.json` (JSON válido, español, tono de Óscar: directo, sin florituras):

```json
{
 "id": "slug-unico",
 "apodo": "Nombre cachondo (opcional, sale en grande)",
 "titulo": "Nombre real del plato",
 "categoria": "Una de `categorias` (puedes añadir una nueva al array)",
 "descripcion": "Una o dos frases.",
 "raciones": 2,
 "unidad": "raciones",
 "tiempo": "40 min",
 "foto": null,
 "ingredientes": [
  {"seccion": "Salsa"},
  {"cant": 400, "ud": "g", "nombre": "ternera en tiras"},
  {"cant": 2, "nombre": "dientes de ajo"},
  {"nombre": "sal, al gusto"}
 ],
 "pasos": [{"titulo": "Sellar", "texto": "Qué hacer y cómo saber que está.", "seg": 90}],
 "notas": ["Truco o variante"],
 "maridaje": {"tipo": "Tinto|Blanco|Rosado|Espumoso|Generoso|Dulce|Cerveza|Sin alcohol", "vino": "Vino concreto", "porque": "Por qué casa", "alt": "Alternativa"}
}
```

- Unidades `ud`: g, kg, ml, l, cda, cdta (o sin `ud` para piezas). Cantidades para `raciones`; la app escala.
- `"fija": true` si no se puede escalar (p. ej. una pieza de curado).
- `seg` solo en pasos con espera; da temporizador en modo cocina.
- Ingredientes de España (aceite de oliva, harina si no hay maicena…) salvo que Óscar diga otra cosa.

## Fotos
Cuando Óscar mande una foto de un plato: guárdala como `fotos/<id>.jpg` (JPEG, lado largo 1600 px, calidad ~82, sin EXIF/GPS) y pon `"foto": "fotos/<id>.jpg"` en su receta.
- Óscar suele mandar varias fotos del mismo plato: elige tú la mejor (comparando también con la que ya tenga la receta) y deja solo esa. No preguntes.

## Cambios de código
- Si tocas `index.html`, `app.css`, `app.js` o `sw.js`, sube `VERSION` en `sw.js` (mcn-v2, mcn-v3…) para que el iPhone coja la versión nueva. Avisa a Óscar de que puede tener que cerrar y abrir la app.
- `recetas.json` y `fotos/` no necesitan subir la versión (se piden a la red primero).
- Mobile-first, tema negro, Poppins + Cormorant Garamond itálica, acento dorado. Mantén el estilo.
- Valida antes de subir: `node -e "JSON.parse(require('fs').readFileSync('recetas.json','utf8'))"`.

## Web pública Casa Macarrón
- `"web": "emiliana"` (sección El cuaderno de Emiliana) o `"web": "casa"` (La cocina de casa) marca las recetas que salen en la web pública (repo aparte `casa-macarron`). Sin `web` = solo privada.
- `"origen"`: etiqueta opcional de procedencia (p. ej. "De mis amigas rumanas").
- No marques para la web recetas que parezcan copiadas de libros o revistas, ni las muy estándar; pregunta a Óscar si dudas.
