# buatan-agil
anjay
!DOCTYPE html>
<html>
<head>
<title>Website Gombal</title>

<style>
body{
    background: pink;
    text-align: center;
    font-family: Arial;
    color: white;
}

.card{
    background: red;
    padding: 20px;
    margin: 50px;
    border-radius: 15px;
}
button{
    padding:10px 20px;
    border:none;
    border-radius:10px;
    font-size:16px;
}
</style>

</head>

<body>

<div class="card">
<h1>💖 buatan agil yang paling lucu sedunia 💖</h1>

<p id="gombal">
Klik tombol di bawah 😎
</p>

<button onclick="gombalin()">Kasih Gombalan</button>

</div>

<script>
function gombalin(){
let kata = [
"Kamu itu kayak WiFi 📶, bikin hidup jadi terhubung.",
"Kamu bukan matematika, tapi selalu ada di pikiran.",
"Kalau kamu jadi website, pasti aku refresh terus.",
"Kamu itu kayak coding, makin dipelajari makin suka.",
"Google aja kalah, karena jawaban aku cuma kamu."
];

let random = Math.floor(Math.random()*kata.length);
document.getElementById("gombal").innerText = kata[random];
}
</script>

</body>
</html>
