<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Knowledge & Farming Hub</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <h1>Knowledge & Farming Hub</h1>
    <p>Study Notes • Farming Tips • Online Earning</p>
</header>

<nav>
    <a href="#">Home</a>
    <a href="#">Study Notes</a>
    <a href="#">Farming</a>
    <a href="#">Contact</a>
</nav>

<section class="hero">
    <h2>स्वागत है</h2>
    <p>यह वेबसाइट पढ़ाई, खेती और ऑनलाइन कमाई से जुड़ी जानकारी प्रदान करती है।</p>
</section>

<div class="container">

    <div class="card">
        <h2>📚 Study Notes</h2>
        <p>MSc Zoology और अन्य विषयों के नोट्स।</p>
    </div>

    <div class="card">
        <h2>🌾 Farming Tips</h2>
        <p>धान की खेती, मिट्टी का pH और कृषि संबंधी जानकारी।</p>
    </div>

    <div class="card">
        <h2>💰 Online Earning</h2>
        <p>वेबसाइट और इंटरनेट से पैसे कमाने के तरीके।</p>
    </div>

</div>

<footer>
    © 2026 Knowledge & Farming Hub
</footer>

</body>
</html>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    font-family:Arial, sans-serif;
    background:#f5f5f5;
}

header{
    background:#2e8b57;
    color:white;
    text-align:center;
    padding:30px;
}

nav{
    background:#1d6b42;
    text-align:center;
    padding:15px;
}

nav a{
    color:white;
    text-decoration:none;
    margin:15px;
    font-size:18px;
}

.hero{
    text-align:center;
    padding:50px;
}

.container{
    width:90%;
    margin:auto;
    display:flex;
    flex-wrap:wrap;
    justify-content:center;
}

.card{
    background:white;
    width:300px;
    margin:20px;
    padding:25px;
    border-radius:15px;
    box-shadow:0 0 10px rgba(0,0,0,0.2);
    text-align:center;
}

.card h2{
    color:#2e8b57;
}

footer{
    background:#333;
    color:white;
    text-align:center;
    padding:20px;
    margin-top:30px;
}
console.log("Website Loaded Successfully");
