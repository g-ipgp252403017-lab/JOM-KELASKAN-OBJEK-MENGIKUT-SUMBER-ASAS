# JOM-KELASKAN-OBJEK-MENGIKUT-SUMBER-ASAS
Mainan ini dibina untuk membantu murid memahami topik Bahan dalam subjek Sains sekolah rendah secara lebih mudah, menyeronokkan dan bermakna. 
```html
<!DOCTYPE html>
<html lang="ms">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Jom Kelas Objek Mengikut Sumber Asas!</title>
  <style>
    :root{
      --bg1:#f7fbff;
      --bg2:#eefaf3;
      --text:#234;
      --card:#ffffff;
      --shadow:0 10px 24px rgba(25,55,90,.12);
      --green:#8fd694;
      --green-deep:#3d8b46;
      --animal:#ffd58f;
      --animal-deep:#b86b00;
      --petro:#8fd3ff;
      --petro-deep:#1769aa;
      --rock:#d8c8b8;
      --rock-deep:#7a5a42;
      --danger:#ff6b6b;
      --danger-bg:#ffe5e5;
      --ok:#35b56a;
      --ok-bg:#e8fff1;
      --muted:#6b7a90;
      --basket:#fffaf0;
      --border:#d9e6f2;
    }

    *{box-sizing:border-box}
    body{
      margin:0;
      font-family: "Trebuchet MS", "Segoe UI", Arial, sans-serif;
      color:var(--text);
      background:
        radial-gradient(circle at top left, #ffffff 0%, transparent 30%),
        radial-gradient(circle at top right, #fff9e6 0%, transparent 25%),
        linear-gradient(180deg, var(--bg1), var(--bg2));
      min-height:100vh;
      overflow-x:hidden;
    }

    .page{
      max-width: 1320px;
      margin: 0 auto;
      padding: 20px 18px 40px;
      position:relative;
    }

    /* playful floating shapes */
    .blob{
      position:absolute;
      z-index:0;
      opacity:.22;
      pointer-events:none;
      filter: blur(1px);
      animation: floaty 8s ease-in-out infinite;
    }
    .blob.one{top:20px; left:20px; font-size:34px;}
    .blob.two{top:40px; right:40px; font-size:30px; animation-delay:1.5s;}
    .blob.three{bottom:120px; left:30px; font-size:28px; animation-delay:2.5s;}
    .blob.four{bottom:70px; right:20px; font-size:36px; animation-delay:1s;}
    @keyframes floaty{
      0%,100%{transform:translateY(0)}
      50%{transform:translateY(-10px)}
    }

    .header{
      position:relative;
      z-index:1;
      background: rgba(255,255,255,.8);
      backdrop-filter: blur(6px);
      border:1px solid rgba(255,255,255,.7);
      box-shadow: var(--shadow);
      border-radius: 24px;
      padding: 22px 24px;
      margin-bottom: 18px;
    }

    .topbar{
      display:flex;
      gap:14px;
      align-items:center;
      justify-content:space-between;
      flex-wrap:wrap;
    }

    .title-wrap h1{
      margin:0;
      font-size: clamp(1.6rem, 2vw + 1rem, 2.6rem);
      line-height:1.15;
      color:#18415e;
    }

    .title-wrap p{
      margin:8px 0 0;
      color:var(--muted);
      font-size:1rem;
    }

    .hud{
      display:flex;
      gap:12px;
      align-items:center;
      flex-wrap:wrap;
    }

    .score-box, .btn{
      background: var(--card);
      border: 2px solid var(--border);
      border-radius: 16px;
      box-shadow: var(--shadow);
    }

    .score-box{
      padding: 12px 16px;
      min-width: 160px;
      text-align:center;
    }

    .score-label{
      font-size:.95rem;
      color:var(--muted);
      margin-bottom:4px;
    }

    .score-value{
      font-size:1.35rem;
      font-weight:800;
      color:#0e6d5a;
    }

    .btn{
      cursor:pointer;
      padding: 12px 16px;
      font-weight:700;
      color:#18415e;
      transition: transform .15s ease, box-shadow .15s ease, background .2s ease;
      user-select:none;
    }
    .btn:hover{
      transform: translateY(-2px);
      background:#f7fbff;
    }
    .btn:active{
      transform: translateY(0);
    }

    .feedback{
      margin-top: 14px;
      min-height: 54px;
      display:flex;
      align-items:center;
      justify-content:center;
      text-align:center;
      border-radius: 18px;
      padding: 10px 14px;
      font-weight:700;
      transition: all .25s ease;
      opacity:0;
      transform: translateY(6px);
      border:2px dashed transparent;
    }
    .feedback.show{
      opacity:1;
      transform: translateY(0);
    }
    .feedback.ok{
      background: var(--ok-bg);
      color: var(--ok);
      border-color:#b9f1cb;
    }
    .feedback.err{
      background: var(--danger-bg);
      color: #d44848;
      border-color:#ffc2c2;
    }

    .game-area{
      position:relative;
      z-index:1;
      display:grid;
      grid-template-columns: 1fr;
      gap:18px;
    }

    .categories{
      display:grid;
      grid-template-columns: repeat(4, minmax(0,1fr));
      gap:16px;
    }

    .dropzone{
      min-height: 250px;
      background: rgba(255,255,255,.88);
      border-radius: 22px;
      border: 3px dashed #d8e5ef;
      box-shadow: var(--shadow);
      padding: 14px;
      display:flex;
      flex-direction:column;
      transition: transform .18s ease, border-color .18s ease, background .18s ease;
      position:relative;
      overflow:hidden;
    }

    .dropzone::after{
      content:"";
      position:absolute;
      inset:0;
      background: linear-gradient(180deg, rgba(255,255,255,.12), rgba(255,255,255,0));
      pointer-events:none;
    }

    .dropzone.drag-over{
      transform: translateY(-3px) scale(1.01);
      border-color:#5ea8ff;
      background:#f7fcff;
    }

    .zone-head{
      display:flex;
      align-items:center;
      gap:10px;
      margin-bottom:10px;
      padding: 10px 12px;
      border-radius: 16px;
      color:#123;
      font-weight:800;
      position:relative;
      z-index:1;
    }

    .zone-icon{
      font-size:1.45rem;
    }

    .zone-sub{
      font-size:.88rem;
      font-weight:700;
      color:#345;
      opacity:.8;
      margin-top:2px;
    }

    .zone-count{
      margin-left:auto;
      background: rgba(255,255,255,.7);
      border:1px solid rgba(255,255,255,.8);
      padding: 6px 10px;
      border-radius:999px;
      font-size:.9rem;
      font-weight:800;
      box-shadow: inset 0 1px 0 rgba(255,255,255,.7);
    }

    .zone-body{
      display:flex;
      flex-wrap:wrap;
      gap:10px;
      align-content:flex-start;
      min-height: 150px;
      position:relative;
      z-index:1;
    }

    .zone-plant .zone-head{background: #e8f8ea;}
    .zone-animal .zone-head{background: #fff2d8;}
    .zone-petro .zone-head{background: #e7f6ff;}
    .zone-rock .zone-head{background: #f3ece6;}

    .zone-plant{border-color:#bfe8c5;}
    .zone-animal{border-color:#ffe1a7;}
    .zone-petro{border-color:#b9e5ff;}
    .zone-rock{border-color:#dbcbbb;}

    .basket{
      background: rgba(255,255,255,.88);
      border-radius: 24px;
      box-shadow: var(--shadow);
      border: 2px solid #f3ead2;
      overflow:hidden;
    }

    .basket-head{
      background: linear-gradient(90deg, #fff4d8, #fff9eb);
      padding: 14px 18px;
      display:flex;
      align-items:center;
      justify-content:space-between;
      gap:12px;
      flex-wrap:wrap;
      border-bottom:1px solid #f3ead2;
    }

    .basket-title{
      font-weight:800;
      font-size:1.15rem;
      color:#7b5a2d;
    }

    .basket-sub{
      color:#8b7a5f;
      font-size:.95rem;
    }

    .basket-body{
      padding: 16px;
      min-height: 220px;
      display:flex;
      flex-wrap:wrap;
      gap:12px;
      align-content:flex-start;
      background:
        linear-gradient(180deg, rgba(255,255,255,.5), rgba(255,255,255,0)),
        var(--basket);
    }

    .item{
      width: 150px;
      min-height: 88px;
      background: var(--card);
      border:2px solid #dfeaf3;
      border-radius: 18px;
      box-shadow: 0 8px 18px rgba(33, 60, 96, .10);
      padding: 10px 10px 12px;
      display:flex;
      flex-direction:column;
      align-items:center;
      justify-content:center;
      text-align:center;
      gap:6px;
      cursor: grab;
      user-select:none;
      transition: transform .15s ease, box-shadow .15s ease, opacity .15s ease;
      position:relative;
    }

    .item:hover{
      transform: translateY(-2px);
      box-shadow: 0 12px 24px rgba(33, 60, 96, .14);
    }

    .item.dragging{
      opacity:.82;
      transform: scale(1.06) rotate(-1deg);
      box-shadow: 0 16px 28px rgba(33,60,96,.18);
      cursor:grabbing;
    }

    .item.locked{
      cursor:default;
      opacity:1;
      animation: popIn .25s ease;
    }

    .item.shake{
      animation: shake .35s ease;
    }

    .item-emoji{
      font-size: 1.8rem;
      line-height:1;
    }

    .item-name{
      font-size: .96rem;
      font-weight: 800;
      color:#234;
      line-height:1.2;
    }

    .item-hint{
      font-size: .72rem;
      color: var(--muted);
      font-weight:700;
    }

    @keyframes shake{
      0%,100%{transform:translateX(0)}
      20%{transform:translateX(-6px)}
      40%{transform:translateX(6px)}
      60%{transform:translateX(-5px)}
      80%{transform:translateX(5px)}
    }

    @keyframes popIn{
      0%{transform:scale(.85); opacity:.5}
      100%{transform:scale(1); opacity:1}
    }

    .footer-note{
      margin-top: 10px;
      text-align:center;
      color:#607086;
      font-size:.95rem;
      font-weight:700;
    }

    /* modal */
    .modal-backdrop{
      position:fixed;
      inset:0;
      background: rgba(20,35,50,.45);
      display:none;
      align-items:center;
      justify-content:center;
      z-index:50;
      padding:18px;
    }
    .modal-backdrop.show{display:flex}

    .modal{
      width:min(520px, 100%);
      background:#fff;
      border-radius:26px;
      box-shadow: 0 24px 50px rgba(0,0,0,.2);
      padding: 26px 22px;
      text-align:center;
      position:relative;
      overflow:hidden;
    }

    .modal h2{
      margin: 6px 0 10px;
      font-size:2rem;
      color:#18415e;
    }

    .modal p{
      margin:8px 0;
      color:#55667a;
      font-size:1rem;
      line-height:1.5;
    }

    .big-score{
      margin: 14px auto 18px;
      display:inline-block;
      background:#f2fbf6;
      color:#188b59;
      border:2px solid #ccefd9;
      padding: 12px 18px;
      border-radius:999px;
      font-weight:900;
      font-size:1.35rem;
    }

    .stars{
      font-size:1.8rem;
      letter-spacing: 6px;
      margin-top:4px;
      animation: twinkle 1.2s ease-in-out infinite alternate;
    }
    @keyframes twinkle{
      from{transform:scale(1)}
      to{transform:scale(1.08)}
    }

    /* confetti */
    .confetti{
      position:fixed;
      width:10px;
      height:16px;
      top:-20px;
      border-radius:4px;
      opacity:.9;
      z-index:60;
      animation: fall linear forwards;
    }
    @keyframes fall{
      to{
        transform: translateY(110vh) rotate(720deg);
        opacity:1;
      }
    }

    @media (max-width: 1100px){
      .categories{
        grid-template-columns: repeat(2, minmax(0,1fr));
      }
    }

    @media (max-width: 720px){
      .page{padding:14px 12px 30px}
      .categories{
        grid-template-columns: 1fr;
      }
      .item{
        width: calc(50% - 6px);
        min-width: 140px;
      }
      .score-box{
        min-width: 130px;
      }
    }

    @media (max-width: 460px){
      .item{
        width:100%;
      }
    }
  </style>
</head>
<body>
  <div class="page">
    <div class="blob one">🌿</div>
    <div class="blob two">🔬</div>
    <div class="blob three">⭐</div>
    <div class="blob four">🧪</div>

    <section class="header">
      <div class="topbar">
        <div class="title-wrap">
          <h1>Jom Kelas Objek Mengikut Sumber Asas! 🎒✨</h1>
          <p>Seret setiap objek ke dalam kumpulan yang betul: <strong>tumbuh-tumbuhan</strong>, <strong>haiwan</strong>, <strong>petroleum</strong> atau <strong>batuan</strong>.</p>
        </div>

        <div class="hud">
          <div class="score-box">
            <div class="score-label">Skor</div>
            <div class="score-value"><span id="score">0</span> / <span id="total">0</span></div>
          </div>
          <button class="btn" id="resetBtn">🔄 Main Semula</button>
        </div>
      </div>

      <div id="feedback" class="feedback" aria-live="polite"></div>
    </section>

    <main class="game-area">
      <section class="categories">
        <div class="dropzone zone-plant" data-category="tumbuh-tumbuhan">
          <div class="zone-head">
            <div class="zone-icon">🌿</div>
            <div>
              <div>Tumbuh-tumbuhan</div>
              <div class="zone-sub">Berasal daripada tumbuhan</div>
            </div>
            <div class="zone-count"><span id="count-tumbuh-tumbuhan">0</span></div>
          </div>
          <div class="zone-body" id="zone-tumbuh-tumbuhan"></div>
        </div>

        <div class="dropzone zone-animal" data-category="haiwan">
          <div class="zone-head">
            <div class="zone-icon">🐄</div>
            <div>
              <div>Haiwan</div>
              <div class="zone-sub">Berasal daripada haiwan</div>
            </div>
            <div class="zone-count"><span id="count-haiwan">0</span></div>
          </div>
          <div class="zone-body" id="zone-haiwan"></div>
        </div>

        <div class="dropzone zone-petro" data-category="petroleum">
          <div class="zone-head">
            <div class="zone-icon">⛽</div>
            <div>
              <div>Petroleum</div>
              <div class="zone-sub">Berasal daripada petroleum</div>
            </div>
            <div class="zone-count"><span id="count-petroleum">0</span></div>
          </div>
          <div class="zone-body" id="zone-petroleum"></div>
        </div>

        <div class="dropzone zone-rock" data-category="batuan">
          <div class="zone-head">
            <div class="zone-icon">🪨</div>
            <div>
              <div>Batuan</div>
              <div class="zone-sub">Berasal daripada batuan</div>
            </div>
            <div class="zone-count"><span id="count-batuan">0</span></div>
          </div>
          <div class="zone-body" id="zone-batuan"></div>
        </div>
      </section>

      <section class="basket">
        <div class="basket-head">
          <div>
            <div class="basket-title">🧺 Bakul Objek</div>
            <div class="basket-sub">Seret objek dari sini ke dalam kumpulan yang betul.</div>
          </div>
        </div>
        <div class="basket-body" id="basket"></div>
      </section>

      <div class="footer-note">
        Tip kecil: fikirkan objek itu dibuat daripada bahan asas apa 🌈
      </div>
    </main>
  </div>

  <!-- completion modal -->
  <div class="modal-backdrop" id="modalBackdrop">
    <div class="modal">
      <div class="stars">🌟 🌟 🌟</div>
      <h2>Tahniah! 🎉</h2>
      <p>Anda telah berjaya mengelaskan semua objek mengikut sumber asas.</p>
      <div class="big-score">Skor akhir: <span id="finalScore">0</span></div>
      <p>Hebat! Anda sudah menjadi <strong>Detektif Bahan Cilik</strong> 🕵️‍♀️🧪</p>
      <button class="btn" id="playAgainBtn">Main Semula</button>
    </div>
  </div>

  <script>
    /****************************************************
     * DATA GAME
     * Ubah senarai item di sini jika mahu tambah / tukar
     ****************************************************/
    const ITEMS = [
      // Tumbuh-tumbuhan
      { id: 1,  name: "Meja kayu", emoji: "🪵", category: "tumbuh-tumbuhan" },
      { id: 2,  name: "Kertas", emoji: "📄", category: "tumbuh-tumbuhan" },
      { id: 3,  name: "Bakul rotan", emoji: "🧺", category: "tumbuh-tumbuhan" },
      { id: 4,  name: "Baju kapas", emoji: "👕", category: "tumbuh-tumbuhan" },

      // Haiwan
      { id: 5,  name: "Kasut kulit", emoji: "👞", category: "haiwan" },
      { id: 6,  name: "Beg kulit", emoji: "👜", category: "haiwan" },
      { id: 7,  name: "Tali pinggang kulit", emoji: "🪢", category: "haiwan" },
      { id: 8,  name: "Baju bulu", emoji: "🧣", category: "haiwan" },

      // Petroleum
      { id: 9,  name: "Botol plastik", emoji: "🧴", category: "petroleum" },
      { id: 10, name: "Beg plastik", emoji: "🛍️", category: "petroleum" },
      { id: 11, name: "Tayar", emoji: "🛞", category: "petroleum" },
      { id: 12, name: "Paip PVC", emoji: "🚰", category: "petroleum" },

      // Batuan
      { id: 13, name: "Cawan kaca", emoji: "🥛", category: "batuan" },
      { id: 14, name: "Jubin", emoji: "🧱", category: "batuan" },
      { id: 15, name: "Pasu tanah liat", emoji: "🏺", category: "batuan" },
      { id: 16, name: "Pinggan seramik", emoji: "🍽️", category: "batuan" },
    ];

    const CATEGORY_LABELS = {
      "tumbuh-tumbuhan": "tumbuh-tumbuhan",
      "haiwan": "haiwan",
      "petroleum": "petroleum",
      "batuan": "batuan"
    };

    const basket = document.getElementById("basket");
    const scoreEl = document.getElementById("score");
    const totalEl = document.getElementById("total");
    const feedbackEl = document.getElementById("feedback");
    const resetBtn = document.getElementById("resetBtn");
    const modalBackdrop = document.getElementById("modalBackdrop");
    const finalScoreEl = document.getElementById("finalScore");
    const playAgainBtn = document.getElementById("playAgainBtn");

    const dropzones = [...document.querySelectorAll(".dropzone")];

    let score = 0;
    let solvedCount = 0;
    let currentItems = [];

    totalEl.textContent = ITEMS.length;

    function shuffle(array){
      const arr = [...array];
      for(let i = arr.length - 1; i > 0; i--){
        const j = Math.floor(Math.random() * (i + 1));
        [arr[i], arr[j]] = [arr[j], arr[i]];
      }
      return arr;
    }

    function clearFeedback(){
      feedbackEl.className = "feedback";
      feedbackEl.textContent = "";
    }

    function showFeedback(message, type="ok"){
      feedbackEl.textContent = message;
      feedbackEl.className = `feedback show ${type}`;
      clearTimeout(showFeedback._timer);
      showFeedback._timer = setTimeout(() => {
        clearFeedback();
      }, 1800);
    }

    function createItemCard(item){
      const card = document.createElement("div");
      card.className = "item";
      card.draggable = true;
      card.dataset.id = item.id;
      card.dataset.category = item.category;

      card.innerHTML = `
        <div class="item-emoji">${item.emoji}</div>
        <div class="item-name">${item.name}</div>
        <div class="item-hint">Seret saya 👆</div>
      `;

      card.addEventListener("dragstart", (e) => {
        if(card.classList.contains("locked")){
          e.preventDefault();
          return;
        }
        card.classList.add("dragging");
        e.dataTransfer.setData("text/plain", String(item.id));
        e.dataTransfer.effectAllowed = "move";
      });

      card.addEventListener("dragend", () => {
        card.classList.remove("dragging");
      });

      return card;
    }

    function updateScore(){
      scoreEl.textContent = score;
    }

    function updateZoneCounts(){
      const categories = ["tumbuh-tumbuhan","haiwan","petroleum","batuan"];
      categories.forEach(cat => {
        const zoneBody = document.getElementById(`zone-${cat}`);
        const countEl = document.getElementById(`count-${cat}`);
        countEl.textContent = zoneBody.querySelectorAll(".item.locked").length;
      });
    }

    function lockItemIntoZone(itemEl, zoneBody){
      itemEl.classList.remove("dragging", "shake");
      itemEl.classList.add("locked");
      itemEl.draggable = false;

      const hint = itemEl.querySelector(".item-hint");
      if(hint) hint.textContent = "Selesai ✔";

      zoneBody.appendChild(itemEl);
    }

    function wrongDrop(itemEl){
      itemEl.classList.remove("dragging");
      itemEl.classList.add("shake");
      setTimeout(() => itemEl.classList.remove("shake"), 380);
    }

    function createConfetti(){
      const colors = ["#ff7b7b","#ffd166","#7bdff2","#8fd694","#c3bef0","#ffb4a2"];
      for(let i=0; i<45; i++){
        const piece = document.createElement("div");
        piece.className = "confetti";
        piece.style.left = Math.random() * 100 + "vw";
        piece.style.background = colors[Math.floor(Math.random()*colors.length)];
        piece.style.animationDuration = (2.2 + Math.random()*1.8) + "s";
        piece.style.transform = `rotate(${Math.random()*180}deg)`;
        document.body.appendChild(piece);

        setTimeout(() => piece.remove(), 4200);
      }
    }

    function checkComplete(){
      if(solvedCount === ITEMS.length){
        finalScoreEl.textContent = `${score} / ${ITEMS.length}`;
        modalBackdrop.classList.add("show");
        createConfetti();
      }
    }

    function handleDrop(e, zone){
      e.preventDefault();
      zone.classList.remove("drag-over");

      const itemId = Number(e.dataTransfer.getData("text/plain"));
      if(!itemId) return;

      const itemEl = document.querySelector(`.item[data-id="${itemId}"]`);
      if(!itemEl || itemEl.classList.contains("locked")) return;

      const correctCategory = itemEl.dataset.category;
      const targetCategory = zone.dataset.category;

      if(correctCategory === targetCategory){
        const zoneBody = zone.querySelector(".zone-body");
        lockItemIntoZone(itemEl, zoneBody);
        score += 1;
        solvedCount += 1;
        updateScore();
        updateZoneCounts();

        showFeedback(`Bagus! ${itemEl.querySelector(".item-name").textContent} berasal daripada ${CATEGORY_LABELS[targetCategory]}.`, "ok");
        checkComplete();
      } else {
        wrongDrop(itemEl);
        showFeedback(`Oops! Cuba lagi. ${itemEl.querySelector(".item-name").textContent} bukan daripada ${CATEGORY_LABELS[targetCategory]}.`, "err");
      }
    }

    function setupDropzones(){
      dropzones.forEach(zone => {
        zone.addEventListener("dragover", (e) => {
          e.preventDefault();
          zone.classList.add("drag-over");
        });

        zone.addEventListener("dragleave", () => {
          zone.classList.remove("drag-over");
        });

        zone.addEventListener("drop", (e) => handleDrop(e, zone));
      });
    }

    function resetGame(){
      score = 0;
      solvedCount = 0;
      updateScore();
      clearFeedback();
      modalBackdrop.classList.remove("show");

      // clear zones and basket
      basket.innerHTML = "";
      ["tumbuh-tumbuhan","haiwan","petroleum","batuan"].forEach(cat => {
        document.getElementById(`zone-${cat}`).innerHTML = "";
      });

      currentItems = shuffle(ITEMS);

      currentItems.forEach(item => {
        basket.appendChild(createItemCard(item));
      });

      updateZoneCounts();
    }

    resetBtn.addEventListener("click", resetGame);
    playAgainBtn.addEventListener("click", resetGame);

    setupDropzones();
    resetGame();
  </script>
</body>
</html>
```
