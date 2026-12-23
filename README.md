<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
<title>婚礼现场 3D 快速布置</title>
<style>
*{box-sizing:border-box;margin:0;padding:0;font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif}
body{overflow:hidden;background:#111;color:#fff}
#app{display:flex;width:100vw;height:100vh}
#sidebar{width:300px;background:rgba(22,22,28,.96);padding:16px;overflow-y:auto;display:flex;flex-direction:column;gap:14px;border-right:1px solid #333}
#view{flex:1;position:relative}
canvas{display:block;width:100%;height:100%}
h1{font-size:18px;background:linear-gradient(90deg,#ffd6e8,#fff);-webkit-background-clip:text;-webkit-text-fill-color:transparent}
.group{background:#2a2a33;border-radius:12px;padding:12px}
.group h3{font-size:14px;margin-bottom:10px;color:#ffd6e8}
.btn{border:none;border-radius:10px;padding:10px 12px;background:#3b82f6;color:#fff;font-size:14px;cursor:pointer;transition:.2s}
.btn:hover{filter:brightness(1.15)}
.btn.secondary{background:#444}
.btn.pink{background:#ec4899}
.btn.success{background:#10b981}
.btn.warn{background:#f59e0b;color:#111}
.row{display:flex;gap:8px;flex-wrap:wrap}
.row>*{flex:1;min-width:70px}
.item{padding:8px;border-radius:8px;background:#333;text-align:center;font-size:13px;cursor:pointer}
.item:hover{background:#444}
.item.active{outline:2px solid #ec4899}
input[type=range]{width:100%}
label{font-size:13px;color:#ccc;display:block;margin:6px 0}
#tip{position:absolute;left:12px;bottom:12px;background:rgba(0,0,0,.55);padding:8px 10px;border-radius:8px;font-size:12px}
#rec{position:absolute;top:12px;right:12px;display:none;align-items:center;gap:8px;background:#dc2626;padding:8px 12px;border-radius:999px;font-size:13px}
.dot{width:10px;height:10px;border-radius:50%;background:#fff;animation:pulse 1s infinite}
@keyframes pulse{50%{opacity:.3}}
#mobileToggle{display:none}
@media(max-width:768px){
#app{flex-direction:column}
#sidebar{position:absolute;z-index:10;bottom:0;left:0;right:0;width:100%;max-height:52vh;border-right:none;border-top:1px solid #333;transform:translateY(100%);transition:.3s}
#sidebar.open{transform:translateY(0)}
#mobileToggle{display:block;position:absolute;z-index:11;bottom:16px;right:16px;padding:14px;border-radius:50%;background:#ec4899;border:none;color:#fff;font-size:18px}
}
</style>
</head>
<body>
<div id="app">
  <div id="sidebar">
    <h1>婚礼 3D 布置台</h1>

    <div class="group">
      <h3>场景</h3>
      <div class="row">
        <button class="btn" onclick="setScene('hall')">室内宴会厅</button>
        <button class="btn" onclick="setScene('outdoor')">户外草坪</button>
      </div>
    </div>

    <div class="group">
      <h3>摆件库（点击添加）</h3>
      <div class="row" id="palette"></div>
    </div>

    <div class="group">
      <h3>选中物件</h3>
      <div class="row">
        <button class="btn secondary" onclick="rotateSel()">旋转</button>
        <button class="btn secondary" onclick="delSel()">删除</button>
      </div>
      <label>缩放 <input type="range" id="scale" min="0.2" max="3" step="0.05" value="1"></label>
      <label>颜色 <input type="color" id="color" value="#ffffff"></label>
    </div>

    <div class="group">
      <h3>图片生成模型</h3>
      <input type="file" id="imgInput" accept="image/*" class="btn secondary">
      <div class="row" style="margin-top:8px">
        <button class="btn pink" onclick="imageToModel('relief')">浮雕立体</button>
        <button class="btn pink" onclick="imageToModel('card')">立牌剪影</button>
      </div>
      <p style="font-size:12px;color:#aaa;margin-top:6px">高精度真实建模需接 AI 接口；本地先做图片浮雕/立牌。</p>
    </div>

    <div class="group">
      <h3>导入素材</h3>
      <input type="file" id="modelInput" accept=".glb,.gltf,.obj" class="btn secondary">
      <p style="font-size:12px;color:#aaa;margin-top:6px">3ds Max / SketchUp：先导出 GLB，再导入。</p>
    </div>

    <div class="group">
      <h3>动画 & 视频</h3>
      <div class="row">
        <button class="btn success" onclick="playTour()">播放运镜</button>
        <button class="btn warn" onclick="toggleRecord()">录制导出视频</button>
      </div>
    </div>

    <div class="group">
      <h3>分享 / 部署</h3>
      <button class="btn secondary" onclick="copyCode()">复制全部源码</button>
      <p style="font-size:12px;color:#aaa;margin-top:6px">放到 Netlify / Vercel / GitHub Pages 即可公网访问、二传二改。</p>
    </div>
  </div>

  <div id="view">
    <div id="rec"><span class="dot"></span>REC</div>
    <div id="tip">左键旋转 · 滚轮缩放 · 右键平移 · 点选摆件后拖动</div>
  </div>
</div>
<button id="mobileToggle" onclick="document.getElementById('sidebar').classList.toggle('open')">☰</button>

<script src="https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.160.0/examples/js/controls/OrbitControls.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.160.0/examples/js/loaders/GLTFLoader.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.160.0/examples/js/loaders/OBJLoader.js"></script>

<script>
let scene,camera,renderer,controls,selected=null,recorder,chunks=[],tour=false;
const view=document.getElementById('view');

function init(){
  scene=new THREE.Scene();
  scene.background=new THREE.Color(0xf2f5ff);
  camera=new THREE.PerspectiveCamera(60,view.clientWidth/view.clientHeight,.1,200);
  camera.position.set(8,6,10);
  renderer=new THREE.WebGLRenderer({antialias:true,preserveDrawingBuffer:true});
  renderer.setPixelRatio(Math.min(devicePixelRatio,2));
  renderer.shadowMap.enabled=true;
  view.appendChild(renderer.domElement);
  controls=new THREE.OrbitControls(camera,renderer.domElement);
  controls.enableDamping=true;
  controls.maxPolarAngle=Math.PI/2.05;
  addLights();
  setScene('hall');
  buildPalette();
  bindEvents();
  animate();
}
function addLights(){
  scene.add(new THREE.HemisphereLight(0xffffff,0x8899bb,.8));
  const sun=new THREE.DirectionalLight(0xffffff,1.1);
  sun.position.set(8,12,6);sun.castShadow=true;
  sun.shadow.mapSize.set(2048,2048);
  scene.add(sun);
}
let envGroup;
function clearGroup(g){while(g.children.length)g.remove(g.children[0])}
function setScene(type){
  if(envGroup)scene.remove(envGroup);
  envGroup=new THREE.Group();scene.add(envGroup);
  if(type==='hall'){
    const floor=new THREE.Mesh(new THREE.PlaneGeometry(30,30),new THREE.MeshStandardMaterial({color:0xe8e2d8,roughness:.7}));
    floor.rotation.x=-Math.PI/2;floor.receiveShadow=true;envGroup.add(floor);
    const wallMat=new THREE.MeshStandardMaterial({color:0xf5f0ea});
    [[0,3,-10,30,6,.3],[0,3,10,30,6,.3],[-10,3,0,.3,6,20],[10,3,0,.3,6,20]].forEach(p=>{
      const w=new THREE.Mesh(new THREE.BoxGeometry(p[3],p[4],p[5]),wallMat);
      w.position.set(p[0],p[1],p[2]);w.receiveShadow=true;envGroup.add(w);
    });
    const stage=new THREE.Mesh(new THREE.BoxGeometry(8,.4,3),new THREE.MeshStandardMaterial({color:0xffffff}));
    stage.position.set(0,.2,-6);stage.castShadow=true;envGroup.add(stage);
  }else{
    const grass=new THREE.Mesh(new THREE.PlaneGeometry(40,40),new THREE.MeshStandardMaterial({color:0x74a85c,roughness:.9}));
    grass.rotation.x=-Math.PI/2;grass.receiveShadow=true;envGroup.add(grass);
    const path=new THREE.Mesh(new THREE.PlaneGeometry(2.2,12),new THREE.MeshStandardMaterial({color:0xf3e9d2}));
    path.rotation.x=-Math.PI/2;path.position.set(0,.01,1);envGroup.add(path);
    for(let i=0;i<12;i++){
      const t=new THREE.Mesh(new THREE.CylinderGeometry(.15,.2,1.2),new THREE.MeshStandardMaterial({color:0x6b4423}));
      t.position.set(-14+Math.random()*28,.6,-12-Math.random()*6);envGroup.add(t);
      const c=new THREE.Mesh(new THREE.ConeGeometry(1.2,2.4),new THREE.MeshStandardMaterial({color:0x2f6b35}));
      c.position.set(t.position.x,2,t.position.z);envGroup.add(c);
    }
  }
}
const items=[
 ['花拱门',()=>makeArch()],
 ['主桌',()=>makeTable(2.4,1.1)],
 ['圆桌',()=>makeTable(1.2,1.2,true)],
 ['椅子',()=>makeChair()],
 ['路引花',()=>makeFlowerStand()],
 ['蜡烛',()=>makeCandle()],
 ['舞台背景',()=>makeBackdrop()],
 ['气球组',()=>makeBalloons()],
 ['T台',()=>makeRunway()],
 ['吊灯',()=>makeChandelier()]
];
function buildPalette(){
  const p=document.getElementById('palette');p.innerHTML='';
  items.forEach(([name,fn])=>{
    const d=document.createElement('div');d.className='item';d.textContent=name;
    d.onclick=()=>{const o=fn();o.position.set((Math.random()-.5)*4,0,(Math.random()-.5)*4);scene.add(o);select(o)};
    p.appendChild(d);
  });
}
function mat(c=0xffffff,r=.6){return new THREE.MeshStandardMaterial({color:c,roughness:r,metalness:.05})}
function shadow(m){m.castShadow=true;m.receiveShadow=true;return m}
function makeArch(){
  const g=new THREE.Group();
  const m=mat(0xf8f8f8,.4);
  const l=new THREE.Mesh(new THREE.TorusGeometry(1.4,.12,16,48,Math.PI),m);
  l.position.y=1.2;shadow(l);g.add(l);
  for(let i=0;i<18;i++){
    const a=Math.PI*i/17;
    const f=new THREE.Mesh(new THREE.SphereGeometry(.13,12,10),mat([0xff8fb1,0xffd1dc,0xffffff][i%3],.8));
    f.position.set(Math.cos(a)*1.4,1.2+Math.sin(a)*1.4,0);shadow(f);g.add(f);
  }
  return g;
}
function makeTable(w,h,round){
  const g=new THREE.Group();
  const top=round?new THREE.Mesh(new THREE.CylinderGeometry(w/2,w/2,.12,32),mat(0xffffff)):new THREE.Mesh(new THREE.BoxGeometry(w,.12,w*.55),mat(0xffffff));
  top.position.y=h;shadow(top);g.add(top);
  const leg=new THREE.Mesh(new THREE.CylinderGeometry(.08,.08,h),mat(0xdddddd));
  leg.position.y=h/2;shadow(leg);g.add(leg);
  return g;
}
function makeChair(){
  const g=new THREE.Group();
  const s=new THREE.Mesh(new THREE.BoxGeometry(.5,.08,.5),mat(0xfafafa));s.position.y=.45;shadow(s);g.add(s);
  const b=new THREE.Mesh(new THREE.BoxGeometry(.5,.55,.08),mat(0xfafafa));b.position.set(0,.75,-.22);shadow(b);g.add(b);
  return g;
}
function makeFlowerStand(){
  const g=new THREE.Group();
  const p=new THREE.Mesh(new THREE.CylinderGeometry(.05,.07,1),mat(0x888888));p.position.y=.5;g.add(p);
  for(let i=0;i<7;i++){const f=new THREE.Mesh(new THREE.SphereGeometry(.12,10,8),mat(i%2?0xffb6c1:0xffffff,.8));f.position.set((Math.random()-.5)*.4,1+Math.random()*.3,(Math.random()-.5)*.4);g.add(f)}
  return g;
}
function makeCandle(){
  const g=new THREE.Group();
  const c=new THREE.Mesh(new THREE.CylinderGeometry(.06,.06,.35),mat(0xfff6cc));c.position.y=.18;g.add(c);
  const fire=new THREE.Mesh(new THREE.SphereGeometry(.05,8,8),new THREE.MeshBasicMaterial({color:0xffaa33}));fire.position.y=.4;g.add(fire);
  return g;
}
function makeBackdrop(){
  const g=new THREE.Group();
  const b=new THREE.Mesh(new THREE.BoxGeometry(4,2.6,.1),mat(0xffe4ec,.9));b.position.y=1.3;shadow(b);g.add(b);
  const f=new THREE.Mesh(new THREE.TorusGeometry(.7,.08,12,40),mat(0xec4899));f.position.set(0,1.5,.08);g.add(f);
  return g;
}
function makeBalloons(){
  const g=new THREE.Group();
  for(let i=0;i<8;i++){const b=new THREE.Mesh(new THREE.SphereGeometry(.22,16,12),mat([0xff6b9d,0xffd700,0x87cefa][i%3],.3));b.position.set((Math.random()-.5)*1.6,1.2+Math.random()*1.4,(Math.random()-.5)*1.6);shadow(b);g.add(b)}
  return g;
}
function makeRunway(){
  const r=new THREE.Mesh(new THREE.BoxGeometry(1.8,.12,8),mat(0xffffff,.5));r.position.y=.06;shadow(r);return r;
}
function makeChandelier(){
  const g=new THREE.Group();
  const ring=new THREE.Mesh(new THREE.TorusGeometry(.8,.04,10,32),mat(0xffd700,.2));ring.rotation.x=Math.PI/2;ring.position.y=3;g.add(ring);
  for(let i=0;i<8;i++){const l=new THREE.Mesh(new THREE.SphereGeometry(.07,8,8),new THREE.MeshBasicMaterial({color:0xfff2cc}));const a=i/8*Math.PI*2;l.position.set(Math.cos(a)*.8,3,Math.sin(a)*.8);g.add(l)}
  return g;
}
function select(o){
  selected=o;
  document.getElementById('scale').value=o.scale.x;
}
function rotateSel(){if(selected)selected.rotation.y+=Math.PI/8}
function delSel(){if(selected){scene.remove(selected);selected=null}}
document.getElementById('scale').oninput=e=>{if(selected)selected.scale.setScalar(+e.target.value)};
document.getElementById('color').oninput=e=>{if(selected)selected.traverse(m=>{if(m.isMesh)m.material.color.set(e.target.value)})};

const ray=new THREE.Raycaster(),mouse=new THREE.Vector2();
let drag=false;
function bindEvents(){
  renderer.domElement.addEventListener('pointerdown',e=>{
    mouse.x=e.clientX/window.innerWidth*2-1;
    mouse.y=-(e.clientY/window.innerHeight)*2+1;
    ray.setFromCamera(mouse,camera);
    const hits=ray.intersectObjects(scene.children,true);
    if(hits.length){
      let o=hits[0].object;
      while(o.parent&&!o.userData.isRoot&&o!==scene)o=o.parent;
      select(o);drag=true;
    }
  });
  window.addEventListener('pointermove',e=>{
    if(!drag||!selected)return;
    mouse.x=e.clientX/window.innerWidth*2-1;
    mouse.y=-(e.clientY/window.innerHeight)*2+1;
    ray.setFromCamera(mouse,camera);
    const p=new THREE.Plane(new THREE.Vector3(0,1,0),0);
    const pt=new THREE.Vector3();
    if(ray.ray.intersectPlane(p,pt)){selected.position.x=pt.x;selected.position.z=pt.z}
  });
  window.addEventListener('pointerup',()=>drag=false);
  window.addEventListener('resize',()=>{
    camera.aspect=view.clientWidth/view.clientHeight;camera.updateProjectionMatrix();
    renderer.setSize(view.clientWidth,view.clientHeight);
  });
  document.getElementById('imgInput').onchange=handleImage;
  document.getElementById('modelInput').onchange=handleModel;
}
let imgData=null;
function handleImage(e){
  const f=e.target.files[0];if(!f)return;
  const r=new FileReader();
  r.onload=ev=>{imgData=ev.target.result;new THREE.TextureLoader().load(imgData,t=>{t.colorSpace=THREE.SRGBColorSpace;window.imgTex=t})};
  r.readAsDataURL(f);
}
function imageToModel(mode){
  if(!window.imgTex)return alert('先选图片');
  const g=new THREE.Group();
  if(mode==='card'){
    const geo=new THREE.PlaneGeometry(1.6,2.2);
    const m=new THREE.Mesh(geo,new THREE.MeshStandardMaterial({map:window.imgTex,side:THREE.DoubleSide,transparent:true}));
    m.position.y=1.1;g.add(m);
    const base=new THREE.Mesh(new THREE.BoxGeometry(1.8,.12,.5),mat(0xffffff));base.position.y=.06;g.add(base);
  }else{
    const geo=new THREE.PlaneGeometry(1.6,2.2,40,40);
    const pos=geo.attributes.position;
    for(let i=0;i<pos.count;i++){
      const x=pos.getX(i),y=pos.getY(i);
      pos.setZ(i,Math.max(0,(1-Math.sqrt(x*x+y*y)/1.5))*.18);
    }
    geo.computeVertexNormals();
    const m=new THREE.Mesh(geo,new THREE.MeshStandardMaterial({map:window.imgTex,side:THREE.DoubleSide}));
    m.position.y=1.1;m.castShadow=true;g.add(m);
  }
  scene.add(g);select(g);
}
function handleModel(e){
  const f=e.target.files[0];if(!f)return;
  const url=URL.createObjectURL(f);
  if(f.name.endsWith('.obj')){
    new THREE.OBJLoader().load(url,o=>{scene.add(o);select(o)})
  }else{
    new THREE.GLTFLoader().load(url,g=>{scene.add(g.scene);select(g.scene)})
  }
}
function playTour(){
  tour=true;let t=0;
  (function step(){
    if(!tour)return;
    t+=.01;
    camera.position.x=Math.sin(t)*9;
    camera.position.z=Math.cos(t)*9;
    camera.position.y=4.5+Math.sin(t*.7)*1.2;
    controls.target.set(0,1.2,-2);
    if(t<Math.PI*2)requestAnimationFrame(step);else tour=false;
  })();
}
function toggleRecord(){
  if(recorder&&recorder.state==='recording'){recorder.stop();return}
  const stream=renderer.domElement.captureStream(30);
  recorder=new MediaRecorder(stream,{mimeType:'video/webm'});
  chunks=[];
  recorder.ondataavailable=e=>chunks.push(e.data);
  recorder.onstop=()=>{
    const a=document.createElement('a');
    a.href=URL.createObjectURL(new Blob(chunks,{type:'video/webm'}));
    a.download='婚礼布置动画.webm';a.click();
    document.getElementById('rec').style.display='none';
  };
  recorder.start();
  document.getElementById('rec').style.display='flex';
  playTour();
  setTimeout(()=>recorder.stop(),8000);
}
function copyCode(){
  navigator.clipboard.writeText(document.documentElement.outerHTML).then(()=>alert('源码已复制'));
}
function animate(){
  requestAnimationFrame(animate);
  controls.update();
  renderer.render(scene,camera);
}
init();
</script>
</body>
</html>
