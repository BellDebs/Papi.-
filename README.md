# Papi.-
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0">
<title>Drakon System Awakening</title>

<style>

body{
margin:0;
background:radial-gradient(circle,#050505,#000000);
font-family:monospace;
color:#00ffd5;
height:100vh;
display:flex;
justify-content:center;
align-items:center;
overflow:hidden;
}

/* SYSTEM PANEL */

.panel{
width:90%;
max-width:700px;
padding:35px;
background:rgba(0,0,0,0.85);
border:1px solid #00ffd5;
box-shadow:
0 0 15px #00ffd5,
0 0 40px rgba(0,255,213,.3);
border-radius:14px;
text-align:center;
animation:fade 1s ease;
}

.hidden{display:none;}

@keyframes fade{
from{opacity:0;transform:translateY(20px);}
to{opacity:1;}
}

h1{
letter-spacing:4px;
}

input{
padding:12px;
width:80%;
font-size:18px;
border-radius:6px;
border:none;
text-align:center;
}

button{
margin-top:20px;
padding:12px 24px;
background:#00ffd5;
border:none;
font-weight:bold;
cursor:pointer;
border-radius:6px;
color:black;
transition:.3s;
}

button:hover{
box-shadow:0 0 15px #00ffd5;
}

#message{
white-space:pre-line;
line-height:2;
font-size:17px;
}

.stat{
color:#ffd700;
font-size:19px;
margin:10px;
animation:fade 1s;
}

.scan{
animation:scan 2s infinite;
}

@keyframes scan{
0%{opacity:.4;}
50%{opacity:1;}
100%{opacity:.4;}
}

</style>
</head>

<body>

<audio id="music" loop>
<source src="https://cdn.pixabay.com/download/audio/2022/03/15/audio_c8c8a73467.mp3">
</audio>

<!-- BOOT -->
<div id="boot" class="panel">
<h1 id="bootText"></h1>
</div>

<!-- LOGIN -->
<div id="login" class="panel hidden">
<h2 class="scan">HOST DETECTED</h2>
<p id="names"></p>

<p>ENTER SYSTEM PASSWORD</p>
<input id="pass">
<br>
<button onclick="unlock()">UNLOCK SYSTEM</button>
<p id="error"></p>
</div>

<!-- GREETING -->
<div id="greet" class="panel hidden">
<div id="message"></div>
<button onclick="reward()">ACCEPT REWARD</button>
</div>

<!-- REWARD -->
<div id="rewardPanel" class="panel hidden">
<h2>===== SYSTEM STATUS =====</h2>

<p>Name : Drakon</p>
<p>Race : Human</p>

<div id="stats"></div>

<h3 style="margin-top:25px;">
SYSTEM BLESSING SUCCESSFULLY INSTALLED ✔
</h3>

<p>I hope you like it.</p>

</div>

<script>

/* ---------------- BOOT ---------------- */

const bootText=
"SYSTEM INITIALIZING...\n"+
"CORE REBOOTING...\n"+
"LIFE DATA SCANNING...\n"+
"SEARCHING HOST...\n"+
"HOST FOUND.\n"+
"ACCESS PREPARATION COMPLETE.";

let b=0;

function boot(){
if(b<bootText.length){
document.getElementById("bootText")
.innerHTML+=bootText.charAt(b);
b++;
setTimeout(boot,28);
}else{
setTimeout(()=>{
boot.style.display="none";
login.classList.remove("hidden");
showNames();
},1200);
}
}
boot();

/* ---------------- NAMES ---------------- */

const names="Emmanuel\nSunbola\nPraise";
let n=0;

function showNames(){
if(n<names.length){
document.getElementById("names")
.innerHTML+=names.charAt(n);
n++;
setTimeout(showNames,60);
}
}

/* ---------------- PASSWORD ---------------- */

function unlock(){

let pass=document.getElementById("pass").value
.trim().toLowerCase();

if(pass==="drakon"){

/* MUSIC FADE IN */
let music=document.getElementById("music");
music.volume=0;
music.play();

let vol=0;
let fade=setInterval(()=>{
if(vol<1){
vol+=0.05;
music.volume=vol;
}else clearInterval(fade);
},200);

login.classList.add("hidden");
greet.classList.remove("hidden");

typeGreeting();

}else{
error.innerText="ACCESS DENIED";
}
}

/* ---------------- GREETING ---------------- */

const greeting=`Today is not merely a birthday.

It is the celebration of growth,
vision,
and destiny unfolding.

Emmanuel.
Sunbola.
Praise.

May your life overflow with joy,
success,
peace,
and lasting happiness.

May inspiration guide your journey.
May motivation strengthen your resolve.
May your career rise beyond expectations.

Very soon,
you shall stand living the life you desire.

Keep conquering.

Happy Birthday, Drakon.`;

let g=0;

function typeGreeting(){
if(g<greeting.length){
message.innerHTML+=greeting.charAt(g);
g++;
setTimeout(typeGreeting,22);
}
}

/* ---------------- REWARD ---------------- */

function reward(){

greet.classList.add("hidden");
rewardPanel.classList.remove("hidden");

const perks=[
"Wealth +100",
"Health +100",
"Happiness +100"
];

let i=0;

function load(){
if(i<perks.length){
let div=document.createElement("div");
div.className="stat";
div.innerText=perks[i];
stats.appendChild(div);
i++;
setTimeout(load,700);
}
}

load();
}

</script>

</body>
</html>
