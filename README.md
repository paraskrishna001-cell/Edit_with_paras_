<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>edit_with_paras_ | Creative Editing Studio</title>

<!-- Classic Editorial & Clean Modern Fonts -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,600;0,700;1,600&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">

<style>

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Plus Jakarta Sans', Arial, sans-serif;
    color: #110c18;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    background: linear-gradient(135deg, #c084fc, #8b5cf6, #171020);
    background-attachment: fixed;
}

/* Header */
header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 22px 45px;
    position: sticky;
    top: 0;
    z-index: 90;
    background: rgba(192, 132, 252, 0.25);
    backdrop-filter: blur(12px);
    border-bottom: 1px solid rgba(255, 255, 255, 0.25);
}

.logo {
    font-size: 24px;
    font-weight: 700;
    color: #110c18;
    cursor: pointer;
    display: flex;
    align-items: center;
    gap: 10px;
}

.logo span {
    background: #110c18;
    color: #eee0ff;
    font-size: 11px;
    padding: 4px 9px;
    border-radius: 6px;
    letter-spacing: 1px;
    text-transform: uppercase;
}

/* Three dot menu */
.menu {
    position: relative;
}

.menu button {
    background: rgba(255, 255, 255, 0.35);
    border: 1px solid rgba(255, 255, 255, 0.45);
    width: 42px;
    height: 42px;
    border-radius: 50%;
    font-size: 24px;
    line-height: 1;
    cursor: pointer;
    color: #110c18;
    transition: 0.25s;
}

.menu button:hover {
    background: #110c18;
    color: #eee0ff;
}

.dropdown {
    display: none;
    position: absolute;
    right: 0;
    top: 52px;
    background: rgba(238, 224, 255, 0.96);
    backdrop-filter: blur(12px);
    width: 185px;
    border-radius: 14px;
    box-shadow: 0 10px 25px rgba(0, 0, 0, 0.25);
    border: 1px solid rgba(255, 255, 255, 0.6);
    overflow: hidden;
    z-index: 100;
}

.dropdown a {
    display: block;
    padding: 13px 16px;
    color: #110c18;
    text-decoration: none;
    font-weight: 600;
    font-size: 14px;
    transition: 0.2s;
}

.dropdown a:hover {
    background: #c084fc;
}

.dropdown.show {
    display: block;
}

/* Pages */
.page {
    display: none;
    padding: 55px 8% 70px;
    min-height: 75vh;
    max-width: 1260px;
    width: 100%;
    margin: 0 auto;
}

.page.active {
    display: block;
    animation: fadeUp 0.35s ease;
}

@keyframes fadeUp {
    from { opacity: 0; transform: translateY(10px); }
    to { opacity: 1; transform: translateY(0); }
}

/* Buttons */
.main-btn {
    margin-top: 25px;
    padding: 14px 30px;
    border: none;
    border-radius: 30px;
    background: #110c18;
    color: white;
    font-size: 15px;
    font-weight: 600;
    cursor: pointer;
    transition: 0.3s;
    box-shadow: 0 8px 20px rgba(17, 12, 24, 0.25);
}

.main-btn:hover {
    background: #eee0ff;
    color: #110c18;
    transform: translateY(-2px);
}

.secondary-btn {
    margin-top: 25px;
    padding: 14px 28px;
    border-radius: 30px;
    background: rgba(255, 255, 255, 0.28);
    backdrop-filter: blur(8px);
    border: 1.5px solid #110c18;
    color: #110c18;
    font-size: 15px;
    font-weight: 600;
    cursor: pointer;
    transition: 0.3s;
}

.secondary-btn:hover {
    background: #110c18;
    color: white;
    transform: translateY(-2px);
}

/* =========================================
   CLASSIC & PREMIUM HOME PAGE
   ========================================= */
.hero-grid {
    display: grid;
    grid-template-columns: 1.25fr 0.85fr;
    gap: 45px;
    align-items: center;
    padding-top: 20px;
}

.studio-badge {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    padding: 7px 16px;
    border-radius: 50px;
    background: rgba(255, 255, 255, 0.32);
    backdrop-filter: blur(8px);
    border: 1px solid rgba(255, 255, 255, 0.5);
    font-size: 12px;
    font-weight: 700;
    letter-spacing: 1.2px;
    text-transform: uppercase;
    margin-bottom: 20px;
}

