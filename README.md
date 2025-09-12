<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Bitcoin Loader</title>
  <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css" rel="stylesheet">
  <style>
    body {
      margin: 0;
      font-family: sans-serif;
      background: #111;
      color: gold;
    }

    #loader {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: transparent;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      z-index: 9999;
    }

    .bitcoin-logo {
      font-size: 50px;
      color: gold;
      background-color: rgba(255, 215, 0, 0.1);
      border: 2px solid gold;
      border-radius: 50%;
      width: 70px;
      height: 70px;
      display: flex;
      justify-content: center;
      align-items: center;
      margin-bottom: 20px;
    }

    .dots span {
      display: inline-block;
      height: 10px;
      width: 10px;
      margin: 0 4px;
      background: gold;
      border-radius: 50%;
      animation: blink 1.4s infinite both;
    }

    .dots span:nth-child(2) { animation-delay: 0.2s; }
    .dots span:nth-child(3) { animation-delay: 0.4s; }
    .dots span:nth-child(4) { animation-delay: 0.6s; }
    .dots span:nth-child(5) { animation-delay: 0.8s; }

    @keyframes blink {
      0%, 80%, 100% { opacity: 0.2; }
      40% { opacity: 1; }
    }

    .meta-text {
      margin-top: 20px;
      color: gold;
      font-size: 14px;
    }

    #main-content {
      display: none;
      padding: 30px;
      color: white;
    }
  </style>
 
         

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>DigiBit Mining — Menu + Translate</title>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
  <style>
    :root {
      --bg: #0a0a0a;
      --panel: #111;
      --gold: #d4af37;
      --gold-weak: #ffdd55;
      --muted: #999;
      --white: #fff;
      --lemon: #32CD32; /* lemon green */
    }
    html,body { height:100%; margin:0; font-family:Arial,system-ui,-apple-system; background:var(--bg); color:var(--white); }

    /* hamburger (lemon green smaller lines, moved down a little) */
    .hamburger {
      position: fixed;
      top: 38px;
      right: 18px;
      width:34px; height:34px;
      display:flex; flex-direction:column; justify-content:center; gap:3px;
      z-index:1200;
      cursor:pointer;
      background:transparent;
      border-radius:8px;
      transition: opacity .3s, transform .3s;
    }
    .hamburger div {
      height:2px; width:18px;
      background:var(--lemon);
      border-radius:2px;
      transition: all .25s ease;
      margin:0 auto;
    }
    .hamburger.hide { opacity:0; transform:scale(0.5); pointer-events:none; }

    /* red cross button */
    .close-btn {
      position: fixed;
      top: 46px;
      right: 20px;
      font-size:28px;
      color:red;
      z-index:1250;
      cursor:pointer;
      opacity:0;
      transform:scale(0.5);
      pointer-events:none;
      transition:opacity .3s, transform .3s;
    }
    .close-btn.show { opacity:1; transform:scale(1); pointer-events:auto; }

    /* full-screen slide menu */
    .menu {
      position: fixed;
      top: 0; right: -120%;
      width:100%; height:100%; max-width:600px;
      background:var(--panel);
      z-index:1100;
      padding:42px 22px 22px; /* extra space at top inside menu */
      box-sizing:border-box;
      transition: right .36s cubic-bezier(.2,.9,.2,1);
      overflow:auto;
    }
    .menu.show { right: 0; }

    /* Menu header (Translation inside menu) */
    .menu-header {
      display:flex; flex-direction:column; gap:8px; margin-bottom:14px;
      padding-bottom:12px; border-bottom:1px solid rgba(255,215,0,0.06);
    }
    .menu-header .label {
      background:var(--gold);
      color:#000; font-weight:800; font-size:14px;
      display:flex; gap:8px; align-items:center;
      padding:6px 10px; border-radius:6px;
    }
    .menu-header select {
      width:100%; padding:8px 10px; border-radius:8px;
      border:1px solid rgba(255,255,255,0.06);
      background:#0b0b0b; color:var(--white); font-weight:700;
    }
    .menu-header .explain { color:var(--muted); font-size:13px; margin-top:4px; }

    /* menu buttons */
    .tab-btn {
      display:flex; align-items:center; gap:12px;
      width:100%; text-align:left; padding:12px 10px; border-radius:8px;
      background:transparent; border:none; color:var(--gold); font-size:16px;
      margin:8px 0; cursor:pointer;
    }
    .tab-btn i { width:22px; text-align:center; color:var(--gold-weak); font-size:18px; }
    .tab-btn:hover { background:#121212; transform:translateX(4px); }
    .tab-btn.active { background:#222; }

    .tab-content {
      margin:18px 0 60px 0; padding:14px; border-radius:10px;
      background:#0d0d0d; border:1px solid rgba(212,175,55,0.06); color:#ddd;
      line-height:1.5; font-size:15px;
    }

    @media(min-width:820px){
      .menu { width:420px; right:-100%; border-left:6px solid rgba(212,175,55,0.05); }
    }
  </style>
</head>
<body>

  <!-- Hamburger -->
  <div class="hamburger" id="hamburger" aria-label="Open menu" title="Open menu" role="button" tabindex="0">
    <div></div><div></div><div></div>
  </div>

  <!-- Red Cross -->
  <div class="close-btn" id="closeBtn" role="button" aria-label="Close menu">✕</div>

  <!-- Slide Menu -->
  <aside class="menu" id="menu" aria-hidden="true">
    <!-- TRANSLATION -->
    <div class="menu-header" aria-label="Translation panel">
      <div class="label"><i class="fas fa-language"></i> Translation</div>
      <select id="languageSelect" aria-label="Choose language">
        <!-- 100 language / country options -->
        <option value="en" selected>🇺🇸 English (United States)</option>
        <option value="en-GB">🇬🇧 English (United Kingdom)</option>
        <option value="en-AU">🇦🇺 English (Australia)</option>
        <option value="en-CA">🇨🇦 English (Canada)</option>
        <option value="es">🇪🇸 Spanish</option>
        <option value="es-MX">🇲🇽 Spanish (Mexico)</option>
        <option value="es-AR">🇦🇷 Spanish (Argentina)</option>
        <option value="es-CO">🇨🇴 Spanish (Colombia)</option>
        <option value="fr">🇫🇷 French</option>
        <option value="fr-CA">🇨🇦 French (Canada)</option>
        <option value="de">🇩🇪 German</option>
        <option value="it">🇮🇹 Italian</option>
        <option value="pt">🇵🇹 Portuguese (Portugal)</option>
        <option value="pt-BR">🇧🇷 Portuguese (Brazil)</option>
        <option value="ru">🇷🇺 Russian</option>
        <option value="uk">🇺🇦 Ukrainian</option>
        <option value="pl">🇵🇱 Polish</option>
        <option value="nl">🇳🇱 Dutch</option>
        <option value="sv">🇸🇪 Swedish</option>
        <option value="no">🇳🇴 Norwegian</option>
        <option value="da">🇩🇰 Danish</option>
        <option value="fi">🇫🇮 Finnish</option>
        <option value="el">🇬🇷 Greek</option>
        <option value="cs">🇨🇿 Czech</option>
        <option value="sk">🇸🇰 Slovak</option>
        <option value="hu">🇭🇺 Hungarian</option>
        <option value="ro">🇷🇴 Romanian</option>
        <option value="bg">🇧🇬 Bulgarian</option>
        <option value="sr">🇷🇸 Serbian</option>
        <option value="hr">🇭🇷 Croatian</option>
        <option value="sl">🇸🇮 Slovenian</option>
        <option value="et">🇪🇪 Estonian</option>
        <option value="lv">🇱🇻 Latvian</option>
        <option value="lt">🇱🇹 Lithuanian</option>
        <option value="is">🇮🇸 Icelandic</option>
        <option value="ga">🇮🇪 Irish</option>
        <option value="mt">🇲🇹 Maltese</option>
        <option value="sq">🇦🇱 Albanian</option>
        <option value="mk">🇲🇰 Macedonian</option>
        <option value="bs">🇧🇦 Bosnian</option>
        <option value="be">🇧🇾 Belarusian</option>
        <option value="hy">🇦🇲 Armenian</option>
        <option value="ka">🇬🇪 Georgian</option>
        <option value="az">🇦🇿 Azerbaijani</option>
        <option value="kk">🇰🇿 Kazakh</option>
        <option value="uz">🇺🇿 Uzbek</option>
        <option value="ky">🇰🇬 Kyrgyz</option>
        <option value="mn">🇲🇳 Mongolian</option>
        <option value="ne">🇳🇵 Nepali</option>
        <option value="si">🇱🇰 Sinhala</option>
        <option value="my">🇲🇲 Burmese</option>
        <option value="km">🇰🇭 Khmer</option>
        <option value="lo">🇱🇦 Lao</option>
        <option value="th">🇹🇭 Thai</option>
        <option value="vi">🇻🇳 Vietnamese</option>
        <option value="id">🇮🇩 Indonesian</option>
        <option value="ms">🇲🇾 Malay</option>
        <option value="tl">🇵🇭 Filipino (Tagalog)</option>
        <option value="ceb">🇵🇭 Cebuano</option>
        <option value="jw">🇮🇩 Javanese</option>
        <option value="su">🇮🇩 Sundanese</option>
        <option value="ja">🇯🇵 Japanese</option>
        <option value="ko">🇰🇷 Korean</option>
        <option value="zh-CN">🇨🇳 Chinese (Simplified)</option>
        <option value="zh-TW">🇹🇼 Chinese (Traditional)</option>
        <option value="hi">🇮🇳 Hindi</option>
        <option value="bn">🇧🇩 Bengali</option>
        <option value="ur">🇵🇰 Urdu</option>
        <option value="fa">🇮🇷 Persian (Farsi)</option>
        <option value="ar">🇸🇦 Arabic (Standard)</option>
        <option value="pa">🇮🇳 Punjabi</option>
        <option value="gu">🇮🇳 Gujarati</option>
        <option value="mr">🇮🇳 Marathi</option>
        <option value="ta">🇮🇳 Tamil</option>
        <option value="te">🇮🇳 Telugu</option>
        <option value="kn">🇮🇳 Kannada</option>
        <option value="ml">🇮🇳 Malayalam</option>
        <option value="or">🇮🇳 Odia</option>
        <option value="as">🇮🇳 Assamese</option>
        <option value="ps">🇦🇫 Pashto</option>
        <option value="tg">🇹🇯 Tajik</option>
        <option value="tk">🇹🇲 Turkmen</option>
        <option value="lb">🇱🇺 Luxembourgish</option>
        <option value="eo">🌐 Esperanto</option>
        <option value="sw">🇰🇪 Swahili</option>
        <option value="am">🇪🇹 Amharic</option>
        <option value="so">🇸🇴 Somali</option>
        <option value="ht">🇭🇹 Haitian Creole</option>
        <option value="qu">🇵🇪 Quechua</option>
        <option value="gn">🇵🇾 Guarani</option>
        <option value="fy">🇳🇱 Frisian</option>
        <option value="yi">🌐 Yiddish</option>
        <option value="yo">🇳🇬 Yoruba</option>
        <option value="ig">🇳🇬 Igbo</option>
        <option value="ha">🇳🇬 Hausa</option>
        <option value="zu">🇿🇦 Zulu</option>
        <option value="xh">🇿🇦 Xhosa</option>
      </select>
      <div class="explain">Pick your country & language to auto-translate.</div>
    </div>

    <!-- Menu items -->
    <button class="tab-btn" onclick="showTab('how', this)"><i class="fas fa-play-circle"></i> How to Start</button>
    <button class="tab-btn" onclick="showTab('blog', this)"><i class="fas fa-blog"></i> Blog</button>
    <button class="tab-btn" onclick="showTab('education', this)"><i class="fas fa-graduation-cap"></i> Education</button>
    <button class="tab-btn" onclick="showTab('withdraw', this)"><i class="fas fa-wallet"></i> Withdraw</button>
    <button class="tab-btn" onclick="showTab('faq', this)"><i class="fas fa-question-circle"></i> FAQ</button>
    <button class="tab-btn" onclick="showTab('community', this)"><i class="fas fa-users"></i> Community</button>
    <button class="tab-btn" onclick="showTab('terms', this)"><i class="fas fa-file-contract"></i> Terms</button>
    <button class="tab-btn" onclick="showTab('privacy', this)"><i class="fas fa-shield-alt"></i> Privacy</button>
    <button class="tab-btn" onclick="showTab('contact', this)"><i class="fas fa-envelope"></i> Contact</button>
    <button class="tab-btn" onclick="showTab('money', this)"><i class="fas fa-coins"></i> Money</button>

    <div class="tab-content" id="tab-content">
      <p>🚀 Welcome to Digibit — start mining and growing with confidence. Open the menu to explore sections and change language at the top.</p>
    </div>
  </aside>

  <!-- Hidden Google Translate element -->
  <div id="google_translate_element" style="display:none"></div>

  <script>
    const hamburger = document.getElementById('hamburger');
    const menu = document.getElementById('menu');
    const closeBtn = document.getElementById('closeBtn');

    function openMenu(){
      menu.classList.add('show');
      hamburger.classList.add('hide');
      closeBtn.classList.add('show');
    }
    function closeMenu(){
      menu.classList.remove('show');
      hamburger.classList.remove('hide');
      closeBtn.classList.remove('show');
    }

    hamburger.addEventListener('click', openMenu);
    closeBtn.addEventListener('click', closeMenu);

    function showTab(tabName, element){
      const content = {
        how: "🚀 Getting started is easy! Create your account, choose your mining plan, and watch your Bitcoin grow in real-time.",
        blog: "📰 Stay updated with our mining tips and crypto news.",
        education: "📚 Step-by-step guides and tutorials for miners.",
        withdraw: "💳 Withdraw your earnings securely to your wallet.",
        faq: "❓ Answers to common mining questions.",
        community: "🤝 Join our DigiBit community and connect worldwide.",
        terms: "📄 Clear terms and conditions.",
        privacy: "🔒 Your privacy is protected with top encryption.",
        contact: "📩 Contact: jameswhite117799@gmail.com",
        money: "💰 Explore plans, ROI, and how you can earn."
      };
      document.getElementById('tab-content').innerHTML = `<p>${content[tabName]}</p>`;
      document.querySelectorAll('.tab-btn').forEach(b=>b.classList.remove('active'));
      element.classList.add('active');
    }

    function googleTranslateElementInit() {
      new google.translate.TranslateElement({pageLanguage: 'en', autoDisplay: false}, 'google_translate_element');
    }

    const languageSelect = document.getElementById('languageSelect');
    languageSelect.addEventListener('change', () => {
      const lang = languageSelect.value;
      const combo = document.querySelector('.goog-te-combo');
      if(combo){ combo.value = lang; combo.dispatchEvent(new Event('change')); }
    });

    (function loadGT(){
      const s = document.createElement('script');
      s.src = "https://translate.google.com/translate_a/element.js?cb=googleTranslateElementInit";
      s.async = true;
      document.head.appendChild(s);
    })();
  </script>
</body>
</html>



</head>
<body>

  <!-- Loader -->
  <div id="loader">
    <div class="bitcoin-logo"><i class="fab fa-bitcoin"></i></div>
    <div class="dots">
      <span></span><span></span><span></span><span></span><span></span>
    </div>
    <div class="meta-text">Digibit Mining⛏️</div>
  </div>

  <!-- Main Content -->
  <div id="main-content">
    <h1>Welcome to Digibit!</h1>
<!-- 🔥 Digibit Scrolling Ticker with Static BREAKING NEWS & Moving Coins -->
<div style="position: fixed; top: 0; left: 0; width: 100%; z-index: 9999; background: black; color: gold; font-family: sans-serif; font-size: 15px; display: flex; align-items: center; border-bottom: 2px solid silver; height: 40px; overflow: hidden;">
  
  <!-- Static BREAKING NEWS -->
  <div style="background: white; color: red; font-weight: bold; padding: 0 12px; height: 100%; display: flex; align-items: center; white-space: nowrap;">
    BREAKING NEWS:
  </div>
  
  <!-- Scrolling Area -->
  <div style="flex: 1; overflow: hidden;">
    <div id="ticker" style="display: inline-block; padding-left: 100%; animation: scroll 25s linear infinite; white-space: nowrap;">
      Loading crypto prices...
    </div>
  </div>

</div>

<!-- Push page down so it's not hidden -->
<style>
  body {
    padding-top: 45px;
  }
  @keyframes scroll {
    0% { transform: translateX(0); }
    100% { transform: translateX(-100%); }
  }
  .coin-logo {
    height: 16px;
    vertical-align: middle;
    margin-right: 4px;
    border-radius: 50%;
  }
</style>

<script>
  async function fetchTickerData() {
    try {
      const res = await fetch("https://api.coingecko.com/api/v3/coins/markets?vs_currency=usd&order=market_cap_desc&per_page=5&page=1&sparkline=false");
      const coins = await res.json();

      const motivation = `
        <span style="margin-right: 40px; color: gold;">
          Bitcoin mining ⛏️ is the future. Stay sharp. 💰
        </span>
      `;

      const tickerHTML = motivation + coins.map(coin => {
        const change = coin.price_change_percentage_24h.toFixed(2);
        const arrow = change > 0 ? '▲' : '▼';
        const color = change > 0 ? 'lightgreen' : 'red';

        return `
          <span style="margin-right: 30px;">
            <img src="${coin.image}" alt="${coin.symbol}" class="coin-logo">
            <strong>${coin.name} (${coin.symbol.toUpperCase()})</strong>:
            $${coin.current_price.toLocaleString()}
            <span style="color: ${color};">${arrow} ${change}%</span>
          </span>
        `;
      }).join('');

      document.getElementById("ticker").innerHTML = tickerHTML;
    } catch (e) {
      document.getElementById("ticker").textContent = "Error loading crypto prices.";
    }
  }

  fetchTickerData();
  setInterval(fetchTickerData, 60000); // update every 60 sec
</script>

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Digibit Live Crypto Dashboard</title>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <style>
    body {
      background: #111;
      color: #fff;
      font-family: 'Segoe UI', sans-serif;
      padding: 30px;
      text-align: center;
    }

    h1, h2 {
      color: gold;
    }

    .section {
      margin-top: 40px;
    }

    .price, .dominance {
      font-size: 24px;
      margin: 10px 0;
      color: #0f0;
    }

    .table {
      width: 100%;
      max-width: 600px;
      margin: 0 auto;
      border-collapse: collapse;
      margin-top: 20px;
    }

    .table th, .table td {
      border-bottom: 1px solid #444;
      padding: 10px;
      text-align: left;
    }

    .table th {
      color: silver;
      font-weight: bold;
    }

    .coin-img {
      width: 24px;
      height: 24px;
      vertical-align: middle;
      margin-right: 8px;
    }

    .green {
      color: #0f0;
    }

    .red {
      color: #f55;
    }
  </style>
</head>
<body>

  <h1>💰 DIGIBIT MINING CRYPTO STATS ⛏️</h1>

  <div class="section">
    <h2>Live Bitcoin Price (USD)</h2>
    <div id="btc-price" class="price">Loading...</div>
  </div>

  <div class="section">
    <h2>📊 Top 5 Coins by Market Cap</h2>
    <table class="table" id="top-coins">
      <thead>
        <tr>
          <th>#</th>
          <th>Coin</th>
          <th>Price</th>
          <th>Change (24h)</th>
        </tr>
      </thead>
      <tbody></tbody>
    </table>
  </div>

  <div class="section">
    <h2>📈 Market Dominance & Total Volume</h2>
    <div class="dominance" id="dominance">Loading...</div>
  </div>

  <script>
    async function loadCryptoData() {
      try {
        // 1. Live Bitcoin Price
        const btcRes = await fetch("https://api.coingecko.com/api/v3/simple/price?ids=bitcoin&vs_currencies=usd");
        const btcData = await btcRes.json();
        document.getElementById("btc-price").innerText = `$${btcData.bitcoin.usd.toLocaleString()}`;

        // 2. Top 5 Coins
        const topRes = await fetch("https://api.coingecko.com/api/v3/coins/markets?vs_currency=usd&order=market_cap_desc&per_page=5&page=1&sparkline=false");
        const topCoins = await topRes.json();
        const tbody = document.querySelector("#top-coins tbody");
        tbody.innerHTML = "";

        topCoins.forEach((coin, index) => {
          const changeClass = coin.price_change_percentage_24h >= 0 ? "green" : "red";
          tbody.innerHTML += `
            <tr>
              <td>${index + 1}</td>
              <td><img class="coin-img" src="${coin.image}" alt="${coin.name}">${coin.name}</td>
              <td>$${coin.current_price.toLocaleString()}</td>
              <td class="${changeClass}">${coin.price_change_percentage_24h.toFixed(2)}%</td>
            </tr>
          `;
        });

        // 3. Market Dominance & Volume
        const globalRes = await fetch("https://api.coingecko.com/api/v3/global");
        const globalData = await globalRes.json();
        const btcDom = globalData.data.market_cap_percentage.btc.toFixed(1);
        const ethDom = globalData.data.market_cap_percentage.eth.toFixed(1);
        const totalVolume = globalData.data.total_volume.usd.toLocaleString();

        document.getElementById("dominance").innerText =
          `BTC Dominance: ${btcDom}% | ETH: 💰${ethDom}% | Total Volume: $${totalVolume}`;

      } catch (err) {
        document.getElementById("btc-price").innerText = "Error loading data.";
        document.getElementById("dominance").innerText = "Failed to load market info.";
      }
    }

    loadCryptoData();
    setInterval(loadCryptoData, 15000); // refresh every 15 seconds
  </script>

</body>
</html>


<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Wheel of Rewards</title>
  <style>
    body {
      margin: 0;
      padding: 0;
      font-family: Arial, sans-serif;
      text-align: center;
      background: #0b0b0b;
      color: white;
    }

    .wheel-container {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: flex-start;
      padding: 40px 20px;
    }

    h2 {
      color: gold;
      margin-bottom: 10px;
    }

    #spinsLeft, #resetTimer {
      margin-bottom: 10px;
      font-size: 16px;
    }

    #spinsLeft {
      color: #32CD32;
    }

    #resetTimer {
      color: #FFD700;
    }

    canvas {
      background: radial-gradient(circle at center, #1a1a1a, #0d0d0d);
      border-radius: 50%;
      border: 12px solid #333;
      max-width: 90vw;
      height: auto;
      box-shadow: 0 0 25px rgba(255, 215, 0, 0.6);
    }

    #spinBtn {
      margin-top: 20px;
      padding: 14px 30px;
      font-size: 20px;
      border: none;
      border-radius: 12px;
      background: linear-gradient(45deg, #32CD32, #28a428);
      color: white;
      cursor: pointer;
      font-weight: bold;
      box-shadow: 0 0 15px #32CD32;
      transition: transform 0.3s;
    }
    #spinBtn:hover { transform: scale(1.1); }

    #resultBox {
      margin-top: 20px;
      padding: 15px 25px;
      border-radius: 12px;
      font-size: 18px;
      font-weight: bold;
      background: rgba(0,0,0,0.7);
      color: gold;
      box-shadow: 0 0 15px gold;
      display: none;
    }
  </style>
