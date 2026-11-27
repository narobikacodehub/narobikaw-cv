<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Narobikaw Wendim Aderu - CV</title>

<link href="https://googleapis.com" rel="stylesheet">

<style>
:root {
    --sidebar-bg: #0f172a;
    --sidebar-card: #1e293b;
    --accent-color: #3b82f6;
    --accent-light: #60a5fa;
    --subtitle-color: #93c5fd;
    --page-bg: #f4f7fb;
}

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    font-family:'Poppins',sans-serif;
    background:var(--page-bg);
    color:#333;
    padding:20px;
    transition: background 0.3s ease;
}

.cv-container{
    max-width:1000px;
    margin:auto;
    display:grid;
    grid-template-columns:320px 1fr;
    background:white;
    border-radius:18px;
    overflow:hidden;
    box-shadow:0 10px 30px rgba(0,0,0,0.1);
}

.sidebar{
    background:var(--sidebar-bg);
    color:white;
    padding:30px;
    transition: background 0.3s ease;
}

.profile{
    text-align:center;
    margin-bottom:25px;
}

.profile h1{
    font-size:1.8rem;
    line-height:1.2;
}

.profile p{
    color:var(--subtitle-color);
    margin-top:8px;
}

.contact,
.skills,
.languages,
.interests{
    margin-top:25px;
}

.contact h3,
.skills h3,
.languages h3,
.interests h3{
    margin-bottom:12px;
    color:var(--accent-light);
    border-bottom:1px solid rgba(255,255,255,.2);
    padding-bottom:5px;
}

.contact p,
.languages p,
.interests p{
    font-size:0.9rem;
    margin-bottom:10px;
}

.skills ul{
    list-style:none;
}

.skills li{
    background:var(--sidebar-card);
    margin-bottom:8px;
    padding:8px 12px;
    border-radius:8px;
    font-size:0.9rem;
    transition: background 0.3s ease;
}

.main{
    padding:35px;
}

.section{
    margin-bottom:25px;
}

.section h2{
    color:var(--sidebar-bg);
    margin-bottom:12px;
    border-left:5px solid var(--accent-color);
    padding-left:10px;
}

.section p,
.section li{
    font-size:0.95rem;
    line-height:1.6;
}

.timeline-item{
    margin-bottom:15px;
}

.timeline-item h4{
    color:var(--accent-color);
}

.timeline-item span{
    font-size:0.85rem;
    color:#666;
}

ul{
    padding-left:20px;
}

.footer{
    margin-top:20px;
    text-align:center;
    color:#666;
    font-size:0.85rem;
}

/* Floating Color Editor Styles */
.color-toggle-btn {
    position: fixed;
    bottom: 20px;
    right: 20px;
    background: var(--sidebar-bg);
    color: #fff;
    border: 2px solid var(--accent-color);
    padding: 12px 18px;
    border-radius: 50px;
    font-family: 'Poppins', sans-serif;
    font-size: 0.9rem;
    font-weight: 600;
    cursor: pointer;
    box-shadow: 0 6px 18px rgba(0,0,0,0.25);
    z-index: 1000;
}

.color-panel {
    position: fixed;
    bottom: 75px;
    right: 20px;
    width: 270px;
    background: #ffffff;
    border: 1px solid #e2e8f0;
    border-radius: 14px;
    padding: 16px;
    box-shadow: 0 10px 28px rgba(0,0,0,0.2);
    z-index: 1000;
    display: none;
}

.color-panel.open {
    display: block;
}

.color-panel h4 {
    font-size: 0.95rem;
    margin-bottom: 12px;
    color: #0f172a;
}

.preset-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 8px;
    margin-bottom: 14px;
}

.preset-btn {
    border: 1px solid #cbd5e1;
    border-radius: 8px;
    padding: 8px;
    font-family: 'Poppins', sans-serif;
    font-size: 0.78rem;
    font-weight: 500;
    cursor: pointer;
    background: #f8fafc;
    text-align: left;
}

.preset-btn:hover {
    border-color: #3b82f6;
}

.picker-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 10px;
    font-size: 0.85rem;
}

.picker-row input[type="color"] {
    width: 42px;
    height: 30px;
    border: none;
    background: none;
    cursor: pointer;
}

@media(max-width:768px){
    .cv-container{
        grid-template-columns:1fr;
    }
}
</style>
</head>

<body>

