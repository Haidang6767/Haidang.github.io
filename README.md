
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Componentes de una Computadora | Guía y Videos</title>
    <style>
        :root {
            --bg: #0f172a;
            --card-bg: #1e293b;
            --text: #f8fafc;
            --text-muted: #94a3b8;
            --accent: #38bdf8;
            --accent-hover: #0284c7;
            --youtube: #ef4444;
        }
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
        }
        body {
            background-color: var(--bg);
            color: var(--text);
            line-height: 1.6;
        }
        header {
            background: linear-gradient(135deg, #1e293b 0%, #0f172a 100%);
            border-bottom: 1px solid #334155;
            padding: 3rem 1.5rem;
            text-align: center;
        }
        header h1 {
            font-size: 2.4rem;
            color: var(--accent);
            margin-bottom: 0.5rem;
        }
        header p {
            color: var(--text-muted);
            max-width: 650px;
            margin: 0 auto;
        }
        nav {
            display: flex;
            justify-content: center;
            gap: 1.5rem;
            background: #1e293b;
            padding: 0.8rem;
            position: sticky;
            top: 0;
            z-index: 100;
            border-bottom: 1px solid #334155;
        }
        nav a {
            color: var(--text);
            text-decoration: none;
            font-weight: 600;
            font-size: 0.95rem;
        }
        nav a:hover {
            color: var(--accent);
        }
        main {
            max-width: 1100px;
            margin: 2rem auto;
            padding: 0 1.5rem;
        }
        h2 {
            font-size: 1.7rem;
            margin: 2.5rem 0 1.2rem;
            border-left: 4px solid var(--accent);
            padding-left: 0.8rem;
        }
        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 1.5rem;
        }
        .card {
            background: var(--card-bg);
            border: 1px solid #334155;
            border-radius: 12px;
            padding: 1.5rem;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            transition: transform 0.2s ease, border-color 0.2s ease;
        }
        .card:hover {
            transform: translateY(-4px);
            border-color: var(--accent);
        }
        .card h3 {
            color: var(--accent);
            margin-bottom: 0.6rem;
            font-size: 1.25rem;
        }
        .card p {
            color: var(--text-muted);
            font-size: 0.95rem;
            margin-bottom: 1.2rem;
        }
        .tag {
            display: inline-block;
            background: rgba(56, 189, 248, 0.15);
            color: var(--accent);
            font-size: 0.78rem;
            padding: 0.2rem 0.6rem;
            border-radius: 6px;
            margin-bottom: 0.8rem;
            font-weight: 600;
        }
        .btn-video {
            display: inline-block;
            text-align: center;
            background: var(--youtube);
            color: #fff;
            text-decoration: none;
            padding: 0.65rem 1rem;
            border-radius: 8px;
            font-weight: 600;
            font-size: 0.9rem;
            transition: opacity 0.2s;
        }
        .btn-video:hover {
            opacity: 0.88;
        }
        .video-section .card {
            border-left: 4px solid var(--youtube);
        }
        footer {
            text-align: center;
            padding: 2rem;
            margin-top: 4rem;
            border-top: 1px solid #334155;
            color: var(--text-muted);
            font-size: 0.9rem;
        }
    </style>
</head>
<body>

<header>
    <h1>Hardware de Computadoras</h1>
    <p>Descubre qué función cumple cada pieza interna de un ordenador y aprende cómo funcionan en conjunto con videos explicativos.</p>
</header>

<nav>
    <a href="#componentes">Componentes Clave</a>
    <a href="#videos">Videos Recomendados</a>
</nav>

