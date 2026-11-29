<!DOCTYPE html>
<html lang="zh-Hant">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>鄭美璘 | 黎明技術學院數位多媒體系 - 個人作品集與簡介</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@400;600&family=Noto+Sans+TC:wght@400;500;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg-cream: #FFFDF9;
            --pastel-pink: #FFB7D5;
            --pastel-pink-light: #FFF0F6;
            --pastel-blue: #A0E7E5;
            --pastel-blue-light: #E8F8F8;
            --pastel-yellow: #FBE7C6;
            --pastel-yellow-bright: #FFE699;
            --pastel-purple: #D8B4FE;
            --pastel-purple-light: #F3E8FF;
            --text-dark: #4A4453;
            --text-muted: #7A7285;
            --card-bg: #FFFFFF;
            --shadow-soft: 0 10px 25px rgba(216, 180, 254, 0.25);
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: 'Noto Sans TC', 'Fredoka', sans-serif;
            background-color: var(--bg-cream);
            background-image: 
                radial-gradient(circle at 10% 20%, rgba(255, 183, 213, 0.25) 0%, transparent 25%),
                radial-gradient(circle at 90% 15%, rgba(160, 231, 229, 0.3) 0%, transparent 25%),
                radial-gradient(circle at 80% 85%, rgba(216, 180, 254, 0.25) 0%, transparent 30%),
                radial-gradient(circle at 15% 80%, rgba(251, 231, 198, 0.35) 0%, transparent 25%);
            color: var(--text-dark);
            line-height: 1.7;
            min-height: 100vh;
            padding: 2rem 1rem;
        }

        .container {
            max-width: 880px;
            margin: 0 auto;
        }

        /* 頂部裝飾列 */
        .browser-bar {
            background: #FFFFFF;
            border: 2px solid var(--pastel-pink);
            border-bottom: none;
            border-radius: 24px 24px 0 0;
            padding: 12px 20px;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .dot {
            width: 12px;
            height: 12px;
            border-radius: 50%;
            display: inline-block;
        }
        .dot-pink { background-color: var(--pastel-pink); }
        .dot-yellow { background-color: var(--pastel-yellow-bright); }
        .dot-blue { background-color: var(--pastel-blue); }
        .dot-purple { background-color: var(--pastel-purple); }

        .browser-url {
            margin-left: 12px;
            background: var(--pastel-pink-light);
            color: var(--text-muted);
            font-size: 0.85rem;
            padding: 3px 16px;
            border-radius: 20px;
            flex-grow: 1;
            max-width: 320px;
            font-family: 'Fredoka', sans-serif;
        }

        /* 主卡片容器 */
        .main-card {
            background: var(--card-bg);
            border: 2px solid var(--pastel-pink);
            border-radius: 0 0 28px 28px;
            padding: 3rem 2.5rem;
            box-shadow: var(--shadow-soft);
        }

        /* 個人主視覺區塊 */
        .hero {
            text-align: center;
            padding-bottom: 2.5rem;
            border-bottom: 2px dashed var(--pastel-yellow);
            position: relative;
        }

        .avatar-wrapper {
            width: 136px;
            height: 136px;
            margin: 0 auto 1.2rem;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--pastel-pink), var(--pastel-yellow-bright), var(--pastel-blue), var(--pastel-purple));
            padding: 5px;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 8px 20px rgba(255, 183, 213, 0.4);
            animation: float 4s ease-in-out infinite;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-6px); }
        }

        /* 個人照片專屬樣式：自動裁切為圓形且不變形 */
        .avatar-img {
            width: 100%;
            height: 100%;
            border-radius: 50%;
            object-fit: cover;
            background-color: #FFF9FC;
            display: block;
        }

        .dept-badge {
            display: inline-block;
            background: linear-gradient(90deg, var(--pastel-blue-light), var(--pastel-purple-light));
            color: #5C4B7D;
            font-weight: 700;
            font-size: 0.9rem;
            padding: 6px 18px;
            border-radius: 50px;
            border: 1.5px solid var(--pastel-purple);
            margin-bottom: 0.8rem;
            letter-spacing: 0.5px;
        }

        h1 {
            font-size: 2.3rem;
            font-weight: 700;
            color: var(--text-dark);
            margin-bottom: 0.8rem;
            letter-spacing: 2px;
        }

        .tagline-box {
            max-width: 620px;
            margin: 0 auto;
            background-color: var(--pastel-yellow);
            background: linear-gradient(135deg, #FFF5E4 0%, #FFF0F6 100%);
            padding: 1rem 1.5rem;
            border-radius: 20px;
            border: 1.5px solid var(--pastel-pink);
            font-size: 1.05rem;
            color: var(--text-dark);
            position: relative;
        }

        /* 內容網格 */
        .grid-section {
            display: grid;
            grid-template-columns: 1.4fr 1fr;
            gap: 1.8rem;
            margin-top: 2.5rem;
        }

        @media (max-width: 720px) {
            .grid-section {
                grid-template-columns: 1fr;
            }
            .main-card {
                padding: 2rem 1.3rem;
            }
        }

        .info-box {
            border-radius: 22px;
            padding: 1.8rem;
            transition: transform 0.25s ease;
        }

        .info-box:hover {
            transform: translateY(-4px);
        }

        .box-interest {
            background-color: var(--pastel-blue-light);
            border: 2px solid var(--pastel-blue);
        }

        .box-skill {
            background-color: var(--pastel-purple-light);
            border: 2px solid var(--pastel-purple);
            display: flex;
            flex-direction: column;
            justify-content: space-between;
        }

        .section-title {
            font-size: 1.25rem;
            font-weight: 700;
            margin-bottom: 1rem;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .interest-list {
            list-style: none;
            display: flex;
            flex-direction: column;
            gap: 0.9rem;
        }

        .interest-list li {
            background: rgba(255, 255, 255, 0.85);
            padding: 0.85rem 1.1rem;
            border-radius: 15px;
            display: flex;
            align-items: flex-start;
            gap: 10px;
            font-size: 0.98rem;
        }

        .skill-tag-group {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            margin-top: 0.5rem;
        }

        .skill-pill {
            background: #FFFFFF;
            border: 2px solid var(--pastel-purple);
            color: #6B46C1;
            font-weight: 700;
            padding: 8px 18px;
            border-radius: 50px;
            font-size: 1rem;
            display: inline-flex;
            align-items: center;
            gap: 6px;
            box-shadow: 0 4px 10px rgba(216, 180, 254, 0.3);
        }

        .palette-preview {
            margin-top: 1.5rem;
            background: rgba(255, 255, 255, 0.8);
            padding: 0.9rem 1rem;
            border-radius: 14px;
        }

        .palette-label {
            font-size: 0.82rem;
            color: var(--text-muted);
            margin-bottom: 6px;
            font-weight: 500;
        }

        .swatches {
            display: flex;
            gap: 8px;
        }

        .swatch {
            height: 24px;
            flex: 1;
            border-radius: 8px;
            border: 1.5px solid #FFF;
            box-shadow: 0 2px 5px rgba(0,0,0,0.06);
        }

        /* 聯繫方式區塊 */
        .contact-section {
            margin-top: 2.5rem;
            background: linear-gradient(135deg, #FFF0F6 0%, #F3E8FF 50%, #E8F8F8 100%);
            border: 2px solid var(--pastel-pink);
            border-radius: 24px;
            padding: 2rem;
            text-align: center;
        }

        .contact-cards {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 1rem;
            margin-top: 1.2rem;
        }

        @media (max-width: 680px) {
            .contact-cards {
                grid-template-columns: 1fr;
            }
        }

        .contact-item {
            background: #FFFFFF;
            padding: 1.1rem 1rem;
            border-radius: 18px;
            border: 1.5px solid var(--pastel-yellow-bright);
            text-decoration: none;
            color: var(--text-dark);
            transition: all 0.2s ease;
            cursor: pointer;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 4px;
            position: relative;
        }

        .contact-item:hover {
            transform: translateY(-3px);
            border-color: var(--pastel-pink);
            box-shadow: 0 6px 16px rgba(255, 183, 213, 0.35);
        }

        .contact-icon {
            font-size: 1.6rem;
        }

        .contact-type {
            font-size: 0.82rem;
            font-weight: 700;
            color: var(--text-muted);
            text-transform: uppercase;
            font-family: 'Fredoka', sans-serif;
        }

        .contact-value {
            font-size: 0.92rem;
            font-weight: 600;
            word-break: break-all;
            color: var(--text-dark);
        }

        .copy-hint {
            font-size: 0.75rem;
            color: #D96B98;
            margin-top: 2px;
        }

        /* 提示氣泡 */
        .toast {
            position: fixed;
            bottom: 24px;
            left: 50%;
            transform: translateX(-50%) translateY(80px);
            background: #4A4453;
            color: #FFFFFF;
            padding: 10px 24px;
            border-radius: 50px;
            font-size: 0.9rem;
            box-shadow: 0 8px 20px rgba(0,0,0,0.15);
            opacity: 0;
            transition: all 0.3s ease;
            z-index: 999;
        }

        .toast.show {
            transform: translateX(-50%) translateY(0);
            opacity: 1;
        }

        footer {
            text-align: center;
            margin-top: 2rem;
            font-size: 0.85rem;
            color: var(--text-muted);
        }
    </style>
</head>
<body>

<div class="container">
    <!-- 可愛瀏覽器頂欄裝飾 -->
    <div class="browser-bar">
        <span class="dot dot-pink"></span>
        <span class="dot dot-yellow"></span>
        <span class="dot dot-blue"></span>
        <span class="dot dot-purple"></span>
        <div class="browser-url">✨ may-portfolio.pastel.site</div>
    </div>

    <main class="main-card">
        <!-- 個人主視覺 -->
        <section class="hero">
            <div class="avatar-wrapper">
                <img src="images/huang.jpg" alt="這是我的照片" class="avatar-img">
            </div>
            <div class="dept-badge">🎓 黎明技術學院 ｜ 數位多媒體系</div>
            <h1>鄭美璘</h1>
            <div class="tagline-box">
                「我偏好風格明亮且配色可愛的網站，例如粉紅色、藍色、黃色與紫色，凡是可愛的事物我都非常喜歡 💖」
            </div>
        </section>

        <!-- 興趣與技能 -->
        <section class="grid-section">
            <div class="info-box box-interest">
                <h2 class="section-title">🌈 我的興趣與日常</h2>
                <ul class="interest-list">
                    <li>
                        <span>🖌️</span>
                        <div>
                            <strong>熱愛繪畫創作</strong><br>
                            無論是在紙上作畫，或使用 iPad 進行數位繪圖都非常喜歡，享受用色彩記錄靈感的每一刻。
                        </div>
                    </li>
                    <li>
                        <span>🎬</span>
                        <div>
                            <strong>追劇與閱讀小說</strong><br>
                            喜歡透過觀看影集與閱讀小說來沉浸在故事裡，這也是我日常學習語言的最佳方式！
                        </div>
                    </li>
                </ul>
            </div>

            <div class="info-box box-skill">
                <div>
                    <h2 class="section-title">✨ 專長與技能</h2>
                    <p style="font-size: 0.95rem; color: var(--text-muted); margin-bottom: 0.8rem;">
                        結合數位多媒體設計所學與手繪美感，打造明亮可愛的視覺風格：
                    </p>
                    <div class="skill-tag-group">
                        <span class="skill-pill">🎨 畫畫（手繪 / iPad 繪圖）</span>
                        <span class="skill-pill">🎀 可愛系視覺配色</span>
                    </div>
                </div>

                <div class="palette-preview">
                    <div class="palette-label">我的專屬可愛色票</div>
                    <div class="swatches">
                        <div class="swatch" style="background: #FFB7D5;" title="粉紅色"></div>
                        <div class="swatch" style="background: #A0E7E5;" title="藍色"></div>
                        <div class="swatch" style="background: #FFE699;" title="黃色"></div>
                        <div class="swatch" style="background: #D8B4FE;" title="紫色"></div>
                    </div>
                </div>
            </div>
        </section>

        <!-- 聯繫方式 -->
        <section class="contact-section">
            <h2 class="section-title" style="justify-content: center;">💌 歡迎與我聯繫</h2>
            <p style="font-size: 0.92rem; color: var(--text-muted);">點擊下方卡片即可快速開啟或複製聯繫資訊！</p>
            
            <div class="contact-cards">
                <a class="contact-item" href="mailto:bd1151005@venas.lit.edu.tw" onclick="copyText('bd1151005@venas.lit.edu.tw', 'Email')">
                    <span class="contact-icon">📧</span>
                    <span class="contact-type">Email</span>
                    <span class="contact-value">bd1151005@venas.lit.edu.tw</span>
                    <span class="copy-hint">點擊寄信 / 複製</span>
                </a>

                <div class="contact-item" onclick="copyText('0616323477', 'Line ID')">
                    <span class="contact-icon">💬</span>
                    <span class="contact-type">Line ID</span>
                    <span class="contact-value">0616323477</span>
                    <span class="copy-hint">點擊複製 ID</span>
                </div>

                <a class="contact-item" href="https://www.instagram.com/may_14503" target="_blank" rel="noopener noreferrer">
                    <span class="contact-icon">📸</span>
                    <span class="contact-type">Instagram</span>
                    <span class="contact-value">@may_14503</span>
                    <span class="copy-hint">前往 IG 頁面 ↗</span>
                </a>
            </div>
        </section>
    </main>

    <footer>
        © 2026 鄭美璘 ｜ 黎明技術學院數位多媒體系
    </footer>
</div>

<div id="toast" class="toast">已複製到剪貼簿！</div>

<script>
    function copyText(text, label) {
        if (navigator.clipboard) {
            navigator.clipboard.writeText(text).then(() => {
                showToast(`✨ 已複製 ${label}：${text}`);
            });
        }
    }

    function showToast(message) {
        const toast = document.getElementById('toast');
        toast.textContent = message;
        toast.classList.add('show');
        setTimeout(() => {
            toast.classList.remove('show');
        }, 2500);
    }
</script>

</body>
</html>