</head>
<body>

  <div class="wheel-container">
    <h2>🎰 Spin the Wheel & Earn Rewards 🎰</h2>
    <div id="spinsLeft"></div>
    <div id="resetTimer"></div>
    <canvas id="wheel" width="400" height="400"></canvas>
    <button id="spinBtn">Spin</button>
    <div id="resultBox"></div>
  </div>

  <!-- Confetti -->
  <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>

  <!-- Sounds -->
  <audio id="winSound" preload="auto">
    <source src="https://www.soundjay.com/button/sounds/button-16.mp3" type="audio/mpeg">
  </audio>
  <audio id="spinMusic" preload="auto" loop>
    <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3" type="audio/mpeg">
  </audio>

  <script>
    const canvas = document.getElementById("wheel");
    const ctx = canvas.getContext("2d");
    const spinBtn = document.getElementById("spinBtn");
    const winSound = document.getElementById("winSound");
    const spinMusic = document.getElementById("spinMusic");
    const resultBox = document.getElementById("resultBox");
    const spinsLeftEl = document.getElementById("spinsLeft");
    const resetTimerEl = document.getElementById("resetTimer");

    const MAX_SPINS = 20;

    // Get midnight reset time
    function getMidnight() {
      let now = new Date();
      let midnight = new Date(now);
      midnight.setHours(24, 0, 0, 0);
      return midnight;
    }

    // Load spins left from localStorage
    let today = new Date().toLocaleDateString();
    let storedData = JSON.parse(localStorage.getItem("spinData")) || {};
    if (storedData.date !== today) {
      storedData = { date: today, spins: MAX_SPINS };
      localStorage.setItem("spinData", JSON.stringify(storedData));
    }
    let spinsLeft = storedData.spins;

    function updateSpinsDisplay() {
      spinsLeftEl.textContent = `🎯 Spins Left Today: ${spinsLeft}/${MAX_SPINS}`;
    }
    updateSpinsDisplay();

    // Countdown timer
    function updateResetTimer() {
      let now = new Date();
      let midnight = getMidnight();
      let diff = midnight - now;

      let hours = Math.floor(diff / 1000 / 60 / 60);
      let minutes = Math.floor((diff / 1000 / 60) % 60);
      let seconds = Math.floor((diff / 1000) % 60);

      resetTimerEl.textContent = `⏳ Spins reset in: ${hours}h ${minutes}m ${seconds}s`;

      if (diff <= 0) {
        spinsLeft = MAX_SPINS;
        storedData = { date: new Date().toLocaleDateString(), spins: spinsLeft };
        localStorage.setItem("spinData", JSON.stringify(storedData));
        updateSpinsDisplay();
      }
    }
    setInterval(updateResetTimer, 1000);
    updateResetTimer();

    const slices = [
      "🎁 10BTC","🧨 None","🎰 +5 Spin","💵 30BTC",
      "💷 5BTC","💰 20BTC","💣 None","💴 $20",
      "💎 15BTC","🎲 10BTC","🪙 35BTC","💵 40BTC"
    ];
    const colors = ["#FF5733","#33FF57","#3357FF","#FF33A6",
                    "#FFD433","#33FFF2","#9D33FF","#FF8C33",
                    "#33FF8C","#8CFF33","#338CFF","#FF3333"];

    let startAngle = 0;
    let arc = (2 * Math.PI) / slices.length;
    let spinTimeout = null;
    let spinAngleStart = 0;
    let spinTime = 0;
    let spinTimeTotal = 0;

    function drawWheel(highlightIndex = -1) {
      const size = Math.min(canvas.width, canvas.height) / 2;
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      ctx.strokeStyle = "black";
      ctx.lineWidth = 2;
      ctx.font = `${Math.floor(size/12)}px Arial`;

      for (let i = 0; i < slices.length; i++) {
        const angle = startAngle + i * arc;
        ctx.fillStyle = colors[i];
        ctx.beginPath();
        ctx.moveTo(size, size);
        ctx.arc(size, size, size-10, angle, angle + arc, false);
        ctx.lineTo(size, size);
        ctx.fill();
        ctx.stroke();

        if (i === highlightIndex) {
          ctx.save();
          ctx.shadowColor = "gold";
          ctx.shadowBlur = 40;
          ctx.beginPath();
          ctx.moveTo(size, size);
          ctx.arc(size, size, size-10, angle, angle + arc, false);
          ctx.lineTo(size, size);
          ctx.fill();
          ctx.restore();
        }

        ctx.save();
        ctx.fillStyle = "white";
        ctx.translate(size + Math.cos(angle + arc/2) * (size-40),
                      size + Math.sin(angle + arc/2) * (size-40));
        ctx.rotate(angle + arc/2);
        ctx.fillText(slices[i], -ctx.measureText(slices[i]).width / 2, 0);
        ctx.restore();
      }

      ctx.fillStyle = "gold";
      ctx.beginPath();
      ctx.moveTo(size-10, 10);
      ctx.lineTo(size+10, 10);
      ctx.lineTo(size, 40);
      ctx.closePath();
      ctx.fill();
    }

    function rotateWheel() {
      spinTime += 30;
      if (spinTime >= spinTimeTotal) {
        stopRotateWheel();
        return;
      }
      const spinAngle = spinAngleStart - easeOut(spinTime, 0, spinAngleStart, spinTimeTotal);
      startAngle += (spinAngle * Math.PI) / 180;
      drawWheel();
      spinTimeout = setTimeout(rotateWheel, 30);
    }

    function stopRotateWheel() {
      clearTimeout(spinTimeout);
      spinMusic.pause();
      spinMusic.currentTime = 0;

      const degrees = (startAngle * 180) / Math.PI + 90;
      const arcd = (arc * 180) / Math.PI;
      const index = Math.floor((360 - (degrees % 360)) / arcd);

      drawWheel(index);

      winSound.play();
      confetti({ particleCount: 200, spread: 80, origin: { y: 0.6 } });

      resultBox.innerText = `🎉 You Won: ${slices[index]} 🎉`;
      resultBox.style.display = "block";
    }

    function easeOut(t, b, c, d) {
      const ts = (t /= d) * t;
      const tc = ts * t;
      return b + c * (tc + -3 * ts + 3 * t);
    }

    spinBtn.addEventListener("click", () => {
      if (spinsLeft <= 0) {
        alert("❌ You have used all 20 spins for today. Come back tomorrow!");
        return;
      }

      spinsLeft--;
      storedData.spins = spinsLeft;
      localStorage.setItem("spinData", JSON.stringify(storedData));
      updateSpinsDisplay();

      spinAngleStart = Math.random() * 10 + 10;
      spinTime = 0;
      spinTimeTotal = Math.random() * 3000 + 4000;

      resultBox.style.display = "none";
      spinMusic.play();
      rotateWheel();
    });

    drawWheel();
  </script>

