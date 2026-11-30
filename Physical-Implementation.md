<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pivot Arm Rangoli Bot - Project Documentation</title>
    <style>
        :root {
            --primary-color: #1e3a8a;
            --secondary-color: #3b82f6;
            --bg-color: #f8fafc;
            --card-bg: #ffffff;
            --text-color: #1e293b;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-color);
            margin: 0;
            padding: 0;
            line-height: 1.6;
        }

        header {
            background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
            color: white;
            text-align: center;
            padding: 2.5rem 1rem;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
        }

        header h1 {
            margin: 0;
            font-size: 2.2rem;
            letter-spacing: 0.5px;
        }

        header p {
            margin: 0.5rem 0 0;
            font-size: 1.1rem;
            opacity: 0.9;
        }

        .container {
            max-width: 1100px;
            margin: 2rem auto;
            padding: 0 1.5rem;
            display: flex;
            flex-direction: column;
            gap: 2.5rem;
        }

        .card {
            background: var(--card-bg);
            border-radius: 12px;
            padding: 2rem;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.05);
            border: 1px solid #e2e8f0;
        }

        .card h2 {
            margin-top: 0;
            color: var(--primary-color);
            border-bottom: 2px solid #e2e8f0;
            padding-bottom: 0.75rem;
            font-size: 1.5rem;
        }

        .card p {
            color: #475569;
            margin-bottom: 1.5rem;
        }

        .image-wrapper {
            text-align: center;
            background-color: #f1f5f9;
            padding: 1rem;
            border-radius: 8px;
            border: 1px solid #cbd5e1;
        }

        .image-wrapper img {
            max-width: 100%;
            height: auto;
            border-radius: 6px;
            display: block;
            margin: 0 auto;
        }

        footer {
            text-align: center;
            padding: 1.5rem;
            background-color: #1e293b;
            color: #94a3b8;
            margin-top: 3rem;
            font-size: 0.9rem;
        }
    </style>
</head>
<body>

    <header>
        <h1>Pivot Arm Rangoli Bot</h1>
        <p>System Architecture: 3D CAD Model, Circuit Diagram & Operational Flowchart</p>
    </header>

    <div class="container">

        <!-- Section 1: 3D Diagram -->
        <section class="card" id="3d-diagram">
            <h2>1. 3D Diagram (Mechanical CAD Assembly)</h2>
            <p>Onshape 3D assembly showcasing the wheeled chassis, pivot arm linkage mechanism, and cylindrical powder hopper.</p>
            <div class="image-wrapper">
                <!-- Replace '3d-diagram.png' with your actual 3D model image filename -->
                <img src="3d-diagram.png" alt="Pivot Arm Rangoli Bot 3D CAD Assembly">
            </div>
        </section>

        <!-- Section 2: Circuit Diagram -->
        <section class="card" id="circuit-diagram">
            <h2>2. Circuit Diagram (Electronics & Wiring)</h2>
            <p>Hardware wiring layout integrating the ESP32 microcontroller, stepper motor, dual DC drive motors, 2-channel relays, status LEDs, and 12V DC power supply.</p>
            <div class="image-wrapper">
                <!-- Replace 'circuit-diagram.png' with your actual circuit image filename -->
                <img src="circuit-diagram.png" alt="Rangoli Bot Circuit Diagram">
            </div>
        </section>

        <!-- Section 3: Flowchart -->
        <section class="card" id="flowchart">
            <h2>3. System Flowchart (Execution Logic)</h2>
            <p>Step-by-step operational workflow covering power initialization, battery/powder checks, design selection, movement synchronization, and dispensing control.</p>
            <div class="image-wrapper">
                <!-- Replace 'flowchart.png' with your actual flowchart image filename -->
                <img src="flowchart.png" alt="Rangoli Bot Operational Flowchart">
            </div>
        </section>

    </div>

    <footer>
        <p>Pivot Arm Rangoli Bot Project Documentation</p>
    </footer>

</body>
</html>
