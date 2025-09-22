[Qwen_html_20250922_2m9gz8l0x.html](https://github.com/user-attachments/files/22465898/Qwen_html_20250922_2m9gz8l0x.html)
<!DOCTYPE html>
<html lang="fa" dir="rtl" id="html-tag">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title id="site-title">آکادمی زبان فارس</title>
    <style id="dynamic-style">
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Vazirmatn', Tahoma, sans-serif;
            transition: background-color 0.3s, color 0.3s;
        }

        :root {
            --primary-color: #D4AF37;
            --secondary-color: #9A1F1A;
            --bg-dark: #121212;
            --bg-darker: #0A0A0A;
            --text-light: #fff;
            --text-muted: #B0B0B0;
            --border-light: #D4AF3740;
        }

        body {
            background: var(--bg-dark);
            color: var(--text-light);
            padding: 0;
            margin: 0;
            line-height: 1.6;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* ========== منوی عمومی ========== */
        .main-nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1.2rem 5%;
            background-color: rgba(18, 18, 18, 0.95);
            position: fixed;
            top: 0;
            width: 100%;
            z-index: 1000;
            backdrop-filter: blur(10px);
            border-bottom: 1px solid var(--border-light);
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 1.5rem;
            font-weight: 800;
            color: var(--primary-color);
        }

        .logo-icon {
            width: 40px;
            height: 40px;
            background: linear-gradient(45deg, var(--secondary-color), var(--primary-color));
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            color: white;
        }

        .nav-links {
            display: flex;
            gap: 1.5rem;
        }

        .nav-links a {
            color: var(--text-light);
            text-decoration: none;
            font-weight: 500;
            font-size: 1rem;
            transition: all 0.3s ease;
            padding: 6px 10px;
            border-radius: 6px;
        }

        .nav-links a:hover {
            background-color: var(--secondary-color);
            color: var(--text-light);
        }

        .auth-section {
            display: flex;
            gap: 10px;
            align-items: center;
        }

        .auth-btn, .lang-btn {
            padding: 8px 20px;
            border-radius: 30px;
            font-weight: 600;
            text-decoration: none;
            transition: all 0.3s ease;
            cursor: pointer;
            border: 2px solid var(--primary-color);
            color: var(--primary-color);
            background: transparent;
            font-size: 0.9rem;
        }

        .auth-btn:hover, .lang-btn:hover {
            background: var(--primary-color);
            color: var(--bg-dark);
        }

        .user-menu {
            display: none;
            position: absolute;
            top: 70px;
            left: 20px;
            background: rgba(30,30,30,0.95);
            border-radius: 10px;
            padding: 15px;
            flex-direction: column;
            gap: 10px;
            z-index: 1001;
        }

        .user-menu.active {
            display: flex;
        }

        .user-menu a {
            color: var(--primary-color);
            text-decoration: none;
            padding: 8px 15px;
            border-radius: 5px;
            transition: background 0.3s;
        }

        .user-menu a:hover {
            background: rgba(212, 175, 55, 0.1);
        }

        .mobile-menu-btn {
            display: none;
            background: none;
            border: none;
            color: var(--primary-color);
            font-size: 1.5rem;
            cursor: pointer;
        }

        /* ========== هدر اصلی ========== */
        .hero {
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 0 5%;
            background: linear-gradient(rgba(0,0,0,0.7), rgba(0,0,0,0.7)), var(--hero-bg, url('https://images.unsplash.com/photo-1532094349884-543bc11b234d?ixlib=rb-4.0.3')) no-repeat center center/cover;
            margin-top: 70px;
        }

        .hero h1 {
            font-size: 3.5rem;
            font-weight: 800;
            margin-bottom: 1.5rem;
            background: linear-gradient(to right, var(--primary-color), var(--secondary-color));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            line-height: 1.2;
        }

        .hero p {
            font-size: 1.3rem;
            max-width: 700px;
            margin: 0 auto 2.5rem;
            color: #E0E0E0;
        }

        .hero-btns {
            display: flex;
            gap: 1.5rem;
            flex-wrap: wrap;
            justify-content: center;
        }

        .btn {
            padding: 12px 28px;
            border-radius: 30px;
            font-weight: 600;
            text-decoration: none;
            transition: all 0.3s ease;
            cursor: pointer;
            border: none;
            font-size: 1rem;
        }

        .btn-primary {
            background: var(--secondary-color);
            color: white;
        }

        .btn-primary:hover {
            background: #7a1814;
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(154, 31, 26, 0.4);
        }

        .btn-outline {
            background: transparent;
            border: 2px solid var(--primary-color);
            color: var(--primary-color);
        }

        .btn-outline:hover {
            background: var(--primary-color);
            color: var(--bg-dark);
        }

        /* ========== بخش خدمات ========== */
        .services {
            padding: 6rem 5%;
            background-color: #1A1A1A;
        }

        .section-title {
            text-align: center;
            font-size: 2.2rem;
            margin-bottom: 4rem;
            color: var(--primary-color);
            font-weight: 700;
            position: relative;
        }

        .section-title::after {
            content: '';
            display: block;
            width: 80px;
            height: 4px;
            background: var(--secondary-color);
            margin: 15px auto 0;
            border-radius: 2px;
        }

        .cards {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .card {
            background: rgba(255,255,255,0.05);
            border-radius: 16px;
            padding: 2rem;
            text-align: center;
            transition: all 0.4s ease;
            border: 1px solid rgba(212, 175, 55, 0.2);
            backdrop-filter: blur(10px);
        }

        .card:hover {
            transform: translateY(-10px);
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
            border-color: var(--primary-color);
        }

        .card-icon {
            font-size: 3rem;
            margin-bottom: 1.5rem;
            color: var(--primary-color);
        }

        .card h3 {
            font-size: 1.4rem;
            margin-bottom: 1rem;
            color: var(--text-light);
        }

        .card p {
            color: var(--text-muted);
            margin-bottom: 1.5rem;
            font-size: 0.95rem;
        }

        /* ========== فوتر ========== */
        footer {
            background: var(--bg-darker);
            padding: 4rem 5% 2rem;
            text-align: center;
            border-top: 2px solid #D4AF3730;
        }

        .footer-logo {
            font-size: 2rem;
            font-weight: 800;
            color: var(--primary-color);
            margin-bottom: 1rem;
        }

        .footer-links {
            display: flex;
            justify-content: center;
            gap: 2rem;
            flex-wrap: wrap;
            margin: 2rem 0;
        }

        .footer-links a {
            color: var(--text-muted);
            text-decoration: none;
            transition: color 0.3s;
        }

        .footer-links a:hover {
            color: var(--primary-color);
        }

        .copyright {
            margin-top: 2rem;
            color: #666;
            font-size: 0.9rem;
        }

        /* ========== پنل مدیریت ========== */
        #admin-login, #admin-dashboard, #student-dashboard, #teacher-dashboard {
            display: none;
            padding: 30px;
            background: rgba(30,30,30,0.95);
            border-radius: 20px;
            margin: 50px auto;
            max-width: 1000px;
            position: relative;
        }

        #admin-dashboard, #student-dashboard, #teacher-dashboard {
            max-width: 100%;
            padding: 20px;
        }

        .admin-header, .dashboard-header {
            background: linear-gradient(90deg, var(--secondary-color), var(--primary-color));
            padding: 15px;
            text-align: center;
            margin-bottom: 20px;
            border-radius: 10px;
            position: relative;
        }

        .admin-header h2, .dashboard-header h2 {
            color: white;
        }

        .logout-btn, .back-btn {
            position: absolute;
            left: 20px;
            top: 50%;
            transform: translateY(-50%);
            padding: 5px 15px;
            background: #333;
            color: var(--primary-color);
            border: none;
            border-radius: 20px;
            cursor: pointer;
        }

        .tabs {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
            margin: 20px 0;
            justify-content: center;
        }

        .tab-btn {
            padding: 8px 16px;
            background: #333;
            border: none;
            border-radius: 20px;
            cursor: pointer;
            color: var(--primary-color);
        }

        .tab-btn.active {
            background: var(--secondary-color);
            color: white;
        }

        .tab-content {
            display: none;
            animation: fadeIn 0.5s;
            background: rgba(30,30,30,0.7);
            padding: 25px;
            border-radius: 15px;
            margin: 20px 0;
        }

        .tab-content.active {
            display: block;
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        .form-group {
            margin: 15px 0;
        }

        label {
            display: block;
            margin-bottom: 5px;
            color: var(--primary-color);
            font-weight: bold;
        }

        input, textarea, select {
            width: 100%;
            padding: 10px;
            border-radius: 8px;
            border: 1px solid #444;
            background: #222;
            color: white;
            font-size: 1rem;
        }

        input[type="color"] {
            width: 100%;
            height: 40px;
            cursor: pointer;
        }

        input[type="file"] {
            background: #333;
        }

        table {
            width: 100%;
            margin: 20px 0;
            border-collapse: collapse;
        }

        th, td {
            padding: 12px;
            text-align: center;
            border: 1px solid #444;
        }

        th {
            background: #333;
        }

        tr:nth-child(even) {
            background: #1e1e1e;
        }

        .actions {
            display: flex;
            justify-content: center;
            gap: 10px;
            flex-wrap: wrap;
        }

        .badge {
            background: var(--primary-color);
            color: #000;
            padding: 3px 8px;
            border-radius: 10px;
            font-size: 0.8rem;
        }

        .message-box {
            background: #1e1e1e;
            padding: 15px;
            border-radius: 10px;
            margin: 10px 0;
            border-right: 4px solid var(--primary-color);
        }

        .message-sender {
            font-weight: bold;
            color: var(--primary-color);
        }

        .profile-img {
            width: 100px;
            height: 100px;
            border-radius: 50%;
            object-fit: cover;
            margin: 0 auto 15px;
            display: block;
            border: 3px solid var(--primary-color);
        }

        .book-cover {
            width: 80px;
            height: 120px;
            object-fit: cover;
            border-radius: 8px;
            margin: 0 auto 10px;
            display: block;
            border: 1px solid #444;
        }

        .file-item {
            background: #2a2a2a;
            padding: 15px;
            border-radius: 10px;
            margin: 10px 0;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .file-name {
            color: var(--primary-color);
            font-weight: 500;
        }

        .download-btn {
            padding: 5px 15px;
            background: var(--primary-color);
            color: #000;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }

        /* Responsive */
        @media (max-width: 768px) {
            .main-nav {
                padding: 1rem;
            }
            .nav-links {
                display: none;
                position: absolute;
                top: 70px;
                left: 0;
                right: 0;
                background: rgba(18,18,18,0.95);
                flex-direction: column;
                padding: 1rem;
                gap: 1rem;
                z-index: 999;
            }
            .nav-links.active {
                display: flex;
            }
            .mobile-menu-btn {
                display: block;
            }
            .hero h1 {
                font-size: 2.5rem;
            }
            .hero p {
                font-size: 1.1rem;
            }
            .hero-btns {
                flex-direction: column;
                align-items: center;
                gap: 1rem;
            }
            .tabs {
                flex-direction: column;
            }
            .tab-btn {
                width: 100%;
                text-align: center;
            }
            .form-group {
                margin: 10px 0;
            }
            .profile-img {
                width: 80px;
                height: 80px;
            }
        }

        /* زبان انگلیسی */
        body.en {
            font-family: 'Segoe UI', Tahoma, sans-serif;
            direction: ltr;
        }

        body.en .main-nav {
            direction: ltr;
        }

        body.en .hero {
            direction: ltr;
        }

        body.en .services {
            direction: ltr;
        }

        body.en footer {
            direction: ltr;
        }

        body.en .card {
            direction: ltr;
        }

        body.en .form-group label {
            text-align: left;
        }

        body.en input, body.en textarea, body.en select {
            text-align: left;
        }
    </style>
    <script src="https://unpkg.com/vazirmatn@33.0.0/dist/font-face.js"></script>
</head>
<body>

    <!-- منوی عمومی -->
    <nav class="main-nav">
        <div class="logo">
            <div class="logo-icon" id="main-logo-icon">آ</div>
            <span id="nav-logo-text">آکادمی زبان فارس</span>
        </div>
        <div class="nav-links" id="nav-links">
            <a href="#home">خانه</a>
            <a href="#courses">دوره‌ها</a>
            <a href="#teachers">معلمان</a>
            <a href="#library">کتابخانه</a>
            <a href="#podcasts">پادکست‌ها</a>
            <a href="#articles">مقالات</a>
        </div>
        <div class="auth-section">
            <button class="lang-btn" onclick="toggleLanguage()">EN/FA</button>
            <a href="#" class="auth-btn" onclick="showLoginModal(); return false;" id="login-btn">ورود / ثبت‌نام</a>
            <div class="user-menu" id="user-menu">
                <a href="#" id="profile-link">پروفایل من</a>
                <a href="#" onclick="logoutUser(); return false;">خروج</a>
            </div>
            <button class="mobile-menu-btn" onclick="toggleMobileMenu()">☰</button>
        </div>
    </nav>

    <!-- مودال لاگین -->
    <div id="login-modal" style="display:none; position:fixed; top:0; left:0; width:100%; height:100%; background:rgba(0,0,0,0.8); z-index:2000; justify-content:center; align-items:center;">
        <div style="background:#222; padding:30px; border-radius:15px; width:90%; max-width:400px; position:relative;">
            <h3 style="color:#D4AF37; text-align:center; margin-bottom:20px;">ورود / ثبت‌نام</h3>
            <div style="margin-bottom:15px;">
                <label style="display:block; margin-bottom:5px; color:#D4AF37;">نوع کاربری:</label>
                <select id="user-type" style="width:100%; padding:10px; border-radius:8px; background:#333; color:white; border:1px solid #444;">
                    <option value="student">دانش‌آموز</option>
                    <option value="teacher">معلم</option>
                    <option value="admin">مدیر</option>
                </select>
            </div>
            <div style="margin-bottom:15px;">
                <label style="display:block; margin-bottom:5px; color:#D4AF37;">نام کاربری:</label>
                <input type="text" id="login-username" placeholder="نام کاربری" style="width:100%; padding:10px; border-radius:8px; background:#333; color:white; border:1px solid #444;">
            </div>
            <div style="margin-bottom:15px;">
                <label style="display:block; margin-bottom:5px; color:#D4AF37;">رمز عبور:</label>
                <input type="password" id="login-password" placeholder="رمز عبور" style="width:100%; padding:10px; border-radius:8px; background:#333; color:white; border:1px solid #444;">
            </div>
            <div style="display:flex; gap:10px; margin-top:20px;">
                <button class="btn btn-primary" style="flex:1;" onclick="loginUser()">ورود</button>
                <button class="btn btn-outline" style="flex:1;" onclick="registerUser()">ثبت‌نام</button>
            </div>
            <button style="position:absolute; top:10px; left:10px; background:none; border:none; color:#D4AF37; font-size:1.5rem; cursor:pointer;" onclick="closeLoginModal()">×</button>
        </div>
    </div>

    <!-- صفحه اصلی عمومی -->
    <section class="hero" id="home">
        <h1 id="hero-title">آکادمی زبان فارس</h1>
        <p id="hero-subtitle">فضایی هوشمند برای یادگیری زبان انگلیسی با بهترین معلمان، کتاب‌ها و امکانات تعاملی</p>
        <div class="hero-btns">
            <a href="#" class="btn btn-primary" id="hero-btn1" onclick="showLoginModal(); return false;">ورود به کلاس آنلاین</a>
            <a href="#" class="btn btn-outline" id="hero-btn2">مشاهده دوره‌ها</a>
        </div>
    </section>

    <section class="services" id="services">
        <h2 class="section-title">امکانات ویژه ما</h2>
        <div class="cards">
            <div class="card">
                <div class="card-icon">🎓</div>
                <h3>پروفایل دانش‌آموز</h3>
                <p id="desc-student">ثبت نمرات، تکالیف، حضور و غیاب و دسترسی به کلاس آنلاین</p>
            </div>
            <div class="card">
                <div class="card-icon">📚</div>
                <h3>کتابخانه دیجیتال</h3>
                <p id="desc-book">دانلود و مطالعه کتاب‌های آموزشی، داستان و گرامر</p>
            </div>
            <div class="card">
                <div class="card-icon">👩‍🏫</div>
                <h3>معلمان حرفه‌ای</h3>
                <p id="desc-teacher">معرفی معلمان مجرب با رزومه کامل و نظرات دانش‌آموزان</p>
            </div>
            <div class="card">
                <div class="card-icon">🎙️</div>
                <h3>پادکست‌های آموزشی</h3>
                <p id="desc-podcast">گوش دادن به پادکست‌های روان‌سازی مکالمه و تلفظ</p>
            </div>
            <div class="card">
                <div class="card-icon">📝</div>
                <h3>آزمون‌های هوشمند</h3>
                <p id="desc-exam">آزمون‌های تستی و تشریحی با نمره‌دهی خودکار</p>
            </div>
        </div>
    </section>

    <footer>
        <div class="footer-logo" id="footer-logo">آکادمی زبان فارس</div>
        <div class="footer-links">
            <a href="#" id="link-contact">تماس با ما</a>
            <a href="#" id="link-about">درباره ما</a>
            <a href="#" id="link-privacy">حریم خصوصی</a>
            <a href="#" id="link-rules">قوانین و مقررات</a>
            <a href="#" id="link-news">اخبار موسسه</a>
        </div>
        <div class="copyright" id="copyright">
            © 1403 آکادمی زبان فارس — تمامی حقوق محفوظ است.
        </div>
    </footer>

    <!-- پنل‌های داشبورد -->
    <div id="admin-login" class="container">
        <div class="admin-header">
            <h2>ورود به پنل مدیریت</h2>
        </div>
        <div class="form-group">
            <label>نام کاربری:</label>
            <input type="text" id="admin-username" placeholder="admin">
        </div>
        <div class="form-group">
            <label>رمز عبور:</label>
            <input type="password" id="admin-password" placeholder="******">
        </div>
        <button class="btn btn-primary" onclick="adminLogin()">ورود به پنل مدیریت</button>
        <button class="btn btn-outline" onclick="hideAdminPanels()">بازگشت به سایت</button>
    </div>

    <div id="admin-dashboard" class="container">
        <div class="admin-header">
            <h2>پنل مدیریت — خوش آمدید!</h2>
            <button class="logout-btn" onclick="adminLogout()">خروج</button>
        </div>
        <div class="tabs">
            <button class="tab-btn" data-tab="appearance">🎨 تنظیمات ظاهری</button>
            <button class="tab-btn" data-tab="students">دانش‌آموزان</button>
            <button class="tab-btn" data-tab="teachers">معلمان</button>
            <button class="tab-btn" data-tab="books">کتاب‌ها</button>
            <button class="tab-btn" data-tab="exams">آزمون‌ها</button>
            <button class="tab-btn" data-tab="articles">مقالات</button>
            <button class="tab-btn" data-tab="courses">دوره‌ها</button>
            <button class="tab-btn" data-tab="messages">پیام‌ها</button>
            <button class="tab-btn" data-tab="podcasts">پادکست‌ها</button>
            <button class="tab-btn" data-tab="news">اخبار</button>
        </div>

        <!-- ========== تنظیمات ظاهری ========== -->
        <div id="appearance" class="tab-content">
            <h2>🎨 تنظیمات ظاهری و محتوای سایت</h2>
            <!-- محتوای تنظیمات ظاهری -->
            <div class="card">
                <h3>تغییر هویت آکادمی</h3>
                <div class="form-group">
                    <label>نام آکادمی:</label>
                    <input type="text" id="site-name" placeholder="آکادمی زبان فارس">
                </div>
                <div class="form-group">
                    <label>شعار اصلی:</label>
                    <textarea id="site-slogan" rows="2" placeholder="فضایی هوشمند برای یادگیری زبان انگلیسی..."></textarea>
                </div>
                <div class="form-group">
                    <label>لینک تصویر پس‌زمینه هدر:</label>
                    <input type="url" id="hero-bg-url" placeholder="https://example.com/hero-bg.jpg">
                </div>
                <button class="btn btn-primary" onclick="saveAppearanceSettings()">✅ اعمال تغییرات</button>
            </div>
        </div>

        <!-- ========== دانش‌آموزان ========== -->
        <div id="students" class="tab-content">
            <h2>مدیریت دانش‌آموزان</h2>
            <div class="card">
                <h3>افزودن دانش‌آموز جدید</h3>
                <div class="form-group">
                    <label>نام کامل:</label>
                    <input type="text" id="student-name" placeholder="نام و نام خانوادگی">
                </div>
                <div class="form-group">
                    <label>نام کاربری:</label>
                    <input type="text" id="student-username" placeholder="username">
                </div>
                <div class="form-group">
                    <label>رمز عبور:</label>
                    <input type="text" id="student-password" value="12345" readonly>
                </div>
                <button class="btn btn-primary" onclick="addStudent()">افزودن دانش‌آموز</button>
            </div>
            <div class="card">
                <h3>لیست دانش‌آموزان</h3>
                <table>
                    <thead>
                        <tr>
                            <th>نام</th>
                            <th>نام کاربری</th>
                            <th>عملیات</th>
                        </tr>
                    </thead>
                    <tbody id="students-list">
                    </tbody>
                </table>
            </div>
        </div>

        <!-- ========== معلمان ========== -->
        <div id="teachers" class="tab-content">
            <h2>مدیریت معلمان</h2>
            <div class="card">
                <h3>افزودن معلم جدید</h3>
                <div class="form-group">
                    <label>نام کامل:</label>
                    <input type="text" id="teacher-name" placeholder="نام و نام خانوادگی">
                </div>
                <div class="form-group">
                    <label>نام کاربری:</label>
                    <input type="text" id="teacher-username" placeholder="username">
                </div>
                <div class="form-group">
                    <label>رمز عبور:</label>
                    <input type="text" id="teacher-password" value="12345" readonly>
                </div>
                <div class="form-group">
                    <label>تخصص:</label>
                    <input type="text" id="teacher-specialty" placeholder="مثلاً مکالمه، گرامر">
                </div>
                <div class="form-group">
                    <label>رزومه:</label>
                    <textarea id="teacher-resume" rows="5" placeholder="رزومه کامل معلم..."></textarea>
                </div>
                <div class="form-group">
                    <label>تصویر پروفایل:</label>
                    <input type="file" id="teacher-image" accept="image/*">
                    <img id="teacher-preview" src="" alt="پیش‌نمایش" style="display:none; max-width:100px; margin-top:10px; border-radius:8px;">
                </div>
                <button class="btn btn-primary" onclick="addTeacher()">افزودن معلم</button>
            </div>
            <div class="card">
                <h3>لیست معلمان</h3>
                <table>
                    <thead>
                        <tr>
                            <th>نام</th>
                            <th>تخصص</th>
                            <th>عملیات</th>
                        </tr>
                    </thead>
                    <tbody id="teachers-list">
                    </tbody>
                </table>
            </div>
        </div>

        <!-- ========== کتاب‌ها ========== -->
        <div id="books" class="tab-content">
            <h2>مدیریت کتاب‌ها</h2>
            <div class="card">
                <h3>افزودن کتاب جدید</h3>
                <div class="form-group">
                    <label>عنوان کتاب:</label>
                    <input type="text" id="book-title" placeholder="عنوان کتاب">
                </div>
                <div class="form-group">
                    <label>نویسنده:</label>
                    <input type="text" id="book-author" placeholder="نام نویسنده">
                </div>
                <div class="form-group">
                    <label>عکس جلد کتاب:</label>
                    <input type="file" id="book-cover" accept="image/*">
                    <img id="book-cover-preview" src="" alt="پیش‌نمایش" style="display:none; max-width:100px; margin-top:10px; border-radius:8px;">
                </div>
                <div class="form-group">
                    <label>فایل کتاب (PDF/EPUB):</label>
                    <input type="file" id="book-file" accept=".pdf,.epub">
                    <div id="book-file-name" style="color:#D4AF37; margin-top:5px;"></div>
                </div>
                <button class="btn btn-primary" onclick="addBook()">افزودن کتاب</button>
            </div>
            <div class="card">
                <h3>لیست کتاب‌ها</h3>
                <div id="books-container" style="display:grid; grid-template-columns:repeat(auto-fill, minmax(200px, 1fr)); gap:20px; margin-top:20px;">
                    <!-- کتاب‌ها اینجا قرار می‌گیرند -->
                </div>
            </div>
        </div>

        <!-- ========== آزمون‌ها ========== -->
        <div id="exams" class="tab-content">
            <h2>مدیریت آزمون‌ها</h2>
            <div class="card">
                <h3>افزودن آزمون جدید</h3>
                <div class="form-group">
                    <label>عنوان آزمون:</label>
                    <input type="text" id="exam-title" placeholder="عنوان آزمون">
                </div>
                <div class="form-group">
                    <label>مدرس:</label>
                    <select id="exam-teacher">
                        <option value="">انتخاب مدرس</option>
                    </select>
                </div>
                <div class="form-group">
                    <label>نوع آزمون:</label>
                    <select id="exam-type">
                        <option value="multiple">چندگزینه‌ای</option>
                        <option value="descriptive">تشریحی</option>
                    </select>
                </div>
                <div class="form-group" id="questions-container">
                    <label>سوالات (برای چندگزینه‌ای):</label>
                    <div id="multiple-questions">
                        <div style="margin-bottom:15px; padding:10px; background:#2a2a2a; border-radius:8px;">
                            <input type="text" placeholder="متن سوال" style="width:100%; margin-bottom:10px; padding:8px; background:#333; color:white; border:1px solid #444; border-radius:4px;">
                            <div style="display:flex; gap:10px; margin-bottom:10px;">
                                <input type="text" placeholder="گزینه 1" style="flex:1; padding:8px; background:#333; color:white; border:1px solid #444; border-radius:4px;">
                                <input type="text" placeholder="گزینه 2" style="flex:1; padding:8px; background:#333; color:white; border:1px solid #444; border-radius:4px;">
                            </div>
                            <div style="display:flex; gap:10px; margin-bottom:10px;">
                                <input type="text" placeholder="گزینه 3" style="flex:1; padding:8px; background:#333; color:white; border:1px solid #444; border-radius:4px;">
                                <input type="text" placeholder="گزینه 4" style="flex:1; padding:8px; background:#333; color:white; border:1px solid #444; border-radius:4px;">
                            </div>
                            <select style="width:100%; padding:8px; background:#333; color:white; border:1px solid #444; border-radius:4px;">
                                <option value="1">پاسخ صحیح: گزینه 1</option>
                                <option value="2">پاسخ صحیح: گزینه 2</option>
                                <option value="3">پاسخ صحیح: گزینه 3</option>
                                <option value="4">پاسخ صحیح: گزینه 4</option>
                            </select>
                        </div>
                    </div>
                    <button type="button" class="btn btn-outline" style="margin-top:10px;" onclick="addQuestion()">➕ افزودن سوال</button>
                </div>
                <div class="form-group" id="descriptive-instructions" style="display:none;">
                    <label>دستورالعمل آزمون تشریحی:</label>
                    <textarea id="exam-instructions" rows="4" placeholder="دستورالعمل برای دانش‌آموزان..."></textarea>
                </div>
                <button class="btn btn-primary" onclick="addExam()">افزودن آزمون</button>
            </div>
            <div class="card">
                <h3>لیست آزمون‌ها</h3>
                <table>
                    <thead>
                        <tr>
                            <th>عنوان</th>
                            <th>مدرس</th>
                            <th>نوع</th>
                            <th>عملیات</th>
                        </tr>
                    </thead>
                    <tbody id="exams-list">
                    </tbody>
                </table>
            </div>
        </div>

        <!-- ========== مقالات ========== -->
        <div id="articles" class="tab-content">
            <h2>مدیریت مقالات</h2>
            <div class="card">
                <h3>افزودن مقاله جدید</h3>
                <div class="form-group">
                    <label>عنوان مقاله:</label>
                    <input type="text" id="article-title" placeholder="عنوان مقاله">
                </div>
                <div class="form-group">
                    <label>نویسنده:</label>
                    <input type="text" id="article-author" placeholder="نام نویسنده">
                </div>
                <div class="form-group">
                    <label>فایل مقاله (PDF, DOCX, PPT, ...):</label>
                    <input type="file" id="article-file" accept="*">
                    <div id="article-file-name" style="color:#D4AF37; margin-top:5px;"></div>
                </div>
                <button class="btn btn-primary" onclick="addArticle()">افزودن مقاله</button>
            </div>
            <div class="card">
                <h3>لیست مقالات</h3>
                <div id="articles-container" style="display:flex; flex-direction:column; gap:15px; margin-top:20px;">
                    <!-- مقالات اینجا قرار می‌گیرند -->
                </div>
            </div>
        </div>

        <!-- بقیه تب‌ها -->
        <div id="courses" class="tab-content"><h2>دوره‌ها</h2><p>در حال توسعه...</p></div>
        <div id="messages" class="tab-content"><h2>پیام‌ها</h2><p>در حال توسعه...</p></div>
        <div id="podcasts" class="tab-content"><h2>پادکست‌ها</h2><p>در حال توسعه...</p></div>
        <div id="news" class="tab-content"><h2>اخبار</h2><p>در حال توسعه...</p></div>
    </div>

    <!-- داشبورد دانش‌آموز -->
    <div id="student-dashboard" class="container">
        <div class="dashboard-header">
            <h2>پروفایل دانش‌آموز</h2>
            <button class="logout-btn" onclick="logoutUser()">خروج</button>
            <button class="back-btn" onclick="hideStudentDashboard()">بازگشت</button>
        </div>
        <div class="tabs">
            <button class="tab-btn" data-tab="student-profile">پروفایل</button>
            <button class="tab-btn" data-tab="student-grades">نمرات</button>
            <button class="tab-btn" data-tab="student-exams">آزمون‌ها</button>
            <button class="tab-btn" data-tab="student-attendance">حضور و غیاب</button>
        </div>
        <div id="student-profile" class="tab-content">
            <div style="text-align:center;">
                <img src="https://via.placeholder.com/100" class="profile-img" id="student-profile-img">
                <h3 id="student-fullname">نام دانش‌آموز</h3>
                <p id="student-username">نام کاربری: <span style="color:#D4AF37;" id="student-username-value"></span></p>
            </div>
        </div>
        <div id="student-grades" class="tab-content">
            <h3>نمرات من</h3>
            <table>
                <thead>
                    <tr>
                        <th>عنوان نمره</th>
                        <th>مقدار</th>
                        <th>تاریخ</th>
                    </tr>
                </thead>
                <tbody id="student-grades-list">
                </tbody>
            </table>
        </div>
        <div id="student-exams" class="tab-content">
            <h3>آزمون‌های من</h3>
            <div id="student-exams-list">
                <!-- آزمون‌ها اینجا قرار می‌گیرند -->
            </div>
        </div>
        <div id="student-attendance" class="tab-content">
            <h3>حضور و غیاب</h3>
            <table>
                <thead>
                    <tr>
                        <th>تاریخ</th>
                        <th>وضعیت</th>
                        <th>مدرس</th>
                    </tr>
                </thead>
                <tbody id="student-attendance-list">
                </tbody>
            </table>
        </div>
    </div>

    <!-- داشبورد معلم -->
    <div id="teacher-dashboard" class="container">
        <div class="dashboard-header">
            <h2>پروفایل معلم</h2>
            <button class="logout-btn" onclick="logoutUser()">خروج</button>
            <button class="back-btn" onclick="hideTeacherDashboard()">بازگشت</button>
        </div>
        <div class="tabs">
            <button class="tab-btn" data-tab="teacher-profile">پروفایل</button>
            <button class="tab-btn" data-tab="teacher-exams">آزمون‌ها</button>
            <button class="tab-btn" data-tab="teacher-students">دانش‌آموزان</button>
            <button class="tab-btn" data-tab="teacher-attendance">ثبت حضور و غیاب</button>
            <button class="tab-btn" data-tab="teacher-grades">ثبت نمره</button>
        </div>
        <div id="teacher-profile" class="tab-content">
            <div style="text-align:center;">
                <img src="https://via.placeholder.com/100" class="profile-img" id="teacher-profile-img">
                <h3 id="teacher-fullname">نام معلم</h3>
                <p id="teacher-username">نام کاربری: <span style="color:#D4AF37;" id="teacher-username-value"></span></p>
                <p id="teacher-specialty">تخصص: <span id="teacher-specialty-value"></span></p>
                <div style="background:#2a2a2a; padding:15px; border-radius:10px; margin-top:20px; text-align:right;">
                    <h4>رزومه:</h4>
                    <p id="teacher-resume-text" style="white-space:pre-line;"></p>
                </div>
            </div>
        </div>
        <div id="teacher-exams" class="tab-content">
            <h3>آزمون‌های من</h3>
            <button class="btn btn-primary" onclick="showCreateExamModal()">➕ ایجاد آزمون جدید</button>
            <div id="teacher-exams-list" style="margin-top:20px;">
                <!-- آزمون‌ها اینجا قرار می‌گیرند -->
            </div>
        </div>
        <div id="teacher-students" class="tab-content">
            <h3>دانش‌آموزان من</h3>
            <table>
                <thead>
                    <tr>
                        <th>نام</th>
                        <th>نام کاربری</th>
                        <th>آخرین فعالیت</th>
                    </tr>
                </thead>
                <tbody id="teacher-students-list">
                </tbody>
            </table>
        </div>
        <div id="teacher-attendance" class="tab-content">
            <h3>ثبت حضور و غیاب</h3>
            <div class="form-group">
                <label>انتخاب دانش‌آموز:</label>
                <select id="attendance-student" style="width:100%; padding:10px; border-radius:8px; background:#333; color:white; border:1px solid #444;">
                    <option value="">انتخاب کنید</option>
                </select>
            </div>
            <div class="form-group">
                <label>وضعیت:</label>
                <select id="attendance-status" style="width:100%; padding:10px; border-radius:8px; background:#333; color:white; border:1px solid #444;">
                    <option value="حاضر">حاضر</option>
                    <option value="غایب">غایب</option>
                    <option value="مرخصی">مرخصی</option>
                </select>
            </div>
            <div class="form-group">
                <label>تاریخ:</label>
                <input type="date" id="attendance-date" style="width:100%; padding:10px; border-radius:8px; background:#333; color:white; border:1px solid #444;">
            </div>
            <button class="btn btn-primary" onclick="recordAttendance()">ثبت حضور و غیاب</button>
        </div>
        <div id="teacher-grades" class="tab-content">
            <h3>ثبت نمره</h3>
            <div class="form-group">
                <label>انتخاب دانش‌آموز:</label>
                <select id="grade-student" style="width:100%; padding:10px; border-radius:8px; background:#333; color:white; border:1px solid #444;">
                    <option value="">انتخاب کنید</option>
                </select>
            </div>
            <div class="form-group">
                <label>عنوان نمره:</label>
                <input type="text" id="grade-title" placeholder="مثلاً نمره میان ترم" style="width:100%; padding:10px; border-radius:8px; background:#333; color:white; border:1px solid #444;">
            </div>
            <div class="form-group">
                <label>مقدار نمره:</label>
                <input type="number" id="grade-value" placeholder="18.5" step="0.1" min="0" max="20" style="width:100%; padding:10px; border-radius:8px; background:#333; color:white; border:1px solid #444;">
            </div>
            <button class="btn btn-primary" onclick="recordGrade()">ثبت نمره</button>
        </div>
    </div>

    <script>
        // ========== توابع کلی ==========
        function toggleMobileMenu() {
            const navLinks = document.getElementById('nav-links');
            navLinks.classList.toggle('active');
        }

        function showLoginModal() {
            document.getElementById('login-modal').style.display = 'flex';
        }

        function closeLoginModal() {
            document.getElementById('login-modal').style.display = 'none';
        }

        function toggleLanguage() {
            const body = document.body;
            const html = document.getElementById('html-tag');
            if (body.classList.contains('en')) {
                body.classList.remove('en');
                html.setAttribute('lang', 'fa');
                html.setAttribute('dir', 'rtl');
                loadTranslations('fa');
            } else {
                body.classList.add('en');
                html.setAttribute('lang', 'en');
                html.setAttribute('dir', 'ltr');
                loadTranslations('en');
            }
            localStorage.setItem('language', body.classList.contains('en') ? 'en' : 'fa');
        }

        function loadTranslations(lang) {
            const translations = {
                fa: {
                    siteTitle: 'آکادمی زبان فارس',
                    navLogoText: 'آکادمی زبان فارس',
                    heroTitle: 'آکادمی زبان فارس',
                    heroSubtitle: 'فضایی هوشمند برای یادگیری زبان انگلیسی با بهترین معلمان، کتاب‌ها و امکانات تعاملی',
                    loginBtn: 'ورود / ثبت‌نام',
                    profileLink: 'پروفایل من',
                    logout: 'خروج',
                    copyright: '© 1403 آکادمی زبان فارس — تمامی حقوق محفوظ است.'
                },
                en: {
                    siteTitle: 'Persian Language Academy',
                    navLogoText: 'Persian Language Academy',
                    heroTitle: 'Persian Language Academy',
                    heroSubtitle: 'An intelligent space for learning English with the best teachers, books, and interactive features',
                    loginBtn: 'Login / Register',
                    profileLink: 'My Profile',
                    logout: 'Logout',
                    copyright: '© 2024 Persian Language Academy — All Rights Reserved.'
                }
            };

            const t = translations[lang];
            document.getElementById('site-title').textContent = t.siteTitle;
            document.getElementById('nav-logo-text').textContent = t.navLogoText;
            document.getElementById('hero-title').textContent = t.heroTitle;
            document.getElementById('hero-subtitle').textContent = t.heroSubtitle;
            document.getElementById('login-btn').textContent = t.loginBtn;
            document.getElementById('profile-link').textContent = t.profileLink;
            document.getElementById('copyright').textContent = t.copyright;
            // بروزرسانی متن دکمه‌های خروج
            document.querySelectorAll('.logout-btn').forEach(btn => {
                btn.textContent = t.logout;
            });
        }

        // ========== سیستم لاگین واقعی ==========
        function loginUser() {
            const username = document.getElementById('login-username').value.trim();
            const password = document.getElementById('login-password').value.trim();
            const userType = document.getElementById('user-type').value;

            if (!username || !password) {
                alert('لطفاً نام کاربری و رمز عبور را وارد کنید.');
                return;
            }

            const users = JSON.parse(localStorage.getItem('users') || '[]');
            const user = users.find(u => u.username === username && u.password === password && u.type === userType);

            if (user) {
                localStorage.setItem('currentUser', JSON.stringify(user));
                closeLoginModal();
                showUserDashboard(user.type);
                updateUserMenu(user);
            } else {
                alert('نام کاربری یا رمز عبور اشتباه است.');
            }
        }

        function registerUser() {
            const username = document.getElementById('login-username').value.trim();
            const password = document.getElementById('login-password').value.trim();
            const userType = document.getElementById('user-type').value;

            if (!username || !password) {
                alert('لطفاً نام کاربری و رمز عبور را وارد کنید.');
                return;
            }

            const users = JSON.parse(localStorage.getItem('users') || '[]');
            if (users.some(u => u.username === username)) {
                alert('این نام کاربری قبلاً ثبت شده است.');
                return;
            }

            const newUser = {
                username,
                password,
                type: userType,
                name: username,
                createdAt: new Date().toISOString()
            };

            users.push(newUser);
            localStorage.setItem('users', JSON.stringify(users));
            alert('ثبت‌نام با موفقیت انجام شد. اکنون می‌توانید وارد شوید.');
        }

        function logoutUser() {
            localStorage.removeItem('currentUser');
            hideAllDashboards();
            document.getElementById('user-menu').classList.remove('active');
            document.getElementById('login-btn').style.display = 'block';
        }

        function updateUserMenu(user) {
            document.getElementById('login-btn').style.display = 'none';
            document.getElementById('user-menu').classList.add('active');
        }

        function showUserDashboard(userType) {
            hideAllDashboards();
            if (userType === 'admin') {
                document.getElementById('admin-dashboard').style.display = 'block';
                loadAllData();
                activateTab('appearance');
            } else if (userType === 'teacher') {
                document.getElementById('teacher-dashboard').style.display = 'block';
                loadTeacherDashboard();
                activateTeacherTab('teacher-profile');
            } else if (userType === 'student') {
                document.getElementById('student-dashboard').style.display = 'block';
                loadStudentDashboard();
                activateStudentTab('student-profile');
            }
        }

        function hideAllDashboards() {
            document.getElementById('admin-dashboard').style.display = 'none';
            document.getElementById('teacher-dashboard').style.display = 'none';
            document.getElementById('student-dashboard').style.display = 'none';
        }

        // ========== توابع مدیریت داده‌ها ==========
        function loadData(key) {
            const data = localStorage.getItem(key);
            return data ? JSON.parse(data) : [];
        }

        function saveData(key, data) {
            localStorage.setItem(key, JSON.stringify(data));
        }

        // ========== توابع مربوط به معلمان ==========
        function loadTeachers() {
            const teachers = loadData('teachers');
            const tbody = document.getElementById('teachers-list');
            const select = document.getElementById('exam-teacher');
            const teacherSelect = document.getElementById('attendance-student'); // برای ثبت حضور و غیاب
            const gradeSelect = document.getElementById('grade-student'); // برای ثبت نمره

            // پاک کردن selectها
            select.innerHTML = '<option value="">انتخاب مدرس</option>';
            teacherSelect.innerHTML = '<option value="">انتخاب کنید</option>';
            gradeSelect.innerHTML = '<option value="">انتخاب کنید</option>';

            tbody.innerHTML = '';

            teachers.forEach((teacher, index) => {
                // افزودن به لیست معلمان در پنل مدیریت
                const tr = document.createElement('tr');
                tr.innerHTML = `
                    <td>${teacher.name}</td>
                    <td>${teacher.specialty}</td>
                    <td>
                        <button class="btn btn-outline" onclick="editTeacher(${index})">ویرایش</button>
                        <button class="btn btn-primary" onclick="deleteTeacher(${index})">حذف</button>
                    </td>
                `;
                tbody.appendChild(tr);

                // افزودن به select آزمون‌ها
                const option = document.createElement('option');
                option.value = teacher.username;
                option.textContent = teacher.name;
                select.appendChild(option);
            });
        }

        function addTeacher() {
            const name = document.getElementById('teacher-name').value.trim();
            const username = document.getElementById('teacher-username').value.trim();
            const specialty = document.getElementById('teacher-specialty').value.trim();
            const resume = document.getElementById('teacher-resume').value.trim();
            const fileInput = document.getElementById('teacher-image');
            let imageBase64 = '';

            if (!name || !username) {
                alert('لطفاً نام و نام کاربری معلم را وارد کنید.');
                return;
            }

            if (fileInput.files[0]) {
                const reader = new FileReader();
                reader.onload = function(e) {
                    imageBase64 = e.target.result;
                    saveTeacher(name, username, specialty, resume, imageBase64);
                };
                reader.readAsDataURL(fileInput.files[0]);
            } else {
                saveTeacher(name, username, specialty, resume, '');
            }
        }

        function saveTeacher(name, username, specialty, resume, imageBase64) {
            const teachers = loadData('teachers');
            teachers.push({
                name,
                username,
                specialty,
                resume,
                image: imageBase64,
                createdAt: new Date().toISOString()
            });

            saveData('teachers', teachers);

            // افزودن کاربر جدید به سیستم لاگین
            const users = loadData('users');
            users.push({
                username,
                password: '12345',
                type: 'teacher',
                name,
                createdAt: new Date().toISOString()
            });
            saveData('users', users);

            loadTeachers();
            resetTeacherForm();
            alert('✅ معلم جدید اضافه شد.');
        }

        function resetTeacherForm() {
            document.getElementById('teacher-name').value = '';
            document.getElementById('teacher-username').value = '';
            document.getElementById('teacher-specialty').value = '';
            document.getElementById('teacher-resume').value = '';
            document.getElementById('teacher-image').value = '';
            document.getElementById('teacher-preview').style.display = 'none';
            document.getElementById('teacher-preview').src = '';
        }

        // ========== توابع مربوط به کتاب‌ها ==========
        function loadBooks() {
            const books = loadData('books');
            const container = document.getElementById('books-container');
            container.innerHTML = '';

            books.forEach((book, index) => {
                const bookDiv = document.createElement('div');
                bookDiv.style.background = 'rgba(255,255,255,0.05)';
                bookDiv.style.padding = '15px';
                bookDiv.style.borderRadius = '10px';
                bookDiv.style.textAlign = 'center';
                bookDiv.innerHTML = `
                    <img src="${book.cover || 'https://via.placeholder.com/80x120'}" class="book-cover">
                    <h4>${book.title}</h4>
                    <p style="color:#B0B0B0; margin:10px 0;">نویسنده: ${book.author}</p>
                    <button class="download-btn" onclick="downloadFile('${book.file}', '${book.title}')">دانلود کتاب</button>
                `;
                container.appendChild(bookDiv);
            });
        }

        function addBook() {
            const title = document.getElementById('book-title').value.trim();
            const author = document.getElementById('book-author').value.trim();
            const coverInput = document.getElementById('book-cover');
            const fileInput = document.getElementById('book-file');

            if (!title) {
                alert('لطفاً عنوان کتاب را وارد کنید.');
                return;
            }

            if (!fileInput.files[0]) {
                alert('لطفاً فایل کتاب را آپلود کنید.');
                return;
            }

            let coverBase64 = '';
            let fileBase64 = '';

            const reader1 = new FileReader();
            reader1.onload = function(e) {
                coverBase64 = e.target.result;
                processFile();
            };

            const reader2 = new FileReader();
            reader2.onload = function(e) {
                fileBase64 = e.target.result;
                if (coverInput.files[0]) {
                    reader1.readAsDataURL(coverInput.files[0]);
                } else {
                    processFile();
                }
            };

            reader2.readAsDataURL(fileInput.files[0]);

            function processFile() {
                const books = loadData('books');
                books.push({
                    title,
                    author,
                    cover: coverBase64,
                    file: fileBase64,
                    filename: fileInput.files[0].name,
                    createdAt: new Date().toISOString()
                });

                saveData('books', books);
                loadBooks();
                resetBookForm();
                alert('✅ کتاب جدید اضافه شد.');
            }
        }

        function resetBookForm() {
            document.getElementById('book-title').value = '';
            document.getElementById('book-author').value = '';
            document.getElementById('book-cover').value = '';
            document.getElementById('book-file').value = '';
            document.getElementById('book-cover-preview').style.display = 'none';
            document.getElementById('book-cover-preview').src = '';
            document.getElementById('book-file-name').textContent = '';
        }

        function downloadFile(base64, filename) {
            const link = document.createElement('a');
            link.href = base64;
            link.download = filename;
            document.body.appendChild(link);
            link.click();
            document.body.removeChild(link);
        }

        // ========== توابع مربوط به آزمون‌ها ==========
        function loadExams() {
            const exams = loadData('exams');
            const tbody = document.getElementById('exams-list');
            tbody.innerHTML = '';

            exams.forEach((exam, index) => {
                const tr = document.createElement('tr');
                tr.innerHTML = `
                    <td>${exam.title}</td>
                    <td>${exam.teacher}</td>
                    <td>${exam.type === 'multiple' ? 'چندگزینه‌ای' : 'تشریحی'}</td>
                    <td>
                        <button class="btn btn-outline" onclick="editExam(${index})">ویرایش</button>
                        <button class="btn btn-primary" onclick="deleteExam(${index})">حذف</button>
                    </td>
                `;
                tbody.appendChild(tr);
            });
        }

        function addExam() {
            const title = document.getElementById('exam-title').value.trim();
            const teacher = document.getElementById('exam-teacher').value;
            const type = document.getElementById('exam-type').value;

            if (!title || !teacher) {
                alert('لطفاً عنوان آزمون و مدرس را انتخاب کنید.');
                return;
            }

            const exams = loadData('exams');
            exams.push({
                title,
                teacher,
                type,
                questions: [], // در نسخه کامل باید سوالات را ذخیره کنید
                instructions: type === 'descriptive' ? document.getElementById('exam-instructions').value : '',
                createdAt: new Date().toISOString()
            });

            saveData('exams', exams);
            loadExams();
            resetExamForm();
            alert('✅ آزمون جدید اضافه شد.');
        }

        function resetExamForm() {
            document.getElementById('exam-title').value = '';
            document.getElementById('exam-teacher').value = '';
            document.getElementById('exam-type').value = 'multiple';
            document.getElementById('exam-instructions').value = '';
            // در نسخه کامل باید سوالات را پاک کنید
        }

        // ========== توابع مربوط به مقالات ==========
        function loadArticles() {
            const articles = loadData('articles');
            const container = document.getElementById('articles-container');
            container.innerHTML = '';

            articles.forEach((article, index) => {
                const articleDiv = document.createElement('div');
                articleDiv.className = 'file-item';
                articleDiv.innerHTML = `
                    <div>
                        <div class="file-name">${article.title}</div>
                        <div style="color:#B0B0B0; font-size:0.9rem;">نویسنده: ${article.author}</div>
                    </div>
                    <button class="download-btn" onclick="downloadFile('${article.file}', '${article.title}')">دانلود</button>
                `;
                container.appendChild(articleDiv);
            });
        }

        function addArticle() {
            const title = document.getElementById('article-title').value.trim();
            const author = document.getElementById('article-author').value.trim();
            const fileInput = document.getElementById('article-file');

            if (!title || !fileInput.files[0]) {
                alert('لطفاً عنوان مقاله و فایل را وارد کنید.');
                return;
            }

            const reader = new FileReader();
            reader.onload = function(e) {
                const articles = loadData('articles');
                articles.push({
                    title,
                    author,
                    file: e.target.result,
                    filename: fileInput.files[0].name,
                    createdAt: new Date().toISOString()
                });

                saveData('articles', articles);
                loadArticles();
                resetArticleForm();
                alert('✅ مقاله جدید اضافه شد.');
            };
            reader.readAsDataURL(fileInput.files[0]);
        }

        function resetArticleForm() {
            document.getElementById('article-title').value = '';
            document.getElementById('article-author').value = '';
            document.getElementById('article-file').value = '';
            document.getElementById('article-file-name').textContent = '';
        }

        // ========== توابع مربوط به دانش‌آموزان ==========
        function loadStudents() {
            const students = loadData('students');
            const tbody = document.getElementById('students-list');
            tbody.innerHTML = '';

            students.forEach((student, index) => {
                const tr = document.createElement('tr');
                tr.innerHTML = `
                    <td>${student.name}</td>
                    <td>${student.username}</td>
                    <td>
                        <button class="btn btn-outline" onclick="editStudent(${index})">ویرایش</button>
                        <button class="btn btn-primary" onclick="deleteStudent(${index})">حذف</button>
                    </td>
                `;
                tbody.appendChild(tr);
            });
        }

        function addStudent() {
            const name = document.getElementById('student-name').value.trim();
            const username = document.getElementById('student-username').value.trim();

            if (!name || !username) {
                alert('لطفاً نام و نام کاربری دانش‌آموز را وارد کنید.');
                return;
            }

            const students = loadData('students');
            students.push({
                name,
                username,
                password: '12345',
                createdAt: new Date().toISOString()
            });

            saveData('students', students);

            // افزودن کاربر جدید به سیستم لاگین
            const users = loadData('users');
            users.push({
                username,
                password: '12345',
                type: 'student',
                name,
                createdAt: new Date().toISOString()
            });
            saveData('users', users);

            loadStudents();
            resetStudentForm();
            alert('✅ دانش‌آموز جدید اضافه شد.');
        }

        function resetStudentForm() {
            document.getElementById('student-name').value = '';
            document.getElementById('student-username').value = '';
        }

        // ========== توابع داشبورد دانش‌آموز ==========
        function loadStudentDashboard() {
            const currentUser = JSON.parse(localStorage.getItem('currentUser'));
            document.getElementById('student-fullname').textContent = currentUser.name;
            document.getElementById('student-username-value').textContent = currentUser.username;
            // در نسخه کامل، تصویر پروفایل، نمرات، آزمون‌ها و حضور و غیاب را بارگذاری کنید
        }

        function activateStudentTab(tabId) {
            document.querySelectorAll('#student-dashboard .tab-btn').forEach(btn => btn.classList.remove('active'));
            document.querySelectorAll('#student-dashboard .tab-content').forEach(content => content.classList.remove('active'));

            const targetBtn = document.querySelector(`#student-dashboard .tab-btn[data-tab="${tabId}"]`);
            if (targetBtn) targetBtn.classList.add('active');
            const targetContent = document.getElementById(tabId);
            if (targetContent) targetContent.classList.add('active');
        }

        function hideStudentDashboard() {
            document.getElementById('student-dashboard').style.display = 'none';
            document.querySelector('.hero').style.display = 'flex';
            document.querySelector('.services').style.display = 'block';
            document.querySelector('footer').style.display = 'block';
            document.querySelector('.main-nav').style.display = 'flex';
        }

        // ========== توابع داشبورد معلم ==========
        function loadTeacherDashboard() {
            const currentUser = JSON.parse(localStorage.getItem('currentUser'));
            const teachers = loadData('teachers');
            const teacher = teachers.find(t => t.username === currentUser.username);

            if (teacher) {
                document.getElementById('teacher-fullname').textContent = teacher.name;
                document.getElementById('teacher-username-value').textContent = teacher.username;
                document.getElementById('teacher-specialty-value').textContent = teacher.specialty;
                document.getElementById('teacher-resume-text').textContent = teacher.resume;
                if (teacher.image) {
                    document.getElementById('teacher-profile-img').src = teacher.image;
                }
            }

            loadTeacherStudents();
        }

        function loadTeacherStudents() {
            // در نسخه کامل، دانش‌آموزان مرتبط با این معلم را بارگذاری کنید
            const students = loadData('students');
            const tbody = document.getElementById('teacher-students-list');
            tbody.innerHTML = '';

            students.forEach((student, index) => {
                const tr = document.createElement('tr');
                tr.innerHTML = `
                    <td>${student.name}</td>
                    <td>${student.username}</td>
                    <td>---</td>
                `;
                tbody.appendChild(tr);

                // افزودن به selectهای ثبت حضور و غیاب و نمره
                const attendanceSelect = document.getElementById('attendance-student');
                const gradeSelect = document.getElementById('grade-student');

                const option1 = document.createElement('option');
                option1.value = student.username;
                option1.textContent = student.name;
                attendanceSelect.appendChild(option1);

                const option2 = document.createElement('option');
                option2.value = student.username;
                option2.textContent = student.name;
                gradeSelect.appendChild(option2);
            });
        }

        function activateTeacherTab(tabId) {
            document.querySelectorAll('#teacher-dashboard .tab-btn').forEach(btn => btn.classList.remove('active'));
            document.querySelectorAll('#teacher-dashboard .tab-content').forEach(content => content.classList.remove('active'));

            const targetBtn = document.querySelector(`#teacher-dashboard .tab-btn[data-tab="${tabId}"]`);
            if (targetBtn) targetBtn.classList.add('active');
            const targetContent = document.getElementById(tabId);
            if (targetContent) targetContent.classList.add('active');
        }

        function hideTeacherDashboard() {
            document.getElementById('teacher-dashboard').style.display = 'none';
            document.querySelector('.hero').style.display = 'flex';
            document.querySelector('.services').style.display = 'block';
            document.querySelector('footer').style.display = 'block';
            document.querySelector('.main-nav').style.display = 'flex';
        }

        function recordAttendance() {
            const student = document.getElementById('attendance-student').value;
            const status = document.getElementById('attendance-status').value;
            const date = document.getElementById('attendance-date').value;

            if (!student || !date) {
                alert('لطفاً دانش‌آموز و تاریخ را انتخاب کنید.');
                return;
            }

            const attendances = loadData('attendances') || [];
            attendances.push({
                student,
                status,
                date,
                teacher: JSON.parse(localStorage.getItem('currentUser')).username,
                recordedAt: new Date().toISOString()
            });

            saveData('attendances', attendances);
            alert('✅ حضور و غیاب ثبت شد.');
        }

        function recordGrade() {
            const student = document.getElementById('grade-student').value;
            const title = document.getElementById('grade-title').value.trim();
            const value = document.getElementById('grade-value').value.trim();

            if (!student || !title || !value) {
                alert('لطفاً تمام فیلدها را کامل کنید.');
                return;
            }

            const grades = loadData('grades') || [];
            grades.push({
                student,
                title,
                value: parseFloat(value),
                teacher: JSON.parse(localStorage.getItem('currentUser')).username,
                recordedAt: new Date().toISOString()
            });

            saveData('grades', grades);
            alert('✅ نمره ثبت شد.');
        }

        // ========== توابع تنظیمات ظاهری ==========
        function loadAppearanceSettings() {
            const settings = loadData('appearance')[0] || {
                siteName: 'آکادمی زبان فارس',
                slogan: 'فضایی هوشمند برای یادگیری زبان انگلیسی با بهترین معلمان، کتاب‌ها و امکانات تعاملی',
                heroBg: 'https://images.unsplash.com/photo-1532094349884-543bc11b234d?ixlib=rb-4.0.3'
            };

            document.getElementById('site-name').value = settings.siteName;
            document.getElementById('site-slogan').value = settings.slogan;
            document.getElementById('hero-bg-url').value = settings.heroBg;
        }

        function saveAppearanceSettings() {
            const settings = {
                siteName: document.getElementById('site-name').value.trim() || 'آکادمی زبان فارس',
                slogan: document.getElementById('site-slogan').value.trim() || '',
                heroBg: document.getElementById('hero-bg-url').value.trim() || ''
            };

            saveData('appearance', [settings]);

            // اعمال تغییرات
            document.getElementById('site-title').textContent = settings.siteName;
            document.getElementById('nav-logo-text').textContent = settings.siteName;
            document.getElementById('hero-title').textContent = settings.siteName;
            document.getElementById('footer-logo').textContent = settings.siteName;
            document.getElementById('hero-subtitle').textContent = settings.slogan;
            document.documentElement.style.setProperty('--hero-bg', `url('${settings.heroBg}')`);

            alert('✅ تنظیمات ظاهری ذخیره شد.');
        }

        // ========== توابع پنل مدیریت ==========
        function adminLogin() {
            const username = document.getElementById('admin-username').value;
            const password = document.getElementById('admin-password').value;

            if (username === 'admin' && password === '12345') {
                const adminUser = { username: 'admin', type: 'admin', name: 'مدیر' };
                localStorage.setItem('currentUser', JSON.stringify(adminUser));
                document.getElementById('admin-login').style.display = 'none';
                document.getElementById('admin-dashboard').style.display = 'block';
                loadAllData();
                loadAppearanceSettings();
                activateTab('appearance');
                updateUserMenu(adminUser);
            } else {
                alert('❌ نام کاربری یا رمز عبور اشتباه است!');
            }
        }

        function adminLogout() {
            logoutUser();
            document.getElementById('admin-dashboard').style.display = 'none';
            document.getElementById('admin-login').style.display = 'block';
        }

        function activateTab(tabId) {
            document.querySelectorAll('.tab-btn').forEach(btn => btn.classList.remove('active'));
            document.querySelectorAll('.tab-content').forEach(content => content.classList.remove('active'));

            const targetBtn = document.querySelector(`.tab-btn[data-tab="${tabId}"]`);
            if (targetBtn) targetBtn.classList.add('active');
            const targetContent = document.getElementById(tabId);
            if (targetContent) targetContent.classList.add('active');
        }

        function loadAllData() {
            loadTeachers();
            loadBooks();
            loadExams();
            loadArticles();
            loadStudents();
        }

        // ========== رویدادها ==========
        document.addEventListener('DOMContentLoaded', function() {
            // بارگذاری زبان
            const savedLang = localStorage.getItem('language') || 'fa';
            if (savedLang === 'en') {
                document.body.classList.add('en');
                document.getElementById('html-tag').setAttribute('lang', 'en');
                document.getElementById('html-tag').setAttribute('dir', 'ltr');
                loadTranslations('en');
            } else {
                loadTranslations('fa');
            }

            // بارگذاری تنظیمات ظاهری
            loadAppearanceSettings();

            // رویداد تغییر نوع آزمون
            document.getElementById('exam-type').addEventListener('change', function() {
                if (this.value === 'descriptive') {
                    document.getElementById('questions-container').style.display = 'none';
                    document.getElementById('descriptive-instructions').style.display = 'block';
                } else {
                    document.getElementById('questions-container').style.display = 'block';
                    document.getElementById('descriptive-instructions').style.display = 'none';
                }
            });

            // پیش‌نمایش تصاویر
            document.getElementById('teacher-image').addEventListener('change', function() {
                if (this.files[0]) {
                    const reader = new FileReader();
                    reader.onload = function(e) {
                        document.getElementById('teacher-preview').src = e.target.result;
                        document.getElementById('teacher-preview').style.display = 'block';
                    };
                    reader.readAsDataURL(this.files[0]);
                }
            });

            document.getElementById('book-cover').addEventListener('change', function() {
                if (this.files[0]) {
                    const reader = new FileReader();
                    reader.onload = function(e) {
                        document.getElementById('book-cover-preview').src = e.target.result;
                        document.getElementById('book-cover-preview').style.display = 'block';
                    };
                    reader.readAsDataURL(this.files[0]);
                }
            });

            // نمایش نام فایل
            document.getElementById('book-file').addEventListener('change', function() {
                if (this.files[0]) {
                    document.getElementById('book-file-name').textContent = this.files[0].name;
                }
            });

            document.getElementById('article-file').addEventListener('change', function() {
                if (this.files[0]) {
                    document.getElementById('article-file-name').textContent = this.files[0].name;
                }
            });

            // تب‌ها در پنل مدیریت
            document.querySelectorAll('.tab-btn').forEach(button => {
                button.addEventListener('click', () => {
                    const tabId = button.getAttribute('data-tab');
                    activateTab(tabId);
                });
            });

            // تب‌ها در داشبورد دانش‌آموز
            document.querySelectorAll('#student-dashboard .tab-btn').forEach(button => {
                button.addEventListener('click', () => {
                    const tabId = button.getAttribute('data-tab');
                    activateStudentTab(tabId);
                });
            });

            // تب‌ها در داشبورد معلم
            document.querySelectorAll('#teacher-dashboard .tab-btn').forEach(button => {
                button.addEventListener('click', () => {
                    const tabId = button.getAttribute('data-tab');
                    activateTeacherTab(tabId);
                });
            });

            // کلیک خارج از منوی کاربر
            document.addEventListener('click', function(e) {
                const userMenu = document.getElementById('user-menu');
                const authBtn = document.querySelector('.auth-btn');
                if (!userMenu.contains(e.target) && e.target !== authBtn) {
                    userMenu.classList.remove('active');
                }
            });
        });

        // اسکرول نرم
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    window.scrollTo({
                        top: target.offsetTop - 80,
                        behavior: 'smooth'
                    });
                }
            });
        });
    </script>

</body>
</html>