</body>
</html>


<h1>Digibit Dashboard</h1>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Digibit Win 🔥</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            text-align: center;
            background-color: #121212;
            color: white;
            margin: 0;
            padding: 0;
        }

        .container {
            padding: 20px;
        }

        .btn {
            background-color: gold;
            color: black;
            border: none;
            padding: 10px 20px;
            margin: 10px;
            cursor: pointer;
            font-size: 18px;
            border-radius: 5px;
        }

        .btc-balance, .ref-balance {
            font-size: 20px;
            margin: 10px 0;
        }

        .dark-mode {
            background-color: black;
            color: white;
        }

        nav {
            background-color: gold;
            padding: 10px;
        }

        nav a {
            color: black;
            margin: 10px;
            text-decoration: none;
            font-weight: bold;
        }

        section {
            display: none;
            padding: 20px;
        }

        .active {
            display: block;
        }

        footer {
            margin-top: 20px;
            padding: 10px;
            background: gold;
            color: black;
        }

        input, textarea {
            width: 80%;
            padding: 10px;
            margin: 10px 0;
            border-radius: 5px;
            border: none;
        }

        .invite-container {
            margin-top: 15px;
        }

        #inviteLink {
            background: #fff;
            color: black;
            padding: 5px;
            border-radius: 5px;
            display: inline-block;
            word-break: break-all;
        }
    </style>
