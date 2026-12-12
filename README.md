<!DOCTYPE html>
<html lang="my">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>သူငယ်ချင်းကိုချစ်မိရင် ..</title>
  <style>
    * {
      box-sizing: border-box;
      user-select: none;
    }
    body {
      margin: 0;
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 16px;
      font-family: system-ui, -apple-system, sans-serif;
      background: linear-gradient(135deg, #ff9a9e 0%, #fad0c4 50%, #ff5e99 100%);
      overflow-x: hidden;
    }
    .top-banner {
      position: fixed;
      top: 24px;
      left: 50%;
      transform: translateX(-50%);
      background: #ffffff;
      color: #111111;
      padding: 8px 18px;
      border-radius: 14px;
      font-weight: 700;
      font-size: 1.05rem;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.14);
      z-index: 20;
      white-space: nowrap;
    }
    .card {
      position: relative;
      width: 100%;
      max-width: 360px;
      background: rgba(255, 240, 246, 0.94);
      border-radius: 22px;
      padding: 24px 20px 28px;
      text-align: center;
      box-shadow: 0 16px 40px rgba(190, 24, 93, 0.22);
      z-index: 10;
    }
    .sticker {
      width: 150px;
      height: 150px;
      object-fit: contain;
      border-radius: 16px;
      margin: 0 auto 12px;
      display: block;
    }
    .question {
      font-size: 1rem;
      font-weight: 700;
      color: #222222;
      margin: 8px 0 18px;
      line-height: 1.5;
    }
    .hint {
      font-size: 0.78rem;
      font-weight: 800;
      color: #e11d48;
      min-height: 20px;
      margin-bottom: 10px;
      letter-spacing: 0.5px;
    }
    .btn-row {
      display: flex;
      justify-content: center;
      align-items: center;
      gap: 14px;
      min-height: 50px;
      position: relative;
    }
    button {
      border: none;
      border-radius: 12px;
      padding: 11px 24px;
      font-size: 0.95rem;
      font-weight: 700;
      cursor: pointer;
      transition: transform 0.18s ease, box-shadow 0.18s ease;
    }
    button:active {
      transform: scale(0.95);
    }
    #yesBtn {
      background: #e11d48;
      color: #ffffff;
      box-shadow: 0 6px 16px rgba(225, 29, 72, 0.35);
      z-index: 12;
    }
    #noBtn {
      background: #8b5cf6;
      color: #ffffff;
      box-shadow: 0 6px 16px rgba(139, 92, 246, 0.35);
      z-index: 15;
    }
    .postcard-box {
      display: none;
      flex-direction: column;
      align-items: center;
      gap: 14px;
    }
    .open-btn {
      background: #fff1f5;
      color: #be123c;
      border: 2px solid #fda4af;
      border-radius: 999px;
      padding: 10px 20px;
      font-weight: 700;
      font-size: 0.95rem;
      box-shadow: 0 8px 20px rgba(0, 0, 0, 0.12);
    }
    .letter-card {
      display: none;
      width: 100%;
      max-width: 370px;
      background: #fff8fa;
      border-radius: 20px;
      padding: 22px 20px;
      text-align: left;
      box-shadow: 0 18px 42px rgba(136, 19, 55, 0.25);
      border: 1px solid #fecdd3;
      z-index: 15;
    }
    .letter-badge {
      display: inline-block;
      background: #e11d48;
      color: #fff;
      font-size: 0.75rem;
      font-weight: 700;
      padding: 4px 10px;
      border-radius: 8px;
      margin-bottom: 8px;
    }
    .letter-title {
      font-size: 1.2rem;
      font-weight: 800;
      color: #111827;
      margin: 4px 0 2px;
    }
    .letter-sub {
      font-size: 0.85rem;
      font-weight: 700;
      color: #e11d48;
      margin-bottom: 14px;
    }
    .letter-body p {
      font-size: 0.9rem;
      line-height: 1.75;
      color: #1f2937;
      margin: 0 0 12px;
    }
    .letter-sign {
      margin-top: 14px;
      text-align: right;
      font-size: 0.85rem;
      font-style: italic;
      color: #be123c;
      font-weight: 600;
    }
  </style>
