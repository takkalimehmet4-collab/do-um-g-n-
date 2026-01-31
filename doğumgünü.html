# <!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<title>İyi Ki Doğdun Havva 💖</title>
<style>
body{
    margin:0;
    overflow:hidden;
    background: radial-gradient(circle at top,#2b0040,#000);
    font-family:'Segoe UI',sans-serif;
    color:white;
    text-align:center;
}

h1{
    margin-top:30px;
    font-size:2.6rem;
    animation:pulse 2s infinite;
    text-shadow:0 0 20px hotpink;
}
@keyframes pulse{
    0%{transform:scale(1)}
    50%{transform:scale(1.05)}
    100%{transform:scale(1)}
}

.name{
    font-size:3.5rem;
    color:#ff69b4;
    animation:glow 1.5s infinite alternate;
}
@keyframes glow{
    from{text-shadow:0 0 10px pink}
    to{text-shadow:0 0 30px hotpink}
}

.cake{
    position:relative;
    width:260px;
    margin:80px auto 0;
}
.layer{
    height:70px;
    border-radius:15px;
    margin-top:-10px;
    box-shadow: inset 0 -8px rgba(0,0,0,.1);
}
.l1{background:#ffb6c1;}
.l2{background:#ff8fab;width:220px;margin:auto;}
.l3{background:#ff69b4;width:180px;margin:auto;}

.candle{
    position:absolute;
    top:-60px;
    left:50%;
    transform:translateX(-50%);
    width:18px;
    height:55px;
    background:repeating-linear-gradient(
        45deg,#fff,#fff 5px,#ff69b4 5px,#ff69b4 10px
    );
    border-radius:5px;
}
.flame{
    position:absolute;
    top:-28px;
    left:50%;
    transform:translateX(-50%);
    width:22px;
    height:30px;
    background:radial-gradient(circle,#fff 10%,#ff0 40%,orange 70%);
    border-radius:50%;
    animation:flicker .15s infinite alternate;
}
@keyframes flicker{
    from{transform:translateX(-50%) scale(1)}
    to{transform:translateX(-50%) scale(1.2)}
}

.heart{
    position:absolute;
    font-size:20px;
    animation:floatUp linear infinite;
}
@keyframes floatUp{
    from{transform:translateY(100vh);opacity:1}
    to{transform:translateY(-10vh);opacity:0}
}

canvas{
    position:fixed;
    top:0;
    left:0;
    pointer-events:none;
}
</style>
</head>
<body>

<h1>🎉 Doğum günün kutlu olsun güzelim 🎉</h1>
<div class="name">💖 Havva 💖</div>

<div class="cake">
    <div class="candle"><div class="flame"></div></div>
    <div class="layer l3"></div>
    <div class="layer l2"></div>
    <div class="layer l1"></div>
</div>

<audio autoplay loop>
  <source src="https://cdn.pixabay.com/audio/2022/03/15/audio_4c45b5b38f.mp3" type="audio/mpeg">
</audio>

<canvas id="canvas"></canvas>

<script>
function createHeart(){
    const heart=document.createElement("div");
    heart.className="heart";
    heart.innerHTML="💗";
    heart.style.left=Math.random()*100+"vw";
    heart.style.animationDuration=(3+Math.random()*3)+"s";
    document.body.appendChild(heart);
    setTimeout(()=>heart.remove(),6000);
}
setInterval(createHeart,300);

const canvas=document.getElementById("canvas");
const ctx=canvas.getContext("2d");
canvas.width=innerWidth;
canvas.height=innerHeight;

let particles=[];
function rnd(min,max){return Math.random()*(max-min)+min;}

class Particle{
    constructor(x,y,c){
        this.x=x;this.y=y;
        this.vx=rnd(-4,4);
        this.vy=rnd(-4,4);
        this.life=100;
        this.c=c;
    }
    draw(){
        ctx.beginPath();
        ctx.arc(this.x,this.y,3,0,Math.PI*2);
        ctx.fillStyle=this.c;
        ctx.fill();
    }
    update(){
        this.x+=this.vx;
        this.y+=this.vy;
        this.vy+=0.03;
        this.life--;
    }
}

function firework(){
    const x=rnd(100,canvas.width-100);
    const y=rnd(50,canvas.height/2);
    const colors=["#ff0","#ff69b4","#0ff","#ffa500","#adff2f"];
    for(let i=0;i<60;i++){
        particles.push(new Particle(x,y,colors[Math.floor(Math.random()*colors.length)]));
    }
}
function animate(){
    ctx.clearRect(0,0,canvas.width,canvas.height);
    particles=particles.filter(p=>p.life>0);
    particles.forEach(p=>{p.update();p.draw();});
    requestAnimationFrame(animate);
}
setInterval(firework,900);
animate();

onresize=()=>{canvas.width=innerWidth;canvas.height=innerHeight;}
</script>

</body>
</html>