<div class="cv-container">

    <!-- Sidebar -->
    <aside class="sidebar">

        <div class="profile">
            <h1>NAROBIKAW<br>WENDIM ADERU</h1>
            <p>Aspiring Commercial Pilot ✈️</p>
        </div>

        <div class="contact">
            <h3>Contact</h3>
            <p>📍 Sheger City, Ethiopia</p>
            <p>📱 +251 98 476 9568</p>
            <p>📧 wondimnarobika@gmail.com</p>
            <p>💻 ://github.com</p>
        </div>

        <div class="skills">
            <h3>Skills</h3>
            <ul>
                <li>HTML5</li>
                <li>CSS3</li>
                <li>GitHub</li>
                <li>VS Code</li>
                <li>Cursor AI</li>
                <li>Problem Solving</li>
                <li>Mental Arithmetic</li>
                <li>Leadership</li>
                <li>Communication</li>
            </ul>
        </div>

        <div class="languages">
            <h3>Languages</h3>
            <p>🇪🇹 Amharic - Native</p>
            <p>🇬🇧 English - Proficient</p>
            <p>🇪🇹 Afaan Oromo - Basic</p>
        </div>

        <div class="interests">
            <h3>Interests</h3>
            <p>✈️ Aviation</p>
            <p>💻 Software Development</p>
            <p>🌐 Web Design</p>
            <p>🧮 Mental Mathematics</p>
            <p>🎙 School Broadcasting</p>
            <p>🎼 Begena Music</p>
        </div>

    </aside>

    <!-- Main Content -->
    <main class="main">

        <section class="section">
            <h2>Profile</h2>
            <p>
                Driven and disciplined Grade 9 student at Joint Vision Success
                Academy with ambitions of becoming a Commercial Pilot.
                Combines leadership experience, certified mental arithmetic
                training, and self-taught web development skills. Passionate
                about aviation, technology, integrity, and continuous learning.
            </p>
        </section>

        <section class="section">
            <h2>Education</h2>

            <div class="timeline-item">
                <h4>Joint Vision Success Academy</h4>
                <span>Grade 9 Student | Expected Graduation: 2030</span>
                <ul>
                    <li>Mathematics</li>
                    <li>Physics</li>
                    <li>General Science</li>
                    <li>Information Technology</li>
                    <li>English</li>
                </ul>
            </div>

        </section>

        <section class="section">
            <h2>Leadership Experience</h2>

            <div class="timeline-item">
                <h4>School Mini Media Club</h4>
                <span>Active Member & Broadcaster | 2025 - Present</span>
                <ul>
                    <li>Deliver school announcements and broadcasts.</li>
                    <li>Support event coverage and media presentations.</li>
                    <li>Develop communication and public speaking skills.</li>
                </ul>
            </div>

            <div class="timeline-item">
                <h4>School Anti-Corruption Club</h4>
                <span>Active Member & Peer Advocate | 2025 - Present</span>
                <ul>
                    <li>Promote honesty and ethical behaviour.</li>
                    <li>Participate in awareness campaigns.</li>
                    <li>Support integrity initiatives among students.</li>
                </ul>
            </div>

        </section>

        <section class="section">
            <h2>Projects</h2>

            <div class="timeline-item">
                <h4>Begena-Themed Personal Portfolio & CV Website</h4>
                <ul>
                    <li>Designed a responsive personal portfolio website.</li>
                    <li>Built using HTML5, CSS3, VS Code, Cursor AI and GitHub.</li>
                    <li>Inspired by traditional Ethiopian Begena aesthetics.</li>
                    <li>Applied modern web design and version control practices.</li>
                </ul>
            </div>

        </section>

        <div class="footer">
            © 2026 Narobikaw Wendim Aderu | Future Commercial Pilot
        </div>

    </main>

</div>

<!-- Live Color Editor Button & Panel -->
<button class="color-toggle-btn" onclick="toggleColorPanel()">🎨 Edit Colors</button>

<div class="color-panel" id="colorPanel">
    <h4>🎨 Live Color Editor</h4>
    <div class="preset-grid">
        <button class="preset-btn" onclick="applyTheme('#0f172a','#1e293b','#3b82f6','#60a5fa','#93c5fd','#f4f7fb')">✈️ Aviation Navy</button>
        <button class="preset-btn" onclick="applyTheme('#3b2314','#5c3a21','#c58f36','#e5b567','#f3e6cf','#faf6f0')">🎼 Begena Gold</button>
        <button class="preset-btn" onclick="applyTheme('#064e3b','#065f46','#10b981','#34d399','#a7f3d0','#f0fdf4')">🌿 Emerald Green</button>
        <button class="preset-btn" onclick="applyTheme('#2e1065','#4c1d95','#8b5cf6','#a78bfa','#ddd6fe','#f5f3ff')">🌌 Royal Purple</button>
    </div>

    <div class="picker-row">
        <label for="sidebarPicker">Sidebar Color:</label>
        <input type="color" id="sidebarPicker" value="#0f172a" onchange="updateCustomColor('--sidebar-bg', this.value)">
    </div>

    <div class="picker-row">
        <label for="accentPicker">Accent Color:</label>
        <input type="color" id="accentPicker" value="#3b82f6" onchange="updateAccent(this.value)">
    </div>

    <div class="picker-row">
        <label for="bgPicker">Background:</label>
        <input type="color" id="bgPicker" value="#f4f7fb" onchange="updateCustomColor('--page-bg', this.value)">
    </div>
</div>

<script>
function toggleColorPanel() {
    document.getElementById('colorPanel').classList.toggle('open');
}

function applyTheme(sidebar, card, accent, light, subtitle, bg) {
    const root = document.documentElement;
    root.style.setProperty('--sidebar-bg', sidebar);
    root.style.setProperty('--sidebar-card', card);
