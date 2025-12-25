<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<title>Night Shift</title>

<style>
body {
  margin:0;
  background:black;
  overflow:hidden;
  font-family:monospace;
}

#menu, #win {
  position:fixed;
  inset:0;
  background:black;
  color:red;
  display:flex;
  flex-direction:column;
  justify-content:center;
  align-items:center;
}

#menu button {
  padding:15px 30px;
  background:#111;
  border:2px solid red;
  color:red;
  font-size:18px;
}

#game { display:none; }

#office {
  width:100vw;
  height:100vh;
  background:url("office.jpg") center/cover;
  filter:brightness(0.45);
  position:relative;
}

#office::after {
  content:"";
  position:absolute;
  inset:0;
  background:radial-gradient(circle, transparent 40%, rgba(0,0,0,0.9));
}

.door {
  position:absolute;
  top:0;
  width:120px;
  height:100%;
  background:linear-gradient(#666,#222);
  transition:transform 0.4s;
  z-index:5;
}

#left { left:0; transform:translateX(-100%); }
#right { right:0; transform:translateX(100%); }
.closed { transform:translateX(0); }

button.ctrl {
  position:absolute;
  bottom:20px;
  padding:15px;
  background:#111;
  color:red;
  border:2px solid red;
  z-index:10;
}

#energy, #time {
  position:absolute;
  top:10px;
  color:white;
  z-index:10;
}

#energy { right:10px; }
#time { left:10px; }

#jumpscare {
  position:fixed;
  inset:0;
  display:none;
  z-index:999;
}
</style>
</head>

<body>

<div id="menu">
  <h1>NIGHT SHIFT</h1>
  <button onclick="startGame()">START</button>
</div>

<div id="game">
  <div id="office">
    <div id="left" class="door"></div>
    <div id="right" class="door"></div>
  </div>

  <div id="energy">ENERGIA: 100%</div>
  <div id="time">12 AM</div>

  <button class="ctrl" style="left:20px" onclick="toggleDoor('left')">⬅</button>
  <button class="ctrl" style="right:20px" onclick="toggleDoor('right')">➡</button>
</div>

<div id="win" style="display:none">
  <h1>6:00 AM</h1>
  <h2>VOCÊ SOBREVIVEU</h2>
</div>

<img id="jumpscare" src="jumpscare.png">

<audio id="doorSound" src="door.mp3"></audio>
<audio id="ambience" src="ambience.mp3" loop></audio>

<script>
let energy = 100;
let hour = 12;
let animAtDoor = false;
let doorClosed = false;

function startGame(){
  menu.style.display="none";
  game.style.display="block";
  ambience.play();
}

function toggleDoor(id){
  let door = document.getElementById(id);
  door.classList.toggle("closed");
  doorClosed = door.classList.contains("closed");
  doorSound.play();
  energy -= 3;
}

setInterval(()=>{
  if(energy > 0){
    energy--;
    energyDiv.innerText = "ENERGIA: " + energy + "%";
  } else {
    gameOver();
  }
}, 2000);

setInterval(()=>{
  hour++;
  if(hour > 6){
    game.style.display="none";
    win.style.display="flex";
  } else {
    time.innerText = hour + " AM";
  }
}, 15000);

setInterval(()=>{
  animAtDoor = Math.random() > 0.7;
  if(animAtDoor && !doorClosed){
    setTimeout(gameOver, 2000);
  }
}, 6000);

setInterval(()=>{
  office.style.filter =
    Math.random()>0.9 ? "brightness(0.3)" : "brightness(0.45)";
}, 300);

function gameOver(){
  jumpscare.style.display="block";
  new Audio("scream.mp3").play();
  setTimeout(()=>location.reload(), 3000);
}
</script>

</body>
</html>
