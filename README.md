# portfolio

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Your Name | Portfolio</title>
    <style>
        /* CSS Reset & Variable Setup */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --bg-color: #ffffff;
            --text-color: #1a1a1a;
            --text-muted: #767676;
            --border-color: #eeeeee;
            --font-main: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: var(--font-main);
            background-color: var(--bg-color);
            color: var(--text-color);
            line-height: 1.6;
            overflow-x: hidden;
        }

        a {
            color: inherit;
            text-decoration: none;
            transition: opacity 0.2s ease;
        }

        a:hover {
            opacity: 0.6;
        }

        /* --- HEADER & NAVIGATION --- */
        header {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            padding: 30px 40px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            z-index: 100;
            background-color: rgba(255, 255, 255, 0.9);
            backdrop-filter: blur(5px);
        }

        .logo {
            font-size: 1.25rem;
            font-weight: 500;
            letter-spacing: 0.1em;
            text-transform: uppercase;
        }

        /* Menu Button */
        .menu-btn {
            background: none;
            border: none;
            cursor: pointer;
            display: flex;
            flex-direction: column;
            gap: 6px;
            z-index: 101;
            padding: 10px;
        }

        .menu-btn span {
            display: block;
            width: 24px;
            height: 1px;
            background-color: var(--text-color);
            transition: transform 0.3s ease, opacity 0.3s ease;
        }

        /* Nav Drawer */
        nav {
            position: fixed;
            top: 0;
            right: -300px;
            width: 300px;
            height: 100vh;
            background-color: var(--bg-color);
            box-shadow: -5px 0 25px rgba(0,0,0,0.05);
            padding: 120px 40px 40px 40px;
            display: flex;
            flex-direction: column;
            gap: 25px;
            z-index: 99;
            transition: right 0.4s cubic-bezier(0.16, 1, 0.3, 1);
        }

        nav.active {
            right: 0;
        }

        /* Toggle Menu Animations */
        .menu-btn.active span:nth-child(1) {
            transform: translateY(7px) rotate(45deg);
        }
        .menu-btn.active span:nth-child(2) {
            opacity: 0;
        }
        .menu-btn.active span:nth-child(3) {
            transform: translateY(-7px) rotate(-45deg);
        }

        .nav-links a {
            font-size: 0.95rem;
            letter-spacing: 0.15em;
            text-transform: uppercase;
            display: block;
            margin-bottom: 20px;
        }

        .nav-footer {
            margin-top: auto;
            font-size: 0.8rem;
            color: var(--text-muted);
        }

        /* --- MAIN LAYOUT & SECTIONS --- */
        main {
            padding: 140px 40px 60px 40px;
            max-width: 1600px;
            margin: 0 auto;
        }

        section {
            padding-top: 60px;
            margin-bottom: 120px;
        }

        .section-header {
            font-size: 0.8rem;
            text-transform: uppercase;
            letter-spacing: 0.2em;
            color: var(--text-muted);
            margin-bottom: 40px;
            border-bottom: 1px solid var(--border-color);
            padding-bottom: 10px;
        }

        /* Intro / Hero */
        .intro-section {
            padding-top: 0;
            margin-bottom: 80px;
            max-width: 900px;
        }

        .intro-section h1 {
            font-size: 2.25rem;
            font-weight: 400;
            line-height: 1.4;
            letter-spacing: -0.01em;
            margin-bottom: 20px;
        }

        .intro-section p {
            color: var(--text-muted);
            font-size: 1.05rem;
        }

        /* --- PORTFOLIO GALLERY GRID --- */
        .grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 40px 30px;
        }

        .grid-item {
            display: flex;
            flex-direction: column;
        }

        .image-wrapper {
            width: 100%;
            aspect-ratio: 4 / 3;
            background-color: #f5f5f5;
            overflow: hidden;
            margin-bottom: 15px;
        }

        .image-wrapper img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.6s cubic-bezier(0.16, 1, 0.3, 1);
        }

        .grid-item:hover .image-wrapper img {
            transform: scale(1.03);
        }

        .item-meta {
            font-size: 0.75rem;
            color: var(--text-muted);
            text-transform: uppercase;
            letter-spacing: 0.1em;
            margin-bottom: 4px;
        }

        .item-title {
            font-size: 1rem;
            font-weight: 400;
        }

        /* --- ABOUT ME SECTION --- */
        .about-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 60px;
            max-width: 1200px;
        }

        .about-bio {
            font-size: 1.15rem;
            line-height: 1.7;
            color: #333;
        }

        .about-bio p {
            margin-bottom: 20px;
        }

        /* --- EXPERTISE & SKILLS SECTION --- */
        .skills-content {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 40px;
        }

        .skills-column h3 {
            font-size: 1.1rem;
            font-weight: 500;
            margin-bottom: 20px;
            letter-spacing: 0.05em;
        }

        .skills-list {
            list-style: none;
        }

        .skills-list li {
            font-size: 0.95rem;
            padding: 10px 0;
            border-bottom: 1px solid var(--border-color);
            color: #444;
            display: flex;
            justify-content: space-between;
        }

        .skills-list li span.detail {
            color: var(--text-muted);
            font-size: 0.85rem;
        }

        /* --- FOOTER --- */
        footer {
            padding: 60px 40px;
            max-width: 1600px;
            margin: 0 auto;
            border-top: 1px solid var(--border-color);
            display: flex;
            justify-content: space-between;
            font-size: 0.8rem;
            color: var(--text-muted);
        }

        /* --- RESPONSIVE DESIGN --- */
        @media (max-width: 1024px) {
            .grid {
                grid-template-columns: repeat(2, 1fr);
            }
            .skills-content {
                grid-template-columns: 1fr;
                gap: 30px;
            }
            .about-content {
                grid-template-columns: 1fr;
                gap: 30px;
            }
        }

        @media (max-width: 600px) {
            header {
                padding: 20px;
            }
            main {
                padding: 100px 20px 40px 20px;
            }
            .intro-section h1 {
                font-size: 1.6rem;
            }
            .grid {
                grid-template-columns: 1fr;
                gap: 30px;
            }
            footer {
                padding: 40px 20px;
                flex-direction: column;
                gap: 15px;
            }
        }
    </style>
