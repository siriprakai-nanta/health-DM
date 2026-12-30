<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kindee Health - กินดี สุขภาพดี</title>
    <link href="https://fonts.googleapis.com/css2?family=Prompt:wght@300;400;600&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Prompt', sans-serif;
        }

        body {
            background-color: #f4f9f4;
            color: #333;
            line-height: 1.6;
        }

        /* Navbar */
        header {
            background-color: #2e7d32;
            color: white;
            padding: 1rem 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }

        .logo {
            font-size: 1.5rem;
            font-weight: 600;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin-left: 20px;
            transition: opacity 0.3s;
        }

        nav a:hover {
            opacity: 0.8;
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(135deg, #43a047, #81c784);
            color: white;
            text-align: center;
            padding: 80px 20px;
        }

        .hero h1 {
            font-size: 2.5rem;
            margin-bottom: 15px;
        }

        .hero p {
            font-size: 1.2rem;
            margin-bottom: 25px;
        }

        .btn {
            background-color: #fff;
            color: #2e7d32;
            padding: 10px 25px;
            border: none;
            border-radius: 25px;
            font-size: 1rem;
            font-weight: 600;
            cursor: pointer;
            text-decoration: none;
            transition: transform 0.2s;
            display: inline-block;
        }

        .btn:hover {
            transform: scale(1.05);
        }

        /* Container */
        .container {
            max-width: 1100px;
            margin: 40px auto;
            padding: 0 20px;
        }

        h2.section-title {
            text-align: center;
            color: #2e7d32;
            margin-bottom: 30px;
            font-size: 2rem;
        }

        /* Menu Cards */
        .menu-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 20px;
        }

        .card {
            background: white;
            border-radius: 12px;
            overflow: hidden;
            box-shadow: 0 4px 10px rgba(0,0,0,0.05);
            transition: transform 0.3s;
        }

        .card:hover {
            transform: translateY(-5px);
        }

        .card-content {
            padding: 20px;
        }

        .card h3 {
            color: #2e7d32;
            margin-bottom: 10px;
        }

        .tag {
            display: inline-block;
            background: #e8f5e9;
            color: #2e7d32;
            padding: 3px 10px;
            border-radius: 15px;
            font-size: 0.85rem;
            margin-top: 10px;
        }

        /* BMI Calculator */
        .bmi-section {
            background: white;
            padding: 30px;
            border-radius: 12px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.05);
            max-width: 500px;
            margin: 0 auto;
        }

        .form-group {
            margin-bottom: 15px;
        }

        .form-group label {
            display: block;
            margin-bottom: 5px;
            font-weight: 600;
        }

        .form-group input {
            width: 100%;
            padding: 10px;
            border: 1px solid #ccc;
            border-radius: 8px;
            font-size: 1rem;
        }

        .btn-calc {
            width: 100%;
            background-color: #2e7d32;
            color: white;
            padding: 12px;
            border: none;
            border-radius: 8px;
            font-size: 1rem;
            cursor: pointer;
            margin-top: 10px;
        }

        .btn-calc:hover {
            background-color: #1b5e20;
        }

        #result {
            margin-top: 20px;
            text-align: center;
            font-size: 1.1rem;
            font-weight: 600;
            padding: 10px;
            border-radius: 8px;
        }

        /* Footer */
        footer {
            background-color: #2e7d32;
            color: white;
            text-align: center;
            padding: 20px;
            margin-top: 50px;
        }
    </style>