</head>
<body





    <div class="container">
      <h1><p class="power">🌠0.77 | GH/s Statistics</p></h1>
      <p class="btc-balance"><h1>BTC Balance: <span id="balance"
      </span>
       0.000000000</h1></span> </p><!-- Font Awesome (only include once per page) -->
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">

<style>
  .btc-spin {
    display:inline-block;
    font-size:24px;           /* small */
    color:gold;               /* bitcoin vibe */
    animation: spin 4s linear infinite;
  }
  @keyframes spin {
    to { transform: rotate(360deg); }
  }
</style>

<!-- Use anywhere in your HTML -->
<i class="fab fa-bitcoin btc-spin" aria-label="Bitcoin"></i>
      <p class="ref-balance"><h1>Referral Balance: <span id="refBalance">0.000000000</h1></span> </p>

        <div class="invite-container">
          <p>💑<h1>Invite your friend and earn 0.000000500</h1></p>
          <h1>Minimum withdrawal is 7.000000000 BTC</h1>
          
            <p id="inviteLink"></p>
            <button class="btn" onclick="copyInviteLink()">Copy Link</button>
        </div>

        <button class="btn" onclick="claimBonus()">Claim Daily Bonus</button>
        <button class="btn" onclick="withdraw()">Withdraw</button>
        <button class="btn" onclick="toggleDarkMode()">Toggle Dark Mode</button>
    </div>




