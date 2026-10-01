<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>検定クイズ - 画面設計プロトタイプ</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
      background-color: #0f172a;
      color: #f8fafc;
      display: flex;
      justify-content: center;
      padding: 20px;
      min-height: 100vh;
    }
    .app-container {
      width: 100%;
      max-width: 600px;
      background-color: #1e293b;
      border-radius: 16px;
      padding: 24px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.5);
      align-self: flex-start;
    }
    .hidden {
      display: none !important;
    }
    
    /* ボタン基本スタイル */
    .btn {
      width: 100%;
      padding: 14px;
      border-radius: 8px;
      border: none;
      font-weight: bold;
      font-size: 16px;
      cursor: pointer;
      transition: all 0.2s;
      margin-top: 16px;
    }
    .btn-primary {
      background-color: #3b82f6;
      color: white;
    }
    .btn-primary:hover {
      background-color: #2563eb;
    }
    .btn-disabled {
      background-color: #475569;
      color: #94a3b8;
      cursor: not-allowed;
    }
    
    /* トップ画面 */
    .title {
      font-size: 24px;
      margin-bottom: 16px;
      text-align: center;
      color: #60a5fa;
    }
    .info-card {
      background: #334155;
      padding: 16px;
      border-radius: 8px;
      margin-bottom: 20px;
    }
    .info-card li {
      margin-left: 20px;
      margin-bottom: 8px;
    }

    /* プログレスバー */
    .progress-wrapper {
      margin-bottom: 20px;
    }
    .progress-text {
      display: flex;
      justify-content: space-between;
      font-size: 14px;
      color: #94a3b8;
      margin-bottom: 6px;
    }
    .bar-bg {
      background: #334155;
      height: 8px;
      border-radius: 4px;
      overflow: hidden;
    }
    .bar-fill {
      background: #3b82f6;
      height: 100%;
      width: 0%;
      transition: width 0.3s;
    }

    /* 問題・選択肢 */
    .question-text {
      font-size: 18px;
      font-weight: bold;
      margin-bottom: 20px;
      line-height: 1.5;
    }
    .options {
      display: flex;
      flex-direction: column;
      gap: 12px;
    }
    .option-btn {
      background: #334155;
      border: 2px solid transparent;
      color: #f8fafc;
      padding: 14px;
      border-radius: 8px;
      text-align: left;
      font-size: 15px;
      cursor: pointer;
      transition: all 0.2s;
    }
    .option-btn:hover:not(.disabled) {
      border-color: #60a5fa;
    }
    .option-btn.selected {
      border-color: #3b82f6;
      background: #1e3a8a;
    }
    .option-btn.correct {
      border-color: #22c55e;
      background: #14532d;
    }
    .option-btn.wrong {
      border-color: #ef4444;
      background: #7f1d1d;
    }

    /* 解説エリア */
    .feedback-box {
      margin-top: 20px;
      padding: 16px;
      border-radius: 8px;
      animation: fadeIn 0.3s;
    }
    .feedback-box.correct-bg {
      background: #14532d;
      border: 1px solid #22c55e;
    }
    .feedback-box.wrong-bg {
      background: #7f1d1d;
      border: 1px solid #ef4444;
    }
    .feedback-title {
      font-weight: bold;
      font-size: 18px;
      margin-bottom: 8px;
    }
    .explanation {
      font-size: 14px;
      line-height: 1.6;
      color: #e2e8f0;
    }

    /* 結果画面 */
    .score-badge {
      text-align: center;
      padding: 20px;
      background: #334155;
      border-radius: 8px;
      margin-bottom: 20px;
    }
    .score-num {
      font-size: 36px;
      font-weight: bold;
      color: #60a5fa;
      margin: 10px 0;
    }
    
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(10px); }
      to { opacity: 1; transform: translateY(0); }
    }
  </style>
</head>
<body>

