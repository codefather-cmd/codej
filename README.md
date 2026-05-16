<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>ODC Cyber Learning Hub</title>

<!-- Google Fonts -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;600;700;800&family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">

<!-- Font Awesome -->
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css"/>

<style>

/* =========================
GLOBAL
========================= */

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    scroll-behavior:smooth;
}

:root{
    --bg:#050b14;
    --bg2:#08111f;
    --cyan:#00e5ff;
    --blue:#1f6fff;
    --white:#ffffff;
    --glass:rgba(255,255,255,.08);
    --border:rgba(255,255,255,.12);
}

body{
    font-family:'Poppins',sans-serif;
    background:linear-gradient(135deg,#050b14,#08111f,#0d1b2d);
    color:#fff;
    overflow-x:hidden;
}

/* =========================
SCROLLBAR
========================= */

::-webkit-scrollbar{
    width:10px;
}

::-webkit-scrollbar-thumb{
    background:var(--cyan);
    border-radius:20px;
}

/* =========================
PARTICLES
========================= */

#particles{
    position:fixed;
    width:100%;
    height:100%;
    top:0;
    left:0;
    z-index:0;
    overflow:hidden;
}

.particle{
    position:absolute;
    width:4px;
    height:4px;
    background:var(--cyan);
    border-radius:50%;
    opacity:.4;
    animation:float linear infinite;
}

@keyframes float{
    0%{
        transform:translateY(100vh) scale(0);
    }
    100%{
        transform:translateY(-10vh) scale(1);
    }
}

/* =========================
CURSOR
========================= */

.cursor{
    width:18px;
    height:18px;
    border:2px solid var(--cyan);
    border-radius:50%;
    position:fixed;
    transform:translate(-50%,-50%);
    pointer-events:none;
    z-index:99999;
    box-shadow:0 0 20px var(--cyan);
}

/* =========================
TASKBAR
========================= */

.taskbar{
    position:fixed;
    top:0;
    left:0;
    width:100%;
    height:75px;
    background:rgba(5,11,20,.85);
    backdrop-filter:blur(20px);
    border-bottom:1px solid rgba(255,255,255,.08);
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding:0 30px;
    z-index:9999;
}

.logo{
    display:flex;
    align-items:center;
    gap:12px;
    color:var(--cyan);
    font-family:'Orbitron',sans-serif;
    font-weight:700;
    text-shadow:0 0 15px var(--cyan);
}

.logo i{
    font-size:1.5rem;
}

.nav-links{
    display:flex;
    gap:25px;
}

.nav-links a{
    color:#fff;
    text-decoration:none;
    transition:.3s;
    display:flex;
    align-items:center;
    gap:8px;
}

.nav-links a:hover{
    color:var(--cyan);
    transform:translateY(-3px);
}

.task-right{
    display:flex;
    align-items:center;
    gap:12px;
}

.task-btn{
    width:45px;
    height:45px;
    border:none;
    border-radius:12px;
    background:rgba(255,255,255,.08);
    color:var(--cyan);
    cursor:pointer;
    transition:.4s;
}

.task-btn:hover{
    transform:translateY(-4px);
    box-shadow:0 0 20px var(--cyan);
}

.mobile-btn{
    display:none;
}

/* =========================
SIDEBAR
========================= */

.sidebar{
    position:fixed;
    top:0;
    left:-300px;
    width:280px;
    height:100%;
    background:rgba(5,11,20,.96);
    backdrop-filter:blur(20px);
    padding:100px 30px;
    transition:.5s;
    z-index:9998;
    border-right:1px solid rgba(255,255,255,.08);
}

.sidebar.active{
    left:0;
}

.sidebar h2{
    color:var(--cyan);
    font-family:'Orbitron',sans-serif;
    margin-bottom:40px;
}

.sidebar ul{
    list-style:none;
}

.sidebar ul li{
    margin:20px 0;
}

.sidebar ul li a{
    color:#fff;
    text-decoration:none;
    transition:.3s;
}

.sidebar ul li a:hover{
    color:var(--cyan);
    margin-left:10px;
}

/* =========================
SECTIONS
========================= */

section{
    padding:110px 8%;
    position:relative;
    z-index:2;
}

.section-title{
    text-align:center;
    margin-bottom:60px;
}

