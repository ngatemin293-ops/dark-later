<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>DARK LATER</title>

<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@500;700&family=Cinzel:wght@700&display=swap" rel="stylesheet">

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
}

body{
background:#000;
font-family:'Orbitron',sans-serif;
color:white;
overflow-x:hidden;
}

body::before{
content:'';
position:fixed;
width:100%;
height:100%;
background:radial-gradient(circle,#220000 0%,#000 70%);
z-index:-1;
}

/* LOGIN */
.login-page{
width:100%;
min-height:100vh;
display:flex;
justify-content:center;
align-items:center;
padding:20px;
}

.login-box{
width:100%;
max-width:380px;
background:#050505;
border:2px solid #ff003c;
border-radius:28px;
overflow:hidden;
box-shadow:0 0 30px #ff003c;
}

.banner{
width:100%;
height:180px;
background:#000;
border-bottom:2px solid #ff003c;
}

.content{
padding:30px 25px;
}

.title{
text-align:center;
font-size:38px;
margin-bottom:30px;
font-family:'Cinzel',serif;
text-shadow:0 0 15px #ff003c;
}

.input{
width:100%;
padding:16px;
margin-bottom:18px;
background:#111;
border:1px solid #333;
border-radius:16px;
outline:none;
color:white;
font-size:14px;
}

.input:focus{
border:1px solid #ff003c;
box-shadow:0 0 12px #ff003c;
}

.btn{
width:100%;
padding:16px;
border:none;
border-radius:30px;
background:linear-gradient(180deg,#ff004c,#c4002f);
color:white;
font-size:16px;
font-weight:bold;
cursor:pointer;
box-shadow:0 0 20px #ff003c;
}

.edit-btn{
width:60px;
height:60px;
border:none;
border-radius:50%;
background:#ff003c;
color:white;
font-size:35px;
cursor:pointer;
display:block;
margin:20px auto 0;
box-shadow:0 0 20px #ff003c;
}

/* INTRO */
#introVideo{
display:none;
position:fixed;
top:0;
left:0;
width:100%;
height:100%;
background:black;
z-index:9999;
}

#introPlayer{
width:100%;
height:100%;
object-fit:cover;
background:black;
}

.skip-btn{
position:absolute;
top:20px;
right:20px;
padding:12px 20px;
border:none;
border-radius:15px;
background:#ff003c;
color:white;
font-weight:bold;
cursor:pointer;
z-index:10;
}

/* DASHBOARD */
.dashboard{
display:none;
padding:25px;
}

.card{
background:#080808;
border:2px solid #ff003c;
border-radius:25px;
padding:25px;
box-shadow:0 0 25px #ff003c;
}

.dashboard-title{
text-align:center;
font-size:45px;
margin-bottom:25px;
font-family:'Cinzel',serif;
text-shadow:0 0 15px #ff003c;
}

.role{
text-align:center;
color:#ff004c;
margin-bottom:20px;
font-size:18px;
}

/* VIDEO BANNER */
.menu-banner{
width:100%;
height:220px;
border-radius:20px;
overflow:hidden;
margin-bottom:25px;
border:2px solid #ff003c;
box-shadow:0 0 15px #ff003c;
}

.menu-banner video{
width:100%;
height:100%;
object-fit:cover;
background:black;
}

/* LABEL */
.label{
color:#ff5b7f;
margin-bottom:10px;
font-size:14px;
}

/* MODAL */
.modal{
display:none;
position:fixed;
top:0;
left:0;
width:100%;
height:100%;
background:rgba(0,0,0,0.7);
justify-content:center;
align-items:center;
z-index:99999;
padding:20px;
}

.modal-box{
width:100%;
max-width:380px;
background:#111;
border:2px solid #ff003c;
border-radius:25px;
padding:25px;
box-shadow:0 0 25px #ff003c;
}

</style>
</head>
<body>

<!-- LOGIN -->
<div class="login-page"
id="loginPage">

<div class="login-box">

<div class="banner"></div>

<div class="content">

<div class="title">
DARK LATER
</div>

<input type="text"
id="username"
class="input"
placeholder="Username">

<input type="password"
id="password"
class="input"
placeholder="Password">

<button class="btn"
onclick="login()">

LOGIN

</button>

<button class="edit-btn"
onclick="openModal()">

+

</button>

</div>

</div>

</div>

<!-- INTRO VIDEO -->
<div id="introVideo">

<!-- MUSIK -->
<audio
id="introMusic"
autoplay>

<source src="
https://files.catbox.moe/a2aqsl.mp4
" type="audio/mp3">

</audio>

<!-- VIDEO -->
<video
id="introPlayer"
autoplay
muted
playsinline
preload="auto">

