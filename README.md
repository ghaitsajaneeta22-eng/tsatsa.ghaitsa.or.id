<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Market Day Rona Arunika</title>

<style>

*{
    box-sizing:border-box;
    font-family:Arial,sans-serif;
}

body{
    margin:0;
    background:#fff5f7;
    color:#5a3038;
}


header{
    background:#f7a6b8;
    color:white;
    padding:20px;
    text-align:center;
}


.container{
    padding:15px;
}


.card{
    background:white;
    border-radius:20px;
    padding:20px;
    margin-bottom:15px;
    box-shadow:0 3px 10px #ddd;
}


button{

    background:#e85d75;
    color:white;
    border:none;
    padding:12px;
    border-radius:12px;
    cursor:pointer;
    width:100%;
    margin-top:10px;

}


button:hover{
    opacity:.8;
}


input,select{

    width:100%;
    padding:12px;
    border-radius:10px;
    border:1px solid #ddd;
    margin-top:8px;

}



.menu{

display:flex;
justify-content:space-between;
align-items:center;
background:#fff0f3;
padding:10px;
border-radius:15px;
margin:10px 0;

}



.plus{

width:40px;
height:40px;
border-radius:50%;

}



.hidden{

display:none;

}


.logo{

font-size:40px;

}


.badge{

background:#f7a6b8;
color:white;
padding:5px 10px;
border-radius:20px;

}


</style>

</head>


<body>


<header>

<div class="logo">
🌸
</div>

<h1>
Market Day Rona Arunika
</h1>

<p>
Pesantren Kampung Santri
</p>

</header>



<div class="container">


<!-- LOGIN -->


<div id="loginPage" class="card">


<h2>
Login Akun
</h2>


<select id="akun">


<option value="">
Pilih akun
</option>


<option value="falim">
Falim - Kasir
</option>


<option value="tsatsa">
Tsatsa - Dapur
</option>


<option value="enya">
Enya - Pickup
</option>


<option value="admin">
Admin
</option>


</select>


<button onclick="login()">

Masuk

</button>


</div>





<!-- FALIM -->


<div id="falimPage" class="hidden">


<div class="card">

<h2>
🧾 Kasir Falim
</h2>


<input id="namaPembeli"
placeholder="Nama pembeli">


<h3>
Menu
</h3>



<div class="menu">

<span>
🍌 Es Pisang Ijo
<br>
Rp20.000
</span>


<button class="plus"
onclick="tambah('pisang')">
+
</button>

</div>



<div class="menu">

<span>
🧁 Kue Cubit
<br>
Rp10.000
</span>


<button class="plus"
onclick="tambah('cubit')">
+
</button>

</div>



<div class="menu">

<span>
🥞 Kue Pancong
<br>
Rp10.000
</span>


<button class="plus"
onclick="tambah('pancong')">
+
</button>

</div>


<h3 id="keranjang">

Pesanan kosong

</h3>



<input 
id="uang"
type="number"
placeholder="Masukkan uang pembeli">


<h3>
Kembalian:
<span id="kembalian">
0
</span>

</h3>



<button onclick="pesan()">

PESAN SEKARANG

</button>



</div>



<div class="card">

<h2>
History Pembeli
</h2>

<div id="historyPembeli">

</div>


</div>


</div>






<!-- TSATSA -->


<div id="tsatsaPage" class="hidden">


<div class="card">

<h2>
🍳 Dapur Tsatsa
</h2>


<div id="dapur">

Menunggu pesanan...

</div>


</div>


</div>







<!-- ENYA -->


<div id="enyaPage" class="hidden">


<div class="card">

<h2>
📦 Pickup Enya
</h2>


<div id="pickup">

Menunggu...

</div>


</div>


</div>






<!-- ADMIN -->


<div id="adminPage" class="hidden">


<div class="card">

<h2>
⚙️ Admin
</h2>


<p>
Modal Santri:
</p>

<h2>
16 x Rp80.000
<br>
Rp1.280.000
</h2>



<h3>
Omset:
<span id="omset">
0
</span>
</h3>



<h3>
Laba/Rugi:
<span id="laba">
0
</span>
</h3>


<button onclick="resetData()">

RESET MARKET DAY

</button>


</div>


</div>



</div>





<script>


let akunAktif="";


let pesananKeranjang={

pisang:0,
cubit:0,
pancong:0

};



function login(){


akunAktif=
document.getElementById("akun").value;



document
.querySelectorAll(".container > div")
.forEach(e=>{

e.classList.add("hidden");

});



document
.getElementById("loginPage")
.classList.add("hidden");



document
.getElementById(
akunAktif+"Page"
)
.classList.remove("hidden");


}



function tambah(menu){


pesananKeranjang[menu]++;


let teks="";


teks+=
"🍌 Pisang Ijo : "
+pesananKeranjang.pisang+
"<br>";

teks+=
"🧁 Kue Cubit : "
+pesananKeranjang.cubit+
"<br>";

teks+=
"🥞 Pancong : "
+pesananKeranjang.pancong;


document
.getElementById("keranjang")
.innerHTML=teks;


}



</script>


</body>
</html>