<main>
    <section id="componentes">
        <h2>Componentes Principales de un PC</h2>
        <div class="grid">
            <article class="card">
                <div>
                    <span class="tag">Cerebro del equipo</span>
                    <h3>Procesador (CPU)</h3>
                    <p>Ejecuta las instrucciones de los programas y realiza millones de cálculos por segundo. Los principales fabricantes son Intel y AMD.</p>
                </div>
                <a class="btn-video" href="https://www.youtube.com/watch?v=vneuc5MgCOE" target="_blank" rel="noopener">▶ Ver explicación del CPU</a>
            </article>

            <article class="card">
                <div>
                    <span class="tag">Sistema nervioso</span>
                    <h3>Placa Base (Motherboard)</h3>
                    <p>Circuito principal donde se conectan todos los demás componentes. Define la compatibilidad de procesador, RAM y puertos de expansión.</p>
                </div>
                <a class="btn-video" href="https://www.youtube.com/watch?v=f_aTdPkrFGo" target="_blank" rel="noopener">▶ Ver arquitectura y placa base</a>
            </article>

            <article class="card">
                <div>
                    <span class="tag">Memoria temporal</span>
                    <h3>Memoria RAM</h3>
                    <p>Almacena de forma ultrarrápida los datos de las aplicaciones que están abiertas en ese momento. Su contenido se borra al apagar el equipo.</p>
                </div>
                <a class="btn-video" href="https://www.youtube.com/watch?v=zvi8pkk5ROI" target="_blank" rel="noopener">▶ Ver función de la RAM</a>
            </article>

            <article class="card">
                <div>
                    <span class="tag">Gráficos e imagen</span>
                    <h3>Tarjeta Gráfica (GPU)</h3>
                    <p>Procesa los datos visuales para mostrarlos en el monitor. Es indispensable para videojuegos, edición de video, diseño 3D e inteligencia artificial.</p>
                </div>
                <a class="btn-video" href="https://www.youtube.com/watch?v=uwIaFBcicSQ" target="_blank" rel="noopener">▶ Ver hardware y GPU</a>
            </article>

            <article class="card">
                <div>
                    <span class="tag">Memoria permanente</span>
                    <h3>Almacenamiento (SSD / HDD)</h3>
                    <p>Guarda el sistema operativo, programas y archivos de forma permanente. Los discos SSD NVMe actuales son mucho más rápidos que los HDD mecánicos.</p>
                </div>
                <a class="btn-video" href="https://www.youtube.com/watch?v=GAGT9Mcqs3Q" target="_blank" rel="noopener">▶ Ver componentes internos</a>
            </article>

            <article class="card">
                <div>
                    <span class="tag">Energía y estructura</span>
                    <h3>Fuente de Poder (PSU) y Gabinete</h3>
                    <p>La fuente convierte la corriente alterna del enchufe en corriente continua estable, mientras el gabinete protege las piezas y facilita la ventilación.</p>
                </div>
                <a class="btn-video" href="https://www.youtube.com/watch?v=WiuUF3sBHj8" target="_blank" rel="noopener">▶ Ver armado y fuente</a>
            </article>
        </div>
    </section>

    <section id="videos" class="video-section">
        <h2>Tutoriales Completos en Video</h2>
        <div class="grid">
            <article class="card">
                <div>
                    <span class="tag">Conceptos básicos</span>
                    <h3>¿Para qué sirve cada pieza del PC?</h3>
                    <p>Repaso visual claro sobre hardware interno, periféricos y cómo se comunican entre sí.</p>
                </div>
                <a class="btn-video" href="https://www.youtube.com/watch?v=zvi8pkk5ROI" target="_blank" rel="noopener">Ver en YouTube</a>
            </article>

            <article class="card">
                <div>
                    <span class="tag">Guía práctica</span>
                    <h3>Cómo montar un PC paso a paso</h3>
                    <p>Tutorial completo desde cero para ensamblar procesador, RAM, SSD, refrigeración y gráfica sin errores.</p>
                </div>
                <a class="btn-video" href="https://www.youtube.com/watch?v=26rLHJ24E_M" target="_blank" rel="noopener">Ver en YouTube</a>
            </article>

            <article class="card">
                <div>
                    <span class="tag">Portátiles</span>
                    <h3>¿Cómo funciona un portátil por dentro?</h3>
                    <p>Explicación de cómo se miniaturizan y refrigeran los mismos componentes dentro de un laptop moderno.</p>
                </div>
                <a class="btn-video" href="https://www.youtube.com/watch?v=bBtM98Jfu7Q" target="_blank" rel="noopener">Ver en YouTube</a>
            </article>
        </div>
    </section>
</main>

<footer>
    <p>Página educativa sobre Hardware de Computadoras &bull; Creada con HTML5 y CSS3</p>
</footer>

</body>
</html>
