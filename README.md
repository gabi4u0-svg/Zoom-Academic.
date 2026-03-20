<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="utf-8">
    <title>Zoom Academic</title>

    <!-- BOOTSTRAP -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">

    <style>

        *{
            box-sizing: border-box;
        }

        body {
            background-color: #F2809F;
            font-family: Sitka Subheading;
            margin: 40px;
        }

        h1 {
            text-align: center;
            color: #B0D197;
            font-size: 40px;
            text-shadow: 2px 2px 5px gray;
        }

        h2 {
            color: #B0D197;
            margin-top: 30px;
            border-bottom: 2px solid #ccc;
            padding-bottom: 5px;
        }

        h3 {
            color: #B0D197;
            margin-top: 20px;
        }

        p {
            line-height: 1.6;
            font-size: 16px;
            text-align: justify;
            word-spacing: 2px;
            margin-bottom: 10px; 
        }

        img {
            display: block;
            margin: 10px auto;
            border-radius: 15px;
            box-shadow: 0px 4px 10px rgba(0,0,0,0.2);
        }

        section {
            background-color: #FFFFFF;
            padding: 20px;
            border-radius: 15px;
            box-shadow: 0px 5px 15px rgba(0,0,0,0.1);
        }

        aside {
            background-color: #FFFFFF;
            padding: 15px;
            margin-top: 30px;
            border-radius: 10px;
        }

        footer {
            text-align: center;
            margin-top: 40px;
            font-size: 14px;
            color: white;
        }

        a {
            color: #B0D197;
            text-decoration: none;
            font-weight: bold;
        }

        a:hover {
            text-decoration: underline;
            color: #2c3e50;
        }

        nav {
            background-color: #B0D197;
        }

        nav ul {
            list-style: none;
            margin: 0;
            padding: 0;
        }

        nav ul li {
            float: left;
            padding: 20px;
        }

        nav ul li a {
            color: white;
        }

        nav ul li a:hover {
            color: #2c3e50;
        }

        #introduccion p, .especial {
            color: #2c3e50;
            font-size: 17px;
        }

        section ul li {
            font-style: italic;
            color: #2c3e50;
        }

    </style>
</head>

<body>

<!-- NAVBAR BOOTSTRAP -->
<nav class="navbar navbar-expand-lg navbar-dark">
<div class="container-fluid">

<ul class="navbar-nav">
<li class="nav-item"><a class="nav-link" href="#introduccion">Introducción</a></li>
<li class="nav-item"><a class="nav-link" href="#planos">Tipos de Planos</a></li>
<li class="nav-item"><a class="nav-link" href="#angulos">Tipos de Ángulos</a></li>
<li class="nav-item"><a class="nav-link" href="#tabla">Tabla</a></li>
</ul>

</div>
</nav>

<section class="container mt-4">

    <h1>Zoom Academic</h1>

    <h2>Contenido</h2>
    <ul>
        <li><a href="#introduccion">Introducción</a></li>
        <li><a href="#planos">Tipos de Planos</a></li>
        <li><a href="#angulos">Tipos de Ángulos</a></li>
        <li><a href="#tabla">Tabla Comparativa</a></li>
        <li><a href="https://www.dzoom.org.es/tipos-de-plano-fotografico/" target="_blank">Más información sobre Fotografía</a></li>
    </ul>

    <article id="introduccion">
        <p class="especial">
            La fotografía es un método utilizado y popularizado a través de los años. 
            En el pasado, al no existir cámaras, se pintaba a la persona de forma tan realista 
            que no parecía una pintura. Con el tiempo las cosas cambiaron, y para mantener 
            los recuerdos más frescos y evitar el desgaste de las pinturas, se inventó la cámara.
        </p>
    </article>

    <article id="planos">
        <h2>Básicos de fotografía</h2>

        <h3>Tipos de Planos:</h3>

        <p><strong>Plano general:</strong> Es el plano completo de la persona.</p>
        <img src="Plano general.jpg" width="150" alt="Plano general">

        <p><strong>Plano americano:</strong> Se toma desde las rodillas o la mitad de los muslos.</p>
        <img src="Plano americano.jpg" width="150" alt="Plano americano">

        <p><strong>Plano medio:</strong> Se toma desde la cintura hacia arriba.</p>
        <img src="Plano medio.jpg" width="250" alt="Plano medio">
    </article>

    <article id="angulos">
        <h3>Tipos de Ángulos:</h3>

        <p><strong>Ángulo normal:</strong> Se toma a la altura de los ojos.</p>
        <p><strong>Ángulo picado:</strong> Se toma desde arriba hacia abajo.</p>
        <p><strong>Ángulo contrapicado:</strong> Se toma desde abajo hacia arriba.</p>
    </article>

    <article id="tabla">
        <h2>Tabla Comparativa</h2>

        <!-- TABLA BOOTSTRAP -->
        <table class="table table-striped table-bordered">

            <tr>
                <th>Tipo</th>
                <th>Nombre</th>
                <th>Descripción</th>
                <th>Efecto Visual</th>
            </tr>

            <tr>
                <td>Plano</td>
                <td>Plano General</td>
                <td>Muestra el cuerpo completo.</td>
                <td>Ubica al sujeto en el entorno.</td>
            </tr>

            <tr>
                <td>Plano</td>
                <td>Primer Plano</td>
                <td>Enfoca el rostro.</td>
                <td>Resalta emociones.</td>
            </tr>

            <tr>
                <td>Ángulo</td>
                <td>Picado</td>
                <td>Desde arriba hacia abajo.</td>
                <td>Hace ver pequeño a la persona.</td>
            </tr>

            <tr>
                <td>Ángulo</td>
                <td>Contrapicado</td>
                <td>Desde abajo hacia arriba.</td>
                <td>Hace ver poderosa a la persona.</td>
            </tr>

        </table>

    </article>

</section>

<aside class="container">
    <h3>Autor</h3>
    <p>Gabriela López Palacio</p>
</aside>

<footer>
<p>Correo: gabi4u0@gmail.com | Contacto: 4247223542</p>
</footer>

<!-- SCRIPT BOOTSTRAP -->
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>

</body>
</html>
