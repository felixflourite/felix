<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>灵兽系列 · 立项会问卷</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      background: #f5f3f0;
      font-family: 'Segoe UI', Roboto, 'Helvetica Neue', sans-serif;
      padding: 2rem 1rem;
      display: flex; flex-direction: column; align-items: center;
    }
    .survey-container {
      max-width: 900px; width: 100%; background: white;
      border-radius: 32px; box-shadow: 0 20px 35px rgba(0,0,0,0.08);
      padding: 2rem 2.5rem; border: 1px solid #e9e4de;
    }
    h1 {
      font-size: 2rem; font-weight: 600; color: #2e241f;
      display: flex; align-items: center; gap: 10px;
      border-bottom: 3px solid #d8b79b; padding-bottom: 1rem; margin-bottom: 1.8rem;
    }
    h1::before { content: "🐉"; font-size: 2rem; }
    .subhead {
      color: #7a6a5e; margin-bottom: 1.8rem; font-size: 0.95rem;
      display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap;
    }
    .section-title {
      font-size: 1.4rem; font-weight: 600; color: #4d3e35;
      margin: 2rem 0 1.2rem 0; background: #f0eae4;
      padding: 0.6rem 1rem; border-radius: 50px;
      display: inline-block; border-left: 6px solid #b28b6f;
    }
    .question-card {
      background: #fefcf9; border-radius: 18px; padding: 1.4rem 1.6rem;
      margin-bottom: 1.2rem; border: 1px solid #e5dbd2;
      transition: box-shadow 0.2s;
    }
    .question-card:hover { box-shadow: 0 8px 18px rgba(160,130,100,0.08); }
    .q-label {
      font-weight: 600; color: #3a2e27; font-size: 1.1rem;
      display: flex; align-items: baseline; gap: 8px; margin-bottom: 0.9rem;
    }
    .q-num {
      background: #b28b6f; color: white; font-size: 0.8rem;
      width: 26px; height: 26px; display: inline-flex;
      align-items: center; justify-content: center;
      border-radius: 50%; font-weight: 700; flex-shrink: 0;
    }
    .options { display: flex; flex-wrap: wrap; gap: 0.8rem 1.5rem; padding-left: 10px; }
    .option-item {
      display: flex; align-items: center; gap: 8px;
      cursor: pointer; font-size: 1rem; color: #2d2d2d; padding: 0.2rem 0;
    }
    .option-item input[type="radio"],
    .option-item input[type="checkbox"] {
      width: 18px; height: 18px; accent-color: #a57c5e; cursor: pointer; margin: 0; flex-shrink: 0;
    }
    .option-item label { cursor: pointer; margin: 0; }
    .action-bar {
      display: flex; justify-content: space-between; align-items: center;
      margin-top: 2.5rem; flex-wrap: wrap; gap: 1rem;
    }
    .btn {
      background: #b28b6f; color: white; border: none; font-weight: 600;
      font-size: 1rem; padding: 0.9rem 2.2rem; border-radius: 50px;
      cursor: pointer; transition: all 0.15s; letter-spacing: 0.3px;
      box-shadow: 0 6px 12px rgba(178,139,111,0.25);
      border: 1px solid #9a7358; display: inline-flex; align-items: center; gap: 6px;
    }
    .btn:hover { background: #9f765a; transform: translateY(-2px); box-shadow: 0 12px 18px rgba(178,139,111,0.35); }
    .btn:active { transform: translateY(1px); box-shadow: 0 3px 6px rgba(178,139,111,0.3); }
    .btn:disabled { opacity: 0.5; cursor: not-allowed; transform: none; box-shadow: none; pointer-events: none; }
    .btn-outline {
      background: transparent; color: #7a6a5e; border: 1.5px solid #d0bcab;
      box-shadow: none; font-weight: 500;
    }
    .btn-outline:hover { background: #f0eae4; color: #4d3e35; box-shadow: none; transform: translateY(-1px); }
    .result-panel {
      background: #e8e0d9; border-radius: 30px; padding: 1.8rem 2rem;
      margin-top: 2.2rem; display: flex; flex-direction: column;
      gap: 0.8rem; border: 1px solid #cabaa9;
    }
    .score-badge {
      font-size: 2.2rem; font-weight: 700; color: #3e2c1e;
      background: #fff5ec; display: inline-block; padding: 0.4rem 1.8rem;
      border-radius: 60px; letter-spacing: 1px; border: 2px solid #b28b6f;
      align-self: flex-start;
    }
    .detail-summary {
      font-size: 1rem; color: #2e241f; background: #ffffffc2;
      border-radius: 16px; padding: 1rem 1.4rem; border: 1px solid #d6c8bb;
    }
    .detail-summary p { margin: 0.3rem 0; }
    .hidden { display: none; }
    .footer-note {
      margin-top: 1.5rem; color: #ae9b8b; font-size: 0.8rem;
      text-align: center; border-top: 1px dashed #dbcfc4; padding-top: 1.2rem;
    }
    .answer-tag {
      margin-left: 6px; font-size: 0.85rem; font-weight: 600;
      padding: 2px 8px; border-radius: 30px;
      display: inline-flex; align-items: center; gap: 4px;
    }
    .answer-tag.correct { background: #d4edda; color: #1e6b3b; border: 1px solid #a3c9a8; }
    .answer-tag.wrong { background: #f8d7da; color: #a12b34; border: 1px solid #e4b6ba; }
    .option-item.disabled { opacity: 0.7; cursor: default; }
    .option-item.disabled input { pointer-events: none; }
    .inline-answer-note {
      margin-top: 0.8rem; font-size: 0.9rem; color: #5e4d3d;
      background: #f7f1eb; padding: 0.5rem 0.9rem;
      border-radius: 12px; border-left: 4px solid #b28b6f;
    }
    .correct-answer-highlight {
      background: #e6f4e9; border-radius: 8px; padding: 0.15rem 0.5rem;
      font-weight: 600; color: #146b3a;
    }
    @media (max-width: 600px) {
      .survey-container { padding: 1.5rem; }
      h1 { font-size: 1.5rem; }
      .options { flex-direction: column; gap: 0.6rem; }
      .btn { width: 100%; justify-content: center; }
      .action-bar { flex-direction: column-reverse; }
    }
  </style>
</head>
<body>
  <div class="survey-container">
    <h1>一人之下 · 灵兽系列立项会调查</h1>
    <div class="subhead">
      <span>📋 共13题 · 单选9题 · 多选4题</span>
    </div>

    <form id="surveyForm">
      <div class="section-title">🔹 单选题</div>

      <!-- Q1 -->
      <div class="question-card" data-q="q1" data-correct="26">
        <div class="q-label"><span class="q-num">1</span> 灵兽系列一共有多少张图库？</div>
        <div class="options">
          <div class="option-item"><input type="radio" name="q1" value="24" id="q1_24"><label for="q1_24">24</label></div>
          <div class="option-item"><input type="radio" name="q1" value="25" id="q1_25"><label for="q1_25">25</label></div>
          <div class="option-item"><input type="radio" name="q1" value="26" id="q1_26"><label for="q1_26">26</label></div>
        </div>
      </div>

      <!-- Q2 -->
      <div class="question-card" data-q="q2" data-correct="38">
        <div class="q-label"><span class="q-num">2</span> 徽章盲盒一共有多少个 SKU？</div>
        <div class="options">
          <div class="option-item"><input type="radio" name="q2" value="38" id="q2_38"><label for="q2_38">38</label></div>
          <div class="option-item"><input type="radio" name="q2" value="39" id="q2_39"><label for="q2_39">39</label></div>
          <div class="option-item"><input type="radio" name="q2" value="40" id="q2_40"><label for="q2_40">40</label></div>
        </div>
      </div>

      <!-- Q3：保持“隐藏款仿拍立得一箱出几？” -->
      <div class="question-card" data-q="q3" data-correct="1">
        <div class="q-label"><span class="q-num">3</span> 隐藏款仿拍立得一箱出几？</div>
        <div class="options">
          <div class="option-item"><input type="radio" name="q3" value="1" id="q3_1"><label for="q3_1">1</label></div>
          <div class="option-item"><input type="radio" name="q3" value="2" id="q3_2"><label for="q3_2">2</label></div>
          <div class="option-item"><input type="radio" name="q3" value="3" id="q3_3"><label for="q3_3">3</label></div>
        </div>
      </div>

      <!-- Q4 -->
      <div class="question-card" data-q="q4" data-correct="冯宝宝">
        <div class="q-label"><span class="q-num">4</span> 隐藏款是哪个角色？</div>
        <div class="options">
          <div class="option-item"><input type="radio" name="q4" value="冯宝宝" id="q4_fbb"><label for="q4_fbb">冯宝宝</label></div>
          <div class="option-item"><input type="radio" name="q4" value="张楚岚" id="q4_zcl"><label for="q4_zcl">张楚岚</label></div>
          <div class="option-item"><input type="radio" name="q4" value="王也" id="q4_wy"><label for="q4_wy">王也</label></div>
        </div>
      </div>

      <!-- Q5 -->
      <div class="question-card" data-q="q5" data-correct="银箔压纹">
        <div class="q-label"><span class="q-num">5</span> 徽章盲盒隐藏款的工艺是什么？</div>
        <div class="options">
          <div class="option-item"><input type="radio" name="q5" value="银箔压纹" id="q5_yb"><label for="q5_yb">银箔压纹</label></div>
          <div class="option-item"><input type="radio" name="q5" value="银闪布纹" id="q5_ys"><label for="q5_ys">银闪布纹</label></div>
          <div class="option-item"><input type="radio" name="q5" value="镭射云纹" id="q5_ls"><label for="q5_ls">镭射云纹</label></div>
        </div>
      </div>

      <!-- Q6 -->
      <div class="question-card" data-q="q6" data-correct="仿拍立得盲盒">
        <div class="q-label"><span class="q-num">6</span> 灵兽系列的哪个品类隐藏款带编号？</div>
        <div class="options">
          <div class="option-item"><input type="radio" name="q6" value="徽章盲盒" id="q6_badge"><label for="q6_badge">徽章盲盒</label></div>
          <div class="option-item"><input type="radio" name="q6" value="仿拍立得盲盒" id="q6_polaroid"><label for="q6_polaroid">仿拍立得盲盒</label></div>
          <div class="option-item"><input type="radio" name="q6" value="立牌盲盒" id="q6_stand"><label for="q6_stand">立牌盲盒</label></div>
          <div class="option-item"><input type="radio" name="q6" value="明信片盲盒" id="q6_postcard"><label for="q6_postcard">明信片盲盒</label></div>
          <div class="option-item"><input type="radio" name="q6" value="色纸盲盒" id="q6_color"><label for="q6_color">色纸盲盒</label></div>
        </div>
      </div>

      <!-- Q7 -->
      <div class="question-card" data-q="q7" data-correct="立牌盲盒">
        <div class="q-label"><span class="q-num">7</span> 有哪个品类使用了较为创新的设计？</div>
        <div class="options">
          <div class="option-item"><input type="radio" name="q7" value="徽章盲盒" id="q7_badge"><label for="q7_badge">徽章盲盒</label></div>
          <div class="option-item"><input type="radio" name="q7" value="仿拍立得盲盒" id="q7_polaroid"><label for="q7_polaroid">仿拍立得盲盒</label></div>
          <div class="option-item"><input type="radio" name="q7" value="立牌盲盒" id="q7_stand"><label for="q7_stand">立牌盲盒</label></div>
          <div class="option-item"><input type="radio" name="q7" value="明信片盲盒" id="q7_postcard"><label for="q7_postcard">明信片盲盒</label></div>
          <div class="option-item"><input type="radio" name="q7" value="色纸盲盒" id="q7_color"><label for="q7_color">色纸盲盒</label></div>
        </div>
      </div>

      <!-- Q8 -->
      <div class="question-card" data-q="q8" data-correct="8款常规+2款特别">
        <div class="q-label"><span class="q-num">8</span> 徽章盲盒单盒比例是多少？</div>
        <div class="options">
          <div class="option-item"><input type="radio" name="q8" value="7款常规+3款特别" id="q8_7"><label for="q8_7">7款常规+3款特别</label></div>
          <div class="option-item"><input type="radio" name="q8" value="8款常规+2款特别" id="q8_8"><label for="q8_8">8款常规+2款特别</label></div>
          <div class="option-item"><input type="radio" name="q8" value="9款常规+1款特别" id="q8_9"><label for="q8_9">9款常规+1款特别</label></div>
        </div>
      </div>

      <!-- Q9 -->
      <div class="question-card" data-q="q9" data-correct="5张正比+3张Q版">
        <div class="q-label"><span class="q-num">9</span> 仿拍立得盲盒单盒有几张正比几张Q版？</div>
        <div class="options">
          <div class="option-item"><input type="radio" name="q9" value="6张正比+2张Q版" id="q9_6"><label for="q9_6">6张正比+2张Q版</label></div>
          <div class="option-item"><input type="radio" name="q9" value="5张正比+3张Q版" id="q9_5"><label for="q9_5">5张正比+3张Q版</label></div>
          <div class="option-item"><input type="radio" name="q9" value="4张正比+4张Q版" id="q9_4"><label for="q9_4">4张正比+4张Q版</label></div>
        </div>
      </div>

      <div class="section-title">🔸 多选题</div>

      <!-- mq1 -->
      <div class="question-card" data-q="mq1" data-correct="徽章盲盒,仿拍立得盲盒,立牌盲盒,色纸盲盒">
        <div class="q-label"><span class="q-num">10</span> 灵兽系列一共有哪几个品类？</div>
        <div class="options">
          <div class="option-item"><input type="checkbox" name="mq1" value="徽章盲盒" id="mq1_badge"><label for="mq1_badge">徽章盲盒</label></div>
          <div class="option-item"><input type="checkbox" name="mq1" value="仿拍立得盲盒" id="mq1_polaroid"><label for="mq1_polaroid">仿拍立得盲盒</label></div>
          <div class="option-item"><input type="checkbox" name="mq1" value="立牌盲盒" id="mq1_stand"><label for="mq1_stand">立牌盲盒</label></div>
          <div class="option-item"><input type="checkbox" name="mq1" value="明信片盲盒" id="mq1_postcard"><label for="mq1_postcard">明信片盲盒</label></div>
          <div class="option-item"><input type="checkbox" name="mq1" value="色纸盲盒" id="mq1_color"><label for="mq1_color">色纸盲盒</label></div>
        </div>
      </div>

      <!-- mq2 -->
      <div class="question-card" data-q="mq2" data-correct="立牌盲盒,色纸盲盒">
        <div class="q-label"><span class="q-num">11</span> 有哪些品类端盒保配？</div>
        <div class="options">
          <div class="option-item"><input type="checkbox" name="mq2" value="徽章盲盒" id="mq2_badge"><label for="mq2_badge">徽章盲盒</label></div>
          <div class="option-item"><input type="checkbox" name="mq2" value="仿拍立得盲盒" id="mq2_polaroid"><label for="mq2_polaroid">仿拍立得盲盒</label></div>
          <div class="option-item"><input type="checkbox" name="mq2" value="立牌盲盒" id="mq2_stand"><label for="mq2_stand">立牌盲盒</label></div>
          <div class="option-item"><input type="checkbox" name="mq2" value="明信片盲盒" id="mq2_postcard"><label for="mq2_postcard">明信片盲盒</label></div>
          <div class="option-item"><input type="checkbox" name="mq2" value="色纸盲盒" id="mq2_color"><label for="mq2_color">色纸盲盒</label></div>
        </div>
      </div>

      <!-- mq3 -->
      <div class="question-card" data-q="mq3" data-correct="徽章盲盒,仿拍立得盲盒">
        <div class="q-label"><span class="q-num">12</span> 有哪些品类有隐藏款？</div>
        <div class="options">
          <div class="option-item"><input type="checkbox" name="mq3" value="徽章盲盒" id="mq3_badge"><label for="mq3_badge">徽章盲盒</label></div>
          <div class="option-item"><input type="checkbox" name="mq3" value="仿拍立得盲盒" id="mq3_polaroid"><label for="mq3_polaroid">仿拍立得盲盒</label></div>
          <div class="option-item"><input type="checkbox" name="mq3" value="立牌盲盒" id="mq3_stand"><label for="mq3_stand">立牌盲盒</label></div>
          <div class="option-item"><input type="checkbox" name="mq3" value="明信片盲盒" id="mq3_postcard"><label for="mq3_postcard">明信片盲盒</label></div>
          <div class="option-item"><input type="checkbox" name="mq3" value="色纸盲盒" id="mq3_color"><label for="mq3_color">色纸盲盒</label></div>
        </div>
      </div>

      <!-- mq4 -->
      <div class="question-card" data-q="mq4" data-correct="陆瑾,张之维,冯曜">
        <div class="q-label"><span class="q-num">13</span> 这次的图库和市面上的常规图库相比，有哪些角色是极少出现的？</div>
        <div class="options">
          <div class="option-item"><input type="checkbox" name="mq4" value="陆瑾" id="mq4_lujin"><label for="mq4_lujin">陆瑾</label></div>
          <div class="option-item"><input type="checkbox" name="mq4" value="张之维" id="mq4_zhangzhiwei"><label for="mq4_zhangzhiwei">张之维</label></div>
          <div class="option-item"><input type="checkbox" name="mq4" value="王震球" id="mq4_wangzhenqiu"><label for="mq4_wangzhenqiu">王震球</label></div>
          <div class="option-item"><input type="checkbox" name="mq4" value="冯曜" id="mq4_fengyao"><label for="mq4_fengyao">冯曜</label></div>
          <div class="option-item"><input type="checkbox" name="mq4" value="张灵玉" id="mq4_zhanglingyu"><label for="mq4_zhanglingyu">张灵玉</label></div>
        </div>
      </div>

      <div class="action-bar">
        <button type="button" class="btn btn-outline" id="resetBtn">重置问卷</button>
        <button type="submit" class="btn" id="submitBtn">提交并查看答案</button>
      </div>
    </form>

    <div id="resultPanel" class="result-panel hidden">
      <div class="score-badge" id="scoreDisplay">0%</div>
      <div class="detail-summary" id="detailSummary"></div>
    </div>

    <div class="footer-note">
      ⚡ 基于《一人之下》灵兽系列立项会报告
    </div>
  </div>

  <script>
    (function() {
      const answers = {
        q1: '26', q2: '38', q3: '1', q4: '冯宝宝', q5: '银箔压纹',
        q6: '仿拍立得盲盒', q7: '立牌盲盒', q8: '8款常规+2款特别', q9: '5张正比+3张Q版',
        mq1: ['徽章盲盒','仿拍立得盲盒','立牌盲盒','色纸盲盒'],
        mq2: ['立牌盲盒','色纸盲盒'],
        mq3: ['徽章盲盒','仿拍立得盲盒'],
        mq4: ['陆瑾','张之维','冯曜']
      };
      const totalQuestions = 13;

      const form = document.getElementById('surveyForm');
      const resultPanel = document.getElementById('resultPanel');
      const scoreDisplay = document.getElementById('scoreDisplay');
      const detailSummary = document.getElementById('detailSummary');
      const submitBtn = document.getElementById('submitBtn');
      const resetBtn = document.getElementById('resetBtn');

      function getRadioValue(name) {
        const r = document.querySelector(`input[name="${name}"]:checked`);
        return r ? r.value : null;
      }
      function getCheckboxValues(name) {
        return Array.from(document.querySelectorAll(`input[name="${name}"]:checked`)).map(cb => cb.value);
      }
      function arraysEqual(a, b) {
        if (a.length !== b.length) return false;
        const s1 = [...a].sort(), s2 = [...b].sort();
        return s1.every((v, i) => v === s2[i]);
      }

      function clearAnswerMarks() {
        document.querySelectorAll('.answer-tag, .inline-answer-note').forEach(el => el.remove());
        document.querySelectorAll('.question-card').forEach(c => c.classList.remove('submitted'));
        document.querySelectorAll('.option-item').forEach(item => item.classList.remove('disabled'));
        form.querySelectorAll('input').forEach(inp => inp.disabled = false);
      }

      function renderAnswersOnCards(userAnswers) {
        document.querySelectorAll('.question-card').forEach(card => {
          const qName = card.dataset.q;
          const correctRaw = card.dataset.correct;
          const isMulti = qName.startsWith('mq');

          const correctSet = new Set(isMulti ? correctRaw.split(',').map(v=>v.trim()) : [correctRaw]);
          let userSelected = [];
          if (userAnswers) {
            if (isMulti) userSelected = userAnswers[qName] || [];
            else userSelected = userAnswers[qName] ? [userAnswers[qName]] : [];
          }

          card.querySelectorAll('.answer-tag, .inline-answer-note').forEach(el => el.remove());

          card.querySelectorAll('.option-item').forEach(item => {
            const inp = item.querySelector('input');
            if (!inp) return;
            const val = inp.value;
            const isCorr = correctSet.has(val);
            const isUser = userSelected.includes(val);
            const tag = document.createElement('span');
            tag.className = 'answer-tag';
            if (isCorr && isUser) { tag.classList.add('correct'); tag.textContent = '✓ 正确答案 (已选)'; }
            else if (isCorr) { tag.classList.add('correct'); tag.textContent = '✓ 正确答案'; }
            else if (isUser && !isCorr) { tag.classList.add('wrong'); tag.textContent = '✗ 你的选择'; }
            else return;
            const lbl = item.querySelector('label');
            if (lbl) lbl.after(tag);
          });

          const note = document.createElement('div');
          note.className = 'inline-answer-note';
          if (isMulti) {
            const uStr = userSelected.length ? userSelected.join('、') : '未选';
            const isOk = arraysEqual(userSelected, Array.from(correctSet));
            note.innerHTML = `📌 你的答案：${uStr} ｜ 正确答案：<span class="correct-answer-highlight">${correctRaw}</span> ${isOk ? '✅' : '❌'}`;
          } else {
            const uStr = userSelected[0] || '未选';
            const isOk = uStr === correctRaw;
            note.innerHTML = `📌 你的答案：${uStr} ｜ 正确答案：<span class="correct-answer-highlight">${correctRaw}</span> ${isOk ? '✅' : '❌'}`;
          }
          card.appendChild(note);
        });
      }

      function renderResultPanel(correctCount, userAnswers) {
        const pct = Math.round((correctCount / totalQuestions) * 100);
        scoreDisplay.textContent = `${pct}%  (${correctCount}/${totalQuestions})`;

        let details = `<p><strong>✅ 正确题数：</strong> ${correctCount} / ${totalQuestions}</p>`;
        const errors = [];

        const singles = [
          ['q1','Q1 图库数量','26'], ['q2','Q2 徽章盲盒SKU','38'], ['q3','Q3 隐藏款仿拍立得一箱出几','1'],
          ['q4','Q4 隐藏款角色','冯宝宝'], ['q5','Q5 徽章盲盒隐藏款工艺','银箔压纹'],
          ['q6','Q6 隐藏款带编号品类','仿拍立得盲盒'], ['q7','Q7 创新设计品类','立牌盲盒'],
          ['q8','Q8 徽章盲盒比例','8款常规+2款特别'], ['q9','Q9 仿拍立得盲盒正比/Q版','5张正比+3张Q版']
        ];
        singles.forEach(([key, label, corr]) => {
          const u = userAnswers[key] || null;
          if (u !== corr) errors.push(`❌ ${label}：你的答案「${u || '未选'}」，正确答案「${corr}」`);
        });

        const multis = [
          ['mq1','Q10 灵兽系列品类',['徽章盲盒','仿拍立得盲盒','立牌盲盒','色纸盲盒']],
          ['mq2','Q11 端盒保配品类',['立牌盲盒','色纸盲盒']],
          ['mq3','Q12 有隐藏款品类',['徽章盲盒','仿拍立得盲盒']],
          ['mq4','Q13 极少出现角色',['陆瑾','张之维','冯曜']]
        ];
        multis.forEach(([key, label, corrArr]) => {
          const u = userAnswers[key] || [];
          if (!arraysEqual(u, corrArr)) {
            const uStr = u.length ? u.join('、') : '未选';
            errors.push(`❌ ${label}：你的答案「${uStr}」，正确答案「${corrArr.join('、')}」`);
          }
        });

        if (errors.length === 0) {
          details += `<p style="color:#2a6b4e; font-weight:500;">✨ 太棒了！全部回答正确！</p>`;
        } else {
          details += `<p><strong>📌 错题回顾：</strong></p><ul style="margin-top:0.5rem; list-style:disc; padding-left:1.5rem; color:#4d3e35;">`;
          errors.forEach(e => details += `<li>${e}</li>`);
          details += `</ul>`;
        }
        detailSummary.innerHTML = details;
        resultPanel.classList.remove('hidden');
      }

      function collectAnswers() {
        const ua = {};
        for (let i = 1; i <= 9; i++) ua[`q${i}`] = getRadioValue(`q${i}`);
        for (let i = 1; i <= 4; i++) ua[`mq${i}`] = getCheckboxValues(`mq${i}`);
        return ua;
      }

      function computeScore(ua) {
        let c = 0;
        if (ua.q1 === '26') c++;
        if (ua.q2 === '38') c++;
        if (ua.q3 === '1') c++;
        if (ua.q4 === '冯宝宝') c++;
        if (ua.q5 === '银箔压纹') c++;
        if (ua.q6 === '仿拍立得盲盒') c++;
        if (ua.q7 === '立牌盲盒') c++;
        if (ua.q8 === '8款常规+2款特别') c++;
        if (ua.q9 === '5张正比+3张Q版') c++;
        if (arraysEqual(ua.mq1, answers.mq1)) c++;
        if (arraysEqual(ua.mq2, answers.mq2)) c++;
        if (arraysEqual(ua.mq3, answers.mq3)) c++;
        if (arraysEqual(ua.mq4, answers.mq4)) c++;
        return c;
      }

      function handleSubmit(e) {
        e.preventDefault();
        const userAnswers = collectAnswers();
        const score = computeScore(userAnswers);
        clearAnswerMarks();
        renderAnswersOnCards(userAnswers);
        renderResultPanel(score, userAnswers);
        resultPanel.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
      }

      function resetForm() {
        form.reset();
        clearAnswerMarks();
        resultPanel.classList.add('hidden');
        scoreDisplay.textContent = '0%';
        detailSummary.innerHTML = '';
      }

      form.addEventListener('submit', handleSubmit);
      resetBtn.addEventListener('click', resetForm);
    })();
  </script>
</body>
</html>
