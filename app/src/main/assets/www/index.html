<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<title>GTA Brazilian</title>
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no, viewport-fit=cover">
<style>
:root{color-scheme:dark;--fg:#fff;--accent:#2ee66b;--bg:#12081f}
html,body{margin:0;height:100%;background:var(--bg);overflow:hidden;font-family:system-ui,sans-serif;color:var(--fg)}
canvas#c{display:block;width:100%;height:100%}
#hud{position:fixed;inset:0;pointer-events:none;padding:env(safe-area-inset-top,0) 0 env(safe-area-inset-bottom,0)}
#map{position:absolute;left:16px;bottom:16px;width:160px;height:160px;border-radius:50%;border:3px solid var(--accent);box-shadow:0 0 18px var(--accent);background:#0006}
#spd{position:absolute;right:20px;bottom:20px;font-size:44px;font-weight:800;text-shadow:0 0 12px var(--accent);text-align:right}
#spd small{font-size:14px;display:block;opacity:.8}
#ttl{position:absolute;top:16px;left:20px;font-weight:800;letter-spacing:4px;font-size:20px;text-shadow:0 0 12px var(--accent)}
#help{position:absolute;top:16px;right:20px;font-size:13px;line-height:1.6;text-align:right;background:#0007;padding:8px 12px;border-radius:8px}
#msg{position:absolute;top:45%;width:100%;text-align:center;font-size:22px;text-shadow:0 0 10px #000}
#tc{position:fixed;inset:0;display:none;pointer-events:none;user-select:none;-webkit-user-select:none;touch-action:none}
.tb{position:absolute;pointer-events:auto;width:72px;height:72px;border-radius:50%;background:#0008;border:2px solid var(--accent);color:#fff;font-weight:800;font-size:15px;display:flex;align-items:center;justify-content:center;touch-action:none}
.tb:active{background:var(--accent)}
body.touch #tc{display:block}body.touch #help{display:none}
#stats{position:absolute;top:48px;left:20px;font-weight:700;text-shadow:0 0 8px #000}#money{font-size:24px;color:#7dff9b}#stars{color:#ffd23f;font-size:22px;letter-spacing:3px}
#hpb{width:170px;height:10px;background:#0008;border:1px solid #fff6;border-radius:6px;margin:6px 0;overflow:hidden}#hpf{display:block;height:100%;background:#ff4a5a;width:100%}#mis{font-size:14px;max-width:260px}
#dmg{position:fixed;inset:0;pointer-events:none;background:radial-gradient(transparent 40%,#f00);opacity:0}
#vig{position:fixed;inset:0;pointer-events:none;background:radial-gradient(ellipse at center,transparent 55%,#0008 100%)}#clk{font-size:13px;opacity:.85}
#qb{position:absolute;top:14px;left:50%;transform:translateX(-50%);pointer-events:auto;padding:6px 12px;background:#0007;border:1px solid var(--accent);border-radius:14px;font-size:12px;font-weight:700}
</style>
</head>
<body>
<canvas id="c"></canvas>
<div id="tc">
<div class="tb" data-k="KeyA" style="left:20px;bottom:200px;width:84px;height:84px">◀</div>
<div class="tb" data-k="KeyD" style="left:120px;bottom:200px;width:84px;height:84px">▶</div>
<div class="tb" data-k="KeyW" style="right:20px;bottom:110px;width:96px;height:96px">GAS</div>
<div class="tb" data-k="KeyS" style="right:130px;bottom:90px">RÉ</div>
<div class="tb" data-k="Space" style="right:130px;bottom:175px">FREIO</div>
<div class="tb" data-k="KeyF" style="right:20px;bottom:230px">F</div>
<div class="tb" data-k="KeyC" style="right:20px;bottom:315px;width:56px;height:56px">CAM</div>
<div class="tb" data-k="KeyJ" style="right:210px;bottom:215px;width:64px;height:64px">TIRO</div>
<div class="tb" data-k="ShiftLeft" style="right:210px;bottom:130px;width:56px;height:56px">RUN</div>
</div>
<script>
onerror=(m,u,l)=>{const g=document.getElementById('msg');g.style.color='#f66';g.textContent='Erro: '+m+' (linha '+l+')'};
if(matchMedia('(pointer:coarse)').matches||'ontouchstart' in window)document.body.classList.add('touch');
document.querySelectorAll('.tb').forEach(b=>{const k=b.dataset.k;
const on=e=>{e.preventDefault();window.__press(k,1)},off=e=>{e.preventDefault();window.__press(k,0)};
b.addEventListener('pointerdown',on);b.addEventListener('pointerup',off);b.addEventListener('pointercancel',off);b.addEventListener('pointerleave',off)});
</script>

<div id="hud">
<div id="ttl">GTA BRAZILIAN</div>
<div id="stats"><div id="money">$0</div><div id="stars"></div><div id="hpb"><i id="hpf"></i></div><div id="mis"></div><div id="clk"></div></div>
<div id="dmg"></div><div id="vig"></div><div id="qb">GRÁFICOS: ALTO</div>
<div id="help">W/S acelera · A/D vira · Espaço freio<br>F entra/sai/rouba carro · J atira · Shift corre<br>C troca câmera</div>
<canvas id="map" width="160" height="160"></canvas>
<div id="spd"><span id="kmh">0</span><small>km/h</small></div>
<div id="msg"></div>
</div>
<script src="three.min.js"></script>
<script src="lib/GLTFLoader.js"></script>
<script src="lib/DRACOLoader.js"></script>
<script src="lib/SkeletonUtils.js"></script>
<script src="lib/CopyShader.js"></script>
<script src="lib/LuminosityHighPassShader.js"></script>
<script src="lib/EffectComposer.js"></script>
<script src="lib/MaskPass.js"></script>
<script src="lib/ShaderPass.js"></script>
<script src="lib/RenderPass.js"></script>
<script src="lib/UnrealBloomPass.js"></script>
<script>
(async()=>{
if(!window.THREE){document.getElementById('msg').textContent='Falta o arquivo three.min.js na pasta www';throw 1}
const msg0=document.getElementById('msg');msg0.textContent='Carregando modelos 3D...';
const AS={},HUM=[];
if(THREE.GLTFLoader){const gl=new THREE.GLTFLoader();try{const dr=new THREE.DRACOLoader();dr.setDecoderPath('lib/draco/');dr.setDecoderConfig({type:'js'});gl.setDRACOLoader(dr)}catch(e){}
const ld=n=>new Promise(r=>{const t=setTimeout(()=>r(null),25000);try{gl.load('models/'+n+'.glb',g=>{clearTimeout(t);r(g)},undefined,()=>{clearTimeout(t);r(null)})}catch(e){clearTimeout(t);r(null)}});
const rs0=await Promise.all(['ferrari','Soldier','Xbot','CesiumMan'].map(ld));
if(rs0[0])AS.car=rs0[0].scene;
rs0.slice(1).forEach(g=>{if(!g)return;const b=new THREE.Box3().setFromObject(g.scene),h=b.max.y-b.min.y;HUM.push({scene:g.scene,clips:g.animations||[],k:h>.05?1.8/h:1})})}
msg0.textContent='';
const R=new THREE.WebGLRenderer({canvas:document.getElementById('c'),antialias:true});
R.setPixelRatio(Math.min(devicePixelRatio,2));R.shadowMap.enabled=true;R.shadowMap.type=THREE.PCFSoftShadowMap;R.toneMapping=THREE.ACESFilmicToneMapping;R.toneMappingExposure=1.1;
const S=new THREE.Scene(),cam=new THREE.PerspectiveCamera(65,1,0.5,2500);
function rs(){R.setSize(innerWidth,innerHeight);cam.aspect=innerWidth/innerHeight;cam.updateProjectionMatrix();if(window.__comp){__comp.setPixelRatio(R.getPixelRatio());__comp.setSize(innerWidth,innerHeight)}}
addEventListener('resize',rs);rs();
// céu e atmosfera
const skyG=new THREE.Group(),skyC=document.createElement('canvas');skyC.width=4;skyC.height=256;
const skyX=skyC.getContext('2d'),skyT=new THREE.CanvasTexture(skyC);
skyG.add(new THREE.Mesh(new THREE.SphereGeometry(2200,24,16),new THREE.MeshBasicMaterial({map:skyT,side:THREE.BackSide,fog:false,toneMapped:false,depthWrite:false})));
const stG=new THREE.BufferGeometry(),stp=[];for(let i=0;i<700;i++){const a=Math.random()*6.28,e=Math.random()*1.2+.05,r=2100;stp.push(Math.cos(a)*Math.cos(e)*r,Math.sin(e)*r,Math.sin(a)*Math.cos(e)*r)}
stG.setAttribute('position',new THREE.Float32BufferAttribute(stp,3));
const stars=new THREE.Points(stG,new THREE.PointsMaterial({size:2.2,sizeAttenuation:false,color:0xffffff,transparent:true,opacity:0,fog:false,toneMapped:false}));skyG.add(stars);
function glowTex(){const c=document.createElement('canvas');c.width=c.height=128;const x=c.getContext('2d'),g=x.createRadialGradient(64,64,0,64,64,64);g.addColorStop(0,'rgba(255,255,255,1)');g.addColorStop(.25,'rgba(255,255,255,.5)');g.addColorStop(1,'rgba(255,255,255,0)');x.fillStyle=g;x.fillRect(0,0,128,128);return new THREE.CanvasTexture(c)}
const gTex=glowTex(),sunSp=new THREE.Sprite(new THREE.SpriteMaterial({map:gTex,color:0xffd9a0,fog:false,toneMapped:false,transparent:true,blending:THREE.AdditiveBlending,depthWrite:false}));skyG.add(sunSp);S.add(skyG);
S.fog=new THREE.FogExp2(0xe8678a,.0016);
const hemi=new THREE.HemisphereLight(0xffb48a,0x3a2060,.9);S.add(hemi);
const sunL=new THREE.DirectionalLight(0xff9a5a,1.1);sunL.position.set(0,120,300);sunL.castShadow=true;sunL.shadow.bias=-.0004;sunL.shadow.normalBias=.4;
sunL.shadow.mapSize.set(1024,1024);Object.assign(sunL.shadow.camera,{left:-110,right:110,top:110,bottom:-110,far:700});S.add(sunL,sunL.target);
const bm=[];
function noiseTex(a,rep){const c=document.createElement('canvas');c.width=c.height=128;const x=c.getContext('2d');x.fillStyle=a;x.fillRect(0,0,128,128);for(let i=0;i<2600;i++){x.fillStyle=Math.random()<.5?'rgba(255,255,255,.06)':'rgba(0,0,0,.12)';x.fillRect(Math.random()*128,Math.random()*128,2,2)}const t=new THREE.CanvasTexture(c);t.wrapS=t.wrapT=THREE.RepeatWrapping;t.repeat.set(rep,rep);return t}
function bmat(t){const m=new THREE.MeshStandardMaterial({map:t,emissiveMap:t,emissive:0xffffff,emissiveIntensity:.5,roughness:.28,metalness:.4,envMapIntensity:.9});bm.push(m);return m}
const FAC=[];
(function(){const D=[['#7a8ea0','#1d3550','#2b333b',4,4,.86,.8],['#b9b2a6','#2a3138','#8f897f',4,4,.72,.5],['#9a5b48','#1c242b','#6f3f31',4,4,.5,.62],['#e8e4dc','#2a4a63','#c9c4ba',4,4,.9,.45],['#2c3036','#0f1a26','#1a1d21',8,4,.9,.9],['#f0b6c4','#2c4d5c','#e59aae',4,4,.55,.6]];
D.forEach(d=>{const mk=()=>{const c=document.createElement('canvas');c.width=c.height=256;return c},cs=[mk(),mk(),mk(),mk()],x=cs.map(c=>c.getContext('2d')),cw=256/d[3],ch=256/d[4];
x[0].fillStyle=d[0];x[0].fillRect(0,0,256,256);x[1].fillStyle='#000';x[1].fillRect(0,0,256,256);x[2].fillStyle='#d2d2d2';x[2].fillRect(0,0,256,256);x[3].fillStyle='#808080';x[3].fillRect(0,0,256,256);
for(let i=0;i<d[3];i++)for(let j=0;j<d[4];j++){const wx=i*cw+cw*(1-d[5])/2,wy=j*ch+ch*(1-d[6])/2,ww=cw*d[5],wh=ch*d[6];
const g=x[0].createLinearGradient(0,wy,0,wy+wh);g.addColorStop(0,d[1]);g.addColorStop(.5,'#3d5f7e');g.addColorStop(1,d[1]);
x[0].fillStyle=g;x[0].fillRect(wx,wy,ww,wh);x[0].strokeStyle=d[2];x[0].lineWidth=3;x[0].strokeRect(wx,wy,ww,wh);
x[2].fillStyle='#202020';x[2].fillRect(wx,wy,ww,wh);x[3].fillStyle='#4a4a4a';x[3].fillRect(wx,wy,ww,wh);x[3].strokeStyle='#d0d0d0';x[3].lineWidth=3;x[3].strokeRect(wx,wy,ww,wh);
if(Math.random()<.4){x[1].fillStyle=Math.random()<.7?'#ffd48a':'#a8d8ff';x[1].fillRect(wx+2,wy+2,ww-4,wh-4)}}
const T=cs.map(c=>{const t=new THREE.CanvasTexture(c);t.wrapS=t.wrapT=THREE.RepeatWrapping;t.anisotropy=R.capabilities.getMaxAnisotropy();return t});
const m=new THREE.MeshStandardMaterial({map:T[0],emissiveMap:T[1],emissive:0xffffff,emissiveIntensity:.3,roughnessMap:T[2],roughness:1,metalness:.3,bumpMap:T[3],bumpScale:1.5,envMapIntensity:1});bm.push(m);FAC.push(m)})})();
const roofM=new THREE.MeshStandardMaterial({color:0x3a3a40,roughness:.9}),roofPts=[];
const P=70,RW=16,N=7,E=(N+.5)*P,HB=(P-RW)/2;
const rnd=(a,b)=>a+Math.random()*(b-a);
// chão
const ground=new THREE.Mesh(new THREE.PlaneGeometry(1200,1200),new THREE.MeshStandardMaterial({map:noiseTex('#33333b',300),roughness:.85,metalness:.05,envMapIntensity:1}));
ground.rotation.x=-Math.PI/2;ground.receiveShadow=true;S.add(ground);
const sand=new THREE.Mesh(new THREE.PlaneGeometry(3000,120),new THREE.MeshStandardMaterial({color:0xf0d29a}));
sand.rotation.x=-Math.PI/2;sand.position.set(0,.02,E+120);S.add(sand);
const sea=new THREE.Mesh(new THREE.PlaneGeometry(4000,2400),new THREE.MeshStandardMaterial({color:0x0b6e9c,roughness:.15,metalness:.4}));
sea.rotation.x=-Math.PI/2;sea.position.set(0,-.3,E+1300);S.add(sea);
// faixas
const ym=new THREE.MeshBasicMaterial({color:0xf5d142});
for(let i=-N;i<N;i++){const c=(i+.5)*P;
const a=new THREE.Mesh(new THREE.PlaneGeometry(.5,2*E),ym);a.rotation.x=-Math.PI/2;a.position.set(c,.06,0);S.add(a);
const b=new THREE.Mesh(new THREE.PlaneGeometry(2*E,.5),ym);b.rotation.x=-Math.PI/2;b.position.set(0,.06,c);S.add(b)}
// texturas de janela
const wt=[];['#ff9ad5','#7be0ff','#ffe28a','#c9b6ff'].forEach(col=>{const c=document.createElement('canvas');c.width=c.height=64;const x=c.getContext('2d');
x.fillStyle='#14121f';x.fillRect(0,0,64,64);for(let i=0;i<4;i++)for(let j=0;j<4;j++){x.fillStyle=Math.random()<.45?col:'#262338';x.fillRect(i*16+3,j*16+4,10,8)}
const t=new THREE.CanvasTexture(c);t.wrapS=t.wrapT=THREE.RepeatWrapping;wt.push(t)});
const rects=[],sw=new THREE.MeshStandardMaterial({map:noiseTex('#a29eae',2),roughness:.9});
const palmM=new THREE.MeshStandardMaterial({color:0x5b3b22}),leafM=new THREE.MeshStandardMaterial({color:0x1f8f4a,side:THREE.DoubleSide});
function palm(x,z){const g=new THREE.Group(),h=rnd(7,11);
const t=new THREE.Mesh(new THREE.CylinderGeometry(.3,.5,h,6),palmM);t.position.y=h/2;g.add(t);
for(let k=0;k<7;k++){const l=new THREE.Mesh(new THREE.PlaneGeometry(1.4,6),leafM);l.position.set(Math.cos(k)*2.4,h,Math.sin(k)*2.4);l.rotation.set(-1.1,-k,0);l.rotation.order='YXZ';g.add(l)}
g.position.set(x,0,z);S.add(g)}
for(let i=-N;i<=N;i++)for(let j=-N;j<=N;j++){const cx=i*P,cz=j*P;
const s=new THREE.Mesh(new THREE.BoxGeometry(2*HB,.4,2*HB),sw);s.position.set(cx,.2,cz);s.receiveShadow=true;S.add(s);
const d=Math.hypot(i,j),sub=(d>3.5||Math.random()<.2)?2:1,w=2*HB/sub-(sub>1?3:6);
for(let a=0;a<sub;a++)for(let b=0;b<sub;b++){
const h=Math.max(8,(d<3?rnd(40,150):rnd(10,45))*(Math.random()<.3?.5:1)),bx=cx+(sub>1?(a-.5)*HB:0),bz=cz+(sub>1?(b-.5)*HB:0),dd=sub>1?w:w;
const st=FAC[(Math.random()*FAC.length)|0],bg=new THREE.BoxGeometry(dd,h,dd),uv=bg.attributes.uv;
for(let f=0;f<6;f++)if(f<2||f>3)for(let k=0;k<4;k++){const ix=f*4+k;uv.setXY(ix,uv.getX(ix)*dd/16,uv.getY(ix)*h/14)}
const m=new THREE.Mesh(bg,[st,st,roofM,roofM,st,st]);m.position.set(bx,h/2+.4,bz);m.castShadow=m.receiveShadow=true;S.add(m);roofPts.push([bx,h+.4,bz,dd]);rects.push([bx,bz,dd/2,dd/2]);
if(h>50){const n=new THREE.Mesh(new THREE.BoxGeometry(dd*.6,1.6,.4),new THREE.MeshBasicMaterial({color:[0xff2e9a,0x2ee6ff][(Math.random()*2)|0]}));n.position.set(bx,h*.85,bz+dd/2+.25);S.add(n)}}
if(Math.random()<.8){palm(cx+HB-1.5,cz+HB-1.5);palm(cx-HB+1.5,cz+HB-1.5)}}
// ===== JOGO =====
const el=id=>document.getElementById(id),wr=a=>{while(a>Math.PI)a-=2*Math.PI;while(a<-Math.PI)a+=2*Math.PI;return a};
function makeCarP(col,cop){const g=new THREE.Group(),bm=new THREE.MeshPhysicalMaterial({color:col,metalness:.75,roughness:.28,clearcoat:1,clearcoatRoughness:.08});
const b=new THREE.Mesh(new THREE.BoxGeometry(2.1,.8,4.4),bm);b.position.y=.8;b.castShadow=true;g.add(b);
const c=new THREE.Mesh(new THREE.BoxGeometry(1.8,.7,2.2),new THREE.MeshStandardMaterial({color:0x111a24,metalness:.8,roughness:.1}));c.position.set(0,1.5,-.2);g.add(c);
const wm=new THREE.MeshStandardMaterial({color:0x111,roughness:.9}),rimM=new THREE.MeshStandardMaterial({color:0xcccccc,metalness:1,roughness:.2});
[[-1.05,1.4],[1.05,1.4],[-1.05,-1.4],[1.05,-1.4]].forEach(p=>{const w=new THREE.Mesh(new THREE.CylinderGeometry(.45,.45,.4,12),wm);w.rotation.z=Math.PI/2;w.position.set(p[0],.45,p[1]);g.add(w);const rm=new THREE.Mesh(new THREE.CylinderGeometry(.28,.28,.42,10),rimM);rm.rotation.z=Math.PI/2;rm.position.copy(w.position);g.add(rm)});
[-.7,.7].forEach(x=>{const h=new THREE.Mesh(new THREE.BoxGeometry(.5,.25,.1),new THREE.MeshBasicMaterial({color:0xfff2b0}));h.position.set(x,.9,2.25);g.add(h);
const t=new THREE.Mesh(new THREE.BoxGeometry(.5,.2,.1),new THREE.MeshBasicMaterial({color:0xff2030}));t.position.set(x,.9,-2.25);g.add(t)});
if(cop){const l=new THREE.Mesh(new THREE.BoxGeometry(1.4,.25,.5),new THREE.MeshBasicMaterial({color:0xff0000}));l.position.set(0,1.95,-.2);g.add(l);g.userData.l=l}
return g}
function carGLB(col,cop){const g=new THREE.Group(),m=AS.car.clone(true);m.rotation.y=Math.PI;g.add(m);
m.traverse(o=>{if(o.isMesh){o.castShadow=true;if(o.material&&o.material.name==='Body_Color'){o.material=o.material.clone();o.material.color.setHex(col)}}});
g.userData.wh=['wheel_fl','wheel_fr','wheel_rl','wheel_rr'].map(n=>m.getObjectByName(n)).filter(Boolean);
if(cop){const l=new THREE.Mesh(new THREE.BoxGeometry(1.2,.2,.4),new THREE.MeshBasicMaterial({color:0xff0000}));l.position.set(0,1.3,0);g.add(l);g.userData.l=l}
return g}
function makeCar(col,cop){return AS.car?carGLB(col,cop):makeCarP(col,cop)}
let V=[];
function addV(col,x,z,h,type){const m=makeCar(col,type==='c');S.add(m);const q={m,x,z,h,v:0,type,hp:3,cop:type==='c'};V.push(q);return q}
let cur=addV(0x2ee66b,P/2+4,0,0,'p');
const cols=[0xeeeeee,0x2e86ff,0xffc400,0x22cc88,0x8844ff,0x111111,0xff7733];
for(let k=0;k<28;k++){const q=addV(cols[k%7],0,0,0,'t');Object.assign(q,{vert:Math.random()<.5,dir:Math.random()<.5?1:-1,sp:rnd(9,16),a:rnd(-E,E)});q.line=(Math.floor(rnd(-N,N))+.5)*P+q.dir*3.8}
function mkPedP(col){const g=new THREE.Group(),b=new THREE.Mesh(new THREE.CylinderGeometry(.35,.35,1.5,8),new THREE.MeshStandardMaterial({color:col})),h=new THREE.Mesh(new THREE.SphereGeometry(.28,8,8),new THREE.MeshStandardMaterial({color:0xe0a070}));
b.position.y=.8;h.position.y=1.8;b.castShadow=true;g.add(b,h);S.add(g);return g}
function act(g,n){const u=g.userData,a=u.A&&(u.A[n]||u.A.walk);if(!a||u.c===a)return;if(u.c)u.c.fadeOut(.25);a.reset().fadeIn(.25).play();u.c=a}
function mkHuman(i){const d=HUM[i%HUM.length],m=THREE.SkeletonUtils.clone(d.scene),g=new THREE.Group();m.scale.multiplyScalar(d.k);g.add(m);
g.traverse(o=>{if(o.isMesh){o.castShadow=true;o.frustumCulled=false}});
const mix=new THREE.AnimationMixer(m),A={};d.clips.forEach((c,k)=>{A[(c.name||'walk'+k).toLowerCase()]=mix.clipAction(c)});
if(!A.walk)A.walk=A[Object.keys(A)[0]];g.userData={mix,A,c:null};act(g,A.idle?'idle':'walk');return g}
function mkPed(col,idx){if(HUM.length){const g=mkHuman(idx||0);S.add(g);return g}return mkPedP(col)}
const peds=[],pcol=[0xff6b6b,0x4dabf7,0xffffff,0xb197fc,0x51cf66,0xffa94d];
function spawnPed(){const i=Math.floor(rnd(-N,N+1)),j=Math.floor(rnd(-N,N+1));peds.push({m:mkPed(pcol[peds.length%6],peds.length+1),x:i*P+(Math.random()<.5?-1:1)*(HB-1.5),z:j*P+rnd(-HB,HB),h:rnd(0,6.28),t:rnd(0,4),dead:0})}
for(let k=0;k<(HUM.length?34:50);k++)spawnPed();
const ped=mkPed(0xffd23f,0);ped.visible=false;
const pl={x:0,z:0,h:0};let inCar=true,view=0,hp=100,money=0,wanted=0,wantT=0,dead=0,fireCD=0,crashCD=0,dmgA=0,spT=0,tT=0,mis=null;
const msg=el('msg');
function toast(s,ms){msg.textContent=s;tT=ms/1000}
function crime(n){wanted=Math.min(5,wanted+n);wantT=16}
function hit(n){hp-=n;dmgA=Math.min(1,dmgA+n/20)}
function kill(p){p.m.userData.mix=null;p.dead=4;p.m.rotation.set(-1.5,p.h,0);p.m.position.y=.2;crime(1)}
function boom(q){V=V.filter(x=>x!==q);S.remove(q.m);money+=100;crime(2);toast('Viatura destruída +$100',2000)}
function spawnCop(o){const rx=(Math.round(o.x/P-.5)+.5)*P,rz=Math.max(-E,Math.min(E,o.z+(Math.random()<.5?-1:1)*rnd(120,190)));addV(0xf4f4f4,rx,rz,0,'c').hp=3}
function respawn(){hp=100;wanted=0;inCar=true;ped.visible=false;cur.x=P/2+4;cur.z=0;cur.h=0;cur.v=0;cur.type='p';toast('Você acordou no hospital (-$100)',3500)}
// missão
const mk=new THREE.Mesh(new THREE.CylinderGeometry(4,4,120,16,1,true),new THREE.MeshBasicMaterial({color:0xffe14d,transparent:true,opacity:.35,side:THREE.DoubleSide}));S.add(mk);
function newMis(){const o=inCar?cur:pl;mis={x:(Math.floor(rnd(-N,N))+.5)*P,z:(Math.floor(rnd(-N,N))+.5)*P};const d=Math.hypot(mis.x-o.x,mis.z-o.z);mis.lim=d/13+25;mis.t=mis.lim;mk.position.set(mis.x,60,mis.z)}
newMis();
// áudio
let AC,eg,eo;function aud(){if(AC)return;try{AC=new(window.AudioContext||window.webkitAudioContext)();eo=AC.createOscillator();eg=AC.createGain();eg.gain.value=0;eo.type='sawtooth';eo.connect(eg);eg.connect(AC.destination);eo.start()}catch(e){}}
function beep(f,d){if(!AC)return;const o=AC.createOscillator(),g=AC.createGain();o.frequency.value=f;o.type='square';g.gain.value=.05;o.connect(g);g.connect(AC.destination);o.start();o.stop(AC.currentTime+d)}
addEventListener('pointerdown',aud);addEventListener('keydown',aud);
// entrada
const K={};
function toggle(){if(dead)return;
if(inCar){if(Math.abs(cur.v)>5)return;inCar=false;pl.h=cur.h;pl.x=cur.x-Math.cos(cur.h)*3;pl.z=cur.z+Math.sin(cur.h)*3;ped.visible=true;cur.type='p'}
else{let b=null,bd=6;V.forEach(q=>{const d=Math.hypot(q.x-pl.x,q.z-pl.z);if(d<bd){bd=d;b=q}});
if(b){if(b.type==='t'){crime(1);toast('Carro roubado!',1500)}if(b.type==='c')crime(2);b.type='p';b.v=0;cur=b;inCar=true;ped.visible=false}}}
function fire(){if(inCar||fireCD>0||dead)return;fireCD=.28;beep(300,.06);let bd=50,tg=null;
const chk=(x,z,r)=>{const dx=x-pl.x,dz=z-pl.z,d=Math.hypot(dx,dz);if(d<bd&&Math.abs(wr(Math.atan2(dx,dz)-pl.h))<Math.atan2(r,d)+.06){bd=d;return true}return false};
peds.forEach(p=>{if(!p.dead&&chk(p.x,p.z,1))tg={p}});V.forEach(q=>{if(q.type==='c'&&chk(q.x,q.z,2.2))tg={q}});
const L=tg?bd:40,ln=new THREE.Line(new THREE.BufferGeometry().setFromPoints([new THREE.Vector3(pl.x,1.4,pl.z),new THREE.Vector3(pl.x+Math.sin(pl.h)*L,1.4,pl.z+Math.cos(pl.h)*L)]),new THREE.LineBasicMaterial({color:0xffee88}));
S.add(ln);setTimeout(()=>S.remove(ln),70);
if(tg){if(tg.p)kill(tg.p);else{tg.q.hp--;crime(1);if(tg.q.hp<=0)boom(tg.q)}}}
addEventListener('keydown',e=>{K[e.code]=1;if(e.code==='KeyF')toggle();if(e.code==='KeyC')view=(view+1)%2;if(e.code==='Space')e.preventDefault()});
addEventListener('keyup',e=>K[e.code]=0);addEventListener('mousedown',fire);
window.__press=(k,d)=>{K[k]=d;if(d&&k==='KeyF')toggle();if(d&&k==='KeyC')view=(view+1)%2};
function collide(o,r){for(const q of rects){const dx=o.x-q[0],dz=o.z-q[1],px=q[2]+r-Math.abs(dx),pz=q[3]+r-Math.abs(dz);
if(px>0&&pz>0){if(px<pz)o.x+=Math.sign(dx)*px;else o.z+=Math.sign(dz)*pz;if(o.v!==undefined)o.v*=-.3}}
const L=E+60;o.x=Math.max(-L,Math.min(L,o.x));o.z=Math.max(-L,Math.min(E+40,Math.min(L,o.z)))}
// minimapa
const mc=el('map'),mx=mc.getContext('2d'),W=2*E+160,off=document.createElement('canvas');off.width=off.height=1024;
const ox=off.getContext('2d'),kk=1024/W;ox.fillStyle='#1b1b26';ox.fillRect(0,0,1024,1024);ox.fillStyle='#2ee66b';
rects.forEach(q=>ox.fillRect((q[0]-q[2]+W/2)*kk,(q[1]-q[3]+W/2)*kk,q[2]*2*kk,q[3]*2*kk));
ox.fillStyle='#e8c98a';ox.fillRect(0,(E+60+W/2)*kk,1024,1024);
function drawMap(px,pz,h){mx.clearRect(0,0,160,160);mx.save();mx.beginPath();mx.arc(80,80,80,0,7);mx.clip();
const vw=260,sc=1024/W,sw2=vw*sc,k2=160/vw;mx.translate(80,80);mx.rotate(h-Math.PI);
mx.drawImage(off,(px+W/2)*sc-sw2/2,(pz+W/2)*sc-sw2/2,sw2,sw2,-80,-80,160,160);
const dot=(x,z,c,r)=>{let dx=(x-px)*k2,dz=(z-pz)*k2;const m=Math.hypot(dx,dz);if(m>72){dx*=72/m;dz*=72/m}mx.fillStyle=c;mx.beginPath();mx.arc(dx,dz,r,0,7);mx.fill()};
V.forEach(q=>q.type==='c'&&dot(q.x,q.z,'#ff3030',3));if(mis)dot(mis.x,mis.z,'#ffe14d',5);
mx.restore();mx.fillStyle='#2ee6ff';mx.beginPath();mx.moveTo(80,70);mx.lineTo(86,88);mx.lineTo(74,88);mx.fill()}
// ===== MUNDO / EFEITOS (dia-noite, chuva, reflexos, postes, faróis) =====
let NFg=0,fpsA=0,fpsN=0,tod=.72,rain=0,rainG=0,rainT=70,Q=1,envT=0,skyTt=0;
const PH=[[0,'#04051a','#0a1030','#141a40','#8fa8ff',.25,.35,'#141a40'],[.25,'#2b3a7a','#e0708a','#ffb070','#ffb27a',.9,.7,'#ffb070'],
[.5,'#2f78d6','#7fb4ee','#cfe6ff','#fff4e0',1.5,1,'#cfe6ff'],[.75,'#1c0b4a','#b2337f','#ffb070','#ff9a5a',1.1,.9,'#ffb070'],[1,'#04051a','#0a1030','#141a40','#8fa8ff',.25,.35,'#141a40']];
const cc=Array.from({length:7},()=>new THREE.Color()),tmp=new THREE.Color(),gray=new THREE.Color(0x555a66),moonC=new THREE.Color(0xbcd0ff),sv=new THREE.Vector3();
const Lp=[];for(let i=-N;i<N;i++)for(let j=-N;j<N;j++){const x=(i+.5)*P,z=(j+.5)*P,d=RW/2+1;Lp.push([x+d,z+d],[x-d,z-d])}
const dm=new THREE.Object3D(),poles=new THREE.InstancedMesh(new THREE.CylinderGeometry(.12,.15,8,6),new THREE.MeshStandardMaterial({color:0x2a2a30,metalness:.6,roughness:.5}),Lp.length);
const bulbM=new THREE.MeshBasicMaterial({color:0x444444}),bulbs=new THREE.InstancedMesh(new THREE.SphereGeometry(.45,8,6),bulbM,Lp.length),gp=new Float32Array(Lp.length*3);
Lp.forEach((l,i)=>{dm.position.set(l[0],4.2,l[1]);dm.updateMatrix();poles.setMatrixAt(i,dm.matrix);dm.position.y=8.3;dm.updateMatrix();bulbs.setMatrixAt(i,dm.matrix);gp[i*3]=l[0];gp[i*3+1]=8.3;gp[i*3+2]=l[1]});
poles.frustumCulled=bulbs.frustumCulled=false;S.add(poles,bulbs);
const gg=new THREE.BufferGeometry();gg.setAttribute('position',new THREE.BufferAttribute(gp,3));
const glow=new THREE.Points(gg,new THREE.PointsMaterial({map:gTex,color:0xffc070,size:26,transparent:true,opacity:0,blending:THREE.AdditiveBlending,depthWrite:false}));glow.frustumCulled=false;S.add(glow);
const hl=[0,1].map(()=>{const l=new THREE.SpotLight(0xfff1cc,0,70,.5,.6,1);S.add(l,l.target);return l});
const RN=1400,rp=new Float32Array(RN*6),rr=[];for(let i=0;i<RN;i++)rr.push([rnd(-40,40),rnd(0,35),rnd(-40,40)]);
const rg=new THREE.BufferGeometry();rg.setAttribute('position',new THREE.BufferAttribute(rp,3));
const rainL=new THREE.LineSegments(rg,new THREE.LineBasicMaterial({color:0xaec8ff,transparent:true,opacity:0,fog:false}));rainL.frustumCulled=false;S.add(rainL);
const cubeRT=new THREE.WebGLCubeRenderTarget(128,{generateMipmaps:true,minFilter:THREE.LinearMipmapLinearFilter}),cubeC=new THREE.CubeCamera(1,2500,cubeRT);
const qn=['BAIXO','ALTO','ULTRA'];
function setQ(q){Q=q;R.setPixelRatio(q==0?1:q==1?Math.min(devicePixelRatio,1.5):Math.min(devicePixelRatio,2));rs();
sunL.castShadow=q>0;if(sunL.shadow.map){sunL.shadow.map.dispose();sunL.shadow.map=null}sunL.shadow.mapSize.set(q==2?2048:1024,q==2?2048:1024);
if(!q){S.environment=null;rainG=0}envT=0;el('qb').textContent='GRÁFICOS: '+qn[q]}
el('qb').addEventListener('pointerdown',e=>{e.stopPropagation();setQ((Q+1)%3)});el('qb').addEventListener('mousedown',e=>e.stopPropagation());
setQ(2);
let rtLt=null;
{const cw=new THREE.InstancedMesh(new THREE.BoxGeometry(3.2,.03,1.1),new THREE.MeshStandardMaterial({color:0xe6e6e6,roughness:.8}),(2*N)*(2*N)*28);let c=0;
for(let i=-N;i<N;i++)for(let j=-N;j<N;j++){const x=(i+.5)*P,z=(j+.5)*P,a=RW/2+3;
for(const g of[[a,0,0],[-a,0,0],[0,a,1],[0,-a,1]])for(let k=-3;k<=3;k++){const off=k*2.1;dm.position.set(x+(g[2]?off:g[0]),.08,z+(g[2]?g[1]:off));dm.rotation.y=g[2]?Math.PI/2:0;dm.updateMatrix();cw.setMatrixAt(c++,dm.matrix)}}
cw.frustumCulled=false;cw.receiveShadow=true;S.add(cw)}
{const n=roofPts.length,gm=new THREE.MeshStandardMaterial({color:0x8d9399,roughness:.7,metalness:.3}),ac=new THREE.InstancedMesh(new THREE.BoxGeometry(2.6,1.5,1.8),gm,n*2),
tk=new THREE.InstancedMesh(new THREE.CylinderGeometry(1.3,1.3,2.8,10),new THREE.MeshStandardMaterial({color:0x6b4a32,roughness:.9}),n),
an=new THREE.InstancedMesh(new THREE.CylinderGeometry(.08,.12,9,5),gm,n),lt=new THREE.InstancedMesh(new THREE.SphereGeometry(.35,6,5),new THREE.MeshBasicMaterial({color:0xff2020}),n);
const put=(m,i,x,y,z,on)=>{dm.position.set(x,y,z);dm.rotation.y=rnd(0,3);dm.scale.setScalar(on?1:0);dm.updateMatrix();m.setMatrixAt(i,dm.matrix)};
roofPts.forEach((r,i)=>{const x=r[0],y=r[1],z=r[2],e=Math.max(.1,r[3]/2-2.5);
put(ac,i*2,x+rnd(-e,e),y+.75,z+rnd(-e,e),1);put(ac,i*2+1,x+rnd(-e,e),y+.75,z+rnd(-e,e),1);
put(tk,i,x+rnd(-e,e),y+1.4,z+rnd(-e,e),y>35);put(an,i,x,y+4.5,z,y>50);put(lt,i,x,y+9,z,y>50)});
dm.scale.setScalar(1);dm.rotation.y=0;[ac,tk,an,lt].forEach(m=>{m.frustumCulled=false;m.castShadow=true;S.add(m)});rtLt=lt}
let comp=null,bloom=null;
try{if(THREE.EffectComposer){const w=innerWidth,h=innerHeight,rt=(R.capabilities.isWebGL2&&THREE.WebGLMultisampleRenderTarget)?new THREE.WebGLMultisampleRenderTarget(w,h):undefined;
comp=new THREE.EffectComposer(R,rt);comp.addPass(new THREE.RenderPass(S,cam));bloom=new THREE.UnrealBloomPass(new THREE.Vector2(w/2,h/2),.5,.6,.82);comp.addPass(bloom);window.__comp=comp}}catch(e){comp=null;window.__comp=null}
function fx(dt,T,o){
tod=(tod+dt/360)%1;rainT-=dt;if(rainT<=0){rainT=rnd(80,220);rainG=(Math.random()<.4&&Q>0)?1:0}
rain+=(rainG-rain)*dt*.25;
let i=0;while(i<3&&tod>=PH[i+1][0])i++;const a=PH[i],b=PH[i+1],f=(tod-a[0])/(b[0]-a[0]);
for(const k of[1,2,3,4,7])cc[k-1].set(a[k]).lerp(tmp.set(b[k]),f);
const sI=a[5]+(b[5]-a[5])*f,hI=a[6]+(b[6]-a[6])*f;
[cc[0],cc[1],cc[2],cc[6]].forEach(c=>c.lerp(gray,rain*.55));
const ang=(tod-.25)*6.2832;sv.set(Math.cos(ang),Math.sin(ang),.5).normalize();
const nf=Math.max(0,Math.min(1,(.15-sv.y)*4)),up=sv.y>-.1,mo=sv.y<0?-1:1,ld=Math.min(1,Math.abs(sv.y)*4+.15);
sunSp.position.copy(sv).multiplyScalar(up?1900:-1900);sunSp.material.color.copy(up?cc[3]:moonC);sunSp.scale.setScalar(up?520:170);sunSp.material.opacity=1-rain*.7;
skyTt-=dt;if(skyTt<=0){skyTt=.3;const g=skyX.createLinearGradient(0,0,0,256);g.addColorStop(0,'#'+cc[0].getHexString());g.addColorStop(.35,'#'+cc[1].getHexString());g.addColorStop(.5,'#'+cc[2].getHexString());g.addColorStop(1,'#'+cc[2].getHexString());skyX.fillStyle=g;skyX.fillRect(0,0,4,256);skyT.needsUpdate=true}
sunL.position.set(o.x+sv.x*mo*300,Math.max(40,sv.y*mo*300),o.z+sv.z*mo*300);sunL.target.position.set(o.x,0,o.z);
sunL.color.copy(up?cc[3]:moonC);sunL.intensity=sI*ld*(1-rain*.5);
hemi.color.copy(cc[1]);hemi.groundColor.set(0x2a2230);hemi.intensity=hI*(1-rain*.25);
S.fog.color.copy(cc[6]);S.fog.density=.0013+.0025*rain+.0004*nf;
stars.material.opacity=nf*(1-rain);skyG.position.copy(cam.position);
bm.forEach(m=>m.emissiveIntensity=.1+.9*nf);if(rtLt)rtLt.material.color.setHex(Math.floor(T*1.2)%2?0xff2020:0x330808);
bulbM.color.setRGB(.25+.75*nf,.22+.6*nf,.12+.3*nf);glow.material.opacity=nf*.9;
ground.material.roughness=.85-.67*rain;
const hv=inCar&&!dead;for(let s=0;s<2;s++){const l=hl[s],d2=s?1:-1,sn=Math.sin(cur.h),cs=Math.cos(cur.h),x=cur.x+sn*2.4+cs*d2*.7,z=cur.z+cs*2.4-sn*d2*.7;
l.intensity=hv?(nf+rain*.3)*3:0;l.position.set(x,.9,z);l.target.position.set(x+sn*25,0,z+cs*25)}
rainL.visible=rain>.03;rainL.material.opacity=.4*rain;
if(rainL.visible)for(let k=0;k<RN;k++){const r=rr[k];r[1]-=dt*38;if(r[1]<0)r[1]=35;const x=cam.position.x+r[0],y=r[1],z=cam.position.z+r[2];rp.set([x,y,z,x+.1,y+1.1,z+.05],k*6)}
rg.attributes.position.needsUpdate=rainL.visible;
envT-=dt;if(envT<=0&&Q>0){envT=Q==2?10:25;S.environment=null;rainL.visible=false;cubeC.position.set(o.x,5,o.z);cubeC.update(R,S);S.environment=cubeRT.texture}
NFg=nf;const hh=Math.floor(tod*24),mm=Math.floor((tod*24%1)*60);el('clk').textContent=(hh<10?'0':'')+hh+':'+(mm<10?'0':'')+mm+(rain>.4?' · chuva':'')}
// loop
const clk=new THREE.Clock(),cp=new THREE.Vector3();
function loop(){requestAnimationFrame(loop);const dt=Math.min(clk.getDelta(),.05),T=clk.elapsedTime;
if(dead>0){dead-=dt;if(dead<=0)respawn()}
fpsA+=dt;fpsN++;if(fpsA>3){const fps=fpsN/fpsA;fpsA=fpsN=0;if(fps<24&&Q>0&&T>8){setQ(Q-1);toast('Gráficos reduzidos para manter o FPS',2500)}}
fireCD-=dt;crashCD-=dt;tT-=dt;dmgA=Math.max(0,dmgA-dt*1.5);
if(!dead){
if(inCar){const up=K.KeyW||K.ArrowUp,dn=K.KeyS||K.ArrowDown;
cur.v+=(up?30:dn?-18:0)*dt;if(K.Space)cur.v-=Math.sign(cur.v)*Math.min(Math.abs(cur.v),45*dt);
cur.v-=cur.v*.35*dt+Math.sign(cur.v)*3*dt*(up||dn?0:1);cur.v=Math.max(-14,Math.min(48,cur.v));
const st=((K.KeyA||K.ArrowLeft)?1:0)-((K.KeyD||K.ArrowRight)?1:0);cur.h+=st*1.7*dt*Math.max(-1,Math.min(1,cur.v/7));
cur.x+=Math.sin(cur.h)*cur.v*dt;cur.z+=Math.cos(cur.h)*cur.v*dt;const v0=cur.v;collide(cur,2.2);if(Math.abs(v0)>12&&cur.v*v0<0)hit((Math.abs(v0)-8)*.6)}
else{const sp=K.ShiftLeft?9:4.5;pl.h+=(((K.KeyA||K.ArrowLeft)?1:0)-((K.KeyD||K.ArrowRight)?1:0))*2.2*dt;
const f=((K.KeyW||K.ArrowUp)?1:0)-((K.KeyS||K.ArrowDown)?1:0);pl.x+=Math.sin(pl.h)*f*sp*dt;pl.z+=Math.cos(pl.h)*f*sp*dt;collide(pl,.6);
ped.position.set(pl.x,0,pl.z);ped.rotation.y=pl.h;if(K.KeyJ)fire();{const u=ped.userData;if(u.mix){act(ped,f?(K.ShiftLeft?'run':'walk'):'idle');u.mix.update(dt)}}}}else cur.v*=.97;
const o=inCar?cur:pl;
// procurado
if(wanted>0){wantT-=dt;if(wantT<=0){wanted--;wantT=16;if(!wanted)toast('Procurado removido',2000)}
spT-=dt;const n=V.filter(q=>q.type==='c').length;if(spT<=0&&n<wanted*2){spawnCop(o);spT=1.2}}
else V.forEach(q=>{if(q.type==='c')q.type='p'});
// veículos
for(const q of V){const wh=q.m.userData.wh;if(wh){q.sp2=(q.sp2||0)+q.v*dt/.35;for(const w of wh)w.rotation.x=q.sp2}if(q===cur)continue;
if(q.type==='t'){q.a+=q.dir*q.sp*dt;if(q.a>E)q.a=-E;if(q.a<-E)q.a=E;q.x=q.vert?q.line:q.a;q.z=q.vert?q.a:q.line;q.h=q.vert?(q.dir>0?0:Math.PI):(q.dir>0?Math.PI/2:-Math.PI/2);q.v=q.sp}
else if(q.type==='c'){const dx=o.x-q.x,dz=o.z-q.z,d=Math.hypot(dx,dz)||1;
if(!dead){q.h+=Math.max(-2.2*dt,Math.min(2.2*dt,wr(Math.atan2(dx,dz)-q.h)));q.v+=((d>8?20+wanted*3.5:4)-q.v)*dt*1.5}else q.v*=.95;
q.x+=Math.sin(q.h)*q.v*dt;q.z+=Math.cos(q.h)*q.v*dt;collide(q,2.2);
q.m.userData.l.material.color.setHex(Math.floor(T*6)%2?0xff0000:0x0066ff);
if(!dead&&d<(inCar?4.4:2.8)){if(inCar){cur.x+=dx/d*(4.4-d);cur.z+=dz/d*(4.4-d)}hit((inCar?12:20)*dt)}}
else{q.v-=q.v*2*dt;q.x+=Math.sin(q.h)*q.v*dt;q.z+=Math.cos(q.h)*q.v*dt}
q.m.position.set(q.x,0,q.z);q.m.rotation.y=q.h;
if(inCar&&!dead&&q.type!=='c'){const dx=cur.x-q.x,dz=cur.z-q.z,d=Math.hypot(dx,dz)||1;
if(d<4){cur.x+=dx/d*(4-d);cur.z+=dz/d*(4-d);const im=Math.abs(cur.v);if(crashCD<=0&&im>5){hit(im*.35);crashCD=.5;if(q.type==='t')crime(1);q.v=cur.v*.6;q.type=q.type==='t'?'p':q.type}cur.v*=-.4}}}
V=V.filter(q=>{if(q.cop&&q.type==='p'&&q!==cur&&!wanted&&Math.hypot(q.x-o.x,q.z-o.z)>220){S.remove(q.m);return false}return true});
cur.m.position.set(cur.x,0,cur.z);cur.m.rotation.y=cur.h;
// pedestres
for(let i=peds.length-1;i>=0;i--){const p=peds[i];
if(p.dead){p.dead-=dt;if(p.dead<=0){S.remove(p.m);peds.splice(i,1)}else p.m.position.set(p.x,.2,p.z);continue}
p.t-=dt;if(p.t<=0){p.t=rnd(1.5,5);p.h+=rnd(-1.6,1.6)}
const s=Math.hypot(p.x-o.x,p.z-o.z)<18&&(wanted>0||(inCar&&Math.abs(cur.v)>10))?4:1.4;
p.x+=Math.sin(p.h)*s*dt;p.z+=Math.cos(p.h)*s*dt;collide(p,.5);p.m.position.set(p.x,0,p.z);p.m.rotation.y=p.h;
{const dd=Math.hypot(p.x-o.x,p.z-o.z);p.m.visible=dd<130;const u=p.m.userData;if(u.mix){act(p.m,s>2&&u.A.run?'run':'walk');if(dd<60)u.mix.update(dt)}}
if(inCar&&!dead&&Math.abs(cur.v)>4&&Math.hypot(p.x-cur.x,p.z-cur.z)<2.4){kill(p);money+=10}}
if(peds.length<(HUM.length?30:40)&&Math.random()<dt)spawnPed();
// missão
if(mis){mis.t-=dt;const d=Math.hypot(mis.x-o.x,mis.z-o.z);
if(d<9&&!dead){const r=200+Math.floor(mis.lim*5)+Math.floor(mis.t*3);money+=r;toast('ENTREGA CONCLUÍDA +$'+r,2500);newMis()}
else if(mis.t<=0){toast('Tempo esgotado! Nova entrega',2500);newMis()}}
if(hp<=0&&!dead){hp=0;dead=3.5;money=Math.max(0,money-100);toast('VOCÊ MORREU',3500)}
// câmera
const hh=o.h,dist=view?(inCar?4:3):(inCar?13:7),ht=view?(inCar?3:2.6):(inCar?5.5:3.2);
cp.set(o.x-Math.sin(hh)*dist,ht,o.z-Math.cos(hh)*dist);cam.position.lerp(cp,Math.min(1,dt*6));
cam.lookAt(o.x+Math.sin(hh)*8,2,o.z+Math.cos(hh)*8);
fx(dt,T,o);
sea.material.color.setHSL(.55,.8,.3+.03*Math.sin(T));
// áudio
if(eo){eo.frequency.value=45+Math.abs(cur.v)*4;eg.gain.value=inCar&&!dead?.025:0}
// HUD
el('kmh').textContent=Math.round(Math.abs(inCar?cur.v:0)*3.6*1.2);
el('money').textContent='$'+money;el('stars').textContent='★'.repeat(wanted)+'☆'.repeat(5-wanted);
el('hpf').style.width=Math.max(0,hp)+'%';el('dmg').style.opacity=dead>0?.8:dmgA;
el('mis').textContent=mis?'ENTREGA: '+Math.round(Math.hypot(mis.x-o.x,mis.z-o.z))+' m · '+Math.max(0,Math.ceil(mis.t))+' s':'';
if(tT<=0)msg.textContent=(!inCar&&!dead&&V.some(q=>Math.hypot(q.x-pl.x,q.z-pl.z)<6))?'F: entrar no carro':'';
drawMap(o.x,o.z,hh);if(comp&&Q>0){bloom.strength=.3+.55*NFg;comp.render(dt)}else R.render(S,cam)}
loop();
})().catch(e=>onerror(e&&e.message||String(e),0,0));
</script>
</body>
</html>
