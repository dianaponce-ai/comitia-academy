# Comitia Academy · Prototipo

Prototipo navegable de la plataforma de capacitación de Comitia, desarrollado por Nifty Agency.

- Sitio estático: `index.html` + `assets/` (sin build).
- Contenido: 4 módulos del curso BUE · Auxiliares Salta migrados desde los SCORM de Articulate Rise.
- Módulo 1: video introductorio hecho con IA (`assets/intro-m1.mp4`). Módulo 3: imágenes y video originales del curso.
- Datos de participantes ficticios. El estado de la demo se guarda en el navegador (localStorage).

## Deploy en Vercel
Importar el repo en Vercel con el preset **Other**, sin build command y con la raíz como output.

El sitio no se indexa (robots + X-Robots-Tag noindex).
