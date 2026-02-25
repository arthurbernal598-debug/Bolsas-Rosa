<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Tuco Bolsas</title>

<style>
body{
font-family: Arial, sans-serif;
background:#f4f4f4;
text-align:center;
margin:0;
}

header{
background:black;
color:white;
padding:20px;
font-size:28px;
}

.produto{
background:white;
margin:30px;
padding:20px;
border-radius:15px;
box-shadow:0 5px 15px rgba(0,0,0,0.1);
display:inline-block;
width:260px;
}

button{
padding:10px 15px;
border:none;
border-radius:8px;
cursor:pointer;
margin:5px;
font-size:14px;
}

.comprar{
background:black;
color:white;
}

.whatsapp{
background:#25D366;
color:white;
}

.carrinho{
background:white;
padding:15px;
margin-top:20px;
font-weight:bold;
}

</style>
</head>

<body>

<header>Tuco Bolsas 👜</header>

<div class="produto">
<h2>💎 Bolsa Cristal</h2>
<p>R$ 199,90</p>
<button class="comprar" onclick="adicionar(199.90)">Comprar</button>
</div>

<div class="produto">
<h2>👑 Bolsa da Diva</h2>
<p>R$ 249,90</p>
<button class="comprar" onclick="adicionar(249.90)">Comprar</button>
</div>

<div class="carrinho">
🛒 Total: R$ <span id="total">0.00</span>
</div>

<a href="https://wa.me/5511954243250?text=Olá,%20quero%20finalizar%20minha%20compra" target="_blank">
<button class="whatsapp">Finalizar no WhatsApp</button>
</a>

<script>
let total = 0;

function adicionar(valor){
total += valor;
document.getElementById("total").innerText = total.toFixed(2);
}
</script>

</body>
</html>