<!-- Mining Calculator & Hash Rate Monitor -->
<div id="mining-tools" style="padding:20px; background:#111; color:#fff; border-radius:10px; font-family:sans-serif; max-width:600px;">

    <h2 style="margin-bottom:15px;">⛏ Mining Calculator</h2>
    <label>💻 Hash Rate (MH/s):</label>
    <input type="number" id="hashrate" placeholder="Enter MH/s" style="width:100%; padding:8px; margin:5px 0; border-radius:5px; border:none;">

    <label>⚡ Power Consumption (Watts):</label>
    <input type="number" id="power" placeholder="Enter Watts" style="width:100%; padding:8px; margin:5px 0; border-radius:5px; border:none;">

    <label>💲 Electricity Cost ($ per kWh):</label>
    <input type="number" id="cost" placeholder="Enter cost" step="0.01" style="width:100%; padding:8px; margin:5px 0; border-radius:5px; border:none;">

    <button onclick="calculateProfit()" style="width:100%; padding:10px; background:gold; border:none; border-radius:5px; font-weight:bold; cursor:pointer;">
        Calculate Profit
    </button>

    <div id="profit-result" style="margin-top:10px; background:#222; padding:10px; border-radius:5px;">Enter details to calculate...</div>

    <h2 style="margin-top:20px;">📊 Live Hash Rate Monitor</h2>
    <div id="hash-monitor" style="background:#222; padding:10px; border-radius:5px;">
        Current Hash Rate: <span id="live-hash">0</span> MH/s
    </div>
</div>

<script>
function calculateProfit() {
    const hashrate = parseFloat(document.getElementById("hashrate").value);
    const power = parseFloat(document.getElementById("power").value);
    const cost = parseFloat(document.getElementById("cost").value);

    if (isNaN(hashrate) || isNaN(power) || isNaN(cost)) {
        document.getElementById("profit-result").innerHTML = "⚠️ Please enter all values.";
        return;
    }

    // Basic calculation (example for Ethereum-like coin)
    const revenuePerMH = 0.05; // $ per MH/s per day (example rate)
    const dailyRevenue = hashrate * revenuePerMH;
    const dailyElectricityCost = (power / 1000) * cost * 24;
    const dailyProfit = dailyRevenue - dailyElectricityCost;

    document.getElementById("profit-result").innerHTML = `
        💵 Daily Revenue: $${dailyRevenue.toFixed(2)}<br>
        🔌 Daily Electricity Cost: $${dailyElectricityCost.toFixed(2)}<br>
        📈 Daily Profit: <strong style="color:${dailyProfit >= 0 ? 'lightgreen' : 'red'};">$${dailyProfit.toFixed(2)}</strong>
    `;
}

// Simulate Live Hash Rate Monitor
let currentHash = 100; // starting MH/s
setInterval(() => {
    const fluctuation = (Math.random() - 0.5) * 5; // +/- 2.5 MH/s
    currentHash = Math.max(0, currentHash + fluctuation);
    document.getElementById("live-hash").innerText = currentHash.toFixed(2);
}, 3000);
</script>

    <section id="home" class="active">
        <div class="poll-container">
    <h2>🪙 Bitcoin Mining Poll</h2>
    <p>Which is the best mining strategy?</p>

    <div class="poll-options">
        <label>
            <input type="radio" name="poll" value="cloud">
            Cloud Mining
        </label>
        <label>
            <input type="radio" name="poll" value="hardware">
            Hardware Mining
        </label>
        <label>
            <input type="radio" name="poll" value="pool">
            Pool Mining
        </label>
    </div>

    <button onclick="submitVote()">Vote</button>

    <div id="poll-results" class="poll-results" style="display:none;">
        <h3>Live Results:</h3>
        <div id="result-cloud">Cloud Mining: 0%</div>
        <div id="result-hardware">Hardware Mining: 0%</div>
        <div id="result-pool">Pool Mining: 0%</div>
    </div>
</div>

<style>
.poll-container {
    background: #111;
    color: gold;
    padding: 20px;
    border-radius: 10px;
    width: 300px;
    font-family: Arial, sans-serif;
}
.poll-options label {
    display: block;
    margin: 10px 0;
    cursor: pointer;
}
button {
    background: gold;
    color: #111;
    border: none;
    padding: 10px;
    border-radius: 5px;
    cursor: pointer;
}
button:hover {
    background: orange;
}
.poll-results {
    margin-top: 20px;
    font-weight: bold;
}
</style>

<script>
let votes = JSON.parse(localStorage.getItem("bitcoinPollVotes")) || {
    cloud: 0,
    hardware: 0,
    pool: 0
};

function submitVote() {
    let choice = document.querySelector('input[name="poll"]:checked');
    if (!choice) {
        alert("Please select an option before voting!");
        return;
    }

    let selected = choice.value;
    votes[selected]++;

    localStorage.setItem("bitcoinPollVotes", JSON.stringify(votes));

    showResults();
}

function showResults() {
    let totalVotes = votes.cloud + votes.hardware + votes.pool;
    if (totalVotes === 0) totalVotes = 1; // Avoid division by zero

    document.getElementById("result-cloud").innerText = 
        `Cloud Mining: ${((votes.cloud / totalVotes) * 100).toFixed(1)}%`;
    document.getElementById("result-hardware").innerText = 
        `Hardware Mining: ${((votes.hardware / totalVotes) * 100).toFixed(1)}%`;
    document.getElementById("result-pool").innerText = 
        `Pool Mining: ${((votes.pool / totalVotes) * 100).toFixed(1)}%`;

    document.getElementById("poll-results").style.display = "block";
}

// Auto show results if already voted
if (votes.cloud + votes.hardware + votes.pool > 0) {
    showResults();
}
</script>
        
        <h1>Welcome to Digibit Mining 🔥</h1>
        <p>Earn Bitcoin automatically. Your BTC balance increases dynamically in real-time.</p>
    </section>

    <section id="features">
        <h1>Features</h1>
        <p>- **Auto-Mining**: BTC balance grows automatically.</p>
        <p>- **Daily Bonus**: Get free BTC every 24 hours.</p>
        <p>- **Referral Earnings**: Earn 0.000000500 BTC per successful referral.</p>
        <p>- **Withdrawals**: PayPal, Bitcoin Wallet, Cash App, and more.</p>
    </section>

    <script>
        let balance = parseFloat(localStorage.getItem("btcBalance")) || 0;
        let refBalance = parseFloat(localStorage.getItem("refBalance")) || 0;
        let dailyBonusClaimed = false;

        function claimBonus() {
            if (!dailyBonusClaimed) {
                balance += 0.000000500;
                dailyBonusClaimed = true;
                alert("Daily bonus claimed!");
                updateBalance();
            } else {
                alert("You have already claimed your daily bonus today!");
            }
        }

        function withdraw() {
            if (balance < 7) {
                alert("Insufficient Bitcoin balance!");
            } else {
                alert("Withdrawal successful!");
                balance = 0;
                updateBalance();
            }
        }

        function updateBalance() {
            document.getElementById("balance").innerText = balance.toFixed(9);
            document.getElementById("refBalance").innerText = refBalance.toFixed(9);
            localStorage.setItem("btcBalance", balance);
            localStorage.setItem("refBalance", refBalance);
        }

        function toggleDarkMode() {
            document.body.classList.toggle("dark-mode");
        }

        function showSection(sectionId) {
            let sections = document.querySelectorAll("section");
            sections.forEach(section => {
                section.classList.remove("active");
            });
            document.getElementById(sectionId).classList.add("active");
        }

        function autoMine() {
            setInterval(() => {
                balance += 0.000000005;
                updateBalance();
            }, 2000);
        }

        function generateInviteLink() {
            let userRefId = localStorage.getItem("userRefId");
            if (!userRefId) {
                userRefId = Math.random().toString(36).substr(2, 9);
                localStorage.setItem("userRefId", userRefId);
            }
            let link = window.location.href.split('?')[0] + "?ref=" + userRefId;
            document.getElementById("inviteLink").innerText = link;
        }

        function copyInviteLink() {
            let text = document.getElementById("inviteLink").innerText;
            navigator.clipboard.writeText(text).then(() => {
                alert("Referral link copied!");
            });
        }

        autoMine();
        generateInviteLink();
        updateBalance();
    </script>
</body>
</html>




