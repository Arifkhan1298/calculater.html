<html lang="en">
<head>
<meta charset="UTF-8">
<title>AI Calculator Pro</title>

<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:Segoe UI;}

body{
  height:100vh;
  display:flex;
  justify-content:center;
  align-items:center;
  overflow:hidden;
  transition:0.3s;
}

/* 🌄 BACKGROUND IMAGE (same premium vibe) */
body::before{
  content:"";
  position:fixed;
  top:0;left:0;
  width:100%;
  height:100%;
  background:url("https://images.unsplash.com/photo-1501785888041-af3ef285b470?auto=format&fit=crop&w=1600&q=80");
  background-size:cover;
  background-position:center;
  filter:brightness(0.4);
  z-index:-2;
}

/* LIGHT MODE */
body.light::before{
  filter:brightness(0.8);
}

/* APP */
.app{
  width:390px;
  height:720px;
  background:rgba(255,255,255,0.08);
  backdrop-filter:blur(20px);
  border-radius:30px;
  border:1px solid rgba(255,255,255,0.2);
  box-shadow:0 0 50px rgba(0,0,0,0.8);
  display:flex;
  flex-direction:column;
  overflow:hidden;
}

/* TOP BAR */
.top{
  display:flex;
  justify-content:space-between;
  padding:10px;
  color:#fff;
}

.top button{
  border:none;
  padding:6px 10px;
  border-radius:10px;
  cursor:pointer;
  background:rgba(255,255,255,0.15);
  color:#fff;
}

/* DISPLAY */
.display{
  height:120px;
  font-size:32px;
  text-align:right;
  padding:15px;
  color:#00ffe5;
  background:rgba(0,0,0,0.4);
  border:none;
  outline:none;
}

/* AI BOX */
.ai{
  display:flex;
  padding:10px;
  gap:5px;
}

.ai input{
  flex:1;
  padding:8px;
  border:none;
  border-radius:10px;
}

.ai button{
  padding:8px;
  border:none;
  border-radius:10px;
  cursor:pointer;
}

/* BUTTONS */
.buttons{
  flex:1;
  display:grid;
  grid-template-columns:repeat(4,1fr);
  gap:10px;
  padding:15px;
}

button{
  border:none;
  border-radius:15px;
  font-size:18px;
  cursor:pointer;
  color:white;
  background:linear-gradient(145deg,#2a2f55,#141827);
  transition:0.2s;
}

button:hover{transform:scale(1.05);}

.equal{background:#00e676;color:#000;}
.clear{background:#ff5252;}
.back{background:#6a5acd;}
.science{background:#ffb300;color:#000;}
</style>
</head>

<body>

<div class="app">

  <!-- TOP -->
  <div class="top">
    <button onclick="toggleTheme()">🌙 Theme</button>
    <button onclick="voice()">🎤 Voice</button>
    <button onclick="toggleSci()">📊 Sci</button>
  </div>

  <!-- DISPLAY -->
  <input class="display" id="display" disabled>

  <!-- AI CHAT -->
  <div class="ai">
    <input id="aiText" placeholder="Ask AI (e.g. what is 5% of 200)">
    <button onclick="aiCalc()">Ask</button>
  </div>

  <!-- BUTTONS -->
  <div class="buttons">

    <button class="back" onclick="back()">⬅</button>
    <button class="clear" onclick="clearD()">C</button>
    <button onclick="press('%')">%</button>
    <button onclick="press('/')">/</button>

    <button onclick="press('7')">7</button>
    <button onclick="press('8')">8</button>
    <button onclick="press('9')">9</button>
    <button onclick="press('*')">*</button>

    <button onclick="press('4')">4</button>
    <button onclick="press('5')">5</button>
    <button onclick="press('6')">6</button>
    <button onclick="press('-')">-</button>

    <button onclick="press('1')">1</button>
    <button onclick="press('2')">2</button>
    <button onclick="press('3')">3</button>
    <button onclick="press('+')">+</button>

    <button onclick="press('0')">0</button>
    <button onclick="press('.')">.</button>
    <button onclick="calc()" class="equal">=</button>
    <button onclick="press('(')">(</button>

    <!-- SCIENTIFIC -->
    <button class="science sci" onclick="press('Math.sin(')">sin</button>
    <button class="science sci" onclick="press('Math.cos(')">cos</button>
    <button class="science sci" onclick="press('Math.sqrt(')">√</button>
    <button class="science sci" onclick="press('Math.pow(')">xʸ</button>

  </div>

</div>

<!-- SOUND -->
<audio id="click" src="https://www.soundjay.com/buttons/sounds/button-16.mp3"></audio>

<script>
let d=document.getElementById("display");
let s=document.getElementById("click");

function play(){s.currentTime=0;s.play();}

function press(v){
  d.value+=v;
  play();
}

function clearD(){
  d.value="";
  play();
}

/* ⬅ BACKSPACE */
function back(){
  d.value=d.value.slice(0,-1);
  play();
}

/* CALC */
function calc(){
  try{
    d.value=eval(d.value);
  }catch{
    d.value="Error";
  }
  play();
}

/* 🧠 AI CALCULATOR */
function aiCalc(){
  let q=document.getElementById("aiText").value.toLowerCase();
  let result=0;

  try{
    if(q.includes("percent")){
      let m=q.match(/(\d+)\s*%.*?(\d+)/);
      result=(m[1]/100)*m[2];
    }
    else if(q.includes("what is") && q.includes("of")){
      let p=q.split("of");
      let a=parseFloat(p[0].replace(/\D/g,""));
      let b=parseFloat(p[1]);
      result=(a/100)*b;
    }
    else{
      result=eval(q.replace(/x/g,"*"));
    }

    d.value=result;
  }catch{
    d.value="AI Error";
  }

  play();
}

/* 🎤 VOICE */
function voice(){
  let rec=new (window.SpeechRecognition||window.webkitSpeechRecognition)();
  rec.lang="en-US";
  rec.start();
  rec.onresult=e=>{
    d.value=e.results[0][0].transcript;
  }
}

/* 🌙 THEME */
function toggleTheme(){
  document.body.classList.toggle("light");
}

/* 📊 SCI MODE */
function toggleSci(){
  document.querySelectorAll(".sci").forEach(b=>{
    b.style.display = b.style.display==="none"?"block":"none";
  });
}
</script>

</body>
</html>
