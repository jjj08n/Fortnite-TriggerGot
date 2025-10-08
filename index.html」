<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="utf-8">
<title>Fortnite TriggerBot</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>
body { text-align:center; font-family:sans-serif; background:#111; color:#fff; margin:0; }
#gameContainer { position:relative; width:900px; height:675px; margin:40px auto; border-radius:12px; overflow:hidden; background:#000; }
#beforeImg, #breakVideo { position:absolute; top:0; left:0; width:100%; height:100%; object-fit:cover; cursor:pointer; }

#clickMark, #missMark, #timeMark {
  position:absolute; top:50%; left:50%; transform:translate(-50%,-50%);
  pointer-events:none; display:none; z-index:20; text-align:center;
}
#clickMark { width:150px; height:150px; border-radius:50%; background:limegreen; opacity:0.8; }
#timeMark { color:black; font-size:32px; font-weight:bold; line-height:150px; }
#missMark { color:red; font-size:150px; font-weight:bold; }

#startButton { position:absolute; top:50%; left:50%; transform:translate(-50%,-50%); z-index:10; font-size:32px; padding:18px 32px; border-radius:10px; cursor:pointer; }
#roundText { margin-top:18px; font-size:32px; }
#score { margin-top:20px; font-size:28px; white-space:pre-line; }

#volumeControl { margin-top:18px; font-size:22px; }
#volumeSlider { vertical-align:middle; }
#volumeValue { display:inline-block; width:50px; text-align:center; }

#bestTimeDisplay {
  position: fixed;
  top: 16px;
  right: 16px;
  background: #222;
  color: #0f0;
  padding: 16px 24px;
  border-radius: 10px;
  font-size: 48px;
  font-weight: bold;
  z-index: 50;
  cursor: pointer;
}

#bestTimeCenter {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  color: #0f0;
  font-size: 96px;
  font-weight: bold;
  display: none;
  text-shadow: 0 0 15px #0f0, 0 0 30px #0f0, 0 0 45px #0f0, 0 0 60px #0f0;
  z-index: 30;
}

/* 派手にシェイクするアニメーション */
@keyframes shakeBest {
  0%   { transform: translate(-50%, -50%) rotate(0deg) scale(0.8); opacity: 0; }
  10%  { transform: translate(-50%, -50%) rotate(15deg) scale(1.2); opacity: 1; }
  20%  { transform: translate(-50%, -50%) rotate(-15deg) scale(1.1); }
  30%  { transform: translate(-50%, -50%) rotate(10deg) scale(1.15); }
  40%  { transform: translate(-50%, -50%) rotate(-10deg) scale(1.1); }
  50%  { transform: translate(-50%, -50%) rotate(5deg) scale(1.2); }
  60%  { transform: translate(-50%, -50%) rotate(-5deg) scale(1.15); }
  70%  { transform: translate(-50%, -50%) rotate(3deg) scale(1.2); }
  80%  { transform: translate(-50%, -50%) rotate(-3deg) scale(1.15); }
  90%  { transform: translate(-50%, -50%) rotate(0deg) scale(1.2); }
  100% { transform: translate(-50%, -50%) scale(1); opacity: 0; }
}

#youtubePromo {
  position: fixed;
  bottom: 16px;
  right: 16px;
  z-index: 50;
  background: #ff0000;
  color: #fff;
  padding: 8px 12px;
  border-radius: 8px;
  font-size: 16px;
  font-weight: bold;
  text-decoration: none;
  cursor: pointer;
  box-shadow: 0 0 8px rgba(0,0,0,0.5);
}
#youtubePromo a { color: #fff; text-decoration: none; }
#youtubePromo:hover { background: #cc0000; }
</style>
</head>
<body>

<h1 style="font-size:44px; margin-top:20px;">Fortnite TriggerBot</h1>