.pulse-dot {
    width: 8px;
    height: 8px;
    border-radius: 50%;
    background: #10b981;
    box-shadow: 0 0 8px #10b981;
}

.hero-left h1 {
    font-size: 56px;
    line-height: 1.12;
    letter-spacing: -1px;
    margin-bottom: 20px;
    color: #110c18;
}

.hero-left h1 em {
    font-family: 'Playfair Display', Georgia, serif;
    font-style: italic;
    font-weight: 700;
    color: #ffffff;
    text-shadow: 0 4px 18px rgba(23, 16, 32, 0.25);
}

.hero-left p {
    font-size: 17px;
    max-width: 560px;
    line-height: 1.75;
    color: #1c1427;
}

.btn-row {
    display: flex;
    gap: 14px;
    flex-wrap: wrap;
}

.quick-links {
    display: flex;
    align-items: center;
    gap: 10px;
    flex-wrap: wrap;
    margin-top: 28px;
}

.quick-links span {
    font-size: 13px;
    font-weight: 700;
    opacity: 0.8;
}

.pill-link {
    padding: 6px 14px;
    border-radius: 20px;
    background: rgba(255, 255, 255, 0.35);
    border: 1px solid rgba(255, 255, 255, 0.45);
    font-size: 13px;
    font-weight: 600;
    cursor: pointer;
    transition: 0.25s;
}

.pill-link:hover {
    background: #eee0ff;
    transform: translateY(-2px);
}

/* Right Glass Showcase Panel */
.hero-panel {
    background: rgba(255, 255, 255, 0.38);
    backdrop-filter: blur(14px);
    border: 1px solid rgba(255, 255, 255, 0.55);
    border-radius: 24px;
    padding: 28px;
    box-shadow: 0 20px 45px rgba(23, 16, 32, 0.28);
}

.panel-top {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding-bottom: 15px;
    border-bottom: 1px solid rgba(17, 12, 24, 0.12);
    margin-bottom: 18px;
}

.dots {
    display: flex;
    gap: 6px;
}

.dots i {
    width: 10px;
    height: 10px;
    border-radius: 50%;
    background: #110c18;
    opacity: 0.45;
    display: inline-block;
}

.panel-label {
    font-size: 11px;
    font-weight: 700;
    background: #110c18;
    color: #eee0ff;
    padding: 4px 11px;
    border-radius: 20px;
    letter-spacing: 0.8px;
}

.spec-items {
    display: flex;
    flex-direction: column;
    gap: 12px;
}

.spec-box {
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: rgba(255, 255, 255, 0.48);
    padding: 12px 16px;
    border-radius: 14px;
    font-size: 14px;
}

.spec-box span {
    font-weight: 700;
    color: #4c1d95;
}

/* Stats Strip */
.stats-strip {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 20px;
    margin-top: 60px;
    padding: 26px;
    border-radius: 22px;
    background: rgba(255, 255, 255, 0.3);
    backdrop-filter: blur(12px);
    border: 1px solid rgba(255, 255, 255, 0.45);
    text-align: center;
}

.stat h3 {
    font-family: 'Playfair Display', Georgia, serif;
    font-size: 32px;
    font-weight: 700;
}

.stat p {
    font-size: 13px;
    font-weight: 600;
    margin-top: 4px;
    opacity: 0.85;
}

/* Creative Process Section */
.section-header {
    margin-top: 65px;
    margin-bottom: 25px;
    text-align: center;
}

.section-header h2 {
    font-family: 'Playfair Display', Georgia, serif;
    font-size: 34px;
    color: #ffffff;
    text-shadow: 0 2px 12px rgba(0, 0, 0, 0.25);
}

.section-header p {
    color: #eee0ff;
    font-size: 15px;
    margin-top: 6px;
}

.process-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 22px;
}

.process-card {
    background: rgba(255, 255, 255, 0.55);
    backdrop-filter: blur(10px);
    border: 1px solid rgba(255, 255, 255, 0.5);
    border-radius: 20px;
    padding: 28px;
    transition: 0.3s;
}

.process-card:hover {
    transform: translateY(-6px);
    background: #eee0ff;
}