<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Bitcoin Mining</title>
  <!-- Import Google Font -->
  <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;700&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'Montserrat', Arial, sans-serif;
      background: linear-gradient(to right, #d4af37, #c0c0c0); /* gold to silver */
      margin: 0;
      padding: 0;
      color: #333;
    }
    /* Header and Navigation */
    header {
      background: rgba(0, 0, 0, 0.8);
      padding: 10px 20px;
      position: sticky;
      top: 0;
      z-index: 100;
    }
    .navbar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      color: #fff;
    }
    .logo {
      font-size: 24px;
      font-weight: bold;
    }
    .nav-links {
      list-style: none;
      display: flex;
      margin: 0;
      padding: 0;
    }
    .nav-links li {
      margin: 0 15px;
    }
    .nav-links li a {
      color: #fff;
      text-decoration: none;
      font-size: 16px;
      transition: color 0.3s;
    }
    .nav-links li a:hover {
      color: #ffd700;
    }
    /* Hero Section */
    .hero {
      background: url('https://source.unsplash.com/1600x900/?bitcoin,blockchain') no-repeat center center/cover;
      height: 400px;
      position: relative;
      display: flex;
      align-items: center;
      justify-content: center;
      color: #fff;
      text-align: center;
    }
    .hero-overlay {
      background: rgba(0, 0, 0, 0.5);
      padding: 20px;
      border-radius: 10px;
    }
    .hero h1 {
      font-size: 48px;
      margin: 0;
    }
    .hero p {
      font-size: 20px;
      margin: 10px 0 20px;
    }
    .cta-btn {
      font-size: 18px;
      padding: 10px 20px;
      background: #ffd700;
      border: none;
      border-radius: 5px;
      color: #000;
      text-decoration: none;
      transition: background 0.3s;
    }
    .cta-btn:hover {
      background: #e6c200;
    }
    /* Main Container */
    .container {
      padding: 20px;
      max-width: 1000px;
      margin: auto;
    }
    .balance-box, .referral-box, .daily-box {
      font-size: 18px;
      font-weight: bold;
      margin: 20px 0;
      background: rgba(255, 255, 255, 0.8);
      padding: 15px;
      border-radius: 10px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    }
    .mine-btn, .withdraw-btn {
      font-size: 18px;
      padding: 10px 20px;
      background: #ffd700;
      border: none;
      cursor: pointer;
      border-radius: 5px;
      margin: 10px;
      transition: background 0.3s;
    }
    .mine-btn:hover, .withdraw-btn:hover {
      background: #e6c200;
    }
    .withdraw-box {
      background: rgba(255, 255, 255, 0.8);
      padding: 20px;
      border-radius: 10px;
      margin-top: 20px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    }
    .withdraw-methods {
      display: none;
      margin-top: 10px;
    }
    .ticker {
      font-size: 18px;
      background: #000;
      color: #ffd700;
      padding: 5px;
      margin-top: 20px;
      border-radius: 5px;
      display: inline-block;
    }
    /* Footer */
    .footer {
      margin-top: 30px;
      font-size: 14px;
      background: rgba(0, 0, 0, 0.8);
      color: #fff;
      padding: 20px;
      text-align: center;
    }
    .footer p {
      margin: 5px 0;
    }
    .footer a {
      color: #ffd700;
      text-decoration: none;
    }
    /* Responsive Design */
    @media (max-width: 768px) {
      .hero h1 {
        font-size: 36px;
      }
      .nav-links li {
        margin: 0 10px;
      }
    }
  </style>
</head>
<body>
  <!-- Hero Section -->
  <section class="hero" id="home">
    <div class="hero-overlay">
      <p>Join the forefront of Digibit mining with professional, real, and secure solutions game.</p>
      <a href="#mining" class="cta-btn">Join Our Digibit win Now🕹️🎰🎮</a>
    </div>
  </section>

  <!-- Main Content -->
  <div class="container" id="mining">
    <h1>Digibit Mining win🔥</h1>
    <p>perform it Digibit mining And Know How To Become A Trader 🪙🌟⚜️</p>
        
    <div class="ticker">
      <span>BTC Price: <span id="btc-price">$43,000</span></span>
    </div>



    <div class="balance-box">
      <p>Our Bitcoin Buy And Sell  Is Coming Soon ☄️☄️☄️🧭</span> BTC</p>
    </div>
        
    <button class="mine-btn" onclick="mineBitcoin()">Digibit Win IS THE 🅱️</button>

    <div class="withdraw-box" id="withdraw">
      <h2>Withdraw</h2>
      <p>Minimum withdrawal: 7.000000000 BTC</p>
      <button class="withdraw-btn" onclick="showWithdraw()">⛏️🪙💎</button>
            
      <div class="withdraw-methods" id="withdrawMethods">
        <h3>Select Withdrawal Method:</h3>
        <button onclick="withdraw('Amazon Gift Card')">Amazon Gift Card</button>
        <button onclick="withdraw('Apple Gift Card')">Apple Gift Card</button>
        <button onclick="withdraw('PayPal')">PayPal</button>
        <button onclick="withdraw('Bitcoin Wallet')">Bitcoin Wallet</button>
      </div>
    </div>

    <div class="referral-box" id="referrals">
      <h2>Referral Program</h2>
      <p>Invite friends and earn 0.000000500 BTC per referral! </p>
    </div>

    <div class="daily-box">
      <h2>Daily Bonus</h2>
      <p>You receive 0.000000500 BTC every day automatically!</p>
      <p>Daily Profit: <span id="dailyProfit">0.000000000</span> BTC</p>
    </div>
  </div>

<h2 class="shine-bg">Live Mining Features Digibit</h2>
<ul class="shine-bg">
  <li>Real-time BTC mining (auto-increment)</li>
  <li>Withdraw method: Binance🌟 PayPal 🌟Cashapp... <span"></span></li>
  <li>Minimum withdrawal: 7 BTC</li>
</ul>
<li>Daily Bonus: 0.000000500 BTC</li>


<h2 class="shine-bg">How It Works</h2>
<p class="shine-bg">- BTC balance increases every 2 seconds.</p>
<p class="shine-bg">- Invite users and earn 0.000000500 BTC per referral.</p>
<p class="shine-bg">- Withdraw only when balance is 7 BTC or higher.</p>
<style>
.shine-bg {
  background: linear-gradient(120deg, silver, gold, silver);
  background-size: 200% auto;
  color: transparent;
  background-clip: text;
  -webkit-background-clip: text;
  animation: shine 3s linear infinite;
  font-weight: bold;
}

@keyframes shine {
  to {
    background-position: -200% center;
  }
}
</style>

  <script>
    let balance = parseFloat(localStorage.getItem("btcBalance")) || 0;
    let referralCount = parseInt(localStorage.getItem("referralCount")) || 0;
    let referralEarnings = parseFloat(localStorage.getItem("referralEarnings")) || 0;
    let dailyProfit = parseFloat(localStorage.getItem("dailyProfit")) || 0;
    let lastClaimed = localStorage.getItem("lastClaimed") || "";

    document.getElementById("balance").innerText = balance.toFixed(9);
    document.getElementById("referralCount").innerText = referralCount;
    document.getElementById("referralEarnings").innerText = referralEarnings.toFixed(9);
    document.getElementById("dailyProfit").innerText = dailyProfit.toFixed(9);

    function mineBitcoin() {
      balance += 0.000000005;
      document.getElementById("balance").innerText = balance.toFixed(9);
      localStorage.setItem("btcBalance", balance);
    }

    function showWithdraw() {
      document.getElementById("withdrawMethods").style.display = "block";
    }

    function withdraw(method) {
      if (balance >= 7) {
        alert("Withdrawal successful via " + method);
        balance -= 7;
        document.getElementById("balance").innerText = balance.toFixed(9);
        localStorage.setItem("btcBalance", balance);
      } else {
        alert("Insufficient balance for withdrawal!");
      }
    }

    function copyInviteLink() {
      let inviteLink = window.location.href + "?ref=" + generateReferralCode();
      navigator.clipboard.writeText(inviteLink);
      alert("Invite link copied!");
    }

    function generateReferralCode() {
      return Math.random().toString(36).substr(2, 8);
    }

    function addReferral() {
      referralCount += 1;
      referralEarnings += 0.000000500;
      balance += 0.000000500;
      document.getElementById("referralCount").innerText = referralCount;
      document.getElementById("referralEarnings").innerText = referralEarnings.toFixed(9);
      document.getElementById("balance").innerText = balance.toFixed(9);
      localStorage.setItem("referralCount", referralCount);
      localStorage.setItem("referralEarnings", referralEarnings);
      localStorage.setItem("btcBalance", balance);
    }

    function creditDailyBonus() {
      let today = new Date().toISOString().split("T")[0];
      if (lastClaimed !== today) {
        balance += 0.000000500;
        dailyProfit += 0.000000500;
        document.getElementById("balance").innerText = balance.toFixed(9);
        document.getElementById("dailyProfit").innerText = dailyProfit.toFixed(9);
        localStorage.setItem("btcBalance", balance);
        localStorage.setItem("dailyProfit", dailyProfit);
        localStorage.setItem("lastClaimed", today);
      }
    }

    creditDailyBonus();
  </script>