.section-title h2{
    font-size:3rem;
    color:var(--cyan);
    font-family:'Orbitron',sans-serif;
    text-shadow:0 0 20px var(--cyan);
}

.section-title p{
    max-width:700px;
    margin:auto;
    color:#c9d7e8;
}

/* =========================
HERO
========================= */

.hero{
    height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    text-align:center;
    background:
    linear-gradient(rgba(0,0,0,.75),rgba(0,0,0,.85)),
    url('https://images.unsplash.com/photo-1516321318423-f06f85e504b3?q=80&w=1600&auto=format&fit=crop') center/cover;
}

.hero h1{
    font-size:4.5rem;
    font-family:'Orbitron',sans-serif;
    text-shadow:
    0 0 10px var(--cyan),
    0 0 30px var(--cyan);
}

.typing{
    color:var(--cyan);
}

.hero p{
    max-width:850px;
    margin:30px auto;
    line-height:1.8;
    color:#dce6f5;
}

/* =========================
BUTTONS
========================= */

.btn{
    display:inline-block;
    padding:15px 35px;
    border-radius:40px;
    text-decoration:none;
    color:#fff;
    margin:10px;
    transition:.4s;
}

.btn-primary{
    background:linear-gradient(45deg,var(--cyan),var(--blue));
    box-shadow:0 0 20px rgba(0,229,255,.4);
}

.btn-secondary{
    border:1px solid var(--cyan);
}

.btn:hover{
    transform:translateY(-5px);
    box-shadow:0 0 30px var(--cyan);
}

/* =========================
GRID + CARDS
========================= */

.grid{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
    gap:30px;
}

.glass{
    background:var(--glass);
    backdrop-filter:blur(15px);
    border:1px solid var(--border);
    border-radius:22px;
}

.card{
    padding:35px;
    transition:.5s;
}

.card:hover{
    transform:translateY(-10px);
    box-shadow:0 0 30px rgba(0,229,255,.3);
}

.card i{
    font-size:3rem;
    color:var(--cyan);
    margin-bottom:20px;
    text-shadow:0 0 20px var(--cyan);
}

.card p{
    line-height:1.7;
    color:#d1def0;
}

/* =========================
AI ROBOT
========================= */

.robot{
    text-align:center;
    margin-top:40px;
}

.robot i{
    font-size:12rem;
    color:var(--cyan);
    text-shadow:0 0 40px var(--cyan);
    animation:floatRobot 4s infinite ease-in-out;
}

@keyframes floatRobot{
    0%,100%{
        transform:translateY(0);
    }
    50%{
        transform:translateY(-20px);
    }
}

/* =========================
DASHBOARD
========================= */

.bar{
    width:100%;
    height:12px;
    background:#102030;
    border-radius:20px;
    overflow:hidden;
    margin-top:8px;
}

.fill{
    height:100%;
    background:linear-gradient(90deg,var(--cyan),var(--blue));
}

/* =========================
BLOG
========================= */

.blog-img{
    width:100%;
    height:220px;
    object-fit:cover;
    border-radius:15px;
    margin-bottom:20px;
}

/* =========================
COUNTERS
========================= */

.counter{
    font-size:3rem;
    color:var(--cyan);
    font-family:'Orbitron',sans-serif;
    text-shadow:0 0 20px var(--cyan);
}

/* =========================
CONTACT
========================= */

.contact-form{
    display:flex;
    flex-direction:column;
    gap:20px;
}

.contact-form input,
.contact-form textarea{
    padding:15px;
    border:none;
    border-radius:14px;
    background:rgba(255,255,255,.08);
    color:#fff;
    outline:none;
}

/* =========================
HIDDEN PANELS
========================= */

.hidden-panel{
    position:fixed;
    top:90px;
    right:-420px;
    width:380px;
    height:calc(100vh - 120px);
    background:rgba(5,11,20,.96);
    backdrop-filter:blur(20px);
    border:1px solid rgba(255,255,255,.08);
    border-radius:20px;
    padding:25px;
    transition:.5s;
    z-index:9999;
    overflow-y:auto;
}

.hidden-panel.active{
    right:20px;
}

.panel-header{
    display:flex;
    justify-content:space-between;
    align-items:center;
    margin-bottom:30px;
}

.panel-header h3{
    color:var(--cyan);
    font-family:'Orbitron',sans-serif;
}

