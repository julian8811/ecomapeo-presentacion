# EcoMapeo · Del mundo a Colmayor

Presentación interactiva y atlas en un sitio estático. El archivo `index.html` contiene la presentación, los datos y las imágenes integradas.

## GitHub Pages

En la configuración del repositorio, abrir **Settings → Pages**, seleccionar **Deploy from a branch** y elegir la rama y la carpeta `/(root)` donde se encuentre `index.html`.

## Vercel

Importar el repositorio como proyecto de tipo **Other**. La raíz del proyecto debe ser la carpeta que contiene `index.html`. No requiere comandos de instalación ni de compilación.

## Prueba local

Desde esta carpeta, ejecutar `python -m http.server 8000` y abrir `http://localhost:8000`.