<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8">
  <title>Generador de links - Galaxy of Love</title>
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <style>
    body { font-family: Arial, Helvetica, sans-serif; background:#0b0b0f; color:#fff; display:flex; align-items:center; justify-content:center; height:100vh; margin:0; }
    .box { background: #0f1220; padding:20px; border-radius:10px; box-shadow: 0 6px 30px rgba(0,0,0,0.6); width: 680px; max-width:94%; }
    button { background:#0949f0; color:#fff; border:none; padding:10px 14px; border-radius:8px; cursor:pointer; font-weight:600; }
    a.btn { display:inline-block; margin-right:10px; padding:10px 14px; border-radius:8px; color:#fff; text-decoration:none; }
    a.open { background:#0949f0; }
    a.download { background:#ff6030; }
    pre { max-height:160px; overflow:auto; background:#05060a; padding:12px; border-radius:6px; color:#9aa3c7; font-size:12px; }
  </style>
</head>
<body>
  <div class="box">
    <h3 style="margin-top:0">Generador de enlace y descarga</h3>
    <p>Pulsa el botón para generar los enlaces para abrir o descargar tu página "Galaxy of Love".</p>
    <div style="margin-bottom:12px;">
      <button id="createLinks">Crear link y descarga</button>
    </div>
    <div id="links" style="margin-bottom:12px;"></div>
    <details>
      <summary style="cursor:pointer; color:#9aa3c7">Vista previa (parte del HTML original)</summary>
      <pre id="preview">(se muestra una parte para evitar insertar todo aquí)</pre>
    </details>
  </div>

  <script>
    // Aquí se ha incrustado tu HTML original en la variable htmlContent.
    // Para evitar que el parser cierre este script prematuramente, todas las ocurrencias de "</script>"
    // dentro del contenido original están escapadas como "<\/script>".
    const htmlContent = `<!doctype html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Galaxy of Love</title>
    <link href="https://fonts.googleapis.com/css2?family=Pacifico&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html, body {
            overflow: hidden;
            height: 100%;
            background: #000;
            font-family: Georgia, serif;
        }

        .webgl {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            outline: none;
        }

        /* Floating CSS hearts in background */
        .heart {
            position: absolute;
            color: rgba(255, 100, 100, 0.15);
            font-size: 24px;
            animation: float 15s infinite ease-in-out;
            z-index: 0;
            pointer-events: none;
        }

        @keyframes float {
            0%, 100% {
                transform: translateY(0) rotate(0deg);
                opacity: 0.3;
            }
            50% {
                transform: translateY(-20px) rotate(10deg);
                opacity: 0.7;
            }
        }

        .credits {
            position: fixed;
            bottom: 15px;
            left: 50%;
            transform: translateX(-50%);
            color: #fff;
            font-family: 'Pacifico', cursive;
            font-size: 16px;
            text-align: center;
            text-shadow: 
                0 0 3px #fff,
                0 0 6px #fff,
                0 0 10px #ff6030,
                0 0 15px #ff6030;
            z-index: 10;
            pointer-events: none;
        }
        
        .instructions {
            position: fixed;
            top: 20px;
            left: 50%;
            transform: translateX(-50%);
            color: rgba(255, 255, 255, 0.7);
          
