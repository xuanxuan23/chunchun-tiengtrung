<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Trắc nghiệm Tiếng Trung - Ôn gần nghĩa (近义词)</title>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+SC:wght@400;700&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'Noto Sans SC', sans-serif;
      background: #e3f2fd;
      color: #1e3a8a;
      margin: 0;
      padding: 15px;
      line-height: 1.5;
    }
    h1, h2 { color: #1e40af; text-align: center; font-size: 24px; margin: 15px 0; }
    .container {
      max-width: 800px;
      margin: 0 auto;
      background: white;
      padding: 20px;
      border-radius: 12px;
      box-shadow: 0 4px 15px rgba(30, 58, 138, 0.08);
    }
    button {
      background: #60a5fa;
      color: white;
      border: none;
      padding: 10px 20px;
      margin: 8px;
      border-radius: 8px;
      cursor: pointer;
      font-size: 16px;
    }
    button:hover { background: #3b82f6; }
    .pair-list {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 15px;
      margin: 30px 0;
    }
    .pair-btn {
      background: #93c5fd;
      padding: 14px 30px;
      font-size: 17px;
      border-radius: 10px;
    }
    .pair-btn:hover { background: #60a5fa; }
    #quiz { display: none; }
    .rules {
      background: #f0f9ff;
      padding: 15px;
      border-radius: 10px;
      margin-bottom: 20px;
      border: 1px solid #bfdbfe;
      font-size: 15px;
    }
    .question-block {
      margin: 18px 0;
      padding: 14px;
      background: #f0f9ff;
      border-radius: 10px;
      border: 1px solid #bfdbfe;
      transition: all 0.3s;
    }
    .question-block.correct {
      background: #e0f7fa;
      border-color: #4fc3f7;
    }
    .question-block.wrong {
      background: #ffebee;
      border-color: #ef5350;
      box-shadow: 0 0 8px rgba(239, 83, 80, 0.3);
    }
    .question {
      font-size: 18px;
      margin-bottom: 10px;
      font-weight: bold;
      color: #1e40af;
    }
    .options {
      display: flex;
      flex-direction: column;
      gap: 8px;
    }
    .option {
      background: #e0f2fe;
      padding: 11px;
      border-radius: 8px;
      cursor: pointer;
      border: 2px solid #93c5fd;
      font-size: 16px;
      text-align: center;
      transition: all 0.2s;
    }
    .option.selected {
      background: #bfdbfe;
      font-weight: bold;
      border-color: #1d4ed8;
      box-shadow: 0 0 0 3px rgba(29, 78, 216, 0.15);
    }
    #submit-section { text-align: center; margin: 25px 0; }
    #result { display: none; }
    #score { font-size: 28px; margin: 20px 0; color: #1e40af; text-align: center; }
    .explanation {
      margin-top: 12px;
      padding: 12px;
      border-left: 4px solid #3b82f6;
      border-radius: 6px;
      font-size: 15px;
      background: #dbeafe;
    }
    .wrong .explanation { border-left-color: #ef4444; background: #fef2f2; }
    .correct-answer { color: #166534; font-weight: bold; }
    .user-correct { color: #2e7d32; font-weight: bold; }
    .user-wrong { color: #c62828; font-weight: bold; }
    .button-group { text-align: center; margin-top: 30px; }
  </style>
</head>
<body>
  <div class="container">
    <h1>Trắc nghiệm Tiếng Trung - Ôn gần nghĩa (近义词)</h1>

    <div id="home">
      <h2>Chọn cặp từ (10 câu/lượt):</h2>
      <div class="pair-list">
        <button class="pair-btn" onclick="startQuiz(0)">爱 vs 喜欢</button>
        <button class="pair-btn" onclick="startQuiz(1)">安静 vs 平静 vs 宁静</button>
        <button class="pair-btn" onclick="startQuiz(2)">按照 vs 依照</button>
        <button class="pair-btn" onclick="startQuiz(3)">安排 vs 布置</button>
        <button class="pair-btn" onclick="startQuiz(4)">按时 vs 准时</button>
      </div>
    </div>

    <div id="quiz">
      <h2 id="pair-title"></h2>
      <div id="rules" class="rules"></div>
      <div id="questions-container"></div>
      <div id="submit-section">
        <button id="submit-btn" onclick="submitAll()">Nộp bài</button>
      </div>
    </div>

    <div id="result">
      <h2>Kết quả</h2>
      <div id="score"></div>
      <div id="explanations"></div>
      <div class="button-group">
        <button onclick="restartQuiz()">Làm lại bài này</button>
        <button onclick="backToHome()">Quay về trang chủ</button>
      </div>
    </div>
  </div>

  <script>
    const pairs = [
      { 
        title: "爱 vs 喜欢", 
        rules: "爱: Tình cảm sâu sắc, thói quen (爱 + V), danh từ (爱情), biến đổi vật lý.<br>喜欢: Sở thích nhẹ nhàng, thông thường, đặc tính thực vật.",
        options: ["A. 爱", "B. 喜欢"], 
        questions: [
          { q: "我妈妈______做饭给我吃。", a: "A", exp: "<span class='correct-answer'>Đáp án: 爱 (ài)</span> - Thói quen hay làm gì → bắt buộc dùng 爱." },
          { q: "这朵花______阳光。", a: "B", exp: "<span class='correct-answer'>Đáp án: 喜欢 (xǐhuan)</span> - Đặc tính thực vật → bắt buộc dùng 喜欢." },
          { q: "他______哭。", a: "A", exp: "<span class='correct-answer'>Đáp án: 爱 (ài)</span> - Thói quen (hay khóc) → dùng 爱." },
          { q: "我______这部电影。", a: "B", exp: "<span class='correct-answer'>Đáp án: 喜欢 (xǐhuan)</span> - Sở thích thông thường → dùng 喜欢." },
          { q: "父母的______是最无私的。", a: "A", exp: "<span class='correct-answer'>Đáp án: 爱 (ài)</span> - Danh từ tình yêu thiêng liêng → bắt buộc 爱." },
          { q: "她______跳舞。", a: "B", exp: "<span class='correct-answer'>Đáp án: 喜欢 (xǐhuan)</span> - Sở thích nhẹ nhàng → dùng 喜欢." },
          { q: "这个孩子______撒娇。", a: "A", exp: "<span class='correct-answer'>Đáp án: 爱 (ài)</span> - Thói quen → dùng 爱." },
          { q: "我______安静的环境。", a: "B", exp: "<span class='correct-answer'>Đáp án: 喜欢 (xǐhuan)</span> - Sở thích thông thường → dùng 喜欢." },
          { q: "我们要______祖国。", a: "A", exp: "<span class='correct-answer'>Đáp án: 爱 (ài)</span> - Tình cảm thiêng liêng → bắt buộc 爱." },
          { q: "铁容易______生锈。", a: "A", exp: "<span class='correct-answer'>Đáp án: 爱 (ài)</span> - Dễ bị biến đổi vật lý → bắt buộc 爱." }
        ]
      },
      { 
        title: "安静 vs 平静 vs 宁静", 
        rules: "安静: Không tiếng ồn (môi trường cần im lặng).<br>平静: Không sóng gió (tâm trạng, mặt hồ, giọng nói).<br>宁静: Thanh bình sâu lắng (văn chương, đêm khuya, nội tâm).",
        options: ["A. 安静", "B. 平静", "C. 宁静"], 
        questions: [
          { q: "考试的时候教室必须______。", a: "A", exp: "<span class='correct-answer'>Đáp án: 安静 (ānjìng)</span> - Không tiếng ồn, yêu cầu im lặng." },
          { q: "听了他的解释，她的心情终于______了。", a: "B", exp: "<span class='correct-answer'>Đáp án: 平静 (píngjìng)</span> - Tâm trạng ổn định." },
          { q: "深夜的乡村特别______。", a: "C", exp: "<span class='correct-answer'>Đáp án: 宁静 (níngjìng)</span> - Thanh bình sâu lắng." },
          { q: "海面______，没有一丝波浪。", a: "B", exp: "<span class='correct-answer'>Đáp án: 平静 (píngjìng)</span> - Không sóng gió (mặt nước)." },
          { q: "请大家保持______，不要说话。", a: "A", exp: "<span class='correct-answer'>Đáp án: 安静 (ānjìng)</span> - Không tiếng ồn." },
          { q: "经过风波后，他的生活又______下来。", a: "B", exp: "<span class='correct-answer'>Đáp án: 平静 (píngjìng)</span> - Tâm trạng ổn định." },
          { q: "山里的夜晚格外______。", a: "C", exp: "<span class='correct-answer'>Đáp án: 宁静 (níngjìng)</span> - Thanh bình sâu lắng." },
          { q: "图书馆里很______。", a: "A", exp: "<span class='correct-answer'>Đáp án: 安静 (ānjìng)</span> - Không tiếng ồn." },
          { q: "她说话的声音总是那么______。", a: "B", exp: "<span class='correct-answer'>Đáp án: 平静 (píngjìng)</span> - Giọng nói ổn định." },
          { q: "心灵的______是最宝贵的。", a: "C", exp: "<span class='correct-answer'>Đáp án: 宁静 (níngjìng)</span> - Thanh bình nội tâm." }
        ]
      },
      { 
        title: "按照 vs 依照", 
        rules: "按照: Thông dụng, theo kế hoạch/thói quen/ý kiến (văn phong bình thường).<br>依照: Trang trọng, theo pháp luật/hiến pháp/điều lệ (văn phong hành chính).",
        options: ["A. 按照", "B. 依照"], 
        questions: [
          { q: "______老师的指导，我们完成了作业。", a: "A", exp: "<span class='correct-answer'>Đáp án: 按照 (ànzhào)</span> - Thông dụng, theo ý kiến." },
          { q: "______法律规定，这是不合法的。", a: "B", exp: "<span class='correct-answer'>Đáp án: 依照 (yīzhào)</span> - Trang trọng, căn cứ pháp luật." },
          { q: "______计划执行，不要随意改变。", a: "A", exp: "<span class='correct-answer'>Đáp án: 按照 (ànzhào)</span> - Theo kế hoạch." },
          { q: "______公司章程办理手续。", a: "B", exp: "<span class='correct-answer'>Đáp án: 依照 (yīzhào)</span> - Theo điều lệ." },
          { q: "______我的经验，这样做最安全。", a: "A", exp: "<span class='correct-answer'>Đáp án: 按照 (ànzhào)</span> - Theo kinh nghiệm cá nhân." },
          { q: "______宪法，这项权利受到保护。", a: "B", exp: "<span class='correct-answer'>Đáp án: 依照 (yīzhào)</span> - Căn cứ hiến pháp." },
          { q: "______习惯，我每天早起锻炼。", a: "A", exp: "<span class='correct-answer'>Đáp án: 按照 (ànzhào)</span> - Theo thói quen." },
          { q: "______合同条款，我们必须付款。", a: "B", exp: "<span class='correct-answer'>Đáp án: 依照 (yīzhào)</span> - Theo hợp đồng." },
          { q: "______天气情况，我们决定推迟活动。", a: "A", exp: "<span class='correct-answer'>Đáp án: 按照 (ànzhào)</span> - Theo tình hình." },
          { q: "______条例，这件事要上报。", a: "B", exp: "<span class='correct-answer'>Đáp án: 依照 (yīzhào)</span> - Trang trọng, theo quy định." }
        ]
      },
      { 
        title: "安排 vs 布置", 
        rules: "安排: Lịch trình, nhân sự, kế hoạch thời gian.<br>布置: Trang trí không gian, giao nhiệm vụ/bài tập.",
        options: ["A. 安排", "B. 布置"], 
        questions: [
          { q: "老师给我们______了假期作业。", a: "B", exp: "<span class='correct-answer'>Đáp án: 布置 (bùzhì)</span> - Giao bài tập." },
          { q: "公司______了一次重要的会议。", a: "A", exp: "<span class='correct-answer'>Đáp án: 安排 (ānpái)</span> - Sắp xếp lịch trình." },
          { q: "请______教室，准备迎接客人。", a: "B", exp: "<span class='correct-answer'>Đáp án: 布置 (bùzhì)</span> - Trang trí phòng." },
          { q: "领导______我负责这个项目。", a: "A", exp: "<span class='correct-answer'>Đáp án: 安排 (ānpái)</span> - Phân công nhân sự." },
          { q: "节日时大家一起______彩灯。", a: "B", exp: "<span class='correct-answer'>Đáp án: 布置 (bùzhì)</span> - Trang trí." },
          { q: "我们要______好明天的行程。", a: "A", exp: "<span class='correct-answer'>Đáp án: 安排 (ānpái)</span> - Lập kế hoạch thời gian." },
          { q: "妈妈______了家务分工表。", a: "A", exp: "<span class='correct-answer'>Đáp án: 安排 (ānpái)</span> - Sắp xếp kế hoạch." },
          { q: "请______黑板报，主题是环保。", a: "B", exp: "<span class='correct-answer'>Đáp án: 布置 (bùzhì)</span> - Trang trí bảng." },
          { q: "学校______了考试时间表。", a: "A", exp: "<span class='correct-answer'>Đáp án: 安排 (ānpái)</span> - Sắp xếp lịch." },
          { q: "经理______任务给每个部门。", a: "B", exp: "<span class='correct-answer'>Đáp án: 布置 (bùzhì)</span> - Giao nhiệm vụ." }
        ]
      },
      { 
        title: "按时 vs 准时", 
        rules: "按时: Đúng hạn (deadline, thói quen điều độ).<br>准时: Đúng giờ chính xác (punctual, thời điểm cụ thể).",
        options: ["A. 按时", "B. 准时"], 
        questions: [
          { q: "请______交报告，不要拖延。", a: "A", exp: "<span class='correct-answer'>Đáp án: 按时 (ànshí)</span> - Đúng hạn." },
          { q: "飞机______起飞，没有延误。", a: "B", exp: "<span class='correct-answer'>Đáp án: 准时 (zhǔnshí)</span> - Đúng giờ." },
          { q: "他每天______吃药，从不间断。", a: "A", exp: "<span class='correct-answer'>Đáp án: 按时 (ànshí)</span> - Theo lịch điều độ." },
          { q: "会议______开始，大家都到了。", a: "B", exp: "<span class='correct-answer'>Đáp án: 准时 (zhǔnshí)</span> - Bắt đầu đúng giờ." },
          { q: "必须______完成任务，否则扣分。", a: "A", exp: "<span class='correct-answer'>Đáp án: 按时 (ànshí)</span> - Đúng hạn." },
          { q: "火车很少______到站。", a: "B", exp: "<span class='correct-answer'>Đáp án: 准时 (zhǔnshí)</span> - Đúng giờ." },
          { q: "为了身体健康，要______锻炼。", a: "A", exp: "<span class='correct-answer'>Đáp án: 按时 (ànshí)</span> - Theo thói quen." },
          { q: "请______到机场，别误机。", a: "B", exp: "<span class='correct-answer'>Đáp án: 准时 (zhǔnshí)</span> - Đúng giờ." },
          { q: "学生要______交作业。", a: "A", exp: "<span class='correct-answer'>Đáp án: 按时 (ànshí)</span> - Đúng hạn nộp." },
          { q: "电影______开演了。", a: "B", exp: "<span class='correct-answer'>Đáp án: 准时 (zhǔnshí)</span> - Bắt đầu đúng giờ." }
        ]
      }
    ];

    let currentPair = 0;
    let userAnswers = [];

    function startQuiz(index) {
      currentPair = index;
      userAnswers = new Array(10).fill(null);
      document.getElementById('home').style.display = 'none';
      document.getElementById('quiz').style.display = 'block';
      document.getElementById('result').style.display = 'none';
      document.getElementById('pair-title').innerText = pairs[currentPair].title;
      document.getElementById('rules').innerHTML = pairs[currentPair].rules || '';
      loadAllQuestions();
    }

    function loadAllQuestions() {
      const container = document.getElementById('questions-container');
      container.innerHTML = '';
      const qs = pairs[currentPair].questions;
      qs.forEach((q, i) => {
        const block = document.createElement('div');
        block.className = 'question-block';
        block.id = `block-${i}`;
        block.innerHTML = `
          <div class="question">${i + 1}/10: ${q.q}</div>
          <div class="options" id="options-${i}"></div>
        `;
        container.appendChild(block);

        const optsDiv = document.getElementById(`options-${i}`);
        pairs[currentPair].options.forEach((opt, j) => {
          const div = document.createElement('div');
          div.className = 'option';
          div.innerText = opt;
          div.dataset.value = String.fromCharCode(65 + j);
          div.onclick = () => selectOption(i, div);
          optsDiv.appendChild(div);
        });
      });
    }

    function selectOption(qIndex, el) {
      const opts = el.parentElement.querySelectorAll('.option');
      opts.forEach(o => o.classList.remove('selected'));
      el.classList.add('selected');
      userAnswers[qIndex] = el.dataset.value;
    }

    function submitAll() {
      let score = 0;
      const qs = pairs[currentPair].questions;
      const expContainer = document.getElementById('explanations');
      expContainer.innerHTML = '';

      qs.forEach((q, i) => {
        const userAns = userAnswers[i];
        const isCorrect = userAns === q.a;
        if (isCorrect) score++;

        const block = document.getElementById(`block-${i}`);
        block.classList.remove('correct', 'wrong');
        block.classList.add(isCorrect ? 'correct' : 'wrong');

        const expDiv = document.createElement('div');
        expDiv.className = 'explanation';
        let choiceClass = isCorrect ? 'user-correct' : 'user-wrong';
        let ansText = userAns 
          ? `Bạn chọn: <span class="${choiceClass}">${userAns}</span> → ` 
          : '<span class="user-wrong">Bạn chưa chọn</span> → ';
        expDiv.innerHTML = `
          <strong>Câu ${i+1}:</strong> ${q.q}<br>
          ${ansText}${q.exp}
        `;
        expContainer.appendChild(expDiv);
      });

      document.getElementById('score').innerHTML = `Bạn đúng <strong>${score}/10</strong> câu!`;
      document.getElementById('quiz').style.display = 'none';
      document.getElementById('result').style.display = 'block';
    }

    function restartQuiz() {
      startQuiz(currentPair);
    }

    function backToHome() {
      document.getElementById('quiz').style.display = 'none';
      document.getElementById('result').style.display = 'none';
      document.getElementById('home').style.display = 'block';
    }
  </script>
</body>
</html>