</head>
<body>
  <div class="top-banner">သူငယ်ချင်းကိုချစ်မိရင် ..</div>

  <div class="card" id="quizCard">
    <img id="stickerImg" class="sticker" src="https://media.tenor.com/1P9w5kQ8Q6AAAAAi/mochi-peach.gif" alt="Cute sticker" />
    <div class="hint" id="hintText"></div>
    <div class="question" id="questionText">Friend Zone ကိုကျော်ဖြတ်ရအောင်လား</div>
    <div class="btn-row">
      <button id="yesBtn">Yes</button>
      <button id="noBtn">No</button>
    </div>
  </div>

  <div class="postcard-box" id="postcardBox">
    <img class="sticker" style="width:170px;height:170px;" src="https://media.tenor.com/9X7y5kQ8Q6AAAAAi/love-letter.gif" alt="Postcard" />
    <button class="open-btn" id="openLetterBtn">ePostcard For You ✨</button>
  </div>

  <div class="letter-card" id="letterCard">
    <div class="letter-badge">I Love You</div>
    <div class="letter-title">သူငယ်ချင်းကိုချစ်မိရင် ..</div>
    <div class="letter-sub">Hello.. Dear</div>
    <div class="letter-body">
      <p>
        အမှန်အတိုင်းပြောရရင် ဒီစကားတွေကို ရင်ထဲမှာ ဝှက်ထားတာ ကြာပြီ။ ဒါပေမဲ့ အချိန်က မှန်ပြီလား၊ ကိုယ့်ရဲ့ ဒီစိတ်ခံစားချက်ကြောင့် ပိုပြီး ဝေးသွားမလား၊ ပို ပျော်သွားမလားဆိုပြီး အမြဲတမ်း တွေးပြီး နောက်ဆုတ်နေမိတာပါ။
      </p>
      <p>
        သူငယ်ချင်းဆိုတဲ့စိတ်နဲ့ ဘဝမှာစိတ်ချရဆုံး ကိုယ့်ရဲ့ စစ်မှန်တဲ့မိတ်ဆွေအဖြစ် နေလို့ရပေမယ့်လည်း ဒီထက်မက ခံစားမိလို့ ကိုယ့်ရဲ့ ဘဝအစိတ်အပိုင်း တစ်ခုအဖြစ်သာ သူငယ်ချင်းကို ထားချင်တာ အမှန်ပါ။ ဖြစ်ချင်တာထက် ကိုယ် တောင်းဆိုချင်ပါတယ်။
      </p>
      <p>လက်ခံပေးပါတော့နော်</p>
    </div>
    <div class="letter-sign">With all my love .. ♥</div>
  </div>

  <script>
    const stages = [
      {
        question: "Friend Zone ကိုကျော်ဖြတ်ရအောင်လား",
        sticker: "https://media.tenor.com/1P9w5kQ8Q6AAAAAi/mochi-peach.gif",
        noTexts: ["No", "Are you sure?", "Really?", "Click Yes instead", "Yes"],
        hints: ["", "PLEASE!", "TRY AGAIN!!", "DON'T!", "TRY AGAIN!!"]
      },
      {
        question: "ဖြစ်ချင်ပါ့မလား များကြီးချစ်ပေးမယ်ပါ",
        sticker: "https://media.tenor.com/5v8w5kQ8Q6AAAAAi/cute-cat.gif",
        noTexts: ["No", "No", "No", "No"],
        hints: ["", "", "TRY AGAIN!!", "PLEASE!"]
      },
      {
        question: "သူငယ်ချင်းမဟုတ်တော့ဘူးနော် ရည်းစားဖြစ်ပြီ ..",
        sticker: "https://media.tenor.com/8x3w5kQ8Q6AAAAAi/hug-love.gif",
        noTexts: ["No", "No", "No"],
        hints: ["", "TRY AGAIN!!", ""]
      }
    ];

    let stageIndex = 0;
    let noCount = 0;

    const quizCard = document.getElementById("quizCard");
    const stickerImg = document.getElementById("stickerImg");
    const questionText = document.getElementById("questionText");
    const hintText = document.getElementById("hintText");
    const yesBtn = document.getElementById("yesBtn");
    const noBtn = document.getElementById("noBtn");
    const postcardBox = document.getElementById("postcardBox");
    const openLetterBtn = document.getElementById("openLetterBtn");
    const letterCard = document.getElementById("letterCard");

    function renderStage() {
      const current = stages[stageIndex];
      questionText.textContent = current.question;
      stickerImg.src = current.sticker;
      noCount = 0;
      hintText.textContent = "";
      noBtn.textContent = current.noTexts[0];
      noBtn.style.position = "relative";
      noBtn.style.left = "0px";
      noBtn.style.top = "0px";
      noBtn.style.background = "#8b5cf6";
      noBtn.style.color = "#ffffff";
      noBtn.style.display = "inline-block";
    }

    noBtn.addEventListener("click", () => {
      const current = stages[stageIndex];
      noCount++;

      const textIndex = Math.min(noCount, current.noTexts.length - 1);
      const nextNoLabel = current.noTexts[textIndex];
      noBtn.textContent = nextNoLabel;
      hintText.textContent = current.hints[Math.min(noCount, current.hints.length - 1)] || "";

      if (nextNoLabel === "Yes") {
        noBtn.style.background = "#e11d48";
        noBtn.style.color = "#ffffff";
        noBtn.onclick = () => yesBtn.click();
      } else {
        noBtn.style.background = "#8b5cf6";
        noBtn.style.color = "#ffffff";
        noBtn.onclick = null;
      }

      if (stageIndex === 1 && noCount >= 2) {
        noBtn.style.position = "fixed";
        const maxX = Math.max(20, window.innerWidth - 130);
        const maxY = Math.max(80, window.innerHeight - 100);
        const randX = Math.floor(Math.random() * maxX);
        const randY = Math.floor(Math.random() * maxY);
        noBtn.style.left = randX + "px";
        noBtn.style.top = randY + "px";
      }

      if (stageIndex === 2 && noCount >= 2) {
        noBtn.style.position = "fixed";
        noBtn.style.left = "58%";
        noBtn.style.top = "66%";
      }
    });

    yesBtn.addEventListener("click", () => {
      stageIndex++;
      if (stageIndex < stages.length) {
        renderStage();
      } else {
        quizCard.style.display = "none";
        noBtn.style.display = "none";
        postcardBox.style.display = "flex";
      }
    });

    openLetterBtn.addEventListener("click", () => {
      postcardBox.style.display = "none";
      letterCard.style.display = "block";
    });

    renderStage();
  </script>
</body>
</html>
