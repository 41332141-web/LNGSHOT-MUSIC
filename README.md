# LNGSHOT-MUSIC
LNGSHOT Music Website

<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>LNGSHOT 音樂典藏館</title>

<style>
/* ===== 全站基本設定 ===== */
* {
    box-sizing: border-box;
    scroll-behavior: smooth;
}

:root {
    --bg: #080d1b;
    --panel: #101a30;
    --panel2: #14233c;
    --cyan: #00e5ff;
    --blue: #367cff;
    --text: #e9f7ff;
    --muted: #91a8bd;
    --line: rgba(0,229,255,.25);
}

body {
    margin: 0;
    font-family: "Microsoft JhengHei", sans-serif;
    background: var(--bg);
    color: var(--text);
    text-align: center;
}

a {
    color: inherit;
    text-decoration: none;
}

/* ===== 科技背景效果 ===== */
body {
    background-image:
        linear-gradient(rgba(0,229,255,.035) 1px, transparent 1px),
        linear-gradient(90deg, rgba(0,229,255,.035) 1px, transparent 1px);
    background-size: 35px 35px;
}

/* ===== 網站標題 ===== */
header {
    padding: 55px 15px 40px;
    background: linear-gradient(135deg,#080d1b,#102344);
    border-bottom: 1px solid var(--line);
}

header h1 {
    color: var(--cyan);
    font-size: 34px;
    letter-spacing: 5px;
    text-shadow: 0 0 15px rgba(0,229,255,.6);
    margin: 0 0 15px;
}

header p {
    color: var(--muted);
    font-size: 13px;
    letter-spacing: 4px;
}

/* ===== 手機選單按鈕 ===== */
.menu-btn {
    display: none;
    padding: 14px;
    background: var(--panel2);
    color: var(--cyan);
    cursor: pointer;
}

/* ===== 主選單 ===== */
#centeredmenu {
    width: 100%;
    background: #0c162a;
    border-bottom: 1px solid var(--line);
    position: sticky;
    top: 0;
    z-index: 1000;
}

#centeredmenu > ul {
    list-style: none;
    margin: 0;
    padding: 0;
    display: flex;
    justify-content: center;
}

#centeredmenu > ul > li {
    position: relative;
}

#centeredmenu ul li a {
    display: block;
    padding: 19px 23px;
    font-size: 13px;
    letter-spacing: 1px;
    color: #d7eaff;
    transition: .3s;
}

#centeredmenu ul li a:hover {
    color: var(--cyan);
    background: #142744;
    text-shadow: 0 0 10px var(--cyan);
    border-bottom: 2px solid var(--cyan);
}

/* ===== 下拉式子選單 ===== */
#centeredmenu ul ul {
    display: none;
    position: absolute;
    top: 100%;
    left: 0;
    width: 190px;
    padding: 0;
    margin: 0;
    list-style: none;
    background: #101d34;
    border: 1px solid var(--line);
    box-shadow: 0 8px 25px rgba(0,0,0,.5);
}

#centeredmenu ul ul li a {
    padding: 14px 16px;
    text-align: left;
    border-bottom: 1px solid rgba(0,229,255,.12);
}

#centeredmenu ul li:hover > ul {
    display: block;
}

#centeredmenu ul ul li a:hover {
    background: #12304b;
}

/* ===== 共用區塊 ===== */
section {
    padding: 80px 20px;
    scroll-margin-top: 70px;
}

.container {
    max-width: 1100px;
    margin: auto;
}

.section-title {
    color: var(--cyan);
    font-size: 28px;
    letter-spacing: 4px;
    text-shadow: 0 0 12px rgba(0,229,255,.4);
}

.section-subtitle {
    color: var(--muted);
    font-size: 14px;
    margin-bottom: 40px;
}

/* ===== 首頁 ===== */
#home {
    padding: 130px 20px;
    background: linear-gradient(135deg,#0b1930,#102d4b,#091426);
    border-bottom: 1px solid var(--line);
}

#home h2 {
    font-size: 58px;
    letter-spacing: 8px;
    color: var(--cyan);
    text-shadow: 0 0 25px rgba(0,229,255,.65);
    margin: 0 0 25px;
}

#home p {
    color: #c0d7ed;
    line-height: 2.2;
}

.home-button {
    display: inline-block;
    margin-top: 25px;
    padding: 14px 35px;
    color: var(--cyan);
    border: 1px solid var(--cyan);
    transition: .3s;
}

.home-button:hover {
    background: var(--cyan);
    color: #07111f;
    box-shadow: 0 0 25px rgba(0,229,255,.5);
}

