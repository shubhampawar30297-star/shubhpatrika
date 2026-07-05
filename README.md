<!DOCTYPE html>
<html lang="mr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ShubhPatrika</title>

<style>
body{
    font-family: Arial;
    background: linear-gradient(135deg,#ffe6e6,#fff);
    text-align: center;
    margin: 0;
}

.header{
    background: #ff4d6d;
    color: white;
    padding: 15px;
    font-size: 22px;
}

input{
    width: 85%;
    padding: 12px;
    margin: 6px;
    border: none;
    border-radius: 10px;
    font-size: 15px;
}

button{
    width: 85%;
    padding: 12px;
    margin: 8px;
    border: none;
    border-radius: 10px;
    background: #ff4d6d;
    color: white;
    font-size: 16px;
}

.card{
    background: white;
    margin: 20px;
    padding: 25px;
    border-radius: 20px;
    box-shadow: 0 10px 25px rgba(0,0,0,0.2);
}

#cardPhoto{
    width: 120px;
    height: 120px;
    border-radius: 50%;
    display: none;
    margin: 10px auto;
}
</style>

</head>

<body>

<div class="header">💍 ShubhPatrika Invitation Maker</div>

<!-- INPUTS -->
<input type="file" id="photo">

<input type="text" id="groom" placeholder="🤵 वराचे नाव">
<input type="text" id="bride" placeholder="👰 वधूचे नाव">

<input type="date" id="date">
<input type="text" id="venue" placeholder="📍 स्थळ">

<button onclick="downloadCard()">📥 Download Invitation</button>

<!-- CARD -->
<div class="card" id="card">

<img id="cardPhoto">

<h1>💍 लग्न पत्रिका</h1>

<h2 id="coupleName">वर ❤️ वधू</h2>

<p>🎉 आपण सर्वांना आमंत्रित आहे</p>

<p>📅 <span id="cardDate">--</span></p>

<p>📍 <span id="cardVenue">--</span></p>

</div>

<script>
const groom = document.getElementById("groom");
const bride = document.getElementById("bride");
<!DOCTYPE html>
<html lang="mr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ShubhPatrika</title>

<style>
body{
    font-family: Arial;
    background: linear-gradient(135deg,#ffe6e6,#fff);
    text-align: center;
    margin: 0;
}

.header{
    background: #ff4d6d;
    color: white;
    padding: 15px;
    font-size: 22px;
}

input{
    width: 85%;
    padding: 12px;
    margin: 6px;
    border: none;
    border-radius: 10px;
    font-size: 15px;
}

button{
    width: 85%;
    padding: 12px;
    margin: 8px;
    border: none;
    border-radius: 10px;
    background: #ff4d6d;
    color: white;
    font-size: 16px;
}

.card{
    background: white;
    margin: 20px;
    padding: 25px;
    border-radius: 20px;
    box-shadow: 0 10px 25px rgba(0,0,0,0.2);
}

#cardPhoto{
    width: 120px;
    height: 120px;
    border-radius: 50%;
    display: none;
    margin: 10px auto;
}
</style>

</head>

<body>

<div class="header">💍 ShubhPatrika Invitation Maker</div>

<!-- INPUTS -->
<input type="file" id="photo">

<input type="text" id="groom" placeholder="🤵 वराचे नाव">
<input type="text" id="bride" placeholder="👰 वधूचे नाव">

<input type="date" id="date">
<input type="text" id="venue" placeholder="📍 स्थळ">

<button onclick="downloadCard()">📥 Download Invitation</button>

<!-- CARD -->
<div class="card" id="card">

<img id="cardPhoto">

<h1>💍 लग्न पत्रिका</h1>

<h2 id="coupleName">वर ❤️ वधू</h2>

<p>🎉 आपण सर्वांना आमंत्रित आहे</p>

<p>📅 <span id="cardDate">--</span></p>

<p>📍 <span id="cardVenue">--</span></p>

</div>

<script>
const groom = document.getElementById("groom");
const bride = document.getElementById("bride");
 shubhpatrika