</body>
</html>
<!-- Footer --> 
<div class="footer" id="contact">
  <p><strong>      Privacy Policy:</strong> Your data is protected. We do not share personal information.</p>
  <p><strong>Mailing Address:</strong><br>
     Windigibit, L.L.C.<br>
     8153 N Loop W Suite 8016<br>
     Houston, TX 88594-8517<br>
     

                        <!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Double Mining Explanation</title>
</head>
<body>

    <p style="color: green;">
        Double mining refers to the practice of mining multiple cryptocurrencies simultaneously using the same hardware setup.
    </p>

    <p style="color: purple;">
        This is often done in order to maximize the return on investment for the mining equipment by harnessing its processing power to mine different assets.
    </p>

    <p style="color: black;">
        Miners can achieve this by configuring their mining software to switch between various algorithms or by joining mining pools that support multiple coins.
    </p>

    <p style="color: blue;">
        This allows them to take advantage of different network conditions and potentially increase their overall profitability.
    </p>

    <p style="color: red;">
        However, double mining can also present challenges. The hardware may experience increased wear and tear, leading to higher maintenance costs.
    </p>

    <p style="color: black;">
        Additionally, miners must balance the difficulty levels and rewards associated with each coin to ensure profitability remains viable.
    </p>

    <p style="color: green;">
        Overall, double mining is a strategy used by some miners to optimize their earnings, leveraging their resources for multiple opportunities in the ever-evolving landscape of digital assets.
        
      <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">

<style>
  .btc-roller-wrap {
    position: relative;
    width: 100%;
    height: 36px;           /* track height */
    overflow: hidden;
  }
  .btc-roller {
    position: absolute;
    left: -40px;
    top: 2px;
    font-size: 28px;        /* small */
    color: gold;
    animation: roll 6s linear infinite;
  }
  @keyframes roll {
    0%   { transform: translateX(-40px) rotate(0deg); }
    100% { transform: translateX(calc(100vw + 40px)) rotate(720deg); }
  }
</style>

<div class="btc-roller-wrap" aria-hidden="true">
  <i class="fab fa-bitcoin btc-roller"></i>
</div>





      
      
        <h1>DIGIBIT WIN</h1>
    <div class="crypto-container">
        <div class="crypto-card">
            <img src="https://assets.coingecko.com/coins/images/1/large/bitcoin.png" alt="Bitcoin">
            <p>Bitcoin</p>
        </div>
        <div class="crypto-card">
            <img src="https://assets.coingecko.com/coins/images/279/large/ethereum.png" alt="Ethereum">
            <p>Ethereum</p>
        </div>
        <div class="crypto-card">
            <img src="https://assets.coingecko.com/coins/images/325/large/Tether-logo.png" alt="Tether">
            <p>Tether</p>
        </div>
        <div class="crypto-card">
            <img src="https://assets.coingecko.com/coins/images/4128/large/Solana.jpg" alt="Solana">
            <p>Solana</p>
        </div>
        <div class="crypto-card">
            <img src="https://assets.coingecko.com/coins/images/825/large/bnb.png" alt="BNB">
            <p>BNB</p>
        </div>
        <div class="crypto-card">
            <img src="https://assets.coingecko.com/coins/images/6319/large/USD_Coin_icon.png" alt="USDC">
            <p>USDC</p>
        </div>
        <div class="crypto-card">
            <img src="https://assets.coingecko.com/coins/images/44/large/xrp-symbol-white-128.png" alt="XRP">
            <p>XRP</p>
        </div>
        <div class="crypto-card">
            <img src="https://assets.coingecko.com/coins/images/5/large/dogecoin.png" alt="Dogecoin">
            <p>Dogecoin</p>
        </div>
        <div class="crypto-card">
            <img src="https://assets.coingecko.com/coins/images/1094/large/tron-logo.png" alt="Tron">
            <p>Tron</p>
        </div>
        <div class="crypto-card">
            <img src="https://assets.coingecko.com/coins/images/975/large/cardano.png" alt="Cardano">
            <p>Cardano</p>
        </div>
        <div class="crypto-card">
            <img src="https://assets.coingecko.com/coins/images/17980/large/ton_symbol.png" alt="TON">
            <p>TON</p>
        </div>
        <div class="crypto-card">
            <img src="https://assets.coingecko.com/coins/images/11939/large/shiba.png" alt="Shiba Inu">
            <p>Shiba Inu</p>
        </div>
       
        <div class="crypto-card">
            <img src="https://assets.coingecko.com/coins/images/877/large/chainlink-new-logo.png" alt="Chainlink">
            <p>Chainlink</p>
        </div>
        <div class="crypto-card">
            <img src="https://assets.coingecko.com/coins/images/780/large/bitcoin-cash-circle.png" alt="Bitcoin Cash">
            <p>Bitcoin Cash</p>
        </div>
        <div class="crypto-card">
            <img src="https://assets.coingecko.com/coins/images/12171/large/polkadot.png" alt="Polkadot">
            <p>Polkadot</p>
        </div>
        <div class="crypto-card">
            <img src="https://assets.coingecko.com/coins/images/8418/large/leo-token.png" alt="LEO">
            <p>LEO</p>
        </div>
    </div>

</body>
</html>
      
    </p>

</body>
</html>


<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Viral Share Rewards</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: white; /* keep your normal site background */
      color: black;
      text-align: center;
      padding: 40px;
    }

    /* Viral Share Section */
    #viral-share-section {
      background: #b8860b; /* dark gold */
      padding: 40px;
      border-radius: 20px;
      color: white;
      text-align: center;
      margin: 40px auto;
      max-width: 600px;
      box-shadow: 0 0 25px gold;
    }

    #viral-share-section h1 {
      font-size: 28px;
      font-weight: bold;
      margin-bottom: 20px;
    }

    .viral-badge {
      background: rgba(0, 0, 0, 0.4);
      border-radius: 15px;
      padding: 20px;
      margin: 20px auto;
      box-shadow: 0 0 15px gold;
    }

    .viral-badge span {
      display: block;
      font-size: 18px;
      font-weight: 900;
      margin-bottom: 15px;
    }

    .viral-badge img {
      width: 60px;
      height: 60px;
      cursor: pointer;
      transition: transform 0.3s;
    }

    .viral-badge img:hover {
      transform: scale(1.2);
    }

    #rewardBox {
      margin-top: 30px;
      padding: 15px;
      font-size: 20px;
      font-weight: bold;
      color: gold;
      display: none;
      background: rgba(0,0,0,0.6);
      border-radius: 10px;
      box-shadow: 0 0 20px gold;
    }
  </style>
</head>
<body>
  
  <div id="viral-share-section">
    <h1>🚀 Going Viral Hooks</h1>

    <!-- Twitter -->
    <div class="viral-badge">
      <span style="color:#1e90ff;">Share on Twitter and get 20,000 BTC 🎁</span>
      <a href="https://twitter.com/intent/tweet?text=💎+Earn+FREE+BTC!+🚀+Join+me+at+https://yourwebsite.com" target="_blank" onclick="giveReward()">
        <img src="https://cdn-icons-png.flaticon.com/512/733/733579.png" alt="Twitter">
      </a>
    </div>

    <!-- Facebook -->
    <div class="viral-badge">
      <span style="color:#1877f2;">Share on Facebook and get 20,000 BTC 🎁</span>
      <a href="https://www.facebook.com/sharer/sharer.php?u=https://yourwebsite.com" target="_blank" onclick="giveReward()">
        <img src="https://cdn-icons-png.flaticon.com/512/733/733547.png" alt="Facebook">
      </a>
    </div>

    <!-- TikTok -->
    <div class="viral-badge">
      <span style="color:#ff0050;">Share on TikTok and get 20,000 BTC 🎁</span>
      <a href="https://www.tiktok.com/" target="_blank" onclick="giveReward()">
        <img src="https://cdn-icons-png.flaticon.com/512/3046/3046118.png" alt="TikTok">
      </a>
    </div>

    <!-- WhatsApp -->
    <div class="viral-badge">
      <span style="color:#25d366;">Share on WhatsApp and get 20,000 BTC 🎁</span>
      <a href="https://api.whatsapp.com/send?text=💎%20Earn%20FREE%20BTC!%20🚀%20Join%20me%20at%20https://yourwebsite.com" target="_blank" onclick="giveReward()">
        <img src="https://upload.wikimedia.org/wikipedia/commons/6/6b/WhatsApp.svg" alt="WhatsApp">
      </a>
    </div>

    <!-- Reward Box -->
    <div id="rewardBox">🎉 You earned 20,000 BTC 🎁</div>
  </div>

  <script>
    function giveReward() {
      const box = document.getElementById("rewardBox");
      box.style.display = "block";
      box.innerText = "uncompleted 🎁";
    }
  </script>

