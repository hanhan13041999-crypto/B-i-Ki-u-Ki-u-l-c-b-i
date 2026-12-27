# B-i-Ki-u-Ki-u-l-c-b-i
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Kiều Lục Bài — Bói Kiều & Tra Cứu Thẻ Bài</title>
  <style>
    :root {
      --bg: #120d16;
      --panel: #1d1424;
      --gold: #e6c27a;
      --gold-soft: rgba(230, 194, 122, 0.22);
      --text: #f7f1e5;
      --muted: #c8b8d4;
      --hong-nhan: #e05a7d;
      --tri-ky: #4ea8de;
      --the-luc: #9b5de5;
      --nghiep-bao: #f4a261;
      --wild: #e6c27a;
    }

    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: "Segoe UI", system-ui, -apple-system, sans-serif;
      background: radial-gradient(circle at top, #281733, var(--bg) 65%);
      color: var(--text);
      min-height: 100vh;
      padding: 20px;
    }

    .app {
      max-width: 980px;
      margin: 0 auto;
    }

    header {
      text-align: center;
      padding: 18px 16px 24px;
      border-bottom: 1px solid var(--gold-soft);
    }

    header h1 {
      margin: 0;
      font-size: clamp(1.6rem, 3.5vw, 2.4rem);
      color: var(--gold);
      letter-spacing: 1px;
    }

    header p {
      margin: 8px 0 0;
      color: var(--muted);
      font-size: 0.98rem;
    }

    .tabs {
      display: flex;
      justify-content: center;
      gap: 10px;
      margin: 20px 0;
      flex-wrap: wrap;
    }

    .tab-btn {
      background: var(--panel);
      color: var(--text);
      border: 1px solid var(--gold-soft);
      padding: 10px 18px;
      border-radius: 999px;
      cursor: pointer;
      font-weight: 600;
      transition: 0.2s;
    }

    .tab-btn.active, .tab-btn:hover {
      background: var(--gold);
      color: #1a1020;
    }

    .panel {
      background: rgba(29, 20, 36, 0.92);
      border: 1px solid var(--gold-soft);
      border-radius: 18px;
      padding: 24px;
      box-shadow: 0 12px 35px rgba(0, 0, 0, 0.35);
    }

    .hidden { display: none; }

    /* Gieo quẻ */
    .oracle-box {
      text-align: center;
    }

    .controls {
      display: flex;
      justify-content: center;
      gap: 10px;
      flex-wrap: wrap;
      margin-bottom: 20px;
    }

    input, select, button.primary {
      padding: 11px 15px;
      border-radius: 10px;
      border: 1px solid var(--gold-soft);
      font-size: 0.96rem;
    }

    input, select {
      background: #120b17;
      color: var(--text);
      min-width: 220px;
    }

    button.primary {
      background: linear-gradient(135deg, #f0d08a, #c79a46);
      color: #1b1022;
      font-weight: 700;
      cursor: pointer;
    }

    button.primary:hover { filter: brightness(1.06); }

    .card-stage {
      max-width: 440px;
      margin: 18px auto 0;
      background: #140d19;
      border: 2px solid var(--gold);
      border-radius: 18px;
      padding: 22px;
      text-align: left;
      position: relative;
    }

    .badge {
      display: inline-block;
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 0.8rem;
      font-weight: 700;
      color: #120c16;
      margin-bottom: 10px;
    }

    .quote {
      font-style: italic;
      font-size: 1.15rem;
      color: var(--gold);
      margin: 10px 0 14px;
      line-height: 1.6;
    }

    .meta-grid {
      display: grid;
      gap: 10px;
      font-size: 0.94rem;
      color: var(--muted);
    }

    .meta-grid strong { color: var(--text); }

    /* Danh sách tra cứu */
    .search-bar {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
      margin-bottom: 18px;
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
      gap: 14px;
    }

    .mini-card {
      background: #140d19;
      border: 1px solid var(--gold-soft);
      border-radius: 14px;
      padding: 15px;
      cursor: pointer;
      transition: transform 0.15s, border-color 0.15s;
    }

    .mini-card:hover {
      transform: translateY(-2px);
      border-color: var(--gold);
    }

    .mini-card h3 {
      margin: 6px 0 6px;
      font-size: 1.05rem;
    }

    .mini-card p {
      margin: 0;
      font-size: 0.88rem;
      color: var(--muted);
      font-style: italic;
    }

    /* Luật chơi */
    .rules-list {
      line-height: 1.75;
      color: var(--muted);
    }
    .rules-list strong { color: var(--gold); }
  </style>
</head>
<body>
  <div class="app">
    <header>
      <h1>KIỀU LỤC BÀI</h1>
      <p>Gieo quẻ Bói Kiều • Tra cứu luật khắc chế Uno • Hỗ trợ dạy học <em>Truyện Kiều</em></p>
    </header>

    <div class="tabs">
      <button class="tab-btn active" onclick="switchTab('oracle', this)">🔮 Gieo quẻ Bói Kiều</button>
      <button class="tab-btn" onclick="switchTab('catalog', this)">🃏 Tra cứu thẻ bài</button>
      <button class="tab-btn" onclick="switchTab('rules', this)">📜 Luật chơi & Biện luận</button>
    </div>

    <!-- TAB 1: BÓI KIỀU -->
    <section id="tab-oracle" class="panel oracle-box">
      <div class="controls">
        <input id="student-name" type="text" placeholder="Nhập tên học sinh / câu hỏi..." />
        <button class="primary" onclick="drawOracle()">Gieo quẻ ngay</button>
      </div>
      <div id="oracle-result" class="card-stage">
        <p style="color: var(--muted); text-align: center; margin: 0;">
          Nhập tên hoặc câu hỏi của bạn rồi bấm <strong>Gieo quẻ ngay</strong> để nhận lá bài và thông điệp từ <em>Truyện Kiều</em>.
        </p>
      </div>
    </section>

    <!-- TAB 2: TRA CỨU -->
    <section id="tab-catalog" class="panel hidden">
      <div class="search-bar">
        <input id="search-input" type="text" placeholder="Tìm nhân vật, câu thơ, từ khóa..." oninput="renderCatalog()" />
        <select id="system-filter" onchange="renderCatalog()">
          <option value="ALL">Tất cả các Hệ</option>
          <option value="Hồng Nhan">Hệ Hồng Nhan</option>
          <option value="Tri Kỷ">Hệ Tri Kỷ</option>
          <option value="Thế Lực">Hệ Thế Lực</option>
          <option value="Nghiệp Báo">Hệ Nghiệp Báo</option>
          <option value="Đặc Biệt">Hệ Đặc Biệt (Wild)</option>
        </select>
      </div>
      <div id="catalog-grid" class="grid"></div>
    </section>

    <!-- TAB 3: LUẬT CHƠI -->
    <section id="tab-rules" class="panel hidden">
      <h2 style="margin-top:0; color: var(--gold);">Luật chơi “Truyện Kiều Đối Kháng” (Uno cải tiến)</h2>
      <ol class="rules-list">
        <li><strong>Chia bài:</strong> Mỗi người chơi 7 lá. Phần còn lại làm nọc.</li>
        <li><strong>Đánh hợp lệ:</strong> Đánh lá cùng Hệ (màu) với lá trên cùng, hoặc lá có mối quan hệ tương sinh/khắc chế trong truyện.</li>
        <li><strong>Biện luận văn học:</strong> Khi đánh lá khắc chế khác Hệ, người chơi phải nêu lý do dựa trên cốt truyện (ví dụ: <em>Từ Hải</em> trấn áp <em>Mã Giám Sinh</em>; <em>Hồ Tôn Hiến</em> dùng mưu kế trước <em>Từ Hải</em>).</li>
        <li><strong>Hô “Đoạn Trường!”:</strong> Khi còn 1 lá trên tay phải hô <em>“Đoạn trường!”</em>. Quên bị bắt lỗi bốc 2 lá.</li>
        <li><strong>Gieo quẻ đầu giờ:</strong> Quét mã QR trên lá bài để mở tab Bói Kiều, giải thích bài học cuộc sống trong 1 phút.</li>
      </ol>
    </section>
  </div>

  <script>
    const CARDS = [
      {
        name: "Thúy Kiều (Đàn Tỳ Bà)",
        system: "Hồng Nhan",
        color: "var(--hong-nhan)",
        level: 9,
        quote: "Sắc đành đòi một, tài đành họa hai.",
        counter: "Bị chặn bởi Mã Giám Sinh, Tú Bà; khắc chế Sở Khanh khi tỉnh ngộ.",
        meaning: "Vẻ đẹp và tài năng rực rỡ nhưng dễ kéo theo sóng gió nếu thiếu điểm tựa."
      },
      {
        name: "Thúy Kiều (Cắt tóc đi tu)",
        system: "Hồng Nhan",
        color: "var(--hong-nhan)",
        level: 8,
        quote: "Một mình nương ngọn đèn khuya,\nBẽ bàng thân phận, sớm khuya với mình.",
        counter: "Miễn nhiễm trước Hoạn Thư và Thúc Sinh.",
        meaning: "Khi bão giông qua đi, sự tĩnh tại nội tâm giúp bạn giữ vững bản sắc."
      },
      {
        name: "Thúy Vân",
        system: "Hồng Nhan",
        color: "var(--hong-nhan)",
        level: 7,
        quote: "Mây thua nước tóc, tuyết nhường màu da.",
        counter: "Hóa giải biến cố gia đình; thay thế lá Thúy Kiều khi bị ép bốc bài.",
        meaning: "Sự ôn hòa, chừng mực và biết giữ nhịp sống là điểm tựa vững chắc."
      },
      {
        name: "Đạm Tiên",
        system: "Hồng Nhan",
        color: "var(--hong-nhan)",
        level: 6,
        quote: "Đau đớn thay phận đàn bà,\nLời rằng bạc mệnh cũng là lời chung.",
        counter: "Kẹp cùng Thúy Kiều để xem trước bài; bị Kim Trọng hóa giải u buồn.",
        meaning: "Lời cảnh báo sớm giúp bạn thận trọng hơn trước những lựa chọn lớn."
      },
      {
        name: "Kim Trọng",
        system: "Tri Kỷ",
        color: "var(--tri-ky)",
        level: 9,
        quote: "Vầng trăng ai xẻ làm đôi,\nNửa in gối chiếc, nửa soi dặm trường.",
        counter: "Chặn được Đạm Tiên; kết đôi với Thúy Kiều.",
        meaning: "Sự thủy chung và niềm tin bền bỉ giữ cho những giá trị cốt lõi không phai."
      },
      {
        name: "Từ Hải",
        system: "Tri Kỷ",
        color: "var(--tri-ky)",
        level: 10,
        quote: "Râu hùm, hàm én, mày ngài,\nVai năm tấc rộng, thân mười thước cao.",
        counter: "Khắc chế toàn bộ hệ Thế Lực; chỉ bị Hồ Tôn Hiến khắc chế bằng mưu kế.",
        meaning: "Khí phách tự lập và dám đứng lên bảo vệ lẽ phải là sức mạnh lớn."
      },
      {
        name: "Giác Duyên",
        system: "Tri Kỷ",
        color: "var(--tri-ky)",
        level: 8,
        quote: "Thiện căn ở tại lòng ta,\nChữ tâm kia mới bằng ba chữ tài.",
        counter: "Cứu Thúy Kiều khỏi lá Tiền Đường, xóa hiệu ứng cộng bài phạt.",
        meaning: "Lòng bao dung và sự tử tế luôn mở ra lối thoát đúng lúc."
      },
      {
        name: "Mã Giám Sinh",
        system: "Thế Lực",
        color: "var(--the-luc)",
        level: 8,
        quote: "Ghế trên ngồi tót sỗ sàng.",
        counter: "Chặn Thúy Kiều và Vương Ông; bị Từ Hải trấn áp tuyệt đối.",
        meaning: "Cảnh giác với vẻ bề ngoài hào nhoáng nhưng thiếu chân thành."
      },
      {
        name: "Tú Bà",
        system: "Thế Lực",
        color: "var(--the-luc)",
        level: 8,
        quote: "Thoắt trông nhờn nhợt màu da,\nĂn gì cao lớn đẫy đà làm sao!",
        counter: "Chặn Thúy Kiều; bị Thúc Sinh chuộc hoặc Từ Hải trừng trị.",
        meaning: "Nhận diện rõ ranh giới lợi ích để không bị cuốn vào vòng xoáy thao túng."
      },
      {
        name: "Sở Khanh (Đổi chiều)",
        system: "Thế Lực",
        color: "var(--the-luc)",
        level: 7,
        quote: "Bạc tình nổi tiếng lầu xanh,\nMột tay chôn biết mấy cành phù dung.",
        counter: "Chức năng Uno: Đổi chiều vòng đánh ngay lập tức.",
        meaning: "Lời hứa thiếu trách nhiệm dễ sụp đổ khi gặp thử thách."
      },
      {
        name: "Hồ Tôn Hiến",
        system: "Thế Lực",
        color: "var(--the-luc)",
        level: 9,
        quote: "Lạ cho cái sóng khuynh thành,\nLàm cho đổ quán xiêu đình như chơi.",
        counter: "Lá duy nhất trong hệ khắc chế được Từ Hải (mưu kế chiêu hàng).",
        meaning: "Đừng đánh giá thấp những nước cờ kín đáo phía sau ánh hào quang."
      },
      {
        name: "Hoạn Thư (Cấm lượt)",
        system: "Nghiệp Báo",
        color: "var(--nghiep-bao)",
        level: 9,
        quote: "Rằng: Tôi chút phận đàn bà,\nGhen tuông thì cũng người ta thường tình.",
        counter: "Chức năng Uno: Cấm lượt người kế tiếp.",
        meaning: "Trí thông minh nếu đặt sai chỗ dễ tạo ra những ván cờ nghiệt ngã."
      },
      {
        name: "Chiếc Gương Nhân Quả",
        system: "Nghiệp Báo",
        color: "var(--nghiep-bao)",
        level: 8,
        quote: "Trời xanh quen thói má hồng đánh ghen.",
        counter: "Phản đòn: đẩy ngược lá +2 hoặc Cấm lượt về người đánh.",
        meaning: "Mọi hành động hôm nay đều để lại dư âm ở ngày mai."
      },
      {
        name: "Nguyễn Du (Wild Toàn Năng)",
        system: "Đặc Biệt",
        color: "var(--wild)",
        level: 10,
        quote: "Trăm năm trong cõi người ta,\nChữ tài chữ mệnh khéo là ghét nhau.",
        counter: "Đổi Hệ tùy chọn; bắt buộc cả bàn đọc nối tiếp 1 câu thơ Truyện Kiều.",
        meaning: "Thấu cảm với con người là nền tảng của mọi tri thức văn chương."
      }
    ];

    function switchTab(tab, btn) {
      document.querySelectorAll(".panel").forEach(el => el.classList.add("hidden"));
      document.getElementById("tab-" + tab).classList.remove("hidden");
      document.querySelectorAll(".tab-btn").forEach(b => b.classList.remove("active"));
      btn.classList.add("active");
      if (tab === "catalog") renderCatalog();
    }

    function drawOracle() {
      const name = document.getElementById("student-name").value.trim();
      const card = CARDS[Math.floor(Math.random() * CARDS.length)];
      const greeting = name ? `Quẻ dành cho <strong>${escapeHtml(name)}</strong>:` : "Quẻ ngẫu nhiên hôm nay:";

      document.getElementById("oracle-result").innerHTML = `
        <div style="color: var(--muted); margin-bottom: 8px;">${greeting}</div>
        <span class="badge" style="background:${card.color}">Hệ ${card.system} • Cấp ${card.level}</span>
        <h2 style="margin: 4px 0;">${card.name}</h2>
        <div class="quote">${card.quote.replace(/\n/g, "<br>")}</div>
        <div class="meta-grid">
          <div><strong>Thông điệp Bói Kiều:</strong> ${card.meaning}</div>
          <div><strong>Gợi ý đấu bài Uno:</strong> ${card.counter}</div>
        </div>
      `;
    }

    function renderCatalog() {
      const q = document.getElementById("search-input").value.trim().toLowerCase();
      const sys = document.getElementById("system-filter").value;
      const list = CARDS.filter(c => {
        const matchSys = sys === "ALL" || c.system === sys;
        const matchQ = !q ||
          c.name.toLowerCase().includes(q) ||
          c.quote.toLowerCase().includes(q) ||
          c.counter.toLowerCase().includes(q);
        return matchSys && matchQ;
      });

      document.getElementById("catalog-grid").innerHTML = list.map(c => `
        <div class="mini-card" onclick='showCardModal(${JSON.stringify(c)})'>
          <span class="badge" style="background:${c.color}">${c.system} • Cấp ${c.level}</span>
          <h3>${c.name}</h3>
          <p>“${c.quote.replace(/\n/g, " / ")}”</p>
        </div>
      `).join("") || `<p style="color:var(--muted)">Không tìm thấy lá bài phù hợp.</p>`;
    }

    function showCardModal(card) {
      switchTab("oracle", document.querySelector(".tab-btn"));
      document.getElementById("oracle-result").innerHTML = `
        <span class="badge" style="background:${card.color}">Hệ ${card.system} • Cấp ${card.level}</span>
        <h2 style="margin: 4px 0;">${card.name}</h2>
        <div class="quote">${card.quote.replace(/\n/g, "<br>")}</div>
        <div class="meta-grid">
          <div><strong>Thông điệp Bói Kiều:</strong> ${card.meaning}</div>
          <div><strong>Luật khắc chế:</strong> ${card.counter}</div>
        </div>
      `;
    }

    function escapeHtml(str) {
      return str.replace(/[&<>"']/g, m => ({ "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;" }[m]));
    }

    renderCatalog();
  </script>
</body>
</html>