<div id="gameContainer">
  <img id="beforeImg" src="wall_before.jpg" alt="壁（壊れる前）">
  <video id="breakVideo" preload="auto" style="display:none;"></video>

  <div id="clickMark"></div>
  <div id="timeMark"></div>
  <div id="missMark">×</div>
  <button id="startButton" onclick="startGame()">ゲーム開始</button>
  <div id="bestTimeCenter">最速自己ベスト: -- 秒</div>
</div>

<div id="roundText">ラウンド: 0 / 10</div>
<p id="score"></p>

<div id="volumeControl">
  音量:
  <input type="range" id="volumeSlider" min="0" max="100" step="10" value="50">
  <span id="volumeValue">50</span>%
</div>

<div id="bestTimeDisplay">最速自己ベスト: -- 秒</div>

<audio id="soundClick" src="click.mp3" preload="auto"></audio>
<audio id="soundMiss" src="miss.mp3" preload="auto"></audio>
<audio id="soundNext" src="next.mp3" preload="auto"></audio>
<audio id="shotSound" src="shot.mp3" preload="auto"></audio>
<audio id="bestSound" src="best.mp3" preload="auto"></audio>

<div id="youtubePromo">
  <a href="https://www.youtube.com/@Sura3yt" target="_blank">📺 Sura3yt チャンネル</a>
</div>

<script>
const beforeImg = document.getElementById('beforeImg');
const breakVideo = document.getElementById('breakVideo');
const clickMark = document.getElementById('clickMark');
const timeMark = document.getElementById('timeMark');
const missMark = document.getElementById('missMark');
const startButton = document.getElementById('startButton');
const roundDiv = document.getElementById('roundText');
const scoreDiv = document.getElementById('score');
const bestDisplay = document.getElementById('bestTimeDisplay');
const bestCenter = document.getElementById('bestTimeCenter');
const bestSound = document.getElementById('bestSound');

const soundClick = document.getElementById('soundClick');
const soundMiss = document.getElementById('soundMiss');
const soundNext = document.getElementById('soundNext');
const shotSound = document.getElementById('shotSound');

const volumeSlider = document.getElementById('volumeSlider');
const volumeValue = document.getElementById('volumeValue');

const VIDEO_VOLUME_RATIO = 0.3;

volumeSlider.oninput = () => {
  const vol = volumeSlider.value;
  volumeValue.textContent = vol;
  const v = vol / 100;
  breakVideo.volume = v * VIDEO_VOLUME_RATIO;
  shotSound.volume = v;
  soundClick.volume = v;
  soundMiss.volume = v;
  soundNext.volume = v;
  bestSound.volume = v;
};

let rounds = 10;
let currentRound = 0;
let reactionTimes = [];
let misses = 0;
let gameActive = false;
let clickable = false;
let startTime = 0;
let waitingTimer = null;

const beforeImgSrc = "wall_before.jpg";
const breakVideoSrc = "wall_destroy.mp4";

function updateRoundText(){ roundDiv.textContent = `ラウンド: ${currentRound} / ${rounds}`; }

function startGame(){
  reactionTimes = [];
  misses = 0;
  currentRound = 0;
  gameActive = true;
  clickable = false;
  scoreDiv.textContent = "";
  startButton.style.display = 'none';
  beforeImg.style.display = 'block';
  breakVideo.style.display = 'none';
  updateRoundText();
  nextRound();
}

function nextRound(){
  currentRound++;
  updateRoundText();
  beforeImg.style.display = 'block';
  breakVideo.style.display = 'none';
  clickable = false;
  startTime = 0;

  if(soundNext.src){ soundNext.currentTime = 0; soundNext.play().catch(()=>{}); }

  const delay = 1000 + Math.random()*2000;
  if(waitingTimer) clearTimeout(waitingTimer);
  waitingTimer = setTimeout(() => { playBreakVideo(); }, delay);
}