</body>
</html>


<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Stats Counter</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            text-align: center;
            background-color: #f8f8f8;
            color: #333;
        }

        .stats-container {
            width: 80%;
            margin: 50px auto;
            background: #fff;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
        }

        .stat {
            margin: 20px 0;
        }

        h2 {
            font-size: 32px;
            color: #e67e22; /* Orange color */
        }

        p {
            font-size: 18px;
            color: #666;
        }
    </style>
</head>
<body>

    <div class="stats-container">
        <div class="stat">
            <h2>$ <span class="counter" data-target="2190138">0</span></h2>
            <p>Money earned by users</p>
        </div>
        <div class="stat">
            <h2>⛏️ <span class="counter" data-target="1324020">0</span></h2>
            <p>Mining users</p>
        </div>
        <div class="stat">
            <h2>💑 <span class="counter" data-target="1717259">0</span></h2>
            <p>All users members</p>
        </div>
    </div>

    <script>
        const counters = document.querySelectorAll('.counter');

        counters.forEach(counter => {
            counter.innerText = '0';

            const updateCounter = () => {
                const target = +counter.getAttribute('data-target');
                const count = +counter.innerText;
                const increment = target / 100; // Adjust speed

                if (count < target) {
                    counter.innerText = Math.ceil(count + increment);
                    setTimeout(updateCounter, 20);
                } else {
                    counter.innerText = target;
                }
            };

            updateCounter();
        });
    </script>
    
    
    <!--Start of Tawk.to Script-->
<script type="text/javascript">
var Tawk_API=Tawk_API||{}, Tawk_LoadStart=new Date();
(function(){
var s1=document.createElement("script"),s0=document.getElementsByTagName("script")[0];
s1.async=true;
s1.src='https://embed.tawk.to/688be98509ef001928d467ea/1j1h8gcv5';
s1.charset='UTF-8';
s1.setAttribute('crossorigin','*');
s0.parentNode.insertBefore(s1,s0);
})();
</script>
<!--End of Tawk.to Script-->
    
</body>
</html>
    <p>© 2025 Crypto Mining ⛏️ & Digibit        🔥| Contact: support@crypto.com</p>
 </p>
  </div>

  <script>
    window.addEventListener("load", function () {
      setTimeout(() => {
        document.getElementById("loader").style.display = "none";
        document.getElementById("main-content").style.display = "block";
      }, 2500); // 2.5 seconds
    });
  </script>
</body>


<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Social Proof Viral</title>
  <style>
    body {
      font-family: Arial, sans-serif;
    }

    /* Popup Style */
    .social-proof {
      position: fixed;
      bottom: 90px;
      left: 20px;
      padding: 8px 14px;
      border-radius: 10px;
      font-size: 12px;   /* small */
      font-weight: bold; /* bold */
      color: #111;
      display: flex;
      align-items: center;
      gap: 8px;
      z-index: 1000;
      background: transparent;
      box-shadow: none;
      opacity: 0;
      transform: translateX(-120%);
      transition: all 0.6s ease;
    }

    /* Slide in */
    .social-proof.show {
      opacity: 1;
      transform: translateX(0);
    }

    /* Slide out */
    .social-proof.hide {
      opacity: 0;
      transform: translateX(120%);
    }

    .social-proof img {
      width: 22px;
      height: 22px;
      border-radius: 50%;
    }

    /* Counter Style */
    .counter-box {
      position: fixed;
      bottom: 20px;
      left: 20px;
      font-size: 11px;   /* smaller */
      font-weight: bold;
      color: #111;
      z-index: 999;
    }

    /* Blue Badge Style (modern rounded rectangle) */
    .badge {
      background: #17a2b8;  /* blue info color */
      color: white;
      font-size: 10px;
      font-weight: bold;
      padding: 2px 6px;
      border-radius: 8px; /* rectangle with rounded corners */
      position: relative;
      top: -6px;
      left: 4px;
      display: none;
      animation: pulse 1s infinite;
    }

    @keyframes pulse {
      0% { transform: scale(1); opacity: 1; }
      50% { transform: scale(1.15); opacity: 0.7; }
      100% { transform: scale(1); opacity: 1; }
    }
  </style>
</head>
<body>

  <!-- Popup -->
  <div id="proofBox" class="social-proof">
    <img src="https://randomuser.me/api/portraits/men/32.jpg" id="userImg" alt="user">
    <span id="proofMessage"></span>
  </div>

  <!-- Counter -->
  <div class="counter-box">
    <span id="counter">3.014.538</span> users joined today 🚀
    <span id="badge" class="badge">1</span>
  </div>

  <script>
    // Fake names + US States + Phones
    const names = ["Michael", "Sarah", "David", "Emily", "John", "Jessica", "Daniel", "Ashley", "Chris", "Amanda"];
    const states = ["California", "Texas", "Florida", "New York", "Ohio", "Nevada", "Georgia", "Illinois", "Arizona", "Michigan"];
    const phones = ["iPhone 15 Pro", "iPhone 14", "Samsung Galaxy S23", "Google Pixel 8", "iPhone 13", "Samsung Galaxy Z Flip", "OnePlus 11"];
    
    // Random user images
    function getRandomUserImg() {
      const gender = Math.random() > 0.5 ? "men" : "women";
      const num = Math.floor(Math.random() * 90);
      return `https://randomuser.me/api/portraits/${gender}/${num}.jpg`;
    }

    // Function to show popup
    function showProof() {
      const name = names[Math.floor(Math.random() * names.length)];
      const state = states[Math.floor(Math.random() * states.length)];
      const phone = phones[Math.floor(Math.random() * phones.length)];
      const minutesAgo = Math.floor(Math.random() * 10) + 1;

      const message = `${name} from ${state} just joined using ${phone} · ${minutesAgo} min ago`;

      document.getElementById("proofMessage").innerText = message;
      document.getElementById("userImg").src = getRandomUserImg();

      const box = document.getElementById("proofBox");
      box.classList.remove("hide");
      box.classList.add("show");

      // After 6s → slide out
      setTimeout(() => { 
        box.classList.remove("show");
        box.classList.add("hide");
      }, 6000);

      // Show blue badge with pulse
      let badge = document.getElementById("badge");
      badge.style.display = "inline-block";
      badge.innerText = parseInt(badge.innerText) + 1;

      // Hide badge after 5s
      setTimeout(() => {
        badge.style.display = "none";
        badge.innerText = "0"; // reset
      }, 5000);
    }

    // Show popup every 27s
    setInterval(showProof, 27000);

    // Counter logic (millions, big up & down movement, reset daily)
    let counter = Math.floor(Math.random() * 2000000) + 1000000; // start 1M–3M
    let today = new Date().toDateString();

    function updateCounter() {
      let now = new Date().toDateString();
      if (now !== today) {
        today = now;
        counter = Math.floor(Math.random() * 2000000) + 1000000; // reset daily
      }
      
      // Random up or down
      let change = Math.floor(Math.random() * 1000) * (Math.random() > 0.5 ? 1 : -1);
      counter += change;
      if (counter < 1000000) counter = 1000000;
      
      document.getElementById("counter").innerText = counter.toLocaleString();
    }

    // Update counter every 3s
    setInterval(updateCounter, 3000);

    // Run once on load
    updateCounter();
    showProof();
  </script>

</body>

</html>

</html>
