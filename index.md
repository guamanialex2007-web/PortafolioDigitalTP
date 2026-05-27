<!DOCTYPE html>
<html lang="es">

<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Portafolio Digital - Unidad 1</title>

<style>
body {
    margin: 0;
    font-family: "Segoe UI", Arial, sans-serif;
    background: #eef2f7;
    scroll-behavior: smooth;
    color: #1f2a37;
}

/* 🔵 NAVBAR */
.navbar {
    position: fixed;
    top: 0;
    width: 100%;
    background: #0f172a;
    padding: 12px 0;
    text-align: center;
    z-index: 1000;
    box-shadow: 0 4px 10px rgba(0,0,0,0.2);
}

.navbar a {
    color: white;
    text-decoration: none;
    margin: 5px;
    padding: 10px 16px;
    border-radius: 8px;
    background: #2563eb;
    transition: 0.3s;
    font-size: 14px;
}

.navbar a:hover {
    background: #22c55e;
    transform: translateY(-2px);
}

/* 📦 CONTENEDOR */
.container {
    max-width: 1000px;
    margin: auto;
    padding: 110px 20px 40px 20px;
}

/* 🧱 TARJETAS */
.card {
    background: white;
    border-radius: 14px;
    padding: 22px;
    margin: 20px 0;
    box-shadow: 0 8px 20px rgba(0,0,0,0.08);
}

/* 🏠 HERO */
.hero {
    text-align: center;
    padding: 40px 20px;
}

.hero h1 {
    font-size: 32px;
    margin-bottom: 10px;
}

.hero p {
    color: #475569;
}

/* 💻 CÓDIGO */
.code-box {
    background: #0b1220;
    color: #00ff9c;
    padding: 18px;
    border-radius: 12px;
    font-family: Consolas, monospace;
    overflow-x: auto;
    margin-top: 10px;
}

/* 📊 DIAGRAMA SIMULADO */
.diagram {
    background: linear-gradient(135deg, #1e293b, #334155);
    color: white;
    padding: 25px;
    border-radius: 12px;
    text-align: center;
    font-family: monospace;
    margin-top: 10px;
}

/* 📌 TABLA */
table {
    width: 100%;
    border-collapse: collapse;
}

td {
    padding: 10px;
    border-bottom: 1px solid #e5e7eb;
}

h2 {
    color: #0f172a;
}
</style>
</head>

<body>

<!-- 🔵 NAVBAR -->
<div class="navbar">
    <a href="#inicio">Inicio</a>
    <a href="#datos">Datos</a>
    <a href="#presentacion">Presentación</a>
    <a href="#algoritmo">Algoritmo</a>
    <a href="#pseudocodigo">Pseudocódigo</a>
</div>

<div class="container">

<!-- 🏠 INICIO -->
<section id="inicio" class="card hero">
    <h1>🎓 Portafolio Digital de Aprendizaje</h1>
    <p>Teoría de la Programación – Unidad 1</p>
    <p>Universidad Nacional de Loja</p>
</section>

<!-- 📌 DATOS -->
<section id="datos" class="card">
    <h2>📌 Datos Informativos</h2>

    <table>
        <tr><td><b>Universidad</b></td><td>Universidad Nacional de Loja</td></tr>
        <tr><td><b>Carrera</b></td><td>Computación</td></tr>
        <tr><td><b>Asignatura</b></td><td>Teoría de la Programación</td></tr>
        <tr><td><b>Estudiante</b></td><td>Alex Guaman</td></tr>
        <tr><td><b>Docente</b></td><td>Lopez Faican Lissette Geoconda</td></tr>
        <tr><td><b>Período</b></td><td>2026 - I</td></tr>
    </table>
</section>

<!-- 📖 PRESENTACIÓN -->
<section id="presentacion" class="card">
    <h2>📖 Presentación</h2>
    <p>
        Este portafolio digital tiene como objetivo recopilar los aprendizajes de la Unidad 1,
        enfocándose en el desarrollo de la lógica de programación mediante algoritmos,
        pseudocódigo y resolución de problemas.
    </p>
</section>

<!-- 💡 ALGORITMO -->
<section id="algoritmo" class="card">
    <h2>💡 Algoritmo</h2>

    <div class="diagram">
        INICIO → ENTRADA DE DATOS → PROCESO → SALIDA → FIN
    </div>

    <p>
        Un algoritmo es un conjunto de pasos ordenados y finitos que permiten resolver un problema.
    </p>
</section>

<!-- 💻 PSEUDOCÓDIGO -->
<section id="pseudocodigo" class="card">
    <h2>💻 Pseudocódigo</h2>

    <div class="code-box">
Inicio<br>
&nbsp;&nbsp;Leer base<br>
&nbsp;&nbsp;Leer altura<br>
&nbsp;&nbsp;area ← base * altura<br>
&nbsp;&nbsp;Escribir area<br>
Fin
    </div>

    <p>
        El pseudocódigo permite representar la lógica de un programa sin usar un lenguaje específico.
    </p>
</section>

</div>

</body>
</html>
