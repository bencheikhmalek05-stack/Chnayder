# Chnayder<!DOCTYPE html><html lang="en">
<head>
<meta charset="UTF-8">
<title>Mini Battle Arena</title>
<style>
body{
    margin:0;
    background:#0f172a;
    color:white;
    font-family:Arial;
    text-align:center;
}
#game{
    position:relative;
    width:100%;
    height:500px;
    overflow:hidden;
    background:linear-gradient(#1e293b,#020617);
}
.player,.enemy{
    position:absolute;
    bottom:20px;
    width:60px;
    height:60px;
    border-radius:15px;
}
.player{background:white; left:40%;}
.enemy{background:red; right:40%;}
.bullet{
    position:absolute;
    width:12px;
    height:12px;
    background:yellow;
    border-radius:50%;
}
button{
    padding:12px 20px;
    margin:8px;
    font-size:18px;
    border-radius:12px;
    border:none;
}
</style>
</head><body>
<h1>🔥 Mini Battle Arena</h1>
<p>❤️ Player HP: <span id="playerHP">100</span>
 | 👾 Enemy HP: <span id="enemyHP">100</span></p><div id="game">
<div class="player" id="player"></div>
<div class="enemy" id="enemy"></div>
</div><button onclick="moveLeft()">⬅️</button> <button onclick="shoot()">🔫 Shoot</button> <button onclick="moveRight()">➡️</button>

<p id="log">Start battle!</p><script>
let playerHP=100
let enemyHP=100
let player=document.getElementById("player")
let enemy=document.getElementById("enemy")

let playerPos=40

function moveLeft(){
    playerPos-=5
    if(playerPos<0) playerPos=0
    player.style.left=playerPos+"%"
}

function moveRight(){
    playerPos+=5
    if(playerPos>90) playerPos=90
    player.style.left=playerPos+"%"
}

function shoot(){
    let bullet=document.createElement("div")
    bullet.className="bullet"
    let pos=player.offsetLeft+30
    bullet.style.left=pos+"px"
    bullet.style.bottom="80px"
    document.getElementById("game").appendChild(bullet)

    let move=setInterval(()=>{
        bullet.style.left=(bullet.offsetLeft+8)+"px"

        if(bullet.offsetLeft>enemy.offsetLeft &&
           bullet.offsetLeft<enemy.offsetLeft+60){
            enemyHP-=10
            document.getElementById("enemyHP").innerText=enemyHP
            bullet.remove()
            clearInterval(move)
            checkGame()
        }

        if(bullet.offsetLeft>window.innerWidth){
            bullet.remove()
            clearInterval(move)
        }
    },30)
}

// Enemy movement
setInterval(()=>{
    let ePos=enemy.offsetLeft
    if(Math.random()>0.5) ePos+=10
    else ePos-=10
    if(ePos<0) ePos=0
    if(ePos>window.innerWidth-80) ePos=window.innerWidth-80
    enemy.style.left=ePos+"px"
},800)

function checkGame(){
    if(enemyHP<=0){
        document.getElementById("log").innerText="🏆 You Win!"
    }
}
</script></body>
</html>
