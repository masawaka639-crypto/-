# gugugyakcom
ググ虐の公式プロジェクト。動画・画像の投稿、コメント、評価、雑談ができる日本語コミュニティサイトを構築します。

<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>GUGUGAGA PORTAL</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;
 background:#f3f5f8;
 color:#222;
 font-family:-apple-system,BlinkMacSystemFont,"Noto Sans JP",sans-serif;
}
header{
 background:#fff;
 border-bottom:1px solid #ddd;
 padding:16px;
}
.logo{
 font-size:25px;
 font-weight:900;
 color:#263d69;
}
.logo span{color:#e69b35}
.search{
 display:flex;
 gap:6px;
 margin-top:14px;
}
input,button,textarea{
 font:inherit;
}
.search input{
 flex:1;
 min-width:0;
 padding:12px;
 border:1px solid #ccc;
 border-radius:8px;
}
button{
 cursor:pointer;
 border:0;
 border-radius:7px;
 padding:10px 14px;
 background:#294a7c;
 color:white;
}
nav{
 display:flex;
 overflow-x:auto;
 gap:8px;
 padding:12px;
 background:#fff;
 border-bottom:1px solid #ddd;
}
nav button{white-space:nowrap}
nav button.active{background:#e69b35}
main{
 max-width:1000px;
 margin:auto;
 padding:15px;
}
h2{
 font-size:19px;
 border-left:5px solid #e69b35;
 padding-left:10px;
}
.hero{
 background:#263d69;
 color:white;
 border-radius:12px;
 padding:24px 18px;
 margin-bottom:22px;
}
.hero h1{font-size:24px}
.hero p{color:#e1e8f5}
.section{
 background:white;
 border:1px solid #ddd;
 border-radius:10px;
 padding:15px;
 margin-bottom:18px;
}
.item{
 padding:13px 0;
 border-bottom:1px solid #eee;
}
.item:last-child{border:0}
.item small{color:#777}
.tag{
 display:inline-block;
 background:#edf1f8;
 color:#294a7c;
 padding:4px 8px;
 border-radius:5px;
 font-size:12px;
}
.empty{color:#888;padding:15px 0}
footer{
 text-align:center;
 color:#888;
 padding:30px;
 font-size:12px;
}
textarea{
 width:100%;
 min-height:85px;
 padding:10px;
 border:1px solid #ccc;
 border-radius:8px;
 margin:8px 0;
}
.hidden{display:none}
</style>
</head>
<body>

<header>
 <div class="logo">GUGUGAGA <span>PORTAL</span></div>
 <div class="search">
  <input id="search" placeholder="サイト内を検索...">
  <button onclick="searchPosts()">検索</button>
 </div>
</header>

<nav>
 <button class="active" onclick="showPage('home',this)">ホーム</button>
 <button onclick="showPage('videos',this)">動画</button>
 <button onclick="showPage('images',this)">画像</button>
 <button onclick="showPage('talk',this)">雑談掲示板</button>
 <button onclick="showPage('news',this)">お知らせ</button>
</nav>

<main>

<div id="home">
 <div class="hero">
  <h1>GUGUGAGA PORTAL</h1>
  <p>動画・画像・雑談。みんなで楽しむコミュニティ。</p>
  <span class="tag">WELCOME TO OUR COMMUNITY</span>
 </div>

 <div class="section">
  <h2>最新動画</h2>
  <div id="homeVideos" class="empty">まだ動画はありません。</div>
 </div>

 <div class="section">
  <h2>最新画像</h2>
  <div id="homeImages" class="empty">まだ画像はありません。</div>
 </div>

 <div class="section">
  <h2>最近の雑談</h2>
  <div id="homeTalk" class="empty">まだ投稿はありません。</div>
 </div>

 <div class="section">
  <h2>お知らせ</h2>
  <p>GUGUGAGA PORTALへようこそ！</p>
  <small>公式からのお知らせを掲載します。</small>
 </div>
</div>

<div id="videos" class="hidden">
 <div class="section">
  <h2>動画一覧</h2>
  <p>動画コンテンツのページです。</p>
  <p class="empty">動画投稿機能は次の開発段階で接続します。</p>
 </div>
</div>

<div id="images" class="hidden">
 <div class="section">
  <h2>画像一覧</h2>
  <p>画像コンテンツのページです。</p>
  <p class="empty">画像投稿機能は次の開発段階で接続します。</p>
 </div>
</div>

<div id="talk" class="hidden">
 <div class="section">
  <h2>雑談掲示板</h2>
  <p>自由に話題を投稿する場所です。</p>
  <textarea id="talkInput" placeholder="雑談を入力..."></textarea>
  <button onclick="addTalk()">投稿する（デモ）</button>
  <div id="talkList"></div>
 </div>
</div>

<div id="news" class="hidden">
 <div class="section">
  <h2>お知らせ</h2>
  <p>GUGUGAGA PORTALの開発を開始しました。</p>
 </div>
</div>

</main>

<footer>
 GUGUGAGA PORTAL<br>
 Community Website
</footer>

<script>
function showPage(page,btn){
 document.querySelectorAll('main > div').forEach(el=>{
  el.classList.add('hidden');
 });
 document.getElementById(page).classList.remove('hidden');
 document.querySelectorAll('nav button').forEach(el=>{
  el.classList.remove('active');
 });
 btn.classList.add('active');
}

function addTalk(){
 const input=document.getElementById('talkInput');
 const value=input.value.trim();
 if(!value)return;
 const item=document.createElement('div');
 item.className='item';
 item.textContent=value;
 document.getElementById('talkList').prepend(item);
 input.value='';
}

function searchPosts(){
 const q=document.getElementById('search').value.trim().toLowerCase();
 document.querySelectorAll('.item').forEach(item=>{
  item.style.display=item.textContent.toLowerCase().includes(q)?'':'none';
 });
}
</script>

</body>
</html>
