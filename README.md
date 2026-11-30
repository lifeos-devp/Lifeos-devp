
index.html

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#080b16">
<title>LIFEOS — Personal Vault</title>

<style>
*{box-sizing:border-box;margin:0;padding:0}
body{
 background:#080b16;color:#f4f6ff;
 font-family:Arial,sans-serif;
 min-height:100vh;
}
header{
 padding:25px 7%;display:flex;
 justify-content:space-between;align-items:center;
 border-bottom:1px solid #20263a;
}
.logo{font-size:27px;font-weight:900;letter-spacing:3px}
.logo span{color:#7c8cff}
.status{color:#72e6b2;font-size:12px}
main{max-width:1100px;margin:auto;padding:35px 20px}
.welcome{font-size:28px;margin-bottom:10px}
.sub{color:#929bb5;margin-bottom:28px}
.hero{
 background:linear-gradient(120deg,#182449,#292057);
 border:1px solid #414779;border-radius:20px;
 padding:28px;margin-bottom:25px;
}
.hero h2{font-size:23px;margin-bottom:10px}
.hero p{color:#c1c8e0;line-height:1.6}
.stats{
 display:grid;grid-template-columns:repeat(3,1fr);
 gap:12px;margin:22px 0;
}
.stat,.panel{
 background:#11182a;border:1px solid #252e46;
 border-radius:15px;padding:19px;
}
.stat h2{font-size:25px;color:#91a1ff}
.stat p{color:#929bb5;font-size:12px;margin-top:8px}
.panel{margin-top:20px}
.panel h2{font-size:19px;margin-bottom:16px}
.upload{
 border:1px dashed #6578cb;border-radius:15px;
 padding:30px 15px;text-align:center;
 background:#151d33;
}
.upload p{color:#aab4d0;margin:10px 0}
button{
 border:0;border-radius:9px;padding:12px 18px;
 background:#7587ff;color:white;font-weight:bold;
 cursor:pointer;margin:5px;
}
button:hover{opacity:.85}
input[type=file]{display:none}
#search{
 width:100%;padding:14px;background:#080e1c;
 color:white;border:1px solid #303b58;
 border-radius:10px;margin-bottom:15px;
}
.file{
 display:flex;justify-content:space-between;
 align-items:center;gap:10px;
 padding:14px 5px;border-bottom:1px solid #283149;
}
.file small{display:block;color:#929bb5;margin-top:6px}
.delete{background:#9b354a}
.empty{color:#8993ad;text-align:center;padding:25px}
footer{text-align:center;color:#66718c;padding:35px;font-size:12px}
@media(max-width:550px){
 .stats{grid-template-columns:1fr 1fr}
 .welcome{font-size:23px}
 .file{align-items:flex-start;flex-direction:column}
}
</style>
</head>

<body>

<header>
 <div class="logo">LIFE<span>OS</span></div>
 <div class="status">● PERSONAL VAULT</div>
</header>

<main>
 <h1 class="welcome">Your Digital Life.</h1>
 <p class="sub">One space. Everything important.</p>

 <section class="hero">
  <h2>Welcome to LIFEOS.</h2>
  <p>Your personal digital space to organize and manage your files, photos and documents.</p>
 </section>

 <div class="stats">
  <div class="stat">
   <h2 id="total">0</h2>
   <p>Saved Files</p>
  </div>
  <div class="stat">
   <h2 id="size">0 MB</h2>
   <p>Storage Used</p>
  </div>
  <div class="stat">
   <h2>01</h2>
   <p>Your Vault</p>
  </div>
 </div>

 <section class="panel">
  <h2>＋ Add to Personal Vault</h2>
  <div class="upload">
   <div style="font-size:35px">☁️</div>
   <h3>Upload your files</h3>
   <p>Photos, videos, documents and more.</p>
   <label for="files">
    <button type="button">Choose Files</button>
   </label>
   <input type="file" id="files" multiple>
   <p id="message">Select files from your device.</p>
  </div>
 </section>

 <section class="panel">
  <h2>My Digital Storage</h2>
  <input id="search" placeholder="Search your files..." oninput="renderFiles()">
  <div id="filelist">
   <div class="empty">Your vault is waiting for files.</div>
  </div>
 </section>

</main>

<footer>
 LIFEOS © 2026 — Your Digital World.
 <br><br>Version 1.0 | Personal Vault Prototype
</footer>

<script>
const DB_NAME="LIFEOS_VAULT";
let db;

const request=indexedDB.open(DB_NAME,1);

request.onupgradeneeded=e=>{
 const database=e.target.result;
 if(!database.objectStoreNames.contains("files")){
  database.createObjectStore("files",{keyPath:"id",autoIncrement:true});
 }
};

request.onsuccess=e=>{
 db=e.target.result;
 renderFiles();
};

request.onerror=()=>{
 document.getElementById("message").textContent=
 "Storage could not be opened. Please try again.";
};

function store(){
 return db.transaction("files","readonly").objectStore("files");
}

document.getElementById("files").addEventListener("change",async e=>{
 const selected=[...e.target.files];
 if(!db || !selected.length)return;

 const message=document.getElementById("message");
 message.textContent="Saving files...";

 for(const file of selected){
  await new Promise((resolve,reject)=>{
   const tx=db.transaction("files","readwrite");
   tx.objectStore("files").add({
    name:file.name,
    type:file.type,
    size:file.size,
    date:new Date().toLocaleString(),
    blob:file
   });
   tx.oncomplete=resolve;
   tx.onerror=reject;
  });
 }

 message.textContent="Files saved successfully!";
 e.target.value="";
 renderFiles();
});

function getFiles(){
 return new Promise(resolve=>{
  const tx=db.transaction("files","readonly");
  const req=tx.objectStore("files").getAll();
  req.onsuccess=()=>resolve(req.result);
 });
}

async function renderFiles(){
 if(!db)return;

 const files=await getFiles();
 const search=document.getElementById("search").value.toLowerCase();

 document.getElementById("total").textContent=files.length;

 const bytes=files.reduce((a,f)=>a+f.size,0);
 document.getElementById("size").textContent=
 (bytes/1024/1024).toFixed(2)+" MB";

 const list=document.getElementById("filelist");
 const filtered=files.filter(f=>f.name.toLowerCase().includes(search));

 if(!filtered.length){
  list.innerHTML='<div class="empty">No files found.</div>';
  return;
 }

 list.innerHTML="";

 filtered.forEach(file=>{
  const item=document.createElement("div");
  item.className="file";

  const info=document.createElement("div");
  const name=document.createElement("strong");
  name.textContent="📄 "+file.name;

  const details=document.createElement("small");
  details.textContent=(file.size/1024).toFixed(1)+" KB · "+file.date;

  info.append(name,details);

  const actions=document.createElement("div");
  const download=document.createElement("button");
  download.textContent="Download";

  download.onclick=()=>{
   const url=URL.createObjectURL(file.blob);
   const a=document.createElement("a");
   a.href=url;
   a.download=file.name;
   a.click();
   setTimeout(()=>URL.revokeObjectURL(url),1000);
  };

  const del=document.createElement("button");
  del.textContent="Delete";
  del.className="delete";

  del.onclick=()=>{
   if(confirm("Delete "+file.name+"?")){
    const tx=db.transaction("files","readwrite");
    tx.objectStore("files").delete(file.id);
    tx.oncomplete=renderFiles;
   }
  };

  actions.append(download,del);
  item.append(info,actions);
  list.append(item);
 });
}
</script>

</body>
</html>
