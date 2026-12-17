---
title: 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

---


# 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

:::info
🌐 **作品網站（可直接執行）**：https://s210081-lgtm.github.io/20261217/
📦 **程式碼壓縮檔下載**：https://s210081-lgtm.github.io/20261217/%E7%B9%B3%E4%BA%A4/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217_%E7%A8%8B%E5%BC%8F%E7%A2%BC.zip
💻 **GitHub 原始碼**：https://github.com/s210081-lgtm/20261217
📝 **HackMD 筆記**：https://hackmd.io/@9ds8Z4NvTAubIouhWyfRPw/HyOOGfWbmx
:::

## 詢問AI_1

> 需求卡｜結果：成功｜2026/12/17 15:19:08

:::success
```tex!
可以多幾個可愛的小人在走動，就很類似在街上的感覺，有人在遛貓貓狗狗，有人推著嬰兒車，有人在購賣東西，多幾家商店，例如麵包店，電影院，飲料店，還有學校，也有人騎著腳踏車。街上的商店多一些燈光，不要感覺很陰森，有一些小學生背著書包要去上學，街上跟商店的布置像迎接聖誕節一樣，還有人開著車。進去每個商店都可以有不同的遊戲題目，例如飲料店就是關於飲料的題目，麵包店可能就是麵包定價的加減乘除，靠近商店時有提示如何進去，並且每個商店內的題目背景都不同。每個商店內的題目都不用太難也不能太簡單。書店，電影院，飲料店，書店，麵包店，進去後都要有簡單的題目

【本專案需求書】
1. 用 three.js 做一塊 3D 小鎮街區：有道路、至少 3 棟房子和一些樹，其中一棟是「電玩店」，招牌要看得出是電玩店。
2. 主角可以在小鎮裡走動，走路時手腳會擺動，相機跟在主角後面；主角不能穿過房子，也不能走出小鎮。
3. 主角靠近電玩店門口時，畫面提示可以開門；開門時門要真的轉開，主角再走進去。
4. 進到店裡後，畫面換成 game 資料夾的 p5.js 電動玩具遊戲（角色闖關測驗）。
5. 在遊戲裡答完三位關主的題目、走到遊戲最右邊的「出口」，就回到 three.js 小鎮。
6. 回到小鎮時，主角從電玩店的門跑出來，畫面上顯示闖關完成和得分。
7. 手機上也能玩：要有方向按鈕和開門按鈕。
8. 每段程式都有中文註解，最後放上 GitHub Pages。

【回覆方式】
請提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明你改了什麼。
```
:::

