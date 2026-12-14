# dinitorojo-beep.github.io
Pizzería David 
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Óptica Claridad - Salud visual y lentes</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        /* Fondo general con degradado y patrón sutil */
        body {
            background-color: #e6f0fa;
            background-image:
                radial-gradient(circle at 15% 20%, rgba(14, 165, 233, 0.16) 0%, transparent 40%),
                radial-gradient(circle at 85% 75%, rgba(15, 61, 94, 0.14) 0%, transparent 45%),
                linear-gradient(135deg, #eef6ff 0%, #dceaf9 50%, #e8f1fb 100%);
            background-attachment: fixed;
            color: #1f2937;
            line-height: 1.6;
            min-height: 100vh;
        }
        /* Encabezado con degradado elegante */
        header {
            background: linear-gradient(135deg, #09263d 0%, #0f3d5e 55%, #0369a1 100%);
            color: #ffffff;
            text-align: center;
            padding: 2.5rem 1rem 2.8rem;
            border-bottom-left-radius: 26px;
            border-bottom-right-radius: 26px;
            box-shadow: 0 8px 20px rgba(9, 38, 61, 0.22);
        }
        header h1 {
            font-size: 1.95rem;
            margin-bottom: 0.45rem;
            letter-spacing: 0.3px;
        }
        header p {
            font-size: 0.98rem;
            opacity: 0.92;
            margin-bottom: 1.3rem;
        }
        .btn-hero {
            display: inline-block;
            background: linear-gradient(135deg, #38bdf8 0%, #0284c7 100%);
            color: #ffffff;
            text-decoration: none;
            padding: 0.8rem 1.6rem;
            border-radius: 10px;
            font-weight: bold;
            font-size: 1rem;
            box-shadow: 0 4px 12px rgba(2, 132, 199, 0.4);
        }
        .container {
            max-width: 600px;
            margin: 0 auto;
            padding: 1.6rem 1rem;
        }
        h2 {
            text-align: center;
            color: #0f3d5e;
            margin-bottom: 1.3rem;
            font-size: 1.45rem;
        }
        /* Tarjetas con efecto cristal suave sobre el fondo */
        .card {
            background: rgba(255, 255, 255, 0.92);
            backdrop-filter: blur(6px);
            border-radius: 14px;
            padding: 1.25rem;
            margin-bottom: 1.1rem;
            box-shadow: 0 6px 16px rgba(15, 61, 94, 0.09);
            border: 1px solid rgba(255, 255, 255, 0.8);
            border-left: 5px solid #0ea5e9;
        }
        .card-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 0.5rem;
            margin-bottom: 0.5rem;
        }
        .card-title {
            font-size: 1.15rem;
            font-weight: bold;
            color: #111827;
        }
        .card-tag {
            background-color: #e0f2fe;
            color: #0369a1;
            padding: 0.22rem 0.68rem;
            border-radius: 20px;
            font-size: 0.85rem;
            font-weight: bold;
            white-space: nowrap;
        }
        .card-desc {
            font-size: 0.92rem;
            color: #4b5563;
            margin-bottom: 1rem;
        }
        .btn-cita {
            display: block;
            width: 100%;
            text-align: center;
            background: linear-gradient(135deg, #22c55e 0%, #16a34a 100%);
            color: #ffffff;
            text-decoration: none;
            padding: 0.75rem;
            border-radius: 9px;
            font-weight: bold;
            font-size: 1rem;
            box-shadow: 0 3px 10px rgba(22, 163, 74, 0.25);
        }
        .info-box {
            background: linear-gradient(135deg, #09263d 0%, #0f3d5e 100%);
            color: #ffffff;
            text-align: center;
            padding: 1.5rem;
            border-radius: 14px;
            margin-top: 1.8rem;
            box-shadow: 0 6px 16px rgba(9, 38, 61, 0.18);
        }
        .info-box h3 {
            margin-bottom: 0.6rem;
            font-size: 1.15rem;
        }
        .info-box p {
            margin-bottom: 0.45rem;
            font-size: 0.95rem;
        }
        footer {
            text-align: center;
            padding: 1.2rem 1rem;
            font-size: 0.82rem;
            color: #4b5563;
        }
    </style>
</head>
<body>

    <header>
        <h1>👓 Óptica Claridad</h1>
        <p>Exámenes visuales, monturas modernas y cristales a tu medida</p>
        <a href="https://wa.me/584120000000?text=Hola%20%C3%93ptica%20Claridad,%20quiero%20agendar%20mi%20cita" class="btn-hero">Agenda tu cita</a>
    </header>

    <div class="container">
        <h2>Servicios y Lentes</h2>

        <div class="card">
            <div class="card-header">
                <span class="card-title">Examen Visual Completo</span>
                <span class="card-tag">Evaluación</span>
            </div>
            <p class="card-desc">Revisión de agudeza visual y medida de fórmula para ver de cerca, lejos o ambos.</p>
            <a href="https://wa.me/584120000000?text=Hola,%20quiero%20agendar%20mi%20cita%20para%20Examen%20Visual%20Completo" class="btn-cita">Agenda tu cita</a>
        </div>

        <div class="card">
            <div class="card-header">
                <span class="card-title">Lentes Antirreflejo / Filtro Azul</span>
                <span class="card-tag">Pantallas</span>
            </div>
            <p class="card-desc">Ideales para reducir el cansancio ocular por el celular, computadora o iluminación intensa.</p>
            <a href="https://wa.me/584120000000?text=Hola,%20quiero%20agendar%20mi%20cita%20para%20Lentes%20Antirreflejo%20o%20Filtro%20Azul" class="btn-cita">Agenda tu cita</a>
        </div>

        <div class="card">
            <div class="card-header">
                <span class="card-title">Monturas y Lentes de Sol con UV</span>
                <span class="card-tag">Estilo y UV</span>
            </div>
            <p class="card-desc">Variedad de monturas ligeras y lentes solares con protección ultravioleta para uso diario.</p>
            <a href="https://wa.me/584120000000?text=Hola,%20quiero%20agendar%20mi%20cita%20para%20ver%20Monturas%20y%20Lentes%20de%20Sol" class="btn-cita">Agenda tu cita</a>
        </div>

        <div class="info-box">
            <h3>🕒 Horario y Atención</h3>
            <p>Lunes a Sábado: 9:00 AM - 6:00 PM</p>
            <p>Atención previa cita o por orden de llegada</p>
        </div>
    </div>

    <footer>
        <p>© 2026 Óptica Claridad - Todos los derechos reservados</p>
    </footer>

</body>
</html>
