<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>IA y Educación Física</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        /* ======== ESTILOS GENERALES ======== */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        /* Fondo animado con 12 colores */
        body {
            background: linear-gradient(135deg, 
                #0f2027, #2c5364, #f5c542, #ff6f61, #6a11cb, #2575fc, 
                #ff0099, #00ff7f, #ff4500, #8a2be2, #1e90ff, #ffd700
            );
            background-size: 1600% 1600%;
            animation: gradientBG 25s ease infinite;
            color: #333;
            line-height: 1.6;
        }

        @keyframes gradientBG {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }

        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }

        /* ======== ENCABEZADO ======== */
        header {
            background: rgba(255, 255, 255, 0.92);
            padding: 40px 0;
            text-align: center;
            border-bottom: 6px solid #3498db;
            box-shadow: 0 4px 25px rgba(0, 0, 0, 0.25);
            border-radius: 15px;
            margin-top: 25px;
            backdrop-filter: blur(8px);
        }

        header h1 {
            font-size: 2.8rem;
            margin-bottom: 10px;
            background: linear-gradient(90deg, #3498db, #6a11cb, #ff6f61);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            text-shadow: 0 0 10px rgba(0,0,0,0.1);
        }

        header p {
            font-size: 1.25rem;
            max-width: 800px;
            margin: 0 auto;
            color: #2c3e50;
            font-style: italic;
        }

        /* ======== SECCIONES ======== */
        section {
            padding: 45px 30px;
            margin: 40px 0;
            border-radius: 20px;
            background: rgba(255, 255, 255, 0.94);
            box-shadow: 0 8px 25px rgba(0,0,0,0.15);
            backdrop-filter: blur(10px);
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }

        section:hover {
            transform: translateY(-6px);
            box-shadow: 0 12px 30px rgba(0,0,0,0.25);
        }

        .section-title {
            text-align: center;
            margin-bottom: 30px;
            color: #2c3e50;
            position: relative;
            padding-bottom: 12px;
            font-size: 2rem;
        }

        .section-title:after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 120px;
            height: 4px;
            background: linear-gradient(to right, #3498db, #6a11cb);
            border-radius: 2px;
        }

        .content {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 30px;
        }

        .text-content {
            flex: 1;
            min-width: 300px;
            padding: 0 15px;
        }

        .text-content p {
            margin-bottom: 15px;
            text-align: justify;
        }

        .text-content ul {
            margin-left: 25px;
            list-style-type: square;
        }

        .text-content ul li {
            margin-bottom: 8px;
        }

        .image-content {
            flex: 1;
            min-width: 300px;
            text-align: center;
        }

        .image-content img {
            max-width: 100%;
            border-radius: 15px;
            box-shadow: 0 8px 20px rgba(0,0,0,0.2);
            transition: all 0.4s ease;
        }

        .image-content img:hover {
            transform: scale(1.05) rotate(2deg);
            box-shadow: 0 12px 25px rgba(0,0,0,0.3);
        }

        .image-placeholder {
            width: 100%;
            height: 300px;
            border-radius: 15px;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            color: white;
            font-weight: bold;
            box-shadow: 0 8px 20px rgba(0,0,0,0.2);
            transition: transform 0.4s ease;
        }

        .image-placeholder:hover {
            transform: scale(1.05);
        }

        .image-placeholder i {
            font-size: 64px;
            margin-bottom: 15px;
        }

        /* ======== SECCIONES ESPECÍFICAS ======== */
        #ia .image-placeholder {
            background: linear-gradient(135deg, #6a11cb, #2575fc);
        }

        #educacion-fisica .image-placeholder {
            background: linear-gradient(135deg, #ff758c, #ff7eb3);
        }

        #combinacion {
            background: linear-gradient(135deg, rgba(227, 242, 253, 0.95), rgba(187, 222, 251, 0.95));
        }

        #combinacion .text-content {
            padding-left: 40px;
        }

        /* ======== DETALLES EXTRA ======== */
        .highlight {
            background: linear-gradient(120deg, #a8edea 0%, #fed6e3 100%);
            padding: 3px 8px;
            border-radius: 5px;
            font-weight: 600;
        }

        .quote {
            font-style: italic;
            border-left: 4px solid #3498db;
            padding-left: 20px;
            margin: 20px 0;
            color: #2c3e50;
        }

        /* ======== FOOTER ======== */
        footer {
            background: rgba(44, 62, 80, 0.9);
            color: white;
            text-align: center;
            padding: 30px 0;
            margin-top: 60px;
            border-radius: 15px;
            box-shadow: 0 -4px 25px rgba(0,0,0,0.3);
        }

        footer p {
            margin-bottom: 15px;
        }

        .social-icons a {
            color: white;
            font-size: 26px;
            margin: 0 12px;
            transition: color 0.3s ease;
        }

        .social-icons a:hover {
            color: #f5c542;
        }

        /* ======== RESPONSIVE ======== */
        @media (max-width: 768px) {
            .content {
                flex-direction: column;
            }

            header h1 {
                font-size: 2.2rem;
            }

            .text-content {
                padding: 10px;
            }

            #combinacion .text-content {
                padding-left: 15px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1><i class="fas fa-brain"></i> Inteligencia Artificial y Educación Física <i class="fas fa-running"></i></h1>
            <p>Explorando la convergencia entre tecnología y bienestar físico</p>
        </header>

        <main>
            <section id="ia">
                <h2 class="section-title">Inteligencia Artificial</h2>
                <div class="content">
                    <div class="text-content">
                        <p>La <span class="highlight">Inteligencia Artificial (IA)</span> se refiere a la simulación de procesos de inteligencia humana por parte de máquinas, especialmente sistemas informáticos. Estos procesos incluyen el aprendizaje, el razonamiento y la autocorrección.</p>
                        <p class="quote">"La IA tiene el potencial de transformar cada sector, incluida la educación física y el deporte."</p>
                        <p>La IA ha revolucionado numerosos campos, desde la medicina hasta la educación, permitiendo analizar grandes volúmenes de datos, reconocer patrones y tomar decisiones con una precisión que muchas veces supera a la humana.</p>
                        <p>En la actualidad, la IA se manifiesta en asistentes virtuales, sistemas de recomendación, vehículos autónomos y herramientas de diagnóstico médico, entre muchas otras aplicaciones que están transformando nuestra sociedad.</p>
                    </div>
                    <div class="image-content">
                        <div class="image-placeholder">
                            <i class="fas fa-robot"></i>
                            <p>Representación de Inteligencia Artificial</p>
                        </div>
                    </div>
                </div>
            </section>

            <section id="educacion-fisica">
                <h2 class="section-title">Educación Física</h2>
                <div class="content">
                    <div class="image-content">
                        <div class="image-placeholder">
                            <i class="fas fa-dumbbell"></i>
                            <p>Actividad Física y Deporte</p>
                        </div>
                    </div>
                    <div class="text-content">
                        <p>La <span class="highlight">Educación Física</span> es una disciplina pedagógica que se centra en el movimiento corporal para desarrollar de manera integral y armónica las capacidades físicas, afectivas y cognitivas de las personas.</p>
                        <p class="quote">"Mens sana in corpore sano" - Una mente sana en un cuerpo sano.</p>
                        <p>Esta disciplina promueve la adquisición de hábitos saludables, el desarrollo de habilidades motrices, la socialización, el trabajo en equipo y el conocimiento del propio cuerpo. Contribuye no solo al bienestar físico, sino también al mental y social.</p>
                        <p>En un mundo cada vez más sedentario, la educación física se ha vuelto esencial para combatir enfermedades relacionadas con el estilo de vida y promover una mejor calidad de vida en todas las edades.</p>
                    </div>
                </div>
            </section>

            <section id="combinacion">
                <h2 class="section-title">La IA aplicada a la Educación Física</h2>
                <div class="content">
                    <div class="text-content">
                        <p>La combinación de <span class="highlight">Inteligencia Artificial y Educación Física</span> está revolucionando la forma en que abordamos el fitness y el bienestar físico. La IA puede personalizar rutinas de ejercicio, analizar la técnica de movimiento y prevenir lesiones.</p>
                        <p>Algunas aplicaciones incluyen:</p>
                        <ul>
                            <li>Sistemas de seguimiento de actividad física con análisis inteligente</li>
                            <li>Entrenadores virtuales que adaptan los ejercicios en tiempo real</li>
                            <li>Análisis de biomecánica para optimizar el rendimiento deportivo</li>
                            <li>Plataformas que personalizan planes de entrenamiento según metas y capacidades</li>
                        </ul>
                        <p>Esta fusión tecnológica está haciendo que la educación física sea más accesible, efectiva y segura para personas de todos los niveles y condiciones.</p>
                    </div>
                    <div class="image-content">
                        <div class="image-placeholder" style="background: linear-gradient(135deg, #6a11cb, #2575fc);">
                            <i class="fas fa-heartbeat"></i>
                            <p>IA aplicada al Deporte</p>
                        </div>
                    </div>
                </div>
            </section>
        </main>

        <footer>
            <p>© 2025 Página sobre IA y Educación Física - Diseñada para fomentar el conocimiento</p>
            <div class="social-icons">
                <a href="#"><i class="fab fa-facebook"></i></a>
                <a href="#"><i class="fab fa-twitter"></i></a>
                <a href="#"><i class="fab fa-instagram"></i></a>
                <a href="#"><i class="fab fa-linkedin"></i></a>
            </div>
        </footer>
    </div>
</body>
</html>
