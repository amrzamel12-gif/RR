<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <!-- تعديل لمنع التكبير التلقائي في الآيفون عند الكتابة -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Christmas Surprise 2026</title>
    
    <!-- إضافة أيقونة لشاشة الآيفون في حال حفظ الرابط -->
    <link rel="apple-touch-icon" href="emoji.slack-edge.com">

    <style>
        body {
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: radial-gradient(circle, #b30000, #4d0000);
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            overflow: hidden;
            /* منع السحب لأسفل لتحديث الصفحة في الآيفون */
            overscroll-behavior-y: contain;
        }

        .container {
            background-color: #fff9f5;
            width: 85%;
            max-width: 350px;
            padding: 30px 20px;
            border-radius: 40px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.5);
            text-align: center;
            position: relative;
            /* تأثير ظهور ناعم */
            animation: fadeIn 1s ease-in;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .year-badge {
            background-color: #b32d2e;
            color: white;
            padding: 5px 20px;
            border-radius: 20px;
            display: inline-block;
            font-weight: bold;
            margin-bottom: 20px;
        }

        .emoji-header {
            font-size: 50px;
            margin-bottom: 10px;
        }

        h2 {
            color: #b32d2e;
            font-family: 'Georgia', serif;
            font-size: 28px;
            margin-bottom: 20px;
            margin-top: 10px;
        }

        input[type="password"] {
            width: 80%;
            padding: 12px;
            border: 2px solid #ffccd2;
            border-radius: 25px;
            text-align: center;
            margin-bottom: 15px;
            outline: none;
            /* لتحسين شكل الإدخال في الآيفون */
            -webkit-appearance: none;
            font-size: 16px; /* حجم 16 يمنع الزووم التلقائي في سفاري */
        }

        .unlock-btn {
            background: linear-gradient(to bottom, #b32d2e, #801a1b);
            color: white;
            border: none;
            padding: 12px 40px;
            border-radius: 25px;
            font-size: 18px;
            cursor: pointer;
            box-shadow: 0 4px 15px rgba(0,0,0,0.2);
            transition: 0.3s;
            -webkit-tap-highlight-color: transparent; /* إزالة الوميض الأزرق عند الضغط في الآيفون */
        }

        .unlock-btn:active {
            transform: scale(0.95);
        }

        #message-screen {
            display: none;
            color: #4d0000;
            animation: fadeIn 0.8s ease-in;
        }

        .main-title {
            color: #b32d2e;
            font-size: 24px;
            font-weight: bold;
            margin-bottom: 20px;
        }

        .love-letter {
            line-height: 1.8;
            font-size: 16px;
        }

        .lights {
            position: absolute;
            top: -15px;
            width: 100%;
            display: flex;
            justify-content: space-around;
            left: 0;
        }
        .light {
            width: 12px;
            height: 12px;
            border-radius: 50%;
            animation: blink 1s infinite alternate;
        }
        .red { background: red; box-shadow: 0 0 10px red; animation-delay: 0s; }
        .green { background: green; box-shadow: 0 0 10px green; animation-delay: 0.2s; }
        .yellow { background: yellow; box-shadow: 0 0 10px yellow; animation-delay: 0.4s; }

        @keyframes blink {
            from { opacity: 1; }
            to { opacity: 0.3; }
        }
    </style>
</head>
<body>

    <div class="container">
        <div class="lights">
            <div class="light green"></div>
            <div class="light yellow"></div>
            <div class="light red"></div>
            <div class="light green"></div>
            <div class="light yellow"></div>
        </div>

        <div id="login-screen">
            <div class="year-badge">2026</div>
            <div class="emoji-header">🎄</div>
            <h2>Christmas</h2>
            <p style="color: #888; font-style: italic; margin-bottom: 10px;">أدخلي الرقم السري</p>
            <input type="password" id="passInput" placeholder="Password" inputmode="numeric">
            <br>
            <button class="unlock-btn" onclick="unlock()">🔓 فتح المفاجأة</button>
            <div style="margin-top: 25px; font-size: 20px;">
                ☃️ 💝 🎅 🎁 🎄
            </div>
        </div>

        <div id="message-screen">
            <div style="font-size: 40px; margin-bottom: 10px;">💌</div>
            <div class="main-title">يا نور عيني</div>
            <div class="love-letter">
                أحلى حد هدخل معاه السنة الجديدة 2026<br>
                ربنا يخليكي ليا يارب.. <br>
                هتبقى أحلى سنة لأننا مع بعض <br>
                وأنا داخلها وأنا معايا أغلى حد بحبه <br>
                أنتي سبب فرحي وضحكتي وكل حاجة حلوة <br>
                <b style="font-size: 22px; display: block; margin-top: 10px;">بحبك</b>
            </div>
            <p style="color: #b32d2e; margin-top: 20px; cursor: pointer; font-weight: bold;">اضغطي هنا لرؤية ذكرياتنا 📸</p>
        </div>
    </div>

    <script>
        function unlock() {
            const pass = document.getElementById('passInput').value;
            // الباسورد الخاص بك: 13102022
            if(pass === "13102022") {
                document.getElementById('login-screen').style.display = 'none';
                document.getElementById('message-screen').style.display = 'block';
            } else {
                alert("الرقم السري غير صحيح يا حبيبتي، جربي تاني ❤️");
            }
        }

        // تفعيل الضغط على زر Enter من الكيبورد
        document.getElementById("passInput").addEventListener("keyup", function(event) {
            if (event.key === "Enter") {
                unlock();
            }
        });
    </script>
</body>
</html>
