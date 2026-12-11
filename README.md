
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>My Music Player 2.0</title>

<style>
*{box-sizing:border-box}
body{
 margin:0;padding:18px;
 background:#090914;color:white;
 font-family:Arial,sans-serif;
}
.app{max-width:480px;margin:auto}
h1{text-align:center;color:#c18aff}
.sub{text-align:center;color:#aaa}
.card{
 background:#191929;padding:18px;
 border-radius:20px;margin:18px 0;
 border:1px solid #39304c;
}
.cover{
 width:200px;height:200px;
 margin:15px auto;
 border-radius:25px;
 display:grid;place-items:center;
 font-size:85px;
 background:linear-gradient(140deg,#934be0,#25123f);
}
.center{text-align:center}
button{
 background:#914fe0;color:white;
 border:0;border-radius:25px;
 padding:13px 18px;margin:5px;
 font-size:15px;
}
.secondary{background:#393449}
input{accent-color:#bd83ff}
input[type=range]{width:100%}
#file{width:100%;margin:15px 0}
.row{
 display:flex;justify-content:space-between;
 align-items:center;gap:8px;
}
.song{
 padding:13px;background:#29263b;
 border-radius:12px;margin:8px 0;
 overflow-wrap:anywhere;
}
.song.active{border:1px solid #c18aff}
.band{margin:17px 0}
.band label{
 display:flex;justify-content:space-between;
 margin-bottom:8px;
}
.small{font-size:12px;color:#aaa}
</style>
</head>

<body>
<div class="app">

<h1>🎧 MY MUSIC PLAYER</h1>
<p class="sub">STUDIO AUDIOPHILE EDITION 2.0</p>

<div class="card center">

<div class="cover">🎵</div>

<h2 id="title">Select Your Song</h2>
<p id="status" class="small">Ready to play</p>

<input id="file" type="file" accept="audio/*" multiple>

<div class="row">
<span id="currentTime">0:00</span>
<span id="duration">0:00</span>
</div>

<input id="seek" type="range" min="0" max="100" value="0">

<div>
<button onclick="previous()">⏮</button>
<button onclick="playPause()" id="play">▶ PLAY</button>
<button onclick="next()">⏭</button>
</div>

<p>Volume</p>
<input id="volume" type="range" min="0" max="1" step="0.01" value="0.8">

</div>

<div class="card">

<div class="row">
<h3>🎚 Studio Equalizer</h3>
<button class="secondary" onclick="resetEQ()">RESET</button>
</div>

<button onclick="toggleEQ()" id="eqButton">EQ ON</button>

<p class="small">Frequency control: -6 dB to +6 dB</p>

<div id="bands"></div>

</div>

<div class="card">
<h3>🎵 My Playlist</h3>
<div id="playlist">
<p class="small">Select your music files.</p>
</div>
</div>

<div class="card">
<h3>Audio Information</h3>
<p id="info" class="small">No song selected.</p>
<p class="small">Original audio quality depends on your music file and playback device.</p>
</div>

</div>

<audio id="audio" preload="metadata"></audio>

<script>

const audio=document.getElementById("audio");
const fileInput=document.getElementById("file");

let songs=[];
let current=0;
let audioContext=null;
let source=null;
let filters=[];
let eqEnabled=true;

const frequencies=[
31,62,125,250,500,1000,2000,4000,8000,16000
];

function createAudioEngine(){

 if(audioContext)return true;

 const AC=window.AudioContext||window.webkitAudioContext;

 if(!AC){
  alert("Audio processing is not supported.");
  return false;
 }

 try{

  audioContext=new AC();
  source=audioContext.createMediaElementSource(audio);

  let previous=source;

  frequencies.forEach(freq=>{

   const filter=audioContext.createBiquadFilter();

   filter.type="peaking";
   filter.frequency.value=freq;
   filter.Q.value=1;
   filter.gain.value=0;

   filters.push(filter);

   previous.connect(filter);
   previous=filter;

  });

  previous.connect(audioContext.destination);
  return true;

 }catch(e){

  alert("Audio engine error: "+e.message);
  return false;

 }
}

function createBands(){

 const box=document.getElementById("bands");

 frequencies.forEach((freq,i)=>{

  const div=document.createElement("div");
  div.className="band";

  const label=document.createElement("label");

  const name=document.createElement("span");
  name.textContent=freq>=1000?
  (freq/1000)+" kHz":freq+" Hz";

  const value=document.createElement("span");
  value.textContent="0 dB";
  value.id="value"+i;

  label.append(name,value);

  const slider=document.createElement("input");
  slider.type="range";
  slider.min="-6";
  slider.max="6";
  slider.step="0.5";
  slider.value="0";

  slider.oninput=()=>{

   value.textContent=slider.value+" dB";

   if(audioContext){

    filters[i].gain.setTargetAtTime(
     eqEnabled?Number(slider.value):0,
     audioContext.currentTime,
     0.03
    );

   }

  };

  div.append(label,slider);
  box.append(div);

 });

}

function resetEQ(){

 document.querySelectorAll(".band input")
 .forEach(slider=>{
  slider.value=0;
  slider.dispatchEvent(new Event("input"));
 });

}

function toggleEQ(){

 eqEnabled=!eqEnabled;

 document.getElementById("eqButton").textContent=
 eqEnabled?"EQ ON":"EQ BYPASS";

 filters.forEach((filter,i)=>{

  const slider=document.querySelectorAll(".band input")[i];

  if(audioContext){

   filter.gain.setTargetAtTime(
    eqEnabled?Number(slider.value):0,
    audioContext.currentTime,
    0.03
   );

  }

 });

}

function timeFormat(t){

 if(!Number.isFinite(t))return "0:00";

 return Math.floor(t/60)+":"+
 String(Math.floor(t%60)).padStart(2,"0");

}

fileInput.onchange=()=>{

 songs.forEach(s=>URL.revokeObjectURL(s.url));

 songs=Array.from(fileInput.files).map(file=>({
  file:file,
  url:URL.createObjectURL(file)
 }));

 current=0;
 renderPlaylist();

 if(songs.length)loadSong(0);

};

function renderPlaylist(){

 const box=document.getElementById("playlist");
 box.innerHTML="";

 songs.forEach((song,i)=>{

  const div=document.createElement("div");

  div.className="song"+(i===current?" active":"");
  div.textContent="🎵 "+song.file.name;

  div.onclick=()=>loadSong(i);

  box.append(div);

 });

}

async function loadSong(i){

 if(!songs.length)return;
 if(!createAudioEngine())return;

 current=i;

 audio.src=songs[i].url;

 document.getElementById("title").textContent=
 songs[i].file.name;

 document.getElementById("status").textContent=
 "Loading song...";

 document.getElementById("info").textContent=
 "File: "+songs[i].file.name+
 " | Size: "+(songs[i].file.size/1048576).toFixed(2)+" MB";

 renderPlaylist();

 await audioContext.resume();

 try{

  await audio.play();

  document.getElementById("play").textContent="⏸ PAUSE";
  document.getElementById("status").textContent="Now Playing";

 }catch(e){

  document.getElementById("play").textContent="▶ PLAY";
  document.getElementById("status").textContent="Press Play";

 }

}

async function playPause(){

 if(!songs.length){
  alert("Please select a song first.");
  return;
 }

 if(!createAudioEngine())return;

 await audioContext.resume();

 if(audio.paused){

  try{
   await audio.play();
   document.getElementById("play").textContent="⏸ PAUSE";
  }catch(e){
   alert("Unable to play this audio file.");
  }

 }else{

  audio.pause();
  document.getElementById("play").textContent="▶ PLAY";

 }

}

function next(){

 if(songs.length)loadSong((current+1)%songs.length);

}

function previous(){

 if(songs.length)loadSong((current-1+songs.length)%songs.length);

}

audio.onended=next;

audio.ontimeupdate=()=>{

 document.getElementById("currentTime").textContent=
 timeFormat(audio.currentTime);

 document.getElementById("duration").textContent=
 timeFormat(audio.duration);

 if(Number.isFinite(audio.duration)&&audio.duration>0){

  document.getElementById("seek").value=
  audio.currentTime/audio.duration*100;

 }

};

audio.onloadedmetadata=()=>{

 document.getElementById("duration").textContent=
 timeFormat(audio.duration);

};

audio.onplay=()=>{
 document.getElementById("status").textContent="Now Playing";
 document.getElementById("play").textContent="⏸ PAUSE";
};

audio.onpause=()=>{
 document.getElementById("play").textContent="▶ PLAY";
};

document.getElementById("seek").oninput=e=>{

 if(Number.isFinite(audio.duration)){

  audio.currentTime=audio.duration*Number(e.target.value)/100;

 }

};

document.getElementById("volume").oninput=e=>{

 audio.volume=Number(e.target.value);

};

audio.volume=0.8;

createBands();

</script>

</body>
</html>