.panel-header button{
    width:40px;
    height:40px;
    border:none;
    border-radius:10px;
    background:rgba(255,255,255,.08);
    color:var(--cyan);
    cursor:pointer;
}

.notify-card{
    background:rgba(255,255,255,.06);
    padding:18px;
    border-radius:14px;
    margin-bottom:20px;
    display:flex;
    gap:15px;
}

.notify-card i{
    color:var(--cyan);
}

.profile-box{
    text-align:center;
    margin-bottom:30px;
}

.profile-box img{
    width:120px;
    height:120px;
    object-fit:cover;
    border-radius:50%;
    border:3px solid var(--cyan);
    margin-bottom:15px;
    box-shadow:0 0 25px var(--cyan);
}

.profile-stats{
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:15px;
}

.stat-box{
    background:rgba(255,255,255,.06);
    padding:20px;
    border-radius:14px;
    text-align:center;
}

.stat-box span{
    display:block;
    margin-top:10px;
    color:var(--cyan);
    font-family:'Orbitron',sans-serif;
}

/* =========================
QUICK BAR
========================= */

.quick-bar{
    position:fixed;
    right:20px;
    bottom:20px;
    display:flex;
    flex-direction:column;
    gap:15px;
    z-index:9999;
}

.quick-bar button{
    width:55px;
    height:55px;
    border:none;
    border-radius:16px;
    background:rgba(255,255,255,.08);
    color:var(--cyan);
    cursor:pointer;
    transition:.4s;
}

.quick-bar button:hover{
    transform:translateY(-5px);
    box-shadow:0 0 25px var(--cyan);
}

/* =========================
FOOTER
========================= */

footer{
    padding:40px;
    text-align:center;
    border-top:1px solid rgba(255,255,255,.08);
}

/* =========================
REVEAL
========================= */

.reveal{
    opacity:0;
    transform:translateY(60px);
    transition:1s;
}

.reveal.active{
    opacity:1;
    transform:translateY(0);
}

/* =========================
RESPONSIVE
========================= */

@media(max-width:950px){

    .nav-links{
        display:none;
    }

    .mobile-btn{
        display:block;
    }

}

@media(max-width:768px){

    .hero h1{
        font-size:2.5rem;
    }

    .section-title h2{
        font-size:2rem;
    }

    .robot i{
        font-size:8rem;
    }

    .hidden-panel{
        width:92%;
        right:-100%;
    }

    .hidden-panel.active{
        right:4%;
    }

}

</style>
</head>

<body>

<!-- PARTICLES -->
<div id="particles"></div>

<!-- CURSOR -->
<div class="cursor"></div>

<!-- TASKBAR -->
<header class="taskbar">

<div class="logo">
<i class="fas fa-graduation-cap"></i>
<span>ODC HUB</span>
</div>

<nav class="nav-links">
<a href="#home"><i class="fas fa-house"></i> Home</a>
<a href="#features"><i class="fas fa-microchip"></i> Features</a>
<a href="#courses"><i class="fas fa-book-open"></i> Courses</a>
<a href="#ai"><i class="fas fa-robot"></i> AI</a>
<a href="#dashboard"><i class="fas fa-chart-line"></i> Dashboard</a>
<a href="#blog"><i class="fas fa-newspaper"></i> Blog</a>
<a href="#contact"><i class="fas fa-envelope"></i> Contact</a>
</nav>

<div class="task-right">

<button class="task-btn" onclick="openPanel('notifications-panel')">
<i class="fas fa-bell"></i>
</button>

<button class="task-btn" onclick="openPanel('profile-panel')">
<i class="fas fa-user"></i>
</button>

<button class="task-btn mobile-btn" id="menuBtn">
<i class="fas fa-bars"></i>
</button>

</div>

</header>

<!-- SIDEBAR -->
<div class="sidebar" id="sidebar">

<h2>ODC HUB</h2>

<ul>
<li><a href="#home">Home</a></li>
<li><a href="#features">Features</a></li>
<li><a href="#courses">Courses</a></li>
<li><a href="#ai">AI Assistant</a></li>
<li><a href="#dashboard">Dashboard</a></li>
<li><a href="#blog">Blog</a></li>
<li><a href="#community">Community</a></li>
<li><a href="#resources">Resources</a></li>
<li><a href="#contact">Contact</a></li>
</ul>