/* ===== 作品卡片 ===== */
.card-list {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 28px;
}

.card {
    width: 230px;
    background: var(--panel);
    padding: 12px;
    border: 1px solid var(--line);
    transition: .3s;
}

.card:hover {
    transform: translateY(-8px);
    border-color: var(--cyan);
    box-shadow: 0 0 22px rgba(0,229,255,.2);
}

.card img {
    width: 100%;
    aspect-ratio: 1/1;
    object-fit: cover;
    display: block;
}

.card h3 {
    font-size: 16px;
    color: var(--cyan);
    margin: 17px 0 8px;
}

.card p {
    font-size: 13px;
    color: var(--muted);
}

/* ===== 歌曲清單 ===== */
.song-list {
    max-width: 700px;
    margin: auto;
}

.song-item {
    padding: 22px;
    margin-bottom: 12px;
    background: var(--panel);
    border: 1px solid var(--line);
    transition: .3s;
}

.song-item:hover {
    background: var(--panel2);
    border-color: var(--cyan);
    box-shadow: 0 0 15px rgba(0,229,255,.15);
}

.song-item h3 {
    color: var(--cyan);
    font-size: 17px;
    margin: 0 0 10px;
}

.song-item p {
    color: var(--muted);
    font-size: 13px;
    margin: 0;
}

/* ===== 深色區塊 ===== */
.gray-section {
    background: rgba(16,26,48,.85);
}

/* ===== 影片區域 ===== */
.video-placeholder {
    max-width: 650px;
    margin: auto;
    padding: 65px 20px;
    background: var(--panel);
    border: 1px solid var(--cyan);
    color: var(--cyan);
    box-shadow: 0 0 20px rgba(0,229,255,.1);
}

/* ===== 官方連結 ===== */
.official-links {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 15px;
}

.official-links a {
    border: 1px solid var(--cyan);
    padding: 13px 25px;
    color: var(--cyan);
    transition: .3s;
}

.official-links a:hover {
    background: var(--cyan);
    color: #07111f;
    box-shadow: 0 0 20px rgba(0,229,255,.4);
}

/* ===== 頁尾 ===== */
footer {
    background: #050a14;
    border-top: 1px solid var(--line);
    color: var(--muted);
    padding: 35px 15px;
    font-size: 12px;
    letter-spacing: 2px;
}

/* ===== 手機版 ===== */
@media(max-width:768px) {

    header h1 {
        font-size: 24px;
    }

    .menu-btn {
        display: block;
    }

    #centeredmenu > ul {
        display: none;
        flex-direction: column;
    }

    #centeredmenu > ul.active {
        display: flex;
    }

    #centeredmenu ul li a {
        padding: 16px;
    }

    #centeredmenu ul ul {
        position: static;
        width: 100%;
        box-shadow: none;
        border: none;
        background: #14233c;
    }

    #centeredmenu ul li:hover > ul {
        display: block;
    }

    #home {
        padding: 90px 15px;
    }

    #home h2 {
        font-size: 38px;
    }

    section {
        padding: 60px 15px;
    }

    .card {
        width: 45%;
    }
}

@media(max-width:480px) {
    .card {
        width: 100%;
        max-width: 300px;
    }
}
</style>
</head>

<body>

<!-- 網站標題 -->
<header>
    <h1>LNGSHOT MUSIC ARCHIVE</h1>
    <p>不只是音樂・探索無限可能</p>
</header>

<!-- 手機選單 -->
<div class="menu-btn" onclick="toggleMenu()">
    ☰ 開啟導覽選單
</div>

<!-- 主選單與下拉選單 -->
<nav id="centeredmenu">
    <ul id="menu">

        <li>
            <a href="#home">首頁</a>
        </li>

        <li>
            <a href="#discography">音樂作品 ▾</a>
            <ul>
                <li><a href="#discography">專輯總覽</a></li>
                <li><a href="#singles">數位單曲</a></li>
                <li><a href="#collaboration">合作作品</a></li>
            </ul>
        </li>

        <li>
            <a href="#singles">單曲介紹</a>
        </li>

        <li>
            <a href="#music-video">音樂影片</a>
            <ul>
                <li><a href="#music-video">官方 MV</a></li>
            </ul>
        </li>

        <li>
            <a href="#collaboration">合作作品</a>
        </li>

        <li>
            <a href="#official-links">官方平台 ▾</a>
            <ul>
                <li><a href="https://www.youtube.com/@LNGSHOT4SHO" target="_blank" rel="noopener">YouTube</a></li>
                <li><a href="https://open.spotify.com/" target="_blank" rel="noopener">Spotify</a></li>
                <li><a href="https://music.apple.com/" target="_blank" rel="noopener">Apple Music</a></li>
                <li><a href="https://www.instagram.com/" target="_blank" rel="noopener">Instagram</a></li>
            </ul>
        </li>

    </ul>
