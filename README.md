# Para-mi-gorda
Te amo y espero q te guste amor (me costó y quise q sea con una foto pero no le encuentro la vuelta) 
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Galaxia de Amor Lila 💜</title>
    <style>
        /* CONFIGURACIÓN GENERAL Y FONDO DE GALAXIA */
        body {
            margin: 0;
            padding: 0;
            background: radial-gradient(circle, #201635 0%, #0d091a 100%);
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            overflow: hidden;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            color: #e2d5f8;
        }

        /* CONTENEDOR PRINCIPAL */
        .galaxia-container {
            position: relative;
            width: 100%;
            height: 100%;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        /* CORAZÓN CENTRAL LILA CON BRILLO */
        .corazon-central {
            font-size: 5rem;
            color: #d1b3ff;
            text-shadow: 0 0 20px #a366ff, 0 0 40px #7a22ff, 0 0 60px #5200cc;
            animation: latido 1.5s infinite ease-in-out;
            z-index: 10;
            user-select: none;
        }

        @keyframes latido {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.15); }
        }

        /* TEXTOS EN ÓRBITA */
        .texto-flotante {
            position: absolute;
            font-weight: bold;
            text-transform: uppercase;
            letter-spacing: 2px;
            white-space: nowrap;
            color: #e6dcff;
            text-shadow: 0 0 8px rgba(163, 102, 255, 0.8);
            opacity: 0.85;
            animation: orbitar linear infinite;
            user-select: none;
        }

        /* ANIMACIÓN DE ÓRBITA CIRCULAR */
        @keyframes orbitar {
            from {
                transform: rotate(0deg) translateX(var(--distancia)) rotate(0deg);
            }
            to {
                transform: rotate(360deg) translateX(var(--distancia)) rotate(-360deg);
            }
        }

        /* CONFIGURACIÓN INDIVIDUAL DE FRASES (Distancias y velocidades) */
        .frase-1 { --distancia: 120px; animation-duration: 8s; font-size: 0.9rem; color: #e6dcff; }
        .frase-2 { --distancia: 180px; animation-duration: 12s; font-size: 1.1rem; color: #d1b3ff; }
        .frase-3 { --distancia: 240px; animation-duration: 15s; font-size: 1rem; color: #b885ff; }
        .frase-4 { --distancia: 300px; animation-duration: 20s; font-size: 1.2rem; color: #e6dcff; }

        /* ESTRELLAS DE FONDO */
        .estrella {
            position: absolute;
            background-color: #fff;
            border-radius: 50%;
            box-shadow: 0 0 5px #d1b3ff;
            opacity: 0.5;
        }
    </style>
</head>
<body>

    <div class="galaxia-container" id="galaxia">
        <!-- Corazón en el centro -->
        <div class="corazon-central">💜</div>

        <!-- Frases flotantes en órbita (Puedes cambiar los textos aquí) -->
        <div class="texto-flotante frase-1">Te Adoro</div>
        <div class="texto-flotante frase-2">Eres Magia</div>
        <div class="texto-flotante frase-3">Para el amor de mi vida</div>
        <div class="texto-flotante frase-4">Mi Universo</div>
    </div>

    <script>
        // SCRIPT AUTOMÁTICO PARA CREAR ESTRELLAS LILAS DE FONDO
        const galaxia = document.getElementById('galaxia');
        const numeroEstrellas = 60;

        for (let i = 0; i < numeroEstrellas; i++) {
            const estrella = document.createElement('div');
            estrella.classList.add('estrella');
            
            const tamano = Math.random() * 3;
            estrella.style.width = `${tamano}px`;
            estrella.style.height = `${tamano}px`;
            estrella.style.top = `${Math.random() * 100}%`;
            estrella.style.left = `${Math.random() * 100}%`;
            
            galaxia.appendChild(estrella);
        }
    </script>
</body>
</html>