</div>

<!-- HERO -->
<section class="hero" id="home">

<div class="reveal">

<h1>
ODC CYBER
<span class="typing"></span>
</h1>

<p>
A futuristic digital learning platform helping ODC students overcome educational and technological barriers through AI-powered systems, virtual learning, cybersecurity training, and smart academic support.
</p>

<a href="#features" class="btn btn-primary">
Explore Platform
</a>

<a href="#contact" class="btn btn-secondary">
Join Now
</a>

</div>

</section>

<!-- FEATURES -->
<section id="features">

<div class="section-title reveal">
<h2>FUTURISTIC FEATURES</h2>
<p>Advanced educational technology systems for modern students.</p>
</div>

<div class="grid">

<div class="glass card reveal">
<i class="fas fa-robot"></i>
<h3>AI Study Assistant</h3>
<p>Personalized AI-powered academic support and intelligent tutoring systems.</p>
</div>

<div class="glass card reveal">
<i class="fas fa-video"></i>
<h3>Virtual Classes</h3>
<p>Interactive online learning experiences and digital classrooms.</p>
</div>

<div class="glass card reveal">
<i class="fas fa-shield-halved"></i>
<h3>Cybersecurity Training</h3>
<p>Professional ethical hacking and advanced cyber defense skills.</p>
</div>

<div class="glass card reveal">
<i class="fas fa-book"></i>
<h3>Downloadable Notes</h3>
<p>Offline educational resources and digital study materials.</p>
</div>

</div>

</section>

<!-- COURSES -->
<section id="courses">

<div class="section-title reveal">
<h2>CYBER COURSES</h2>
<p>Modern digital learning programs for future professionals.</p>
</div>

<div class="grid">

<div class="glass card reveal">
<i class="fas fa-code"></i>
<h3>Web Development</h3>
<p>Frontend and backend web technologies and frameworks.</p>
</div>

<div class="glass card reveal">
<i class="fas fa-brain"></i>
<h3>Artificial Intelligence</h3>
<p>Machine learning and intelligent computing systems.</p>
</div>

<div class="glass card reveal">
<i class="fas fa-network-wired"></i>
<h3>Networking</h3>
<p>Routers, switches, and network infrastructure technologies.</p>
</div>

<div class="glass card reveal">
<i class="fas fa-database"></i>
<h3>Database Systems</h3>
<p>Modern SQL databases and cloud storage solutions.</p>
</div>

</div>

</section>

<!-- AI -->
<section id="ai">

<div class="section-title reveal">
<h2>AI LEARNING ASSISTANT</h2>
<p>Smart educational support powered by futuristic artificial intelligence.</p>
</div>

<div class="glass card reveal">

<h3>ODC AI SUPPORT SYSTEM</h3>

<br>

<p>
The AI Assistant helps students solve assignments, understand difficult concepts, and receive intelligent learning recommendations in real time.
</p>

</div>

<div class="robot reveal">
<i class="fas fa-robot"></i>
</div>

</section>

<!-- DASHBOARD -->
<section id="dashboard">

<div class="section-title reveal">
<h2>STUDENT DASHBOARD</h2>
<p>Modern educational management and analytics system.</p>
</div>

<div class="grid">

<div class="glass card reveal">

<h3>Course Progress</h3>

<br>

<p>Web Development — 85%</p>
<div class="bar">
<div class="fill" style="width:85%"></div>
</div>

<br>

<p>Cybersecurity — 72%</p>
<div class="bar">
<div class="fill" style="width:72%"></div>
</div>

</div>

<div class="glass card reveal">

<h3>Academic Statistics</h3>

<br>

<p>Completed Assignments: 48</p>
<p>Pending Assignments: 5</p>
<p>Average Performance: 92%</p>

</div>

<div class="glass card reveal">

<h3>Notifications</h3>

<br>

<p><i class="fas fa-bell"></i> New cybersecurity workshop available.</p>

<br>

<p><i class="fas fa-calendar"></i> Virtual networking class tomorrow.</p>

</div>

</div>

</section>

<!-- BLOG -->
<section id="blog">

<div class="section-title reveal">
<h2>TECH ARTICLES</h2>
<p>Educational technology insights and digital innovation topics.</p>
</div>

<div class="grid">

<div class="glass card reveal">