</nav>

<!-- 首頁 -->
<section id="home">
    <div class="container">
        <h2>LNGSHOT</h2>

        <p>
            歡迎來到 LNGSHOT 音樂典藏館<br>
            探索 LNGSHOT 的音樂世界與精彩作品
        </p>

        <a href="#discography" class="home-button">
            探索音樂作品 →
        </a>
    </div>
</section>

<!-- 音樂作品總覽 -->
<section id="discography">
    <div class="container">

        <h2 class="section-title">音樂作品總覽</h2>

        <p class="section-subtitle">
            專輯・迷你專輯・音樂作品
        </p>

        <div class="card-list">

            <div class="card">
                <img src="images/shot-callers.jpg"
                     alt="SHOT CALLERS 專輯封面">
                <h3>SHOT CALLERS</h3>
                <p>迷你專輯</p>
            </div>

            <div class="card">
                <img src="images/training-day.jpg"
                     alt="Training Day 專輯封面">
                <h3>Training Day</h3>
                <p>迷你專輯</p>
            </div>

            <div class="card">
                <img src="images/swish.jpg"
                     alt="S.W.I.S.H. 專輯封面">
                <h3>S.W.I.S.H.</h3>
                <p>迷你專輯</p>
            </div>

        </div>
    </div>
</section>

<!-- 單曲介紹 -->
<section id="singles" class="gray-section">
    <div class="container">

        <h2 class="section-title">單曲介紹</h2>

        <p class="section-subtitle">
            數位單曲・歌曲資訊
        </p>

        <div class="song-list">

            <div class="song-item">
                <h3>SAUCIN'</h3>
                <p>數位單曲</p>
            </div>

            <div class="song-item">
                <h3>MOONWALKIN'</h3>
                <p>主打歌曲</p>
            </div>

            <div class="song-item">
                <h3>MASTERPIECE</h3>
                <p>數位單曲</p>
            </div>

        </div>
    </div>
</section>

<!-- 音樂影片 -->
<section id="music-video">
    <div class="container">

        <h2 class="section-title">音樂影片</h2>

        <p class="section-subtitle">
            官方音樂錄影帶・表演影片
        </p>

        <div class="video-placeholder">
            <p>▶ 官方音樂影片播放區</p>
            <p>未來可在此加入 YouTube 影片</p>
        </div>

    </div>
</section>

<!-- 合作作品 -->
<section id="collaboration" class="gray-section">
    <div class="container">

        <h2 class="section-title">合作作品</h2>

        <p class="section-subtitle">
            與其他歌手合作的歌曲及音樂作品
        </p>

        <div class="song-list">

            <div class="song-item">
                <h3>4SHOBOIZ Vol.2: 4SHOVILLE</h3>
                <p>與 Jay Park 合作</p>
            </div>

        </div>
    </div>
</section>

<!-- 官方連結 -->
<section id="official-links">
    <div class="container">

        <h2 class="section-title">官方連結</h2>

        <p class="section-subtitle">
            音樂平台・影音平台・社群平台
        </p>

        <div class="official-links">

            <a href="https://www.youtube.com/@LNGSHOT4SHO"
               target="_blank" rel="noopener">YouTube</a>

            <a href="https://open.spotify.com/"
               target="_blank" rel="noopener">Spotify</a>

            <a href="https://music.apple.com/"
               target="_blank" rel="noopener">Apple Music</a>

            <a href="https://www.instagram.com/"
               target="_blank" rel="noopener">Instagram</a>

        </div>
    </div>
</section>

<!-- 頁尾 -->
<footer>
    <p>LNGSHOT 音樂典藏館</p>
    <p>不只是音樂・探索無限可能</p>
    <p>© 2026 LNGSHOT MUSIC ARCHIVE</p>
</footer>

<!-- 手機版選單功能 -->
<script>

function toggleMenu() {
    document.getElementById("menu").classList.toggle("active");
}

// 點擊手機選單連結後，自動收起選單
document.querySelectorAll("#menu a").forEach(function(item) {

    item.addEventListener("click", function() {

        if (window.innerWidth <= 768) {
            document.getElementById("menu").classList.remove("active");
        }

    });

});

</script>

</body>
</html>
