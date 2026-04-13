<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Cruzeiro Esporte Clube</title>

<!-- Google Font -->
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">

<style>

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Poppins', sans-serif;
    display: flex;

    background: linear-gradient(rgba(0,0,0,0.7), rgba(0,0,0,0.7)),
    url("https://upload.wikimedia.org/wikipedia/commons/4/4f/Mineirao_full.jpg");

    background-size: cover;
    background-position: center;
    background-attachment: fixed;
}

/* SIDEBAR */
.sidebar {
    width: 260px;
    height: 100vh;
    background: rgba(6, 42, 99, 0.95);
    backdrop-filter: blur(10px);
    color: white;
    position: fixed;
    padding: 20px;
}

.sidebar h2 {
    text-align: center;
    margin-bottom: 20px;
}

.sidebar a {
    display: block;
    padding: 12px;
    margin: 5px 0;
    color: white;
    text-decoration: none;
    border-radius: 8px;
    transition: 0.3s;
}

.sidebar a:hover {
    background: #1e5edb;
    transform: translateX(5px);
}

/* CONTENT */
.content {
    margin-left: 260px;
    padding: 30px;
    width: 100%;
    color: white;
}

/* HEADER */
.header {
    margin-bottom: 20px;
}

.header h1 {
    font-size: 32px;
}

.header p {
    opacity: 0.8;
}

/* CARDS */
.card {
    background: rgba(255,255,255,0.08);
    padding: 20px;
    margin-bottom: 20px;
    border-radius: 15px;
    backdrop-filter: blur(8px);
    transition: 0.3s;
}

.card:hover {
    transform: scale(1.02);
}

h2 {
    margin-bottom: 10px;
    border-left: 4px solid #1e5edb;
    padding-left: 10px;
}

ul {
    margin-left: 20px;
}

</style>
</head>

<body>

<div class="sidebar">
    <h2>Cruzeiro</h2>
    <a href="#intro">Introduction</a>
    <a href="#colors">Colors</a>
    <a href="#rivalry">Rivalry</a>
    <a href="#titles">Titles</a>
    <a href="#players">Players</a>
    <a href="#conclusion">Conclusion</a>
</div>

<div class="content">

<div class="header">
    <h1>Cruzeiro Esporte Clube</h1>
    <p>History, Achievements, Players and Personal Opinion</p>
</div>

<div class="card" id="intro">
    <h2>Introduction</h2>
    <p>Cruzeiro Esporte Clube is one of the most traditional football clubs in Brazil. Founded in 1921 in Belo Horizonte.</p>
    <p>The club was originally called Palestra Italia and changed its name in 1942, inspired by the Southern Cross constellation.</p>
</div>

<div class="card" id="colors">
    <h2>Colors and Identity</h2>
    <p>Blue and white represent the stars of the Southern Cross. The fans are called “Nação Azul”.</p>
</div>

<div class="card" id="rivalry">
    <h2>Rivalry</h2>
    <p>The biggest rival is Atlético Mineiro. The match is known as Clássico Mineiro.</p>
</div>

<div class="card" id="titles">
    <h2>Titles and Achievements</h2>
    <ul>
        <li>Copa Libertadores: 1976, 1997</li>
        <li>Brazilian League: 1966, 2003, 2013, 2014</li>
        <li>Copa do Brasil: 1993, 1996, 2000, 2003, 2017, 2018</li>
    </ul>
</div>

<div class="card" id="players">
    <h2>Famous Players</h2>
    <ul>
        <li>Fábio</li>
        <li>Dedé</li>
        <li>Alex</li>
        <li>Arrascaeta</li>
        <li>Fred</li>
    </ul>
</div>

<div class="card" id="conclusion">
    <h2>Conclusion</h2>
    <p>I believe Cruzeiro is one of the greatest clubs in Brazil, with a rich history and passionate fans.</p>
</div>

</div>

</body>
</html>