<img src="https://images.unsplash.com/photo-1518770660439-4636190af475?q=80&w=1200&auto=format&fit=crop" class="blog-img">

<h3>Artificial Intelligence in Education</h3>

<p>
AI systems are transforming education through personalized learning and smart automation technologies.
</p>

</div>

<div class="glass card reveal">

<img src="https://images.unsplash.com/photo-1498050108023-c5249f4df085?q=80&w=1200&auto=format&fit=crop" class="blog-img">

<h3>Programming for Beginners</h3>

<p>
Programming develops problem-solving skills and creates modern digital opportunities.
</p>

</div>

</div>

</section>

<!-- COMMUNITY -->
<section id="community">

<div class="section-title reveal">
<h2>STUDENT COMMUNITY</h2>
<p>Collaborative digital learning environment for ODC students.</p>
</div>

<div class="grid">

<div class="glass card reveal">
<i class="fas fa-users"></i>
<h3>Networking Club</h3>
<p>Collaborative networking infrastructure projects and mentorship.</p>
</div>

<div class="glass card reveal">
<i class="fas fa-laptop-code"></i>
<h3>Programming Community</h3>
<p>Interactive coding challenges and development mentorship.</p>
</div>

<div class="glass card reveal">
<i class="fas fa-user-graduate"></i>
<h3>Success Stories</h3>
<p>Students achieving professional growth through digital education.</p>
</div>

</div>

</section>

<!-- RESOURCES -->
<section id="resources">

<div class="section-title reveal">
<h2>LEARNING RESOURCES</h2>
<p>Professional educational materials and downloadable content.</p>
</div>

<div class="grid">

<div class="glass card reveal">
<i class="fas fa-file-pdf"></i>
<h3>Networking Fundamentals PDF</h3>
<p>Comprehensive networking educational guide and diagrams.</p>
</div>

<div class="glass card reveal">
<i class="fas fa-file-video"></i>
<h3>Cybersecurity Tutorials</h3>
<p>Advanced security and ethical hacking video lessons.</p>
</div>

<div class="glass card reveal">
<i class="fas fa-file-code"></i>
<h3>Programming Exercises</h3>
<p>Hands-on coding practice and development projects.</p>
</div>

</div>

</section>

<!-- STATS -->
<section>

<div class="section-title reveal">
<h2>PLATFORM IMPACT</h2>
<p>Transforming education through futuristic digital innovation.</p>
</div>

<div class="grid">

<div class="glass card reveal">
<div class="counter" data-target="10000">0</div>
<p>Students Supported</p>
</div>

<div class="glass card reveal">
<div class="counter" data-target="500">0</div>
<p>Courses Available</p>
</div>

<div class="glass card reveal">
<div class="counter" data-target="95">0</div>
<p>Satisfaction Rate</p>
</div>

<div class="glass card reveal">
<div class="counter" data-target="24">0</div>
<p>Technical Support</p>
</div>

</div>

</section>

<!-- CONTACT -->
<section id="contact">

<div class="section-title reveal">
<h2>CONTACT US</h2>
<p>Reach our educational support team anytime.</p>
</div>

<div class="grid">

<form class="glass card contact-form reveal">

<input type="text" placeholder="Your Name">

<input type="email" placeholder="Your Email">

<textarea rows="6" placeholder="Your Message"></textarea>

<button class="btn btn-primary">
Send Message
</button>

</form>

<div class="glass card reveal">

<h3>ODC Cyber Learning Hub</h3>

<br>

<p>
<i class="fas fa-envelope"></i>
odcsupport@cyberhub.com
</p>

<br>

<p>
<i class="fas fa-phone"></i>
+255 700 123 456
</p>

<br>

<p>
<i class="fas fa-location-dot"></i>
Arusha, Tanzania
</p>

</div>

</div>

</section>

<!-- FOOTER -->
<footer>
© 2026 ODC Cyber Learning Hub | All Rights Reserved
</footer>

<!-- HIDDEN PANELS -->

<div class="hidden-panel" id="notifications-panel">

<div class="panel-header">

<h3>
<i class="fas fa-bell"></i>
Notifications
</h3>

<button onclick="closePanels()">
<i class="fas fa-xmark"></i>
</button>

</div>

<div class="notify-card">
<i class="fas fa-circle-info"></i>
<p>New AI course available for registration.</p>
</div>

