# huythanh
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Thanh Huy - Chất Lượng Tạo Niềm Tin</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: #333;
        }

        /* Header & Navigation */
        header {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 1rem 0;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }

        nav {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 1.8rem;
            font-weight: bold;
            color: white;
            text-decoration: none;
        }

        nav ul {
            list-style: none;
            display: flex;
        }

        nav ul li {
            margin-left: 2rem;
        }

        nav ul li a {
            color: white;
            text-decoration: none;
            transition: all 0.3s;
            padding: 5px 10px;
            border-radius: 5px;
        }

        nav ul li a:hover {
            background-color: rgba(255,255,255,0.2);
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(102, 126, 234, 0.8), rgba(118, 75, 162, 0.8)), 
                        url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1440 320"><path fill="%23ffffff" fill-opacity="0.2" d="M0,96L48,112C96,128,192,160,288,160C384,160,480,128,576,122.7C672,117,768,139,864,138.7C960,139,1056,117,1152,112C1248,107,1344,117,1392,122.7L1440,128L1440,320L1392,320C1344,320,1248,320,1152,320C1056,320,960,320,864,320C768,320,672,320,576,320C480,320,384,320,288,320C192,320,96,320,48,320L0,320Z"></path></svg>');
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            color: white;
            padding: 80px 20px 20px;
        }

        .hero-content h1 {
            font-size: 3.5rem;
            margin-bottom: 1rem;
            animation: fadeInUp 1s ease;
        }

        .hero-content p {
            font-size: 1.3rem;
            margin-bottom: 2rem;
            animation: fadeInUp 1s ease 0.2s;
            animation-fill-mode: both;
        }

        .btn {
            display: inline-block;
            padding: 12px 30px;
            background: white;
            color: #667eea;
            text-decoration: none;
            border-radius: 30px;
            font-weight: bold;
            transition: transform 0.3s, box-shadow 0.3s;
            animation: fadeInUp 1s ease 0.4s;
            animation-fill-mode: both;
        }

        .btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
        }

        /* Sections */
        section {
            padding: 80px 20px;
            max-width: 1200px;
            margin: 0 auto;
        }

        .section-title {
            text-align: center;
            font-size: 2.5rem;
            margin-bottom: 3rem;
            color: #667eea;
            position: relative;
        }

        .section-title::after {
            content: '';
            display: block;
            width: 80px;
            height: 4px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            margin: 20px auto;
            border-radius: 2px;
        }

        /* About Section */
        .about-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 40px;
            align-items: center;
        }

        .about-text {
            text-align: justify;
            line-height: 1.8;
        }

        .about-image {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            padding: 40px;
            border-radius: 10px;
            text-align: center;
            color: white;
            font-size: 1.2rem;
        }

        /* Services Section */
        .services {
            background: #f8f9fa;
        }

        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 30px;
        }

        .service-card {
            background: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 5px 20px rgba(0,0,0,0.1);
            transition: transform 0.3s, box-shadow 0.3s;
            text-align: center;
        }

        .service-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 40px rgba(0,0,0,0.15);
        }

        .service-icon {
            width: 60px;
            height: 60px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            border-radius: 50%;
            margin: 0 auto 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 24px;
        }

        .service-card h3 {
            margin-bottom: 15px;
            color: #333;
        }

        /* Contact Section */
        .contact-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 40px;
        }

        .contact-info {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            padding: 40px;
            border-radius: 10px;
            color: white;
        }

        .contact-item {
            margin-bottom: 20px;
        }

        .contact-item h3 {
            margin-bottom: 10px;
        }

        .contact-form {
            background: #f8f9fa;
            padding: 40px;
            border-radius: 10px;
        }

        .form-group {
            margin-bottom: 20px;
        }

        .form-group label {
            display: block;
            margin-bottom: 5px;
            font-weight: bold;
        }

        .form-group input,
        .form-group textarea {
            width: 100%;
            padding: 10px;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 16px;
        }

        .form-group textarea {
            resize: vertical;
            min-height: 100px;
        }

        /* Footer */
        footer {
            background: #333;
            color: white;
            text-align: center;
            padding: 30px;
        }

        .social-links {
            margin: 20px 0;
        }

        .social-links a {
            display: inline-block;
            width: 40px;
            height: 40px;
            background: white;
            color: #333;
            margin: 0 10px;
            border-radius: 50%;
            text-align: center;
            line-height: 40px;
            transition: all 0.3s;
        }

        .social-links a:hover {
            background: #667eea;
            color: white;
            transform: translateY(-3px);
        }

        /* Animations */
        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* Responsive */
        @media (max-width: 768px) {
            nav ul li {
                margin-left: 1rem;
            }
            
            .hero-content h1 {
                font-size: 2.5rem;
            }
            
            .section-title {
                font-size: 2rem;
            }
        }

        @media (max-width: 576px) {
            nav ul {
                display: none;
            }
            
            .hero-content h1 {
                font-size: 2rem;
            }
            
            .hero-content p {
                font-size: 1rem;
            }
        }
    </style>