function playBreakVideo(){
  beforeImg.style.display = 'none';
  breakVideo.style.display = 'block';
  breakVideo.src = breakVideoSrc;
  breakVideo.currentTime = 0;
  startTime = Date.now();
  breakVideo.play().catch(()=>{});
  breakVideo.onplaying = () => {
    if(shotSound.src){ shotSound.currentTime = 0; shotSound.play().catch(()=>{}); }
    clickable = true;
    breakVideo.onplaying = null;
  };
}

beforeImg.onclick = () => {
  if(!gameActive) return;
  misses++;
  showMiss();
  if(soundMiss.src){ soundMiss.currentTime = 0; soundMiss.play().catch(()=>{}); }
  proceedNextRound();
};

breakVideo.onclick = () => {
  if(!gameActive) return;
  if(!clickable && breakVideo.currentTime > 0){ clickable = true; }
  if(!clickable){
    misses++;
    showMiss();
    if(soundMiss.src){ soundMiss.currentTime = 0; soundMiss.play().catch(()=>{}); }
    proceedNextRound();
    return;
  }
  clickable = false;
  const now = Date.now();
  const reaction = parseFloat(((now - startTime)/1000).toFixed(2));
  reactionTimes.push(reaction);
  clickMark.style.display = 'block';
  timeMark.style.display = 'block';
  timeMark.textContent = reaction + "秒";
  if(soundClick.src){ soundClick.currentTime = 0; soundClick.play().catch(()=>{}); }
  setTimeout(()=>{
    clickMark.style.display = 'none';
    timeMark.style.display = 'none';
  }, 400);
  if(currentRound < rounds){ setTimeout(nextRound, 1400); } 
  else { gameActive = false; startButton.style.display = 'block'; showScore(); }
};

function showMiss(){
  missMark.style.display = 'block';
  setTimeout(()=>{ missMark.style.display = 'none'; }, 400);
}

function proceedNextRound(){
  if(currentRound < rounds){ setTimeout(nextRound, 400); } 
  else { gameActive = false; startButton.style.display = 'block'; showScore(); }
}

function showBestAnimation(bestValue){
  bestCenter.textContent = `最速自己ベスト: ${bestValue} 秒 🎉`;
  bestCenter.style.display = 'block';
  bestCenter.style.animation = 'shakeBest 3s ease-in-out forwards';
  if(bestSound.src){
    bestSound.currentTime = 0;
    bestSound.play().catch(()=>{});
  }
  setTimeout(()=>{
    bestCenter.style.display = 'none';
    bestCenter.style.animation = 'none';
  }, 3000);
}

function showScore(){
  if(reactionTimes.length === 0){
    scoreDiv.textContent = `完了！ 回答なし\nミス: ${misses} 回`;
    return;
  }
  const sum = reactionTimes.reduce((a,b)=>a+b,0);
  const avg = (sum/reactionTimes.length).toFixed(2);
  const min = Math.min(...reactionTimes).toFixed(2);
  const max = Math.max(...reactionTimes).toFixed(2);
  scoreDiv.textContent = `完了！ 平均反応時間: ${avg} 秒\n最速: ${min} 秒 / 最長: ${max} 秒\nミス: ${misses} 回`;

  const best = localStorage.getItem('bestReaction');
  let newRecord = false;
  if(!best || min < parseFloat(best)){
    localStorage.setItem('bestReaction', min);
    newRecord = true;
  }
  bestDisplay.textContent = `最速自己ベスト: ${localStorage.getItem('bestReaction')} 秒`;

  if(newRecord){ showBestAnimation(min); }
}

bestDisplay.onclick = () => {
  const storedBest = localStorage.getItem('bestReaction');
  if(storedBest) showBestAnimation(storedBest);
};

beforeImg.src = beforeImgSrc;
breakVideo.style.display = 'none';
volumeSlider.oninput();
const storedBest = localStorage.getItem('bestReaction');
if(storedBest){ bestDisplay.textContent = `最速自己ベスト: ${storedBest} 秒`; }
</script>

</body>
</html>
