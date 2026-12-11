
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>My Music Player 3.0</title>

<style>
*{box-sizing:border-box}
body{
 margin:0;
 padding:20px;
 background:#090914;
 color:white;
 font-family:Arial,sans-serif;
 text-align:center;
}
h1{
 color:#c77dff;
 font-size:30px;
}
.sub{color:#aaa;margin-bottom:25px}
.card{
 background:#19182b;
 border:1px solid #39334d;
 border-radius:25px;
 padding:22px;
 margin:18px auto;
 max-width:500px;
}
.cover{
 width:210px;
 height:210px;
 margin:15px auto;
 border-radius:30px;
 background:linear-gradient(140deg,#a020f0,#32105b);
 display:grid;
 place-items:center;
 font-size:85px;
}
button{
 background:#963ee8;
 color:white;
 border:0;
 padding:13px 19px;
 margin:5px;
 border-radius:30px;
 font-size:16px;
}
button:active{background:#c77dff}
input[type=file]{
 max-width:100%;
 margin:15px 0;
}
input[type=range]{width:100%;accent-color:#c77dff}
.song{
 background:#28243c;
 padding:12px;
 margin:7px 0;
 border-radius:12px;
 text-align:left;
 display:flex;
 justify-content:space-between;
 align-items:center;
 gap:5px;
}
.song button{padding:8px 12px}
.active{border:1px solid #c77dff}
.band{margin:16px 0}
.band label{display:block;margin-bottom:5px}
.small{color:#aaa;font-size:13px}
</style>
</head>

<body>

<h1>🎧 MY MUSIC PLAYER</h1>
<div class="sub">STUDIO AUDIOPHILE EDITION 3.0</div>

<div class="card">

<div class="cover">♫</div>

<h2 id="songName">Select Your Song</h2>
<p id="status">Ready to play</p>

<input type="file" id="files" accept="audio/*" multiple>

<div class="small">
 <span id="current">0:00</span>
 <span style="float:right" id="duration">0:00</span>
</div>

<input type="range" id="progress" min="0" max="100" value="0">

<div>
<button onclick="previous()">⏮</button>
<button onclick="playPause()" id="playBtn">▶ PLAY</button>
<button onclick="next()">⏭</button>
</div>

<h3>Volume</h3>
<input type="range" id="volume" min="0" max="100" value="80">

</div>

<div class="card">
<h2>🎵 Playlist</h2>
<div id="playlist">No songs selected</div>
</div>

<div class="card">
<h2>🎚️ Studio Equalizer</h2>

<button onclick="toggleEQ()" id="eqBtn">EQ ON</button>
<button onclick="resetEQ()">RESET</button>

<div id="bands"></div>

<h3>Audio Presets</h3>
<button onclick="preset('flat')">Flat</button>
<button onclick="preset('bass')">Deep Bass</button>
<button onclick="preset('studio')">Studio</button>
<button onclick="preset('vocal')">Vocal</button>
<button onclick="preset('detail')">Detail</button>

</div>

<div class="card">
<h2>🔊 Bass Boost</h2>
<input type="range" id="bass" min="0" max="10" value="0">
<p id="bassValue">0</p>

<h2>✨ Treble Detail</h2>
<input type="range" id="treble" min="0" max="10" value="0">
<p id="trebleValue">0</p>

<h2>🎧 Stereo Balance</h2>
<input type="range" id="balance" min="-100" max="100" value="0">
<p id="balanceValue">Center</p>

</div>

<audio id="audio" preload="metadata"></audio>

<script>
const audio=document.getElementById("audio");
const files=document.getElementById("files");

let songs=[];
let index=0;
let audioContext=null;
let source=null;
let filters=[];
let bassFilter=null;
let trebleFilter=null;
let volumeNode=null;
let panner=null;
let eqEnabled=true;

const frequencies=[
31,62,125,250,500,
1000,2000,4000,8000,16000
];

const presets={
flat:[0,0,0,0,0,0,0,0,0,0],
bass:[4,5,4,2,0,0,0,1,1,1],
studio:[2,2,1,0,0,1,2,2,1,0],
vocal:[0,0,-1,-2,1,3,3,2,1,0],
detail:[0,0,0,0,0,1,3,4,3,2]
};

function makeBands(){
 const box=document.getElementById("bands");

 frequencies.forEach((f,i)=>{
 const div=document.createElement("div");
 div.className="band";
 div.innerHTML=`
 <label>${f>=1000?f/1000+" kHz":f+" Hz"}
 <span id="v${i}">0 dB</span></label>
 <input type="range" min="-6" max="6" step="1"
 value="0" id="b${i}">
 `;
 box.appendChild(div);

 div.querySelector("input").addEventListener("input",e=>{
 if(filters[i]){
 filters[i].gain.value=eqEnabled?Number(e.target.value):0;
 }
 document.getElementById("v"+i).textContent=e.target.value+" dB";
 });
 });
}
makeBands();

async function setupAudio(){
 if(audioContext)return;

 const AC=window.AudioContext||window.webkitAudioContext;
 if(!AC){
 alert("Web Audio is not supported in this browser.");
 return;
 }

 audioContext=new AC();

 source=audioContext.createMediaElementSource(audio);

 frequencies.forEach((f,i)=>{
 let filter=audioContext.createBiquadFilter();
 filter.type="peaking";
 filter.frequency.value=f;
 filter.Q.value=1.1;
 filters.push(filter);
 });

 bassFilter=audioContext.createBiquadFilter();
 bassFilter.type="lowshelf";
 bassFilter.frequency.value=100;

 trebleFilter=audioContext.createBiquadFilter();
 trebleFilter.type="highshelf";
 trebleFilter.frequency.value=6000;

 volumeNode=audioContext.createGain();

 panner=audioContext.createStereoPanner();

 source.connect(filters[0]);

 for(let i=0;i<filters.length-1;i++){
 filters[i].connect(filters[i+1]);
 }

 filters[9].connect(bassFilter);
 bassFilter.connect(trebleFilter);
 trebleFilter.connect(panner);
 panner.connect(volumeNode);
 volumeNode.connect(audioContext.destination);

 setVolume();
 setBass();
 setTreble();
 setBalance();
}

files.addEventListener("change",e=>{
 songs=Array.from(e.target.files).filter(f=>
 f.type.startsWith("audio/")
 );
 index=0;
 showPlaylist();
 if(songs.length)loadSong(0);
});

function loadSong(i){
 if(!songs.length)return;

 index=(i+songs.length)%songs.length;

 audio.pause();
 audio.src=URL.createObjectURL(songs[index]);
 audio.load();

 document.getElementById("songName").textContent=songs[index].name;
 document.getElementById("status").textContent="Song Ready";
 showPlaylist();
}

async function playPause(){
 if(!songs.length){
 alert("Please select music files first");
 return;
 }

 await setupAudio();
 if(!audioContext)return;
 if(audioContext.state==="suspended")await audioContext.resume();

 if(audio.paused){
 try{
 await audio.play();
 document.getElementById("playBtn").textContent="⏸ PAUSE";
 document.getElementById("status").textContent="Now Playing";
 }catch(e){
 document.getElementById("status").textContent="Unable to play this file";
 }
 }else{
 audio.pause();
 document.getElementById("playBtn").textContent="▶ PLAY";
 document.getElementById("status").textContent="Paused";
 }
}

function next(){
 if(!songs.length)return;
 loadSong(index+1);
 playPause();
}

function previous(){
 if(!songs.length)return;
 if(audio.currentTime>3){
 audio.currentTime=0;
 }else{
 loadSong(index-1);
 playPause();
 }
}

function showPlaylist(){
 const box=document.getElementById("playlist");
 box.innerHTML="";

 songs.forEach((song,i)=>{
 const div=document.createElement("div");
 div.className="song"+(i===index?" active":"");

 const name=document.createElement("span");
 name.textContent=(i+1)+". "+song.name;

 const btn=document.createElement("button");
 btn.textContent="PLAY";
 btn.onclick=()=>{
 loadSong(i);
 playPause();
 };

 div.append(name,btn);
 box.appendChild(div);
 });
}

audio.addEventListener("ended",()=>{
 if(index<songs.length-1){
 loadSong(index+1);
 playPause();
 }else{
 document.getElementById("playBtn").textContent="▶ PLAY";
 }
});

audio.addEventListener("timeupdate",()=>{
 if(audio.duration){
 document.getElementById("progress").value=
 audio.currentTime/audio.duration*100;
 }
 document.getElementById("current").textContent=
 formatTime(audio.currentTime);
 document.getElementById("duration").textContent=
 formatTime(audio.duration);
});

function formatTime(t){
 if(!Number.isFinite(t))return "0:00";
 let m=Math.floor(t/60);
 let s=Math.floor(t%60);
 return m+":"+String(s).padStart(2,"0");
}

document.getElementById("progress").addEventListener("input",e=>{
 if(audio.duration){
 audio.currentTime=e.target.value/100*audio.duration;
 }
});

document.getElementById("volume").addEventListener("input",setVolume);

function setVolume(){
 let v=Number(document.getElementById("volume").value)/100;
 if(volumeNode)volumeNode.gain.value=v;
 audio.volume=v;
}

document.getElementById("bass").addEventListener("input",setBass);
function setBass(){
 let v=Number(document.getElementById("bass").value);
 if(bassFilter)bassFilter.gain.value=v;
 document.getElementById("bassValue").textContent=v+" dB";
}

document.getElementById("treble").addEventListener("input",setTreble);
function setTreble(){
 let v=Number(document.getElementById("treble").value);
 if(trebleFilter)trebleFilter.gain.value=v;
 document.getElementById("trebleValue").textContent=v+" dB";
}

document.getElementById("balance").addEventListener("input",setBalance);
function setBalance(){
 let v=Number(document.getElementById("balance").value)/100;
 if(panner)panner.pan.value=v;
 document.getElementById("balanceValue").textContent=
 v===0?"Center":v<0?"Left":"Right";
}

function toggleEQ(){
 eqEnabled=!eqEnabled;
 filters.forEach((f,i)=>{
 f.gain.value=eqEnabled?
 Number(document.getElementById("b"+i).value):0;
 });
 document.getElementById("eqBtn").textContent=
 eqEnabled?"EQ ON":"EQ OFF";
}

function resetEQ(){
 frequencies.forEach((f,i)=>{
 document.getElementById("b"+i).value=0;
 document.getElementById("v"+i).textContent="0 dB";
 if(filters[i])filters[i].gain.value=0;
 });
 document.getElementById("bass").value=0;
 document.getElementById("treble").value=0;
 setBass();
 setTreble();
}

function preset(name){
 const values=presets[name];
 values.forEach((v,i)=>{
 document.getElementById("b"+i).value=v;
 document.getElementById("v"+i).textContent=v+" dB";
 if(filters[i])filters[i].gain.value=eqEnabled?v:0;
 });
}

</script>
</body>
</html>
