<!DOCTYPE html>  
<html lang="pt-BR">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>iOS 27 Concept</title>  
  
<style>  
*{  
  margin:0;  
  padding:0;  
  box-sizing:border-box;  
  font-family:-apple-system,BlinkMacSystemFont,sans-serif;  
}  
  
body{  
  height:100vh;  
  display:flex;  
  justify-content:center;  
  align-items:center;  
  background: radial-gradient(circle at top,#4f46e5,#0ea5e9,#111827);  
  overflow:hidden;  
}  
  
/* blur background blobs */  
.blob{  
  position:absolute;  
  width:400px;  
  height:400px;  
  background:rgba(255,255,255,.15);  
  filter:blur(120px);  
  border-radius:50%;  
}  
.blob.one{top:-100px;left:-100px;}  
.blob.two{bottom:-120px;right:-120px;}  
  
.phone{  
  width:390px;  
  height:844px;  
  border-radius:55px;  
  background:rgba(255,255,255,.08);  
  backdrop-filter:blur(35px);  
  border:1px solid rgba(255,255,255,.2);  
  box-shadow:0 40px 80px rgba(0,0,0,.4);  
  overflow:hidden;  
  position:relative;  
}  
  
/* top status */  
.status{  
  display:flex;  
  justify-content:space-between;  
  padding:15px 25px;  
  color:white;  
  font-weight:600;  
  font-size:14px;  
}  
  
/* DYNAMIC ISLAND */  
.island{  
  width:120px;  
  height:34px;  
  background:black;  
  border-radius:999px;  
  margin:10px auto;  
  transition:.4s cubic-bezier(.2,.8,.2,1);  
  position:relative;  
  display:flex;  
  justify-content:center;  
  align-items:center;  
  color:white;  
  font-size:12px;  
  overflow:hidden;  
  cursor:pointer;  
}  
  
.island.expanded{  
  width:260px;  
  height:90px;  
  border-radius:30px;  
}  
  
.island-content{  
  opacity:0;  
  transform:translateY(10px);  
  transition:.3s;  
  text-align:center;  
}  
  
.island.expanded .island-content{  
  opacity:1;  
  transform:translateY(0);  
}  
  
/* widget */  
.widget{  
  margin:20px;  
  padding:18px;  
  border-radius:25px;  
  background:rgba(255,255,255,.12);  
  backdrop-filter:blur(30px);  
  color:white;  
  border:1px solid rgba(255,255,255,.2);  
}  
  
.widget h2{font-size:16px;}  
.widget p{opacity:.8;margin-top:5px;}  
  
/* apps */  
.grid{  
  display:grid;  
  grid-template-columns:repeat(4,1fr);  
  gap:15px;  
  padding:20px;  
}  
  
.app{  
  width:70px;  
  height:70px;  
  border-radius:22px;  
  background:rgba(255,255,255,.14);  
  backdrop-filter:blur(20px);  
  display:flex;  
  align-items:center;  
  justify-content:center;  
  font-size:28px;  
  color:white;  
  transition:.2s;  
}  
  
.app:active{  
  transform:scale(.9);  
}  
  
/* dock */  
.dock{  
  position:absolute;  
  bottom:20px;  
  left:15px;  
  right:15px;  
  height:85px;  
  border-radius:30px;  
  background:rgba(255,255,255,.12);  
  backdrop-filter:blur(35px);  
  display:flex;  
  justify-content:space-around;  
  align-items:center;  
}  
  
/* notification */  
.notif{  
  position:absolute;  
  top:90px;  
  left:50%;  
  transform:translateX(-50%);  
  width:280px;  
  padding:12px;  
  border-radius:18px;  
  background:rgba(0,0,0,.6);  
  color:white;  
  font-size:13px;  
  backdrop-filter:blur(20px);  
  opacity:0;  
  transition:.5s;  
}  
  
.notif.show{  
  opacity:1;  
  top:110px;  
}  
</style>  
</head>  
  
<body>  
  
<div class="blob one"></div>  
<div class="blob two"></div>  
  
<div class="phone">  
  
  <div class="status">  
    <span>09:41</span>  
    <span>📶 🔋</span>  
  </div>  
  
  <!-- Dynamic Island -->  
  <div class="island" onclick="toggleIsland()">  
    <div class="island-content">  
      🎵 Tocando<br>  
      <small>Cyber Beats</small>  
    </div>  
  </div>  
  
  <!-- Notification -->  
  <div class="notif" id="notif">  
    🔔 Nova mensagem recebida  
  </div>  
  
  <!-- Widget -->  
  <div class="widget">  
    <h2>🤖 Assistente IA</h2>  
    <p>Você tem 2 reuniões e 1 lembrete hoje.</p>  
  </div>  
  
  <!-- Apps -->  
  <div class="grid">  
    <div class="app">📷</div>  
    <div class="app">🎵</div>  
    <div class="app">💬</div>  
    <div class="app">🌐</div>  
  
    <div class="app">📧</div>  
    <div class="app">🗺️</div>  
    <div class="app">⚙️</div>  
    <div class="app">🎮</div>  
  </div>  
  
  <!-- Dock -->  
  <div class="dock">  
    <div class="app">📞</div>  
    <div class="app">💬</div>  
    <div class="app">📸</div>  
    <div class="app">🎵</div>  
  </div>  
  
</div>  
  
<script>  
function toggleIsland(){  
  document.querySelector('.island').classList.toggle('expanded');  
}  
  
// fake notification  
setTimeout(()=>{  
  document.getElementById('notif').classList.add('show');  
  setTimeout(()=>{  
    document.getElementById('notif').classList.remove('show');  
  },3000);  
},2000);  
</script>  
  
</body>  
</html>  
