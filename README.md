index.html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Даша · 5 экранов</title>
    <style>
        /* сброс и базовые стили */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background: #0b0b0f;
            color: #f0e9e9;
            font-family: 'Segoe UI', Roboto, system-ui, -apple-system, sans-serif;
            overflow-x: hidden;
            line-height: 1.5;
        }

        /* фон с взлетающими сердечками (фиксированный слой) */
        .hearts-bg {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 0;
            overflow: hidden;
        }

        .hearts-bg span {
            position: absolute;
            top: 100%;                /* старт за нижней границей экрана */
            color: #ff4d6d;
            font-size: 24px;
            opacity: 0.7;
            user-select: none;
            animation: rise linear infinite;
            filter: drop-shadow(0 0 6px #ff1e4a);
        }

        /* взлёт снизу вверх */
        @keyframes rise {
            0% {
                transform: translateY(0) rotate(0deg);
                opacity: 0.9;
            }
            80% {
                opacity: 0.6;
            }
            100% {
                transform: translateY(-120vh) rotate(360deg);
                opacity: 0;
            }
        }

        /* контент поверх сердечек */
        .content {
            position: relative;
            z-index: 2;
        }

        /* каждый экран — 100vh, выравнивание по центру */
        .screen {
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            padding: 2rem 1.5rem;
            text-align: center;
            border-bottom: 1px solid rgba(255, 77, 109, 0.15);
            backdrop-filter: blur(1px);
            background: radial-gradient(circle at 20% 30%, rgba(20, 10, 20, 0.6) 0%, #0b0b0f 90%);
        }

        /* последний экран без границы */
        .screen:last-child {
            border-bottom: none;
        }

        /* крупное имя */
        .name {
            font-size: clamp(4rem, 18vw, 9rem);
            font-weight: 800;
            letter-spacing: 0.08em;
            color: #ffb3c6;
            text-shadow: 0 0 20px #ff2a5e, 0 0 60px #ff1e4a, 0 0 100px #b3002d;
            margin-bottom: 1rem;
            animation: glowPulse 2s infinite alternate;
            line-height: 1.1;
        }

        @keyframes glowPulse {
            0% {
                text-shadow: 0 0 20px #ff2a5e, 0 0 50px #ff1e4a, 0 0 80px #b3002d;
            }
            100% {
                text-shadow: 0 0 35px #ff5c7c, 0 0 80px #ff2a5e, 0 0 140px #ff1e4a;
            }
        }

        /* заголовки экранов */
        .screen h2 {
            font-size: clamp(2rem, 7vw, 3.5rem);
            font-weight: 300;
            letter-spacing: 0.1em;
            color: #ffe0e7;
            margin-bottom: 1.5rem;
            text-transform: uppercase;
            border-left: 4px solid #ff4d6d;
            border-right: 4px solid #ff4d6d;
            padding: 0 1.5rem;
            display: inline-block;
            text-shadow: 0 0 15px #ff4d6d80;
        }

        /* декоративный текст / подписи */
        .screen p {
            font-size: clamp(1.1rem, 4vw, 1.6rem);
            max-width: 700px;
            color: #d9c7cb;
            margin-bottom: 0.8rem;
            font-weight: 300;
            letter-spacing: 0.03em;
        }

        .screen .highlight {
            color: #ff8fa3;
            font-weight: 500;
            text-shadow: 0 0 8px #ff4d6d;
        }

        /* маленькие сердечки-разделители */
        .heart-divider {
            font-size: 2rem;
            margin: 1.8rem 0;
            color: #ff4d6d;
            letter-spacing: 12px;
            filter: drop-shadow(0 0 10px #ff2a5e);
        }

        /* кнопка-призыв (на последнем экране) */
        .btn-heart {
            margin-top: 2.5rem;
            background: transparent;
            border: 2px solid #ff4d6d;
            color: #ffb3c6;
            font-size: 1.3rem;
            padding: 0.9rem 2.5rem;
            border-radius: 50px;
            font-weight: 400;
            letter-spacing: 0.2em;
            cursor: pointer;
            transition: all 0.4s ease;
            text-transform: uppercase;
            box-shadow: 0 0 15px #ff1e4a33;
            backdrop-filter: blur(4px);
            pointer-events: auto;
        }

        .btn-heart:hover {
            background: #ff4d6d22;
            border-color: #ff8fa3;
            box-shadow: 0 0 30px #ff2a5e, 0 0 60px #b3002d;
            color: #fff0f3;
            transform: scale(1.03);
        }

        /* адаптив для мелких экранов */
        @media (max-width: 500px) {
            .screen h2 {
                border-left-width: 2px;
                border-right-width: 2px;
                padding: 0 0.8rem;
            }
            .heart-divider {
                letter-spacing: 6px;
            }
        }

        /* плавный скролл */
        html {
            scroll-behavior: smooth;
        }

        /* небольшая кастомизация скроллбара */
        ::-webkit-scrollbar {
            width: 10px;
        }
        ::-webkit-scrollbar-track {
            background: #0b0b0f;
        }
        ::-webkit-scrollbar-thumb {
            background: #ff4d6d;
            border-radius: 10px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #ff8fa3;
        }
    </style>
</head>
<body>
    <!-- Фон с взлетающими сердечками (генерируется через JS) -->
    <div class="hearts-bg" id="heartsBg"></div>

    <!-- Основной контент — 5 экранов -->
    <div class="content">
        <!-- Экран 1: Имя Даша -->
        <section class="screen">
            <div class="name">Даша</div>
            <div class="heart-divider">♥ ♥ ♥</div>
            <p>это история про</p>
            <p class="highlight" style="font-size: 1.8rem; letter-spacing: 0.3em;">тебя</p>
        </section>

        <!-- Экран 2: Нежность -->
        <section class="screen">
            <h2>нежность</h2>
            <div class="heart-divider">♥ ♥ ♥</div>
            <p>Твоя улыбка — <span class="highlight">самое тёплое</span>, что бывает.</p>
            <p>В ней тонут все тревоги.</p>
            <p>И даже сердечки взлетают <span class="highlight">медленнее</span>, когда ты рядом.</p>
        </section>

        <!-- Экран 3: Сияние -->
        <section class="screen">
            <h2>сияние</h2>
            <div class="heart-divider">♥ ♥ ♥</div>
            <p>Ты — свет. Не громкий, не резкий.</p>
            <p>Тот самый, что <span class="highlight">согревает изнутри</span>.</p>
            <p>И с каждым днём его становится больше.</p>
        </section>

        <!-- Экран 4: Сердце -->
        <section class="screen">
            <h2>сердце</h2>
            <div class="heart-divider">♥ ♥ ♥</div>
            <p>Оно бьётся в ритме <span class="highlight">«Даша»</span>.</p>
            <p>И знает, что самое важное —</p>
            <p>это <span class="highlight">быть рядом</span>.</p>
        </section>

        <!-- Экран 5: Финал / призыв -->
        <section class="screen">
            <h2>навсегда</h2>
            <div class="heart-divider">♥ ♥ ♥</div>
            <p>Пять экранов — пять причин.</p>
            <p>Но на самом деле <span class="highlight">их бесконечно много</span>.</p>
            <button class="btn-heart" id="loveBtn">нажми ♥</button>
            <p style="margin-top: 2rem; font-size: 0.9rem; opacity: 0.7;">(сердечки уже взлетают — просто смотри)</p>
        </section>
    </div>

    <script>
        (function() {
            // 1. Генерация взлетающих сердечек
            const heartsContainer = document.getElementById('heartsBg');
            const heartSymbols = ['♥', '❤️', '💖', '💗', '💓', '💕', '💘', '💝'];

            // Количество сердечек (оптимально для производительности и визуала)
            const HEART_COUNT = 45;

            // Создаём сердечки с рандомными параметрами
            for (let i = 0; i < HEART_COUNT; i++) {
                const heart = document.createElement('span');
                // случайный символ сердечка
                const symbol = heartSymbols[Math.floor(Math.random() * heartSymbols.length)];
                heart.textContent = symbol;

                // случайный размер от 14 до 42 px
                const size = Math.random() * 28 + 14;
                heart.style.fontSize = size + 'px';

                // позиция по горизонтали (0–100%)
                const left = Math.random() * 100;
                heart.style.left = left + '%';

                // начальная задержка анимации (0–12s)
                const delay = Math.random() * 12;
                heart.style.animationDelay = delay + 's';

                // длительность взлёта (6–18s)
                const duration = Math.random() * 12 + 6;
                heart.style.animationDuration = duration + 's';

                // случайная прозрачность (0.4–0.95)
                const opacity = Math.random() * 0.55 + 0.4;
                heart.style.opacity = opacity;

                // лёгкое различие в цвете (оттенки розового/красного)
                const hue = Math.random() * 30 + 340;
                const saturation = Math.random() * 30 + 70;
                const lightness = Math.random() * 20 + 55;
                heart.style.color = `hsl(${hue}, ${saturation}%, ${lightness}%)`;

                // добавляем в контейнер
                heartsContainer.appendChild(heart);
            }

            // 2. Кнопка на последнем экране — небольшой интерактив (доп. сердечки)
            const loveBtn = document.getElementById('loveBtn');
            if (loveBtn) {
                loveBtn.addEventListener('click', function(e) {
                    e.preventDefault();
                    // Временное увеличение количества сердечек (добавляем 8 штук и через 4 сек удаляем)
                    const extraCount = 8;
                    for (let i = 0; i < extraCount; i++) {
                        const extraHeart = document.createElement('span');
                        extraHeart.textContent = '❤️';
                        const size = Math.random() * 30 + 20;
                        extraHeart.style.fontSize = size + 'px';
                        extraHeart.style.left = Math.random() * 100 + '%';
                        extraHeart.style.animationDelay = (Math.random() * 0.5) + 's';
                        extraHeart.style.animationDuration = (Math.random() * 5 + 4) + 's';
                        extraHeart.style.opacity = 0.9;
                        extraHeart.style.color = `hsl(${Math.random() * 20 + 340}, 85%, 65%)`;
                        heartsContainer.appendChild(extraHeart);

                        // удаляем через 6 секунд, чтобы не перегружать DOM
                        setTimeout(() => {
                            if (extraHeart.parentNode) extraHeart.remove();
                        }, 6000);
                    }
                    // Меняем текст кнопки на время
                    const originalText = loveBtn.textContent;
                    loveBtn.textContent = '♥ спасибо ♥';
                    setTimeout(() => {
                        loveBtn.textContent = originalText;
                    }, 2500);
                });
            }

            // 3. (опционально) при скролле можно добавить лёгкий параллакс, но не обязательно.
            // Оставим чистоту и простоту.
        })();
    </script>
</body>
</html>