<div class="app-container">
  <!-- SCR-01: トップ画面 -->
  <div id="screen-top">
    <h1 class="title">Webデザイン基礎検定</h1>
    <div class="info-card">
      <p><strong>■ 検定概要</strong></p>
      <ul>
        <li>問題数：全3問</li>
        <li>合格ライン：60点以上</li>
        <li>選択肢は何度でも変更可能です</li>
      </ul>
    </div>
    <button class="btn btn-primary" onclick="startQuiz()">検定を開始する</button>
  </div>

  <!-- SCR-02: 解答画面 -->
  <div id="screen-quiz" class="hidden">
    <div class="progress-wrapper">
      <div class="progress-text">
        <span id="q-number">第 1 問 / 全 3 問</span>
        <span id="q-score-live">得点: 0</span>
      </div>
      <div class="bar-bg"><div id="progress-bar" class="bar-fill"></div></div>
    </div>

    <div id="question-text" class="question-text">問題文がここに入ります</div>
    <div id="options-container" class="options"></div>

    <!-- 解説・判定表示領域 -->
    <div id="feedback-area" class="feedback-box hidden">
      <div id="feedback-title" class="feedback-title"></div>
      <div id="explanation-text" class="explanation"></div>
    </div>

    <!-- アクションボタン -->
    <button id="action-btn" class="btn btn-disabled" disabled onclick="handleAction()">解答する</button>
  </div>

  <!-- SCR-03: 結果画面 -->
  <div id="screen-result" class="hidden">
    <h1 class="title">検定結果</h1>
    <div class="score-badge">
      <div id="result-status" style="font-size: 20px; font-weight: bold;"></div>
      <div id="result-score" class="score-num">0点</div>
      <p id="result-detail" style="color: #94a3b8;"></p>
    </div>
    <button class="btn btn-primary" onclick="restartQuiz()">もう一度挑戦する</button>
  </div>
</div>

