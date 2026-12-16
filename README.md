# Café El Silencio: sitio web

Sitio estático de una sola página (HTML y CSS, sin dependencias). Los pedidos se envían por WhatsApp.

## Estructura

```
index.html
images/        <- aquí van tus fotos
README.md
```

## Publicar en GitHub Pages

1. Sube `index.html`, `README.md` y la carpeta `images/` a un repositorio.
2. En el repositorio: **Settings > Pages > Build and deployment > Deploy from a branch**.
3. Elige la rama `main` y la carpeta `/ (root)`, y guarda. En unos minutos tendrás una URL pública.

## Imágenes

Guarda las fotos en `images/` con estos nombres exactos. Mientras una foto no exista, la página muestra un recuadro con su etiqueta.

| Archivo | Dónde aparece | Tamaño sugerido |
|---|---|---|
| `hero.jpg` | Portada, a la derecha del título | 1200 x 1200 px |
| `producto-500g-medio.jpg` | Tarjeta del café de 500 g | 800 x 600 px |
| `producto-2500g-medio.jpg` | Tarjeta de 2,5 kg tostado medio | 800 x 600 px |
| `producto-2500g-medio-alto.jpg` | Tarjeta de 2,5 kg tostado medio-alto | 800 x 600 px |
| `fundador.jpg` | Sección "La finca" | 1000 x 1000 px |
| `galeria-1.jpg` a `galeria-6.jpg` | Galería: vista general, plantas Castillo, cerezas, paisaje, cultivo y secado | 1000 x 1000 px |

Usa JPG o WebP de menos de 300 KB cada una. Si usas otra extensión, cambia el nombre en `index.html` (busca `images/`).

## Datos por completar

Están marcados en amarillo en la página. Búscalos en `index.html` y reemplázalos:

- Ninguno por ahora.

## Notas

- El formulario no guarda datos: arma el mensaje y abre WhatsApp (+56 9 6442 7207).
- Los precios se muestran más IVA 19%. Si cambian, edita el texto de cada tarjeta y las opciones del formulario.
- La palabra "orgánico" no se usa a propósito: en Chile exige certificación del SAG (Ley 20.089).
