<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=yes">
    <title>Mitochondria Tutoring | Online IGCSE & A Level Biology</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700;800&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Poppins', sans-serif;
        }

        body {
            background: #f7faf8;
            color: #1e2a3e;
            line-height: 1.6;
        }

        /* Header & Navigation */
        header {
            background: linear-gradient(135deg, #0f766e, #14b8a6);
            color: white;
            padding: 20px 8%;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 4px 20px rgba(0,0,0,0.1);
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
        }

        .logo {
            font-size: 1.6rem;
            font-weight: 800;
            letter-spacing: -0.5px;
        }

        /* Mobile menu toggle */
        .menu-toggle {
            display: none;
            font-size: 1.8rem;
            cursor: pointer;
            background: none;
            border: none;
            color: white;
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 30px;
        }

        nav a {
            color: white;
            text-decoration: none;
            font-weight: 600;
            transition: 0.3s;
        }

        nav a:hover {
            color: #ccfbf1;
        }

        /* Hero Section */
        .hero {
            min-height: 85vh;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            background: linear-gradient(rgba(15, 118, 110, 0.85), rgba(20, 184, 166, 0.85)), url('https://images.unsplash.com/photo-1532187863486-abf9dbad1b69?auto=format&fit=crop&w=1600&q=80');
            background-size: cover;
            background-position: center;
            color: white;
            padding: 40px;
        }

        .hero-content {
            max-width: 800px;
        }

        .hero h1 {
            font-size: 3rem;
            margin-bottom: 20px;
            font-weight: 800;
        }

        .hero p {
            font-size: 1.2rem;
            margin-bottom: 30px;
        }

        /* Buttons */
        .btn {
            display: inline-block;
            padding: 14px 35px;
            background: white;
            color: #0f766e;
            text-decoration: none;
            border-radius: 50px;
            font-weight: 700;
            transition: 0.3s;
            box-shadow: 0 4px 10px rgba(0,0,0,0.1);
        }

        .btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 20px rgba(0,0,0,0.15);
        }

        .btn-small {
            display: inline-block;
            padding: 10px 24px;
            background: #0f766e;
            color: white;
            text-decoration: none;
            border-radius: 40px;
            font-weight: 600;
            font-size: 0.9rem;
            transition: 0.3s;
            margin-top: 10px;
        }

        .btn-small:hover {
            background: #0d5c56;
            transform: translateY(-2px);
        }

        .btn-outline {
            background: transparent;
            border: 2px solid #0f766e;
            color: #0f766e;
        }

        .btn-outline:hover {
            background: #0f766e;
            color: white;
        }

        /* Sections */
        section {
            padding: 80px 8%;
        }

        .section-title {
            text-align: center;
            margin-bottom: 50px;
        }

        .section-title h2 {
            font-size: 2.2rem;
            color: #0f766e;
            font-weight: 700;
        }

        .section-title p {
            color: #4a5568;
            max-width: 700px;
            margin: 10px auto 0;
        }

        /* Cards Grid */
        .cards {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
            gap: 30px;
        }

        .card {
            background: white;
            padding: 35px 25px;
            border-radius: 20px;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.05);
            text-align: center;
            transition: 0.3s;
        }

        .card:hover {
            transform: translateY(-8px);
            box-shadow: 0 20px 30px rgba(0, 0, 0, 0.1);
        }

        .card h3 {
            color: #0f766e;
            margin-bottom: 15px;
            font-size: 1.5rem;
        }

        /* Summer Highlight */
        .summer-highlight {
            background: linear-gradient(120deg, #fef9e3, #fff4d9);
            border-radius: 30px;
            padding: 50px;
            text-align: center;
            margin: 30px 0;
            box-shadow: 0 15px 35px rgba(0,0,0,0.05);
        }

        .summer-highlight h3 {
            font-size: 2rem;
            color: #b45309;
            margin-bottom: 20px;
        }

        .summer-highlight .btn {
            background: #b45309;
            color: white;
            margin-top: 20px;
        }

        /* About */
        .about {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 50px;
            align-items: center;
        }

        .about img {
            width: 100%;
            border-radius: 30px;
            box-shadow: 0 15px 30px rgba(0,0,0,0.1);
        }

        /* Results / Stats */
        .results {
            background: #0f766e;
            color: white;
        }

        .stats {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
            gap: 40px;
            text-align: center;
        }

        .stat h3 {
            font-size: 2.8rem;
            font-weight: 800;
        }

        /* Testimonials */
        .testimonials {
            background: #e6f4f1;
        }
        .testimonial-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 30px;
            margin-top: 40px;
        }
        .testimonial-card {
            background: white;
            padding: 30px;
            border-radius: 20px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
            font-style: italic;
        }
        .testimonial-card span {
            display: block;
            margin-top: 20px;
            font-weight: 700;
            color: #0f766e;
        }

        /* FAQ */
        .faq-grid {
            max-width: 800px;
            margin: 0 auto;
        }
        .faq-item {
            background: white;
            margin-bottom: 20px;
            border-radius: 20px;
            padding: 20px 30px;
            box-shadow: 0 5px 12px rgba(0,0,0,0.05);
        }
        .faq-item h4 {
            color: #0f766e;
            font-size: 1.2rem;
            margin-bottom: 8px;
        }

        /* Resources & Exam Boards */
        .resources {
            background: #e6f4f1;
        }
        .resource-links {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 25px;
            margin: 30px 0;
        }
        .resource-card {
            background: white;
            padding: 25px 30px;
            border-radius: 20px;
            text-align: center;
            min-width: 200px;
            transition: 0.3s;
        }
        .exam-boards {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 15px;
            margin-top: 20px;
        }
        .exam-badge {
            background: white;
            padding: 12px 28px;
            border-radius: 50px;
            text-decoration: none;
            color: #0f766e;
            font-weight: 600;
            transition: 0.3s;
        }
        .exam-badge:hover {
            background: #0f766e;
            color: white;
        }

        /* Contact */
        .contact {
            text-align: center;
        }
        .contact-box {
            max-width: 550px;
            margin: auto;
            background: white;
            padding: 45px;
            border-radius: 30px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.08);
        }

        footer {
            background: #083344;
            color: white;
            text-align: center;
            padding: 30px 8%;
        }

        /* Mobile Responsive */
        @media (max-width: 768px) {
            .hero h1 {
                font-size: 2rem;
            }
            .about {
                grid-template-columns: 1fr;
            }
            nav ul {
                display: none;
                flex-direction: column;
                width: 100%;
                text-align: center;
                gap: 15px;
                padding: 20px 0 10px;
            }
            nav ul.show {
                display: flex;
            }
            .menu-toggle {
                display: block;
            }
            .summer-highlight {
                padding: 30px 20px;
            }
            .summer-highlight h3 {
                font-size: 1.6rem;
            }
        }
    </style>