</head>
<body>
    <!-- Header & Navigation -->
    <header>
        <nav>
            <a href="#" class="logo">THANH HUY</a>
            <ul>
                <li><a href="#home">Trang Chủ</a></li>
                <li><a href="#about">Giới Thiệu</a></li>
                <li><a href="#services">Dịch Vụ</a></li>
                <li><a href="#contact">Liên Hệ</a></li>
            </ul>
        </nav>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="hero-content">
            <h1>Chào Mừng Đến Với THANH HUY</h1>
            <p>Chất lượng tạo nên niềm tin - Uy tín tạo nên thương hiệu</p>
            <a href="#contact" class="btn">Liên Hệ Ngay</a>
        </div>
    </section>

    <!-- About Section -->
    <section id="about">
        <h2 class="section-title">Về Chúng Tôi</h2>
        <div class="about-content">
            <div class="about-text">
                <h3>THANH HUY - Đối Tác Tin Cậy Của Bạn</h3>
                <p>
                    Với nhiều năm kinh nghiệm trong ngành, THANH HUY tự hào là đơn vị hàng đầu 
                    cung cấp các sản phẩm và dịch vụ chất lượng cao. Chúng tôi cam kết mang đến 
                    cho khách hàng những giải pháp tốt nhất, đáp ứng mọi nhu cầu với sự chuyên nghiệp 
                    và tận tâm.
                </p>
                <p>
                    Đội ngũ nhân viên giàu kinh nghiệm của chúng tôi luôn sẵn sàng tư vấn và hỗ trợ 
                    khách hàng 24/7. Sự hài lòng của khách hàng chính là thước đo thành công của chúng tôi.
                </p>
            </div>
            <div class="about-image">
                <h3>Giá Trị Cốt Lõi</h3>
                <p>✓ Chất lượng hàng đầu</p>
                <p>✓ Giá cả cạnh tranh</p>
                <p>✓ Dịch vụ tận tâm</p>
                <p>✓ Uy tín và tin cậy</p>
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section id="services" class="services">
        <h2 class="section-title">Dịch Vụ Của Chúng Tôi</h2>
        <div class="services-grid">
            <div class="service-card">
                <div class="service-icon">⚙️</div>
                <h3>Tư Vấn Chuyên Nghiệp</h3>
                <p>Đội ngũ chuyên gia giàu kinh nghiệm sẵn sàng tư vấn mọi vấn đề của bạn</p>
            </div>
            <div class="service-card">
                <div class="service-icon">📦</div>
                <h3>Sản Phẩm Chất Lượng</h3>
                <p>Cung cấp các sản phẩm chính hãng, đảm bảo chất lượng với giá tốt nhất</p>
            </div>
            <div class="service-card">
                <div class="service-icon">🚚</div>
                <h3>Giao Hàng Nhanh</h3>
                <p>Dịch vụ giao hàng nhanh chóng, đúng hẹn trên toàn quốc</p>
            </div>
            <div class="service-card">
                <div class="service-icon">🛡️</div>
                <h3>Bảo Hành Chu Đáo</h3>
                <p>Chế độ bảo hành rõ ràng, hỗ trợ khách hàng tận tình</p>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact">
        <h2 class="section-title">Liên Hệ Với Chúng Tôi</h2>
        <div class="contact-container">
            <div class="contact-info">
                <div class="contact-item">
                    <h3>📍 Địa Chỉ</h3>
                    <p>123 Đường ABC, Quận XYZ, TP.HCM</p>
                </div>
                <div class="contact-item">
                    <h3>📞 Điện Thoại</h3>
                    <p>Hotline: 1900 xxxx</p>
                    <p>Mobile: 0909 xxx xxx</p>
                </div>
                <div class="contact-item">
                    <h3>✉️ Email</h3>
                    <p>info@thanhhuy.com</p>
                    <p>support@thanhhuy.com</p>
                </div>
                <div class="contact-item">
                    <h3>🕐 Giờ Làm Việc</h3>
                    <p>Thứ 2 - Thứ 6: 8:00 - 18:00</p>
                    <p>Thứ 7: 8:00 - 12:00</p>
                </div>
            </div>
            <div class="contact-form">
                <h3>Gửi Tin Nhắn Cho Chúng Tôi</h3>
                <form>
                    <div class="form-group">
                        <label for="name">Họ và Tên:</label>
                        <input type="text" id="name" name="name" required>
                    </div>
                    <div class="form-group">
                        <label for="email">Email:</label>
                        <input type="email" id="email" name="email" required>
                    </div>
                    <div class="form-group">
                        <label for="phone">Số Điện Thoại:</label>
                        <input type="tel" id="phone" name="phone">
                    </div>
                    <div class="form-group">
                        <label for="message">Nội Dung:</label>
                        <textarea id="message" name="message" required></textarea>
                    </div>
                    <button type="submit" class="btn" style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); color: white; border: none; cursor: pointer;">
                        Gửi Tin Nhắn
                    </button>
                </form>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="footer-content">
            <h3>THANH HUY</h3>
            <p>Chúng tôi luôn đồng hành cùng bạn</p>
            <div class="social-links">
                <a href="#">f</a>
                <a href="#">t</a>
                <a href="#">in</a>
                <a href="#">@</a>
            </div>
            <p>&copy; 2024 THANH HUY. All rights reserved.</p>
        </div>
    </footer>

    <script>
        // Smooth scrolling for navigation links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
            });
        });

        // Form submission handler
        document.querySelector('form').addEventListener('submit', function(e) {
            e.preventDefault();
            alert('Cảm ơn bạn đã liên hệ! Chúng tôi sẽ phản hồi sớm nhất có thể.');
            this.reset();
        });

        // Add animation on scroll
        window.addEventListener('scroll', function() {
            const sections = document.querySelectorAll('section');
            sections.forEach(section => {
                const rect = section.getBoundingClientRect();
                if (rect.top < window.innerHeight && rect.bottom > 0) {
                    section.style.opacity = '1';
                    section.style.transform = 'translateY(0)';
                }
            });
        });
    </script>
</body>
</html>
