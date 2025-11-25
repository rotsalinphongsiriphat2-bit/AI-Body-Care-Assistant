<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My AI Body Care Assistant</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 900px;
            margin: 0 auto;
            background: white;
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.3);
            overflow: hidden;
        }

        .header {
            background: linear-gradient(135deg, #43e97b 0%, #38f9d7 100%);
            color: white;
            padding: 30px;
            text-align: center;
        }

        .header h1 {
            font-size: 2.5em;
            margin-bottom: 10px;
        }

        .content {
            padding: 30px;
        }

        .section {
            display: none;
            animation: fadeIn 0.5s;
        }

        .section.active {
            display: block;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .form-group {
            margin-bottom: 20px;
        }

        label {
            display: block;
            margin-bottom: 8px;
            color: #333;
            font-weight: 600;
        }

        input, select {
            width: 100%;
            padding: 12px;
            border: 2px solid #e0e0e0;
            border-radius: 10px;
            font-size: 16px;
            transition: border-color 0.3s;
        }

        input:focus, select:focus {
            outline: none;
            border-color: #43e97b;
        }

        .btn {
            background: linear-gradient(135deg, #43e97b 0%, #38f9d7 100%);
            color: white;
            padding: 15px 30px;
            border: none;
            border-radius: 10px;
            font-size: 18px;
            cursor: pointer;
            transition: transform 0.2s;
            margin: 10px 5px;
        }

        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 20px rgba(67, 233, 123, 0.4);
        }

        .btn-secondary {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        }

        .result-card {
            background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
            color: white;
            padding: 30px;
            border-radius: 15px;
            text-align: center;
            margin: 20px 0;
        }

        .result-card h2 {
            font-size: 3em;
            margin: 10px 0;
        }

        .menu-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            margin: 20px 0;
        }

        .menu-item {
            background: linear-gradient(135deg, #a8edea 0%, #fed6e3 100%);
            padding: 20px;
            border-radius: 15px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        }

        .exercise-item {
            background: linear-gradient(135deg, #ffecd2 0%, #fcb69f 100%);
            padding: 20px;
            border-radius: 15px;
            margin: 15px 0;
        }

        .chat-box {
            background: #f5f5f5;
            border-radius: 15px;
            padding: 20px;
            height: 400px;
            overflow-y: auto;
            margin-bottom: 20px;
        }

        .message {
            margin: 10px 0;
            padding: 12px 18px;
            border-radius: 20px;
            max-width: 80%;
        }

        .user-message {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            margin-left: auto;
            text-align: right;
        }

        .ai-message {
            background: linear-gradient(135deg, #43e97b 0%, #38f9d7 100%);
            color: white;
        }

        .chat-input {
            display: flex;
            gap: 10px;
        }

        .chat-input input {
            flex: 1;
        }

        .report {
            background: white;
            padding: 30px;
            border-radius: 15px;
            border: 3px solid #43e97b;
        }

        .report-section {
            margin: 20px 0;
            padding: 20px;
            background: linear-gradient(135deg, #e0f7fa 0%, #e1f5fe 100%);
            border-radius: 10px;
        }

        .nav-buttons {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            margin: 20px 0;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>🏃‍♀️ My AI Body Care Assistant</h1>
            <p>ผู้ช่วยดูแลสุขภาพส่วนบุคคลของคุณ</p>
        </div>

        <div class="content">
            <!-- Section 1: แบบฟอร์มข้อมูลส่วนตัว -->
            <div class="section active" id="profile-section">
                <h2>📝 กรอกข้อมูลส่วนตัว</h2>
                <div class="form-group">
                    <label>อายุ (ปี)</label>
                    <input type="number" id="age" placeholder="เช่น 25">
                </div>
                <div class="form-group">
                    <label>เพศ</label>
                    <select id="gender">
                        <option value="">เลือกเพศ</option>
                        <option value="male">ชาย</option>
                        <option value="female">หญิง</option>
                    </select>
                </div>
                <div class="form-group">
                    <label>น้ำหนัก (กิโลกรัม)</label>
                    <input type="number" id="weight" placeholder="เช่น 65">
                </div>
                <div class="form-group">
                    <label>ส่วนสูง (เซนติเมตร)</label>
                    <input type="number" id="height" placeholder="เช่น 170">
                </div>
                <div class="form-group">
                    <label>ระดับกิจกรรมในชีวิตประจำวัน</label>
                    <select id="activity">
                        <option value="">เลือกระดับกิจกรรม</option>
                        <option value="1.2">นั่งทำงาน ไม่ค่อยเคลื่อนไหว</option>
                        <option value="1.375">ออกกำลังกายเบาๆ 1-3 วัน/สัปดาห์</option>
                        <option value="1.55">ออกกำลังกายปานกลาง 3-5 วัน/สัปดาห์</option>
                        <option value="1.725">ออกกำลังกายหนัก 6-7 วัน/สัปดาห์</option>
                        <option value="1.9">ออกกำลังกายหนักมาก หรือทำงานหนัก</option>
                    </select>
                </div>
                <button class="btn" onclick="calculateCalories()">คำนวณแคลอรี่</button>
            </div>

            <!-- Section 2: แสดงผลแคลอรี่ -->
            <div class="section" id="calorie-section">
                <div class="result-card">
                    <h3>🔥 แคลอรี่ที่เหมาะสมต่อวัน</h3>
                    <h2 id="calorie-result">0</h2>
                    <p>กิโลแคลอรี่</p>
                </div>
                <div class="nav-buttons">
                    <button class="btn" onclick="showSection('menu-section')">🍽️ แนะนำเมนูอาหาร</button>
                    <button class="btn" onclick="showSection('exercise-section')">💪 แนะนำท่าออกกำลังกาย</button>
                    <button class="btn" onclick="showSection('chat-section')">💬 คุยกับ AI ผู้เชี่ยวชาญ</button>
                    <button class="btn btn-secondary" onclick="generateReport()">📊 สรุปรายงาน</button>
                </div>
            </div>

            <!-- Section 3: แนะนำเมนูอาหาร -->
            <div class="section" id="menu-section">
                <h2>🍽️ แนะนำเมนูอาหาร</h2>
                <div class="menu-grid" id="menu-list"></div>
                <button class="btn btn-secondary" onclick="showSection('calorie-section')">← กลับ</button>
            </div>

            <!-- Section 4: แนะนำท่าออกกำลังกาย -->
            <div class="section" id="exercise-section">
                <h2>💪 แนะนำท่าออกกำลังกาย</h2>
                <div id="exercise-list"></div>
                <button class="btn btn-secondary" onclick="showSection('calorie-section')">← กลับ</button>
            </div>

            <!-- Section 5: คุยกับ AI -->
            <div class="section" id="chat-section">
                <h2>💬 คุยกับ AI ผู้เชี่ยวชาญ</h2>
                <div class="chat-box" id="chat-box">
                    <div class="message ai-message">สวัสดีค่ะ! ฉันคือ AI ผู้ช่วยด้านสุขภาพ มีอะไรให้ช่วยไหมคะ?</div>
                </div>
                <div class="chat-input">
                    <input type="text" id="chat-input" placeholder="พิมพ์ข้อความของคุณ...">
                    <button class="btn" onclick="sendMessage()">ส่ง</button>
                </div>
                <button class="btn btn-secondary" onclick="showSection('calorie-section')" style="margin-top: 20px;">← กลับ</button>
            </div>

            <!-- Section 6: รายงานสรุป -->
            <div class="section" id="report-section">
                <div class="report">
                    <h2 style="text-align: center; color: #43e97b;">📊 รายงานสรุปสุขภาพส่วนบุคคล</h2>
                    <div id="report-content"></div>
                </div>
                <button class="btn btn-secondary" onclick="showSection('calorie-section')" style="margin-top: 20px;">← กลับ</button>
                <button class="btn" onclick="window.print()" style="margin-top: 20px;">🖨️ พิมพ์รายงาน</button>
            </div>
        </div>
    </div>

    <script>
        let userData = {};

        function showSection(sectionId) {
            document.querySelectorAll('.section').forEach(s => s.classList.remove('active'));
            document.getElementById(sectionId).classList.add('active');
        }

        function calculateCalories() {
            const age = parseInt(document.getElementById('age').value);
            const gender = document.getElementById('gender').value;
            const weight = parseFloat(document.getElementById('weight').value);
            const height = parseFloat(document.getElementById('height').value);
            const activity = parseFloat(document.getElementById('activity').value);

            if (!age || !gender || !weight || !height || !activity) {
                alert('กรุณากรอกข้อมูลให้ครบทุกช่อง');
                return;
            }

            // สูตร Mifflin-St Jeor
            let bmr;
            if (gender === 'male') {
                bmr = (10 * weight) + (6.25 * height) - (5 * age) + 5;
            } else {
                bmr = (10 * weight) + (6.25 * height) - (5 * age) - 161;
            }

            const tdee = Math.round(bmr * activity);

            userData = { age, gender, weight, height, activity, calories: tdee, bmr: Math.round(bmr) };

            document.getElementById('calorie-result').textContent = tdee;
            showSection('calorie-section');
            generateMenuSuggestions();
            generateExerciseSuggestions();
        }

        function generateMenuSuggestions() {
            const menus = [
                { name: 'ข้าวกล้องผัดผักรวม', cal: 350, protein: '12g', desc: 'อุดมด้วยใยอาหาร วิตามินและแร่ธาตุ' },
                { name: 'สลัดไก่ย่าง', cal: 280, protein: '30g', desc: 'โปรตีนสูง ไขมันต่ำ เหมาะกับการลดน้ำหนัก' },
                { name: 'ปลาแซลมอนย่าง', cal: 400, protein: '35g', desc: 'อุดมไปด้วย Omega-3 ดีต่อหัวใจ' },
                { name: 'ไข่ขาวกับผักโขม', cal: 180, protein: '20g', desc: 'โปรตีนสูง แคลอรี่ต่ำ' },
                { name: 'ข้าวเหนียวมะม่วง (เวอร์ชันสุขภาพ)', cal: 320, protein: '5g', desc: 'ใช้น้ำตาลน้อย กะทิไขมันต่ำ' },
                { name: 'ต้มยำกุ้งน้ำใส', cal: 200, protein: '18g', desc: 'ต่อแคลอรี่ อุดมโปรตีน' }
            ];

            const menuList = document.getElementById('menu-list');
            menuList.innerHTML = menus.map(menu => `
                <div class="menu-item">
                    <h3>${menu.name}</h3>
                    <p><strong>🔥 ${menu.cal} แคลอรี่</strong></p>
                    <p><strong>💪 โปรตีน ${menu.protein}</strong></p>
                    <p>${menu.desc}</p>
                </div>
            `).join('');
        }

        function generateExerciseSuggestions() {
            const exercises = [
                { name: 'วิ่งเหยาะๆ', duration: '30 นาที', cal: 300, desc: 'เผาผลาญไขมัน เสริมสร้างระบบหัวใจและหลอดเลือด' },
                { name: 'Planks', duration: '3 เซต (แต่ละเซต 1 นาที)', cal: 100, desc: 'เสริมสร้างกล้ามเนื้อหน้าท้องและแก่นกลางลำตัว' },
                { name: 'สควอท (Squats)', duration: '3 เซต (แต่ละเซต 15 ครั้ง)', cal: 150, desc: 'เสริมสร้างกล้ามเนื้อขาและสะโพก' },
                { name: 'ว่ายน้ำ', duration: '30 นาที', cal: 350, desc: 'ออกกำลังกายแบบไม่กระทบกระเทือนข้อต่อ ดีต่อหัวใจ' },
                { name: 'โยคะ', duration: '45 นาที', cal: 180, desc: 'ยืดเหยียดกล้ามเนื้อ ผ่อนคลายจิตใจ' },
                { name: 'ปั่นจักรยาน', duration: '40 นาที', cal: 320, desc: 'เสริมสร้างกล้ามเนื้อขา เผาผลาญแคลอรี่สูง' }
            ];

            const exerciseList = document.getElementById('exercise-list');
            exerciseList.innerHTML = exercises.map(ex => `
                <div class="exercise-item">
                    <h3>${ex.name}</h3>
                    <p><strong>⏱️ ${ex.duration}</strong></p>
                    <p><strong>🔥 เผาผลาญ ~${ex.cal} แคลอรี่</strong></p>
                    <p>${ex.desc}</p>
                </div>
            `).join('');
        }

        function sendMessage() {
            const input = document.getElementById('chat-input');
            const message = input.value.trim();
            
            if (!message) return;

            const chatBox = document.getElementById('chat-box');
            chatBox.innerHTML += `<div class="message user-message">${message}</div>`;
            input.value = '';

            // AI Response
            setTimeout(() => {
                const responses = [
                    'ขอแนะนำให้ทานอาหารที่มีโปรตีนสูงและดื่มน้ำให้เพียงพอนะคะ!',
                    'การออกกำลังกายสม่ำเสมอ 3-5 ครั้งต่อสัปดาห์จะช่วยให้สุขภาพดีขึ้นค่ะ',
                    'อย่าลืมพักผ่อนให้เพียงพอ 7-8 ชั่วโมงต่อวันนะคะ',
                    'ลองเพิ่มผักและผลไม้ในมื้ออาหารของคุณดูค่ะ',
                    'การจัดการความเครียดก็สำคัญนะคะ ลองทำสมาธิหรือโยคะดูค่ะ'
                ];
                const randomResponse = responses[Math.floor(Math.random() * responses.length)];
                chatBox.innerHTML += `<div class="message ai-message">${randomResponse}</div>`;
                chatBox.scrollTop = chatBox.scrollHeight;
            }, 1000);

            chatBox.scrollTop = chatBox.scrollHeight;
        }

        document.getElementById('chat-input').addEventListener('keypress', function(e) {
            if (e.key === 'Enter') sendMessage();
        });

        function generateReport() {
            if (!userData.calories) {
                alert('กรุณากรอกข้อมูลและคำนวณแคลอรี่ก่อน');
                return;
            }

            const bmi = (userData.weight / Math.pow(userData.height / 100, 2)).toFixed(1);
            let bmiStatus = '';
            if (bmi < 18.5) bmiStatus = 'น้ำหนักต่ำกว่าเกณฑ์';
            else if (bmi < 23) bmiStatus = 'น้ำหนักปกติ';
            else if (bmi < 25) bmiStatus = 'น้ำหนักเกิน';
            else bmiStatus = 'อ้วน';

            const reportContent = `
                <div class="report-section">
                    <h3>👤 ข้อมูลส่วนตัว</h3>
                    <p><strong>อายุ:</strong> ${userData.age} ปี</p>
                    <p><strong>เพศ:</strong> ${userData.gender === 'male' ? 'ชาย' : 'หญิง'}</p>
                    <p><strong>น้ำหนัก:</strong> ${userData.weight} กก.</p>
                    <p><strong>ส่วนสูง:</strong> ${userData.height} ซม.</p>
                    <p><strong>BMI:</strong> ${bmi} (${bmiStatus})</p>
                </div>

                <div class="report-section">
                    <h3>🔥 ค่าพลังงานที่ต้องการ</h3>
                    <p><strong>BMR (อัตราการเผาผลาญพื้นฐาน):</strong> ${userData.bmr} แคลอรี่/วัน</p>
                    <p><strong>TDEE (พลังงานที่ใช้ทั้งวัน):</strong> ${userData.calories} แคลอรี่/วัน</p>
                </div>

                <div class="report-section">
                    <h3>🎯 คำแนะนำ</h3>
                    <p><strong>💧 ดื่มน้ำ:</strong> ${Math.round(userData.weight * 30)} มล./วัน</p>
                    <p><strong>🍗 โปรตีน:</strong> ${Math.round(userData.weight * 1.6)} - ${Math.round(userData.weight * 2.2)} กรัม/วัน</p>
                    <p><strong>💪 ออกกำลังกาย:</strong> อย่างน้อย 150 นาทีต่อสัปดาห์</p>
                    <p><strong>😴 นอนหลับ:</strong> 7-9 ชั่วโมงต่อคืน</p>
                </div>

                <div class="report-section">
                    <h3>✅ สรุป</h3>
                    <p>คุณควรรับประทานอาหารประมาณ ${userData.calories} แคลอรี่ต่อวัน เพื่อรักษาน้ำหนักปัจจุบัน 
                    หากต้องการลดน้ำหนัก ควรลดลง 300-500 แคลอรี่ต่อวัน พร้อมออกกำลังกายสม่ำเสมอ</p>
                </div>
            `;

            document.getElementById('report-content').innerHTML = reportContent;
            showSection('report-section');
        }
    </script>
</body>
</html>