<script>
  // クイズデータ
  const quizData = [
    {
      id: 1,
      question: "UIデザインにおける「近接の原則」の説明として正しいものはどれか？",
      options: [
        "関連する要素同士を近くに配置しグループ化する",
        "重要なボタンにだけ濃い色を使用する",
        "フォントのサイズを画面全体で統一する",
        "背景色と文字色のコントラストを大きくする"
      ],
      answer: 0,
      explanation: "近接の原則は、視覚的に関連する要素を近づけることでユーザーに正しい情報を伝えるデザインの基本原則です。"
    },
    {
      id: 2,
      question: "Webサイトでユーザーに特定の行動（購入や登録など）を促すUI要素を何と呼ぶか？",
      options: [
        "SEO (Search Engine Optimization)",
        "CTA (Call to Action)",
        "KPI (Key Performance Indicator)",
        "API (Application Programming Interface)"
      ],
      answer: 1,
      explanation: "CTA（Call to Action）は「行動喚起」を意味し、主に購入ボタンや会員登録ボタンなどを指します。"
    },
    {
      id: 3,
      question: "色覚のバリアフリーに配慮し、誰もが見やすい配色設計を行うことを何と呼ぶか？",
      options: [
        "レスポンシブデザイン",
        "カラーユニバーサルデザイン",
        "フラットデザイン",
        "マテリアルデザイン"
      ],
      answer: 1,
      explanation: "カラーユニバーサルデザインは、多様な色弱者に配慮し、正確に情報が伝わるよう配色を選択・設計することです。"
    }
  ];

  let currentIndex = 0;
  let selectedOption = null;
  let isAnswered = false;
  let score = 0;

  function showScreen(screenId) {
    document.getElementById('screen-top').classList.add('hidden');
    document.getElementById('screen-quiz').classList.add('hidden');
    document.getElementById('screen-result').classList.add('hidden');
    document.getElementById(screenId).classList.remove('hidden');
  }

  function startQuiz() {
    currentIndex = 0;
    score = 0;
    showScreen('screen-quiz');
    loadQuestion();
  }

  function loadQuestion() {
    const q = quizData[currentIndex];
    selectedOption = null;
    isAnswered = false;

    // 進捗更新
    document.getElementById('q-number').innerText = `第 ${currentIndex + 1} 問 / 全 ${quizData.length} 問`;
    document.getElementById('progress-bar').style.width = `${((currentIndex + 1) / quizData.length) * 100}%`;
    document.getElementById('q-score-live').innerText = `得点: ${Math.round(score)}`;

    // UI初期化
    document.getElementById('question-text').innerText = `Q${currentIndex + 1}. ${q.question}`;
    document.getElementById('feedback-area').classList.add('hidden');
    
    const btn = document.getElementById('action-btn');
    btn.innerText = "解答する";
    btn.className = "btn btn-disabled";
    btn.disabled = true;

    // 選択肢描画
    const container = document.getElementById('options-container');
    container.innerHTML = '';
    q.options.forEach((opt, idx) => {
      const optBtn = document.createElement('button');
      optBtn.className = 'option-btn';
      optBtn.innerText = `${idx + 1}. ${opt}`;
      optBtn.onclick = () => selectOption(idx);
      container.appendChild(optBtn);
    });
  }

  function selectOption(index) {
    if (isAnswered) return; // 解答後は選択不可

    selectedOption = index;
    const buttons = document.querySelectorAll('.option-btn');
    buttons.forEach((btn, idx) => {
      if (idx === index) {
        btn.classList.add('selected');
      } else {
        btn.classList.remove('selected');
      }
    });

    // 「解答する」ボタンを活性化
    const actionBtn = document.getElementById('action-btn');
    actionBtn.className = "btn btn-primary";
    actionBtn.disabled = false;
  }

  function handleAction() {
    if (!isAnswered) {
      // 「解答する」を押した時の処理
      checkAnswer();
    } else {
      // 「次の問題へ」を押した時の処理
      currentIndex++;
      if (currentIndex < quizData.length) {
        loadQuestion();
      } else {
        showResult();
      }
    }
  }

  function checkAnswer() {
    isAnswered = true;
    const q = quizData[currentIndex];
    const isCorrect = selectedOption === q.answer;

    if (isCorrect) score += (100 / quizData.length);

    const buttons = document.querySelectorAll('.option-btn');
    buttons.forEach((btn, idx) => {
      btn.style.cursor = 'default';
      if (idx === q.answer) {
        btn.classList.add('correct');
      } else if (idx === selectedOption) {
        btn.classList.add('wrong');
      }
    });

    // フィードバック表示
    const feedbackBox = document.getElementById('feedback-area');
    const feedbackTitle = document.getElementById('feedback-title');
    const explanationText = document.getElementById('explanation-text');

    feedbackBox.classList.remove('hidden', 'correct-bg', 'wrong-bg');
    if (isCorrect) {
      feedbackBox.classList.add('correct-bg');
      feedbackTitle.innerText = "正解！";
    } else {
      feedbackBox.classList.add('wrong-bg');
      feedbackTitle.innerText = `不正解... (正解: ${q.answer + 1})`;
    }
    explanationText.innerText = q.explanation;

    // ボタンのテキスト切り替え
    const actionBtn = document.getElementById('action-btn');
    if (currentIndex < quizData.length - 1) {
      actionBtn.innerText = "次の問題へ ＞";
    } else {
      actionBtn.innerText = "結果を見る ＞";
    }
  }

  function showResult() {
    showScreen('screen-result');
    const finalScore = Math.round(score);
    document.getElementById('result-score').innerText = `${finalScore}点`;
    
    const status = document.getElementById('result-status');
    if (finalScore >= 60) {
      status.innerText = "【 合 格 】";
      status.style.color = "#22c55e";
    } else {
      status.innerText = "【 不合格 】";
      status.style.color = "#ef4444";
    }
    document.getElementById('result-detail').innerText = `全${quizData.length}問の解答が完了しました`;
  }

  function restartQuiz() {
    startQuiz();
  }
</script>
</body>
</html>