<source src="
https://files.catbox.moe/a2aqsl.mp4
" type="video/mp4">

</video>

<button class="skip-btn"
onclick="skipIntro()">

SKIP

</button>

</div>

<!-- DASHBOARD -->
<div class="dashboard"
id="dashboard">

<div class="card">

<div class="dashboard-title">
DARK LATER
</div>

<div class="role"
id="showRole">

ROLE : OWNER

</div>

<!-- VIDEO BANNER -->
<div class="menu-banner">

<video
autoplay
muted
loop
playsinline
preload="auto"
controls>

<source src="
https://files.catbox.moe/bqg2c6.mp4
" type="video/mp4">

</video>

</div>

<!-- TARGET -->
<div class="label">
📞 Nomor Target
</div>

<input type="text"
class="input"
id="targetNumber"
placeholder="+62xxxxxxxxxxx">

<!-- MENU -->
<div class="label">
📂 Select Menu
</div>

<select class="input"
id="menuSelect">

<option>DELAI INVISIBLE</option>
<option>CRASH ANDROID</option>
<option>FORCLOSE</option>

</select>

<!-- BUTTON -->
<button class="btn"
id="sendBtn"
onclick="demoFunc()">

SEND

</button>

</div>

</div>

<!-- MODAL -->
<div class="modal"
id="modal">

<div class="modal-box">

<h2 style="
text-align:center;
margin-bottom:20px;
">

EDIT ACCOUNT

</h2>

<input type="text"
id="newUsername"
placeholder="New Username"
class="input">

<input type="password"
id="newPassword"
placeholder="New Password"
class="input">

<select
id="newRole"
class="input">

<option>MEMBER</option>
<option>VIP</option>
<option>OWNER</option>

</select>

<button class="btn"
onclick="saveAccount()">

SAVE ACCOUNT

</button>

<br><br>

<button class="btn"
onclick="closeModal()">

CLOSE

</button>

</div>

</div>

<script>

/* ACCOUNT */
let currentUsername = "Garzzy";
let currentPassword = "admin";
let currentRole = "OWNER";

/* LOGIN */
function login(){

let user =
document.getElementById(
"username").value;

let pass =
document.getElementById(
"password").value;

if(user === currentUsername &&
pass === currentPassword){

document.getElementById(
"loginPage").style.display = "none";

document.getElementById(
"introVideo").style.display = "block";

let video =
document.getElementById(
"introPlayer");

let music =
document.getElementById(
"introMusic");

video.play();
music.play();

video.onended = function(){

showDashboard();

};

}else{

alert(
"Username atau Password Salah");

}

}

/* SHOW DASHBOARD */
function showDashboard(){

document.getElementById(
"introVideo").style.display = "none";

document.getElementById(
"dashboard").style.display = "block";

document.getElementById(
"showRole").innerHTML =
"ROLE : " + currentRole;

}

/* SKIP INTRO */
function skipIntro(){

let video =
document.getElementById(
"introPlayer");

let music =
document.getElementById(
"introMusic");

video.pause();
music.pause();

showDashboard();

}

/* OPEN MODAL */
function openModal(){

document.getElementById(
"modal").style.display = "flex";

}

/* CLOSE MODAL */
function closeModal(){

document.getElementById(
"modal").style.display = "none";

}

/* SAVE ACCOUNT */
function saveAccount(){

let newUser =
document.getElementById(
"newUsername").value;

let newPass =
document.getElementById(
"newPassword").value;

let newRole =
document.getElementById(
"newRole").value;

if(newUser === "" ||
newPass === ""){

alert(
"Isi Username dan Password");

return;

}

currentUsername = newUser;
currentPassword = newPass;
currentRole = newRole;

alert(
"Account berhasil diubah");

closeModal();

}

/* DEMO FUNC */
function demoFunc(){

let menu =
document.getElementById(
"menuSelect").value;

let nomor =
document.getElementById(
"targetNumber").value;

if(nomor === ""){

alert(
"Masukkan Nomor Target");

return;

}

let loading =
[
"PROCESSING .",
"PROCESSING ..",
"PROCESSING ..."
];

let i = 0;

let animasi =
setInterval(() => {

document.getElementById(
"sendBtn").innerHTML =
loading[i];

i++;

if(i >= loading.length){

i = 0;

}

}, 400);

setTimeout(() => {

clearInterval(animasi);

document.getElementById(
"sendBtn").innerHTML =
"SEND";

alert(

"✔ SUCCESS\n\n" +

"TARGET : " +
nomor +

"\nTYPE : " +
menu +

"\nSTATUS : DONE"

);

}, 3000);

}

</script>

</body>
</html>
