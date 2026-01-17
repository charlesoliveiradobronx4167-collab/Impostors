html
<!DOCTYPE html>
<html lang="ku" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Imposter Badini - Full Version</title>
    <style>
        * { -webkit-tap-highlight-color: transparent; box-sizing: border-box; }
        body {
            font-family: -apple-system, system-ui, sans-serif;
            background: #1a1a1a url('https://images.unsplash.com/photo-1441974231531-c6227db76b6e?ixlib=rb-1.2.1&auto=format&fit=crop&w=1351&q=80') no-repeat center center fixed;
            background-size: cover;
            color: white;
            margin: 0;
            padding: 15px;
            display: flex;
            justify-content: center;
        }
        .container {
            background: rgba(0, 0, 0, 0.85);
            width: 100%;
            max-width: 375px;
            padding: 20px;
            border-radius: 20px;
            backdrop-filter: blur(10px);
            margin-top: 10px;
        }
        h1 { color: #2ecc71; text-align: center; font-size: 24px; margin-bottom: 15px; }
        input, select {
            width: 100%;
            height: 45px;
            padding: 10px;
            border-radius: 10px;
            border: none;
            font-size: 16px;
            margin-bottom: 10px;
            background: white;
            color: black;
        }
        button {
            width: 100%;
            height: 45px;
            border-radius: 10px;
            border: none;
            font-weight: bold;
            font-size: 16px;
            cursor: pointer;
            margin-bottom: 8px;
        }
        .add-btn { background: #27ae60; color: white; }
        .start-btn { background: #e67e22; color: white; margin-top: 10px; }
        .reset-btn { background: #c0392b; color: white; margin-top: 20px; }
        .next-btn { background: #3498db; color: white; }
        
        .player-list { background: rgba(255,255,255,0.1); border-radius: 10px; margin-bottom: 10px; max-height: 150px; overflow-y: auto; }
        .player-item {
            display: flex;
            justify-content: space-between;
            padding: 10px;
            border-bottom: 1px solid rgba(255,255,255,0.1);
        }
        .card-display {
            background: #f1c40f;
            color: #2c3e50;
            height: 150px;
            border-radius: 15px;
            font-size: 22px;
            font-weight: bold;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 20px 0;
            text-align: center;
            padding: 10px;
        }
        .hidden { display: none !important; }
    </style>
</head>
<body>

<div class="container">
    <div id="setup-screen">
        <h1>🕵️‍♂️ یارییا خائین</h1>
        
        <select id="category-select">
            <option value="تەپاپێ">تەپاپێ (یاریزان و یانە)</option>
            <option value="کەسایەتی">کەسایەتیێن ناڤدار</option>
            <option value="تشتێن_ناڤمال">تشتێن ناڤ مالێ</option>
            <option value="خوارن">خوارن و ڤەخوارن</option>
            <option value="ئاژەڵ">ئاژەڵ</option>
            <option value="باژێر">باژێر و وەڵات</option>
            <option value="Random">تێکەل (هەمی پێکڤە)</option>
        </select>

        <input type="text" id="player-name" placeholder="ناڤێ یاریزانی..." enterkeyhint="done">
        <button type="button" class="add-btn" id="add-btn-id">زێدە بکە +</button>

        <div id="player-list-ui" class="player-list"></div>
        <button id="start-btn" class="start-btn hidden">دەستپێکرن ▶️</button>
    </div>

    <div id="game-screen" class="hidden">
        <h2 id="turn-name" style="color: #f1c40f; text-align: center;"></h2>
        <div id="card" class="card-display">نیشان بدە 👁️</div>
        <button id="next-player-btn" class="next-btn hidden">یێ دی لێ بدەت ⏭️</button>
        <div id="finish-area" class="hidden">
            <h3 style="color:#2ecc71; text-align:center">هەمییان دیت! ✅</h3>
            <button class="reset-btn" onclick="window.location.reload()">دوبارە یاری بکە 🔄</button>
        </div>
    </div>
</div>

<script>
    const data = {
        "تەپاپێ": [
            "Messi", "Ronaldo", "Neymar", "Mbappe", "Haaland", "Salah", "Benzema", "Vinicius", "Bellingham", "Lewandowski",
            "Real Madrid", "Barcelona", "Manchester City", "Liverpool", "Bayern Munich", "PSG", "Manchester United", "Arsenal",
            "Champions League", "World Cup", "تەپا پێ", "گۆڵچی", "حەکەم", "یاریگەهـ", "کۆپا ئەمریکا"
        ],
        "کەسایەتی": [
            "Charles Oliveira", "Elon Musk", "The Rock", "Khabib", "Jackie Chan", "MrBeast", "Spider-Man", "Batman", "Superman",
            "Iron Man", "Tom Cruise", "Justin Bieber", "Eminem", "Messi", "Ronaldo", "Khabib Nurmagomedov", "Conor McGregor",
            "Donald Trump", "Michael Jordan", "Will Smith", "Harry Potter"
        ],
        "تشتێن_ناڤمال": [
            "کورسی", "مێز", "تەلەفزیۆن", "سەلاجە", "سپلیت", "پەردە", "کەوچک", "چەتاڵ", "قاپ", "پەرداخ", "مەنجەڵ", "فڕن",
            "غەسالە", "جارۆکە", "کۆمپیوتەر", "مۆبایل", "ئێستیکان", "بەتانی", "بۆری", "ئاڤدەست", "دەوشەک"
        ],
        "خوارن": [
            "یاپراخ", "کفتە", "پیزا", "بەرگر", "بریانی", "کباب", "ساڤار", "شۆربە", "شیش کباب", "فەلافل", "مەقەلۆبە",
            "برنج و شۆربە", "ماسیا برژى", "مریشک", "پەتاتە", "زەڵاتە", "ماست", "کولا", "چای", "قەهوە", "ئاڤ"
        ],
        "ئاژەڵ": [
            "شێر", "پڵنگ", "فیل", "کەرۆشک", "پێشی", "سە", "ئەسپ", "میمیک", "کێسەل", "مار", "گورگ", "رێڤی", "ورچ",
            "چێڵ", "بزن", "مەهـ", "کەڵەشێر", "کەفۆک", "دایناسۆر", "نەهەنگ", "قورقورک"
        ],
        "باژێر": [
            "دهۆک", "هەولێر", "سلێمانی", "زاخۆ", "ئامێدی", "ئاکرێ", "بەغدا", "کەرکوک", "ئیستەنبوڵ", "دوبای", "پاریس",
            "لەندەن", "نیویۆرک", "مەککە", "مەدینە", "ئەڵمانیا", "تورکیا", "ئەمریکا", "کوردستان"
        ]
    };

    let players = [];
    let gameData = { imposterIndex: -1, word: "", currentIndex: 0 };

    document.getElementById('add-btn-id').addEventListener('click', function() {
        const input = document.getElementById('player-name');
        const name = input.value.trim();
        if (name) {
            players.push(name);
            input.value = "";
            renderPlayers();
        }
    });

    function renderPlayers() {
        const list = document.getElementById('player-list-ui');
        list.innerHTML = players.map((p, i) => `
            <div class="player-item">
                <span>${p}</span>
                <span style="color:#e74c3c; font-weight:bold" onclick="removePlayer(${i})">لادان</span>
            </div>
        `).join('');
        document.getElementById('start-btn').classList.toggle('hidden', players.length < 3);
    }

    window.removePlayer = function(i) {
        players.splice(i, 1);
        renderPlayers();
    };

    document.getElementById('start-btn').addEventListener('click', function() {
        const cat = document.getElementById('category-select').value;
        let list = [];
        if (cat === "Random") {
            Object.values(data).forEach(arr => list.push(...arr));
        } else {
            list = data[cat];
        }
        
        gameData.word = list[Math.floor(Math.random() * list.length)];
        gameData.imposterIndex = Math.floor(Math.random() * players.length);
        gameData.currentIndex = 0;
        document.getElementById('setup-screen').classList.add('hidden');
        document.getElementById('game-screen').classList.remove('hidden');
        document.getElementById('finish-area').classList.add('hidden');
        showTurn();
    });

    function showTurn() {
        document.getElementById('turn-name').innerText = "نۆکا ( " + players[gameData.currentIndex] + " )";
        const card = document.getElementById('card');
        card.innerText = "نیشان بدە 👁️";
        card.style.background = "#f1c40f";
        card.style.color = "#2c3e50";
        document.getElementById('next-player-btn').classList.add('hidden');
    }

    document.getElementById('card').addEventListener('click', function() {
        const card = this;
        if (gameData.currentIndex === gameData.imposterIndex) {
            card.innerText = "تو خائینی! 🤫";
            card.style.background = "#e74c3c";
            card.style.color = "white";
        } else {
            card.innerText = "پەیڤ: " + gameData.word;
            card.style.background = "#2ecc71";
            card.style.color = "white";
        }
        
        if (gameData.currentIndex < players.length - 1) {
            document.getElementById('next-player-btn').classList.remove('hidden');
        } else {
            document.getElementById('finish-area').classList.remove('hidden');
        }
    });

    document.getElementById('next-player-btn').addEventListener('click', function() {
        gameData.currentIndex++;
        showTurn();
    });
</script>

</body>
</html>
