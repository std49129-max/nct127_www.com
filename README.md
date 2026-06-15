
<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Portfolio</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <style>
        /* --- Reset & Base Styles --- */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Poppins', sans-serif;
            scroll-behavior: smooth;
        }

        :root {
            --primary-color: #0f172a;   /* สีกรมท่าเข้ม (Slate 900) */
            --secondary-color: #64748b; /* สีเทาอมฟ้า (Slate 500) */
            --accent-color: #3b82f6;    /* สีน้ำเงินสว่าง (Blue 500) */
            --bg-light: #f8fafc;        /* สีพื้นหลังสว่าง */
            --white: #ffffff;
            --text-dark: #1e293b;
            --shadow: 0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1);
            --transition: all 0.3s ease;
        }

        body {
            background-color: var(--bg-light);
            color: var(--text-dark);
            line-height: 1.6;
        }

        a {
            text-decoration: none;
            color: inherit;
        }

        li {
            list-style: none;
        }

        section {
            padding: 100px 10%;
        }

        /* --- Navbar --- */
        .navbar {
            position: sticky;
            top: 0;
            left: 0;
            width: 100%;
            background-color: rgba(255, 255, 255, 0.9);
            backdrop-filter: blur(10px);
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 10%;
            z-index: 1000;
            box-shadow: 0 1px 3px 0 rgb(0 0 0 / 0.05);
        }

        .logo {
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--primary-color);
        }

        .logo span {
            color: var(--accent-color);
        }

        .nav-links {
            display: flex;
            gap: 40px;
        }

        .nav-links a {
            font-weight: 500;
            color: var(--secondary-color);
            transition: var(--transition);
            position: relative;
        }

        .nav-links a:hover, .nav-links a.active {
            color: var(--accent-color);
        }

        /* Hamburger Menu */
        .hamburger {
            display: none;
            cursor: pointer;
            flex-direction: column;
            gap: 6px;
        }

        .hamburger span {
            width: 25px;
            height: 3px;
            background-color: var(--primary-color);
            border-radius: 2px;
            transition: var(--transition);
        }

        /* --- Hero Section --- */
        .hero {
            min-height: 90vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: flex-start;
            background-color: var(--white);
        }

        .hero h1 {
            font-size: 3.5rem;
            font-weight: 700;
            color: var(--primary-color);
            line-height: 1.2;
            margin-bottom: 20px;
        }

        .hero h1 span {
            color: var(--accent-color);
        }

        .hero p {
            font-size: 1.2rem;
            color: var(--secondary-color);
            max-width: 600px;
            margin-bottom: 40px;
        }

        .btn {
            display: inline-block;
            padding: 14px 28px;
            background-color: var(--accent-color);
            color: var(--white);
            font-weight: 500;
            border-radius: 8px;
            box-shadow: 0 4px 14px rgba(59, 130, 246, 0.4);
            transition: var(--transition);
        }

        .btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 6px 20px rgba(59, 130, 246, 0.6);
        }

        /* --- Projects Section --- */
        .projects {
            background-color: var(--bg-light);
        }

        .section-title {
            text-align: center;
            font-size: 2.2rem;
            color: var(--primary-color);
            margin-bottom: 60px;
            position: relative;
        }

        .section-title::after {
            content: '';
            display: block;
            width: 50px;
            height: 4px;
            background-color: var(--accent-color);
            margin: 10px auto 0;
            border-radius: 2px;
        }

        .project-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 30px;
        }

        .project-card {
            background-color: var(--white);
            border-radius: 12px;
            overflow: hidden;
            box-shadow: var(--shadow);
            transition: var(--transition);
            display: flex;
            flex-direction: column;
        }

        .project-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 25px -5px rgb(0 0 0 / 0.1), 0 8px 10px -6px rgb(0 0 0 / 0.1);
        }

        .project-img {
            width: 100%;
            height: 200px;
            object-fit: cover;
            background-color: #e2e8f0;
        }

        .project-content {
            padding: 25px;
            display: flex;
            flex-direction: column;
            flex-grow: 1;
        }

        .project-title {
            font-size: 1.25rem;
            color: var(--primary-color);
            margin-bottom: 10px;
        }

        .project-desc {
            color: var(--secondary-color);
            font-size: 0.95rem;
            margin-bottom: 20px;
            /* จำกัดความยาวข้อความไว้ 2 บรรทัด */
            display: -webkit-box;
            -webkit-line-clamp: 2;
            -webkit-box-orient: vertical;
            overflow: hidden;
        }

        .project-tags {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            margin-bottom: 25px;
        }

        .tag {
            background-color: #eff6ff;
            color: var(--accent-color);
            font-size: 0.8rem;
            padding: 4px 12px;
            border-radius: 20px;
            font-weight: 500;
        }

        .btn-secondary {
            align-self: flex-start;
            margin-top: auto;
            color: var(--accent-color);
            font-weight: 600;
            font-size: 0.95rem;
            display: flex;
            align-items: center;
            gap: 5px;
            transition: var(--transition);
        }

        .btn-secondary:hover {
            gap: 10px;
        }

        /* --- Contact Section --- */
        .contact {
            background-color: var(--white);
            text-align: center;
        }

        .contact-container {
            max-width: 600px;
            margin: 0 auto;
        }

        .contact p {
            color: var(--secondary-color);
            font-size: 1.1rem;
            margin-bottom: 30px;
        }

        /* --- Footer --- */
        footer {
            background-color: var(--primary-color);
            color: #94a3b8;
            padding: 40px 10%;
            text-align: center;
        }

        .footer-socials {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin-bottom: 20px;
        }

        .footer-socials a {
            font-size: 1.5rem;
            transition: var(--transition);
        }

        .footer-socials a:hover {
            color: var(--white);
        }

        .copyright {
            font-size: 0.9rem;
        }

        /* --- Responsive Styles (Mobile & Tablet) --- */
        @media (max-width: 1024px) {
            .project-grid {
                grid-template-columns: repeat(2, 1fr);
            }
        }

        @media (max-width: 768px) {
            section {
                padding: 80px 5%;
            }

            .navbar {
                padding: 20px 5%;
            }

            .hamburger {
                display: flex;
            }

            /* แปลงเมนูเป็นแบบ Slide down บนมือถือ */
            .nav-links {
                position: absolute;
                top: 100%;
                left: 0;
                width: 100%;
                background-color: var(--white);
                flex-direction: column;
                gap: 0;
                text-align: center;
                max-height: 0;
                overflow: hidden;
                transition: max-height 0.3s ease-out;
                box-shadow: 0 10px 15px -3px rgb(0 0 0 / 0.05);
            }

            .nav-links.active {
                max-height: 300px;
            }

            .nav-links a {
                display: block;
                padding: 20px 0;
                border-bottom: 1px solid #f1f5f9;
            }

            /* เอฟเฟกต์แปลงร่าง Hamburger เป็นกากบาท (X) */
            .hamburger.active span:nth-child(1) {
                transform: translateY(9px) rotate(45deg);
            }
            .hamburger.active span:nth-child(2) {
                opacity: 0;
            }
            .hamburger.active span:nth-child(3) {
                transform: translateY(-9px) rotate(-45deg);
            }

            .hero h1 {
                font-size: 2.5rem;
            }

            .project-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>

    <nav class="navbar">
        <div class="logo">PORT<span>FOLIO</span></div>
        <ul class="nav-links" id="navLinks">
            <li><a href="#home" class="nav-item">Home</a></li>
            <li><a href="#projects" class="nav-item">Projects</a></li>
            <li><a href="#contact" class="nav-item">Contact</a></li>
        </ul>
        <div class="hamburger" id="hamburger">
            <span></span>
            <span></span>
            <span></span>
        </div>
    </nav>

    <section id="home" class="hero">
        <h1>สวัสดีครับ, ผมชื่อ <span>สมชาย ดีใจ</span></h1>
        <p>ผมเป็น Full-Stack Developer ที่หลงใหลในการสร้างสรรค์เว็บไซต์และเว็บแอปพลิเคชันที่ใช้งานง่าย สวยงาม และตอบโจทย์ธุรกิจอย่างมีประสิทธิภาพ</p>
        <a href="#projects" class="btn">ดูผลงาน</a>
    </section>

    <section id="projects" class="projects">
        <h2 class="section-title">ผลงานของฉัน</h2>
        <div class="project-grid">
            
            <div class="project-card">
                <img src="https://images.unsplash.com/photo-1507238691740-187a5b1d37b8?w=300&h=200&fit=crop" alt="Project 1" class="project-img">
                <div class="project-content">
                    <h3 class="project-title">E-Commerce Web App</h3>
                    <p class="project-desc">ระบบร้านค้าออนไลน์เต็มรูปแบบ รองรับการจ่ายเงินและตัดสต็อกสินค้าอัตโนมัติ</p>
                    <div class="project-tags">
                        <span class="tag">React</span>
                        <span class="tag">Node.js</span>
                        <span class="tag">MongoDB</span>
                    </div>
                    <a href="#" class="btn-secondary">ดูเพิ่มเติม <i class="fas fa-arrow-right"></i></a>
                </div>
            </div>

            <div class="project-card">
                <img src="https://images.unsplash.com/photo-1551288049-bebda4e38f71?w=300&h=200&fit=crop" alt="Project 2" class="project-img">
                <div class="project-content">
                    <h3 class="project-title">Task Management Dashboard</h3>
                    <p class="project-desc">แดชบอร์ดสำหรับบริหารจัดการงานในทีม พร้อมระบบแจ้งเตือนแบบ Real-time</p>
                    <div class="project-tags">
                        <span class="tag">Vue.js</span>
                        <span class="tag">Firebase</span>
                        <span class="tag">Tailwind</span>
                    </div>
                    <a href="#" class="btn-secondary">ดูเพิ่มเติม <i class="fas fa-arrow-right"></i></a>
                </div>
            </div>

            <div class="project-card">
                <img src="https://images.unsplash.com/photo-1460925895917-afdab827c52f?w=300&h=200&fit=crop" alt="Project 3" class="project-img">
                <div class="project-content">
                    <h3 class="project-title">Travel Booking Website</h3>
                    <p class="project-desc">เว็บไซต์ค้นหาและจองแพ็กเกจท่องเที่ยว พร้อมระบบรีวิวจากผู้ใช้งานจริง</p>
                    <div class="project-tags">
                        <span class="tag">HTML5</span>
                        <span class="tag">SASS</span>
                        <span class="tag">JavaScript</span>
                    </div>
                    <a href="#" class="btn-secondary">ดูเพิ่มเติม <i class="fas fa-arrow-right"></i></a>
                </div>
            </div>

        </div>
    </section>

    <section id="contact" class="contact">
        <div class="contact-container">
            <h2 class="section-title">ติดต่อฉัน</h2>
            <p>หากคุณสนใจร่วมงานหรือมีข้อเสนอแนะใดๆ สามารถติดต่อผมผ่านช่องทางโซเชียลมีเดียด้านล่าง หรือส่งอีเมลมาได้ตลอดเวลาครับ</p>
            <a href="mailto:somchai.dev@email.com" class="btn">ส่งอีเมลหาฉัน</a>
        </div>
    </section>

    <footer>
        <div class="footer-socials">
            <a href="#" target="_blank"><i class="fab fa-github"></i></a>
            <a href="#" target="_blank"><i class="fab fa-linkedin"></i></a>
            <a href="#" target="_blank"><i class="fab fa-twitter"></i></a>
        </div>
        <p class="copyright">&copy; 2026 Somchai Dev. All rights reserved.</p>
    </footer>

    <script>
        // --- Hamburger Menu Logic ---
        const hamburger = document.getElementById('hamburger');
        const navLinks = document.getElementById('navLinks');
        const navItems = document.querySelectorAll('.nav-item');

        // เปิด/ปิดเมนูเมื่อกด Hamburger
        hamburger.addEventListener('click', () => {
            hamburger.classList.toggle('active');
            navLinks.classList.toggle('active');
        });

        // ปิดเมนูอัตโนมัติเมื่อกดลิงก์ในเมนู (สำหรับมือถือ)
        navItems.forEach(item => {
            item.addEventListener('click', () => {
                hamburger.classList.remove('active');
                navLinks.classList.remove('active');
            });
        });

        // --- Active Link on Scroll ---
        const sections = document.querySelectorAll('section');
        
        window.addEventListener('scroll', () => {
            let current = '';
            sections.forEach(section => {
                const sectionTop = section.offsetTop;
                const sectionHeight = section.clientHeight;
                // ตรวจสอบว่าตำแหน่ง Scroll อยู่ในช่วงของ Section ใด
                if (pageYOffset >= (sectionTop - sectionHeight / 3)) {
                    current = section.getAttribute('id');
                }
            });

            navItems.forEach(item => {
                item.classList.remove('active');
                if (item.getAttribute('href').includes(current)) {
                    item.classList.add('active');
                }
            });
        });
    </script>
</body>
</html>
