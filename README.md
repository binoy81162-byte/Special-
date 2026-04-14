<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For My Special Girl 💕</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            font-family: 'Georgia', serif;
            background: linear-gradient(135deg, #ff9a9e 0%, #fecfef 50%, #fecfef 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            overflow-x: hidden;
        }
        .container {
            max-width: 600px;
            text-align: center;
            padding: 40px 20px;
            animation: fadeIn 1s ease-in;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(30px); }
            to { opacity: 1; transform: translateY(0); }
        }
        h1 {
            font-size: 2.5em;
            color: #d63384;
            margin-bottom: 30px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.1);
        }
        .quote {
            background: rgba(255,255,255,0.9);
            padding: 30px;
            margin: 20px 0;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
            font-size: 1.3em;
            line-height: 1.6;
            color: #333;
            backdrop-filter: blur(10px);
            animation: slideIn 0.8s ease-out;
        }
        @keyframes slideIn {
            from { opacity: 0; transform: translateX(-50px); }
            to { opacity: 1; transform: translateX(0); }
        }
        .options {
            display: none;
            margin-top: 40px;
        }
        .btn {
            background: linear-gradient(45deg, #ff6b9d, #c44569);
            color: white;
            border: none;
            padding: 20px 40px;
            font-size: 1.2em;
            border-radius: 50px;
            cursor: pointer;
            margin: 15px;
            box-shadow: 0 8px 25px rgba(255,107,157,0.4);
            transition: all 0.3s ease;
            font-family: inherit;
        }
        .btn:hover {
            transform: translateY(-5px);
            box-shadow: 0 15px 35px rgba(255,107,157,0.6);
        }
        .proposal {
            display: none;
            margin-top: 40px;
        }
        .heart {
            font-size: 4em;
            animation: heartbeat 1.5s infinite;
        }
        @keyframes heartbeat {
            0% { transform: scale(1); }
            14% { transform: scale(1.3); }
            28% { transform: scale(1); }
            42% { transform: scale(1.3); }
            70% { transform: scale(1); }
        }
        .romantic-text {
            font-size: 1.5em;
            color: #d63384;
            margin: 20px 0;
            animation: fadeInUp 1s ease-out;
        }
        @keyframes fadeInUp {
            from { opacity: 0; transform: translateY(30px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .yes-btn {
            background: linear-gradient(45deg, #00b894, #00a085);
            font-size: 1.5em;
            padding: 25px 60px;
            margin-top: 30px;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>💖 Beautiful Words for You 💖</h1>
        
        <div id="quotes">
            <div class="quote">"In your eyes, I found my home. In your heart, I found my love." 💕</div>
            <div class="quote">"You are my sun, my moon, and all my stars." ✨</div>
            <div class="quote">"Every moment with you feels like a beautiful dream." 🌸</div>
            <div class="quote">"Your smile is my favorite reason to wake up every morning." ☀️</div>
        </div>

        <div id="options" class="options">
            <h2 style="color: #d63384; margin-bottom: 30px;">Now choose your favorite romantic moment:</h2>
            <button class="btn" onclick="showRomantic1()">🌹 Option 1: Our First Dance</button>
            <button class="btn" onclick="showRomantic2()">💫 Option 2: Stargazing Together</button>
        </div>

        <div id="romantic1" class="proposal" style="display: none;">
            <div class="heart">💃🕺</div>
            <div class="romantic-text">Remember our first dance under the moonlight? 
            Your hand in mine felt like forever began right there. 
            That moment made me realize you're my everything. 💖</div>
            <button class="btn yes-btn" onclick="showProposal()">Continue... ➡️</button>
        </div>

        <div id="romantic2" class="proposal" style="display: none;">
            <div class="heart">⭐🌌</div>
            <div class="romantic-text">Lying under the stars with you, I saw my entire universe. 
            Every star reminded me how lucky I am to have you. ✨</div>
            <button class="btn yes-btn" onclick="showProposal()">Continue... ➡️</button>
        </div>

        <div id="finalProposal" class="proposal" style="display: none;">
            <div class="heart">💝</div>
            <h2 style="color: #d63384; font-size: 2.5em; margin: 20px 0;">Will you be mine, girlfriend? 💍❤️</h2>
            <div style="font-size: 1.3em; color: #333; margin: 30px 0;">
                You've made every day magical. 
                I want to create countless more memories with you. 
                Say YES? 😍
            </div>
            <button class="btn yes-btn" onclick="celebrate()">YES! 💕</button>
        </div>
    </div>

    <script>
        // Auto-show quotes first, then options after 4 seconds
        setTimeout(() => {
            document.getElementById('quotes').style.display = 'none';
            document.getElementById('options').style.display = 'block';
        }, 4000);

        function showRomantic1() {
            document.getElementById('options').style.display = 'none';
            document.getElementById('romantic1').style.display = 'block';
        }

        function showRomantic2() {
            document.getElementById('options').style.display = 'none';
            document.getElementById('romantic2').style.display = 'block';
        }

        function showProposal() {
            document.querySelectorAll('.proposal').forEach(el => el.style.display = 'none');
            document.getElementById('finalProposal').style.display = 'block';
        }

        function celebrate() {
            alert('🎉 YAAAYYY! I love you so much! You made me the happiest person alive! 💖💖💖');
            // Optional: redirect or show more content
            document.body.innerHTML = '<div style="font-size: 3em; text-align: center; padding: 100px; color: #e91e63;">💕 YOU SAID YES! 💕<br><br>I LOVE YOU FOREVER! 😍❤️</div>';
        }
    </script>
</body>
</html>