</head>
<body>

    <header>
        <div class="logo">🥗 Kindee Health</div>
        <nav>
            <a href="#home">หน้าแรก</a>
            <a href="#menu">เมนูสุขภาพ</a>
            <a href="#bmi">คำนวณ BMI</a>
        </nav>
    </header>

    <section class="hero" id="home">
        <h1>กินดี สุขภาพดี เริ่มต้นได้ที่นี่</h1>
        <p>รวมเมนูอาหารคลีน โภชนาการสมดุล และเครื่องมือดูแลสุขภาพสำหรับคุณ</p>
        <a href="#bmi" class="btn">ลองคำนวณ BMI เลย</a>
    </section>

    <div class="container" id="menu">
        <h2 class="section-title">เมนูแนะนำประจำวัน</h2>
        <div class="menu-grid">
            <div class="card">
                <div class="card-content">
                    <h3>สลัดอกไก่ย่างงาคั่ว</h3>
                    <p>โปรตีนสูง ไขมันต่ำ พร้อมผักสลัดออร์แกนิกสดกรอบและน้ำสลัดงาคั่วสูตรโซเดียมต่ำ</p>
                    <span class="tag">320 kcal</span>
                    <span class="tag">โปรตีนสูง</span>
                </div>
            </div>
            <div class="card">
                <div class="card-content">
                    <h3>ข้าวไรซ์เบอร์รี่แซลมอนย่าง</h3>
                    <p>อุดมไปด้วยโอเมก้า 3 จากปลาแซลมอนนอร์เวย์ ทานคู่กับข้าวไรซ์เบอร์รี่และบรอกโคลีนึ่ง</p>
                    <span class="tag">450 kcal</span>
                    <span class="tag">ไขมันดี</span>
                </div>
            </div>
            <div class="card">
                <div class="card-content">
                    <h3>สมูทตี้โบวล์เบอร์รี่รวม</h3>
                    <p>สดชื่นด้วยสารต้านอนุมูลอิสระจากเบอร์รี่รวม โรยหน้าด้วยกราโนล่าและเมล็ดเจีย</p>
                    <span class="tag">280 kcal</span>
                    <span class="tag">ไฟเบอร์สูง</span>
                </div>
            </div>
        </div>
    </div>

    <div class="container" id="bmi">
        <h2 class="section-title">คำนวณค่าดัชนีมวลกาย (BMI)</h2>
        <div class="bmi-section">
            <div class="form-group">
                <label for="weight">น้ำหนัก (กิโลกรัม)</label>
                <input type="number" id="weight" placeholder="เช่น 60">
            </div>
            <div class="form-group">
                <label for="height">ส่วนสูง (เซนติเมตร)</label>
                <input type="number" id="height" placeholder="เช่น 170">
            </div>
            <button class="btn-calc" onclick="calculateBMI()">คำนวณ BMI</button>
            <div id="result"></div>
        </div>
    </div>

    <footer>
        <p>&copy; 2026 Kindee Health. กินดี ชีวิตดี</p>
    </footer>

    <script>
        function calculateBMI() {
            const weight = parseFloat(document.getElementById('weight').value);
            const heightCm = parseFloat(document.getElementById('height').value);
            const resultDiv = document.getElementById('result');

            if (!weight || !heightCm || weight <= 0 || heightCm <= 0) {
                resultDiv.style.backgroundColor = '#ffebee';
                resultDiv.style.color = '#c62828';
                resultDiv.innerText = 'กรุณากรอกน้ำหนักและส่วนสูงให้ถูกต้อง';
                return;
            }

            const heightM = heightCm / 100;
            const bmi = (weight / (heightM * heightM)).toFixed(2);
            let status = '';
            let bgColor = '#e8f5e9';
            let textColor = '#2e7d32';

            if (bmi < 18.5) {
                status = 'น้ำหนักน้อย / ผอม';
                bgColor = '#fff3e0';
                textColor = '#ef6c00';
            } else if (bmi < 23) {
                status = 'ปกติ (สุขภาพดี)';
            } else if (bmi < 25) {
                status = 'ท้วม / เริ่มอ้วน';
                bgColor = '#fff3e0';
                textColor = '#ef6c00';
            } else {
                status = 'อ้วน';
                bgColor = '#ffebee';
                textColor = '#c62828';
            }

            resultDiv.style.backgroundColor = bgColor;
            resultDiv.style.color = textColor;
            resultDiv.innerText = `ค่า BMI ของคุณคือ ${bmi} (${status})`;
        }
    </script>

</body>
</html>
