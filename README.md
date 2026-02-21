# visual
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>GEOMETRIC VISUAL ENGINE</title>
<style>
*,*::before,*::after{margin:0;padding:0;box-sizing:border-box;}
html,body{width:100%;height:100%;background:#000;overflow:hidden;overscroll-behavior:none;-webkit-user-select:none;user-select:none;-webkit-touch-callout:none;-webkit-tap-highlight-color:transparent;}
canvas{position:fixed;top:0;left:0;width:100vw;height:100vh;display:block;touch-action:none;}
#hud{position:fixed;top:max(14px,env(safe-area-inset-top,14px));left:50%;transform:translateX(-50%);font:clamp(7px,1.8vw,9px)/1 'Courier New',monospace;letter-spacing:.2em;text-transform:uppercase;color:rgba(255,255,255,.25);pointer-events:none;z-index:20;display:flex;gap:clamp(10px,3vw,20px);align-items:center;white-space:nowrap;}
#hud span{color:rgba(255,255,255,.55);}
#pip{width:5px;height:5px;border-radius:50%;background:rgba(255,255,255,.2);transition:background .03s,box-shadow .03s;flex-shrink:0;}
#pip.on{background:#fff;box-shadow:0 0 8px rgba(255,255,255,.9);}
#modetag{position:fixed;top:max(14px,env(safe-area-inset-top,14px));left:max(14px,env(safe-area-inset-left,14px));font:clamp(7px,1.8vw,9px)/1 'Courier New',monospace;letter-spacing:.2em;text-transform:uppercase;color:rgba(255,255,255,.2);pointer-events:none;z-index:20;}
#audioRow{position:fixed;top:max(10px,env(safe-area-inset-top,10px));right:max(10px,env(safe-area-inset-right,10px));display:flex;gap:5px;align-items:center;z-index:20;}
#fileInput{display:none;}
.abtn{font:clamp(7px,1.8vw,8px)/1 'Courier New',monospace;letter-spacing:.14em;text-transform:uppercase;color:rgba(255,255,255,.35);min-height:36px;padding:0 10px;display:flex;align-items:center;border:1px solid rgba(255,255,255,.12);cursor:pointer;background:rgba(0,0,0,.65);transition:all .15s;-webkit-tap-highlight-color:transparent;}
.abtn:active{color:rgba(255,255,255,.9);border-color:rgba(255,255,255,.4);}
#fileName{font:clamp(6px,1.6vw,8px)/1 'Courier New',monospace;letter-spacing:.1em;text-transform:uppercase;color:rgba(255,255,255,.18);max-width:min(120px,22vw);overflow:hidden;text-overflow:ellipsis;white-space:nowrap;}
#ui{position:fixed;bottom:0;left:0;right:0;display:flex;align-items:stretch;justify-content:center;gap:0;z-index:20;padding-bottom:max(14px,env(safe-area-inset-bottom,14px));padding-left:max(0px,env(safe-area-inset-left,0px));padding-right:max(0px,env(safe-area-inset-right,0px));pointer-events:none;overflow-x:auto;-webkit-overflow-scrolling:touch;scrollbar-width:none;}
#ui::-webkit-scrollbar{display:none;}
.ctrl{font:clamp(7px,1.8vw,9px)/1 'Courier New',monospace;letter-spacing:.14em;text-transform:uppercase;color:rgba(255,255,255,.28);min-height:44px;padding:0 clamp(8px,2vw,16px);display:flex;align-items:center;border:1px solid rgba(255,255,255,.08);border-right:none;cursor:pointer;pointer-events:all;transition:color .12s,background .12s,border-color .12s;background:rgba(0,0,0,.75);white-space:nowrap;flex-shrink:0;-webkit-tap-highlight-color:transparent;}
.ctrl:last-child{border-right:1px solid rgba(255,255,255,.08);}
.ctrl:active{background:rgba(255,255,255,.1);}
.ctrl.active{color:#fff;border-color:rgba(255,255,255,.45);background:rgba(255,255,255,.08);}
#bpmControls{position:fixed;bottom:max(70px,calc(70px + env(safe-area-inset-bottom,0px)));right:max(14px,env(safe-area-inset-right,14px));display:flex;flex-direction:column;gap:4px;z-index:20;}
.bpmBtn{font:11px/1 'Courier New',monospace;color:rgba(255,255,255,.3);width:36px;height:36px;display:flex;align-items:center;justify-content:center;border:1px solid rgba(255,255,255,.08);background:rgba(0,0,0,.7);cursor:pointer;-webkit-tap-highlight-color:transparent;transition:all .1s;}
.bpmBtn:active{color:#fff;border-color:rgba(255,255,255,.4);background:rgba(255,255,255,.1);}
#swipeHint{position:fixed;bottom:max(70px,calc(70px + env(safe-area-inset-bottom,0px)));left:50%;transform:translateX(-50%);font:8px/1 'Courier New',monospace;letter-spacing:.15em;text-transform:uppercase;color:rgba(255,255,255,.15);pointer-events:none;z-index:20;transition:opacity .5s;}
#keys{position:fixed;bottom:max(70px,calc(70px + env(safe-area-inset-bottom,0px)));right:max(14px,env(safe-area-inset-right,14px));font:8px/2 'Courier New',monospace;letter-spacing:.12em;text-transform:uppercase;color:rgba(255,255,255,.12);text-align:right;pointer-events:none;z-index:20;}
@media(hover:none){#keys{display:none;}#bpmControls{display:flex;}}
@media(hover:hover){#bpmControls{display:none;}}
</style>
</head>
<body>
<canvas id="c"></canvas>
<div id="hud">
  <div id="pip"></div>
  <div>BPM <span id="bpmDisplay">124</span></div>
  <div>BEAT <span id="beatNum">1</span>/4</div>
  <div>PHRASE <span id="phraseNum">1</span></div>
</div>
<div id="modetag">TUNNEL</div>
<div id="audioRow">
  <input type="file" id="fileInput" accept="audio/*">
  <div class="abtn" onclick="document.getElementById('fileInput').click()">LOAD</div>
  <div class="abtn" id="playPauseBtn" onclick="toggleAudio()" style="display:none">PLAY</div>
  <div id="fileName">SIM BPM</div>
</div>
<div id="ui">
  <div class="ctrl active" data-mode="0">1 TUNNEL</div>
  <div class="ctrl" data-mode="1">2 GRID</div>
  <div class="ctrl" data-mode="2">3 MANDALA</div>
  <div class="ctrl" data-mode="3">4 HEX</div>
  <div class="ctrl" data-mode="4">5 MIRROR</div>
  <div class="ctrl" data-mode="5">6 STROBE</div>
</div>
<div id="bpmControls">
  <div class="bpmBtn" id="bpmUp">+</div>
  <div class="bpmBtn" id="bpmDown">−</div>
</div>
<div id="swipeHint">SWIPE ← → TO CHANGE MODE</div>
<div id="keys">1–6 mode<br>←→ bpm<br>space pause<br>a auto-cycle</div>

<script>
const cv = document.getElementById('c');
const ctx = cv.getContext('2d');
const W = 1920, H = 1080;
cv.width = W; cv.height = H;
const CX = W/2, CY = H/2;

const HUE_CYCLE = [0,15,340,320,355,10,330,0];
let globalHue = 0;
let C1,C2,C3,C1a,C2a,C3a;

function updateColours() {
  globalHue = (HUE_CYCLE[phraseCount % HUE_CYCLE.length] + tick * 0.05) % 360;
  const h1 = globalHue;
  const h2 = (h1 + 38) % 360;
  const sat = 92 + smoothBass * 8;
  const lit = 44 + smoothBeat * 22;
  C1  = `hsl(${h1},${sat}%,${lit}%)`;
  C2  = `hsl(${h2},${sat}%,${lit+10}%)`;
  C3  = `hsl(${h1},25%,${88 + smoothBeat*12}%)`;
  C1a = `hsla(${h1},${sat}%,${lit}%,`;
  C2a = `hsla(${h2},${sat}%,${lit+10}%,`;
  C3a = `hsla(${h1},40%,90%,`;
}

let bpm = 124;
let beatCount = 0, barCount = 0, phraseCount = 0;
let eBass = 0, eMid = 0, eHigh = 0, eFull = 0;
let beatFlash = 0, barFlash = 0, phraseFlash = 0;
let nextBeatTime = performance.now();
let paused = false;
let beatRotStep = 0;
let autoCycle = false;
let phraseMod = 0;

let actx, analyser, audioSrc, audioBuffer;
let audioLoaded = false, audioPlaying = false;
let fftData, waveData;

let mode = 0;
const MODE_NAMES = ['TUNNEL','GRID','MANDALA','HEX','MIRROR','STROBE GRID'];
const N_MODES = 6;
let tick = 0;

let smoothBass = 0, smoothMid = 0, smoothHigh = 0;
let smoothBeat = 0, smoothScale = 1;
let tunnelZ = 0, gridRotation = 0, hexPhase = 0;
let mandalaRot = 0, mirrorPhase = 0, strobePhase = 0;

function tickClock(now) {
  if (paused) return;
  while (now >= nextBeatTime) {
    fireBeat();
    nextBeatTime += (60000 / bpm);
  }
  const msInBeat = (now - (nextBeatTime - 60000/bpm));
  const beatPhaseN = msInBeat / (60000/bpm);
  const beatInBar = beatCount % 4;
  const kick  = beatInBar===0||beatInBar===2 ? 1 : 0;
  const snare = beatInBar===1||beatInBar===3 ? 1 : 0;
  const decay = Math.exp(-beatPhaseN * 5);
  eBass  = kick  * decay * 0.85 + 0.05;
  eMid   = snare * decay * 0.65 + 0.04;
  eHigh  = (0.15 + 0.1*Math.sin(tick*0.18)) * (1 - beatPhaseN*0.5);
  eFull  = (eBass + eMid + eHigh) / 3;
  if (audioLoaded && audioPlaying && analyser) {
    analyser.getByteFrequencyData(fftData);
    const binHz = actx.sampleRate / 2048;
    eBass  = bandAvg(fftData,  20,   200, binHz) / 255;
    eMid   = bandAvg(fftData, 200,  4000, binHz) / 255;
    eHigh  = bandAvg(fftData,4000, 16000, binHz) / 255;
    eFull  = bandAvg(fftData,  20, 20000, binHz) / 255;
  }
}

function fireBeat() {
  beatCount++;
  beatFlash  = 1.0;
  smoothScale = 1.12;
  const b = beatCount % 4;
  if (b === 0) {
    barCount++;
    barFlash = 1.0;
    beatRotStep += Math.PI / 8;
    const bar = barCount % 8;
    if (bar === 0) {
      phraseCount++;
      phraseFlash = 1.0;
      phraseMod++;
      if (autoCycle) setMode(phraseMod % N_MODES);
    }
  }
  updateHUD();
}

function updateHUD() {
  document.getElementById('bpmDisplay').textContent = bpm;
  document.getElementById('beatNum').textContent = (beatCount % 4) + 1;
  document.getElementById('phraseNum').textContent = phraseCount + 1;
  const pip = document.getElementById('pip');
  pip.classList.add('on');
  setTimeout(() => pip.classList.remove('on'), 80);
}

// ── Drawing primitives ──────────────────────────────────────────
function polygon(cx,cy,r,sides,rotation=0,stroke='#fff',lw=1) {
  ctx.beginPath();
  for (let i=0;i<sides;i++) {
    const a = rotation + (Math.PI*2/sides)*i - Math.PI/2;
    i===0 ? ctx.moveTo(cx+Math.cos(a)*r, cy+Math.sin(a)*r)
           : ctx.lineTo(cx+Math.cos(a)*r, cy+Math.sin(a)*r);
  }
  ctx.closePath();
  ctx.strokeStyle = stroke; ctx.lineWidth = lw; ctx.stroke();
}
function rect(cx,cy,w,h,rotation=0,stroke='#fff',lw=1) {
  ctx.save(); ctx.translate(cx,cy); ctx.rotate(rotation);
  ctx.strokeStyle=stroke; ctx.lineWidth=lw; ctx.strokeRect(-w/2,-h/2,w,h);
  ctx.restore();
}
function line(x0,y0,x1,y1,stroke='#fff',lw=0.5) {
  ctx.beginPath(); ctx.moveTo(x0,y0); ctx.lineTo(x1,y1);
  ctx.strokeStyle=stroke; ctx.lineWidth=lw; ctx.stroke();
}
function circle(cx,cy,r,stroke='#fff',lw=1) {
  ctx.beginPath(); ctx.arc(cx,cy,r,0,Math.PI*2);
  ctx.strokeStyle=stroke; ctx.lineWidth=lw; ctx.stroke();
}
function hexagon(cx,cy,r,stroke='#fff',lw=1,rotation=0) {
  polygon(cx,cy,r,6,rotation,stroke,lw);
}

// ── Mode 0: Tunnel ──────────────────────────────────────────────
const TUNNEL_LAYERS = 22;
function modeTunnel() {
  const t = tick * 0.014;
  tunnelZ = (tunnelZ + 0.007 + smoothBass*0.012) % 1;
  const vx = CX + Math.sin(t*0.14)*90 + Math.sin(t*0.31)*40;
  const vy = CY + Math.cos(t*0.09)*55 + Math.cos(t*0.23)*25;
  const rot = gridRotation*1.4 + t*0.008;
  for (let i=0;i<TUNNEL_LAYERS;i++) {
    const z = ((i/TUNNEL_LAYERS)+tunnelZ)%1;
    const sz = (1-z)*(W*0.78)+8;
    const lrot = rot + z*(Math.PI/3);
    const alpha = 0.06+(1-z)*0.70;
    const isNear = z < (3/TUNNEL_LAYERS);
    let stroke;
    if (isNear && beatFlash>0.3) stroke = C1;
    else if (z<0.4) stroke = C1a+(alpha*0.9)+')';
    else stroke = C2a+(alpha*0.5)+')';
    const lw = isNear ? 2.5 : 0.7+(1-z)*1.2;
    const px = vx+(CX-vx)*z, py = vy+(CY-vy)*z;
    rect(px,py,sz,sz*(H/W),lrot,stroke,lw);
  }
  for (let c=0;c<4;c++) {
    const angle = gridRotation+(Math.PI*2/4)*c+Math.PI/4;
    for (let i=0;i<TUNNEL_LAYERS-1;i++) {
      const z0 = ((i/TUNNEL_LAYERS)+tunnelZ)%1;
      const z1 = (((i+1)/TUNNEL_LAYERS)+tunnelZ)%1;
      if (Math.abs(z0-z1)>0.5) continue;
      const s0=(1-z0)*W*0.78*0.5, s1=(1-z1)*W*0.78*0.5;
      const p0x=CX+Math.cos(angle+z0*(Math.PI/3))*s0*(W/H*0.56);
      const p0y=CY+Math.sin(angle+z0*(Math.PI/3))*s0*0.56;
      const p1x=CX+Math.cos(angle+z1*(Math.PI/3))*s1*(W/H*0.56);
      const p1y=CY+Math.sin(angle+z1*(Math.PI/3))*s1*0.56;
      line(p0x,p0y,p1x,p1y, C2a+(0.06+(1-z0)*0.22)+')', 0.7);
    }
  }
  if (beatFlash>0.05) {
    rect(CX,CY,W*0.72,H*0.72,gridRotation, C1a+(beatFlash*0.8)+')', beatFlash*4);
    rect(CX,CY,W*0.88,H*0.88,gridRotation*0.5, C2a+(beatFlash*0.4)+')', beatFlash*2);
  }
  if (barFlash>0.1) {
    const len=W*0.55;
    for (let i=0;i<4;i++) {
      const a=gridRotation+(Math.PI/4)*i;
      line(CX+Math.cos(a)*20,CY+Math.sin(a)*20, CX+Math.cos(a)*len,CY+Math.sin(a)*len, C1a+(barFlash*0.7)+')', barFlash*3);
    }
  }
}

// ── Mode 1: Grid ────────────────────────────────────────────────
function modeGrid() {
  const rot  = gridRotation*0.5;
  const rot2 = -gridRotation*0.3+tick*0.0008;
  const cw=W/14, ch=H/8, ext=400;
  ctx.save(); ctx.translate(CX,CY); ctx.rotate(rot); ctx.translate(-CX,-CY);
  for (let x=-ext;x<W+ext;x+=cw) {
    const d=Math.abs(x-CX)/(W/2+ext);
    line(x,-ext,x,H+ext, C1a+(0.06+(1-d)*0.20+smoothBeat*0.10)+')', 0.7);
  }
  for (let y=-ext;y<H+ext;y+=ch) {
    const d=Math.abs(y-CY)/(H/2+ext);
    line(-ext,y,W+ext,y, C1a+(0.06+(1-d)*0.20+smoothBeat*0.10)+')', 0.7);
  }
  ctx.restore();
  ctx.save(); ctx.translate(CX,CY); ctx.rotate(rot2); ctx.translate(-CX,-CY);
  for (let x=-ext;x<W+ext;x+=cw*2) line(x,-ext,x,H+ext, C2a+0.06+')', 0.4);
  for (let y=-ext;y<H+ext;y+=ch*2) line(-ext,y,W+ext,y, C2a+0.06+')', 0.4);
  ctx.restore();
  for (let stream=0;stream<3;stream++) {
    const offset=stream/3, speed=0.008+stream*0.003+smoothBass*0.006;
    for (let b=0;b<4;b++) {
      const p=((tick*speed+b/4+offset)%1);
      const sz=p*W*1.4;
      const a=(1-p)*0.22*(1+smoothBeat*1.5);
      const col=stream===0?C1a:stream===1?C2a:C3a;
      rect(CX,CY,sz,sz*(H/W),rot*(1+stream*0.3), col+a+')', 1.2);
    }
  }
  if (barFlash>0.05) {
    for (let i=0;i<12;i++) {
      const a=(Math.PI*2/12)*i+gridRotation;
      line(CX,CY, CX+Math.cos(a)*W*0.6,CY+Math.sin(a)*H*0.6, C1a+(barFlash*0.5)+')', barFlash*2.5);
    }
  }
  if (phraseFlash>0.01) {
    const len=W*0.48*phraseFlash;
    line(CX-len,CY,CX+len,CY, C1a+(phraseFlash*0.9)+')', 2);
    line(CX,CY-len*0.56,CX,CY+len*0.56, C2a+(phraseFlash*0.9)+')', 2);
  }
  if (beatFlash>0.2) {
    circle(CX,CY, 4+beatFlash*20, C1a+beatFlash+')', beatFlash*3);
    circle(CX,CY, 4+beatFlash*40, C2a+(beatFlash*0.4)+')', beatFlash*1.5);
  }
}

// ── Mode 2: Mandala ─────────────────────────────────────────────
const MANDALA_RINGS=14;
function modeMandala() {
  const foldBase=6+(phraseCount%4)*2;
  mandalaRot+=0.0022+smoothMid*0.004+smoothBass*0.003;
  const beatRing=beatCount%MANDALA_RINGS;
  for (let r=MANDALA_RINGS;r>=1;r--) {
    const progress=r/MANDALA_RINGS;
    const baseR=r*42+smoothBass*40*(1-progress*0.4);
    const rotDir=r%2===0?1:-1.4;
    const rot=mandalaRot*rotDir+gridRotation*0.15;
    const sides=foldBase+(r%3)*(foldBase/3|0);
    const isBeat=(r===(beatRing+1)||r===(beatRing+2));
    const alpha=0.08+progress*0.28+(isBeat?smoothBeat*0.65:0);
    const lw=0.5+progress*1.0+(isBeat?beatFlash*2.5:0);
    let stroke;
    if (isBeat&&beatFlash>0.3) stroke='#ffffff';
    else if (progress>0.6) stroke=C1a+alpha+')';
    else stroke=C2a+alpha+')';
    polygon(CX,CY,baseR,sides,rot,stroke,lw);
    if (r>1) {
      const innerR=(r-1)*42;
      const spokeCol=r%2===0?C1a:C2a;
      for (let s=0;s<foldBase;s++) {
        const a=rot+(Math.PI*2/foldBase)*s;
        line(CX+Math.cos(a)*innerR,CY+Math.sin(a)*innerR, CX+Math.cos(a)*baseR,CY+Math.sin(a)*baseR, spokeCol+(alpha*0.35)+')', 0.5);
      }
    }
  }
  circle(CX,CY,14+smoothBass*28, C1a+(0.6+smoothBeat*0.4)+')', 2.5);
  circle(CX,CY,5,'#ffffff',1.5);
  if (barFlash>0.05) {
    circle(CX,CY,30+barFlash*280, C2a+(barFlash*0.6)+')', barFlash*3);
    circle(CX,CY,30+barFlash*180, C1a+(barFlash*0.4)+')', barFlash*2);
  }
}

// ── Mode 3: Hex ─────────────────────────────────────────────────
const HEX_SIZE=72;
const HEX_W=HEX_SIZE*Math.sqrt(3);
const HEX_H=HEX_SIZE*2;
const hexGrid=[];
(function buildHexGrid(){
  const cols=Math.ceil(W/HEX_W)+4, rows=Math.ceil(H/(HEX_H*0.75))+4;
  for (let r=-2;r<rows;r++) for (let c=-2;c<cols;c++) {
    const x=c*HEX_W+(r%2===0?0:HEX_W/2), y=r*HEX_H*0.75;
    const dist=Math.hypot(x-CX,y-CY)/Math.min(W,H)*2;
    hexGrid.push({x,y,dist});
  }
})();

function modeHex() {
  hexPhase+=0.010+smoothBass*0.014;
  const hexPhase2=hexPhase*0.6;
  const slowRot=tick*0.00015+gridRotation*0.04;
  ctx.save(); ctx.translate(CX,CY); ctx.rotate(slowRot); ctx.translate(-CX,-CY);
  for (const h of hexGrid) {
    const r1=Math.sin(h.dist*Math.PI*3.5-hexPhase*Math.PI*2);
    const r2=Math.sin(h.dist*Math.PI*2.0+hexPhase2*Math.PI*2);
    const v=((r1+r2)/2+1)*0.5;
    const distAlpha=Math.max(0,1-h.dist*0.9);
    const alpha=distAlpha*(0.04+v*0.22)+smoothBeat*v*0.18;
    const isInner=h.dist<0.3;
    const isHot=v>0.82&&isInner&&beatFlash>0.25;
    if (isHot) {
      ctx.beginPath();
      for (let s=0;s<6;s++) {
        const a=Math.PI/6+(Math.PI/3)*s;
        s===0 ? ctx.moveTo(h.x+Math.cos(a)*(HEX_SIZE-3),h.y+Math.sin(a)*(HEX_SIZE-3))
              : ctx.lineTo(h.x+Math.cos(a)*(HEX_SIZE-3),h.y+Math.sin(a)*(HEX_SIZE-3));
      }
      ctx.closePath();
      ctx.fillStyle=C1a+(beatFlash*0.55)+')'; ctx.fill();
      ctx.strokeStyle=C2a+(beatFlash*0.8)+')'; ctx.lineWidth=1.5; ctx.stroke();
    } else {
      const stroke=h.dist<0.5?C1a+alpha+')':C2a+(alpha*0.6)+')';
      hexagon(h.x,h.y,HEX_SIZE-2,stroke,isInner?1.0:0.5,Math.PI/6);
    }
  }
  ctx.restore();
  if (beatFlash>0.04) {
    circle(CX,CY,(1-beatFlash)*W*0.65, C1a+(beatFlash*0.7)+')', beatFlash*2.5);
    circle(CX,CY,(1-beatFlash)*W*0.45, C2a+(beatFlash*0.5)+')', beatFlash*1.5);
  }
}

// ── Mode 4: Mirror ──────────────────────────────────────────────
function modeMirror() {
  mirrorPhase+=0.012+smoothMid*0.010+smoothBass*0.008;
  const FOLDS=6+(phraseCount%4)*2;
  for (let fold=0;fold<FOLDS;fold++) {
    ctx.save(); ctx.translate(CX,CY);
    ctx.rotate((Math.PI*2/FOLDS)*fold+gridRotation*0.12+mirrorPhase*0.04);
    if (fold%2===1) ctx.scale(1,-1);
    const t=mirrorPhase, nLines=12;
    for (let i=0;i<nLines;i++) {
      const a=(Math.PI/FOLDS)*(i/nLines);
      const r0=30+smoothBass*40;
      const r1=100+smoothBass*240+Math.sin(t*1.8+i*0.7)*60;
      const alpha=0.10+(i/nLines)*0.22+smoothBeat*0.20;
      const col=i%2===0?C1a:C2a;
      line(Math.cos(a)*r0,Math.sin(a)*r0, Math.cos(a)*r1,Math.sin(a)*r1, col+alpha+')', 1.0);
    }
    const arcR=70+smoothMid*140+Math.sin(t*0.9)*30;
    const arcA=Math.PI/FOLDS*(0.25+smoothMid*0.5);
    ctx.beginPath(); ctx.arc(0,0,arcR,0,arcA);
    ctx.strokeStyle=C1a+(0.18+smoothBeat*0.28)+')'; ctx.lineWidth=1.5; ctx.stroke();
    ctx.beginPath(); ctx.arc(0,0,arcR*0.55,0,arcA*1.2);
    ctx.strokeStyle=C2a+(0.22+smoothBass*0.18)+')'; ctx.lineWidth=1.0; ctx.stroke();
    ctx.beginPath(); ctx.arc(0,0,arcR*0.25,0,Math.PI/FOLDS);
    ctx.strokeStyle=C3a+'0.30)'; ctx.lineWidth=0.7; ctx.stroke();
    if (beatFlash>0.15) {
      const bLen=50+smoothBass*160;
      line(15,15,bLen,bLen*(H/W), C1a+(beatFlash*0.9)+')', beatFlash*2.5);
      line(15,15,bLen*0.6,bLen*0.6*(H/W), C2a+(beatFlash*0.6)+')', beatFlash*1.5);
    }
    ctx.restore();
  }
  circle(CX,CY,6+smoothBass*10,C1,2);
  circle(CX,CY,3,'#ffffff',1);
  if (barFlash>0.08) {
    circle(CX,CY,6+barFlash*60, C1a+(barFlash*0.7)+')', barFlash*3);
    circle(CX,CY,6+barFlash*35, C2a+(barFlash*0.5)+')', barFlash*2);
  }
}

// ── Mode 5: Strobe Grid ─────────────────────────────────────────
const SG_COLS=24,SG_ROWS=14;
const SG_CW=W/SG_COLS,SG_CH=H/SG_ROWS,SG_PAD=5;
function modeStrobeGrid() {
  strobePhase+=0.020+smoothMid*0.018+smoothBass*0.012;
  const freqStep=1+(barCount%4)*0.6;
  for (let r=0;r<SG_ROWS;r++) for (let c=0;c<SG_COLS;c++) {
    const x=c*SG_CW, y=r*SG_CH;
    const nx=(c/SG_COLS)*2-1, ny=(r/SG_ROWS)*2-1;
    const wave1=Math.sin(nx*Math.PI*freqStep*3.5+strobePhase*1.5);
    const wave2=Math.sin(ny*Math.PI*freqStep*2.5-strobePhase*1.1);
    const radial=Math.sin(Math.hypot(nx,ny)*Math.PI*freqStep*3-strobePhase*2.2);
    const val=((wave1+wave2+radial)/3+1)*0.5;
    const bright=val*(0.09+smoothBass*0.22)+beatFlash*0.30;
    const alpha=Math.max(0,Math.min(1,bright));
    if (val>0.80&&beatFlash>0.4) ctx.fillStyle=C1a+(alpha*0.95)+')';
    else if (val>0.55) ctx.fillStyle=C2a+(alpha*0.75)+')';
    else ctx.fillStyle=`hsla(${globalHue},60%,${10+val*15}%,${alpha})`;
    ctx.fillRect(x+SG_PAD/2,y+SG_PAD/2,SG_CW-SG_PAD,SG_CH-SG_PAD);
  }
  if (phraseFlash>0.04) {
    ctx.strokeStyle=C1a+(phraseFlash*0.8)+')';
    ctx.lineWidth=phraseFlash*3;
    ctx.strokeRect(0,0,W,H);
  }
  if (barFlash>0.1) {
    for (let i=0;i<6;i++) {
      const y=((barFlash*1.5+i/6)%1)*H;
      ctx.fillStyle=C2a+(barFlash*0.25)+')';
      ctx.fillRect(0,y,W,SG_CH*0.4);
    }
  }
}

// ── Background & Vignette ───────────────────────────────────────
function drawBackground() {
  const trailAlpha=mode===5?0.60:mode===1?0.10:0.07;
  ctx.globalAlpha=trailAlpha;
  ctx.fillStyle=`hsl(${globalHue},40%,2%)`;
  ctx.fillRect(0,0,W,H);
  ctx.globalAlpha=1;
}
function drawVignette() {
  const g=ctx.createRadialGradient(CX,CY,H*0.22,CX,CY,W*0.72);
  g.addColorStop(0,'rgba(0,0,0,0)');
  g.addColorStop(0.7,`hsla(${globalHue},60%,3%,0.3)`);
  g.addColorStop(1,`hsla(${globalHue},70%,2%,0.75)`);
  ctx.fillStyle=g; ctx.fillRect(0,0,W,H);
  if (beatFlash>0.6) {
    ctx.globalAlpha=(beatFlash-0.6)*0.35;
    ctx.fillStyle=C1; ctx.fillRect(0,0,W,H);
    ctx.globalAlpha=1;
  }
}

// ── Render loop ─────────────────────────────────────────────────
function render(now) {
  if (!paused) {
    tick++;
    tickClock(now);
    updateColours();
    smoothBass  = lerp(smoothBass,  eBass,  0.14);
    smoothMid   = lerp(smoothMid,   eMid,   0.11);
    smoothHigh  = lerp(smoothHigh,  eHigh,  0.16);
    smoothBeat  = lerp(smoothBeat,  beatFlash, 0.20);
    smoothScale = lerp(smoothScale, 1.0, 0.10);
    beatFlash   = Math.max(0, beatFlash   - 0.055);
    barFlash    = Math.max(0, barFlash    - 0.032);
    phraseFlash = Math.max(0, phraseFlash - 0.018);
    gridRotation = lerp(gridRotation, beatRotStep, 0.07);
    drawBackground();
    ctx.save();
    switch(mode) {
      case 0: modeTunnel();     break;
      case 1: modeGrid();       break;
      case 2: modeMandala();    break;
      case 3: modeHex();        break;
      case 4: modeMirror();     break;
      case 5: modeStrobeGrid(); break;
    }
    ctx.restore();
    drawVignette();
  }
  requestAnimationFrame(render);
}

// ── Mode switching ──────────────────────────────────────────────
function setMode(m) {
  mode = ((m%N_MODES)+N_MODES)%N_MODES;
  document.querySelectorAll('.ctrl').forEach((el,i) => el.classList.toggle('active',i===mode));
  document.getElementById('modetag').textContent = autoCycle ? MODE_NAMES[mode]+' [AUTO]' : MODE_NAMES[mode];
}
document.querySelectorAll('.ctrl').forEach(el => {
  el.addEventListener('click', () => setMode(parseInt(el.dataset.mode)));
});

// ── Audio ───────────────────────────────────────────────────────
document.getElementById('fileInput').addEventListener('change', async e => {
  const file = e.target.files[0]; if (!file) return;
  if (!actx) {
    actx = new (window.AudioContext||window.webkitAudioContext)();
    analyser = actx.createAnalyser();
    analyser.fftSize=2048; analyser.smoothingTimeConstant=0.80;
    analyser.connect(actx.destination);
    fftData=new Uint8Array(analyser.frequencyBinCount);
    waveData=new Uint8Array(analyser.fftSize);
  }
  const buf = await file.arrayBuffer();
  audioBuffer = await actx.decodeAudioData(buf);
  audioLoaded = true;
  document.getElementById('fileName').textContent = file.name;
  document.getElementById('playPauseBtn').style.display='';
  document.getElementById('playPauseBtn').textContent='PLAY';
});

let audioOffset=0, audioStart=0;
function toggleAudio() {
  if (!audioLoaded) return;
  if (actx.state==='suspended') actx.resume();
  if (audioPlaying) {
    audioOffset += actx.currentTime-audioStart;
    audioSrc.stop(); audioPlaying=false;
    document.getElementById('playPauseBtn').textContent='PLAY';
  } else {
    audioSrc=actx.createBufferSource();
    audioSrc.buffer=audioBuffer; audioSrc.loop=true;
    audioSrc.connect(analyser);
    audioSrc.start(0,audioOffset%audioBuffer.duration);
    audioStart=actx.currentTime; audioPlaying=true;
    document.getElementById('playPauseBtn').textContent='PAUSE';
  }
}

// ── Keyboard ────────────────────────────────────────────────────
document.addEventListener('keydown', e => {
  if(e.key==='1') setMode(0); if(e.key==='2') setMode(1);
  if(e.key==='3') setMode(2); if(e.key==='4') setMode(3);
  if(e.key==='5') setMode(4); if(e.key==='6') setMode(5);
  if(e.key==='ArrowRight') nudgeBpm(1);  if(e.key==='ArrowLeft')  nudgeBpm(-1);
  if(e.key==='ArrowUp')    nudgeBpm(5);  if(e.key==='ArrowDown')  nudgeBpm(-5);
  if(e.code==='Space') {
    e.preventDefault();
    if(audioLoaded) toggleAudio(); else paused=!paused;
  }
  if(e.key==='a'||e.key==='A') toggleAutoCycle();
});
function nudgeBpm(delta) {
  bpm=Math.max(80,Math.min(180,bpm+delta));
  document.getElementById('bpmDisplay').textContent=bpm;
}
function toggleAutoCycle() {
  autoCycle=!autoCycle;
  document.getElementById('modetag').textContent=autoCycle?MODE_NAMES[mode]+' [AUTO]':MODE_NAMES[mode];
}

// ── BPM buttons (touch) ─────────────────────────────────────────
document.getElementById('bpmUp').addEventListener('click',()=>nudgeBpm(2));
document.getElementById('bpmDown').addEventListener('click',()=>nudgeBpm(-2));
let bpmInterval;
function startBpmHold(delta){nudgeBpm(delta);bpmInterval=setInterval(()=>nudgeBpm(delta),120);}
function stopBpmHold(){clearInterval(bpmInterval);}
['mousedown','touchstart'].forEach(ev=>{
  document.getElementById('bpmUp').addEventListener(ev,e=>{e.preventDefault();startBpmHold(2);});
  document.getElementById('bpmDown').addEventListener(ev,e=>{e.preventDefault();startBpmHold(-2);});
});
['mouseup','mouseleave','touchend','touchcancel'].forEach(ev=>{
  document.getElementById('bpmUp').addEventListener(ev,stopBpmHold);
  document.getElementById('bpmDown').addEventListener(ev,stopBpmHold);
});

// ── Touch swipe ─────────────────────────────────────────────────
let touchStartX=0,touchStartY=0,touchStartT=0;
const SWIPE_THRESHOLD=50,TAP_THRESHOLD=12,SWIPE_MAX_T=400;
const swipeHint=document.getElementById('swipeHint');
let swipeHintShown=false;
cv.addEventListener('touchstart',e=>{
  const t=e.touches[0];touchStartX=t.clientX;touchStartY=t.clientY;touchStartT=Date.now();
},{passive:true});
cv.addEventListener('touchend',e=>{
  const t=e.changedTouches[0];
  const dx=t.clientX-touchStartX, dy=t.clientY-touchStartY, dt=Date.now()-touchStartT;
  const adx=Math.abs(dx),ady=Math.abs(dy);
  if(dt>SWIPE_MAX_T) return;
  if(adx<TAP_THRESHOLD&&ady<TAP_THRESHOLD){
    if(audioLoaded) toggleAudio(); else paused=!paused; return;
  }
  if(adx>SWIPE_THRESHOLD&&adx>ady*1.5){
    if(dx<0) setMode(mode+1); else setMode(mode-1+N_MODES);
    if(!swipeHintShown){swipeHintShown=true;swipeHint.style.opacity='0';}
  }
},{passive:true});

if(window.matchMedia('(hover:none)').matches){
  setTimeout(()=>{swipeHint.style.opacity='0';swipeHintShown=true;},4000);
} else { swipeHint.style.display='none'; }

// ── Utilities ───────────────────────────────────────────────────
function lerp(a,b,t){return a+(b-a)*Math.max(0,Math.min(1,t));}
function bandAvg(arr,loHz,hiHz,binHz){
  const lo=Math.floor(loHz/binHz),hi=Math.min(Math.floor(hiHz/binHz),arr.length-1);
  if(hi<=lo) return 0;
  let s=0; for(let i=lo;i<=hi;i++) s+=arr[i]; return s/(hi-lo+1);
}
function fixViewport(){document.documentElement.style.setProperty('--vh',window.innerHeight*0.01+'px');}
fixViewport();
window.addEventListener('resize',fixViewport);
window.addEventListener('orientationchange',()=>setTimeout(fixViewport,300));

nextBeatTime=performance.now()+200;
requestAnimationFrame(render);
</script>
</body>
</html>
