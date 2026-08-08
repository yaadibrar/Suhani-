<!DOCTYPE html>
<html lang="pa">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Birthday Meri Jaan</title>
    
    <!-- Google Fonts for Romantic Handwriting Style -->
    <link href="https://fonts.googleapis.com/css2?family=Sacramento&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">

    <style>
        /* --- Global Styles --- */
        body {
            margin: 0;
            padding: 0;
            width: 100%;
            height: 100vh;
            font-family: 'Poppins', sans-serif;
            overflow: hidden; /* To keep animation contained */
            background: linear-gradient(to bottom right, #ffe6e6, #ffcccc);
            color: #555;
        }

        /* --- Animated Background (Falling Hearts) --- */
        .circles {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            overflow: hidden;
        }

        .circles li {
            position: absolute;
            display: block;
            list-style: none;
            width: 20px;
            height: 20px;
            background: rgba(255, 77, 77, 0.4);
            animation: animate 25s linear infinite;
            bottom: -150px;
            border-radius: 50%;
        }

        .circles li::before {
            content: '❤️';
            position: absolute;
            font-size: 15px;
            color: #ffcccc;
        }

        /* Generating random positions and animation times for hearts */
        .circles li:nth-child(1) { left: 25%; width: 80px; height: 80px; animation-delay: 0s; }
        .circles li:nth-child(2) { left: 10%; width: 20px; height: 20px; animation-delay: 2s; animation-duration: 12s; }
        .circles li:nth-child(3) { left: 70%; width: 20px; height: 20px; animation-delay: 4s; }
        .circles li:nth-child(4) { left: 40%; width: 60px; height: 60px; animation-delay: 0s; animation-duration: 18s; }
        .circles li:nth-child(5) { left: 65%; width: 20px; height: 20px; animation-delay: 0s; }
        .circles li:nth-child(6) { left: 75%; width: 110px; height: 110px; animation-delay: 3s; }
        .circles li:nth-child(7) { left: 35%; width: 150px; height: 150px; animation-delay: 7s; }
        .circles li:nth-child(8) { left: 50%; width: 25px; height: 25px; animation-delay: 15s; animation-duration: 45s; }
        .circles li:nth-child(9) { left: 20%; width: 15px; height: 15px; animation-delay: 2s; animation-duration: 35s; }
        .circles li:nth-child(10) { left: 85%; width: 150px; height: 150px; animation-delay: 0s; animation-duration: 11s; }

        @keyframes animate {
            0% { transform: translateY(0) rotate(0deg); opacity: 1; border-radius: 50%; }
            100% { transform: translateY(-1000px) rotate(720deg); opacity: 0; border-radius: 50%; }
        }

        /* --- Pages Common Style --- */
        .page {
            position: absolute;
            width: 100%;
            height: 100%;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            text-align: center;
            background: transparent; /* Needed for background hearts to show */
            z-index: 1;
        }

        /* --- Typography --- */
        h1 {
            font-family: 'Sacramento', cursive; /* The beautiful handwriting font */
            font-size: 6rem;
            color: #ff3333;
            margin: 0 0 10px 0;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.1);
        }

        h2 { font-weight: 400; color: #666; margin-bottom: 20px; font-size: 1.5rem;}

        /* --- Login Page Specific --- */
        #login-page { z-index: 10; } /* On top of hearts */
        .dog-icon { font-size: 100px; margin-bottom: 10px; }
        
        input[type="password"] {
            padding: 15px;
            font-size: 18px;
            border: 2px solid #ffcccc;
            border-radius: 30px;
            outline: none;
            width: 250px;
            text-align: center;
            background: rgba(255, 255, 255, 0.8);
        }

        .enter-btn {
            margin-top: 20px;
            padding: 12px 30px;
            font-size: 18px;
            background: linear-gradient(to right, #ff4d4d, #ff9999);
            color: white;
            border: none;
            border-radius: 30px;
            cursor: pointer;
            transition: transform 0.2s;
            font-family: 'Poppins', sans-serif;
            box-shadow: 0 4px 10px rgba(255, 77, 77, 0.3);
        }

        .enter-btn:hover { transform: scale(1.05); }

        /* --- Main Page Specific --- */
        #main-page { display: none; /* Hidden by default */ }

        /* Modern Photo Frame */
        .slideshow-container {
            position: relative;
            width: 320px;
            height: 320px;
            margin: 10px auto;
            border-radius: 50%; /* Circular frame */
            box-shadow: 0 10px 30px rgba(0,0,0,0.15);
            overflow: hidden;
            border: 8px solid white;
            background: white;
        }

        .slideshow-container img {
            width: 100%;
            height: 100%;
            object-fit: cover; /* Ensures photo covers area without stretching */
            position: absolute;
            top: 0;
            left: 0;
            opacity: 0;
            transition: opacity 1s ease-in-out;
        }

        .slideshow-container img.active { opacity: 1; }

        /* Surprise Letter */
        .envelope-icon {
            font-size: 50px;
            margin-top: 15px;
            cursor: pointer;
            transition: transform 0.3s;
            color: #ff4d4d;
        }

        .envelope-icon:hover { transform: translateY(-5px); }

        #letter-content {
            display: none;
            background: rgba(255, 255, 255, 0.9);
            padding: 30px;
            border-radius: 20px;
            margin-top: 20px;
            width: 80%;
            max-width: 600px;
            box-shadow: 0 5px 20px rgba(0,0,0,0.1);
            font-size: 1.1rem;
            line-height: 1.8;
            color: #444;
            max-height: 300px; /* Scrollable if too long */
            overflow-y: auto;
            text-align: left;
        }

        /* Scrollbar styling */
        #letter-content::-webkit-scrollbar { width: 8px; }
        #letter-content::-webkit-scrollbar-track { background: #f1f1f1; border-radius: 10px; }
        #letter-content::-webkit-scrollbar-thumb { background: #ffcccc; border-radius: 10px; }

        /* Helper text */
        .tap-text { font-size: 0.9rem; color: #999; margin-top: 5px;}

    </style>
</head>
<body>

    <!-- Background Hearts Animation -->
    <ul class="circles">
        <li></li><li></li><li></li><li></li><li></li><li></li><li></li><li></li><li></li><li></li>
    </ul>

    <!-- --- PAGE 1: Password Page --- -->
    <div id="login-page" class="page">
        <div class="dog-icon">🐶</div>
        <h2>ਪਾਸਵਰਡ ਦੱਸੋ ਮੇਰੀ ਜਾਨ!</h2>
        <input type="password" id="password-input" placeholder="❤️♾️♾️❤️">
        <br>
        <button class="enter-btn" onclick="checkPassword()">ਐਂਟਰ</button>
        <p id="error-msg" style="color:red; display:none;">ਗਲਤ ਪਾਸਵਰਡ! ਦੁਬਾਰਾ ਕੋਸ਼ਿਸ਼ ਕਰੋ।</p>
    </div>

    <!-- --- PAGE 2: Main Surprise Page --- -->
    <div id="main-page" class="page">
        
        <!-- Background Music (Autoplay) -->
        <!-- Replace 'YOUR_SONG_ID_EMBED' with the actual YouTube embed ID -->
        <iframe width="0" height="0" src="https://www.youtube.com/embed/xuSyp-yTuMg?autoplay=1&loop=1&playlist=xuSyp-yTuMg" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

        <h1>Happy Birthday Mishriye!</h1>

        <!-- Photo Slideshow -->
        <div class="slideshow-container">
            <!-- Replace # with your actual Image URLs -->
            <img src="https://ibb.co/1tgrRrFW" class="active" alt="Photo 1">
            <img src="https://ibb.co/8n8gqgFm" alt="Photo 2">
            <img src="https://ibb.co/Nn7g8Ttn" alt="Photo 3">
        </div>

        <!-- Surprise Letter Envelope -->
        <div class="envelope-icon" onclick="toggleLetter()">💌</div>
        <p class="tap-text">ਸਰਪ੍ਰਾਈਜ਼ ਦੇਖਣ ਲਈ ਇੱਥੇ ਕਲਿੱਕ ਕਰੋ</p>

        <!-- The Letter Content -->
        <div id="letter-content">
            <p>ਜਨਮ ਦਿਨ ਦੀਆਂ ਬਹੁਤ ਬਹੁਤ ਮੁਬਾਰਕਾਂ ਖੰਡ ਜੀ। ਬਵ ਯੂ ਵੈਰੀ ਮੱਚ। ਤੂੰ ਮੇਰੀ ਜ਼ਿੰਦਗੀ ਦਾ ਅਜਿਹਾ ਹਿੱਸਾ ਏ ਜਿਸ ਦੇ ਬਿਨਾਂ ਮੈਂ ਅਧੂਰਾ ਹਾਂ। ਤੂੰ ਮੇਰੇ ਹੱਸਣ ਦੀ ਵੀ ਵਜ੍ਹਾ ਏ, ਕਦੇ ਰੋਕੇ ਨਾ ਦਵਾਉਣ ਵਾਲੇ ਨੂੰ ਰਵਾਉਣ ਵਾਲੀ ਵੀ ਤੂੰ ਏ ਤੇ ਤੂੰ ਮੇਰੀ ਜਾਨ ਵੀ ਏ। ਮੈਂ ਇਹ ਦੇਖ ਤੇਰੇ ਤੇ ਬਹੁਤ ਪ੍ਰਾਊਡ ਫੀਲ ਕਰਦਾ ਵੀ ਤੂੰ ਕਿਵੇਂ ਆਵਦੀ ਫੈਮਲੀ ਨੂੰ ਮੈਨੇਜ ਕਰ ਰਹੀ ਏ। ਤੇਰੇ ਹਰ ਦੁੱਖ ਸੁੱਖ ਵਿੱਚ ਮੈਂ ਤੇਰੇ ਨਾਲ ਅਤੇ ਰਹਾਂਗਾ ਵੀ। ਮੈਂ ਪਰਮਾਤਮਾ ਤੋਂ ਦੁਆ ਕਰਦਾ ਕਿ ਤੇਰਾ ਅਗਲਾ ਜਨਮ ਦਿਨ ਤੂੰ ਸਰਕਾਰੀ ਸਕੂਲ ਦੇ ਟੀਚੰਗ ਰੂਮ ਵਿੱਚ ਮਨਾਵੇ। ਅੱਜ ਪੰਜਵੀਂ ਵਾਰ ਤੈਨੂੰ ਜਨਮ ਦਿਨ ਵਿਸ਼ ਕਰ ਰਿਹਾਂ ਪਰ ਤੇਰੇ ਲਈ ਮੇਰਾ ਪਿਆਰ ਅੱਜ ਤੋਂ ਪੰਜ ਸਾਲ ਪਹਿਲਾਂ ਵਾਲੇ Devil ਤੋਂ ਵੀ ਵੱਧ ਕੇ ਆ। ਬਸ ਹੁਣ ਮੈਂ ਬਹੁਤਾ ਜਾਹਿਰ ਨਹੀਂ ਕਰ ਪਾਉਂਦਾ। ਬਟ ਆਈ ਨੋ ਯੂ ਨੋ ਇਟ ਵੈਰੀ ਵੈਲ। ਲਵ ਜੂ ਬਹੁਤ ਬਹੁਤ ਬਹੁਤ ਜਿਆਦਾ। ਆਈ ਹੋਪ ਤੈਨੂੰ ਮੇਰਾ ਇਹ ਯੂਨੀਕ ਤਰੀਕਾ ਪਸੰਦ ਆਇਆ ਹੋਵੇ 😘😘😘😘</p>
            <p style="text-align: center; font-weight: bold; margin-top: 20px;">Buv you Meri Mishriye ❤️</p>
        </div>

    </div>

    <!-- --- JavaScript --- -->
    <script>
        // 1. Password Logic
        function checkPassword() {
            const input = document.getElementById('password-input').value;
            const correctPass = "❤️♾️♾️❤️"; // Your specified password

            if (input === correctPass) {
                document.getElementById('login-page').style.display = 'none';
                document.getElementById('main-page').style.display = 'flex';
                startSlideshow();
            } else {
                const errorMsg = document.getElementById('error-msg');
                errorMsg.style.display = 'block';
                setTimeout(() => { errorMsg.style.display = 'none'; }, 3000);
            }
        }

        // Allow 'Enter' key to submit password
        document.getElementById("password-input")
            .addEventListener("keypress", function(event) {
            if (event.key === "Enter") {
                checkPassword();
            }
        });

        // 2. Slideshow Logic
        function startSlideshow() {
            let images = document.querySelectorAll('.slideshow-container img');
            let currentImageIndex = 0;
            
            // Show first image immediately
            images[currentImageIndex].classList.add('active');

            setInterval(() => {
                images[currentImageIndex].classList.remove('active');
                
