<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>رنا ❤️</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Amiri:ital,wght@0,400;0,700;1,400&family=Cairo:wght@400;600;700;800&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-1: #1a0610;
      --bg-2: #3b0d24;
      --bg-3: #69143c;
      --rose: #ff4d8d;
      --rose-soft: #ff9ebb;
      --gold: #ffd180;
      --glass: rgba(255, 255, 255, 0.08);
      --glass-border: rgba(255, 255, 255, 0.18);
      --text: #fff7fa;
      --muted: #f5c6d6;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      min-height: 100vh;
      font-family: 'Cairo', sans-serif;
      color: var(--text);
      background: radial-gradient(circle at 20% 20%, var(--bg-3), transparent 55%),
                  radial-gradient(circle at 80% 80%, #520d2e, transparent 60%),
                  linear-gradient(135deg, var(--bg-1), var(--bg-2));
      overflow-x: hidden;
      position: relative;
    }

    /* قلوب متحركة في الخلفية */
    .hearts-bg {
      position: fixed;
      inset: 0;
      pointer-events: none;
      overflow: hidden;
      z-index: 0;
    }

    .floating-heart {
      position: absolute;
      bottom: -40px;
      color: rgba(255, 110, 160, 0.28);
      animation: floatUp linear infinite;
      user-select: none;
    }

    @keyframes floatUp {
      0% {
        transform: translateY(0) scale(0.8) rotate(0deg);
        opacity: 0;
      }
      15% {
        opacity: 0.7;
      }
      85% {
        opacity: 0.5;
      }
      100% {
        transform: translateY(-110vh) scale(1.25) rotate(25deg);
        opacity: 0;
      }
    }

    /* شاشة الباسورد */
    #lock-screen {
      position: relative;
      z-index: 2;
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 20px;
    }

    .lock-card {
      width: 100%;
      max-width: 410px;
      background: var(--glass);
      backdrop-filter: blur(18px);
      -webkit-backdrop-filter: blur(18px);
      border: 1px solid var(--glass-border);
      border-radius: 28px;
      padding: 36px 28px;
      text-align: center;
      box-shadow: 0 25px 60px rgba(0, 0, 0, 0.45);
      animation: popIn 0.6s ease;
    }

    @keyframes popIn {
      from {
        opacity: 0;
        transform: translateY(18px) scale(0.96);
      }
      to {
        opacity: 1;
        transform: translateY(0) scale(1);
      }
    }

    .lock-badge {
      width: 68px;
      height: 68px;
      margin: 0 auto 16px;
      border-radius: 50%;
      background: linear-gradient(135deg, rgba(255, 77, 141, 0.28), rgba(255, 209, 128, 0.2));
      border: 1px solid rgba(255, 158, 187, 0.45);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 30px;
      box-shadow: 0 0 25px rgba(255, 77, 141, 0.3);
    }

    .lock-card h1 {
      font-size: 1.55rem;
      font-weight: 800;
      margin-bottom: 8px;
      color: #fff;
    }

    .lock-card p {
      font-size: 0.92rem;
      color: var(--muted);
      margin-bottom: 22px;
      line-height: 1.6;
    }

    .pass-input {
      width: 100%;
      padding: 14px 18px;
      border-radius: 16px;
      border: 1px solid rgba(255, 255, 255, 0.2);
      background: rgba(15, 3, 9, 0.45);
      color: #fff;
      font-family: 'Cairo', sans-serif;
      font-size: 1.15rem;
      text-align: center;
      letter-spacing: 4px;
      outline: none;
      transition: 0.25s ease;
      margin-bottom: 14px;
    }

    .pass-input:focus {
      border-color: var(--rose);
      box-shadow: 0 0 0 3px rgba(255, 77, 141, 0.22);
    }

    .btn-primary {
      width: 100%;
      padding: 14px 20px;
      border: none;
      border-radius: 16px;
      background: linear-gradient(135deg, #ff3b82, #ff7aa8);
      color: #fff;
      font-family: 'Cairo', sans-serif;
      font-size: 1.05rem;
      font-weight: 700;
      cursor: pointer;
      transition: transform 0.2s ease, box-shadow 0.2s ease;
      box-shadow: 0 12px 25px rgba(255, 59, 130, 0.35);
    }

    .btn-primary:hover {
      transform: translateY(-2px);
      box-shadow: 0 16px 30px rgba(255, 59, 130, 0.48);
    }

    .btn-primary:active {
      transform: translateY(0);
    }

    .error-msg {
      min-height: 22px;
      margin-top: 10px;
      font-size: 0.88rem;
      color: #ff99b6;
      font-weight: 600;
    }

    .shake {
      animation: shakeAnim 0.35s ease;
    }

    @keyframes shakeAnim {
      0%, 100% { transform: translateX(0); }
      25% { transform: translateX(-8px); }
      75% { transform: translateX(8px); }
    }

    /* المحتوى الرئيسي بعد فتح القفل */
    #main-content {
      display: none;
      position: relative;
      z-index: 2;
      max-width: 780px;
      margin: 0 auto;
      padding: 42px 20px 70px;
    }

    .hero {
      text-align: center;
      margin-bottom: 28px;
      animation: popIn 0.7s ease;
    }

    .tag {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 7px 16px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.09);
      border: 1px solid rgba(255, 255, 255, 0.16);
      color: var(--gold);
      font-size: 0.88rem;
      font-weight: 700;
      margin-bottom: 16px;
    }

    .hero-name {
      font-size: clamp(2.6rem, 8vw, 4.4rem);
      font-weight: 800;
      line-height: 1.15;
      background: linear-gradient(135deg, #ffffff 10%, #ff9ec0 55%, #ffd180 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      margin-bottom: 10px;
    }

    .hero-sub {
      color: var(--muted);
      font-size: 1.05rem;
    }

    /* عداد الوقت من 21/4/2009 */
    .counter-box {
      background: var(--glass);
      backdrop-filter: blur(16px);
      border: 1px solid var(--glass-border);
      border-radius: 24px;
      padding: 22px 18px;
      margin-bottom: 26px;
      text-align: center;
      box-shadow: 0 20px 45px rgba(0, 0, 0, 0.3);
    }

    .counter-title {
      font-size: 0.95rem;
      color: var(--rose-soft);
      margin-bottom: 16px;
      font-weight: 700;
    }

    .counter-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 12px;
    }

    .time-unit {
      background: rgba(20, 4, 12, 0.35);
      border: 1px solid rgba(255, 255, 255, 0.1);
      border-radius: 18px;
      padding: 14px 8px;
    }

    .time-num {
      font-size: clamp(1.4rem, 4vw, 2.1rem);
      font-weight: 800;
      color: #fff;
      display: block;
    }

    .time-label {
      font-size: 0.82rem;
      color: var(--muted);
    }

    /* كارت الرسالة */
    .letter-card {
      background: linear-gradient(160deg, rgba(255, 255, 255, 0.11), rgba(255, 255, 255, 0.05));
      backdrop-filter: blur(18px);
      border: 1px solid rgba(255, 174, 203, 0.26);
      border-radius: 28px;
      padding: 32px 26px;
      margin-bottom: 26px;
      box-shadow: 0 24px 55px rgba(0, 0, 0, 0.35);
    }

    .letter-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 18px;
      padding-bottom: 12px;
      border-bottom: 1px solid rgba(255, 255, 255, 0.12);
    }

    .letter-header span {
      font-weight: 700;
      color: var(--gold);
      font-size: 0.98rem;
    }

    .letter-body {
      font-family: 'Amiri', serif;
      font-size: clamp(1.32rem, 3.3vw, 1.65rem);
      line-height: 2.05;
      color: #fff9fb;
      white-space: pre-line;
      text-align: right;
    }

    /* شارات الألقاب */
    .titles-wrap {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      justify-content: center;
      margin-bottom: 28px;
    }

    .title-pill {
      padding: 9px 16px;
      border-radius: 999px;
      background: rgba(255, 77, 141, 0.16);
      border: 1px solid rgba(255, 158, 187, 0.35);
      color: #ffe4ee;
      font-size: 0.92rem;
      font-weight: 700;
    }

    .actions {
      text-align: center;
    }

    .love-burst-btn {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      padding: 14px 28px;
      border: none;
      border-radius: 999px;
      background: linear-gradient(135deg, #ff3b82, #ff96b8);
      color: #fff;
      font-family: 'Cairo', sans-serif;
      font-size: 1rem;
      font-weight: 700;
      cursor: pointer;
      box-shadow: 0 12px 28px rgba(255, 59, 130, 0.4);
      transition: transform 0.2s ease;
    }

    .love-burst-btn:hover {
      transform: scale(1.04);
    }

    .burst-counter {
      margin-top: 12px;
      font-size: 0.9rem;
      color: var(--rose-soft);
    }

    @media (max-width: 520px) {
      .counter-grid {
        grid-template-columns: repeat(2, 1fr);
      }
      .letter-card {
        padding: 24px 18px;
      }
    }
  </style>
</head>
<body>
  <div class="hearts-bg" id="heartsBg"></div>

  <!-- شاشة الباسورد -->
  <section id="lock-screen">
    <div class="lock-card" id="lockCard">
      <div class="lock-badge">🔐</div>
      <h1>عالم رنا الخاص</h1>
      <p>اكتب الباسورد عشان تفتح الصفحة اللي معمولة مخصوص لـ <strong>رنا</strong></p>
      <input
        type="password"
        id="passInput"
        class="pass-input"
        placeholder="••••••••"
        autocomplete="off"
      />
      <button class="btn-primary" id="unlockBtn">افتح القلب ❤️</button>
      <div class="error-msg" id="errorMsg"></div>
    </div>
  </section>

  <!-- الصفحة الرئيسية -->
  <main id="main-content">
    <header class="hero">
      <div class="tag">✨ من 21 / 4 / 2009 ✨</div>
      <h1 class="hero-name">رنا ❤️</h1>
      <p class="hero-sub">توأم روحي وكل حاجة حلوة في حياتي</p>
    </header>

    <section class="counter-box">
      <div class="counter-title">من يوم 21 / 4 / 2009 لحد النهاردة</div>
      <div class="counter-grid">
        <div class="time-unit">
          <span class="time-num" id="years">0</span>
          <span class="time-label">سنة</span>
        </div>
        <div class="time-unit">
          <span class="time-num" id="days">0</span>
          <span class="time-label">يوم</span>
        </div>
        <div class="time-unit">
          <span class="time-num" id="hours">0</span>
          <span class="time-label">ساعة</span>
        </div>
        <div class="time-unit">
          <span class="time-num" id="minutes">0</span>
          <span class="time-label">دقيقة</span>
        </div>
      </div>
    </section>

    <div class="titles-wrap">
      <span class="title-pill">توأم روحي</span>
      <span class="title-pill">حبيبتي</span>
      <span class="title-pill">أختي</span>
      <span class="title-pill">صاحبتي</span>
      <span class="title-pill">نور عيني</span>
      <span class="title-pill">كل حاجة حلوة في حياتي</span>
    </div>

    <article class="letter-card">
      <div class="letter-header">
        <span>💌 رسالة لـ رنا</span>
        <span>21/4/2009</span>
      </div>
      <div class="letter-body">دي توام روحي و حبيبتي و اختي و صاحبتي و نور عيني و كل حاجه حلوه في حياااتي احب اقولك اني بحبك و اوي كمان و حقيقي حقيقي وجودكك فارق معايا اوي اوي اويي و ربنا يخليكي ليااا ي نور عيني و ميحرمنيش منك ابدااا ي مزتيي 
بعشقك يبت</div>
    </article>

    <div class="actions">
      <button class="love-burst-btn" id="burstBtn">ابعتلها قلب 💖</button>
      <div class="burst-counter" id="burstText">عدد القلوب اللي اتبعتت لـ رنا: 0</div>
    </div>
  </main>

  <script>
    // الباسورد المطلوب للدخول (غيره براحتك)
    const PASSCODE = "2142009";

    const lockScreen = document.getElementById("lock-screen");
    const lockCard = document.getElementById("lockCard");
    const passInput = document.getElementById("passInput");
    const unlockBtn = document.getElementById("unlockBtn");
    const errorMsg = document.getElementById("errorMsg");
    const mainContent = document.getElementById("main-content");

    function checkPass() {
      const val = passInput.value.trim();
      if (val === PASSCODE) {
        errorMsg.textContent = "";
        lockScreen.style.display = "none";
        mainContent.style.display = "block";
        updateCounter();
        spawnHearts(18);
      } else {
        errorMsg.textContent = "الباسورد غلط يا صاحبي، جرب تاني";
        lockCard.classList.remove("shake");
        void lockCard.offsetWidth;
        lockCard.classList.add("shake");
      }
    }

    unlockBtn.addEventListener("click", checkPass);
    passInput.addEventListener("keydown", (e) => {
      if (e.key === "Enter") checkPass();
    });

    // حساب المدة من 21/4/2009
    function updateCounter() {
      const start = new Date(2009, 3, 21, 0, 0, 0); // الشهر 3 = أبريل
      const now = new Date();
      const diffMs = Math.max(0, now - start);

      const totalMinutes = Math.floor(diffMs / (1000 * 60));
      const totalHours = Math.floor(totalMinutes / 60);
      const totalDays = Math.floor(totalHours / 24);
      const years = Math.floor(totalDays / 365.2425);
      const remDays = Math.floor(totalDays - years * 365.2425);
      const remHours = totalHours % 24;
      const remMinutes = totalMinutes % 60;

      document.getElementById("years").textContent = years;
      document.getElementById("days").textContent = remDays;
      document.getElementById("hours").textContent = remHours;
      document.getElementById("minutes").textContent = remMinutes;
    }

    setInterval(updateCounter, 30000);

    // قلوب طايرة
    const heartsBg = document.getElementById("heartsBg");
    const heartSymbols = ["❤️", "💖", "💕", "💗", "✨"];

    function spawnHearts(count = 1) {
      for (let i = 0; i < count; i++) {
        const el = document.createElement("div");
        el.className = "floating-heart";
        el.textContent = heartSymbols[Math.floor(Math.random() * heartSymbols.length)];
        el.style.left = Math.random() * 100 + "vw";
        el.style.fontSize = (16 + Math.random() * 20) + "px";
        const duration = 6 + Math.random() * 6;
        el.style.animationDuration = duration + "s";
        el.style.animationDelay = (Math.random() * 1.5) + "s";
        heartsBg.appendChild(el);

        setTimeout(() => el.remove(), (duration + 2) * 1000);
      }
    }

    setInterval(() => spawnHearts(1), 1100);
    spawnHearts(10);

    // زر إرسال القلوب
    let heartsSent = 0;
    const burstBtn = document.getElementById("burstBtn");
    const burstText = document.getElementById("burstText");

    burstBtn.addEventListener("click", () => {
      heartsSent++;
      burstText.textContent = `عدد القلوب اللي اتبعتت لـ رنا: ${heartsSent}`;
      spawnHearts(8);
    });
  </script>
</body>
</html>