.step-badge {
    display: inline-block;
    font-family: 'Playfair Display', Georgia, serif;
    font-size: 19px;
    font-weight: 700;
    background: #110c18;
    color: #eee0ff;
    width: 38px;
    height: 38px;
    line-height: 38px;
    text-align: center;
    border-radius: 50%;
    margin-bottom: 14px;
}

.process-card h3 {
    font-size: 19px;
    margin-bottom: 10px;
}

.process-card p {
    font-size: 14px;
    line-height: 1.65;
    color: #241934;
}

/* =========================================
   ABOUT, EXPLORE & SUBPAGES
   ========================================= */
.about h1, .explore h1, .subpage h1 {
    font-family: 'Playfair Display', Georgia, serif;
    font-size: 40px;
    margin-bottom: 20px;
}

.about-container {
    background: rgba(255, 255, 255, 0.55);
    backdrop-filter: blur(10px);
    padding: 35px;
    border-radius: 22px;
    border: 1px solid rgba(255, 255, 255, 0.5);
}

.about p {
    font-size: 16px;
    line-height: 1.9;
    text-align: justify;
    max-width: 1000px;
}

/* Explore */
.explore-box {
    margin-top: 30px;
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 20px;
}

.card {
    padding: 30px 24px;
    border-radius: 18px;
    background: rgba(255, 255, 255, 0.55);
    backdrop-filter: blur(8px);
    border: 1px solid rgba(255, 255, 255, 0.45);
    text-align: center;
    transition: 0.3s;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
}

.card.clickable {
    cursor: pointer;
}

.card:hover {
    transform: translateY(-8px);
    background: #eee0ff;
}

.card h2 {
    margin-bottom: 12px;
}

.card p {
    line-height: 1.6;
}

/* =========================================
   CONTACT PAGE
   ========================================= */
.contact-grid {
    display: grid;
    grid-template-columns: 1fr 1.2fr;
    gap: 30px;
    margin-top: 25px;
    align-items: start;
}

.contact-info-box, .contact-form-box {
    background: rgba(255, 255, 255, 0.55);
    backdrop-filter: blur(10px);
    padding: 32px;
    border-radius: 22px;
    border: 1px solid rgba(255, 255, 255, 0.5);
}

.contact-info-box h2, .contact-form-box h2 {
    font-family: 'Playfair Display', Georgia, serif;
    font-size: 26px;
    margin-bottom: 12px;
}

.social-list {
    display: flex;
    flex-direction: column;
    gap: 12px;
    margin-top: 20px;
}

.social-item {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 14px 18px;
    border-radius: 14px;
    background: rgba(255, 255, 255, 0.6);
    text-decoration: none;
    color: #110c18;
    font-weight: 600;
    font-size: 14px;
    transition: 0.25s;
}

.social-item:hover {
    background: #110c18;
    color: #eee0ff;
    transform: translateX(5px);
}

.form-group {
    margin-bottom: 16px;
}

.form-group label {
    display: block;
    font-size: 13px;
    font-weight: 700;
    margin-bottom: 6px;
}

.form-group input,
.form-group select,
.form-group textarea {
    width: 100%;
    padding: 13px 15px;
    border-radius: 12px;
    border: 1px solid rgba(17, 12, 24, 0.2);
    background: rgba(255, 255, 255, 0.78);
    font-family: inherit;
    font-size: 14px;
    color: #110c18;
    outline: none;
}

.form-group input:focus,
.form-group select:focus,
.form-group textarea:focus {
    border-color: #110c18;
    background: #ffffff;
}

.success-msg {
    display: none;
    margin-top: 15px;
    padding: 12px 16px;
    border-radius: 12px;
    background: #10b981;
    color: white;
    font-weight: 600;
    font-size: 14px;
    text-align: center;
}

/* Footer */
footer {
    text-align: center;
    padding: 25px 20px;
    color: #eee0ff;
    font-size: 14px;
    border-top: 1px solid rgba(255, 255, 255, 0.15);
    margin-top: auto;
}