</head>
<body>

    <header>
        <div class="logo"><a href="#">YOUR NAME</a></div>
        <button class="menu-btn" aria-label="Toggle Menu" onclick="toggleMenu()">
            <span></span>
            <span></span>
            <span></span>
        </button>
    </header>

    <nav id="sidebar">
        <div class="nav-links">
            <a href="#portfolio" onclick="toggleMenu()">Portfolio</a>
            <a href="#about" onclick="toggleMenu()">About Me</a>
            <a href="#expertise" onclick="toggleMenu()">Expertise & Skills</a>
            <a href="mailto:youremail@example.com">Contact</a>
        </div>
        <div class="nav-footer">
            <p>&copy; 2026 Your Name.</p>
            <p>All Rights Reserved.</p>
        </div>
    </nav>

    <main>
        <section class="intro-section">
            <h1>Photo Editor, Creative Coordinator, and Graphic Designer translating visual stories into structured art directions.</h1>
            <p>Based online — Available for global commissions.</p>
        </section>

        <section id="portfolio">
            <div class="section-header">Selected Works</div>
            <div class="grid">
                
                <a href="#" class="grid-item">
                    <div class="image-wrapper">
                        <img src="https://images.unsplash.com/photo-1618005182384-a83a8bd57fbe?q=80&w=800&auto=format&fit=crop" alt="Editorial Layout">
                    </div>
                    <div class="item-meta">Graphic Design</div>
                    <div class="item-title">Editorial Identity for 'The Room' Magazine</div>
                </a>

                <a href="#" class="grid-item">
                    <div class="image-wrapper">
                        <img src="https://images.unsplash.com/photo-1541701494587-cb58502866ab?q=80&w=800&auto=format&fit=crop" alt="Color Grading">
                    </div>
                    <div class="item-meta">Photo Editing</div>
                    <div class="item-title">Visual Retouching & Color Grading Series</div>
                </a>

                <a href="#" class="grid-item">
                    <div class="image-wrapper">
                        <img src="https://images.unsplash.com/photo-1506157786151-b8491531f063?q=80&w=800&auto=format&fit=crop" alt="Production Management">
                    </div>
                    <div class="item-meta">Creative Coordination</div>
                    <div class="item-title">Spring Campaign Production & Logistics</div>
                </a>

            </div>
        </section>

        <section id="about">
            <div class="section-header">About Me</div>
            <div class="about-content">
                <div class="about-bio">
                    <p>I operate at the intersection of aesthetic precision and structural execution. With a background split across graphic communication, comprehensive photo post-production, and behind-the-scenes project management, I bridge the gap between creative concepts and final deployment.</p>
                    <p>Whether raw concepts require rigorous art direction or complex photographic workflows need meticulous asset management, I ensure every moving piece aligns perfectly with the primary vision.</p>
                </div>
                <div class="about-bio">
                    <p style="color: var(--text-muted);">Currently accepting select freelance opportunities, agency contracts, and long-term publication collaborations worldwide.</p>
                </div>
            </div>
        </section>

        <section id="expertise">
            <div class="section-header">Expertise & Skills</div>
            <div class="skills-content">
                
                <div class="skills-column">
                    <h3>Photo Editing</h3>
                    <ul class="skills-list">
                        <li>High-End Retouching <span class="detail">Commercial</span></li>
                        <li>Color Grading & Correction <span class="detail">RAW</span></li>
                        <li>E-Commerce Batch Processing <span class="detail">High Volume</span></li>
                        <li>Archival Image Restoration <span class="detail">Fine Art</span></li>
                        <li>Adobe Lightroom & Photoshop <span class="detail">Expert</span></li>
                    </ul>
                </div>

                <div class="skills-column">
                    <h3>Creative Coordination</h3>
                    <ul class="skills-list">
                        <li>Art Direction Support <span class="detail">Campaigns</span></li>
                        <li>Moodboard & Concept Design <span class="detail">Pre-Prod</span></li>
                        <li>Vendor & Talent Liaison <span class="detail">On-Set</span></li>
                        <li>Asset & File Management <span class="detail">DAM Systems</span></li>
                        <li>Project Timelines <span class="detail">Asana / Notion</span></li>
                    </ul>
                </div>

                <div class="skills-column">
                    <h3>Graphic Design</h3>
                    <ul class="skills-list">
                        <li>Editorial & Layout Design <span class="detail">Print/Digital</span></li>
                        <li>Brand Visual Identity <span class="detail">Typography</span></li>
                        <li>Digital Marketing Collateral <span class="detail">Web Elements</span></li>
                        <li>Vector Asset Creation <span class="detail">Illustrator</span></li>
                        <li>Adobe InDesign & Figma <span class="detail">Advanced</span></li>
                    </ul>
                </div>

            </div>
        </section>

    </main>

    <footer>
        <div>&copy; 2026 Your Name Studio</div>
        <div>Built Minimalist for GitHub Pages</div>
    </footer>

    <script>
        function toggleMenu() {
            const menuBtn = document.querySelector('.menu-btn');
            const sidebar = document.getElementById('sidebar');
            
            menuBtn.classList.toggle('active');
            sidebar.classList.toggle('active');
        }

        // Close menu if clicked outside sidebar
        document.addEventListener('click', function(event) {
            const sidebar = document.getElementById('sidebar');
            const menuBtn = document.querySelector('.menu-btn');
            
            if (!sidebar.contains(event.target) && !menuBtn.contains(event.target) && sidebar.classList.contains('active')) {
                toggleMenu();
            }
        });
    </script>
</body>
</html>
