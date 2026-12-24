<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sổ Tay Kaigo - Quản Lý Bệnh Nhân</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #f0f7f4;
            color: #333;
            margin: 0;
            padding: 15px;
            display: flex;
            flex-direction: column;
            align-items: center;
        }
        .header-row {
            width: 100%;
            max-width: 520px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 10px;
            margin-bottom: 14px;
        }
        h1 {
            color: #2c7a7b;
            font-size: 22px;
            margin: 0;
        }
        .lang-btn {
            padding: 8px 12px;
            border-radius: 999px;
            border: 2px solid #2c7a7b;
            background: #fff;
            color: #2c7a7b;
            font-weight: bold;
            cursor: pointer;
            white-space: nowrap;
        }
        .lang-btn.jp {
            background: #2c7a7b;
            color: #fff;
        }
        .container {
            width: 100%;
            max-width: 520px;
            background: white;
            padding: 20px;
            border-radius: 15px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.08);
            box-sizing: border-box;
        }
        .backup-bar {
            display: flex;
            gap: 10px;
            margin-bottom: 14px;
        }
        .backup-btn {
            flex: 1;
            padding: 10px 12px;
            border-radius: 10px;
            border: 1.5px solid #cbd5e0;
            background: #f7fafc;
            color: #2d3748;
            font-size: 14px;
            font-weight: bold;
            cursor: pointer;
        }
        .backup-btn:hover {
            background: #edf2f7;
        }
        .filter-bar {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            margin-bottom: 14px;
        }
        .filter-btn {
            flex: 1 1 22%;
            padding: 8px 6px;
            border-radius: 999px;
            border: 1.5px solid #90cdf4;
            background: #ebf8ff;
            color: #2b6cb0;
            font-size: 13px;
            font-weight: bold;
            cursor: pointer;
            white-space: nowrap;
        }
        .filter-btn.active {
            background: #2b6cb0;
            color: #fff;
            border-color: #2b6cb0;
        }
        .patient-list {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            margin-bottom: 18px;
        }
        .patient-btn {
            flex: 1 1 45%;
            padding: 12px;
            font-size: 16px;
            font-weight: bold;
            background-color: #e6fffa;
            color: #234e52;
            border: 2px solid #81e6d9;
            border-radius: 10px;
            cursor: pointer;
            text-align: left;
        }
        .patient-btn.active {
            background-color: #319795;
            color: white;
            border-color: #319795;
        }
        .btn-sub {
            display: block;
            font-size: 12px;
            font-weight: normal;
            margin-top: 4px;
            opacity: 0.92;
        }
        .empty-filter {
            width: 100%;
            text-align: center;
            color: #718096;
            font-size: 14px;
            background: #f7fafc;
            border: 1px dashed #cbd5e0;
            border-radius: 10px;
            padding: 14px;
            margin: 0;
        }
        .info-card {
            background-color: #fff;
            border: 2px solid #cbd5e0;
            border-radius: 12px;
            padding: 15px;
            display: none;
            margin-bottom: 20px;
        }
        .info-card h2 {
            margin: 0 0 10px 0;
            color: #2b6cb0;
            border-bottom: 2px solid #ebf8ff;
            padding-bottom: 8px;
        }
        .med-check-box {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 8px;
            background: #f7fafc;
            border: 1.5px solid #cbd5e0;
            border-radius: 10px;
            padding: 10px;
            margin-bottom: 12px;
        }
        .med-check-btn {
            flex: 1;
            padding: 10px 12px;
            border-radius: 8px;
            border: 2px solid #3182ce;
            background: #fff;
            color: #2b6cb0;
            font-size: 14px;
            font-weight: bold;
            cursor: pointer;
        }
        .med-check-btn.done {
            background: #38a169;
            border-color: #2f855a;
            color: #fff;
        }
        .reset-btn {
            padding: 10px;
            border-radius: 8px;
            border: none;
            background: #edf2f7;
            color: #4a5568;
            font-size: 13px;
            font-weight: bold;
            cursor: pointer;
            white-space: nowrap;
        }
        .info-item {
            font-size: 16px;
            margin: 10px 0;
            line-height: 1.5;
        }
        .allergy {
            color: #c53030;
            background-color: #fff5f5;
            padding: 9px 10px;
            border-radius: 8px;
            font-weight: bold;
            border-left: 5px solid #e53e3e;
        }
        .medicine {
            color: #2b6cb0;
            background-color: #ebf8ff;
            padding: 9px 10px;
            border-radius: 8px;
            font-weight: bold;
            border-left: 5px solid #3182ce;
        }
        .note-box {
            color: #22543d;
            background-color: #f0fff4;
            padding: 9px 10px;
            border-radius: 8px;
            border-left: 5px solid #38a169;
            white-space: pre-line;
        }
        .review-box {
            background: #fffaf0;
            border: 1.5px solid #fbd38d;
            border-radius: 10px;
            padding: 12px;
            margin-top: 12px;
        }
        .review-title {
            font-size: 15px;
            font-weight: bold;
            color: #9c4221;
            margin-bottom: 6px;
        }
        .review-stats {
            font-size: 13px;
            color: #744210;
            background: #fefcbf;
            padding: 6px 10px;
            border-radius: 8px;
            margin-bottom: 8px;
        }
        .level-row {
            display: flex;
            gap: 6px;
            margin-bottom: 8px;
        }
        .level-btn {
            flex: 1;
            padding: 7px 6px;
            border-radius: 8px;
            border: 1.5px solid #cbd5e0;
            background: #fff;
            font-size: 13px;
            font-weight: bold;
            cursor: pointer;
        }
        .level-btn.active-normal { background: #e6fffa; border-color: #319795; color: #234e52; }
        .level-btn.active-watch { background: #fefcbf; border-color: #d69e2e; color: #744210; }
        .level-btn.active-urgent { background: #fed7d7; border-color: #e53e3e; color: #c53030; }
        .tag-row {
            display: flex;
            flex-wrap: wrap;
            gap: 6px;
            margin-bottom: 8px;
        }
        .tag-btn {
            padding: 5px 9px;
            border-radius: 999px;
            border: 1px solid #cbd5e0;
            background: #fff;
            color: #4a5568;
            font-size: 12px;
            cursor: pointer;
        }
        .tag-btn.active {
            background: #9c4221;
            color: #fff;
            border-color: #9c4221;
        }
        .copy-btn {
            width: 100%;
            padding: 9px 10px;
            border-radius: 8px;
            border: none;
            background: #2b6cb0;
            color: #fff;
            font-size: 13px;
            font-weight: bold;
            cursor: pointer;
            margin-top: 4px;
        }
        .card-actions {
            display: flex;
            gap: 10px;
            margin-top: 12px;
        }
        .edit-btn, .delete-btn, .cancel-btn {
            border: none;
            padding: 8px 12px;
            border-radius: 8px;
            cursor: pointer;
            font-size: 14px;
            font-weight: bold;
        }
        .edit-btn { background: #fefcbf; color: #744210; }
        .delete-btn { background: #fed7d7; color: #c53030; }
        .cancel-btn { background: #edf2f7; color: #4a5568; display: none; }

        .form-box {
            border-top: 2px dashed #cbd5e0;
            padding-top: 15px;
        }
        .form-box h3 {
            margin: 0 0 8px 0;
            font-size: 18px;
            color: #4a5568;
        }
        input, textarea {
            width: 100%;
            padding: 10px;
            margin: 6px 0;
            border: 1px solid #cbd5e0;
            border-radius: 8px;
            box-sizing: border-box;
            font-size: 15px;
            font-family: inherit;
        }
        textarea {
            min-height: 72px;
            resize: vertical;
        }
        .submit-btn {
            width: 100%;
            padding: 12px;
            background-color: #48bb78;
            color: white;
            font-size: 16px;
            font-weight: bold;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            margin-top: 6px;
        }
        .submit-btn:hover { background-color: #38a169; }
    </style>
</head>
<body>
    <div class="header-row">
        <h1 id="appTitle">🌸 Sổ Tay Kaigo Của Vy</h1>
        <button class="lang-btn" id="langBtn" onclick="toggleLang()">🇯🇵 日本語</button>
    </div>

    <div class="container">
        <div class="backup-bar">
            <button class="backup-btn" id="exportBtn" onclick="exportJSON()">📤 Xuất JSON</button>
            <button class="backup-btn" id="importBtn" onclick="triggerImport()">📥 Nhập JSON</button>
            <input type="file" id="importFile" accept=".json,application/json" style="display:none" onchange="importJSON(event)">
        </div>

        <div class="filter-bar" id="filterBar">
            <button class="filter-btn active" data-shift="all" onclick="setShiftFilter('all')">Tất cả</button>
            <button class="filter-btn" data-shift="morning" onclick="setShiftFilter('morning')">🌅 Sáng</button>
            <button class="filter-btn" data-shift="noon" onclick="setShiftFilter('noon')">☀️ Trưa</button>
            <button class="filter-btn" data-shift="evening" onclick="setShiftFilter('evening')">🌙 Tối</button>
        </div>

        <p id="pickHint" style="margin-top:0; font-size: 14px; color: #718096;">👇 Bấm vào tên để xem thông tin:</p>
        <div class="patient-list" id="patientList"></div>

        <div class="info-card" id="infoCard">
            <h2 id="pName"></h2>

            <div class="med-check-box">
                <button class="med-check-btn" id="medCheckBtn" onclick="toggleMedCheck()"></button>
                <button class="reset-btn" id="resetMedBtn" onclick="resetMedCheck()">↺ Reset</button>
            </div>

            <div class="info-item">🎂 <strong id="lblAge">Tuổi:</strong> <span id="pAge"></span></div>
            <div class="info-item allergy">⚠️ <span id="lblAllergy">Dị ứng:</span> <span id="pAllergy"></span></div>
            <div class="info-item medicine">💊 <span id="lblMedicine">Giờ uống thuốc:</span> <span id="pMedicine"></span></div>
            <div class="info-item note-box">📝 <strong id="lblNote">Ghi chú thêm:</strong><br><span id="pNote"></span></div>

            <div class="review-box">
                <div class="review-title" id="reviewTitle">📋 Đánh giá cuối tuần cho trưởng ca</div>
                <div class="review-stats" id="reviewStats"></div>
                <div class="level-row">
                    <button class="level-btn" data-level="normal" onclick="setReviewLevel('normal')" id="lvlNormal">Ổn định</button>
                    <button class="level-btn" data-level="watch" onclick="setReviewLevel('watch')" id="lvlWatch">Theo dõi thêm</button>
                    <button class="level-btn" data-level="urgent" onclick="setReviewLevel('urgent')" id="lvlUrgent">Báo gấp</button>
                </div>
                <div class="tag-row" id="tagRow"></div>
                <textarea id="reviewNote" oninput="saveReviewNote()" placeholder="Ghi chú cần trưởng ca lưu ý cuối tuần..."></textarea>
                <button class="copy-btn" id="copyReportBtn" onclick="copyReport()">📋 Copy báo cáo cuối tuần</button>
            </div>

            <div class="card-actions">
                <button class="edit-btn" id="editBtn" onclick="startEdit()">✏️ Sửa</button>
                <button class="delete-btn" id="deleteBtn" onclick="deletePatient()">🗑️ Xóa</button>
            </div>
        </div>

        <div class="form-box">
            <h3 id="formTitle">➕ Thêm người mới</h3>
            <input type="text" id="newName" placeholder="Tên (VD: Cụ Tanaka / Bác Lan)">
            <input type="number" id="newAge" placeholder="Tuổi (VD: 82)">
            <input type="text" id="newAllergy" placeholder="Dị ứng gì? (VD: Tôm, sữa, phấn hoa...)">
            <input type="text" id="newMedicine" placeholder="Mấy giờ uống thuốc? (VD: 07:30 sau ăn, 19:00)">
            <textarea id="newNote" placeholder="Ghi chú thêm (VD: thích ăn cháo mềm, đi lại cần dìu nhẹ, hay quên...)"></textarea>
            <button class="submit-btn" id="submitBtn" onclick="savePatient()">Lưu vào danh sách</button>
            <button class="cancel-btn" id="cancelBtn" onclick="cancelEdit()">Hủy sửa</button>
        </div>
    </div>

    <script>
        const WATCH_TAGS = {
            vi: ["Ăn kém", "Ho / sốt", "Dễ té ngã", "Từ chối thuốc", "Ngủ ít"],
            jp: ["食欲低下", "咳・発熱", "転倒注意", "服薬拒否", "睡眠不足"]
        };

        const i18n = {
            vi: {
                title: "🌸 Sổ Tay Kaigo Của Vy",
                langBtn: "🇯🇵 日本語",
                exportBtn: "📤 Xuất JSON",
                importBtn: "📥 Nhập JSON",
                shiftAll: "Tất cả",
                shiftMorning: "🌅 Sáng",
                shiftNoon: "☀️ Trưa",
                shiftEvening: "🌙 Tối",
                emptyShift: "Ca này hiện chưa có ai cần uống thuốc.",
                pickHint: "👇 Bấm vào tên để xem thông tin:",
                medPending: "💊 Chưa uống thuốc (bấm xác nhận)",
                medDone: (t) => `✅ Đã uống thuốc (${t})`,
                resetMed: "↺ Reset",
                badgeDone: "✓Đã uống",
                badgePending: "○Chưa uống",
                age: "Tuổi:",
                ageSuffix: " tuổi",
                allergy: "Dị ứng:",
                medicine: "Giờ uống thuốc:",
                note: "Ghi chú thêm:",
                reviewTitle: "📋 Đánh giá cuối tuần cho trưởng ca",
                reviewStats: (wk, count) => `Tuần ${wk}: Đã xác nhận uống ${count}/7 ngày`,
                lvlNormal: "Ổn định",
                lvlWatch: "Theo dõi thêm",
                lvlUrgent: "Báo gấp",
                phReview: "Ghi chú cần trưởng ca lưu ý cuối tuần...",
                copyBtn: "📋 Copy báo cáo cuối tuần",
                copiedBtn: "✅ Đã copy báo cáo",
                edit: "✏️ Sửa",
                del: "🗑️ Xóa",
                addTitle: "➕ Thêm người mới",
                editTitle: "✏️ Đang sửa thông tin",
                saveBtn: "Lưu vào danh sách",
                updateBtn: "Cập nhật thay đổi",
                cancelBtn: "Hủy sửa",
                phName: "Tên (VD: Cụ Tanaka / Bác Lan)",
                phAge: "Tuổi (VD: 82)",
                phAllergy: "Dị ứng gì? (VD: Tôm, sữa, phấn hoa...)",
                phMed: "Mấy giờ uống thuốc? (VD: 07:30 sau ăn, 19:00)",
                phNote: "Ghi chú thêm (VD: thích ăn cháo mềm, tính cách hiền...)",
                none: "Không có",
                noMed: "Chưa cập nhật",
                noNote: "Chưa có ghi chú",
                needNameAge: "Em nhớ nhập ít nhất Tên và Tuổi nhé!",
                confirmDel: (name) => `Em có chắc muốn xóa ${name} không?`,
                confirmImport: (count) => `Ghi đè danh sách hiện tại bằng ${count} hồ sơ từ file JSON nhé?`,
                badJson: "File JSON không đúng định dạng sổ tay Kaigo!",
                importOk: "Đã nhập dữ liệu thành công!"
            },
            jp: {
                title: "🌸 介護メモ（ヴィー）",
                langBtn: "🇻🇳 Tiếng Việt",
                exportBtn: "📤 JSON書き出し",
                importBtn: "📥 JSON読み込み",
                shiftAll: "すべて",
                shiftMorning: "🌅 朝",
                shiftNoon: "☀️ 昼",
                shiftEvening: "🌙 夜",
                emptyShift: "この時間帯に服薬予定の利用者はいません。",
                pickHint: "👇 名前をタップして確認：",
                medPending: "💊 未服薬（タップで確認）",
                medDone: (t) => `✅ 服薬済み（${t}）`,
                resetMed: "↺ リセット",
                badgeDone: "✓服薬済",
                badgePending: "○未服薬",
                age: "年齢：",
                ageSuffix: "歳",
                allergy: "アレルギー：",
                medicine: "服薬時間：",
                note: "メモ・注意点：",
                reviewTitle: "📋 週末評価・リーダー申し送り",
                reviewStats: (wk, count) => `${wk}週目：服薬確認 ${count}/7日`,
                lvlNormal: "安定",
                lvlWatch: "要観察",
                lvlUrgent: "至急報告",
                phReview: "リーダーへの申し送りメモ...",
                copyBtn: "📋 週末レポートをコピー",
                copiedBtn: "✅ コピーしました",
                edit: "✏️ 編集",
                del: "🗑️ 削除",
                addTitle: "➕ 利用者を追加",
                editTitle: "✏️ 情報を編集中",
                saveBtn: "リストに保存",
                updateBtn: "変更を保存",
                cancelBtn: "キャンセル",
                phName: "名前（例：田中さん）",
                phAge: "年齢（例：82）",
                phAllergy: "アレルギー（例：えび、乳製品、なし）",
                phMed: "服薬時間（例：7:30 食後、19:00）",
                phNote: "メモ（例：おかゆが好き、歩行介助が必要）",
                none: "なし",
                noMed: "未登録",
                noNote: "メモなし",
                needNameAge: "名前と年齢を入力してください。",
                confirmDel: (name) => `「${name}」を削除しますか？`,
                confirmImport: (count) => `現在のリストをJSONの${count}件で上書きしますか？`,
                badJson: "介護メモ用の正しいJSONファイルではありません。",
                importOk: "データを読み込みました。"
            }
        };

        const defaultPatients = [
            {
                name: "Cụ Tanaka (Mẫu)",
                age: 85,
                allergy: "Tôm, cua, đậu phộng",
                medicine: "07:30 sau ăn & 19:00 tối",
                note: "Thích nói chuyện nhẹ nhàng, cần nhắc uống nước thường xuyên."
            },
            {
                name: "Cụ Sato (Mẫu)",
                age: 79,
                allergy: "Không có",
                medicine: "08:00 sáng & 13:00 trưa",
                note: "Ăn chậm, thích nghe nhạc êm."
            }
        ];

        function todayKey() {
            const d = new Date();
            return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, "0")}-${String(d.getDate()).padStart(2, "0")}`;
        }

        function currentWeekKey() {
            const d = new Date();
            const day = d.getDay() || 7;
            const mon = new Date(d);
            mon.setDate(d.getDate() - day + 1);
            return `${mon.getFullYear()}-${String(mon.getMonth() + 1).padStart(2, "0")}-${String(mon.getDate()).padStart(2, "0")}`;
        }

        function nowTimeHM() {
            const d = new Date();
            return `${String(d.getHours()).padStart(2, "0")}:${String(d.getMinutes()).padStart(2, "0")}`;
        }

        let lang = localStorage.getItem("kaigoLang") || "vi";
        let patients = JSON.parse(localStorage.getItem("kaigoPatientsV2")) || defaultPatients;
        let medChecks = JSON.parse(localStorage.getItem("kaigoMedChecksV1")) || {};
        let medHistory = JSON.parse(localStorage.getItem("kaigoMedHistoryV1")) || {};
        let reviews = JSON.parse(localStorage.getItem("kaigoReviewsV1")) || {};
        let currentIndex = -1;
        let editingIndex = -1;
        let activeShift = "all";

        function saveToLocal() {
            localStorage.setItem("kaigoPatientsV2", JSON.stringify(patients));
            localStorage.setItem("kaigoMedChecksV1", JSON.stringify(medChecks));
            localStorage.setItem("kaigoMedHistoryV1", JSON.stringify(medHistory));
            localStorage.setItem("kaigoReviewsV1", JSON.stringify(reviews));
            localStorage.setItem("kaigoLang", lang);
        }

        function getTodayMed(name) {
            const tKey = todayKey();
            const raw = medChecks[name];
            if (!raw || raw.date !== tKey) {
                medChecks[name] = { date: tKey, time: "" };
            }
            return medChecks[name];
        }

        function toggleMedCheck() {
            if (currentIndex < 0 || !patients[currentIndex]) return;
            const name = patients[currentIndex].name;
            const rec = getTodayMed(name);
            rec.time = rec.time ? "" : nowTimeHM();
            if (!medHistory[name]) medHistory[name] = {};
            medHistory[name][todayKey()] = Boolean(rec.time);
            saveToLocal();
            showPatient(currentIndex);
        }

        function resetMedCheck() {
            if (currentIndex < 0 || !patients[currentIndex]) return;
            const name = patients[currentIndex].name;
            medChecks[name] = { date: todayKey(), time: "" };
            if (!medHistory[name]) medHistory[name] = {};
            medHistory[name][todayKey()] = false;
            saveToLocal();
            showPatient(currentIndex);
        }

        function countMed7Days(name) {
            const log = medHistory[name] || {};
            const now = new Date();
            let count = 0;
            for (let i = 0; i < 7; i++) {
                const d = new Date(now);
                d.setDate(now.getDate() - i);
                const key = `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, "0")}-${String(d.getDate()).padStart(2, "0")}`;
                if (log[key]) count++;
            }
            return count;
        }

        function getReview(name) {
            const wk = currentWeekKey();
            const raw = reviews[name];
            if (!raw || raw.week !== wk) {
                reviews[name] = { week: wk, level: "normal", tags: [], note: "" };
            }
            return reviews[name];
        }

        function setReviewLevel(level) {
            if (currentIndex < 0 || !patients[currentIndex]) return;
            const name = patients[currentIndex].name;
            getReview(name).level = level;
            saveToLocal();
            renderReview(name);
        }

        function toggleTag(tag) {
            if (currentIndex < 0 || !patients[currentIndex]) return;
            const name = patients[currentIndex].name;
            const r = getReview(name);
            const idx = r.tags.indexOf(tag);
            if (idx >= 0) r.tags.splice(idx, 1);
            else r.tags.push(tag);
            saveToLocal();
            renderReview(name);
        }

        function saveReviewNote() {
            if (currentIndex < 0 || !patients[currentIndex]) return;
            const name = patients[currentIndex].name;
            getReview(name).note = document.getElementById("reviewNote").value;
            saveToLocal();
        }

        function renderReview(name) {
            const t = i18n[lang];
            const r = getReview(name);
            const days = countMed7Days(name);
            document.getElementById("reviewTitle").innerText = t.reviewTitle;
            document.getElementById("reviewStats").innerText = t.reviewStats(r.week, days);

            const clsMap = { normal: "active-normal", watch: "active-watch", urgent: "active-urgent" };
            document.querySelectorAll(".level-btn").forEach(btn => {
                btn.className = "level-btn" + (btn.dataset.level === r.level ? ` ${clsMap[r.level]}` : "");
            });
            document.getElementById("lvlNormal").innerText = t.lvlNormal;
            document.getElementById("lvlWatch").innerText = t.lvlWatch;
            document.getElementById("lvlUrgent").innerText = t.lvlUrgent;

            const tagRow = document.getElementById("tagRow");
            tagRow.innerHTML = "";
            WATCH_TAGS[lang].forEach(tag => {
                const b = document.createElement("button");
                b.type = "button";
                b.className = "tag-btn" + (r.tags.includes(tag) ? " active" : "");
                b.innerText = tag;
                b.onclick = () => toggleTag(tag);
                tagRow.appendChild(b);
            });

            const noteEl = document.getElementById("reviewNote");
            noteEl.placeholder = t.phReview;
            noteEl.value = r.note;
            document.getElementById("copyReportBtn").innerText = t.copyBtn;
        }

        function copyReport() {
            if (currentIndex < 0 || !patients[currentIndex]) return;
            const p = patients[currentIndex];
            const t = i18n[lang];
            const rec = getTodayMed(p.name);
            const r = getReview(p.name);
            const days = countMed7Days(p.name);
            const lvlText = { normal: t.lvlNormal, watch: t.lvlWatch, urgent: t.lvlUrgent }[r.level];
            const text = [
                `${p.name} (${p.age}${t.ageSuffix}) - ${todayKey()}`,
                `${t.medicine} ${p.medicine || t.noMed}`,
                `${rec.time ? t.medDone(rec.time) : t.medPending} | ${t.reviewStats(r.week, days)}`,
                `${lvlText}: ${r.tags.length ? r.tags.join(", ") : t.none}`,
                `${t.note} ${r.note ? r.note.trim() : t.noNote}`
            ].join("\n");

            const btn = document.getElementById("copyReportBtn");
            const done = () => {
                btn.innerText = t.copiedBtn;
                setTimeout(() => { btn.innerText = t.copyBtn; }, 1500);
            };
            if (navigator.clipboard && navigator.clipboard.writeText) {
                navigator.clipboard.writeText(text).then(done).catch(() => fallbackCopy(text, done));
            } else {
                fallbackCopy(text, done);
            }
        }

        function fallbackCopy(text, done) {
            const ta = document.createElement("textarea");
            ta.value = text;
            document.body.appendChild(ta);
            ta.select();
            document.execCommand("copy");
            document.body.removeChild(ta);
            done();
        }

        function detectShifts(medText) {
            const text = (medText || "").toLowerCase();
            const shifts = new Set();
            if (/sáng|morning|朝|朝食|食前朝|0?4:\d\d|0?5:\d\d|0?6:\d\d|0?7:\d\d|0?8:\d\d|0?9:\d\d|10:\d\d/.test(text)) shifts.add("morning");
            if (/trưa|noon|lunch|昼|昼食|11:\d\d|12:\d\d|13:\d\d|14:\d\d|15:\d\d/.test(text)) shifts.add("noon");
            if (/chiều|tối|đêm|evening|night|夕|夜|夕食|就寝|16:\d\d|17:\d\d|18:\d\d|19:\d\d|20:\d\d|21:\d\d|22:\d\d|23:\d\d/.test(text)) shifts.add("evening");
            return shifts;
        }

        function setShiftFilter(shift) {
            activeShift = shift;
            document.querySelectorAll(".filter-btn").forEach(btn => {
                btn.classList.toggle("active", btn.dataset.shift === shift);
            });
            renderButtons();
        }

        function exportJSON() {
            const payload = {
                app: "kaigo-notebook",
                version: 3,
                exportedAt: new Date().toISOString(),
                lang,
                patients,
                medChecks,
                medHistory,
                reviews
            };
            const blob = new Blob([JSON.stringify(payload, null, 2)], { type: "application/json" });
            const url = URL.createObjectURL(blob);
            const a = document.createElement("a");
            a.href = url;
            a.download = `kaigo-backup-${todayKey()}.json`;
            a.click();
            URL.revokeObjectURL(url);
        }

        function triggerImport() {
            document.getElementById("importFile").value = "";
            document.getElementById("importFile").click();
        }

        function importJSON(event) {
            const file = event.target.files && event.target.files[0];
            if (!file) return;
            const t = i18n[lang];
            const reader = new FileReader();
            reader.onload = () => {
                try {
                    const parsed = JSON.parse(reader.result);
                    const list = Array.isArray(parsed) ? parsed : parsed.patients;
                    if (!Array.isArray(list)) { alert(t.badJson); return; }
                    const cleaned = list
                        .filter(item => item && typeof item.name === "string" && item.name.trim())
                        .map(item => ({
                            name: item.name.trim(),
                            age: item.age ?? "",
                            allergy: typeof item.allergy === "string" ? item.allergy : "",
                            medicine: typeof item.medicine === "string" ? item.medicine : "",
                            note: typeof item.note === "string" ? item.note : ""
                        }));
                    if (!cleaned.length) { alert(t.badJson); return; }
                    if (!confirm(t.confirmImport(cleaned.length))) return;

                    patients = cleaned;
                    if (!Array.isArray(parsed)) {
                        if (parsed.medChecks && typeof parsed.medChecks === "object") medChecks = parsed.medChecks;
                        if (parsed.medHistory && typeof parsed.medHistory === "object") medHistory = parsed.medHistory;
                        if (parsed.reviews && typeof parsed.reviews === "object") reviews = parsed.reviews;
                        if (parsed.lang === "vi" || parsed.lang === "jp") lang = parsed.lang;
                    }
                    currentIndex = 0;
                    editingIndex = -1;
                    activeShift = "all";
                    saveToLocal();
                    clearForm();
                    applyLang();
                    showPatient(0);
                    alert(t.importOk);
                } catch (_) {
                    alert(t.badJson);
                }
            };
            reader.readAsText(file);
        }

        function applyLang() {
            const t = i18n[lang];
            document.documentElement.lang = lang;
            document.getElementById("appTitle").innerText = t.title;
            document.getElementById("langBtn").innerText = t.langBtn;
            document.getElementById("langBtn").classList.toggle("jp", lang === "jp");
            document.getElementById("exportBtn").innerText = t.exportBtn;
            document.getElementById("importBtn").innerText = t.importBtn;
            document.getElementById("resetMedBtn").innerText = t.resetMed;

            const shiftLabels = {
                all: t.shiftAll,
                morning: t.shiftMorning,
                noon: t.shiftNoon,
                evening: t.shiftEvening
            };
            document.querySelectorAll(".filter-btn").forEach(btn => {
                btn.innerText = shiftLabels[btn.dataset.shift];
                btn.classList.toggle("active", btn.dataset.shift === activeShift);
            });

            document.getElementById("pickHint").innerText = t.pickHint;
            document.getElementById("lblAge").innerText = t.age;
            document.getElementById("lblAllergy").innerText = t.allergy;
            document.getElementById("lblMedicine").innerText = t.medicine;
            document.getElementById("lblNote").innerText = t.note;
            document.getElementById("editBtn").innerText = t.edit;
            document.getElementById("deleteBtn").innerText = t.del;

            document.getElementById("newName").placeholder = t.phName;
            document.getElementById("newAge").placeholder = t.phAge;
            document.getElementById("newAllergy").placeholder = t.phAllergy;
            document.getElementById("newMedicine").placeholder = t.phMed;
            document.getElementById("newNote").placeholder = t.phNote;

            document.getElementById("formTitle").innerText = editingIndex >= 0 ? t.editTitle : t.addTitle;
            document.getElementById("submitBtn").innerText = editingIndex >= 0 ? t.updateBtn : t.saveBtn;
            document.getElementById("cancelBtn").innerText = t.cancelBtn;
            document.getElementById("cancelBtn").style.display = editingIndex >= 0 ? "inline-block" : "none";

            renderButtons();
            if (currentIndex >= 0 && patients[currentIndex]) {
                showPatient(currentIndex);
            }
        }

        function toggleLang() {
            lang = lang === "vi" ? "jp" : "vi";
            saveToLocal();
            applyLang();
        }

        function renderButtons() {
            const listDiv = document.getElementById("patientList");
            const t = i18n[lang];
            listDiv.innerHTML = "";

            const visible = patients
                .map((p, index) => ({ p, index }))
                .filter(({ p }) => activeShift === "all" || detectShifts(p.medicine).has(activeShift));

            if (!visible.length) {
                const msg = document.createElement("p");
                msg.className = "empty-filter";
                msg.innerText = t.emptyShift;
                listDiv.appendChild(msg);
                return;
            }

            visible.forEach(({ p, index }) => {
                const rec = getTodayMed(p.name);
                const r = getReview(p.name);
                const btn = document.createElement("button");
                btn.className = "patient-btn" + (index === currentIndex ? " active" : "");

                const nameSpan = document.createElement("span");
                nameSpan.innerText = p.name;

                const subSpan = document.createElement("span");
                subSpan.className = "btn-sub";
                const flag = r.level === "urgent" ? " · 🚨" : (r.level === "watch" ? " · 👀" : "");
                subSpan.innerText = `${rec.time ? t.badgeDone : t.badgePending}${flag}`;

                btn.appendChild(nameSpan);
                btn.appendChild(subSpan);
                btn.onclick = () => showPatient(index);
                listDiv.appendChild(btn);
            });
        }

        function showPatient(index) {
            currentIndex = index;
            const p = patients[index];
            const t = i18n[lang];
            const rec = getTodayMed(p.name);

            document.getElementById("pName").innerText = p.name;
            const medBtn = document.getElementById("medCheckBtn");
            medBtn.className = "med-check-btn" + (rec.time ? " done" : "");
            medBtn.innerText = rec.time ? t.medDone(rec.time) : t.medPending;

            document.getElementById("pAge").innerText = `${p.age}${t.ageSuffix}`;
            document.getElementById("pAllergy").innerText = p.allergy || t.none;
            document.getElementById("pMedicine").innerText = p.medicine || t.noMed;
            document.getElementById("pNote").innerText = p.note || t.noNote;

            renderReview(p.name);
            document.getElementById("infoCard").style.display = "block";
            renderButtons();
        }

        function clearForm() {
            ["newName", "newAge", "newAllergy", "newMedicine", "newNote"].forEach(id => {
                document.getElementById(id).value = "";
            });
        }

        function startEdit() {
            if (currentIndex < 0) return;
            editingIndex = currentIndex;
            const p = patients[editingIndex];
            document.getElementById("newName").value = p.name;
            document.getElementById("newAge").value = p.age;
            document.getElementById("newAllergy").value = p.allergy;
            document.getElementById("newMedicine").value = p.medicine;
            document.getElementById("newNote").value = p.note || "";
            applyLang();
        }

        function cancelEdit() {
            editingIndex = -1;
            clearForm();
            applyLang();
        }

        function savePatient() {
            const t = i18n[lang];
            const name = document.getElementById("newName").value.trim();
            const age = document.getElementById("newAge").value.trim();
            const allergy = document.getElementById("newAllergy").value.trim() || t.none;
            const medicine = document.getElementById("newMedicine").value.trim() || t.noMed;
            const note = document.getElementById("newNote").value.trim();

            if (!name || !age) { alert(t.needNameAge); return; }

            const record = { name, age, allergy, medicine, note };
            if (editingIndex >= 0) {
                const oldName = patients[editingIndex].name;
                if (oldName !== name) {
                    if (medChecks[oldName]) { medChecks[name] = medChecks[oldName]; delete medChecks[oldName]; }
                    if (medHistory[oldName]) { medHistory[name] = medHistory[oldName]; delete medHistory[oldName]; }
                    if (reviews[oldName]) { reviews[name] = reviews[oldName]; delete reviews[oldName]; }
                }
                patients[editingIndex] = record;
                currentIndex = editingIndex;
                editingIndex = -1;
            } else {
                patients.push(record);
                currentIndex = patients.length - 1;
            }

            saveToLocal();
            clearForm();
            applyLang();
            showPatient(currentIndex);
        }

        function deletePatient() {
            if (currentIndex < 0) return;
            const t = i18n[lang];
            const targetName = patients[currentIndex].name;
            if (confirm(t.confirmDel(targetName))) {
                patients.splice(currentIndex, 1);
                delete medChecks[targetName];
                delete medHistory[targetName];
                delete reviews[targetName];
                currentIndex = -1;
                editingIndex = -1;
                saveToLocal();
                document.getElementById("infoCard").style.display = "none";
                clearForm();
                applyLang();
            }
        }

        applyLang();
    </script>
</body>
</html>