</head>
<body>
    <header>
        <nav>
            <div class="logo">🧬 Mitochondria Tutoring</div>
            <button class="menu-toggle" id="menuToggle">☰</button>
            <ul id="navMenu">
                <li><a href="#courses">Courses</a></li>
                <li><a href="#summer">Summer Bridge</a></li>
                <li><a href="#resources">Resources</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#testimonials">Reviews</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>

    <section class="hero">
        <div class="hero-content">
            <h1>Online Biology Tutoring for IGCSE & A Level</h1>
            <p>Build confidence, master challenging topics, and achieve top grades with personalized online Biology lessons.</p>
            <a href="#contact" class="btn">📅 Book a Free Consultation</a>
        </div>
    </section>

    <section id="courses">
        <div class="section-title">
            <h2>What I Offer</h2>
            <p>Fully online — learn from anywhere, at your own pace.</p>
        </div>
        <div class="cards">
            <div class="card">
                <h3>🔬 IGCSE Biology</h3>
                <p>Complete syllabus coverage, exam techniques, and revision strategies tailored to CIE & Edexcel.</p>
            </div>
            <div class="card">
                <h3>🧪 A Level Biology</h3>
                <p>Advanced topics: molecular biology, genetics, ecology, physiology, and more.</p>
            </div>
            <div class="card">
                <h3>📝 Exam Preparation</h3>
                <p>Past paper practice, mark scheme analysis, and targeted improvement plans.</p>
            </div>
            <div class="card">
                <h3>🎯 One-to-One Support</h3>
                <p>Personalized lessons built around your strengths and goals.</p>
            </div>
        </div>
    </section>

    <!-- Summer Transition Course -->
    <section id="summer">
        <div class="summer-highlight">
            <h3>☀️ Summer Transition: IGCSE → A Level</h3>
            <p style="font-size:1.1rem; max-width:700px; margin:0 auto;">Get a head start on A Level Biology. This intensive 6‑week course bridges key concepts, strengthens your foundation, and builds confidence before term begins. Perfect for students aiming for top grades.</p>
            <a href="#contact" class="btn">🚀 Save My Spot for Summer</a>
        </div>
    </section>

    <section id="about">
        <div class="section-title">
            <h2>About Mariameta, Your Biology Tutor</h2>
        </div>
        <div class="about">
            <img src="https://images.unsplash.com/photo-1579165466741-7f35e4755660?auto=format&fit=crop&w=1000&q=80" alt="Mariameta - Biology Tutor">
            <div>
                <h3 style="color:#0f766e; margin-bottom:15px;">Helping Students Succeed in Biology</h3>
                <p>I specialize in teaching Biology at IGCSE and A Level, making complex topics simple through real‑world examples and interactive learning. My approach is patient, encouraging, and exam‑focused.</p>
                <br>
                <p><strong>📜 Qualifications:</strong> Experienced tutor with 500+ teaching hours, specialized in Cambridge (CIE) and Edexcel specifications.</p>
                <p><strong>💡 Teaching philosophy:</strong> Every student can excel with the right guidance. I break down difficult concepts into manageable steps.</p>
            </div>
        </div>
    </section>

    <!-- Testimonials -->
    <section id="testimonials" class="testimonials">
        <div class="section-title">
            <h2>What Students & Parents Say</h2>
        </div>
        <div class="testimonial-grid">
            <div class="testimonial-card">
                "Mariameta's explanations are so clear. My daughter went from a B to an A* in IGCSE Biology. Highly recommend!"
                <span>— Fatima, Parent</span>
            </div>
            <div class="testimonial-card">
                "The summer transition course was a lifesaver. I felt confident starting A Level Biology and understood the first term easily."
                <span>— Ahmed, A Level Student</span>
            </div>
            <div class="testimonial-card">
                "Past paper practice sessions helped me jump two grades. Mariameta is patient and really knows the exam techniques."
                <span>— Sara, IGCSE Student</span>
            </div>
        </div>
    </section>

    <!-- FAQ Section -->
    <section id="faq">
        <div class="section-title">
            <h2>Frequently Asked Questions</h2>
        </div>
        <div class="faq-grid">
            <div class="faq-item">
                <h4>⏱️ How long is a session?</h4>
                <p>Each session is 60 or 90 minutes — we can choose what works best for you.</p>
            </div>
            <div class="faq-item">
                <h4>💻 What platform do you use?</h4>
                <p>All lessons are online via Zoom or Google Meet, with shared screen and interactive whiteboard.</p>
            </div>
            <div class="faq-item">
                <h4>📚 Do you set homework?</h4>
                <p>Yes, optional past paper questions and topic reviews to reinforce learning between sessions.</p>
            </div>
            <div class="faq-item">
                <h4>💰 What are your rates?</h4>
                <p>Pay-as-you-go: $45/session | Monthly package (4 sessions): $160. Free consultation first!</p>
            </div>
        </div>
    </section>

    <!-- Resources & Exam Boards -->
    <section id="resources" class="resources">
        <div class="section-title">
            <h2>Useful Resources & Exam Boards</h2>
            <p>Trusted materials to help you succeed in your Biology exams</p>
        </div>
        <div class="resource-links">
            <div class="resource-card">
                <h3>📚 Save My Exams</h3>
                <p>Revision notes, topic questions & past papers</p>
                <a href="https://www.savemyexams.com/" target="_blank" class="btn-small">Visit Website →</a>
            </div>
        </div>
        <div style="margin-top: 20px;">
            <h3 style="text-align:center; color:#0f766e;">Official Exam Boards</h3>
            <div class="exam-boards">
                <a href="https://www.cambridgeinternational.org/" target="_blank" class="exam-badge">📖 CIE (Cambridge)</a>
                <a href="https://qualifications.pearson.com/en/qualifications/edexcel.html" target="_blank" class="exam-badge">📊 Edexcel (Pearson)</a>
                <a href="https://www.aqa.org.uk/" target="_blank" class="exam-badge">📝 AQA</a>
                <a href="https://www.ocr.org.uk/" target="_blank" class="exam-badge">🔬 OCR</a>
                <a href="https://www.wjec.co.uk/" target="_blank" class="exam-badge">🏴󠁧󠁢󠁷󠁬󠁳󠁿 WJEC</a>
            </div>
        </div>
        <div style="margin-top: 30px; text-align:center;">
            <p>📌 I follow <strong>CIE and Edexcel</strong> specifications in all my tutoring sessions.</p>
        </div>
    </section>

    <section id="results" class="results">
        <div class="section-title">
            <h2 style="color:white;">Student Success</h2>
        </div>
        <div class="stats">
            <div class="stat"><h3>95%</h3><p>Grade Improvement Rate</p></div>
            <div class="stat"><h3>500+</h3><p>Hours Taught Online</p></div>
            <div class="stat"><h3>A*–A</h3><p>Top Achievements</p></div>
        </div>
    </section>

    <section id="contact" class="contact">
        <div class="section-title">
            <h2>Get Started Today</h2>
        </div>
        <div class="contact-box">
            <h3 style="color:#0f766e;">📞 Book Your First Session</h3>
            <p><strong>Email:</strong> Mariameta70@gmail.com</p>
            <p><strong>Phone / WhatsApp:</strong> +974 55296329</p>
            <p>✅ 100% Online Lessons — anywhere in the world</p>
            <br>
            <a href="mailto:Mariameta70@gmail.com" class="btn">✉️ Contact Now</a>
        </div>
    </section>

    <footer>
        <p>© 2025 Mitochondria Tutoring | Online IGCSE & A Level Biology</p>
        <p style="font-size:0.8rem; margin-top:10px;">Resources: Save My Exams | CIE | Edexcel | AQA | OCR | WJEC</p>
    </footer>

    <!-- Mobile menu toggle script -->
    <script>
        const toggleBtn = document.getElementById('menuToggle');
        const navMenu = document.getElementById('navMenu');
        toggleBtn.addEventListener('click', () => {
            navMenu.classList.toggle('show');
        });
    </script>
</body>
</html>