@media(max-width: 900px) {
    .hero-grid, .contact-grid {
        grid-template-columns: 1fr;
    }

    .hero-left h1 {
        font-size: 42px;
    }

    .stats-strip {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media(max-width: 600px) {
    .hero-left h1 {
        font-size: 36px;
    }

    .page {
        padding: 40px 6% 50px;
    }

    header {
        padding: 18px 6%;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo" onclick="showPage('home')">
        edit_with_paras_ <span>Studio</span>
    </div>

    <div class="menu" id="menuContainer">
        <button onclick="toggleMenu()" aria-label="Menu">⋮</button>

        <div class="dropdown" id="dropdown">
            <a href="#" onclick="showPage('home', event)">Home</a>
            <a href="#" onclick="showPage('about', event)">About</a>
            <a href="#" onclick="showPage('explore', event)">Explore</a>
            <a href="#" onclick="showPage('Photos', event)">Photo Editing</a>
            <a href="#" onclick="showPage('video', event)">Video Editing</a>
            <a href="#" onclick="showPage('aesthetic', event)">Aesthetic Edits</a>
            <a href="#" onclick="showPage('anime', event)">Anime Edits</a>
            <a href="#" onclick="showPage('contact', event)">Contact</a>
        </div>
    </div>
</header>

<!-- HOME PAGE -->
<section class="page active" id="home">

    <div class="hero-grid">
        <div class="hero-left">
            <div class="studio-badge">
                <span class="pulse-dot"></span> Creative Editing Hub
            </div>

            <h1>Make The Edit <em>You Want.</em></h1>

            <p>
                Welcome to <strong>edit_with_paras_</strong> — a classic creative space
                where imagination meets precision. Explore your creativity, discover new
                ideas, and turn ordinary snapshots and raw clips into extraordinary visual art.
            </p>

            <div class="btn-row">
                <button class="main-btn" onclick="showPage('explore')">
                    Explore More →
                </button>
                <button class="secondary-btn" onclick="showPage('contact')">
                    Contact Me
                </button>
            </div>

            <div class="quick-links">
                <span>Quick Jump:</span>
                <div class="pill-link" onclick="showPage('Photos')">📸 Photo</div>
                <div class="pill-link" onclick="showPage('video')">🎬 Video</div>
                <div class="pill-link" onclick="showPage('aesthetic')">🎨 Aesthetic</div>
                <div class="pill-link" onclick="showPage('anime')">⚡ Anime</div>
            </div>
        </div>

        <div class="hero-panel">
            <div class="panel-top">
                <div class="dots">
                    <i></i><i></i><i></i>
                </div>
                <div class="panel-label">CREATIVE SPECS</div>
            </div>

            <div class="spec-items">
                <div class="spec-box">
                    <strong>🎞️ Export Quality</strong>
                    <span>Up to 4K 60fps</span>
                </div>
                <div class="spec-box">
                    <strong>🎨 Colour Grading</strong>
                    <span>Custom LUTs & Tones</span>
                </div>
                <div class="spec-box">
                    <strong>⚡ Sync & Flow</strong>
                    <span>Beat-Matched Velocity</span>
                </div>
                <div class="spec-box">
                    <strong>✨ Visual Effects</strong>
                    <span>Glow, Shakes & Overlays</span>
                </div>
                <div class="spec-box">
                    <strong>🖼️ Photo Retouch</strong>
                    <span>Manipulation & Posters</span>
                </div>
            </div>
        </div>
    </div>

    <div class="stats-strip">
        <div class="stat">
            <h3>4K</h3>
            <p>Ultra-Crisp Finish</p>
        </div>
        <div class="stat">
            <h3>16+</h3>
            <p>Editing Techniques</p>
        </div>
        <div class="stat">
            <h3>4</h3>
            <p>Core Categories</p>
        </div>
        <div class="stat">
            <h3>100%</h3>
            <p>Original Style</p>
        </div>
    </div>

    <div class="section-header">
        <h2>The Art of Every Frame</h2>
        <p>How raw moments are transformed into standout digital creations</p>
    </div>

    <div class="process-grid">
        <div class="process-card">
            <div class="step-badge">1</div>
            <h3>Vision & Mood</h3>
            <p>Every great edit starts with an idea—selecting the right music, pacing, and colour palette before cutting a single frame.</p>
        </div>

        <div class="process-card">
            <div class="step-badge">2</div>
            <h3>Precision & Effects</h3>
            <p>Smooth transitions, velocity speed ramps, clean cutouts, and layered lighting bring depth and energy to every scene.</p>
        </div>

        <div class="process-card">
            <div class="step-badge">3</div>
            <h3>Signature Polish</h3>
            <p>Final colour grading, subtle film grain, and crisp sound design turn ordinary photos and clips into lasting visual art.</p>
        </div>
    </div>

</section>

<!-- ABOUT PAGE -->
<section class="page about" id="about">

    <h1>About Editing</h1>

    <div class="about-container">
        <p>
            Editor are not a person he is god for movies and 
            animation endestris and we make a seplicl effect on 
            your vidios we specily make a video special for you
            a row video cant make you happy but we make you happy
            Editing is an amazing form of creativity that allows
            people to turn ordinary photos, videos and ideas into
            something special. It is not just about adding effects
            or changing colours. It is about expressing thoughts,
            emotions and imagination through digital art.

            <br><br>

            Photo editing gives us the freedom to improve pictures,
            adjust lighting, change backgrounds, experiment with
            colours and create beautiful visual designs. A simple
            photograph can become a creative masterpiece with the
            right combination of ideas and editing techniques.

            <br><br>

            Video editing is another exciting part of this creative
            world. It helps us combine different clips, add music,
            create smooth transitions, include text and build
            interesting stories. Every small detail can make a
            video more engaging and meaningful.

            <br><br>

            Learning editing also helps develop useful skills.
            Creativity, patience, imagination and attention to
            detail are important parts of becoming a better editor.
            Every new project is an opportunity to learn something
            different. Mistakes are also part of the process because
            they help us understand what works and what can be
            improved.

            <br><br>

            There are many editing styles, such as cinematic edits,
            aesthetic edits, anime edits, gaming edits, photo
            manipulation and typography designs. Everyone has
            their own style, and that is what makes editing
            interesting. You do not need expensive equipment
            to begin. You can start with simple tools and improve
            your skills step by step.

            <br><br>

            The main purpose of edit_with_paras_ is to celebrate
            creativity and inspire people to explore their editing
            interests. We believe that every person has a creative
            side waiting to be discovered. This website is designed
            as a space where editing ideas, inspiration and
            creativity come together.

            <br><br>

            Remember, great editing does not happen in one day.
            It takes practice, experimentation and passion.
            Do not be afraid to try new things or create something
            different. Your imagination has no limits.

            <br><br>

            Make your own style, express your ideas and keep
            creating. Because every great edit starts with one
            creative idea!
        </p>
    </div>

</section>

<!-- EXPLORE PAGE -->
<section class="page explore" id="explore">

    <h1>Explore Creativity</h1>

    <p>Discover different types of editing and find your style.</p>

    <div class="explore-box">

        <div class="card clickable" onclick="showPage('Photos')">
            <div>
                <h2>📸 Photo Editing</h2>
                <p>Turn simple photos into creative artwork.</p>
            </div>
            <button class="main-btn">Explore Photo Editing</button>
        </div>

        <div class="card clickable" onclick="showPage('video')">
            <div>
                <h2>🎬 Video Editing</h2>
                <p>Create beautiful videos and cinematic moments.</p>
            </div>
            <button class="main-btn">Explore Video Editing</button>
        </div>

        <div class="card clickable" onclick="showPage('aesthetic')">
            <div>
                <h2>🎨 Aesthetic Edits</h2>
                <p>Explore colours, effects and unique styles.</p>
            </div>
            <button class="main-btn">Explore Aesthetic Edits</button>
        </div>

        <div class="card clickable" onclick="showPage('anime')">
            <div>
                <h2>⚡ Anime Edits</h2>
                <p>Bring your favourite anime moments to life.</p>
            </div>
            <button class="main-btn">Explore Anime Edits</button>
        </div>

    </div>

</section>
    
<!-- PHOTO EDITING PAGE -->
<section class="page subpage" id="Photos">

    <h1>📸 Photo Editing</h1>

    <p>
        Welcome to the world of photo editing!
        Turn simple snapshots into creative artwork.
    </p>

    <div class="explore-box">

        <div class="card">
            <h2>🌈 Colour Grading</h2>
            <p>Enhance moods using warm, cool, or moody colour
            tones and lighting adjustments.</p>
        </div>

        <div class="card">
            <h2>✂️ Background Removal</h2>
            <p>Swap plain backgrounds for dramatic landscapes
            or clean studio looks.</p>
        </div>

        <div class="card">
            <h2>✨ Photo Manipulation</h2>
            <p>Blend multiple images together to create surreal
            and imaginative scenes.</p>
        </div>

        <div class="card">
            <h2>🔤 Typography & Posters</h2>
            <p>Combine bold text, overlays, and textures to
            design eye-catching graphics.</p>
        </div>

    </div>

    <button class="main-btn" onclick="showPage('explore')">
        ← Back to Explore
    </button>

</section>
    
<!-- VIDEO EDITING PAGE -->
<section class="page subpage" id="video">

    <h1>🎬 Video Editing</h1>

    <p>
        Welcome to the world of video editing!
        Turn your imagination into beautiful videos.
    </p>

    <div class="explore-box">

        <div class="card">
            <h2>🎞️ Cinematic Editing</h2>
            <p>Create professional-looking cinematic videos
            with beautiful transitions and effects.</p>
        </div>

        <div class="card">
            <h2>⚡ Velocity Editing</h2>
            <p>Make exciting edits using speed changes
            and smooth transitions.</p>
        </div>

        <div class="card">
            <h2>🌙 Aesthetic Editing</h2>
            <p>Create beautiful videos with soft colours,
            filters and music.</p>
        </div>

        <div class="card">
            <h2>🎭 Anime Editing</h2>
            <p>Make amazing anime edits with effects,
            transitions and creative styles.</p>
        </div>

    </div>

    <button class="main-btn" onclick="showPage('explore')">
        ← Back to Explore
    </button>
    
</section>

<!-- AESTHETIC EDITS PAGE -->
<section class="page subpage" id="aesthetic">

    <h1>🎨 Aesthetic Edits</h1>

    <p>
        Explore soft colours, vintage vibes, and dreamy visual styles
        that make every frame look like art.
    </p>

    <div class="explore-box">

        <div class="card">
            <h2>🎞️ Vintage & Retro</h2>
            <p>Add film grain, warm nostalgic tones, and VHS effects
            for a classic look.</p>
        </div>

        <div class="card">
            <h2>🌸 Pastel & Soft Glow</h2>
            <p>Create dreamy, calming edits using soft colours,
            light leaks, and gentle blurs.</p>
        </div>

        <div class="card">
            <h2>🌃 Dark & Moody</h2>
            <p>Use deep shadows, neon highlights, and rich contrast
            for a dramatic atmosphere.</p>
        </div>

        <div class="card">
            <h2>✨ Lofi & Chill Loops</h2>
            <p>Combine relaxing beats with subtle motion effects
            and smooth visual loops.</p>
        </div>

    </div>

    <button class="main-btn" onclick="showPage('explore')">
        ← Back to Explore
    </button>

</section>

<!-- ANIME EDITS PAGE -->
<section class="page subpage" id="anime">

    <h1>⚡ Anime Edits</h1>

    <p>
        Bring your favourite anime moments to life with high-energy
        transitions, beat syncs, and glowing effects.
    </p>

    <div class="explore-box">

        <div class="card">
            <h2>💥 Twixtor & Flow</h2>
            <p>Create ultra-smooth slow motion and fast speed ramps
            synced perfectly to the beat.</p>
        </div>

        <div class="card">
            <h2>🔥 Shakes & Impacts</h2>
            <p>Add heavy camera shakes, flashes, and zoom impacts
            to make action scenes hit harder.</p>
        </div>

        <div class="card">
            <h2>✨ Glow & Saber Effects</h2>
            <p>Highlight characters and energy attacks with neon
            outlines and particle effects.</p>
        </div>

        <div class="card">
            <h2>📖 Manga Animation</h2>
            <p>Animate static manga panels using 3D camera movement,
            parallax, and sound effects.</p>
        </div>

    </div>

    <button class="main-btn" onclick="showPage('explore')">
        ← Back to Explore
    </button>

</section>

<!-- CONTACT PAGE -->
<section class="page subpage" id="contact">

    <h1>Contact Studio</h1>
    <p>Want a custom photo, video, aesthetic, or anime edit? Call, WhatsApp, or send your project idea below.</p>

    <div class="contact-grid">

        <!-- Left: Direct Mobile, WhatsApp & Social Links -->
        <div class="contact-info-box">
            <h2>Connect Directly</h2>
            <p style="font-size: 15px; line-height: 1.6;">
                Reach out directly by phone or WhatsApp, or send your details on social media.
            </p>

            <div class="social-list">
                <a href="tel:+919627208762" class="social-item">
                    <span>📞 Mobile Number</span>
                    <span>+91 96272 08762 →</span>
                </a>

                <a href="https://wa.me/919627208762" target="_blank" class="social-item">
                    <span>💬 WhatsApp</span>
                    <span>Chat on WhatsApp →</span>
                </a>

                <a href="https://instagram.com/edit_with_paras_" target="_blank" class="social-item">
                    <span>📸 Instagram</span>
                    <span>@edit_with_paras_ →</span>
                </a>

                <a href="mailto:editwithparas@gmail.com" class="social-item">
                    <span>✉️ Email</span>
                    <span>paras.krishna001@gmail.com →</span>
                </a>

                <a href="https://youtube.com" target="_blank" class="social-item">
                    <span>▶️ YouTube</span>
                    <span>Watch Edits →</span>
                </a>
            </div>

            <button type="button" class="secondary-btn" style="width: 100%; margin-top: 18px;" onclick="copyPhoneNumber()">
                📋 Copy Number: 9627208762
            </button>
            <div class="success-msg" id="copyMsg">
                ✅ Mobile number 9627208762 copied!
            </div>
        </div>

        <!-- Right: Custom Edit Request Form -->
        <div class="contact-form-box">
            <h2>Request a Custom Edit</h2>

            <form onsubmit="submitContact(event)">
                <div class="form-group">
                    <label>Your Name</label>
                    <input type="text" id="clientName" placeholder="Enter your name" required>
                </div>

                <div class="form-group">
                    <label>Mobile Number, Instagram or Email</label>
                    <input type="text" id="clientContact" placeholder="Your phone, @handle, or email" required>
                </div>

                <div class="form-group">
                    <label>Edit Style</label>
                    <select id="editType">
                        <option>📸 Photo Editing</option>
                        <option>🎬 Video Editing</option>
                        <option>🎨 Aesthetic Edit</option>
                        <option>⚡ Anime Edit (AMV)</option>
                    </select>
                </div>

                <div class="form-group">
                    <label>Project Details</label>
                    <textarea id="clientMsg" rows="4" placeholder="Describe the song, vibe, or effects you want..." required></textarea>
                </div>

                <button type="submit" class="main-btn" style="width: 100%; margin-top: 8px;">
                    Send Request ✨
                </button>

                <div class="success-msg" id="successMsg">
                    ✅ Thanks! Your edit request has been prepared.
                </div>
            </form>
        </div>

    </div>

</section>
    
<footer>
    © 2026 edit_with_paras_ | Create Your Own Style.
</footer>

<script>

function toggleMenu() {
    document.getElementById("dropdown").classList.toggle("show");
}

function showPage(pageName, event) {
    if (event) {
        event.preventDefault();
    }

    const target = document.getElementById(pageName);
    if (!target) return;

    document.querySelectorAll(".page").forEach(page => {
        page.classList.remove("active");
    });

    target.classList.add("active");
    document.getElementById("dropdown").classList.remove("show");

    window.scrollTo({ top: 0, behavior: "smooth" });
}

function copyPhoneNumber() {
    navigator.clipboard.writeText("9627208762").then(() => {
        const msg = document.getElementById("copyMsg");
        msg.style.display = "block";
        setTimeout(() => {
            msg.style.display = "none";
        }, 2500);
    });
}

function submitContact(event) {
    event.preventDefault();
    const name = document.getElementById("clientName").value;
    const contact = document.getElementById("clientContact").value;
    const style = document.getElementById("editType").value;
    const msg = document.getElementById("clientMsg").value;

    document.getElementById("successMsg").style.display = "block";

    const subject = encodeURIComponent(`New ${style} Request from ${name}`);
    const body = encodeURIComponent(`Name: ${name}\nContact: ${contact}\nStyle: ${style}\n\nDetails:\n${msg}`);
    window.location.href = `mailto:editwithparas@gmail.com?subject=${subject}&body=${body}`;
}

document.addEventListener("click", function(event) {
    const menu = document.getElementById("menuContainer");
    const dropdown = document.getElementById("dropdown");
    if (!menu.contains(event.target)) {
        dropdown.classList.remove("show");
    }
});

</script>

</body>
</html>
