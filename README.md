[index.html](https://github.com/user-attachments/files/25380716/index.html)
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Centro Educativo Hilda Celeste Ramírez Matos</title>
    
    <link href="https://unpkg.com/aos@2.3.1/dist/aos.css" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <script src="https://identity.netlify.com/v1/netlify-identity-widget.js"></script>

    <style>
        :root {
            --azul: #003366; --dorado: #d4af37; --gris: #f4f4f4;
        }
        body { font-family: 'Segoe UI', sans-serif; margin: 0; scroll-behavior: smooth; }
        nav { background: var(--azul); padding: 15px 5%; display: flex; justify-content: space-between; position: sticky; top: 0; z-index: 100; color: white; }
        .hero { 
            height: 70vh; background: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)), url('img/portada.jpg'); 
            background-size: cover; background-position: center; display: flex; flex-direction: column; 
            justify-content: center; align-items: center; color: white; text-align: center;
        }
        .section { padding: 60px 5%; text-align: center; }
        .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 20px; }
        .card { padding: 20px; border-radius: 10px; box-shadow: 0 4px 8px rgba(0,0,0,0.1); background: white; }
        .btn { background: var(--dorado); padding: 10px 20px; color: var(--azul); text-decoration: none; border-radius: 5px; font-weight: bold; }
        .gallery img, .video-container iframe { width: 100%; border-radius: 10px; margin-bottom: 10px; }
        footer { background: #111; color: white; padding: 40px; text-align: center; }
    </style>
</head>
<body>

    <nav>
        <div class="logo">CE Hilda Celeste Ramírez Matos</div>
        <div id="menu">
            <a href="#inicio" style="color:white; margin-left:15px">Inicio</a>
            <a href="#galeria" style="color:white; margin-left:15px">Galería</a>
            <a href="#contacto" style="color:white; margin-left:15px">Contacto</a>
        </div>
    </nav>

    <header class="hero" id="inicio">
        <h1 data-aos="zoom-in">Bienvenidos al Centro Educativo</h1>
        <p data-aos="fade-up">Formando con valores en Jaquimeyes</p>
    </header>

    <section class="section">
        <h2 data-aos="fade-right">Identidad Institucional (PEC)</h2>
        <div class="grid">
            <div class="card" data-aos="flip-left">
                <i class="fas fa-bullseye fa-2x"></i>
                <h3>Misión</h3>
                <p id="mision-text">Cargando...</p>
            </div>
            <div class="card" data-aos="flip-right">
                <i class="fas fa-eye fa-2x"></i>
                <h3>Visión</h3>
                <p id="vision-text">Cargando...</p>
            </div>
        </div>
    </section>

    <section class="section gris" id="galeria">
        <h2>Multimedia y Videos</h2>
        <div class="grid gallery" id="media-grid">
            </div>
    </section>

    <footer id="contacto">
        <p>© 2024-2028 - Proyecto Educativo de Centro</p>
        <div id="redes-sociales"></div>
    </footer>

    <script src="https://unpkg.com/aos@2.3.1/dist/aos.js"></script>
    <script>
        AOS.init();
        // Script para abrir el panel al loguearse
        if (window.netlifyIdentity) {
            window.netlifyIdentity.on("init", user => {
                if (!user) {
                    window.netlifyIdentity.on("login", () => {
                        document.location.href = "/admin/";
                    });
                }
            });
        }
    </script>
</body>
</html>