<div class="notify-card">
<i class="fas fa-calendar"></i>
<p>Virtual networking class starts tomorrow.</p>
</div>

</div>

<div class="hidden-panel" id="profile-panel">

<div class="panel-header">

<h3>
<i class="fas fa-user"></i>
Student Profile
</h3>

<button onclick="closePanels()">
<i class="fas fa-xmark"></i>
</button>

</div>

<div class="profile-box">

<img src="https://images.unsplash.com/photo-1500648767791-00dcc994a43e?q=80&w=400&auto=format&fit=crop">

<h2>Joshua Osward</h2>

<p>ODC Student</p>

</div>

<div class="profile-stats">

<div class="stat-box">
<h4>Courses</h4>
<span>8</span>
</div>

<div class="stat-box">
<h4>Certificates</h4>
<span>5</span>
</div>

<div class="stat-box">
<h4>Progress</h4>
<span>92%</span>
</div>

</div>

</div>

<!-- QUICK BAR -->
<div class="quick-bar">

<button onclick="window.scrollTo({top:0,behavior:'smooth'})">
<i class="fas fa-arrow-up"></i>
</button>

<button onclick="document.getElementById('contact').scrollIntoView({behavior:'smooth'})">
<i class="fas fa-headset"></i>
</button>

</div>

<script>

/* =========================
SIDEBAR
========================= */

const menuBtn = document.getElementById('menuBtn');
const sidebar = document.getElementById('sidebar');

menuBtn.onclick = ()=>{
    sidebar.classList.toggle('active');
};

/* =========================
CURSOR
========================= */

const cursor = document.querySelector('.cursor');

document.addEventListener('mousemove',(e)=>{
    cursor.style.left = e.clientX + 'px';
    cursor.style.top = e.clientY + 'px';
});

/* =========================
PARTICLES
========================= */

const particles = document.getElementById('particles');

for(let i=0;i<90;i++){

    const particle = document.createElement('div');

    particle.classList.add('particle');

    particle.style.left = Math.random()*100 + '%';

    particle.style.animationDuration =
    (Math.random()*10+5)+'s';

    particle.style.opacity = Math.random();

    particles.appendChild(particle);
}

/* =========================
TYPING EFFECT
========================= */

const typing = document.querySelector('.typing');

const words = [
'LEARNING HUB',
'DIGITAL CAMPUS',
'AI EDUCATION',
'SMART FUTURE'
];

let wordIndex = 0;
let charIndex = 0;
let deleting = false;

function typeEffect(){

    const current = words[wordIndex];

    if(!deleting){
        typing.textContent = current.substring(0,charIndex++);
    }else{
        typing.textContent = current.substring(0,charIndex--);
    }

    if(charIndex === current.length + 1){
        deleting = true;
        setTimeout(typeEffect,1000);
        return;
    }

    if(charIndex === 0){
        deleting = false;
        wordIndex = (wordIndex + 1) % words.length;
    }

    setTimeout(typeEffect,deleting ? 60 : 120);
}

typeEffect();

/* =========================
REVEAL
========================= */

const reveals = document.querySelectorAll('.reveal');

window.addEventListener('scroll',reveal);

function reveal(){

    reveals.forEach(reveal=>{

        const top = reveal.getBoundingClientRect().top;
        const windowHeight = window.innerHeight;

        if(top < windowHeight - 100){
            reveal.classList.add('active');
        }

    });

}

reveal();

/* =========================
COUNTERS
========================= */

const counters = document.querySelectorAll('.counter');

counters.forEach(counter=>{

    const update = ()=>{

        const target = +counter.dataset.target;
        const count = +counter.innerText;

        const increment = target / 100;

        if(count < target){

            counter.innerText = Math.ceil(count + increment);

            setTimeout(update,20);

        }else{

            counter.innerText = target + '+';

        }

    };

    update();

});

/* =========================
PANELS
========================= */

function openPanel(panelId){

    closePanels();

    document
    .getElementById(panelId)
    .classList.add('active');
}

function closePanels(){

    document
    .querySelectorAll('.hidden-panel')
    .forEach(panel=>{
        panel.classList.remove('active');
    });

}

document.addEventListener('keydown',(e)=>{

    if(e.key === 'Escape'){
        closePanels();
    }

});

</script>

</body>
</html>
