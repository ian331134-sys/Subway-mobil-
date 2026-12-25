<!doctype html>
<html lang="pt-BR"><head><meta charset="utf-8">
<title>Trilhos de Natal</title>
<meta name="claude:search" content="Jogo 3D de corrida infinita com tema de Natal para celular e PC. Um menino corre por três trilhos, desvia de trens, sobe rampas e coleta moedas, presentes e ímãs. Visual cartoon com neve, casas iluminadas e céu de anoitecer. Há personagens para escolher e mapas de cidade abandonada, parque esportivo e tempestade. Gênero endless runner.">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover,user-scalable=no">
<link href="https://fonts.googleapis.com/css2?family=Lilita+One&family=Noto+Color+Emoji&display=swap" rel="stylesheet">
<style>
:root{color-scheme:dark;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
html,body{margin:0;height:100%;overflow:hidden;touch-action:none;user-select:none;-webkit-user-select:none}
body{background:linear-gradient(#141b4d,#4b3a86 30%,#e0708a 52%,#ffbe7d 62%);color:#fff;font-family:'Lilita One','Arial Black','Noto Color Emoji',sans-serif}
select{font:inherit;font-size:18px;width:218px;border-radius:20px;border:3px solid #fff;padding:6px;margin-bottom:10px}
canvas{position:fixed;inset:0}
.hud{position:fixed;top:calc(env(safe-area-inset-top,0px) + 10px);left:12px;right:12px;display:flex;justify-content:space-between;font-size:24px;text-shadow:0 2px 0 #12173d}
#mag{position:fixed;top:calc(env(safe-area-inset-top,0px) + 46px);width:100%;text-align:center;font-size:18px;text-shadow:0 2px 0 #12173d}
.tela{position:fixed;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:space-between;padding:8vh 16px;box-sizing:border-box;text-align:center;text-shadow:0 3px 0 #12173d}
h1{margin:0;font-weight:400;font-size:clamp(42px,12vw,80px);line-height:1}
button{font:inherit;font-size:32px;color:#fff;background:#d92332;border:4px solid #fff;border-radius:40px;padding:10px 48px;box-shadow:0 7px 0 #7d0d18;cursor:pointer}
p{font-size:16px;margin:14px 0 0}
#fim{justify-content:center;background:#12173dbb;font-size:24px}
[hidden]{display:none!important}
input{font:inherit;font-size:20px;text-align:center;width:200px;border-radius:20px;border:3px solid #fff;padding:6px;margin-bottom:10px;user-select:text;-webkit-user-select:text}
#ini .sec{font-size:17px;padding:5px 11px;margin:14px 3px 0}
#lista{max-height:60vh;overflow:auto;touch-action:pan-y;width:100%;max-width:320px;text-align:left;font-size:20px;margin:0}
.sec{font-size:22px;padding:6px 30px;background:#2f7be0;box-shadow:0 5px 0 #183f7a;margin-top:14px}
.grade{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;width:100%;max-width:420px}
.grade button{font-size:17px;padding:6px 2px;border-radius:16px;background:#2b3270;box-shadow:none}
.grade img{width:100%;display:block}
.grade .sel{background:#d92332;border-color:#ffd23f}
.painel{justify-content:safe center;touch-action:pan-y;gap:24px;background:#12173dee;overflow:auto}
#setas{position:fixed;top:calc(env(safe-area-inset-top,0px) + 48px);left:0;right:0;display:flex;justify-content:center;gap:12px;z-index:2}
#setas button{font-size:22px;width:62px;height:50px;padding:0;border-radius:14px;border-width:2px;background:#12173d99;box-shadow:none;touch-action:none}
</style></head><body>
<div class="hud" id="hud" hidden><span id="pts">0</span><span id="cron">00:00</span><span id="moe">🪙 0</span></div><div id="setas" hidden><button data-a="e" aria-label="Esquerda">◀</button><button data-a="c" aria-label="Pular">▲</button><button data-a="b" aria-label="Abaixar">▼</button><button data-a="d" aria-label="Direita">▶</button></div><div id="mag" style="top:calc(env(safe-area-inset-top,0px) + 106px)"></div>
<div class="tela" id="ini"><h1>Trilhos<br>de Natal</h1><div><input id="nome" maxlength="12" placeholder="Seu nome"><br><select id="pais" aria-label="País"><option value="">🌎 Seu país</option></select><br><button id="jogar">JOGAR</button><br><button class="sec" id="bp">Personagens</button><button class="sec" id="bm">Mapa</button><button class="sec" id="br">Rank</button></div></div>
<div class="tela" id="fim" hidden><h1>Game Over</h1><p id="res" style="font-size:26px;line-height:1.6"></p><p><button id="denovo">Jogar de novo</button><br><button class="sec" id="menu">Menu</button></p></div>
<div class="tela painel" id="pers" hidden><h1 style="font-size:36px">Personagens</h1><div class="grade" id="gp"></div><button class="sec volta">Voltar</button></div>
<div class="tela painel" id="skins" hidden><h1 style="font-size:36px">Skins</h1><div class="grade" id="gs"></div><button class="sec volta">Voltar</button></div>
<div class="tela painel" id="rank" hidden><h1 style="font-size:36px">Top 50</h1><div id="aviso"></div><ol id="lista"></ol><button class="sec volta">Voltar</button></div>
<div id="quem" style="position:fixed;bottom:calc(env(safe-area-inset-bottom,0px) + 10px);width:100%;text-align:center;pointer-events:none"></div>
<div class="tela painel" id="mapas" hidden><h1 style="font-size:36px">Mapa</h1><div class="grade" id="gm" style="grid-template-columns:1fr"><button>❄️ natal-first</button><button>🏚️ abandoned city</button><button>⚽ sport</button><button>⛈️ temporaly</button><button>🌴 selva</button><button>🏖️ praia</button></div><button class="sec volta">Voltar</button></div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
const $=id=>document.getElementById(id),T=THREE,R=Math.random,pick=a=>a[R()*a.length|0];
const ren=new T.WebGLRenderer({antialias:true,alpha:true});
ren.setPixelRatio(Math.min(devicePixelRatio,1.6));document.body.prepend(ren.domElement);
const scene=new T.Scene(),cam=new T.PerspectiveCamera(65,1,.1,220);
scene.fog=new T.Fog(0xb9789a,55,145);
scene.add(new T.HemisphereLight(0xcfd8ff,0x8a6a80,.85));
const sol=new T.DirectionalLight(0xffc18a,.6);sol.position.set(-5,10,6);scene.add(sol);
const resize=()=>{ren.setSize(innerWidth,innerHeight);cam.aspect=innerWidth/innerHeight;cam.fov=cam.aspect<1?72:58;cam.updateProjectionMatrix()};
addEventListener('resize',resize);resize();

const mats={},mat=(c,e)=>mats[c+'|'+e]||(mats[c+'|'+e]=new T.MeshLambertMaterial({color:c,emissive:e?c:0}));
const G={box:new T.BoxGeometry(1,1,1),sph:new T.SphereGeometry(1,14,10),cyl:new T.CylinderGeometry(1,1,1,10),cone:new T.ConeGeometry(1,1,8),roof:new T.ConeGeometry(1,1,4),coin:new T.CylinderGeometry(.36,.36,.1,14),ring:new T.TorusGeometry(1,.22,8,16),arc:new T.TorusGeometry(1,.18,6,12,Math.PI)};
function m(p,g,c,sx,sy,sz,x=0,y=0,z=0,e){const o=new T.Mesh(G[g],mat(c,e));o.scale.set(sx,sy,sz);o.position.set(x,y,z);p.add(o);return o}
const grp=(p,x=0,y=0,z=0)=>{const g=new T.Group();g.position.set(x,y,z);p.add(g);return g};

// Menino
const PELE=0xf2b98f,VERM=0xd92332;
function placa(txt,cor,w,h,fundo){const c=document.createElement('canvas');c.width=256;c.height=128;const x=c.getContext('2d');if(fundo){x.fillStyle=fundo;x.fillRect(0,0,256,128)}x.fillStyle=cor;x.font='bold 76px Arial';x.textAlign='center';x.textBaseline='middle';x.fillText(txt,128,68,240);return new T.Mesh(new T.PlaneGeometry(w,h),new T.MeshBasicMaterial({map:new T.CanvasTexture(c),transparent:true}))}
const CH=[{n:'Nick',t:VERM,p:0xa81828,s:0x3a2418},{n:'enaljack',t:VERM,p:0x2a3a66,s:0xffffff,txt:'16 28',cab:0x2b1a10},{n:'João',t:PELE,p:0x4a6fa5,s:PELE,cab:0x3a2212},{n:'six seven',t:0x2563d9,p:0xf5f5f5,s:0x333333,txt:'67',cab:0xffd84a},{n:'Floco',t:0xffffff,p:0xffffff,s:0x333333,pele:0xffffff,br:0x6b4a2a},{n:'elenna',t:0x9aa0a8,p:PELE,s:0xffffff,cab:0xff6fb5,br:PELE,w:.75},{n:'Urubu',t:VERM,p:0x222228,s:0xf2a21a,pele:0x2a2a32,br:0x2a2a32},{n:'Porco',de:6,t:0x1f8a4c,p:0xf7a1b5,s:0x8a4a55,pele:0xf7a1b5,br:0xf7a1b5},{n:'Gavião',t:0x151515,p:0x7a4a2a,s:0xf2a21a,pele:0x8a5a34,br:0x7a4a2a,de:6},
{n:'Craque 10',t:0xffd91a,p:0x1c4fbf,s:0x222222,cab:0x2b1a10,txt:'10',tc:'#0a7a35',g:0x0a9a45},{n:'Hermano 10',t:0x9fd4f7,p:0x222233,s:0x222222,cab:0x6b4226,txt:'10',tc:'#10204a',f:0x2a5fb8,de:9},{n:'Capitão 7',t:0xc8102e,p:0x0d6b36,s:0x222222,cab:0x1d130c,txt:'7',g:0x0d8a44,de:9},
{n:'bahiano',t:0x6ec6ff,p:PELE,s:PELE,cab:0x221508,br:PELE,w:.75},{n:'caramelo',t:0xc9853f,p:0xc9853f,s:0xc9853f,pele:0xc9853f,br:0xc9853f},{n:'caramelo branco',t:0xf4f1ea,p:0xf4f1ea,s:0xf4f1ea,pele:0xf4f1ea,br:0xf4f1ea,de:13},
{n:'tomath math',t:0xffffff,p:0x2456c8,s:0x222222,pele:0xe02b20,br:0xffffff},{n:'Robô Bip',t:0x7c8aa0,p:0x59657a,s:0x222222,pele:0xb8c4d6,br:0xb8c4d6,mont:1},{n:'Sapo Tuga',t:0x3fae45,p:0x2f8a36,s:0x2f8a36,pele:0x5cc94f,br:0x3fae45,mont:2}];
function cria(n){const q=CH[n],pele=q.pele||PELE,w=q.w||1,boy=new T.Group(),body=grp(boy);
 m(body,'cyl',q.t,.3*w,.62,.25*w,0,.98);
 const head=grp(body,0,1.6);m(head,'sph',pele,.34,.34,.33);
 for(const s of[-1,1]){m(head,'sph',0x1b1b2a,.055,.07,.04,s*.12,.03,.31);m(head,'sph',0xf08080,.06,.04,.03,s*.21,-.09,.26)}
 m(head,'arc',0x8a1c2b,.11,.09,.1,0,-.09,.32).rotation.z=Math.PI;
 if(q.cab)m(head,'sph',q.cab,.36,.31,.34,0,.09,-.07);
 if(n==0){m(head,'sph',0x6b3d20,.35,.3,.33,0,.07,-.07);m(body,'cyl',0xffffff,.32,.1,.27,0,.7);m(head,'ring',0xffffff,.29,.29,.35,0,.22).rotation.x=Math.PI/2;const g=grp(head,0,.45);g.rotation.z=-.25;m(g,'cone',0xe8ae86,.29,.52,.29);m(g,'sph',0xffffff,.1,.1,.1,0,.3)}
 if(n==1)for(let i=-2;i<3;i++)for(const z of[-.15,.08]){const c=m(head,'cone',q.cab,.09,.3,.09,i*.12,.38-Math.abs(i)*.05,z);c.rotation.z=-i*.3}
 if(n==2){m(head,'cyl',0xe5c158,.58,.05,.58,0,.23);m(head,'cyl',0xe5c158,.3,.24,.3,0,.35);m(head,'cyl',0x8a5a22,.31,.06,.31,0,.27);const f=m(head,'cyl',0x6fae3a,.012,.4,.012,.16,-.16,.45);f.rotation.set(1,0,-1)}
 if(n==4){m(head,'cone',0xff8a1f,.06,.28,.06,0,-.02,.42).rotation.x=Math.PI/2;m(body,'cyl',0x2f7be0,.33,.14,.3,0,1.3);for(let i=0;i<3;i++)m(body,'sph',0x222222,.04,.04,.04,0,.85+i*.14,.26)}
 if(n==5){for(const s of[-1,1])m(head,'sph',q.cab,.13,.42,.16,s*.32,-.14,-.08);m(body,'cyl',0x2f6fe0,.25,.22,.21,0,.67)}
 if(n>5&&n<9||n>11)for(const s of[-1,1])m(head,'sph',n==12?0xff3b3b:0xffffff,.1,.11,.05,s*.12,.03,.28);
 if(n==6){m(head,'cone',0xf2c14e,.1,.34,.1,0,-.07,.43).rotation.x=Math.PI/2;m(head,'ring',0xffffff,.22,.22,.4,0,-.3).rotation.x=Math.PI/2;for(const y of[.83,1.11])m(body,'cyl',0x111111,.31,.13,.26,0,y)}
 if(n==7){m(head,'cyl',0xe8758f,.14,.12,.11,0,-.08,.34).rotation.x=Math.PI/2;for(const s of[-1,1]){m(head,'sph',0x7a2f40,.025,.035,.02,s*.05,-.08,.41);m(head,'cone',0xe8758f,.12,.24,.07,s*.23,.31).rotation.z=-s*.5}}
 if(n==8){m(head,'sph',0xf4f0e6,.35,.2,.34,0,.17,-.02);m(head,'cone',0xf2b01e,.11,.28,.11,0,-.07,.42).rotation.x=2.2;for(const x of[-.18,-.06,.06,.18])m(body,'box',0xffffff,.035,.6,.5*Math.sqrt(1-x*x/.09)+.015,x,.98)}
 if(q.g)m(body,'ring',q.g,.2,.17,.4,0,1.3).rotation.x=Math.PI/2;
 if(q.f)for(const x of[-.14,0,.14])m(body,'box',q.f,.07,.6,.5*Math.sqrt(1-x*x/.09)+.015,x,.98);
 if(n==9)m(head,'sph',0xd9b25a,.18,.2,.26,0,.35,.02);
 if(n==10)m(head,'sph',q.cab,.25,.11,.2,0,-.23,.15);
 if(n==11)m(head,'sph',q.cab,.22,.14,.2,.05,.32,.17).rotation.z=-.3;
 if(n==12){m(body,'cyl',0xffd91a,.25,.24,.21,0,.66);for(const s of[-1,1])m(head,'sph',0x9a5a5a,.08,.025,.03,s*.12,-.05,.31);for(const y of[.9,1])m(body,'cyl',y>.95?0xffffff:0xd92332,.23,.06,.2,0,y)}
 if(n==13||n==14){m(head,'sph',0xfff3df,.17,.12,.17,0,-.09,.27);m(head,'sph',0x222222,.06,.045,.04,0,-.04,.44);for(const s of[-1,1])m(head,'cone',q.t,.13,.36,.08,s*.27,.3).rotation.z=-s*.5;m(body,'cone',q.t,.08,.5,.08,0,.75,-.38).rotation.x=-1}
 if(q.txt)for(const s of[1,-1]){const t=placa(q.txt,q.tc||'#fff',n==3?.3:.56,n==3?.15:.28);t.position.set(0,1.05,s*.29);if(s<0)t.rotation.y=Math.PI;body.add(t)}
 function membro(x,y,c,len,r,ponta){const g=grp(body,x,y),h=len/2;m(g,'cyl',c,r,h,r,0,-h/2);const j=grp(g,0,-h);m(j,'sph',c,r,r,r);m(j,'cyl',c,r*.95,h,r*.95,0,-h/2);m(j,'sph',ponta,r*1.6,r*1.3,r*2,0,-h,.03);g.j=j;return g}
 const bracos=[-1,1].map(s=>{const a=membro(s*.36*w,1.23,q.br||q.t,.55,.065,q.br||PELE);a.rotation.z=s*.18;return a});
 const pernas=[-1,1].map(s=>{const g=membro(s*.15*w,.7,q.p,.62,.11*w,q.s);if(n==2){m(g.j,'box',0x2f7be0,.2,.05,.42,0,-.44,.05);m(g.j,'box',0x2f7be0,.18,.04,.05,0,-.2,.16)}return g});
 if(n==15){head.scale.setScalar(1.3);for(let i=0;i<5;i++){const f=m(head,'cone',0x2f8a36,.07,.24,.05,Math.cos(i*1.26)*.14,.34,Math.sin(i*1.26)*.14);f.rotation.set(Math.sin(i*1.26)*1.3,0,-Math.cos(i*1.26)*1.3)}m(head,'cyl',0x2f6b28,.035,.16,.035,0,.4);for(const s of[-1,1])m(head,'box',0x3a0d0a,.13,.035,.04,s*.12,.14,.32).rotation.z=s*.35;m(body,'box',0x9aa0a8,.025,.55,.02,0,.98,.27)}
 if(n==16){m(head,'cyl',0x444a55,.02,.25,.02,0,.44);m(head,'sph',0xff3b30,.07,.07,.07,0,.58);for(const s of[-1,1])m(head,'cyl',0x444a55,.09,.08,.09,s*.34).rotation.z=Math.PI/2}
 if(n==17)for(const s of[-1,1]){m(head,'sph',0x5cc94f,.13,.13,.13,s*.17,.3,.08);m(head,'sph',0xffffff,.08,.08,.05,s*.17,.32,.19);m(head,'sph',0x111111,.04,.045,.03,s*.17,.32,.23)}
 if(q.mont){const alto=grp(boy,0,q.mont>1?.25:.14);alto.add(body);
  if(q.mont==1){m(boy,'box',0x2f7be0,.6,.07,1.1,0,.13);for(const x of[-.27,.27])for(const z of[-.38,.38])m(boy,'cyl',0x222222,.09,.08,.09,x,.08,z).rotation.z=Math.PI/2}
  else{m(boy,'sph',0x7a5a2a,.6,.32,.72,0,.25);m(boy,'sph',0x8fbf5a,.22,.2,.24,0,.35,.85);for(const x of[-.45,.45])for(const z of[-.4,.4])m(boy,'sph',0x8fbf5a,.17,.14,.2,x,.1,z)}}
 return{boy,body,bracos,pernas}}
let boy,body,bracos,pernas,sel=0,mapa=0;
function usa(n){if(boy)scene.remove(boy);sel=n;({boy,body,bracos,pernas}=cria(n));boy.scale.setScalar(.82);scene.add(boy)}
usa(0);
const sombra=new T.Mesh(new T.CircleGeometry(.45,16),new T.MeshBasicMaterial({color:0,transparent:true,opacity:.3}));sombra.rotation.x=-Math.PI/2;scene.add(sombra);

// Chão, trilhos e cenário
const piso=m(scene,'box',0xe8efff,80,.2,260,0,-.25,-100),lastro=m(scene,'box',0x6d6478,8.4,.1,260,0,-.14,-100),cen=[];
for(const x of[-2.5,0,2.5])for(const s of[-.62,.62])m(scene,'box',0xc9ced8,.1,.14,260,x+s,.02,-100);
const rola=[],LEN=140;
for(let i=0;i<100;i++){const g=grp(scene,0,0,10-i*1.4);for(const x of[-2.5,0,2.5])m(g,'box',0x5a3a28,1.8,.08,.45,x,-.05);rola.push(g)}
const luzes=[0xff4050,0x50ff80,0xffd030].map(c=>new T.MeshBasicMaterial({color:c}));
const luz=(p,i,x,y,z)=>{const o=new T.Mesh(G.sph,luzes[i%3]);o.scale.setScalar(.12);o.position.set(x,y,z);p.add(o)};
for(let i=0;i<14;i++)for(const s of[-1,1]){
 const g=grp(scene,0,0,8-i*10),h=2.6+R()*1.6,c=pick([0xd9534f,0x4f8fd9,0x52a86b,0xf0b64a,0x9b6bc4,0xe87ba8]),nat=grp(g),des=grp(g),esp=grp(g),chu=grp(g),H=grp(nat,s*9.5);const mato=grp(g),pra=grp(g);cen.push([nat,des,esp,chu,mato,pra]);mato.visible=pra.visible=false;des.visible=esp.visible=chu.visible=false;
 m(H,'box',c,4,h,5,0,h/2);
 m(H,'roof',0x8c3b3b,3.8,2,4.5,0,h+1).rotation.y=Math.PI/4;m(H,'roof',0xffffff,2.5,1.3,3,0,h+1.45).rotation.y=Math.PI/4;
 m(H,'box',0x5a3320,.1,1.5,.9,-s*2,.75,0);
 for(const z of[-1.6,1.6])m(H,'box',0xffdf80,.1,.9,.9,-s*2,1.7,z,1);
 for(let k=0;k<7;k++)luz(H,k+i,-s*2.1,h-.05,-2.4+k*.8);
 const p=grp(nat,s*6.3,0,2),pc=pick([0xd92332,0x2b9d5c,0x3b6fe0]);
 m(p,'box',pc,1.3,1.1,1.3,0,.55);m(p,'box',0xffd23f,1.34,1.12,.22,0,.55);m(p,'box',0xffd23f,.22,1.12,1.34,0,.55);m(p,'ring',0xffd23f,.25,.25,.5,0,1.3);
 if(i%2){const a=grp(nat,s*6,0,-3);for(let k=0;k<3;k++){m(a,'cone',0x1f7a4d,1.4-k*.35,1.5,1.4-k*.35,0,1+k*.8);luz(a,k,-s*(.9-k*.23),.7+k*.8,.5)}m(a,'sph',0xffe066,.22,.22,.22,0,3.5,0,1)}
 else{m(nat,'cyl',0x2a3050,.09,3.6,.09,s*4.6,1.8,-3);m(nat,'sph',0xfff0b0,.28,.28,.28,s*4.6,3.7,-3,1)}
 const casa=i%3==0,bh=casa?3:5+R()*6,B=grp(des,s*10.5),bc=pick([0x8d857a,0xa08a72,0x77706c]);
 m(B,'box',bc,4.5,bh,7,0,bh/2);
 for(let y=1.4;y<bh-.5;y+=1.8)for(const z of[-2,0,2]){m(B,'box',0x2a2624,.1,1,1,-s*2.3,y,z);if(R()<.35)m(B,'box',0x7a5330,.12,.16,1.4,-s*2.34,y,z).rotation.x=.6}
 if(casa)m(B,'roof',0x6e4534,3.8,1.6,5,0,bh+.7).rotation.y=Math.PI/4;else for(const z of[-2.5,1])m(B,'box',bc,4.5,R()*1.6,1.8,0,bh+.3,z).rotation.x=R()*.3;
 if(i%4==1){m(des,'cyl',0x333333,.09,3.6,.09,s*4.7,1.8);m(des,'box',0x222222,.4,1.1,.4,s*4.7,3.7);[0xff3b30,0xffcc00,0x34c759].forEach((c,k)=>m(des,'sph',c,.13,.13,.13,s*4.7,4.05-k*.34,.22,k==0))}
 else if(i%2==0){const F=grp(des,s*6,0,2);m(F,'box',0x8a5a32,1.4,.9,2.4,0,.45);for(const z of[-1.1,1.1])m(F,'box',0x5a3a20,.1,2.3,.1,0,1.15,z);for(let k=0;k<6;k++)m(F,'box',k%2?0xffffff:VERM,1.8,.1,.45,0,2.35,-1.12+k*.45);for(let k=0;k<12;k++)m(F,'sph',[0xff8c1a,0xd92332,0xffd23f,0x6fbf3a][k/3|0],.17,.17,.17,-s*(.25+k%2*.3),1.05,-1+(k>>1)*.4)}
 else{m(des,'cyl',0x444444,.08,2.4,.08,s*5.2,1.2);const t=placa('39°C','#ff6a2a',2.2,1.1,'#141414');t.position.set(s*5.2,2.9,0);t.rotation.y=-s*.4;des.add(t)}
 const k=(i+(s>0?2:0))%4,Q=grp(esp,s*9.5),BR=0xffffff;
 m(Q,'box',[0x23823a,0xd9773a,0xe8c27a,0x3b78c9][k],7,.1,8.6,0,-.05);
 for(const z of[-4,0,4])m(Q,'box',BR,6.8,.04,.1,0,.03,z);for(const x of[-3.4,3.4])m(Q,'box',BR,.1,.04,8,x,.03);
 if(k==0){for(const z of[-3.9,3.9]){for(const x of[-1.3,1.3])m(Q,'box',BR,.12,1.4,.12,x,.7,z);m(Q,'box',BR,2.7,.12,.12,0,1.4,z)}m(Q,'sph',BR,.3,.3,.3,1,.3,1)}
 if(k==1)for(const z of[-3.9,3.9]){m(Q,'cyl',0x555555,.1,3,.1,0,1.5,z);m(Q,'box',BR,1.5,1,.1,0,3.2,z);m(Q,'ring',0xff5a1f,.35,.35,.35,0,2.9,z-Math.sign(z)*.45).rotation.x=Math.PI/2}
 if(k==2){for(const x of[-3.4,3.4])m(Q,'cyl',0x555555,.09,2.4,.09,x,1.2);for(const y of[1.6,1.9,2.2])m(Q,'box',BR,6.8,.08,.05,0,y);m(Q,'sph',0xffd23f,.32,.32,.32,-1,2.9,1)}
 if(k==3)for(const z of[-2.5,-1,1.5,3]){pessoa(Q,z%2,z,z<0?0xd92332:0x2f7be0);m(Q,'sph',0xd92332,.22,.22,.22,-z/2,.25,z/2)}
 const nome=placa(['FUTEBOL','BASQUETE','VÔLEI','QUEIMADA'][k],'#fff',3,1.5,'#17307a');nome.position.set(s*6.8,3.6,4.4);esp.add(nome);
 const W=grp(chu,s*10.5),wh=i%3?5+R()*7:3,wc=pick([0x5b6478,0x6e5a66,0x4f6a6e]);
 m(W,'box',wc,4.5,wh,7,0,wh/2);for(let y=1.4;y<wh-.5;y+=1.8)for(const z of[-2,0,2])m(W,'box',R()<.6?0xffd977:0x222a3a,.1,1,1,-s*2.3,y,z,1);
 if(i%3==0)m(W,'roof',0x3a2f45,3.8,1.8,5,0,wh+.8).rotation.y=Math.PI/4;
 pessoa(chu,s*5.4,R()*4-2,pick([0x333a55,0x8a2f3c,0x2f6b4f]),pick([0xff4050,0xffd030,0x40a0ff]));
 for(const[x,z]of[[6.5,-3],[9,2],[13,-1]]){m(mato,'cyl',0x6b4a2a,.25,3.5,.25,s*x,1.75,z);for(let j=0;j<3;j++)m(mato,'sph',[0x1f7a3a,0x2e9e45,0x176331][j],1.5-j*.3,.8,1.5-j*.3,s*x,3.4+j*.6,z)}
 const a=(i+(s>0?2:0))%5,F=grp(mato,s*5.2,0,1),bicho=(c,y)=>{m(F,'sph',c,.35,.45,.3,0,y);m(F,'sph',c,.3,.3,.3,0,y+.6);for(const x of[-.1,.1])m(F,'sph',0x111111,.05,.06,.04,x,y+.65,.28)};
 if(a==0){for(let j=0;j<9;j++)m(F,'sph',j%2?0x5fae2a:0xc9d23a,.2,.17,.22,Math.sin(j)*.3,.18,j*.28-1);m(F,'sph',0x5fae2a,.24,.2,.3,.25,.45,1.6)}
 if(a==1){m(F,'cyl',0x6b4a2a,.08,2,.08,0,1);bicho(0xe0262f,2.4);for(const x of[-.35,.35])m(F,'sph',0x1f5fd9,.12,.45,.25,x,2.35);m(F,'cone',0xffd23f,.1,.25,.1,0,2.9,.35).rotation.x=2}
 if(a==2){m(F,'box',0x3f7a32,.8,.35,2,0,.25);m(F,'box',0x4f8f3a,.45,.2,1,0,.25,1.4);m(F,'cone',0x3f7a32,.3,1.2,.2,0,.22,-1.5).rotation.x=-Math.PI/2;for(const x of[-.2,.2])m(F,'sph',0xffe066,.1,.1,.1,x,.5,.9)}
 if(a==3){bicho(0x7a4a22,.5);m(F,'sph',0xf0c090,.2,.18,.08,0,1.02,.25);m(F,'ring',0x7a4a22,.35,.35,.3,.45,.6,-.2)}
 if(a==4){bicho(0x8a8f99,.5);m(F,'box',0x222222,.5,.14,.08,0,1.15,.24);for(let j=0;j<4;j++)m(F,'sph',j%2?0x222222:0x8a8f99,.16,.16,.16,.35+j*.1,.35+j*.15,-.2)}
 if(s<0){m(pra,'box',0x1e90d9,14,.1,10.1,-14.8,-.1);for(const z of[-2,3])pessoa(pra,-9.5-R()*3,z,0xff7a30).position.y=-.8}
 else{const hh=6+R()*4;m(pra,'box',pick([0xffffff,0xffb38a,0x8fe0d8]),4,hh,7,13,hh/2);for(let y=1.4;y<hh-.5;y+=1.6)for(const z of[-2,0,2])m(pra,'box',0x3f8fd0,.1,.9,1.1,10.95,y,z);const h=placa('HOTEL','#fff',3,1.5,'#e0527a');h.position.set(10.5,hh+1,0);h.rotation.y=-.5;pra.add(h)}
 pessoa(pra,s*6,-2,pick([0xff4fa0,0x22b573,0xffd023]),pick([0xff4050,0xffd030,0x40a0ff]));pessoa(pra,s*5.6,2.5,0x7b5cff).scale.setScalar(.65);
 rola.push(g)}
function pessoa(p,x,z,cor,gc){const q=grp(p,x,0,z);m(q,'cyl',cor,.25,.9,.2,0,.85);m(q,'sph',PELE,.23,.23,.23,0,1.52);for(const a of[-.12,.12])m(q,'cyl',0x222233,.08,.45,.08,a,.22);if(gc){m(q,'cyl',0x222222,.025,1,.025,.2,1.6);m(q,'cone',gc,.85,.4,.85,.1,2.2)}return q}
const estadio=grp(scene,-24,0,-112);estadio.visible=false;
[0xd6dbe4,0x2f6fd0,0xe8ecf4].forEach((c,i)=>m(estadio,'ring',c,11+i*2,8+i*1.5,7,0,1.5+i*2.3).rotation.x=Math.PI/2);
m(estadio,'cyl',0x2e9e45,10,.3,7,0,.2);for(const x of[-15,15])for(const z of[-8,8]){m(estadio,'cyl',0x8890a0,.3,16,.3,x,8,z);m(estadio,'box',0xfffbe0,2.6,1.3,.4,x,16.4,z,1)}
const N=600,pos=new Float32Array(N*3);for(let i=0;i<N;i++)pos.set([R()*40-20,R()*18,R()*-50+8],i*3);
const nG=new T.BufferGeometry();nG.setAttribute('position',new T.BufferAttribute(pos,3));
const neve=new T.Points(nG,new T.PointsMaterial({color:0xffffff,size:.11}));scene.add(neve);
const TEMA=[[0xe8efff,0x6d6478,0xb9789a,''],[0xd9b676,0xb8945a,0xe8b880,'linear-gradient(#5aa9e6,#ffd08a 55%)'],[0x5fae4a,0x8b8f98,0xbfe3ff,'linear-gradient(#1e88e5,#bfe3ff 55%)'],[0x4a5260,0x3a3d46,0x4d5768,'linear-gradient(#151a28,#4d5768 55%)'],[0x2f6b2a,0x5a4630,0xa9d8b0,'linear-gradient(#4aa3d8,#cdeec0 55%)'],[0xf2d58a,0xdcb765,0xc8ecff,'linear-gradient(#2a9df4,#c8ecff 55%)']];
const NC=500,rp=new Float32Array(NC*6),rG=new T.BufferGeometry();for(let i=0;i<NC;i++){const x=R()*30-15,y=R()*18,z=R()*-45+6;rp.set([x,y,z,x+.06,y+.7,z],i*6)}
rG.setAttribute('position',new T.BufferAttribute(rp,3));
const chuva=new T.LineSegments(rG,new T.LineBasicMaterial({color:0xbcd8ff,transparent:true,opacity:.65}));chuva.frustumCulled=false;scene.add(chuva);chuva.visible=false;
const raio=new T.Group();scene.add(raio);const rM=new T.LineBasicMaterial({color:0xffffff,fog:false});let prox_raio=2,flash=0;
function cai(){raio.clear();let x=R()*30-15;const pts=[];for(let y=38;y>5;y-=4){pts.push(new T.Vector3(x,y,-90));x+=R()*6-3}const g=new T.BufferGeometry().setFromPoints(pts);for(const d of[0,.25,.5]){const l=new T.Line(g,rM);l.position.x=d;raio.add(l)}}
function tempestade(dt){raio.visible=false;if(mapa!=3)return;for(let i=0;i<NC*6;i+=6){let y=rp[i+1]-dt*22;if(y<0)y+=18;rp[i+1]=y;rp[i+4]=y+.7}rG.attributes.position.needsUpdate=true;
 prox_raio-=dt;if(prox_raio<0){prox_raio=3+R()*4;flash=.18;cai()}flash-=dt;raio.visible=flash>0;scene.fog.color.set(flash>.1?0x9aa6c0:TEMA[3][2])}
const estrelas=grp(scene);for(let i=0;i<3;i++)m(estrelas,'sph',0xffe135,.11,.11,.11,Math.cos(i*2.1)*.55,0,Math.sin(i*2.1)*.55,1);estrelas.visible=false;
function usaMapa(i){mapa=i;cen.forEach(c=>c.forEach((o,k)=>o.visible=k==i));neve.visible=i==0;chuva.visible=i==3;estadio.visible=i==2;const t=TEMA[i];piso.material=mat(t[0]);lastro.material=mat(t[1]);scene.fog.color.set(t[2]);document.body.style.background=t[3]}

// Objetos do jogo
const H=2.4,RAMPA=6;let objs=[];
function add(tipo,lane,z,y=0,extra={}){const g=grp(scene,(lane-1)*2.5,y,z),o={tipo,lane,g,...extra};objs.push(o);return o}
function trem(lane,z,len,vem,rampa){
 const c=mapa==1?pick([0x9a4a22,0x7d4a32,0xa8682f]):R()<.08?VERM:pick([0xf5c220,0x2faa57,0x2f7be0]),o=add('trem',lane,z,0,{len,vem,rampa}),g=o.g;
 m(g,'box',c,2,1.95,len,0,1.25);m(g,'box',mapa==1?0x5a3a2a:c===VERM?0xffd23f:0xf4f6ff,1.9,.18,len-.2,0,2.31);m(g,'box',0x2a2d3e,1.8,.3,len-.4,0,.2);
 m(g,'box',0x9fdcff,2.04,.6,len-1.6,0,1.6);
 for(let k=-len/2+2;k<len/2-1;k+=2.4)m(g,'box',c,2.08,.65,.35,0,1.6,k);
 m(g,'box',0x9fdcff,1.5,.7,.06,0,1.65,len/2+.02);
 for(const x of[-.6,.6])m(g,'sph',0xfff3a0,.16,.16,.08,x,.85,len/2+.04,1);
 if(mapa==3){for(let k=0;k<len/2-1;k++)for(const x of[-.85,.85])luz(g,k,x,2.45,k*2-len/2+1);for(let k=0;k<3;k++)luz(g,k,k*.45-.45,2.15,len/2+.08)}
 if(mapa==4)for(let k=-len/2+.8;k<len/2;k+=1.5)for(const x of[-1.05,1.05]){m(g,'cyl',0x3f6b22,.04,1.7,.04,x,1.4,k);for(const y of[.8,1.5,2.2])m(g,'sph',0x3fae45,.07,.15,.24,x,y,k+(y>1?.15:-.15))}
 if(mapa==5){const t=pick([0x2f7be0,0xf5c220,0x2faa57,0xd92332]);m(g,'box',t,2.14,.08,len*.6,0,2.38);for(const x of[-1.07,1.07])for(let k=-len*.3+.5;k<len*.3;k+=1)m(g,'box',t,.06,.8+(k*7&1)*.3,.95,x,1.85,k)}
 if(mapa==1)for(let k=-len/2+1;k<len/2;k+=1.7)m(g,'box',pick([0x5a2a14,0xc0601f]),2.1,.2+R()*.5,.3+R()*.8,0,.5+R()*.6,k);
 if(rampa){const a=Math.atan(H/RAMPA),r=grp(g,0,H/2,len/2+RAMPA/2);r.rotation.x=a;const L=Math.hypot(H,RAMPA);
  m(r,'box',0xb8793f,1.9,.16,L,0,-.08);for(let k=-L/2+.5;k<L/2;k+=1)m(r,'box',0xffd23f,1.9,.05,.14,0,.02,k)}}
function moedas(lane,z,n,y){for(let i=0;i<n;i++){const o=add('moeda',lane,z-i*1.7,typeof y=='function'?y(i):y);m(o.g,'coin',0xc98a00,1.15,1,1.15).rotation.x=Math.PI/2;for(const s of[1,-1]){const f=new T.Mesh(faceG,faceM);f.position.z=s*.056;if(s<0)f.rotation.y=Math.PI;o.g.add(f)}m(o.g,'ring',0xffd21f,.4,.4,.55,0,0,0,1)}}
const faceG=new T.CircleGeometry(.41,20),faceM=(()=>{const c=document.createElement('canvas');c.width=c.height=128;const x=c.getContext('2d'),d=x.createLinearGradient(0,0,128,128);d.addColorStop(0,'#fff3a8');d.addColorStop(.5,'#ffc61a');d.addColorStop(1,'#b97800');x.fillStyle=d;x.fillRect(0,0,128,128);x.strokeStyle='#9a6200';x.lineWidth=7;x.beginPath();x.arc(64,64,50,0,7);x.stroke();x.font='bold 84px Arial';x.textAlign='center';x.textBaseline='middle';x.fillStyle='#fff6c0';x.fillText('$',62,66);x.fillStyle='#8a5600';x.fillText('$',65,69);return new T.MeshBasicMaterial({map:new T.CanvasTexture(c)})})();
let dist,prox,safe,fimLane;
function fileira(){
 const d=dist,z=-150,livre=l=>fimLane[l]<d-8;
 if(++nf%3==0){for(const l of[0,1,2]){const v=fimLane[l]<d;moedas(l,z,5,v?.8:H+.8);if(v)fimLane[l]=d+9}return}
 const c=safe+pick([-1,0,1]);if(c>=0&&c<3&&livre(c))safe=c;
 let anterior=false;
 for(const l of[0,1,2]){
  if(l===safe||!livre(l))continue;
  const r=R();
  if(r<.6){const rampa=anterior?R()<.3:R()<.6,len=pick([10,14,18]),rl=rampa?RAMPA:0;
   if(!rampa&&fimLane[l]<d-60&&R()<.3){trem(l,z-len/2,len,true,false);fimLane[l]=d+len}
   else{trem(l,z-rl-len/2,len,false,rampa);fimLane[l]=d+rl+len;
    if(rampa||R()<.5)moedas(l,z-rl-1,len/2-1|0,H+.8);anterior=true}}
  else if(r<.85)barreira(l,z)}
 const s=R();
 if(s<.2)barreira(safe,z-10);
 moedas(safe,z,s<.2?5:10,.8);
 if(R()<.18){const o=add('presente',safe,z-15,.8);m(o.g,'box',0x2b9d5c,.8,.7,.8);m(o.g,'box',VERM,.84,.72,.18);m(o.g,'box',VERM,.18,.72,.84);m(o.g,'ring',VERM,.18,.18,.4,0,.48)}
 else if(R()<.1){const o=add('ima',safe,z-15,1);m(o.g,'arc',VERM,.4,.4,.8);for(const x of[-.4,.4])m(o.g,'box',0xe8ecf5,.16,.3,.2,x,-.14)}
}
function barreira(l,z){const alta=R()<.5,o=add(alta?'alta':'baixa',l,z),g=o.g;if(!alta)moedas(l,z+3.4,5,i=>.8+Math.sin(i*Math.PI/4)*1.4);
 if(alta){for(const x of[-1,1])m(g,'box',0xffffff,.14,2.1,.14,x,1.05);m(g,'box',VERM,2.1,.8,.25,0,1.6);for(const x of[-.6,0,.6])m(g,'box',0xffffff,.22,.82,.27,x,1.6)}
 else{m(g,'box',0xffffff,2,.45,.35,0,.62);for(const x of[-.7,0,.7])m(g,'box',VERM,.35,.47,.37,x,.62);for(const x of[-.8,.8])m(g,'box',0x444a66,.15,.45,.4,x,.2)}}

let estado='ini',lane,px,py,vy,desliza,vel,tempo,bonus,coins,ima,andou,fase=0;
let tonto=0,invul=0,lant=1;
function reset(){tonto=invul=0;lant=1;objs.forEach(o=>scene.remove(o.g));objs=[];lane=1;px=py=vy=desliza=tempo=bonus=coins=ima=andou=dist=0;prox=0;safe=1;fimLane=[0,0,0];vel=15}
let ac;
function bate(f){if(!ac)return;const t=ac.currentTime,o=ac.createOscillator(),g=ac.createGain(),b=ac.createBuffer(1,ac.sampleRate*.025,ac.sampleRate),n=ac.createBufferSource(),d=b.getChannelData(0);for(let i=0;i<d.length;i++)d[i]=(R()*2-1)*(1-i/d.length)*.5;n.buffer=b;n.connect(ac.destination);o.type='triangle';o.frequency.setValueAtTime(f,t);o.frequency.exponentialRampToValueAtTime(f/4,t+.12);g.gain.setValueAtTime(.8,t);g.gain.exponentialRampToValueAtTime(.001,t+.15);o.connect(g);g.connect(ac.destination);n.start(t);o.start(t);o.stop(t+.16)}
function comeca(){const nm=$('nome').value.trim();if(!nm){$('nome').placeholder='Digite seu nome!';$('nome').focus();return}const pa=$('pais').value.trim();if(!pa){$('pais').options[0].text='Escolha seu país!';$('pais').focus();return}pais=pa;try{localStorage.setItem('pais',pa)}catch(e){}nick=nm;$('quem').textContent=nm;try{localStorage.setItem('nome',nm)}catch(e){}reset();try{ac=ac||new(window.AudioContext||window.webkitAudioContext)();ac.resume()}catch(e){}estado='jogo';$('ini').hidden=$('fim').hidden=true;$('hud').hidden=$('setas').hidden=false;$('cron').textContent='00:00';document.activeElement.blur()}
document.querySelectorAll('#setas button').forEach(b=>b.onpointerdown=e=>{e.stopPropagation();e.preventDefault();acao(b.dataset.a)});
const abre=id=>['ini','pers','skins','mapas','rank','fim'].forEach(k=>$(k).hidden=k!=id);
function marca(){document.querySelectorAll('#gp button,#gs button').forEach(b=>b.className=+b.dataset.i==sel||b.parentNode.id=='gp'&&b.dataset.i==CH[sel].de?'sel':'');[...$('gm').children].forEach((b,i)=>b.className=i==mapa?'sel':'')}
{const s=new T.Scene(),c=new T.PerspectiveCamera(36,.75,.1,20);s.add(new T.HemisphereLight(0xffffff,0x776688,1.15));c.position.set(0,1.5,4);c.lookAt(0,1.15,0);ren.setSize(180,240,false);CH.forEach((q,i)=>{const p=cria(i);s.add(p.boy);ren.render(s,c);const url=ren.domElement.toDataURL(),bt=(g,extra,fn)=>{const b=document.createElement('button');b.innerHTML=`<img alt="" src="${url}">${q.n}${extra}`;b.dataset.i=i;b.onclick=fn;$(g).append(b);return b},esc=()=>{usa(i);marca();abre('ini')};
 const sk=CH.some(o=>o.de==i),ver=()=>{[...$('gs').children].forEach(b=>b.hidden=b.dataset.de!=i);marca();abre('skins')};if(!q.de)bt('gp',sk?' 👕':'',sk?ver:esc);if(sk||q.de)bt('gs','',esc).dataset.de=q.de||i;s.remove(p.boy)});resize()}
[...$('gm').children].forEach((b,i)=>b.onclick=()=>{usaMapa(i);reset();marca();abre('ini')});
$('bp').onclick=()=>{marca();abre('pers')};$('bm').onclick=()=>{marca();abre('mapas')};
document.querySelectorAll('.volta').forEach(b=>b.onclick=()=>abre('ini'));
const flag=c=>/^[A-Z]{2}$/.test(c)?String.fromCodePoint(...[...c].map(x=>127397+x.charCodeAt())):'🏳️',dn=new Intl.DisplayNames(['pt-BR'],{type:'region'});
'BR PT AO MZ CV GW ST TL AR UY PY CL BO PE CO VE EC MX US CA CU DO GT HN SV NI CR PA ES FR IT DE GB IE NL BE CH AT PL SE NO DK FI GR UA RU TR RO HU CZ HR RS JP CN KR IN ID PH TH VN PK BD SA AE IL IR IQ EG MA DZ TN NG GH SN CI CM ZA KE ET AU NZ'.split(' ').map(c=>[dn.of(c),c]).sort((a,b)=>a[0].localeCompare(b[0],'pt')).forEach(([n,c])=>$('pais').add(new Option(flag(c)+' '+n,c)));
let db=null,nick='',pais='';try{$('nome').value=localStorage.getItem('nome')||'';$('pais').value=localStorage.getItem('pais')||''}catch(e){}
if(window.claude&&claude.use)claude.use('db').then(d=>db=d).catch(()=>{});
const fmt=t=>[t/60,t%60].map(v=>String(v|0).padStart(2,'0')).join(':');
const local=()=>{try{return JSON.parse(localStorage.getItem('top'))||{}}catch(e){return{}}};
async function salva(nm,t){const id='n'+Array.from(nm.toLowerCase(),c=>c.codePointAt(0).toString(36)).join('-'),l=local();{const v=l[id]&&l[id].t>t?l[id].t:t;l[id]={n:nm,t:v,p:pais};try{localStorage.setItem('top',JSON.stringify(l))}catch(e){}}
 if(!db)return;try{const r=db.doc('rank/'+id),s=await r.get();const old=s.exists?s.data().t:0;if(!s.exists||t>old||s.data().p!==pais)await r.set({n:nm,t:Math.max(t,old),p:pais})}catch(e){}}
async function mostra(){abre('rank');$('aviso').textContent='Carregando…';let L=null;try{if(db)L=(await db.collection('rank').orderBy('t','desc').limit(50).get()).docs.map(d=>d.data())}catch(e){}
 $('aviso').textContent=L?'':'Ranking só deste aparelho';L=L||Object.values(local()).sort((a,b)=>b.t-a.t).slice(0,50);L.sort((a,b)=>String(a.n).localeCompare(String(b.n),'pt'));$('lista').replaceChildren(...L.map(o=>{const li=document.createElement('li');li.textContent=o.n+' — '+fmt(o.t)+' — '+flag(o.p);return li}))}
$('br').onclick=mostra;
$('menu').onclick=()=>{reset();estado='ini';abre('ini');$('hud').hidden=true};
const pontos=()=>Math.floor(andou)+bonus;
function perde(){estado='fim';salva(nick,Math.floor(tempo));let rec=0;try{rec=+localStorage.getItem('rec')||0;localStorage.setItem('rec',Math.max(rec,pontos()))}catch(e){}
 $('res').innerHTML=`Pontuação: ${pontos()}<br>Moedas: ${coins}<br>Tempo: ${$('cron').textContent}<br>Recorde: ${Math.max(rec,pontos())}`;$('fim').hidden=false;$('setas').hidden=true;$('mag').textContent=''}
$('jogar').onclick=$('denovo').onclick=comeca;
let chao=0;
function acao(a){if(estado!='jogo')return;
 if(a=='e'&&lane>0){lant=lane--;bate(320)}if(a=='d'&&lane<2){lant=lane++;bate(320)}
 if(a=='c'&&py<=chao+.1){vy=13;desliza=0;bate(480)}
 if(a=='b'){desliza=.75;bate(200);if(py>chao+.1)vy=-18}}
addEventListener('keydown',e=>{const a={arrowleft:'e',a:'e',arrowright:'d',d:'d',arrowup:'c',w:'c',' ':'c',arrowdown:'b',s:'b'}[e.key.toLowerCase()];if(a&&!/INPUT|SELECT/.test(e.target.tagName)){e.preventDefault();if(!e.repeat)acao(a)}});
let ini=null;
addEventListener('pointerdown',e=>ini=[e.clientX,e.clientY]);
addEventListener('pointermove',e=>{if(!ini)return;const x=e.clientX-ini[0],y=e.clientY-ini[1];if(Math.max(Math.abs(x),Math.abs(y))<28)return;acao(Math.abs(x)>Math.abs(y)?(x<0?'e':'d'):(y<0?'c':'b'));ini=null});
addEventListener('pointerup',()=>ini=null);addEventListener('pointercancel',()=>ini=null);

function passo(dt){
 tempo+=dt;vel=Math.min(36,15+tempo*.22);const dz=vel*dt;andou+=dz;dist+=dz;
 if(dist>=prox){fileira();prox=dist+Math.max(24,vel*1.1)}
 for(const g of rola){g.position.z+=dz;if(g.position.z>18)g.position.z-=LEN}
 px+=((lane-1)*2.5-px)*Math.min(1,dt*14);
 ima=Math.max(0,ima-dt);tonto=Math.max(0,tonto-dt);invul-=dt;desliza=Math.max(0,desliza-dt);
 const h=desliza?.68:1.55;chao=0;
 for(let i=objs.length-1;i>=0;i--){const o=objs[i],p=o.g.position;p.z+=dz+(o.vem?10*dt:0);
  const dx=Math.abs(px-p.x);
  if(o.tipo=='trem'){
   const frente=p.z+o.len/2;let hit=false;
   if(dx<1.2){
    if(p.z-o.len/2<.3&&frente>-.3){if(py>=H-.25)chao=H;else hit=true}
    else if(o.rampa&&frente<=0&&frente+RAMPA>0){const y=H*(frente+RAMPA)/RAMPA;if(y-py>1.3)hit=true;else chao=Math.max(chao,y)}}
   if(hit&&invul<=0){if(tonto>0)return perde();tonto=5;invul=1;bate(110);
    if(Math.abs(px-(lane-1)*2.5)>.15)lane=lant;else{scene.remove(o.g);objs.splice(i,1);continue}}
  }else if(o.tipo=='baixa'||o.tipo=='alta'){
   if(dx<1.1&&Math.abs(p.z)<.6&&(o.tipo=='baixa'?py<.8:py+h>1.25&&py<2))return perde()
  }else{
   o.g.rotation.y+=dt*4;
   if(ima&&o.tipo=='moeda'&&p.z>-14&&p.z<3){const k=Math.min(1,dt*12);p.x+=(px-p.x)*k;p.y+=(py+.9-p.y)*k;p.z+=(0-p.z)*k}
   if(Math.abs(px-p.x)<.9&&Math.abs(p.z)<1&&Math.abs(py+h/2-p.y)<1.3){
    if(o.tipo=='moeda'){coins++;bonus+=10}else if(o.tipo=='presente')bonus+=100;else ima=8;
    scene.remove(o.g);objs.splice(i,1);continue}}
  if(p.z-(o.len||0)/2>14){scene.remove(o.g);objs.splice(i,1)}}
 vy-=40*dt;py+=vy*dt;if(py<=chao){py=chao;vy=0}
}
let ant=0,noAr=false,amassa=0,nf=0;
function loop(t){requestAnimationFrame(loop);const dt=Math.min(.05,(t-ant)/1000||0);ant=t;
 if(estado=='jogo'){for(let i=0;i<3&&estado=='jogo';i++)passo(dt/3);
  $('pts').textContent=pontos();$('cron').textContent=[tempo/60,tempo%60].map(v=>String(v|0).padStart(2,'0')).join(':');$('moe').textContent='🪙 '+coins;$('mag').textContent=ima&&estado=='jogo'?'🧲 Ímã '+Math.ceil(ima)+'s':'';if(tonto&&estado=='jogo')$('mag').textContent+=' 💫 Tonto '+Math.ceil(tonto)+'s'}
 const ar=py>chao+.05,menu=estado=='ini';
 if(estado!='fim'){fase+=dt*(menu?3:vel*.75);
  const s=Math.sin(fase),k=Math.min(1,dt*16),vai=(o,v)=>o.rotation.x+=(v-o.rotation.x)*k;
  [0,1].forEach(i=>{const q=i?-1:1;vai(pernas[i],menu?0:desliza?-.15*q:ar?(i?.5:-1.1):s*q*1.1);vai(bracos[i],menu?s*.06*q:desliza?.7:ar?-2.3:-s*q*1.3);
   const c=Math.cos(fase)*q;vai(pernas[i].j,menu?0:desliza?.15:ar?1.5:Math.max(0,-c)*1.7+.2);vai(bracos[i].j,menu?-.2:desliza?-.3:ar?-.5:-1.2+c*.4);bracos[i].rotation.z=-q*(menu?.18:ar?.8:.2+Math.abs(s)*.15)});
  if(noAr&&!ar)amassa=.22;noAr=ar;amassa*=Math.max(0,1-dt*9);body.scale.y=1-amassa+(ar?.07:0);body.rotation.y=menu||desliza?0:s*.2;
  if(CH[sel].mont)pernas.forEach((p,i)=>{p.rotation.x=0;p.j.rotation.x=.15;p.rotation.z=(i?1:-1)*(CH[sel].mont>1?.7:.1)});
  vai(body,menu?0:desliza?-1.3:ar?.1:.18);body.position.y+=((desliza?.3:menu?s*.02:Math.abs(s)*.16)-body.position.y)*k;}
 boy.position.set(px,py,0);boy.rotation.y=menu?0:Math.PI;
 sombra.position.set(px,chao+.04,0);estrelas.visible=estado=='jogo'&&tonto>0;estrelas.position.set(px,py+(desliza?1.1:2.15),0);estrelas.rotation.y=t/150;boy.rotation.z=estrelas.visible?Math.sin(t/90)*.14:menu?0:((lane-1)*2.5-px)*.14;
 if(menu){cam.position.set(0,1.9,4.6);cam.lookAt(0,.5,0)}else{cam.position.set(px*.65,py*.7+4.4,6.8);cam.lookAt(px*.45,py*.7+1.2,-6)}
 luzes.forEach((l,i)=>l.color.setHSL([.98,.37,.13][i],1,Math.sin(t/250+i*2)>0?.62:.28));
 for(let i=0;i<N*3;i+=3){pos[i+1]-=dt*(1+i%5*.3);pos[i]+=Math.sin(t/900+i)*dt*.3;if(pos[i+1]<0)pos[i+1]=18}
 nG.attributes.position.needsUpdate=true;tempestade(dt);
 ren.render(scene,cam)}
reset();requestAnimationFrame(loop);
</script></body></html>

