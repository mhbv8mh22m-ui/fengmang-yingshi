# fengmang-yingshi<!DOCTYPE html>

<html lang="zh-CN">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">

<meta name="theme-color" content="#10131d">

<title>锋芒影视 6.0</title>

<style>

:root{--bg:#10131d;--panel:#1a2030;--card:#222a3c;--text:#f4f6ff;--muted:#9ba6bd;--accent:#55d6be;--line:#30394d}

*{box-sizing:border-box}

body{margin:0;background:var(--bg);color:var(--text);font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif}

header{position:sticky;top:0;z-index:5;background:#121725ee;backdrop-filter:blur(16px);padding:15px 16px;border-bottom:1px solid var(--line)}

.brand{font-size:23px;font-weight:800;letter-spacing:1px}

.brand span{color:var(--accent)}

.sub{font-size:11px;color:var(--muted);margin-top:4px}

nav{display:flex;gap:8px;overflow:auto;padding:12px 12px 4px;position:sticky;top:66px;background:var(--bg);z-index:4}

nav button,.btn{border:1px solid var(--line);background:var(--panel);color:var(--text);padding:9px 14px;border-radius:20px;white-space:nowrap}

nav button.active,.btn.primary{background:var(--accent);color:#09221e;border-color:var(--accent);font-weight:700}

main{padding:14px;max-width:1100px;margin:auto}

h2{font-size:18px;margin:12px 0}

.muted{color:var(--muted);font-size:13px}

.toolbar{display:flex;gap:8px;flex-wrap:wrap;margin:12px 0}

input,select{background:var(--panel);border:1px solid var(--line);color:var(--text);padding:12px;border-radius:12px;min-width:0}

input{flex:1;width:100%}

button{cursor:pointer;font-size:14px}

.grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:11px}

.item{background:var(--card);border:1px solid var(--line);border-radius:13px;overflow:hidden;min-width:0}

.poster{width:100%;aspect-ratio:2/2.8;object-fit:cover;background:#30394d;display:block}

.info{padding:9px}

.name{font-size:13px;font-weight:650;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}

.meta{font-size:11px;color:var(--muted);margin-top:5px}

.item button{margin:7px 4px 8px 0;padding:6px 9px;border-radius:8px;border:1px solid var(--line);background:#30394d;color:white}

.panel{background:var(--panel);border:1px solid var(--line);border-radius:15px;padding:14px;margin:12px 0}

#player{width:100%;max-height:55vh;background:#000;border-radius:13px}

.hidden{display:none!important}

.channel{display:flex;align-items:center;justify-content:space-between;gap:10px;padding:12px;border-bottom:1px solid var(--line)}

.channel:last-child{border:0}

.empty{text-align:center;padding:35px 10px;color:var(--muted)}

small{color:var(--muted)}

footer{text-align:center;padding:25px;color:var(--muted);font-size:12px}

@media(min-width:650px){.grid{grid-template-columns:repeat(5,minmax(0,1fr))}}

@media(max-width:360px){.grid{grid-template-columns:repeat(2,minmax(0,1fr))}}

</style>

</head>

<body>

<header>

 <div class="brand">锋芒<span>影视</span> 6.0</div>

 <div class="sub">LIVE · MOVIE · SERIES · YOUR MEDIA CENTER</div>

</header>

<nav id="nav">

 <button class="active" data-page="home">首页</button>

 <button data-page="live">电视直播</button>

 <button data-page="movie">电影</button>

 <button data-page="tv">电视剧</button>

 <button data-page="fav">收藏</button>

 <button data-page="history">历史</button>

 <button data-page="manage">订阅管理</button>

</nav>

<main>

<section id="home" class="page">

 <div class="panel">

  <h2>欢迎使用锋芒影视</h2>

  <div class="muted">添加你的 M3U / M3U8 直播源或 JSON 点播源，自动整理媒体内容。</div>

  <div class="toolbar">

   <button class="btn primary" onclick="showPage('manage')">＋ 添加资源</button>

   <button class="btn" onclick="showPage('live')">进入直播</button>

  </div>

 </div>

 <h2>最近添加</h2>

 <div id="recent" class="grid"></div>

</section>

<section id="live" class="page hidden">

 <h2>电视直播</h2>

 <div class="toolbar"><input id="liveSearch" placeholder="搜索频道…" oninput="renderLive()"></div>

 <div id="liveList" class="panel"></div>

</section>

<section id="movie" class="page hidden">

 <h2>电影</h2>

 <div class="toolbar"><input id="movieSearch" placeholder="搜索电影…" oninput="renderMedia('movie')"></div>

 <div id="movieList" class="grid"></div>

</section>

<section id="tv" class="page hidden">

 <h2>电视剧</h2>

 <div class="toolbar"><input id="tvSearch" placeholder="搜索电视剧…" oninput="renderMedia('tv')"></div>

 <div id="tvList" class="grid"></div>

</section>

<section id="fav" class="page hidden">

 <h2>我的收藏</h2>

 <div id="favList" class="grid"></div>

</section>

<section id="history" class="page hidden">

 <h2>播放历史</h2>

 <div class="toolbar"><button class="btn" onclick="clearHistory()">清空历史</button></div>

 <div id="historyList" class="grid"></div>

</section>

<section id="manage" class="page hidden">

 <h2>资源管理</h2>

 <div class="panel">

  <h3>添加资源地址</h3>

  <input id="sourceName" placeholder="资源名称，例如：我的影视源">

  <div style="height:9px"></div>

  <input id="sourceUrl" placeholder="粘贴 M3U / M3U8 / JSON 地址">

  <div class="toolbar">

   <select id="sourceType">

    <option value="auto">自动识别格式</option>

    <option value="m3u">M3U / M3U8</option>

    <option value="json">JSON 点播</option>

   </select>

   <button class="btn primary" onclick="addSource()">添加并读取</button>

  </div>

  <small>提示：仅添加你有权使用的合法资源。部分源可能因跨域限制无法读取。</small>

 </div>

 <div class="panel">

  <h3>本地文件导入</h3>

  <input type="file" id="localFile" accept=".m3u,.m3u8,.json,.txt" onchange="importFile(event)">

  <small>支持从 iPhone 文件 App 选择 M3U 或 JSON 文件。</small>

 </div>

 <h3>已添加的资源</h3>

 <div id="sourceList" class="panel"></div>

</section>

<div id="playerPanel" class="panel hidden">

 <div class="toolbar" style="justify-content:space-between">

  <strong id="playingTitle">正在播放</strong>

  <button class="btn" onclick="closePlayer()">关闭播放器</button>

 </div>

 <video id="player" controls playsinline webkit-playsinline></video>

 <div class="toolbar">

  <select id="lineSelect" onchange="switchLine()"><option value="0">线路 1</option></select>

  <select id="speedSelect" onchange="setSpeed()">

   <option value="1">速度 1.0x</option><option value="1.25">1.25x</option>

   <option value="1.5">1.5x</option><option value="2">2.0x</option>

  </select>

  <button class="btn" onclick="retryPlay()">重新播放</button>

 </div>

 <small id="playMessage">如果无法播放，请尝试切换线路或检查资源地址。</small>

</div>

</main>

<footer>锋芒影视 6.0 · 个人媒体播放器</footer><script>

"use strict";

const $=id=>document.getElementById(id);

const KEY="fengmang6_data";

let db={items:[],sources:[],favorites:[],history:[]};

let current=null,currentLines=[];

try{

 const saved=JSON.parse(localStorage.getItem(KEY)||"{}");

 db={...db,...saved};

}catch(e){}

function save(){localStorage.setItem(KEY,JSON.stringify(db))}

function showPage(id){

 document.querySelectorAll(".page").forEach(p=>p.classList.add("hidden"));

 $(id).classList.remove("hidden");

 document.querySelectorAll("nav button").forEach(b=>b.classList.toggle("active",b.dataset.page===id));

 if(id==="home")renderHome();

 if(id==="live")renderLive();

 if(id==="movie"||id==="tv")renderMedia(id);

 if(id==="fav")renderFav();

 if(id==="history")renderHistory();

 if(id==="manage")renderSources();

 window.scrollTo(0,0);

}

$("nav").addEventListener("click",e=>{

 const b=e.target.closest("button[data-page]");

 if(b)showPage(b.dataset.page);

});

function classify(name,group=""){

 const s=(name+" "+group).toLowerCase();

 if(/直播|卫视|频道|cctv|凤凰|tvb|新闻|体育|live/.test(s))return "live";

 if(/电视剧|连续剧|剧集|tv series|series|美剧|韩剧|日剧|国产剧/.test(s))return "tv";

 if(/电影|影院|动作片|喜剧片|movie|film/.test(s))return "movie";

 return "movie";

}

function addItem(item){

 if(!item.url)return;

 item.id=item.id||("m"+Date.now()+Math.random().toString(16).slice(2));

 item.type=item.type||classify(item.name,item.group);

 db.items.push(item);

}

function parseM3U(text){

 const lines=text.replace(/\r/g,"").split("\n");

 let meta=null,count=0;

 for(const raw of lines){

  const line=raw.trim();

  if(!line)continue;

  if(line.startsWith("#EXTINF")){

   const name=(line.split(",").pop()||"未命名频道").trim();

   const group=(line.match(/group-title="([^"]*)"/i)||[])[1]||"";

   const logo=(line.match(/tvg-logo="([^"]*)"/i)||[])[1]||"";

   meta={name,group,logo};

  }else if(!line.startsWith("#")&&/^https?:\/\//i.test(line)){

   const m=meta||{name:"未命名资源",group:""};

   addItem({name:m.name,url:line,group:m.group,poster:m.logo,type:classify(m.name,m.group)});

   meta=null;count++;

  }

 }

 return count;

}

function parseJSON(data){

 let list=[];

 if(Array.isArray(data))list=data;

 else if(data&&Array.isArray(data.list))list=data.list;

 else if(data&&Array.isArray(data.data))list=data.data;

 else if(data&&data.data&&Array.isArray(data.data.list))list=data.data.list;

 else if(data&&Array.isArray(data.vod))list=data.vod;

 else if(data&&Array.isArray(data.channels))list=data.channels;

 else if(data&&Array.isArray(data.results))list=data.results;

 let count=0;

 for(const x of list){

  if(typeof x==="string"){

   if(/^https?:\/\//i.test(x)){addItem({name:"视频资源",url:x});count++}

   continue;

  }

  if(!x||typeof x!=="object")continue;

  const name=x.name||x.title||x.vod_name||x.video_name||x.channelName||x.label||x.text;

  const url=x.url||x.playUrl||x.play_url||x.vod_url||x.link||x.m3u8||x.stream||x.src;

  if(!name||!url)continue;

  const group=x.type_name||x.type||x.category||x.group||x["group-title"]||"";

  const poster=x.pic||x.poster||x.cover||x.vod_pic||x.image||x.logo||"";

  addItem({name:String(name),url:String(url),group:String(group),poster:String(poster),type:classify(name,group)});

  count++;

 }

 return count;

}

async function addSource(){

 const name=$("sourceName").value.trim()||"我的资源";

 const url=$("sourceUrl").value.trim();

 const type=$("sourceType").value;

 if(!url){alert("请先粘贴资源地址");return}

 if(!/^https?:\/\//i.test(url)){alert("请输入以 http:// 或 https:// 开头的地址");return}

 const btn=document.querySelector('#manage button.primary');

 btn.disabled=true;btn.textContent="正在读取…";

 try{

  const res=await fetch(url);

  if(!res.ok)throw Error("HTTP "+res.status);

  const text=await res.text();

  const before=db.items.length;

  let count=0;

  if(type==="m3u"||(type==="auto"&&text.trim().startsWith("#EXTM3U"))){

   count=parseM3U(text);

  }else{

   let data=JSON.parse(text);

   count=parseJSON(data);

  }

  db.sources.push({name,url,type,added:new Date().toISOString(),count});

  save();renderSources();renderHome();

  $("sourceUrl").value="";

  alert("读取完成，识别到 "+count+" 条资源。");

 }catch(err){

  alert("读取失败："+err.message+"\n可能原因：资源地址失效、格式不支持，或服务器禁止跨域读取。");

 }finally{

  btn.disabled=false;btn.textContent="添加并读取";

 }

}

function importFile(event){

 const file=event.target.files[0];if(!file)return;

 const reader=new FileReader();

 reader.onload=()=>{

  try{

   const content=String(reader.result);

   const before=db.items.length;

   let count=0;

   if(file.name.toLowerCase().endsWith(".json"))count=parseJSON(JSON.parse(content));

   else count=parseM3U(content);

   db.sources.push({name:file.name,url:"本地文件",type:"file",count});

   save();renderSources();renderHome();

   alert("导入成功："+count+" 条资源");

  }catch(e){alert("文件格式读取失败："+e.message)}

  event.target.value="";

 };

 reader.readAsText(file);

}

function renderSources(){

 $("sourceList").innerHTML=db.sources.length?db.sources.map((s,i)=>`

 <div class="channel"><div><b>${esc(s.name)}</b><br><small>${esc(s.url)} · ${s.count||0} 条</small></div>

 <button class="btn" onclick="removeSource(${i})">删除记录</button></div>`).join(""):'<div class="empty">还没有添加资源</div>';

}

function removeSource(i){

 if(!confirm("删除这个资源记录？现有媒体不会自动删除。"))return;

 db.sources.splice(i,1);save();renderSources();

}

function esc(s){

 return String(s??"").replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));

}

function renderHome(){

 const items=db.items.slice(-9).reverse();

 $("recent").innerHTML=items.length?items.map(card).join(""):'<div class="empty">暂无资源，请先添加订阅</div>';

}

function card(x){

 const poster=x.poster?`<img class="poster" src="${esc(x.poster)}" loading="lazy" onerror="this.style.display='none'">`:

 `<div class="poster"></div>`;

 return `<article class="item">${poster}<div class="info">

 <div class="name">${esc(x.name)}</div>

 <div class="meta">${esc(x.group||"媒体资源")}</div>

 <button onclick="playItem('${x.id}')">播放</button>

 <button onclick="toggleFav('${x.id}')">${db.favorites.includes(x.id)?"★":"☆"}</button>

 </div></article>`;

}

function renderMedia(type){

 const q=$((type==="movie"?"movie":"tv")+"Search")?.value?.trim().toLowerCase()||"";

 const list=db.items.filter(x=>x.type===type&&x.name.toLowerCase().includes(q));

 $(type==="movie"?"movieList":"tvList").innerHTML=list.length?list.map(card).join(""):'<div class="empty">暂无内容</div>';

}

function renderLive(){

 const q=$("liveSearch").value.trim().toLowerCase();

 const list=db.items.filter(x=>x.type==="live"&&x.name.toLowerCase().includes(q));

 $("liveList").innerHTML=list.length?list.map(x=>`

 <div class="channel"><div><b>${esc(x.name)}</b><br><small>${esc(x.group||"直播频道")}</small></div>

 <button class="btn primary" onclick="playItem('${x.id}')">播放</button></div>`).join(""):'<div class="empty">暂无直播频道</div>';

}

function toggleFav(id){

 db.favorites.includes(id)?db.favorites=db.favorites.filter(x=>x!==id):db.favorites.push(id);

 save();renderFav();renderMedia("movie");renderMedia("tv");renderHome();

}

function renderFav(){

 const list=db.items.filter(x=>db.favorites.includes(x.id));

 $("favList").innerHTML=list.length?list.map(card).join(""):'<div class="empty">还没有收藏内容</div>';

}

function renderHistory(){

 const list=db.history.map(id=>db.items.find(x=>x.id===id)).filter(Boolean);

 $("historyList").innerHTML=list.length?list.reverse().map(card).join(""):'<div class="empty">暂无播放记录</div>';

}

function clearHistory(){

 if(confirm("确定清空播放历史？")){db.history=[];save();renderHistory()}

}<script>

"use strict";

const $=id=>document.getElementById(id);

const KEY="fengmang6_data";

let db={items:[],sources:[],favorites:[],history:[]};

let current=null,currentLines=[];

try{

 const saved=JSON.parse(localStorage.getItem(KEY)||"{}");

 db={...db,...saved};

}catch(e){}

function save(){localStorage.setItem(KEY,JSON.stringify(db))}

function showPage(id){

 document.querySelectorAll(".page").forEach(p=>p.classList.add("hidden"));

 $(id).classList.remove("hidden");

 document.querySelectorAll("nav button").forEach(b=>b.classList.toggle("active",b.dataset.page===id));

 if(id==="home")renderHome();

 if(id==="live")renderLive();

 if(id==="movie"||id==="tv")renderMedia(id);

 if(id==="fav")renderFav();

 if(id==="history")renderHistory();

 if(id==="manage")renderSources();

 window.scrollTo(0,0);

}

$("nav").addEventListener("click",e=>{

 const b=e.target.closest("button[data-page]");

 if(b)showPage(b.dataset.page);

});

function classify(name,group=""){

 const s=(name+" "+group).toLowerCase();

 if(/直播|卫视|频道|cctv|凤凰|tvb|新闻|体育|live/.test(s))return "live";

 if(/电视剧|连续剧|剧集|tv series|series|美剧|韩剧|日剧|国产剧/.test(s))return "tv";

 if(/电影|影院|动作片|喜剧片|movie|film/.test(s))return "movie";

 return "movie";

}

function addItem(item){

 if(!item.url)return;

 item.id=item.id||("m"+Date.now()+Math.random().toString(16).slice(2));

 item.type=item.type||classify(item.name,item.group);

 db.items.push(item);

}

function parseM3U(text){

 const lines=text.replace(/\r/g,"").split("\n");

 let meta=null,count=0;

 for(const raw of lines){

  const line=raw.trim();

  if(!line)continue;

  if(line.startsWith("#EXTINF")){

   const name=(line.split(",").pop()||"未命名频道").trim();

   const group=(line.match(/group-title="([^"]*)"/i)||[])[1]||"";

   const logo=(line.match(/tvg-logo="([^"]*)"/i)||[])[1]||"";

   meta={name,group,logo};

  }else if(!line.startsWith("#")&&/^https?:\/\//i.test(line)){

   const m=meta||{name:"未命名资源",group:""};

   addItem({name:m.name,url:line,group:m.group,poster:m.logo,type:classify(m.name,m.group)});

   meta=null;count++;

  }

 }

 return count;

}

function parseJSON(data){

 let list=[];

 if(Array.isArray(data))list=data;

 else if(data&&Array.isArray(data.list))list=data.list;

 else if(data&&Array.isArray(data.data))list=data.data;

 else if(data&&data.data&&Array.isArray(data.data.list))list=data.data.list;

 else if(data&&Array.isArray(data.vod))list=data.vod;

 else if(data&&Array.isArray(data.channels))list=data.channels;

 else if(data&&Array.isArray(data.results))list=data.results;

 let count=0;

 for(const x of list){

  if(typeof x==="string"){

   if(/^https?:\/\//i.test(x)){addItem({name:"视频资源",url:x});count++}

   continue;

  }

  if(!x||typeof x!=="object")continue;

  const name=x.name||x.title||x.vod_name||x.video_name||x.channelName||x.label||x.text;

  const url=x.url||x.playUrl||x.play_url||x.vod_url||x.link||x.m3u8||x.stream||x.src;

  if(!name||!url)continue;

  const group=x.type_name||x.type||x.category||x.group||x["group-title"]||"";

  const poster=x.pic||x.poster||x.cover||x.vod_pic||x.image||x.logo||"";

  addItem({name:String(name),url:String(url),group:String(group),poster:String(poster),type:classify(name,group)});

  count++;

 }

 return count;

}

async function addSource(){

 const name=$("sourceName").value.trim()||"我的资源";

 const url=$("sourceUrl").value.trim();

 const type=$("sourceType").value;

 if(!url){alert("请先粘贴资源地址");return}

 if(!/^https?:\/\//i.test(url)){alert("请输入以 http:// 或 https:// 开头的地址");return}

 const btn=document.querySelector('#manage button.primary');

 btn.disabled=true;btn.textContent="正在读取…";

 try{

  const res=await fetch(url);

  if(!res.ok)throw Error("HTTP "+res.status);

  const text=await res.text();

  const before=db.items.length;

  let count=0;

  if(type==="m3u"||(type==="auto"&&text.trim().startsWith("#EXTM3U"))){

   count=parseM3U(text);

  }else{

   let data=JSON.parse(text);

   count=parseJSON(data);

  }

  db.sources.push({name,url,type,added:new Date().toISOString(),count});

  save();renderSources();renderHome();

  $("sourceUrl").value="";

  alert("读取完成，识别到 "+count+" 条资源。");

 }catch(err){

  alert("读取失败："+err.message+"\n可能原因：资源地址失效、格式不支持，或服务器禁止跨域读取。");

 }finally{

  btn.disabled=false;btn.textContent="添加并读取";

 }

}

function importFile(event){

 const file=event.target.files[0];if(!file)return;

 const reader=new FileReader();

 reader.onload=()=>{

  try{

   const content=String(reader.result);

   const before=db.items.length;

   let count=0;

   if(file.name.toLowerCase().endsWith(".json"))count=parseJSON(JSON.parse(content));

   else count=parseM3U(content);

   db.sources.push({name:file.name,url:"本地文件",type:"file",count});

   save();renderSources();renderHome();

   alert("导入成功："+count+" 条资源");

  }catch(e){alert("文件格式读取失败："+e.message)}

  event.target.value="";

 };

 reader.readAsText(file);

}

function renderSources(){

 $("sourceList").innerHTML=db.sources.length?db.sources.map((s,i)=>`

 <div class="channel"><div><b>${esc(s.name)}</b><br><small>${esc(s.url)} · ${s.count||0} 条</small></div>

 <button class="btn" onclick="removeSource(${i})">删除记录</button></div>`).join(""):'<div class="empty">还没有添加资源</div>';

}

function removeSource(i){

 if(!confirm("删除这个资源记录？现有媒体不会自动删除。"))return;

 db.sources.splice(i,1);save();renderSources();

}

function esc(s){

 return String(s??"").replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));

}

function renderHome(){

 const items=db.items.slice(-9).reverse();

 $("recent").innerHTML=items.length?items.map(card).join(""):'<div class="empty">暂无资源，请先添加订阅</div>';

}

function card(x){

 const poster=x.poster?`<img class="poster" src="${esc(x.poster)}" loading="lazy" onerror="this.style.display='none'">`:

 `<div class="poster"></div>`;

 return `<article class="item">${poster}<div class="info">

 <div class="name">${esc(x.name)}</div>

 <div class="meta">${esc(x.group||"媒体资源")}</div>

 <button onclick="playItem('${x.id}')">播放</button>

 <button onclick="toggleFav('${x.id}')">${db.favorites.includes(x.id)?"★":"☆"}</button>

 </div></article>`;

}

function renderMedia(type){

 const q=$((type==="movie"?"movie":"tv")+"Search")?.value?.trim().toLowerCase()||"";

 const list=db.items.filter(x=>x.type===type&&x.name.toLowerCase().includes(q));

 $(type==="movie"?"movieList":"tvList").innerHTML=list.length?list.map(card).join(""):'<div class="empty">暂无内容</div>';

}

function renderLive(){

 const q=$("liveSearch").value.trim().toLowerCase();

 const list=db.items.filter(x=>x.type==="live"&&x.name.toLowerCase().includes(q));

 $("liveList").innerHTML=list.length?list.map(x=>`

 <div class="channel"><div><b>${esc(x.name)}</b><br><small>${esc(x.group||"直播频道")}</small></div>

 <button class="btn primary" onclick="playItem('${x.id}')">播放</button></div>`).join(""):'<div class="empty">暂无直播频道</div>';

}

function toggleFav(id){

 db.favorites.includes(id)?db.favorites=db.favorites.filter(x=>x!==id):db.favorites.push(id);

 save();renderFav();renderMedia("movie");renderMedia("tv");renderHome();

}

function renderFav(){

 const list=db.items.filter(x=>db.favorites.includes(x.id));

 $("favList").innerHTML=list.length?list.map(card).join(""):'<div class="empty">还没有收藏内容</div>';

}

function renderHistory(){

 const list=db.history.map(id=>db.items.find(x=>x.id===id)).filter(Boolean);

 $("historyList").innerHTML=list.length?list.reverse().map(card).join(""):'<div class="empty">暂无播放记录</div>';

}

function clearHistory(){

 if(confirm("确定清空播放历史？")){db.history=[];save();renderHistory()}

<script>

"use strict";

const $=id=>document.getElementById(id);

const KEY="fengmang6_data";

let db={items:[],sources:[],favorites:[],history:[]};

let current=null,currentLines=[];

try{

 const saved=JSON.parse(localStorage.getItem(KEY)||"{}");

 db={...db,...saved};

}catch(e){}

function save(){localStorage.setItem(KEY,JSON.stringify(db))}

function showPage(id){

 document.querySelectorAll(".page").forEach(p=>p.classList.add("hidden"));

 $(id).classList.remove("hidden");

 document.querySelectorAll("nav button").forEach(b=>b.classList.toggle("active",b.dataset.page===id));

 if(id==="home")renderHome();

 if(id==="live")renderLive();

 if(id==="movie"||id==="tv")renderMedia(id);

 if(id==="fav")renderFav();

 if(id==="history")renderHistory();

 if(id==="manage")renderSources();

 window.scrollTo(0,0);

}

$("nav").addEventListener("click",e=>{

 const b=e.target.closest("button[data-page]");

 if(b)showPage(b.dataset.page);

});

function classify(name,group=""){

 const s=(name+" "+group).toLowerCase();

 if(/直播|卫视|频道|cctv|凤凰|tvb|新闻|体育|live/.test(s))return "live";

 if(/电视剧|连续剧|剧集|tv series|series|美剧|韩剧|日剧|国产剧/.test(s))return "tv";

 if(/电影|影院|动作片|喜剧片|movie|film/.test(s))return "movie";

 return "movie";

}

function addItem(item){

 if(!item.url)return;

 item.id=item.id||("m"+Date.now()+Math.random().toString(16).slice(2));

 item.type=item.type||classify(item.name,item.group);

 db.items.push(item);

}

function parseM3U(text){

 const lines=text.replace(/\r/g,"").split("\n");

 let meta=null,count=0;

 for(const raw of lines){

  const line=raw.trim();

  if(!line)continue;

  if(line.startsWith("#EXTINF")){

   const name=(line.split(",").pop()||"未命名频道").trim();

   const group=(line.match(/group-title="([^"]*)"/i)||[])[1]||"";

   const logo=(line.match(/tvg-logo="([^"]*)"/i)||[])[1]||"";

   meta={name,group,logo};

  }else if(!line.startsWith("#")&&/^https?:\/\//i.test(line)){

   const m=meta||{name:"未命名资源",group:""};

   addItem({name:m.name,url:line,group:m.group,poster:m.logo,type:classify(m.name,m.group)});

   meta=null;count++;

  }

 }

 return count;

}

function parseJSON(data){

 let list=[];

 if(Array.isArray(data))list=data;

 else if(data&&Array.isArray(data.list))list=data.list;

 else if(data&&Array.isArray(data.data))list=data.data;

 else if(data&&data.data&&Array.isArray(data.data.list))list=data.data.list;

 else if(data&&Array.isArray(data.vod))list=data.vod;

 else if(data&&Array.isArray(data.channels))list=data.channels;

 else if(data&&Array.isArray(data.results))list=data.results;

 let count=0;

 for(const x of list){

  if(typeof x==="string"){

   if(/^https?:\/\//i.test(x)){addItem({name:"视频资源",url:x});count++}

   continue;

  }

  if(!x||typeof x!=="object")continue;

  const name=x.name||x.title||x.vod_name||x.video_name||x.channelName||x.label||x.text;

  const url=x.url||x.playUrl||x.play_url||x.vod_url||x.link||x.m3u8||x.stream||x.src;

  if(!name||!url)continue;

  const group=x.type_name||x.type||x.category||x.group||x["group-title"]||"";

  const poster=x.pic||x.poster||x.cover||x.vod_pic||x.image||x.logo||"";

  addItem({name:String(name),url:String(url),group:String(group),poster:String(poster),type:classify(name,group)});

  count++;

 }

 return count;

}

async function addSource(){

 const name=$("sourceName").value.trim()||"我的资源";

 const url=$("sourceUrl").value.trim();

 const type=$("sourceType").value;

 if(!url){alert("请先粘贴资源地址");return}

 if(!/^https?:\/\//i.test(url)){alert("请输入以 http:// 或 https:// 开头的地址");return}

 const btn=document.querySelector('#manage button.primary');

 btn.disabled=true;btn.textContent="正在读取…";

 try{

  const res=await fetch(url);

  if(!res.ok)throw Error("HTTP "+res.status);

  const text=await res.text();

  const before=db.items.length;

  let count=0;

  if(type==="m3u"||(type==="auto"&&text.trim().startsWith("#EXTM3U"))){

   count=parseM3U(text);

  }else{

   let data=JSON.parse(text);

   count=parseJSON(data);

  }

  db.sources.push({name,url,type,added:new Date().toISOString(),count});

  save();renderSources();renderHome();

  $("sourceUrl").value="";

  alert("读取完成，识别到 "+count+" 条资源。");

 }catch(err){

  alert("读取失败："+err.message+"\n可能原因：资源地址失效、格式不支持，或服务器禁止跨域读取。");

 }finally{

  btn.disabled=false;btn.textContent="添加并读取";

 }

}

function importFile(event){

 const file=event.target.files[0];if(!file)return;

 const reader=new FileReader();

 reader.onload=()=>{

  try{

   const content=String(reader.result);

   const before=db.items.length;

   let count=0;

   if(file.name.toLowerCase().endsWith(".json"))count=parseJSON(JSON.parse(content));

   else count=parseM3U(content);

   db.sources.push({name:file.name,url:"本地文件",type:"file",count});

   save();renderSources();renderHome();

   alert("导入成功："+count+" 条资源");

  }catch(e){alert("文件格式读取失败："+e.message)}

  event.target.value="";

 };

 reader.readAsText(file);

}

function renderSources(){

 $("sourceList").innerHTML=db.sources.length?db.sources.map((s,i)=>`

 <div class="channel"><div><b>${esc(s.name)}</b><br><small>${esc(s.url)} · ${s.count||0} 条</small></div>

 <button class="btn" onclick="removeSource(${i})">删除记录</button></div>`).join(""):'<div class="empty">还没有添加资源</div>';

}

function removeSource(i){

 if(!confirm("删除这个资源记录？现有媒体不会自动删除。"))return;

 db.sources.splice(i,1);save();renderSources();

}

function esc(s){

 return String(s??"").replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));

}

function renderHome(){

 const items=db.items.slice(-9).reverse();

 $("recent").innerHTML=items.length?items.map(card).join(""):'<div class="empty">暂无资源，请先添加订阅</div>';

}

function card(x){

 const poster=x.poster?`<img class="poster" src="${esc(x.poster)}" loading="lazy" onerror="this.style.display='none'">`:

 `<div class="poster"></div>`;

 return `<article class="item">${poster}<div class="info">

 <div class="name">${esc(x.name)}</div>

 <div class="meta">${esc(x.group||"媒体资源")}</div>

 <button onclick="playItem('${x.id}')">播放</button>

 <button onclick="toggleFav('${x.id}')">${db.favorites.includes(x.id)?"★":"☆"}</button>

 </div></article>`;

}

function renderMedia(type){

 const q=$((type==="movie"?"movie":"tv")+"Search")?.value?.trim().toLowerCase()||"";

 const list=db.items.filter(x=>x.type===type&&x.name.toLowerCase().includes(q));

 $(type==="movie"?"movieList":"tvList").innerHTML=list.length?list.map(card).join(""):'<div class="empty">暂无内容</div>';

}

function renderLive(){

 const q=$("liveSearch").value.trim().toLowerCase();

 const list=db.items.filter(x=>x.type==="live"&&x.name.toLowerCase().includes(q));

 $("liveList").innerHTML=list.length?list.map(x=>`

 <div class="channel"><div><b>${esc(x.name)}</b><br><small>${esc(x.group||"直播频道")}</small></div>

 <button class="btn primary" onclick="playItem('${x.id}')">播放</button></div>`).join(""):'<div class="empty">暂无直播频道</div>';

}

function toggleFav(id){

 db.favorites.includes(id)?db.favorites=db.favorites.filter(x=>x!==id):db.favorites.push(id);

 save();renderFav();renderMedia("movie");renderMedia("tv");renderHome();

}

function renderFav(){

 const list=db.items.filter(x=>db.favorites.includes(x.id));

 $("favList").innerHTML=list.length?list.map(card).join(""):'<div class="empty">还没有收藏内容</div>';

}

function renderHistory(){

 const list=db.history.map(id=>db.items.find(x=>x.id===id)).filter(Boolean);

 $("historyList").innerHTML=list.length?list.reverse().map(card).join(""):'<div class="empty">暂无播放记录</div>';

}

function clearHistory(){

 if(confirm("确定清空播放历史？")){db.history=[];save();renderHistory()}

}function playItem(id){

 const item=db.items.find(x=>x.id===id);

 if(!item)return;

 current=item;

 currentLines=[item.url,...(item.lines||[])].filter(Boolean);

 $("playingTitle").textContent=item.name;

 $("lineSelect").innerHTML=currentLines.map((u,i)=>`<option value="${i}">线路 ${i+1}</option>`).join("");

 $("playerPanel").classList.remove("hidden");

 $("playerPanel").scrollIntoView({behavior:"smooth",block:"start"});

 startPlayback(currentLines[0]);

 db.history=db.history.filter(x=>x!==id);

 db.history.push(id);

 db.history=db.history.slice(-100);

 save();

}

function startPlayback(url){

 const video=$("player");

 video.pause();

 video.src=url;

 video.load();

 video.play().catch(()=>{$("playMessage").textContent="自动播放未成功，请点击播放器播放按钮，或尝试其他线路。"});

}

function switchLine(){

 const index=Number($("lineSelect").value);

 if(currentLines[index])startPlayback(currentLines[index]);

}

function retryPlay(){

 if(!current)return;

 const index=Number($("lineSelect").value);

 startPlayback(currentLines[index]||current.url);

}

function setSpeed(){

 $("player").playbackRate=Number($("speedSelect").value);

}

function closePlayer(){

 $("player").pause();

 $("player").removeAttribute("src");

 $("player").load();

 $("playerPanel").classList.add("hidden");

}

$("player").addEventListener("error",()=>{

 $("playMessage").textContent="播放失败：此格式可能不受浏览器支持，或视频地址已失效。";

});

$("player").addEventListener("loadedmetadata",()=>{

 $("playMessage").textContent="视频已加载，可以开始播放。";

});

renderHome();

</script>

</body>

</html>