<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For Malak ❤️</title>

<style>
*{box-sizing:border-box}

body{
  margin:0;
  height:100vh;
  font-family:'Amiri', serif;
  background:
    radial-gradient(circle at top left, #ffd1dc, transparent 40%),
    radial-gradient(circle at bottom right, #ffe6cc, transparent 40%),
    linear-gradient(135deg,#fbc2eb,#a6c1ee);
  display:flex;
  justify-content:center;
  align-items:center;
  overflow:hidden;
  direction:rtl;
}

/* Card */
.card{
  background:rgba(255,255,255,0.3);
  backdrop-filter:blur(18px);
  border-radius:30px;
  padding:30px;
  width:90%;
  max-width:440px;
  text-align:center;
  box-shadow:0 25px 60px rgba(0,0,0,0.25);
  animation:fade 1s ease;
}

@keyframes fade{
  from{opacity:0; transform:translateY(30px) scale(0.95)}
  to{opacity:1; transform:none}
}

h1,h2{color:#fff}

/* Buttons */
.buttons{
  margin-top:30px;
  position:relative;
  height:80px;
}

button{
  padding:15px 35px;
  border:none;
  border-radius:40px;
  font-size:20px;
  cursor:pointer;
  transition:all 0.4s cubic-bezier(.68,-0.55,.27,1.55);
  position:absolute;
}

#yesBtn{
  background:#ff4d6d;
  color:white;
  left:50%;
  transform:translateX(-50%);
  z-index:2;
}

#noBtn{
  background:#444;
  color:white;
  left:10%;
}

/* Image */
img.photo{
  width:220px;
  border-radius:20px;
  margin:20px 0;
  box-shadow:0 10px 25px rgba(0,0,0,0.3);
}

/* Poem */
.poem{
  background:rgba(255,255,255,0.92);
  color:#333;
  padding:25px;
  border-radius:20px;
  line-height:2;
  font-size:18px;
}

/* Bears */
.bears{
  font-size:50px;
  margin-top:15px;
  animation:dance 2s ease-in-out infinite;
}

@keyframes dance{
  0%{transform:rotate(-5deg) translateY(0)}
  50%{transform:rotate(5deg) translateY(-8px)}
  100%{transform:rotate(-5deg) translateY(0)}
}

.hidden{display:none}
</style>
</head>

<body>

<audio autoplay loop>
  <source src="https://cdn.pixabay.com/audio/2023/03/27/audio_2c7bb5f47a.mp3" type="audio/mpeg">
</audio>

<!-- STEP 1 -->
<div class="card" id="step1">
  <h1>Do you love me😔?</h1>
  <div class="buttons">
    <button id="yesBtn">Yes</button>
    <button id="noBtn">No</button>
  </div>
  <div class="bears">🧸🧸</div>
</div>

<!-- STEP 2 -->
<div class="card hidden" id="step2">
  <h2>هل تودّين معرفة ما الذي يخبّئه لكِ قلبي؟ ❤️</h2>
  <div class="bears">🥹💗</div>
  <button onclick="showFinal()" id="yesBtn">نعم 🙈🫀</button>
</div>

<!-- STEP 3 -->
<div class="card hidden" id="step3">
  <img class="photo" src="your-photo.jpg">
  <div class="poem">
    <h3>للفايحة تعي😔💗</h3>
    <p>
      يا ملاك،<br>
      لم أحبكِ لأنكِ الأجمل فحسب،<br>
      بل لأن في حضوركِ طمأنينة،<br>
      وفي صوتكِ سلامًا،<br>
      وفي قلبكِ وطنًا صغيرًا يسكنني.<br><br>

      معكِ يصبح الزمن ألين،<br>
      وتغدو التفاصيل أكثر لطفًا،<br>
      وأدرك أن الحب ليس وعدًا يُقال،<br>
      بل شعورًا يُعاش بكل صدق.<br><br>

      إن كان للقلب اختيارٌ واحد،<br>
      فقد اختاركِ دون تردّد،<br>
      وإن كان للعمر دعاء،<br>
      فهو أن تبقي قريبة،<br>
      كما أنتِ… دائمًا 🤍
    </p>
  </div>
  <div class="bears">🧸💞🧸</div>
</div>

<script>
let yesBtn=document.getElementById("yesBtn");
let noBtn=document.getElementById("noBtn");

let yesScale=1;
let noScale=1;
let noLeft=10;

noBtn.addEventListener("click",()=>{
  yesScale+=0.25;
  noScale-=0.2;
  noLeft-=5;

  if(noScale<0.25) noScale=0.25;
  if(noLeft<0) noLeft=0;

  yesBtn.style.transform=`translateX(-50%) scale(${yesScale})`;
  noBtn.style.transform=`scale(${noScale})`;
  noBtn.style.left=noLeft+"%";
});

yesBtn.addEventListener("click",()=>{
  document.getElementById("step1").classList.add("hidden");
  document.getElementById("step2").classList.remove("hidden");
});

function showFinal(){
  document.getElementById("step2").classList.add("hidden");
  document.getElementById("step3").classList.remove("hidden");
}
</script>

</body>
</html>
