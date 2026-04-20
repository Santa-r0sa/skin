# skin

Pieza web interactiva para pantallas tactiles y desktop.

## Como abrirla

1. Entra a esta carpeta.
2. Corre un servidor local.
3. Abre la URL en tus dispositivos.

Ejemplo:

```bash
python3 -m http.server 8000
```

Luego abre:

```text
http://localhost:8000
```

## Como sincronizar dispositivos

Todos los dispositivos que abran la misma URL con el mismo parametro `seed` usan la misma imagen base.

Ejemplo:

```text
http://localhost:8000/?seed=mesa-1
```

Cada toque cambia el fragmento, pero la foto base sigue siendo la misma.

Ademas, la secuencia de fragmentos ahora se recorre en un orden estable por `seed`, para que la deriva visual de una sesion sea mas consistente.

## Importante sobre el poema

En [app.js](/Users/fiorelladelcastillo/Documents/Codex/skin/app.js), reemplaza el arreglo `POEM_LINES` con las lineas del poema que quieras usar.

Deje un placeholder para que podamos integrar el texto exacto cuando tu me lo compartas.

La interfaz tambien muestra la linea activa en una orbita flotante dentro de la escena, y el trazo usa esa misma linea para dibujar sobre la imagen.

## Archivos de imagen

Las fotos estan en:

- [assets/images/cuerpo_03.jpg](/Users/fiorelladelcastillo/Documents/Codex/skin/assets/images/cuerpo_03.jpg)
- [assets/images/cuerpo_06.jpg](/Users/fiorelladelcastillo/Documents/Codex/skin/assets/images/cuerpo_06.jpg)
- [assets/images/cuerpo_09.jpg](/Users/fiorelladelcastillo/Documents/Codex/skin/assets/images/cuerpo_09.jpg)