## 詢問後_程式碼_1
::::spoiler 按下顯示_程式碼_1
:::info
**bakery_index (2).html**
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>麵包店簡單定價題</title>
  <style>
    /* 麵包店專屬背景：暖烤奶油與焦糖格子紋理 */
    * { box-sizing: border-box; }
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      font-family: "Microsoft JhengHei", "PingFang TC", sans-serif;
      background-color: #d98a3c;
      background-image:
        repeating-linear-gradient(45deg, rgba(255, 244, 214, 0.25) 0px, rgba(255, 244, 214, 0.25) 18px, transparent 18px, transparent 36px);
      color: #fff;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .card {
      background: #fff9ec;
      color: #4a2810;
      width: 92%;
      max-width: 520px;
      padding: 30px 26px;
      border-radius: 20px;
      box-shadow: 0 14px 40px rgba(60, 25, 0, 0.35);
      text-align: center;
      border: 4px solid #e07a5f;
    }

    h1 { margin: 0 0 8px; color: #7c3f16; font-size: 26px; }
    .progress { color: #8c5832; font-size: 15px; margin-bottom: 16px; }

    .question {
      font-size: 24px;
      font-weight: bold;
      line-height: 1.5;
      color: #3b1e08;
      margin: 14px 0 22px;
      padding: 18px;
      background: #ffefd2;
      border-radius: 14px;
    }

    .options {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
    }

    button {
      padding: 14px;
      font-size: 20px;
      font-weight: bold;
      border: none;
      border-radius: 12px;
      background: #c86428;
      color: #fff;
      cursor: pointer;
      transition: transform 0.1s, background 0.2s;
    }

    button:hover { background: #a8501c; }
    button:active { transform: scale(0.96); }

    .feedback {
      margin-top: 16px;
      font-size: 18px;
      font-weight: bold;
      min-height: 26px;
    }

    .back-btn {
      margin-top: 18px;
      background: #6d597a;
      width: 100%;
      font-size: 17px;
    }
    .back-btn:hover { background: #564561; }
  </style>
</head>
<body>
  <div class="card">
    <h1>BAKERY 麵包店簡單算帳</h1>
    <div class="progress" id="progress">第 1 / 5 題</div>
    <div class="question" id="question">載入中...</div>
    <div class="options" id="options"></div>
    <div class="feedback" id="feedback"></div>
    <button class="back-btn" id="back-btn">提早離開回小鎮</button>
  </div>

  <script>
    // 麵包店題目：簡單麵包定價加減乘除
    const TOTAL = 5;
    let current = 0;
    let score = 0;
    let locked = false;

    const progressEl = document.getElementById('progress');
    const questionEl = document.getElementById('question');
    const optionsEl = document.getElementById('options');
    const feedbackEl = document.getElementById('feedback');

    const questions = [
      {
        text: '可頌一個 30 元，買 3 個一共幾元？',
        answer: 90,
        options: [80, 90, 100, 110]
      },
      {
        text: '菠蘿麵包 25 元加牛奶麵包 20 元，合買共幾元？',
        answer: 45,
        options: [40, 45, 50, 55]
      },
      {
        text: '4 條吐司一共 120 元，平均一條幾元？',
        answer: 30,
        options: [25, 30, 35, 40]
      },
      {
        text: '甜麵包 35 元，拿 50 元買，找回幾元？',
        answer: 15,
        options: [10, 15, 20, 25]
      },
      {
        text: '餐包一包 24 元，買 2 包再減 8 元，付幾元？',
        answer: 40,
        options: [36, 40, 44, 48]
      }
    ].sort(() => Math.random() - 0.5);

    function showQuestion() {
      locked = false;
      feedbackEl.textContent = '';
      if (current >= TOTAL) {
        window.parent.postMessage({ type: 'bakery-cleared', score, total: TOTAL }, '*');
        return;
      }
      const q = questions[current];
      progressEl.textContent = `第 ${current + 1} / ${TOTAL} 題（目前得分：${score}）`;
      questionEl.textContent = q.text;
      optionsEl.innerHTML = '';

      [...q.options].sort(() => Math.random() - 0.5).forEach((opt) => {
        const btn = document.createElement('button');
        btn.textContent = `${opt} 元`;
        btn.onclick = () => {
          if (locked) return;
          locked = true;
          if (opt === q.answer) {
            score++;
            feedbackEl.style.color = '#1b7a3d';
            feedbackEl.textContent = '答對了！';
          } else {
            feedbackEl.style.color = '#c84b31';
            feedbackEl.textContent = `答錯了，正確金額是 ${q.answer} 元`;
          }
          current++;
          setTimeout(showQuestion, 800);
        };
        optionsEl.appendChild(btn);
      });
    }

    document.getElementById('back-btn').addEventListener('click', () => {
      window.parent.postMessage({ type: 'bakery-cleared', score, total: TOTAL }, '*');
    });

    showQuestion();
  </script>
</body>
</html>
```
:::
:::info
**cinema_index (2).html**
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>電影院簡單題目</title>
  <style>
    /* 電影院專屬背景：深紅戲院幕布與金色放映燈光 */
    * { box-sizing: border-box; }
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      font-family: "Microsoft JhengHei", "PingFang TC", sans-serif;
      background: radial-gradient(circle at top, #5c1122 0%, #1d1428 70%);
      color: #fff;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .card {
      background: rgba(34, 26, 48, 0.96);
      color: #fff;
      width: 92%;
      max-width: 520px;
      padding: 30px 26px;
      border-radius: 20px;
      box-shadow: 0 14px 40px rgba(0, 0, 0, 0.55);
      text-align: center;
      border: 4px solid #ffbe0b;
    }

    h1 { margin: 0 0 8px; color: #ffbe0b; font-size: 26px; }
    .progress { color: #d6cde6; font-size: 15px; margin-bottom: 16px; }

    .question {
      font-size: 23px;
      font-weight: bold;
      line-height: 1.5;
      color: #fff;
      margin: 14px 0 22px;
      padding: 18px;
      background: rgba(255, 190, 11, 0.14);
      border: 1px solid rgba(255, 190, 11, 0.4);
      border-radius: 14px;
    }

    .options {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
    }

    button {
      padding: 14px;
      font-size: 18px;
      font-weight: bold;
      border: none;
      border-radius: 12px;
      background: #d90429;
      color: #fff;
      cursor: pointer;
      transition: transform 0.1s, background 0.2s;
    }

    button:hover { background: #b30322; }
    button:active { transform: scale(0.96); }

    .feedback {
      margin-top: 16px;
      font-size: 18px;
      font-weight: bold;
      min-height: 26px;
    }

    .back-btn {
      margin-top: 18px;
      background: #4a4e69;
      width: 100%;
      font-size: 17px;
    }
    .back-btn:hover { background: #36394d; }
  </style>
</head>
<body>
  <div class="card">
    <h1>CINEMA 電影院簡單題目</h1>
    <div class="progress" id="progress">第 1 / 5 題</div>
    <div class="question" id="question">載入中...</div>
    <div class="options" id="options"></div>
    <div class="feedback" id="feedback"></div>
    <button class="back-btn" id="back-btn">提早離開回小鎮</button>
  </div>

  <script>
    // 電影院題目：簡單電影與看片小題目
    const TOTAL = 5;
    let current = 0;
    let score = 0;
    let locked = false;

    const progressEl = document.getElementById('progress');
    const questionEl = document.getElementById('question');
    const optionsEl = document.getElementById('options');
    const feedbackEl = document.getElementById('feedback');

    const questions = [
      {
        text: '電影院裡用來投射影片的大布幕通常叫什麼？',
        answer: '銀幕',
        options: ['黑板', '銀幕', '窗簾', '桌布']
      },
      {
        text: '看電影時最常見的經典小點心是什麼？',
        answer: '爆米花',
        options: ['爆米花', '炒麵', '湯圓', '水餃']
      },
      {
        text: '電影票一張 200 元，買 2 張一共幾元？',
        answer: '400 元',
        options: ['300 元', '400 元', '500 元', '600 元']
      },
      {
        text: '進戲院看電影時，手機應該怎麼做？',
        answer: '調成靜音',
        options: ['調成靜音', '開最大聲', '開手電筒', '一直拍照']
      },
      {
        text: '電影 13:00 開始，放 2 小時，幾點結束？',
        answer: '15:00',
        options: ['14:00', '15:00', '16:00', '17:00']
      }
    ].sort(() => Math.random() - 0.5);

    function showQuestion() {
      locked = false;
      feedbackEl.textContent = '';
      if (current >= TOTAL) {
        window.parent.postMessage({ type: 'cinema-cleared', score, total: TOTAL }, '*');
        return;
      }
      const q = questions[current];
      progressEl.textContent = `第 ${current + 1} / ${TOTAL} 題（目前得分：${score}）`;
      questionEl.textContent = q.text;
      optionsEl.innerHTML = '';

      [...q.options].sort(() => Math.random() - 0.5).forEach((opt) => {
        const btn = document.createElement('button');
        btn.textContent = opt;
        btn.onclick = () => {
          if (locked) return;
          locked = true;
          if (opt === q.answer) {
            score++;
            feedbackEl.style.color = '#72efdd';
            feedbackEl.textContent = '答對了！';
          } else {
            feedbackEl.style.color = '#ff8fab';
            feedbackEl.textContent = `答錯了，答案是：${q.answer}`;
          }
          current++;
          setTimeout(showQuestion, 800);
        };
        optionsEl.appendChild(btn);
      });
    }

    document.getElementById('back-btn').addEventListener('click', () => {
      window.parent.postMessage({ type: 'cinema-cleared', score, total: TOTAL }, '*');
    });

    showQuestion();
  </script>
</body>
</html>
```
:::
:::info
**drink_index (2).html**
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>飲料店簡單題目</title>
  <style>
    /* 飲料店專屬背景：清爽薄荷綠與珍珠氣泡波卡圓點 */
    * { box-sizing: border-box; }
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      font-family: "Microsoft JhengHei", "PingFang TC", sans-serif;
      background-color: #2a9d8f;
      background-image:
        radial-gradient(rgba(255, 255, 255, 0.25) 14%, transparent 15%),
        radial-gradient(rgba(255, 224, 102, 0.22) 14%, transparent 15%);
      background-size: 56px 56px;
      background-position: 0 0, 28px 28px;
      color: #fff;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .card {
      background: #f4fbf9;
      color: #13423c;
      width: 92%;
      max-width: 520px;
      padding: 30px 26px;
      border-radius: 20px;
      box-shadow: 0 14px 40px rgba(10, 45, 40, 0.35);
      text-align: center;
      border: 4px solid #ffe066;
    }

    h1 { margin: 0 0 8px; color: #1b6b61; font-size: 26px; }
    .progress { color: #3b7a72; font-size: 15px; margin-bottom: 16px; }

    .question {
      font-size: 23px;
      font-weight: bold;
      line-height: 1.5;
      color: #0e332e;
      margin: 14px 0 22px;
      padding: 18px;
      background: #dcf2ed;
      border-radius: 14px;
    }

    .options {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
    }

    button {
      padding: 14px;
      font-size: 18px;
      font-weight: bold;
      border: none;
      border-radius: 12px;
      background: #21867a;
      color: #fff;
      cursor: pointer;
      transition: transform 0.1s, background 0.2s;
    }

    button:hover { background: #18665c; }
    button:active { transform: scale(0.96); }

    .feedback {
      margin-top: 16px;
      font-size: 18px;
      font-weight: bold;
      min-height: 26px;
    }

    .back-btn {
      margin-top: 18px;
      background: #f4a261;
      color: #1f2933;
      width: 100%;
      font-size: 17px;
    }
    .back-btn:hover { background: #e08d4b; }
  </style>
</head>
<body>
  <div class="card">
    <h1>TEA 飲料店簡單題目</h1>
    <div class="progress" id="progress">第 1 / 5 題</div>
    <div class="question" id="question">載入中...</div>
    <div class="options" id="options"></div>
    <div class="feedback" id="feedback"></div>
    <button class="back-btn" id="back-btn">提早離開回小鎮</button>
  </div>

  <script>
    // 飲料店題目：簡單飲料與計價題
    const TOTAL = 5;
    let current = 0;
    let score = 0;
    let locked = false;

    const progressEl = document.getElementById('progress');
    const questionEl = document.getElementById('question');
    const optionsEl = document.getElementById('options');
    const feedbackEl = document.getElementById('feedback');

    const questions = [
      {
        text: '一杯紅茶 30 元，買 2 杯一共幾元？',
        answer: '60 元',
        options: ['50 元', '60 元', '70 元', '80 元']
      },
      {
        text: '珍珠奶茶裡的「珍珠」主要是用什麼做的？',
        answer: '地瓜粉或樹薯粉',
        options: ['地瓜粉或樹薯粉', '玻璃珠', '小石頭', '奶油球']
      },
      {
        text: '點飲料時「去冰」代表什麼意思？',
        answer: '不加冰塊',
        options: ['不加冰塊', '冰塊加倍', '熱飲', '加珍珠']
      },
      {
        text: '檸檬綠茶 45 元，付 50 元找回幾元？',
        answer: '5 元',
        options: ['5 元', '10 元', '15 元', '20 元']
      },
      {
        text: '喝完飲料後的塑膠杯或吸管應該怎麼處理？',
        answer: '做好垃圾與回收分類',
        options: ['做好垃圾與回收分類', '隨手丟在地上', '塞進草叢裡', '丟進噴水池']
      }
    ].sort(() => Math.random() - 0.5);

    function showQuestion() {
      locked = false;
      feedbackEl.textContent = '';
      if (current >= TOTAL) {
        window.parent.postMessage({ type: 'drink-cleared', score, total: TOTAL }, '*');
        return;
      }
      const q = questions[current];
      progressEl.textContent = `第 ${current + 1} / ${TOTAL} 題（目前得分：${score}）`;
      questionEl.textContent = q.text;
      optionsEl.innerHTML = '';

      [...q.options].sort(() => Math.random() - 0.5).forEach((opt) => {
        const btn = document.createElement('button');
        btn.textContent = opt;
        btn.onclick = () => {
          if (locked) return;
          locked = true;
          if (opt === q.answer) {
            score++;
            feedbackEl.style.color = '#1b7a3d';
            feedbackEl.textContent = '答對了！';
          } else {
            feedbackEl.style.color = '#c84b31';
            feedbackEl.textContent = `答錯了，答案是：${q.answer}`;
          }
          current++;
          setTimeout(showQuestion, 800);
        };
        optionsEl.appendChild(btn);
      });
    }

    document.getElementById('back-btn').addEventListener('click', () => {
      window.parent.postMessage({ type: 'drink-cleared', score, total: TOTAL }, '*');
    });

    showQuestion();
  </script>
</body>
</html>
```
:::
:::info
**index (5).html**
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>3D 聖誕小鎮冒險 — 電玩店、書店、麵包店、電影院與飲料店</title>

  <!-- 使用 importmap 指定本地端的 three.module.js，不使用任何 CDN -->
  <script type="importmap">
    {
      "imports": {
        "three": "./lib/three.module.js"
      }
    }
  </script>

  <style>
    /* 全局重置：全螢幕無捲軸，防止手機誤觸選取文字 */
    * {
      box-sizing: border-box;
      user-select: none;
      -webkit-user-select: none;
      touch-action: manipulation;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      background-color: #9ad7f5;
      font-family: "Microsoft JhengHei", "PingFang TC", sans-serif;
    }

    /* 3D 畫布填滿整個視窗 */
    #scene-canvas {
      display: block;
      width: 100vw;
      height: 100vh;
    }

    /* 提示文字：電腦版在畫面下方中央 */
    #prompt-text {
      position: fixed;
      bottom: 28px;
      left: 50%;
      transform: translateX(-50%);
      background: rgba(20, 20, 35, 0.9);
      color: #fff;
      padding: 12px 26px;
      border-radius: 30px;
      font-size: 18px;
      font-weight: bold;
      letter-spacing: 1px;
      border: 2px solid #ffe066;
      box-shadow: 0 4px 16px rgba(0, 0, 0, 0.35);
      pointer-events: none;
      opacity: 0;
      transition: opacity 0.25s ease;
      z-index: 20;
      white-space: nowrap;
    }

    #prompt-text.show {
      opacity: 1;
    }

    /* 過關橫幅：畫面上方中央 */
    #clear-banner {
      position: fixed;
      top: 24px;
      left: 50%;
      transform: translateX(-50%) translateY(-120px);
      background: linear-gradient(135deg, #ff2e93, #7a12ff);
      color: #fff;
      padding: 16px 36px;
      border-radius: 16px;
      font-size: 24px;
      font-weight: bold;
      letter-spacing: 2px;
      border: 3px solid #ffe066;
      box-shadow: 0 8px 28px rgba(0, 0, 0, 0.4);
      pointer-events: none;
      opacity: 0;
      transition: all 0.45s cubic-bezier(0.22, 1, 0.36, 1);
      z-index: 30;
      white-space: nowrap;
    }

    #clear-banner.show {
      opacity: 1;
      transform: translateX(-50%) translateY(0);
    }

    /* 畫面變黑轉場遮罩 */
    #fade-overlay {
      position: fixed;
      inset: 0;
      background: #000;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.6s ease;
      z-index: 40;
    }

    #fade-overlay.active {
      opacity: 1;
      pointer-events: auto;
    }

    /* 全螢幕遊戲 iframe（各商店共用） */
    #game-iframe {
      position: fixed;
      inset: 0;
      width: 100vw;
      height: 100vh;
      border: none;
      background: #000;
      display: none;
      z-index: 50;
    }

    /* 手機版虛擬控制器：預設隱藏，於觸控裝置或小螢幕顯示 */
    #mobile-controls {
      display: none;
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 25;
    }

    /* 左下角方向按鈕區 */
    .dpad {
      position: absolute;
      bottom: 24px;
      left: 24px;
      display: grid;
      grid-template-columns: 58px 58px 58px;
      grid-template-rows: 58px 58px;
      gap: 8px;
      pointer-events: auto;
    }

    .dpad button {
      width: 58px;
      height: 58px;
      border-radius: 14px;
      border: 2px solid rgba(255, 255, 255, 0.75);
      background: rgba(25, 25, 45, 0.55);
      color: #fff;
      font-size: 24px;
      font-weight: bold;
      display: flex;
      align-items: center;
      justify-content: center;
      backdrop-filter: blur(4px);
    }

    .dpad button:active,
    .dpad button.pressed {
      background: rgba(255, 79, 216, 0.8);
      transform: scale(0.95);
    }

    #btn-up    { grid-column: 2; grid-row: 1; }
    #btn-left  { grid-column: 1; grid-row: 2; }
    #btn-down  { grid-column: 2; grid-row: 2; }
    #btn-right { grid-column: 3; grid-row: 2; }

    /* 右下角圓形 E 按鈕 */
    #btn-action {
      position: absolute;
      bottom: 34px;
      right: 28px;
      width: 78px;
      height: 78px;
      border-radius: 50%;
      border: 3px solid #ffe066;
      background: rgba(255, 46, 147, 0.75);
      color: #fff;
      font-size: 30px;
      font-weight: bold;
      pointer-events: auto;
      box-shadow: 0 4px 14px rgba(0, 0, 0, 0.4);
    }

    #btn-action:active {
      transform: scale(0.92);
      background: rgba(255, 46, 147, 0.95);
    }

    /* 手機版或小螢幕 (F12 切換手機模式) 版面調整 */
    @media (max-width: 900px), (pointer: coarse) {
      #mobile-controls {
        display: block;
      }
      /* 提示文字改放畫面上方 */
      #prompt-text {
        bottom: auto;
        top: 18px;
        font-size: 15px;
        padding: 10px 18px;
      }
      #clear-banner {
        top: 72px;
        font-size: 18px;
        padding: 12px 24px;
      }
    }
  </style>
</head>
<body>
  <!-- 3D 繪圖畫布 -->
  <canvas id="scene-canvas"></canvas>

  <!-- 靠近門口的互動提示 -->
  <div id="prompt-text">按 E 開門進入商店</div>

  <!-- 過關完成與得分橫幅 -->
  <div id="clear-banner">闖關完成！</div>

  <!-- 進出店門的黑幕轉場 -->
  <div id="fade-overlay"></div>

  <!-- 全螢幕遊戲 iframe（各商店共用） -->
  <iframe id="game-iframe" title="小鎮商店小遊戲"></iframe>

  <!-- 手機虛擬按鈕 -->
  <div id="mobile-controls">
    <div class="dpad">
      <button id="btn-up" aria-label="前進">↑</button>
      <button id="btn-left" aria-label="左轉">←</button>
      <button id="btn-down" aria-label="後退">↓</button>
      <button id="btn-right" aria-label="右轉">→</button>
    </div>
    <button id="btn-action" aria-label="開門">E</button>
  </div>

  <script type="module">
    import * as THREE from 'three';

    /* ============================================================
       1. 基本場景、明亮溫暖的燈光與渲染器初始化
       ============================================================ */
    const canvas = document.getElementById('scene-canvas');
    const renderer = new THREE.WebGLRenderer({ canvas, antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.PCFSoftShadowMap;

    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x9ad7f5);
    scene.fog = new THREE.Fog(0x9ad7f5, 45, 95);

    const camera = new THREE.PerspectiveCamera(
      60,
      window.innerWidth / window.innerHeight,
      0.1,
      150
    );

    const hemiLight = new THREE.HemisphereLight(0xfffdf7, 0x7ec873, 0.85);
    scene.add(hemiLight);

    const ambientLight = new THREE.AmbientLight(0xfff6e5, 0.55);
    scene.add(ambientLight);

    const sunLight = new THREE.DirectionalLight(0xfff2cc, 1.05);
    sunLight.position.set(18, 28, 16);
    sunLight.castShadow = true;
    sunLight.shadow.mapSize.width = 2048;
    sunLight.shadow.mapSize.height = 2048;
    sunLight.shadow.camera.left = -25;
    sunLight.shadow.camera.right = 25;
    sunLight.shadow.camera.top = 25;
    sunLight.shadow.camera.bottom = -25;
    scene.add(sunLight);

    /* ============================================================
       2. 地面 (40x40 草地)、十字道路與聖誕街道燈串
       ============================================================ */
    const TOWN_HALF = 20;

    const ground = new THREE.Mesh(
      new THREE.PlaneGeometry(40, 40),
      new THREE.MeshStandardMaterial({ color: 0x67b85c, roughness: 0.92 })
    );
    ground.rotation.x = -Math.PI / 2;
    ground.receiveShadow = true;
    scene.add(ground);

    const roadMat = new THREE.MeshStandardMaterial({ color: 0x58606e, roughness: 0.88 });
    const roadEW = new THREE.Mesh(new THREE.BoxGeometry(40, 0.05, 5.8), roadMat);
    roadEW.position.y = 0.025;
    roadEW.receiveShadow = true;
    scene.add(roadEW);

    const roadNS = new THREE.Mesh(new THREE.BoxGeometry(5.8, 0.05, 40), roadMat);
    roadNS.position.y = 0.025;
    roadNS.receiveShadow = true;
    scene.add(roadNS);

    const lineMat = new THREE.MeshBasicMaterial({ color: 0xffffff });
    for (let i = -18; i <= 18; i += 4) {
      if (Math.abs(i) < 3.4) continue;
      const lineX = new THREE.Mesh(new THREE.BoxGeometry(1.8, 0.06, 0.2), lineMat);
      lineX.position.set(i, 0.03, 0);
      scene.add(lineX);

      const lineZ = new THREE.Mesh(new THREE.BoxGeometry(0.2, 0.06, 1.8), lineMat);
      lineZ.position.set(0, 0.03, i);
      scene.add(lineZ);
    }

    const christmasBulbs = [];
    const bulbColors = [0xff2e63, 0xffd166, 0x06d6a0, 0x4ea8de, 0xff8fab];

    function createStreetLamp(x, z) {
      const lamp = new THREE.Group();
      lamp.position.set(x, 0, z);

      const pole = new THREE.Mesh(
        new THREE.CylinderGeometry(0.08, 0.11, 3.6, 8),
        new THREE.MeshStandardMaterial({ color: 0x2b2d42, metalness: 0.4, roughness: 0.5 })
      );
      pole.position.y = 1.8;
      pole.castShadow = true;
      lamp.add(pole);

      const bulb = new THREE.Mesh(
        new THREE.SphereGeometry(0.26, 12, 12),
        new THREE.MeshStandardMaterial({
          color: 0xfff3b0,
          emissive: 0xffd166,
          emissiveIntensity: 1.2
        })
      );
      bulb.position.y = 3.7;
      lamp.add(bulb);

      const bow = new THREE.Mesh(
        new THREE.BoxGeometry(0.32, 0.18, 0.18),
        new THREE.MeshStandardMaterial({ color: 0xe63946 })
      );
      bow.position.y = 2.9;
      lamp.add(bow);

      const ptLight = new THREE.PointLight(0xffe599, 2.4, 11);
      ptLight.position.set(0, 3.6, 0);
      lamp.add(ptLight);

      scene.add(lamp);
    }

    [[-3.6, -3.6], [3.6, -3.6], [-3.6, 3.6], [3.6, 3.6]].forEach(([lx, lz]) => {
      createStreetLamp(lx, lz);
    });

    for (let i = -14; i <= 14; i += 2) {
      const col = bulbColors[Math.abs(i) % bulbColors.length];
      const bulbMat = new THREE.MeshStandardMaterial({
        color: col,
        emissive: col,
        emissiveIntensity: 1.1
      });

      const b1 = new THREE.Mesh(new THREE.SphereGeometry(0.14, 8, 8), bulbMat);
      b1.position.set(i, 4.4, -3.2);
      scene.add(b1);
      christmasBulbs.push({ mesh: bulbMat, phase: i * 0.5 });

      const b2 = new THREE.Mesh(new THREE.SphereGeometry(0.14, 8, 8), bulbMat);
      b2.position.set(i, 4.4, 3.2);
      scene.add(b2);
      christmasBulbs.push({ mesh: bulbMat, phase: i * 0.5 + 1.2 });
    }

    /* ============================================================
       3. 碰撞箱清單（記錄建築物位置，防止主角穿牆）
       ============================================================ */
    const colliders = [];
    function addCollider(cx, cz, width, depth) {
      colliders.push({
        minX: cx - width / 2,
        maxX: cx + width / 2,
        minZ: cz - depth / 2,
        maxZ: cz + depth / 2
      });
    }

    /* ============================================================
       4. 看板文字產生器 (使用 CanvasTexture)
       ============================================================ */
    function createSignTexture(text, bgColor, textColor, borderColor) {
      const c = document.createElement('canvas');
      c.width = 512;
      c.height = 160;
      const ctx = c.getContext('2d');

      ctx.fillStyle = bgColor;
      ctx.fillRect(0, 0, c.width, c.height);

      ctx.strokeStyle = borderColor;
      ctx.lineWidth = 10;
      ctx.strokeRect(8, 8, c.width - 16, c.height - 16);

      ctx.fillStyle = textColor;
      ctx.font = 'bold 58px "Microsoft JhengHei", sans-serif';
      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';
      ctx.shadowColor = textColor;
      ctx.shadowBlur = 16;
      ctx.fillText(text, c.width / 2, c.height / 2);

      const tex = new THREE.CanvasTexture(c);
      tex.needsUpdate = true;
      return tex;
    }

    /* ============================================================
       5. 建造房子、可進入商店與學校（皆加入明亮窗燈與聖誕布置）
       ============================================================ */
    function decorateBuildingChristmasAndLights(group, width, height, depth, extraType = null) {
      const warmWinMat = new THREE.MeshStandardMaterial({
        color: 0xfff8d6,
        emissive: 0xffdf73,
        emissiveIntensity: 0.75,
        roughness: 0.2
      });

      [-width * 0.28, width * 0.28].forEach((wx) => {
        const win = new THREE.Mesh(new THREE.BoxGeometry(1.15, 1.15, 0.14), warmWinMat);
        win.position.set(wx, height * 0.52, depth / 2 + 0.05);
        group.add(win);
      });

      const wreath = new THREE.Mesh(
        new THREE.TorusGeometry(0.32, 0.09, 8, 16),
        new THREE.MeshStandardMaterial({ color: 0x229954 })
      );
      wreath.position.set(0, 2.35, depth / 2 + 0.14);
      group.add(wreath);

      const ribbon = new THREE.Mesh(
        new THREE.SphereGeometry(0.1, 8, 8),
        new THREE.MeshStandardMaterial({ color: 0xff2e63, emissive: 0xff2e63, emissiveIntensity: 0.4 })
      );
      ribbon.position.set(0, 2.04, depth / 2 + 0.18);
      group.add(ribbon);

      const frontBulbs = [-width * 0.36, -width * 0.12, width * 0.12, width * 0.36];
      frontBulbs.forEach((bx, idx) => {
        const col = bulbColors[idx % bulbColors.length];
        const bMesh = new THREE.Mesh(
          new THREE.SphereGeometry(0.11, 8, 8),
          new THREE.MeshStandardMaterial({ color: col, emissive: col, emissiveIntensity: 1.0 })
        );
        bMesh.position.set(bx, height - 0.15, depth / 2 + 0.22);
        group.add(bMesh);
      });

      const shopLight = new THREE.PointLight(0xfff1ba, 2.2, 9);
      shopLight.position.set(0, height * 0.7, depth / 2 + 1.4);
      group.add(shopLight);

      if (extraType === 'school') {
        const bellTower = new THREE.Mesh(
          new THREE.CylinderGeometry(0.6, 0.7, 2.2, 8),
          new THREE.MeshStandardMaterial({ color: 0xf4a261 })
        );
        bellTower.position.set(0, height + 1.5, -0.5);
        group.add(bellTower);

        const bellRoof = new THREE.Mesh(
          new THREE.ConeGeometry(0.9, 1.1, 8),
          new THREE.MeshStandardMaterial({ color: 0xe63946 })
        );
        bellRoof.position.set(0, height + 3.1, -0.5);
        group.add(bellRoof);
      } else if (extraType === 'drink') {
        const cup = new THREE.Mesh(
          new THREE.CylinderGeometry(0.65, 0.45, 1.4, 14),
          new THREE.MeshStandardMaterial({ color: 0xf7ede2 })
        );
        cup.position.set(width * 0.35, height + 1.1, 0.4);
        group.add(cup);

        const straw = new THREE.Mesh(
          new THREE.CylinderGeometry(0.08, 0.08, 0.9, 8),
          new THREE.MeshStandardMaterial({ color: 0xff4fd8 })
        );
        straw.position.set(width * 0.35, height + 2.0, 0.4);
        straw.rotation.z = 0.2;
        group.add(straw);
      }
    }

    function createHousePyramid(x, z, wallColor, roofColor) {
      const group = new THREE.Group();
      group.position.set(x, 0, z);

      const body = new THREE.Mesh(
        new THREE.BoxGeometry(4.2, 3.0, 4.2),
        new THREE.MeshStandardMaterial({ color: wallColor })
      );
      body.position.y = 1.5;
      body.castShadow = true;
      body.receiveShadow = true;
      group.add(body);

      const roof = new THREE.Mesh(
        new THREE.ConeGeometry(3.4, 2.0, 4),
        new THREE.MeshStandardMaterial({ color: roofColor })
      );
      roof.position.y = 4.0;
      roof.rotation.y = Math.PI / 4;
      roof.castShadow = true;
      group.add(roof);

      const door = new THREE.Mesh(
        new THREE.BoxGeometry(0.95, 1.7, 0.12),
        new THREE.MeshStandardMaterial({ color: 0x8d5524 })
      );
      door.position.set(0, 0.85, 2.13);
      group.add(door);

      decorateBuildingChristmasAndLights(group, 4.2, 3.0, 4.2);
      scene.add(group);
      addCollider(x, z, 4.5, 4.5);
    }

    function createHouseDome(x, z, wallColor, roofColor) {
      const group = new THREE.Group();
      group.position.set(x, 0, z);

      const body = new THREE.Mesh(
        new THREE.CylinderGeometry(2.4, 2.4, 3.2, 8),
        new THREE.MeshStandardMaterial({ color: wallColor })
      );
      body.position.y = 1.6;
      body.castShadow = true;
      body.receiveShadow = true;
      group.add(body);

      const roof = new THREE.Mesh(
        new THREE.SphereGeometry(2.4, 16, 12, 0, Math.PI * 2, 0, Math.PI / 2),
        new THREE.MeshStandardMaterial({ color: roofColor })
      );
      roof.position.y = 3.2;
      roof.castShadow = true;
      group.add(roof);

      const door = new THREE.Mesh(
        new THREE.BoxGeometry(1.0, 1.7, 0.16),
        new THREE.MeshStandardMaterial({ color: 0x8d5524 })
      );
      door.position.set(0, 0.85, 2.32);
      group.add(door);

      decorateBuildingChristmasAndLights(group, 4.4, 3.2, 4.4);
      scene.add(group);
      addCollider(x, z, 4.8, 4.8);
    }

    function createDisplayBuilding({
      x,
      z,
      width,
      height,
      depth,
      wallColor,
      roofColor,
      signText,
      signBg,
      signColor,
      extraType = null
    }) {
      const group = new THREE.Group();
      group.position.set(x, 0, z);

      const body = new THREE.Mesh(
        new THREE.BoxGeometry(width, height, depth),
        new THREE.MeshStandardMaterial({ color: wallColor, roughness: 0.65 })
      );
      body.position.y = height / 2;
      body.castShadow = true;
      body.receiveShadow = true;
      group.add(body);

      const roof = new THREE.Mesh(
        new THREE.BoxGeometry(width + 0.5, 0.45, depth + 0.5),
        new THREE.MeshStandardMaterial({ color: roofColor })
      );
      roof.position.y = height + 0.225;
      roof.castShadow = true;
      group.add(roof);

      const signTex = createSignTexture(signText, signBg, signColor, signColor);
      const signMesh = new THREE.Mesh(
        new THREE.BoxGeometry(Math.min(width * 0.88, 6.2), 1.4, 0.22),
        new THREE.MeshStandardMaterial({
          map: signTex,
          emissiveMap: signTex,
          emissive: new THREE.Color(0xffffff),
          emissiveIntensity: 0.55
        })
      );
      signMesh.position.set(0, height + 1.1, depth / 2 - 0.1);
      group.add(signMesh);

      const door = new THREE.Mesh(
        new THREE.BoxGeometry(1.3, 2.1, 0.16),
        new THREE.MeshStandardMaterial({ color: 0x8d5524 })
      );
      door.position.set(0, 1.05, depth / 2 + 0.05);
      group.add(door);

      decorateBuildingChristmasAndLights(group, width, height, depth, extraType);
      scene.add(group);
      addCollider(x, z, width + 0.2, depth + 0.2);
    }

    // 可開門進入的商店清單（電玩店、書店、麵包店、電影院、飲料店）
    const interactiveShops = [];

    function createInteractiveShop({
      name,
      hintText,
      x,
      z,
      width,
      height,
      depth,
      wallColor,
      roofColor,
      signText,
      signBg,
      signColor,
      doorColor,
      targetUrl,
      resultType,
      extraType = null
    }) {
      const group = new THREE.Group();
      group.position.set(x, 0, z);

      const body = new THREE.Mesh(
        new THREE.BoxGeometry(width, height, depth),
        new THREE.MeshStandardMaterial({ color: wallColor, roughness: 0.6 })
      );
      body.position.y = height / 2;
      body.castShadow = true;
      body.receiveShadow = true;
      group.add(body);

      const roof = new THREE.Mesh(
        new THREE.BoxGeometry(width + 0.6, 0.5, depth + 0.6),
        new THREE.MeshStandardMaterial({ color: roofColor })
      );
      roof.position.y = height + 0.25;
      roof.castShadow = true;
      group.add(roof);

      const signTex = createSignTexture(signText, signBg, signColor, signColor);
      const signMesh = new THREE.Mesh(
        new THREE.BoxGeometry(width * 0.85, 1.55, 0.25),
        new THREE.MeshStandardMaterial({
          map: signTex,
          emissiveMap: signTex,
          emissive: new THREE.Color(0xffffff),
          emissiveIntensity: 0.65
        })
      );
      signMesh.position.set(0, height + 1.28, depth / 2 - 0.1);
      group.add(signMesh);

      const doorwayBg = new THREE.Mesh(
        new THREE.PlaneGeometry(1.6, 2.5),
        new THREE.MeshBasicMaterial({ color: 0x26173b })
      );
      doorwayBg.position.set(0, 1.25, depth / 2 + 0.02);
      group.add(doorwayBg);

      const doorPivot = new THREE.Group();
      doorPivot.position.set(-0.8, 0, depth / 2 + 0.06);

      const doorPanel = new THREE.Mesh(
        new THREE.BoxGeometry(1.6, 2.5, 0.14),
        new THREE.MeshStandardMaterial({ color: doorColor })
      );
      doorPanel.position.set(0.8, 1.25, 0);
      doorPanel.castShadow = true;
      doorPivot.add(doorPanel);

      const knob = new THREE.Mesh(
        new THREE.SphereGeometry(0.1, 10, 10),
        new THREE.MeshStandardMaterial({ color: 0xffd700, metalness: 0.7, roughness: 0.3 })
      );
      knob.position.set(1.35, 1.2, 0.1);
      doorPivot.add(knob);

      group.add(doorPivot);
      decorateBuildingChristmasAndLights(group, width, height, depth, extraType);
      scene.add(group);
      addCollider(x, z, width + 0.2, depth + 0.2);

      const shopInfo = {
        name,
        hintText: hintText || `按 E 開門走進「${name}」`,
        x,
        z,
        doorWorldX: x,
        doorWorldZ: z + depth / 2,
        insideZ: z + depth / 2 - 0.4,
        outsideZ: z + depth / 2 + 2.2,
        doorPivot,
        doorAngle: 0,
        targetUrl,
        resultType
      };
      interactiveShops.push(shopInfo);
      return shopInfo;
    }

    // 1. 電玩店（深紫色大房子 + 霓虹粉紅字招牌 -> p5.js 闖關測驗）
    createInteractiveShop({
      name: '電玩店',
      hintText: '靠近電玩店門口：按 E 開門進去玩闖關測驗',
      x: -9.5,
      z: -9.5,
      width: 6.8,
      height: 5.0,
      depth: 5.6,
      wallColor: 0x4c287a,
      roofColor: 0x2f1652,
      signText: 'GAME 電玩店',
      signBg: '#1c0a2e',
      signColor: '#ff4fd8',
      doorColor: 0x7b35c2,
      targetUrl: './game/index.html',
      resultType: 'game-cleared'
    });

    // 2. 書店（簡單數學題目）
    createInteractiveShop({
      name: '書店',
      hintText: '靠近書店門口：按 E 開門進去解簡單數學題',
      x: 9.5,
      z: -9.5,
      width: 6.2,
      height: 4.4,
      depth: 5.2,
      wallColor: 0x35828c,
      roofColor: 0x1f555c,
      signText: 'BOOK 書店',
      signBg: '#183a3f',
      signColor: '#ffe066',
      doorColor: 0x9e663b,
      targetUrl: './math/index.html',
      resultType: 'math-cleared'
    });

    // 3. 麵包店（麵包定價簡單加減乘除題目）
    createInteractiveShop({
      name: '麵包店',
      hintText: '靠近麵包店門口：按 E 開門進去算麵包價格',
      x: -15.5,
      z: -4.5,
      width: 5.4,
      height: 3.8,
      depth: 4.6,
      wallColor: 0xf9c76b,
      roofColor: 0xc46d82,
      signText: 'BAKERY 麵包店',
      signBg: '#5c2c16',
      signColor: '#ffe5a3',
      doorColor: 0x8d5524,
      targetUrl: './bakery/index.html',
      resultType: 'bakery-cleared'
    });

    // 4. 電影院（簡單電影題目）
    createInteractiveShop({
      name: '電影院',
      hintText: '靠近電影院門口：按 E 開門進去答簡單電影題',
      x: 15.5,
      z: -4.5,
      width: 5.8,
      height: 4.6,
      depth: 5.0,
      wallColor: 0x3c4161,
      roofColor: 0xe61c3d,
      signText: 'CINEMA 電影院',
      signBg: '#1a1c30',
      signColor: '#ffbe0b',
      doorColor: 0x9b2226,
      targetUrl: './cinema/index.html',
      resultType: 'cinema-cleared'
    });

    // 5. 飲料店（簡單飲料題目）
    createInteractiveShop({
      name: '飲料店',
      hintText: '靠近飲料店門口：按 E 開門進去答簡單飲料題',
      x: 15.5,
      z: 4.8,
      width: 5.0,
      height: 3.6,
      depth: 4.4,
      wallColor: 0x8ef2a6,
      roofColor: 0x38a3a5,
      signText: 'TEA 飲料店',
      signBg: '#16423c',
      signColor: '#c7f9cc',
      doorColor: 0x2a9d8f,
      targetUrl: './drink/index.html',
      resultType: 'drink-cleared',
      extraType: 'drink'
    });

    // 6. 學校與民宅
    createDisplayBuilding({
      x: -11.5,
      z: 14.5,
      width: 7.4,
      height: 4.4,
      depth: 5.0,
      wallColor: 0xfff0e6,
      roofColor: 0x456990,
      signText: 'SCHOOL 快樂小學',
      signBg: '#1d3557',
      signColor: '#f1faee',
      extraType: 'school'
    });

    createHousePyramid(-15.5, 5.0, 0xf7dcaf, 0xd4553b);
    createHouseDome(11.5, 14.5, 0xf7ad6d, 0x33ab9d);

    /* ============================================================
       6. 樹木（多棵不同顏色的樹）與裝飾豐富的聖誕樹
       ============================================================ */
    function createTree(x, z, leafColor, scale = 1) {
      const tree = new THREE.Group();
      tree.position.set(x, 0, z);

      const trunk = new THREE.Mesh(
        new THREE.CylinderGeometry(0.24 * scale, 0.34 * scale, 1.5 * scale, 8),
        new THREE.MeshStandardMaterial({ color: 0x6f4e37 })
      );
      trunk.position.y = 0.75 * scale;
      trunk.castShadow = true;
      tree.add(trunk);

      const leaves = new THREE.Mesh(
        new THREE.ConeGeometry(1.25 * scale, 2.6 * scale, 8),
        new THREE.MeshStandardMaterial({ color: leafColor })
      );
      leaves.position.y = 2.45 * scale;
      leaves.castShadow = true;
      tree.add(leaves);

      scene.add(tree);
    }

    const treePositions = [
      [-16.5, -14.5, 0x2d6a4f, 1.05],
      [-4.2, -16.5, 0x74c69d, 0.9],
      [4.5, -16.5, 0xffb703, 1.1],
      [16.5, -14.5, 0xfb8500, 1.0],
      [-4.5, 15.5, 0x8ac926, 0.95],
      [4.8, 16.0, 0x1982c4, 1.0],
      [-17.2, 12.0, 0xff8fab, 1.0],
      [17.2, 12.0, 0x52b788, 1.05]
    ];
    treePositions.forEach(([x, z, color, s]) => createTree(x, z, color, s));

    function createChristmasTree(x, z) {
      const group = new THREE.Group();
      group.position.set(x, 0, z);

      const trunk = new THREE.Mesh(
        new THREE.CylinderGeometry(0.4, 0.55, 1.6, 10),
        new THREE.MeshStandardMaterial({ color: 0x5a3a22 })
      );
      trunk.position.y = 0.8;
      trunk.castShadow = true;
      group.add(trunk);

      const greenMat = new THREE.MeshStandardMaterial({ color: 0x1b7a3d, roughness: 0.7 });
      const layers = [
        { r: 2.3, h: 2.5, y: 2.6 },
        { r: 1.75, h: 2.2, y: 4.1 },
        { r: 1.15, h: 1.9, y: 5.5 }
      ];
      layers.forEach((l) => {
        const cone = new THREE.Mesh(new THREE.ConeGeometry(l.r, l.h, 12), greenMat);
        cone.position.y = l.y;
        cone.castShadow = true;
        group.add(cone);
      });

      const star = new THREE.Mesh(
        new THREE.OctahedronGeometry(0.45, 0),
        new THREE.MeshStandardMaterial({
          color: 0xffe066,
          emissive: 0xffd000,
          emissiveIntensity: 0.95
        })
      );
      star.position.y = 6.7;
      group.add(star);

      const ornamentColors = [0xff2e63, 0xffd166, 0x00e5ff, 0xffffff, 0xff8fab];
      for (let i = 0; i < 20; i++) {
        const layerIdx = i % 3;
        const l = layers[layerIdx];
        const angle = (i / 20) * Math.PI * 6;
        const yOff = ((i % 5) - 2) * 0.16;
        const rad = l.r * (0.65 + (0.4 - yOff) * 0.25);
        const ball = new THREE.Mesh(
          new THREE.SphereGeometry(0.16, 10, 10),
          new THREE.MeshStandardMaterial({
            color: ornamentColors[i % ornamentColors.length],
            emissive: ornamentColors[i % ornamentColors.length],
            emissiveIntensity: 0.45
          })
        );
        ball.position.set(Math.cos(angle) * rad, l.y + yOff, Math.sin(angle) * rad);
        group.add(ball);
      }

      const giftData = [
        [1.1, 0.9, 0.65, 0xff3b3b, 0xffe066],
        [-1.0, 1.0, 0.75, 0x3b82f6, 0xffffff],
        [0.1, 1.4, 0.6, 0x22c55e, 0xff4fd8],
        [-1.3, -0.7, 0.8, 0xa855f7, 0xffe066],
        [1.2, -0.9, 0.7, 0xf97316, 0xffffff],
        [0.0, -1.25, 0.65, 0xec4899, 0xffffff]
      ];
      giftData.forEach(([gx, gz, s, boxColor, ribbonColor]) => {
        const box = new THREE.Mesh(
          new THREE.BoxGeometry(s, s, s),
          new THREE.MeshStandardMaterial({ color: boxColor })
        );
        box.position.set(gx, s / 2, gz);
        box.castShadow = true;
        group.add(box);

        const rib1 = new THREE.Mesh(
          new THREE.BoxGeometry(s + 0.04, s + 0.04, s * 0.2),
          new THREE.MeshStandardMaterial({ color: ribbonColor })
        );
        rib1.position.copy(box.position);
        group.add(rib1);

        const rib2 = new THREE.Mesh(
          new THREE.BoxGeometry(s * 0.2, s + 0.04, s + 0.04),
          new THREE.MeshStandardMaterial({ color: ribbonColor })
        );
        rib2.position.copy(box.position);
        group.add(rib2);
      });

      scene.add(group);
      addCollider(x, z, 2.2, 2.2);
    }

    createChristmasTree(5.2, 5.2);

    /* ============================================================
       7. 主角（方塊身體、球形頭、圓柱手腳、紅色帽子）與可愛小狗
       ============================================================ */
    const hero = new THREE.Group();
    hero.position.set(0, 0, 12);

    const bodyMesh = new THREE.Mesh(
      new THREE.BoxGeometry(0.75, 0.9, 0.45),
      new THREE.MeshStandardMaterial({ color: 0x3b82f6 })
    );
    bodyMesh.position.y = 1.05;
    bodyMesh.castShadow = true;
    hero.add(bodyMesh);

    const headMesh = new THREE.Mesh(
      new THREE.SphereGeometry(0.36, 16, 16),
      new THREE.MeshStandardMaterial({ color: 0xffd1b3 })
    );
    headMesh.position.y = 1.85;
    headMesh.castShadow = true;
    hero.add(headMesh);

    const hatMat = new THREE.MeshStandardMaterial({ color: 0xe63946 });
    const hatTop = new THREE.Mesh(new THREE.CylinderGeometry(0.37, 0.37, 0.26, 16), hatMat);
    hatTop.position.y = 2.12;
    hero.add(hatTop);

    const hatBrim = new THREE.Mesh(new THREE.CylinderGeometry(0.45, 0.45, 0.06, 16), hatMat);
    hatBrim.position.set(0, 2.0, -0.06);
    hero.add(hatBrim);

    const eyeMat = new THREE.MeshBasicMaterial({ color: 0x111111 });
    const leftEye = new THREE.Mesh(new THREE.SphereGeometry(0.05, 8, 8), eyeMat);
    leftEye.position.set(-0.13, 1.88, -0.32);
    hero.add(leftEye);

    const rightEye = new THREE.Mesh(new THREE.SphereGeometry(0.05, 8, 8), eyeMat);
    rightEye.position.set(0.13, 1.88, -0.32);
    hero.add(rightEye);

    const armMat = new THREE.MeshStandardMaterial({ color: 0x3b82f6 });
    const leftArmPivot = new THREE.Group();
    leftArmPivot.position.set(-0.5, 1.4, 0);
    const leftArm = new THREE.Mesh(new THREE.CylinderGeometry(0.11, 0.1, 0.72, 10), armMat);
    leftArm.position.y = -0.35;
    leftArm.castShadow = true;
    leftArmPivot.add(leftArm);
    hero.add(leftArmPivot);

    const rightArmPivot = new THREE.Group();
    rightArmPivot.position.set(0.5, 1.4, 0);
    const rightArm = new THREE.Mesh(new THREE.CylinderGeometry(0.11, 0.1, 0.72, 10), armMat);
    rightArm.position.y = -0.35;
    rightArm.castShadow = true;
    rightArmPivot.add(rightArm);
    hero.add(rightArmPivot);

    const legMat = new THREE.MeshStandardMaterial({ color: 0x1e293b });
    const leftLegPivot = new THREE.Group();
    leftLegPivot.position.set(-0.2, 0.6, 0);
    const leftLeg = new THREE.Mesh(new THREE.CylinderGeometry(0.13, 0.11, 0.6, 10), legMat);
    leftLeg.position.y = -0.3;
    leftLeg.castShadow = true;
    leftLegPivot.add(leftLeg);
    hero.add(leftLegPivot);

    const rightLegPivot = new THREE.Group();
    rightLegPivot.position.set(0.2, 0.6, 0);
    const rightLeg = new THREE.Mesh(new THREE.CylinderGeometry(0.13, 0.11, 0.6, 10), legMat);
    rightLeg.position.y = -0.3;
    rightLeg.castShadow = true;
    rightLegPivot.add(rightLeg);
    hero.add(rightLegPivot);

    scene.add(hero);

    function createCutePet(colorHex, isCat = false) {
      const pet = new THREE.Group();
      const mat = new THREE.MeshStandardMaterial({ color: colorHex });
      const body = new THREE.Mesh(new THREE.BoxGeometry(0.42, 0.32, 0.65), mat);
      body.position.y = 0.36;
      body.castShadow = true;
      pet.add(body);

      const head = new THREE.Mesh(new THREE.BoxGeometry(0.32, 0.3, 0.32), mat);
      head.position.set(0, 0.6, -0.32);
      head.castShadow = true;
      pet.add(head);

      const earGeo = isCat
        ? new THREE.ConeGeometry(0.08, 0.18, 4)
        : new THREE.BoxGeometry(0.08, 0.16, 0.1);
      [-0.11, 0.11].forEach((ex) => {
        const ear = new THREE.Mesh(earGeo, mat);
        ear.position.set(ex, 0.8, -0.3);
        pet.add(ear);
      });

      const tail = new THREE.Mesh(
        new THREE.CylinderGeometry(0.035, 0.035, isCat ? 0.42 : 0.28, 8),
        mat
      );
      tail.position.set(0, isCat ? 0.62 : 0.52, 0.38);
      tail.rotation.x = isCat ? Math.PI / 5 : Math.PI / 3;
      pet.add(tail);

      [[-0.13, -0.2], [0.13, -0.2], [-0.13, 0.2], [0.13, 0.2]].forEach(([lx, lz]) => {
        const leg = new THREE.Mesh(new THREE.CylinderGeometry(0.055, 0.055, 0.24, 8), mat);
        leg.position.set(lx, 0.12, lz);
        pet.add(leg);
      });

      return pet;
    }

    const dog = createCutePet(0xd4a373, false);
    dog.position.set(1.2, 0, 12.6);
    scene.add(dog);

    /* ============================================================
       8. 街道上的可愛小人（遛貓狗、推嬰兒車、買東西、背書包小學生、騎腳踏車、開車）
       ============================================================ */
    const npcs = [];

    function createLittlePerson(shirtColor, pantsColor, hatColor = null, hasBackpack = false, scale = 1) {
      const person = new THREE.Group();
      person.scale.setScalar(scale);

      const body = new THREE.Mesh(
        new THREE.BoxGeometry(0.68, 0.82, 0.4),
        new THREE.MeshStandardMaterial({ color: shirtColor })
      );
      body.position.y = 0.98;
      body.castShadow = true;
      person.add(body);

      const head = new THREE.Mesh(
        new THREE.SphereGeometry(0.32, 14, 14),
        new THREE.MeshStandardMaterial({ color: 0xffd6ba })
      );
      head.position.y = 1.7;
      head.castShadow = true;
      person.add(head);

      if (hatColor) {
        const cap = new THREE.Mesh(
          new THREE.CylinderGeometry(0.33, 0.33, 0.18, 14),
          new THREE.MeshStandardMaterial({ color: hatColor })
        );
        cap.position.y = 1.92;
        person.add(cap);
      }

      if (hasBackpack) {
        const bag = new THREE.Mesh(
          new THREE.BoxGeometry(0.5, 0.56, 0.26),
          new THREE.MeshStandardMaterial({ color: 0xe63946 })
        );
        bag.position.set(0, 1.02, 0.32);
        bag.castShadow = true;
        person.add(bag);
      }

      const armMat = new THREE.MeshStandardMaterial({ color: shirtColor });
      const lArmP = new THREE.Group();
      lArmP.position.set(-0.44, 1.32, 0);
      const lArm = new THREE.Mesh(new THREE.CylinderGeometry(0.09, 0.08, 0.62, 8), armMat);
      lArm.position.y = -0.3;
      lArmP.add(lArm);
      person.add(lArmP);

      const rArmP = new THREE.Group();
      rArmP.position.set(0.44, 1.32, 0);
      const rArm = new THREE.Mesh(new THREE.CylinderGeometry(0.09, 0.08, 0.62, 8), armMat);
      rArm.position.y = -0.3;
      rArmP.add(rArm);
      person.add(rArmP);

      const legMat = new THREE.MeshStandardMaterial({ color: pantsColor });
      const lLegP = new THREE.Group();
      lLegP.position.set(-0.18, 0.56, 0);
      const lLeg = new THREE.Mesh(new THREE.CylinderGeometry(0.11, 0.1, 0.54, 8), legMat);
      lLeg.position.y = -0.27;
      lLegP.add(lLeg);
      person.add(lLegP);

      const rLegP = new THREE.Group();
      rLegP.position.set(0.18, 0.56, 0);
      const rLeg = new THREE.Mesh(new THREE.CylinderGeometry(0.11, 0.1, 0.54, 8), legMat);
      rLeg.position.y = -0.27;
      rLegP.add(rLeg);
      person.add(rLegP);

      return { person, lArmP, rArmP, lLegP, rLegP };
    }

    function createStroller() {
      const stroller = new THREE.Group();
      const basket = new THREE.Mesh(
        new THREE.BoxGeometry(0.65, 0.42, 0.85),
        new THREE.MeshStandardMaterial({ color: 0xff9ebb })
      );
      basket.position.y = 0.55;
      basket.castShadow = true;
      stroller.add(basket);

      const hood = new THREE.Mesh(
        new THREE.SphereGeometry(0.34, 12, 10, 0, Math.PI * 2, 0, Math.PI / 2),
        new THREE.MeshStandardMaterial({ color: 0xff70a6 })
      );
      hood.position.set(0, 0.72, -0.15);
      stroller.add(hood);

      const babyHead = new THREE.Mesh(
        new THREE.SphereGeometry(0.16, 10, 10),
        new THREE.MeshStandardMaterial({ color: 0xffdec7 })
      );
      babyHead.position.set(0, 0.76, 0.12);
      stroller.add(babyHead);

      const wheelMat = new THREE.MeshStandardMaterial({ color: 0x222222 });
      [[-0.32, -0.32], [0.32, -0.32], [-0.32, 0.32], [0.32, 0.32]].forEach(([wx, wz]) => {
        const wheel = new THREE.Mesh(new THREE.CylinderGeometry(0.12, 0.12, 0.08, 10), wheelMat);
        wheel.rotation.z = Math.PI / 2;
        wheel.position.set(wx, 0.12, wz);
        stroller.add(wheel);
      });

      return stroller;
    }

    function createBicycle() {
      const bike = new THREE.Group();
      const frameMat = new THREE.MeshStandardMaterial({ color: 0xff595e });
      const wheelMat = new THREE.MeshStandardMaterial({ color: 0x222222 });

      [-0.58, 0.58].forEach((wz) => {
        const tire = new THREE.Mesh(new THREE.TorusGeometry(0.36, 0.05, 8, 18), wheelMat);
        tire.position.set(0, 0.36, wz);
        bike.add(tire);
      });

      const bar = new THREE.Mesh(new THREE.BoxGeometry(0.1, 0.1, 1.15), frameMat);
      bar.position.set(0, 0.65, 0);
      bar.rotation.x = 0.25;
      bike.add(bar);

      const handle = new THREE.Mesh(new THREE.BoxGeometry(0.55, 0.06, 0.06), frameMat);
      handle.position.set(0, 0.96, -0.45);
      bike.add(handle);

      return bike;
    }

    function createCar(bodyColor, roofColor) {
      const car = new THREE.Group();

      const chassis = new THREE.Mesh(
        new THREE.BoxGeometry(1.55, 0.58, 2.8),
        new THREE.MeshStandardMaterial({ color: bodyColor, roughness: 0.4 })
      );
      chassis.position.y = 0.52;
      chassis.castShadow = true;
      car.add(chassis);

      const cabin = new THREE.Mesh(
        new THREE.BoxGeometry(1.32, 0.52, 1.45),
        new THREE.MeshStandardMaterial({ color: roofColor, roughness: 0.35 })
      );
      cabin.position.set(0, 1.04, 0.1);
      cabin.castShadow = true;
      car.add(cabin);

      const nose = new THREE.Mesh(
        new THREE.SphereGeometry(0.14, 10, 10),
        new THREE.MeshStandardMaterial({ color: 0xff2e63, emissive: 0xff2e63, emissiveIntensity: 0.45 })
      );
      nose.position.set(0, 0.56, -1.44);
      car.add(nose);

      const tireMat = new THREE.MeshStandardMaterial({ color: 0x222222 });
      [[-0.8, -0.9], [0.8, -0.9], [-0.8, 0.9], [0.8, 0.9]].forEach(([wx, wz]) => {
        const wheel = new THREE.Mesh(new THREE.CylinderGeometry(0.3, 0.3, 0.22, 14), tireMat);
        wheel.rotation.z = Math.PI / 2;
        wheel.position.set(wx, 0.3, wz);
        car.add(wheel);
      });

      return car;
    }

    const walkerDog = createLittlePerson(0x4ea8de, 0x2b2d42, 0xffca3a);
    const petDogNpc = createCutePet(0xbc6c25, false);
    scene.add(walkerDog.person);
    scene.add(petDogNpc);
    npcs.push({
      type: 'walk-pet',
      rig: walkerDog,
      pet: petDogNpc,
      axis: 'x',
      min: -14,
      max: 14,
      pos: -10,
      z: 2.3,
      dir: 1,
      speed: 2.1,
      phase: 0
    });

    const walkerCat = createLittlePerson(0xff8fab, 0x3d405b, 0x8ac926);
    const petCatNpc = createCutePet(0x8d99ae, true);
    scene.add(walkerCat.person);
    scene.add(petCatNpc);
    npcs.push({
      type: 'walk-pet',
      rig: walkerCat,
      pet: petCatNpc,
      axis: 'z',
      min: -14,
      max: 14,
      pos: 8,
      x: -2.3,
      dir: -1,
      speed: 1.9,
      phase: 1.5
    });

    const parentRig = createLittlePerson(0xf4a261, 0x457b9d, 0xffffff);
    const stroller = createStroller();
    scene.add(parentRig.person);
    scene.add(stroller);
    npcs.push({
      type: 'stroller',
      rig: parentRig,
      stroller,
      axis: 'x',
      min: -13,
      max: 13,
      pos: 4,
      z: -2.3,
      dir: -1,
      speed: 1.6,
      phase: 2.4
    });

    const shopper1 = createLittlePerson(0xb5179e, 0x22223b, 0xf72585);
    const bag1 = new THREE.Mesh(
      new THREE.BoxGeometry(0.32, 0.36, 0.22),
      new THREE.MeshStandardMaterial({ color: 0xffe066 })
    );
    bag1.position.set(0, -0.58, -0.1);
    shopper1.rArmP.add(bag1);
    scene.add(shopper1.person);
    npcs.push({
      type: 'shopper',
      rig: shopper1,
      axis: 'x',
      min: -14,
      max: -5,
      pos: -9,
      z: -4.8,
      dir: 1,
      speed: 1.5,
      phase: 0.8
    });

    const student1 = createLittlePerson(0xffbe0b, 0x3a86ff, 0xffbe0b, true, 0.85);
    scene.add(student1.person);
    npcs.push({
      type: 'walker',
      rig: student1,
      axis: 'z',
      min: 4.5,
      max: 13.5,
      pos: 12.5,
      x: -1.4,
      dir: -1,
      speed: 2.0,
      phase: 0.4
    });

    const student2 = createLittlePerson(0xff595e, 0x2b2d42, 0xff595e, true, 0.85);
    scene.add(student2.person);
    npcs.push({
      type: 'walker',
      rig: student2,
      axis: 'x',
      min: -11,
      max: -2.5,
      pos: -4.5,
      z: 11.2,
      dir: -1,
      speed: 1.8,
      phase: 1.9
    });

    const cyclistGroup = new THREE.Group();
    const cyclistRig = createLittlePerson(0x3a86ff, 0x1d3557, 0xffbe0b);
    const bike = createBicycle();
    cyclistRig.person.position.set(0, 0.22, 0.12);
    cyclistRig.lArmP.rotation.x = -0.7;
    cyclistRig.rArmP.rotation.x = -0.7;
    cyclistGroup.add(bike);
    cyclistGroup.add(cyclistRig.person);
    scene.add(cyclistGroup);
    npcs.push({
      type: 'cyclist',
      group: cyclistGroup,
      axis: 'z',
      min: -16,
      max: 16,
      pos: -12,
      x: 1.2,
      dir: 1,
      speed: 4.3,
      phase: 0
    });

    const carGroup = createCar(0x2ec4b6, 0xffffff);
    const driverRig = createLittlePerson(0xe71d36, 0x1d3557, 0xffd166, false, 0.8);
    driverRig.person.position.set(0, 0.75, 0.1);
    driverRig.lArmP.rotation.x = -0.65;
    driverRig.rArmP.rotation.x = -0.65;
    carGroup.add(driverRig.person);
    scene.add(carGroup);
    npcs.push({
      type: 'car',
      group: carGroup,
      axis: 'x',
      min: -16.5,
      max: 16.5,
      pos: -14,
      z: 1.4,
      dir: 1,
      speed: 5.2,
      phase: 0
    });

    /* ============================================================
       9. 操作狀態、鍵盤、手機觸控與滑鼠點擊地面行走
       ============================================================ */
    const keys = { up: false, down: false, left: false, right: false };
    let clickTarget = null;

    const promptEl = document.getElementById('prompt-text');
    const clearBannerEl = document.getElementById('clear-banner');
    const fadeOverlay = document.getElementById('fade-overlay');
    const gameIframe = document.getElementById('game-iframe');

    let mode = 'roam';
    let activeShop = null;
    let nearbyShop = null;
    let animTimer = 0;
    let walkPhase = 0;

    function canStandAt(x, z) {
      const margin = 0.7;
      if (Math.abs(x) > TOWN_HALF - margin || Math.abs(z) > TOWN_HALF - margin) {
        return false;
      }
      for (const c of colliders) {
        if (x > c.minX - margin && x < c.maxX + margin &&
            z > c.minZ - margin && z < c.maxZ + margin) {
          return false;
        }
      }
      return true;
    }

    window.addEventListener('keydown', (e) => {
      if (mode !== 'roam') return;
      const k = e.key.toLowerCase();
      if (k === 'arrowup' || k === 'w') { keys.up = true; clickTarget = null; }
      if (k === 'arrowdown' || k === 's') { keys.down = true; clickTarget = null; }
      if (k === 'arrowleft' || k === 'a') { keys.left = true; clickTarget = null; }
      if (k === 'arrowright' || k === 'd') { keys.right = true; clickTarget = null; }
      if (k === 'e' && nearbyShop) {
        startEnterShop(nearbyShop);
      }
    });

    window.addEventListener('keyup', (e) => {
      const k = e.key.toLowerCase();
      if (k === 'arrowup' || k === 'w') keys.up = false;
      if (k === 'arrowdown' || k === 's') keys.down = false;
      if (k === 'arrowleft' || k === 'a') keys.left = false;
      if (k === 'arrowright' || k === 'd') keys.right = false;
    });

    function bindHoldButton(id, keyName) {
      const btn = document.getElementById(id);
      const start = (ev) => {
        ev.preventDefault();
        keys[keyName] = true;
        clickTarget = null;
        btn.classList.add('pressed');
      };
      const end = (ev) => {
        ev.preventDefault();
        keys[keyName] = false;
        btn.classList.remove('pressed');
      };
      btn.addEventListener('pointerdown', start);
      btn.addEventListener('pointerup', end);
      btn.addEventListener('pointerleave', end);
      btn.addEventListener('pointercancel', end);
    }
    bindHoldButton('btn-up', 'up');
    bindHoldButton('btn-down', 'down');
    bindHoldButton('btn-left', 'left');
    bindHoldButton('btn-right', 'right');

    document.getElementById('btn-action').addEventListener('pointerdown', (e) => {
      e.preventDefault();
      if (mode === 'roam' && nearbyShop) {
        startEnterShop(nearbyShop);
      }
    });

    const raycaster = new THREE.Raycaster();
    const pointer = new THREE.Vector2();
    canvas.addEventListener('pointerdown', (e) => {
      if (mode !== 'roam' || e.target !== canvas) return;
      pointer.x = (e.clientX / window.innerWidth) * 2 - 1;
      pointer.y = -(e.clientY / window.innerHeight) * 2 + 1;
      raycaster.setFromCamera(pointer, camera);
      const hits = raycaster.intersectObject(ground);
      if (hits.length > 0) {
        clickTarget = { x: hits[0].point.x, z: hits[0].point.z };
      }
    });

    /* ============================================================
       10. 進店、顯示 iframe 遊戲、以及接收 postMessage 回小鎮
       ============================================================ */
    function startEnterShop(shop) {
      activeShop = shop;
      mode = 'entering';
      animTimer = 0;
      clickTarget = null;
      promptEl.classList.remove('show');
    }

    function openShopGame(shop) {
      mode = 'in-game';
      gameIframe.src = shop.targetUrl;
      gameIframe.style.display = 'block';
      gameIframe.onload = () => {
        gameIframe.focus();
        try {
          gameIframe.contentWindow.focus();
        } catch (_) {}
      };
    }

    function showBanner(text) {
      clearBannerEl.textContent = text;
      clearBannerEl.classList.add('show');
      setTimeout(() => clearBannerEl.classList.remove('show'), 4500);
    }

    window.addEventListener('message', (event) => {
      const data = event.data;
      if (!data || typeof data !== 'object') return;

      if (data.type === 'game-cleared') {
        const score = data.score ?? 0;
        exitShopWithCelebration(`闖關完成！得分 ${score} / 3`);
      } else if (data.type === 'math-cleared') {
        const score = data.score ?? 0;
        const total = data.total ?? 5;
        exitShopWithCelebration(`書店答題完成！得分 ${score} / ${total}`);
      } else if (data.type === 'bakery-cleared') {
        const score = data.score ?? 0;
        const total = data.total ?? 5;
        exitShopWithCelebration(`麵包店算帳完成！得分 ${score} / ${total}`);
      } else if (data.type === 'cinema-cleared') {
        const score = data.score ?? 0;
        const total = data.total ?? 5;
        exitShopWithCelebration(`電影院答題完成！得分 ${score} / ${total}`);
      } else if (data.type === 'drink-cleared') {
        const score = data.score ?? 0;
        const total = data.total ?? 5;
        exitShopWithCelebration(`飲料店答題完成！得分 ${score} / ${total}`);
      }
    });

    function exitShopWithCelebration(message) {
      gameIframe.style.display = 'none';
      gameIframe.src = 'about:blank';
      fadeOverlay.classList.remove('active');

      if (activeShop) {
        hero.position.set(activeShop.doorWorldX, 0, activeShop.doorWorldZ + 0.1);
        hero.rotation.y = Math.PI;
        activeShop.doorAngle = -Math.PI * 0.58;
      }

      mode = 'exiting';
      animTimer = 0;
      showBanner(message);
    }

    /* ============================================================
       11. 主動畫迴圈
       ============================================================ */
    const clock = new THREE.Clock();

    function updateNPCs(dt) {
      for (const npc of npcs) {
        npc.pos += npc.dir * npc.speed * dt;
        if (npc.pos > npc.max) {
          npc.pos = npc.max;
          npc.dir = -1;
        } else if (npc.pos < npc.min) {
          npc.pos = npc.min;
          npc.dir = 1;
        }

        npc.phase += dt * (npc.type === 'cyclist' ? 6 : 10);
        const swing = Math.sin(npc.phase) * 0.55;

        if (npc.type === 'cyclist' || npc.type === 'car') {
          const rotY = npc.axis === 'x'
            ? (npc.dir > 0 ? -Math.PI / 2 : Math.PI / 2)
            : (npc.dir > 0 ? Math.PI : 0);
          npc.group.rotation.y = rotY;
          if (npc.axis === 'x') {
            npc.group.position.set(npc.pos, 0, npc.z);
          } else {
            npc.group.position.set(npc.x, 0, npc.pos);
          }
          continue;
        }

        const person = npc.rig.person;
        const rotY = npc.axis === 'x'
          ? (npc.dir > 0 ? -Math.PI / 2 : Math.PI / 2)
          : (npc.dir > 0 ? Math.PI : 0);
        person.rotation.y = rotY;

        if (npc.axis === 'x') {
          person.position.set(npc.pos, 0, npc.z);
        } else {
          person.position.set(npc.x, 0, npc.pos);
        }

        npc.rig.lArmP.rotation.x = swing;
        npc.rig.rArmP.rotation.x = -swing;
        npc.rig.lLegP.rotation.x = -swing;
        npc.rig.rLegP.rotation.x = swing;

        if (npc.type === 'walk-pet' && npc.pet) {
          const lead = npc.dir * 1.15;
          if (npc.axis === 'x') {
            npc.pet.position.set(npc.pos + lead, 0, npc.z + 0.25);
          } else {
            npc.pet.position.set(npc.x + 0.25, 0, npc.pos + lead);
          }
          npc.pet.rotation.y = rotY;
        } else if (npc.type === 'stroller' && npc.stroller) {
          const pushDist = npc.dir * 1.05;
          if (npc.axis === 'x') {
            npc.stroller.position.set(npc.pos + pushDist, 0, npc.z);
          } else {
            npc.stroller.position.set(npc.x, 0, npc.pos + pushDist);
          }
          npc.stroller.rotation.y = rotY;
        }
      }
    }

    function animate() {
      requestAnimationFrame(animate);
      const dt = Math.min(clock.getDelta(), 0.05);
      const elapsed = clock.elapsedTime;

      christmasBulbs.forEach((b) => {
        b.mesh.emissiveIntensity = 0.75 + Math.sin(elapsed * 3.5 + b.phase) * 0.45;
      });

      updateNPCs(dt);

      if (mode === 'roam') {
        let isMoving = false;
        const moveSpeed = 6.2;
        const turnSpeed = 2.6;

        if (keys.left) hero.rotation.y += turnSpeed * dt;
        if (keys.right) hero.rotation.y -= turnSpeed * dt;

        let forwardInput = 0;
        if (keys.up) forwardInput += 1;
        if (keys.down) forwardInput -= 1;

        if (forwardInput !== 0) {
          const dirX = -Math.sin(hero.rotation.y);
          const dirZ = -Math.cos(hero.rotation.y);
          const nextX = hero.position.x + dirX * forwardInput * moveSpeed * dt;
          const nextZ = hero.position.z + dirZ * forwardInput * moveSpeed * dt;
          if (canStandAt(nextX, hero.position.z)) hero.position.x = nextX;
          if (canStandAt(hero.position.x, nextZ)) hero.position.z = nextZ;
          isMoving = true;
        } else if (clickTarget) {
          const dx = clickTarget.x - hero.position.x;
          const dz = clickTarget.z - hero.position.z;
          const dist = Math.hypot(dx, dz);
          if (dist < 0.25) {
            clickTarget = null;
          } else {
            hero.rotation.y = Math.atan2(-dx, -dz);
            const nextX = hero.position.x + (dx / dist) * moveSpeed * dt;
            const nextZ = hero.position.z + (dz / dist) * moveSpeed * dt;
            if (canStandAt(nextX, nextZ)) {
              hero.position.x = nextX;
              hero.position.z = nextZ;
              isMoving = true;
            } else {
              clickTarget = null;
            }
          }
        }

        if (isMoving) {
          walkPhase += dt * 11;
          const swing = Math.sin(walkPhase) * 0.65;
          leftArmPivot.rotation.x = swing;
          rightArmPivot.rotation.x = -swing;
          leftLegPivot.rotation.x = -swing;
          rightLegPivot.rotation.x = swing;
        } else {
          leftArmPivot.rotation.x *= 0.85;
          rightArmPivot.rotation.x *= 0.85;
          leftLegPivot.rotation.x *= 0.85;
          rightLegPivot.rotation.x *= 0.85;
        }

        nearbyShop = null;
        for (const s of interactiveShops) {
          const d = Math.hypot(hero.position.x - s.doorWorldX, hero.position.z - s.doorWorldZ);
          if (d <= 2.3) {
            nearbyShop = s;
            break;
          }
        }
        if (nearbyShop) {
          promptEl.textContent = `${nearbyShop.hintText}（手機可按右下 E）`;
          promptEl.classList.add('show');
        } else {
          promptEl.classList.remove('show');
        }

        for (const s of interactiveShops) {
          s.doorAngle += (0 - s.doorAngle) * 0.1;
          s.doorPivot.rotation.y = s.doorAngle;
        }
      } else if (mode === 'entering' && activeShop) {
        animTimer += dt;
        activeShop.doorAngle += (-Math.PI * 0.58 - activeShop.doorAngle) * 0.12;
        activeShop.doorPivot.rotation.y = activeShop.doorAngle;

        if (animTimer > 0.35) {
          hero.position.x += (activeShop.doorWorldX - hero.position.x) * 0.12;
          hero.position.z += (activeShop.insideZ - hero.position.z) * 0.12;
          hero.rotation.y = 0;
          walkPhase += dt * 10;
          leftLegPivot.rotation.x = Math.sin(walkPhase) * 0.6;
          rightLegPivot.rotation.x = -Math.sin(walkPhase) * 0.6;
        }
        if (animTimer > 1.05) {
          fadeOverlay.classList.add('active');
        }
        if (animTimer > 1.65) {
          openShopGame(activeShop);
        }
      } else if (mode === 'exiting' && activeShop) {
        animTimer += dt;
        if (animTimer < 0.7) {
          hero.position.z += 4.0 * dt;
          walkPhase += dt * 14;
          leftLegPivot.rotation.x = Math.sin(walkPhase) * 0.7;
          rightLegPivot.rotation.x = -Math.sin(walkPhase) * 0.7;
        }
        if (animTimer >= 0.7 && animTimer < 1.55) {
          const jumpT = (animTimer - 0.7) / 0.85;
          hero.position.y = Math.sin(jumpT * Math.PI) * 1.4;
          leftArmPivot.rotation.x = Math.PI;
          rightArmPivot.rotation.x = Math.PI;
        } else if (animTimer >= 1.55) {
          hero.position.y = 0;
          leftArmPivot.rotation.x = 0;
          rightArmPivot.rotation.x = 0;
          activeShop.doorAngle += (0 - activeShop.doorAngle) * 0.12;
          activeShop.doorPivot.rotation.y = activeShop.doorAngle;
        }
        if (animTimer > 2.2) {
          activeShop = null;
          mode = 'roam';
        }
      }

      const dogTargetX = hero.position.x + Math.cos(hero.rotation.y) * 1.25;
      const dogTargetZ = hero.position.z - Math.sin(hero.rotation.y) * 1.25;
      dog.position.x += (dogTargetX - dog.position.x) * 0.08;
      dog.position.z += (dogTargetZ - dog.position.z) * 0.08;
      dog.lookAt(hero.position.x, 0, hero.position.z);
      dog.rotation.y += Math.PI;

      const camOffset = new THREE.Vector3(0, 5.8, 8.8);
      camOffset.applyAxisAngle(new THREE.Vector3(0, 1, 0), hero.rotation.y);
      const desiredCamPos = hero.position.clone().add(camOffset);
      camera.position.lerp(desiredCamPos, 0.1);
      camera.lookAt(hero.position.x, hero.position.y + 1.5, hero.position.z);

      renderer.render(scene, camera);
    }

    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });

    animate();
  </script>
</body>
</html>
```
:::
::::

![貼圖_1]()

---


## 作業檢核清單

> 完成 2 / 8 項（打包時間：2026/12/17 16:03:13）

- [x] 有詢問 AI 的筆記紀錄（1 段）
- [x] 驗收條件全部通過（5 / 5）
- [ ] 筆記有網頁截圖（0 張）
- [ ] 反思三題都寫了（0 / 3）
- [ ] GitHub Pages 網址打得開，電腦和手機都能玩　*自行勾選*
- [ ] 程式每一段都有中文註解　*自行勾選*
- [ ] 筆記裡有每一次詢問 AI 的提示和截圖　*自行勾選*
- [ ] 繳交資料夾已上傳到學校作業區　*自行勾選*
