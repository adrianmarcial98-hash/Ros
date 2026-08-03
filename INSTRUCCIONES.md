# Instrucciones para ejecutar el proyecto localmente

Este repositorio contiene `index.html` que descarga desde el `README.md` una variable llamada `htmlContent` y la inyecta en la página. Para que el fetch funcione correctamente debes servir los archivos por HTTP(S) — abrir `index.html` con file:// no funciona.

A continuación tienes pasos rápidos para ejecutar localmente y comprobar que todo funcione.

Requisitos
- Tener instalado Python 3 o Node.js (opcional).
- Un navegador moderno (Chrome, Firefox, Edge, Safari).

Opción A — Servidor rápido con Python 3 (recomendado)
1. Clona el repositorio (si no lo has hecho):

   git clone https://github.com/adrianmarcial98-hash/Ros.git
   cd Ros

2. Inicia un servidor HTTP en la carpeta del proyecto:

   python -m http.server 8000

3. Abre en el navegador:

   http://localhost:8000/index.html

Opción B — Usando `npx serve` (Node.js)
1. Si tienes Node.js instalado, desde la carpeta del proyecto ejecuta:

   npx serve -l 8000

2. Abre en el navegador:

   http://localhost:8000/index.html

Opción C — VS Code (Live Server)
1. Abre la carpeta en VS Code.
2. Instala y activa la extensión Live Server.
3. Haz clic en "Go Live" y abre la URL generada (normalmente `http://127.0.0.1:5500/index.html`).

Qué comprobar si no funciona
- Error de CORS o fetch fallido: asegúrate de que estás accediendo por http(s) y no por file://.
- Si el botón muestra "No se encontró htmlContent en README.md": abre https://raw.githubusercontent.com/adrianmarcial98-hash/Ros/main/README.md y verifica que exista la variable `const htmlContent = `...`` (uso de backticks). El extractor en `index.html` busca exactamente esa cadena.
- Si el HTML inyectado carga recursos relativos (CSS o imágenes), ten en cuenta que las rutas relativas se resolverán respecto a la URL de `index.html` o de la página generada. Si hay problemas, usa URLs absolutas o ajusta las rutas.

Opcional: abrir la página extraída en una pestaña nueva y ofrecer descarga
Si prefieres que el contenido extraído se abra en una pestaña nueva y/o se ofrezca un enlace para descargarlo, puedes reemplazar la parte de `document.write(html)` en `index.html` por:

```js
const blob = new Blob([html], { type: 'text/html' });
const url = URL.createObjectURL(blob);
// abrir en pestaña nueva
window.open(url, '_blank');
// crear enlace de descarga (opcional)
const a = document.createElement('a');
a.href = url;
a.download = 'galaxy-of-love.html';
a.textContent = 'Descargar página';
document.body.appendChild(a);
```

Si quieres, puedo aplicar ese cambio en `index.html` y añadir un botón para descarga — dime si lo actualizo aquí en el repo.

Contacto
Si hay algún error que aparezca en la consola del navegador, pega aquí el mensaje y te ayudo a resolverlo.
