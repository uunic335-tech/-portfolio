<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Мирослава Нечёсова | Ландшафтный дизайнер</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary-color: #2d5a4d;
            --secondary-color: #6b8e7e;
            --accent-color: #8fb3a5;
            --text-dark: #2c3e3a;
            --text-light: #5d7670;
            --background: #fafafa;
            --white: #ffffff;
            --shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
            --shadow-hover: 0 8px 30px rgba(0, 0, 0, 0.12);
        }

        body {
            font-family: 'Arial', 'Helvetica', sans-serif;
            line-height: 1.6;
            color: var(--text-dark);
            background: var(--background);
            overflow-x: hidden;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* Навигация */
        .navbar {
            position: fixed;
            top: 0;
            width: 100%;
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            z-index: 1000;
            padding: 1rem 0;
            transition: all 0.3s ease;
        }

        .nav-container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .nav-logo {
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--primary-color);
            background: var(--accent-color);
            width: 40px;
            height: 40px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .nav-menu {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        .nav-menu a {
            text-decoration: none;
            color: var(--text-dark);
            font-weight: 500;
            transition: color 0.3s ease;
        }

        .nav-menu a:hover {
            color: var(--primary-color);
        }

        /* Герой секция */
        .hero {
            height: 100vh;
            background-image: url('images/render0.jpg.png'); /* ПУТЬ К ТВОЕМУ РЕНДЕРУ */
            color: white;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            position: relative;
        }

        .hero-content {
            max-width: 800px;
            padding: 0 20px;
        }

        .hero-title {
            font-size: 3.5rem;
            font-weight: 700;
            margin-bottom: 1rem;
            opacity: 0;
            animation: fadeInUp 1s ease 0.5s forwards;
        }

        .hero-subtitle {
            font-size: 1.5rem;
            font-weight: 300;
            margin-bottom: 1.5rem;
            opacity: 0;
            animation: fadeInUp 1s ease 0.8s forwards;
        }

        .hero-description {
            font-size: 1.1rem;
            font-weight: 300;
            opacity: 0;
            animation: fadeInUp 1s ease 1.1s forwards;
        }

        .scroll-indicator {
            position: absolute;
            bottom: 2rem;
            left: 50%;
            transform: translateX(-50%);
            animation: bounce 2s infinite;
        }

        .scroll-indicator span {
            font-size: 2rem;
            color: white;
        }

        /* Секции */
        .section-title {
            text-align: center;
            font-size: 2.5rem;
            font-weight: 600;
            color: var(--text-dark);
            margin-bottom: 3rem;
            position: relative;
        }

        .section-title::after {
            content: '';
            position: absolute;
            bottom: -10px;
            left: 50%;
            transform: translateX(-50%);
            width: 60px;
            height: 3px;
            background: var(--primary-color);
        }

        .about-section {
            padding: 100px 0;
            background: var(--white);
        }

        .about-content {
            max-width: 800px;
            margin: 0 auto;
            text-align: center;
        }

        .about-text p {
            font-size: 1.1rem;
            line-height: 1.8;
            color: var(--text-light);
            margin-bottom: 1.5rem;
        }

        .portfolio-section {
            padding: 100px 0;
        }

        .blueprint-section {
            background: var(--white);
        }

        /* Галерея */
        .gallery {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 2rem;
            margin-top: 2rem;
        }

        .portfolio-item {
            background: var(--white);
            border-radius: 15px;
            overflow: hidden;
            box-shadow: var(--shadow);
            transition: all 0.3s ease;
            opacity: 0;
            transform: translateY(30px);
        }

        .portfolio-item:hover {
            transform: translateY(-5px);
            box-shadow: var(--shadow-hover);
        }

        .image-container {
            position: relative;
            overflow: hidden;
            height: 250px;
        }

        .image-container img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.3s ease;
        }

        .portfolio-item:hover .image-container img {
            transform: scale(1.05);
        }

        .pdf-overlay {
            position: absolute;
            top: 1rem;
            right: 1rem;
            background: var(--primary-color);
            color: white;
            padding: 0.5rem 1rem;
            border-radius: 20px;
            font-size: 0.8rem;
            font-weight: 600;
        }

        .portfolio-info {
            padding: 1.5rem;
        }

        .portfolio-info h3 {
            font-size: 1.2rem;
            font-weight: 600;
            color: var(--text-dark);
            margin-bottom: 1rem;
        }

        .download-btn {
            display: inline-block;
            background: var(--primary-color);
            color: white;
            padding: 0.5rem 1rem;
            border-radius: 5px;
            text-decoration: none;
            font-weight: 500;
            transition: background 0.3s ease;
        }

        .download-btn:hover {
            background: var(--secondary-color);
        }

        /* Футер */
        .footer {
            background: linear-gradient(135deg, var(--text-dark) 0%, var(--primary-color) 100%);
            color: white;
            padding: 80px 0;
            text-align: center;
        }

        .contact-info {
            max-width: 500px;
            margin: 0 auto;
        }

        .contact-item {
            margin-bottom: 1.5rem;
            font-size: 1.1rem;
        }

        .contact-item strong {
            font-size: 1.3rem;
            display: block;
            margin-bottom: 1rem;
        }

        .contact-icon {
            margin-right: 0.5rem;
        }

        /* Анимации */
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

        @keyframes bounce {
            0%, 20%, 50%, 80%, 100% {
                transform: translateY(0) translateX(-50%);
            }
            40% {
                transform: translateY(-10px) translateX(-50%);
            }
            60% {
                transform: translateY(-5px) translateX(-50%);
            }
        }

        /* Адаптивность */
        @media (max-width: 768px) {
            .nav-menu {
                display: none;
            }
            
            .hero-title {
                font-size: 2.5rem;
            }
            
            .hero-subtitle {
                font-size: 1.2rem;
            }
            
            .gallery {
                grid-template-columns: 1fr;
            }
            
            .section-title {
                font-size: 2rem;
            }
        }

        @media (max-width: 480px) {
            .container {
                padding: 0 15px;
            }
            
            .hero-title {
                font-size: 2rem;
            }
            
            .portfolio-info {
                padding: 1rem;
            }
        }
    </style>
</head>
<body>
    <nav class="navbar">
        <div class="nav-container">
            <div class="nav-logo">МН</div>
            <ul class="nav-menu">
                <li><a href="#about">Обо мне</a></li>
                <li><a href="#renders">Рендеры</a></li>
                <li><a href="#blueprints">Чертежи</a></li>
                <li><a href="#contacts">Контакты</a></li>
            </ul>
        </div>
    </nav>

    <header class="hero">
        <div class="hero-content">
            <h1 class="hero-title">Мирослава Нечёсова</h1>
            <p class="hero-subtitle">Ландшафтный дизайнер</p>
            <p class="hero-description">Создаю гармоничные пространства, где природа встречается с архитектурой</p>
        </div>
        <div class="scroll-indicator">
            <span>↓</span>
        </div>
    </header>

    <section id="about" class="about-section">
        <div class="container">
            <h2 class="section-title">Обо мне</h2>
            <div class="about-content">
                <div class="about-text">
                    <p><strong>Мирослава Нечёсова</strong> — ландшафтный дизайнер.</p>
                    <p>Специализируюсь на полном цикле проектирования: от концепции до рабочих чертежей и сметной документации. Владею программами NanoCAD, SketchUp, Lumion для создания фотореалистичных 3D-визуализаций и точных чертежей.</p>
                    <p>Закончила Академию управления городской средой, градостроительства и печати, по специальности "Садово-парковое и ландшафтное строительство", дополняю свой багаж знаний на заочной форме обучения в Лесотехническом университете на направлении "Ландшафтная архитектура"</p>
                </div>
            </div>
        </div>
    </section>

    <section id="renders" class="portfolio-section">
        <div class="container">
            <h2 class="section-title">3D-Визуализации</h2>
            <div class="gallery">
                <div class="portfolio-item">
                    <div class="image-container">
                        <img src="images/render1.jpg.jpg" alt="Рендер входной группы детской площадки" loading="lazy">
                    </div>
                    <div class="portfolio-info">
                        <h3>Входная группа детской площадки</h3>
                    </div>
                </div>
                
                <div class="portfolio-item">
                    <div class="image-container">
                        <img src="images/render2.jpg.jpg" alt="Рендер велопарковки" loading="lazy">
                    </div>
                    <div class="portfolio-info">
                        <h3>Велопарковка</h3>
                    </div>
                </div>
                
                <div class="portfolio-item">
                    <div class="image-container">
                        <img src="images/render3.jpg.jpg" alt="Рендер детского оборудования" loading="lazy">
                    </div>
                    <div class="portfolio-info">
                        <h3>Детское игровое оборудование</h3>
                    </div>
                </div>
                
                <div class="portfolio-item">
                    <div class="image-container">
                        <img src="images/render4.jpg.jpg" alt="Рендер зоны бассейна" loading="lazy">
                    </div>
                    <div class="portfolio-info">
                        <h3>Зона бассейна</h3>
                    </div>
                </div>
                
                <div class="portfolio-item">
                    <div class="image-container">
                        <img src="images/render5.jpg.jpg" alt="Рендер вид на сад" loading="lazy">
                    </div>
                    <div class="portfolio-info">
                        <h3>Вид на сад</h3>
                    </div>
                </div>
                
                            
                <div class="portfolio-item">
                    <div class="image-container">
                        <img src="images/render7.jpg.jpg" alt="Рендер сквера" loading="lazy">
                    </div>
                    <div class="portfolio-info">
                        <h3>Городской сквер</h3>
                    </div>
                </div>
                
                <div class="portfolio-item">
                    <div class="image-container">
                        <img src="images/render8.jpg.png" alt="Рендер входной группы частной усадьбы" loading="lazy">
                    </div>
                    <div class="portfolio-info">
                        <h3>Входная группа частной усадьбы</h3>
                    </div>
                </div>
                
                <div class="portfolio-item">
                    <div class="image-container">
                        <img src="images/render9.jpg.png" alt="Рендер зоны кострища" loading="lazy">
                    </div>
                    <div class="portfolio-info">
                        <h3>Зона кострища</h3>
                    </div>
                </div>
                
                <div class="portfolio-item">
                    <div class="image-container">
                        <img src="images/render10.jpg.jpg" alt="Рендер групповой посадки многолетних растений" loading="lazy">
                    </div>
                    <div class="portfolio-info">
                        <h3>Групповая посадка многолетников</h3>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section id="blueprints" class="portfolio-section blueprint-section">
        <div class="container">
            <h2 class="section-title">Рабочие чертежи</h2>
            <div class="gallery">
                <div class="portfolio-item">
                    <div class="image-container">
                        <a href="images/blueprint1.pdf.pdf" target="_blank">
                            <img src="images/blueprint_preview1.jpg.png" alt="Генплан проекта озеленения" loading="lazy">
                            <div class="pdf-overlay">PDF</div>
                        </a>
                    </div>
                    <div class="portfolio-info">
                        <h3>Генплан озеленения территории двора</h3>
                        <a href="images/blueprint1.pdf.pdf" download class="download-btn">Скачать PDF</a>
                    </div>
                </div>
                
                <div class="portfolio-item">
                    <div class="image-container">
                        <a href="images/blueprint2.pdf.pdf" target="_blank">
                            <img src="images/blueprint_preview2.jpg.png" alt="Дендроплан" loading="lazy">
                            <div class="pdf-overlay">PDF</div>
                        </a>
                    </div>
                    <div class="portfolio-info">
                        <h3>Дендроплан</h3>
                        <a href="images/blueprint2.pdf.pdf" download class="download-btn">Скачать PDF</a>
                    </div>
                </div>
                
                <div class="portfolio-item">
                    <div class="image-container">
                        <a href="images/blueprint3.pdf.pdf" target="_blank">
                            <img src="images/blueprint_preview3.jpg.png" alt="Посадочный чертёж" loading="lazy">
                            <div class="pdf-overlay">PDF</div>
                        </a>
                    </div>
                    <div class="portfolio-info">
                        <h3>Посадочный и разбивочный чертёж</h3>
                        <a href="images/blueprint3.pdf.pdf" download class="download-btn">Скачать PDF</a>
                    </div>
                </div>
                
                <div class="portfolio-item">
                    <div class="image-container">
                        <a href="images/blueprint4.pdf.pdf" target="_blank">
                            <img src="images/blueprint_preview4.jpg.png" alt="Чертеж водоёма" loading="lazy">
                            <div class="pdf-overlay">PDF</div>
                        </a>
                    </div>
                    <div class="portfolio-info">
                        <h3>Чертеж водоёма</h3>
                        <a href="images/blueprint4.pdf.pdf" download class="download-btn">Скачать PDF</a>
                    </div>
                </div>
                
                <div class="portfolio-item">
                    <div class="image-container">
                        <a href="images/blueprint5.pdf.pdf" target="_blank">
                            <img src="images/blueprint_preview5.jpg.png" alt="Чертёж малого сада" loading="lazy">
                            <div class="pdf-overlay">PDF</div>
                        </a>
                    </div>
                    <div class="portfolio-info">
                        <h3>Малый сад частной усадьбы</h3>
                        <a href="images/blueprint5.pdf.pdf" download class="download-btn">Скачать PDF</a>
                    </div>
                </div>
                
                                
                <div class="portfolio-item">
                    <div class="image-container">
                        <a href="images/blueprint7.pdf.pdf" target="_blank">
                            <img src="images/blueprint_preview7.jpg.png" alt="Генплан территории" loading="lazy">
                            <div class="pdf-overlay">PDF</div>
                        </a>
                    </div>
                    <div class="portfolio-info">
                        <h3>Генплан территории усадьбы</h3>
                        <a href="images/blueprint7.pdf.pdf" download class="download-btn">Скачать PDF</a>
                    </div>
                </div>
                
                <div class="portfolio-item">
                    <div class="image-container">
                        <a href="images/blueprint8.pdf.pdf" target="_blank">
                            <img src="images/blueprint_preview8.jpg.png" alt="Чертеж вертикальной планировки" loading="lazy">
                            <div class="pdf-overlay">PDF</div>
                        </a>
                    </div>
                    <div class="portfolio-info">
                        <h3>Вертикальная планировка</h3>
                        <a href="images/blueprint8.pdf.pdf" download class="download-btn">Скачать PDF</a>
                    </div>
                </div>
                
                <div class="portfolio-item">
                    <div class="image-container">
                        <a href="images/blueprint9.pdf.pdf" target="_blank">
                            <img src="images/blueprint_preview9.jpg.png" alt="План котлованов" loading="lazy">
                            <div class="pdf-overlay">PDF</div>
                        </a>
                    </div>
                    <div class="portfolio-info">
                        <h3>План котлованов</h3>
                        <a href="images/blueprint9.pdf.pdf" download class="download-btn">Скачать PDF</a>
                    </div>
                </div>
                
                <div class="portfolio-item">
                    <div class="image-container">
                        <a href="images/blueprint10.pdf.pdf" target="_blank">
                            <img src="images/blueprint_preview10.jpg.png" alt="Дендроплан" loading="lazy">
                            <div class="pdf-overlay">PDF</div>
                        </a>
                    </div>
                    <div class="portfolio-info">
                        <h3>Дендроплан</h3>
                        <a href="images/blueprint10.pdf.pdf" download class="download-btn">Скачать PDF</a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <footer id="contacts" class="footer">
        <div class="container">
            <h2 class="section-title">Контакты</h2>
            <div class="contact-info">
                <div class="contact-item">
                    <strong>Мирослава Нечёсова</strong>
                </div>
                <div class="contact-item">
                    <span class="contact-icon">📞</span>
                    <span>+7 (981) 960-03-44</span>
                </div>
                <div class="contact-item">
                    <span class="contact-icon">✉️</span>
                    <span>uuunic335@gmail.com</span>
                </div>
                <div class="contact-item">
                    <span class="contact-icon">📍</span>
                    <span>Санкт-Петербург</span>
                </div>
            </div>
        </div>
    </footer>

    <script>
        // Плавная прокрутка для навигации
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
            });
        });

        // Анимация появления элементов при скролле
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.style.opacity = '1';
                    entry.target.style.transform = 'translateY(0)';
                }
            });
        }, observerOptions);

        // Наблюдаем за элементами портфолио
        document.querySelectorAll('.portfolio-item').forEach(item => {
            item.style.opacity = '0';
            item.style.transform = 'translateY(30px)';
            item.style.transition = 'opacity 0.6s ease, transform 0.6s ease';
            observer.observe(item);
        });
    </script>
</body>
</html>
