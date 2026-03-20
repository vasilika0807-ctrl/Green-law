<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>Зелёное право | Защити свои экологические права</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: #2c3e2f;
            background-color: #f9fdf7;
        }

        /* Цветовая схема */
        :root {
            --primary: #2e7d32;
            --primary-dark: #1b5e20;
            --primary-light: #81c784;
            --secondary: #ffb74d;
            --text-dark: #1e2a1e;
            --text-light: #4a5b4a;
            --bg-light: #ffffff;
            --bg-offwhite: #f5f9f2;
            --gray: #e8f0e5;
        }

        /* Навигация */
        nav {
            background: var(--bg-light);
            box-shadow: 0 2px 15px rgba(0,0,0,0.05);
            position: sticky;
            top: 0;
            z-index: 100;
            padding: 1rem 5%;
        }

        .nav-container {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
        }

        .logo {
            font-size: 1.6rem;
            font-weight: bold;
            color: var(--primary);
            text-decoration: none;
        }

        .logo span {
            color: var(--secondary);
        }

        .nav-links {
            display: flex;
            gap: 2rem;
            flex-wrap: wrap;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--text-dark);
            font-weight: 500;
            transition: color 0.3s;
        }

        .nav-links a:hover {
            color: var(--primary);
        }

        /* Бургер-меню для мобильных */
        .menu-toggle {
            display: none;
            font-size: 1.8rem;
            cursor: pointer;
            color: var(--primary);
        }

        /* Секции */
        section {
            padding: 4rem 5%;
            max-width: 1200px;
            margin: 0 auto;
        }

        .hero {
            text-align: center;
            padding: 5rem 5%;
            background: linear-gradient(135deg, var(--bg-offwhite) 0%, var(--gray) 100%);
            border-radius: 0 0 30px 30px;
            margin-bottom: 2rem;
        }

        .hero h1 {
            font-size: 2.8rem;
            color: var(--primary-dark);
            margin-bottom: 1rem;
        }

        .hero p {
            font-size: 1.2rem;
            color: var(--text-light);
            max-width: 700px;
            margin: 0 auto 2rem;
        }

        .btn-group {
            display: flex;
            gap: 1rem;
            justify-content: center;
            flex-wrap: wrap;
        }

        .btn {
            padding: 0.8rem 1.8rem;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            transition: transform 0.2s, box-shadow 0.2s;
            display: inline-block;
        }

        .btn-primary {
            background: var(--primary);
            color: white;
            border: none;
        }

        .btn-primary:hover {
            background: var(--primary-dark);
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(46,125,50,0.3);
        }

        .btn-outline {
            border: 2px solid var(--primary);
            color: var(--primary);
            background: transparent;
        }

        .btn-outline:hover {
            background: var(--primary);
            color: white;
        }

        /* Карточки */
        .section-title {
            text-align: center;
            font-size: 2rem;
            margin-bottom: 2.5rem;
            color: var(--primary-dark);
        }

        .cards {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
        }

        .card {
            background: var(--bg-light);
            padding: 1.8rem;
            border-radius: 20px;
            box-shadow: 0 5px 20px rgba(0,0,0,0.05);
            transition: transform 0.3s;
            border: 1px solid var(--gray);
        }

        .card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
        }

        .card h3 {
            color: var(--primary);
            margin-bottom: 1rem;
            font-size: 1.4rem;
        }

        /* Аккордеон для базы знаний */
        .accordion-item {
            background: var(--bg-light);
            margin-bottom: 1rem;
            border-radius: 12px;
            border: 1px solid var(--gray);
            overflow: hidden;
        }

        .accordion-title {
            background: var(--bg-offwhite);
            padding: 1rem 1.5rem;
            cursor: pointer;
            font-weight: 600;
            font-size: 1.1rem;
            color: var(--primary-dark);
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .accordion-title:hover {
            background: var(--gray);
        }

        .accordion-content {
            padding: 0 1.5rem;
            max-height: 0;
            overflow: hidden;
            transition: max-height 0.3s ease;
            background: white;
        }

        .accordion-content.show {
            padding: 1rem 1.5rem;
            max-height: 500px;
        }

        /* Таблица для шаблонов */
        .templates-list {
            display: flex;
            flex-direction: column;
            gap: 1rem;
        }

        .template-item {
            background: var(--bg-light);
            border-left: 5px solid var(--primary);
            padding: 1.2rem;
            border-radius: 12px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 1rem;
            box-shadow: 0 2px 5px rgba(0,0,0,0.05);
        }

        .template-info h4 {
            margin-bottom: 0.3rem;
            color: var(--primary-dark);
        }

        .download-btn {
            background: var(--primary);
            color: white;
            padding: 0.5rem 1.2rem;
            border-radius: 30px;
            text-decoration: none;
            font-size: 0.9rem;
            transition: 0.2s;
        }

        .download-btn:hover {
            background: var(--primary-dark);
        }

        /* Карта (имитация) */
        .map-placeholder {
            background: var(--gray);
            border-radius: 20px;
            padding: 2rem;
            text-align: center;
            margin-top: 1rem;
        }

        .map-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 1rem;
            margin-top: 1.5rem;
        }

        .case-card {
            background: white;
            padding: 1rem;
            border-radius: 12px;
            border-left: 4px solid var(--secondary);
            text-align: left;
        }

        /* Футер */
        footer {
            background: var(--primary-dark);
            color: white;
            text-align: center;
            padding: 2rem;
            margin-top: 3rem;
        }

        footer a {
            color: var(--secondary);
            text-decoration: none;
        }

        /* Адаптив */
        @media (max-width: 768px) {
            .menu-toggle {
                display: block;
            }
            .nav-links {
                display: none;
                width: 100%;
                flex-direction: column;
                align-items: center;
                gap: 1rem;
                margin-top: 1rem;
            }
            .nav-links.active {
                display: flex;
            }
            .hero h1 {
                font-size: 2rem;
            }
            .section-title {
                font-size: 1.6rem;
            }
        }
    </style>
</head>
<body>

<nav>
    <div class="nav-container">
        <a href="#" class="logo">Зелёное <span>Право</span></a>
        <div class="menu-toggle" onclick="toggleMenu()">☰</div>
        <div class="nav-links" id="navLinks">
            <a href="#home">Главная</a>
            <a href="#knowledge">База знаний</a>
            <a href="#templates">Шаблоны</a>
            <a href="#map">Карта решений</a>
            <a href="#about">О проекте</a>
        </div>
    </div>
</nav>

<main>
    <!-- Главный экран -->
    <section id="home" class="hero">
        <h1>Твоя экологическая защита</h1>
        <p>Право на чистый воздух, воду и природу есть у каждого. Мы даём инструменты, чтобы его отстоять.</p>
        <div class="btn-group">
            <a href="#knowledge" class="btn btn-primary">Как защитить права?</a>
            <a href="#templates" class="btn btn-outline">Скачать шаблон</a>
        </div>
        <div style="margin-top: 2rem; font-size: 0.9rem; color: var(--text-light);">
            📊 Наше исследование: из 127 опрошенных только 11% знают, как защитить экоправа
        </div>
    </section>

    <!-- База знаний (аккордеон) -->
    <section id="knowledge">
        <h2 class="section-title">📚 Что делать, если...</h2>
        <div class="accordion">
            <div class="accordion-item">
                <div class="accordion-title" onclick="toggleAccordion(this)">🏭 Рядом свалка / мусорный полигон</div>
                <div class="accordion-content">
                    <p><strong>1. Зафиксируйте нарушение:</strong> фото, видео, координаты (можно через приложение).</p>
                    <p><strong>2. Определите орган:</strong> если свалка в городе — администрация, если незаконная — Росприроднадзор или прокуратура.</p>
                    <p><strong>3. Направьте жалобу:</strong> используйте наш шаблон (раздел "Шаблоны"). Обязательно сохраните копию с отметкой о принятии.</p>
                    <p><strong>4. Срок ответа:</strong> 30 дней. Если ответа нет — обращайтесь в суд.</p>
                </div>
            </div>
            <div class="accordion-item">
                <div class="accordion-title" onclick="toggleAccordion(this)">🌫️ Завод дымит / загрязняет воздух</div>
                <div class="accordion-content">
                    <p><strong>1. Соберите доказательства:</strong> дата, время, запах, фото/видео, можно сделать замеры.</p>
                    <p><strong>2. Куда писать:</strong> Роспотребнадзор, прокуратура, Минприроды региона.</p>
                    <p><strong>3. Ссылка на закон:</strong> Федеральный закон «Об охране атмосферного воздуха».</p>
                    <p><strong>4. Дополнительно:</strong> можно требовать проведения проверки и выдачи предписания.</p>
                </div>
            </div>
            <div class="accordion-item">
                <div class="accordion-title" onclick="toggleAccordion(this)">🌲 Вырубка леса без разрешения</div>
                <div class="accordion-content">
                    <p><strong>1. Определите статус земли:</strong> лесной фонд, городской лес, особо охраняемая территория.</p>
                    <p><strong>2. Органы:</strong> лесничество, Росприроднадзор, прокуратура.</p>
                    <p><strong>3. Документы:</strong> жалоба с указанием координат, фото, номера участка (можно узнать на публичной кадастровой карте).</p>
                </div>
            </div>
            <div class="accordion-item">
                <div class="accordion-title" onclick="toggleAccordion(this)">💧 Грязная вода из крана</div>
                <div class="accordion-content">
                    <p><strong>1. Обратитесь в управляющую компанию или Роспотребнадзор.</strong></p>
                    <p><strong>2. Требуйте отбора проб воды за ваш счёт или за счёт нарушителя.</strong></p>
                    <p><strong>3. При превышении норм — иск о перерасчёте и возмещении вреда.</strong></p>
                </div>
            </div>
        </div>
    </section>

    <!-- Шаблоны документов -->
    <section id="templates">
        <h2 class="section-title">📄 Готовые шаблоны</h2>
        <div class="templates-list">
            <div class="template-item">
                <div class="template-info">
                    <h4>Жалоба в Роспотребнадзор (свалка/загрязнение воздуха)</h4>
                    <p>Заполните данные, укажите адрес нарушения, приложите фото. Скачайте и направьте через сайт ведомства или почтой.</p>
                </div>
                <a href="#" class="download-btn" onclick="alert('Шаблон: Жалоба в Роспотребнадзор. В реальной версии файл будет скачиваться.')">📎 Скачать (DOCX)</a>
            </div>
            <div class="template-item">
                <div class="template-info">
                    <h4>Заявление в прокуратуру (общий образец)</h4>
                    <p>Подойдёт для любых экологических нарушений. Прокуратура обязана провести проверку.</p>
                </div>
                <a href="#" class="download-btn" onclick="alert('Шаблон: Заявление в прокуратуру. Вставьте свои данные.')">📎 Скачать (DOCX)</a>
            </div>
            <div class="template-item">
                <div class="template-info">
                    <h4>Исковое заявление о возмещении экологического вреда</h4>
                    <p>Для суда. Требуйте компенсацию морального вреда и ущерба здоровью/имуществу.</p>
                </div>
                <a href="#" class="download-btn" onclick="alert('Шаблон: Исковое заявление. Требуется консультация юриста.')">📎 Скачать (DOCX)</a>
            </div>
            <div class="template-item">
                <div class="template-info">
                    <h4>Шпаргалка: куда обращаться по типу проблемы</h4>
                    <p>Таблица с контактами и инстанциями: Роспотребнадзор, Росприроднадзор, администрация, суд.</p>
                </div>
                <a href="#" class="download-btn" onclick="alert('Шпаргалка: Роспотребнадзор — воздух/вода/отходы, Росприроднадзор — земля/лес/недра, прокуратура — общий надзор, суд — иск.')">📎 Скачать (PDF)</a>
            </div>
        </div>
        <p style="margin-top: 1.5rem; font-size: 0.9rem; text-align: center;">📌 Шаблоны адаптированы под законодательство РФ. Перед отправкой проверьте актуальность адресата.</p>
    </section>

    <!-- Карта решений -->
    <section id="map">
        <h2 class="section-title">🌍 Карта успешных решений</h2>
        <div class="map-placeholder">
            <p style="margin-bottom: 1rem;">🗺️ Интерактивная карта (в разработке). Уже собраны примеры из разных регионов:</p>
            <div class="map-grid">
                <div class="case-card">
                    <strong>📍 Красноярск, 2024</strong>
                    <p>Жители добились остановки завода, выбрасывающего бензопирен. Жалоба в Роспотребнадзор + коллективный иск.</p>
                </div>
                <div class="case-card">
                    <strong>📍 Московская область, 2023</strong>
                    <p>Незаконный карьер закрыт после обращений в прокуратуру и публикаций в СМИ.</p>
                </div>
                <div class="case-card">
                    <strong>📍 Швеция, 2022</strong>
                    <p>Общественный экологический аудит помог добиться санации загрязнённого озера.</p>
                </div>
                <div class="case-card">
                    <strong>📍 Германия, 2023</strong>
                    <p>Граждане через суд запретили строительство угольной станции рядом с жилыми кварталами.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- О проекте -->
    <section id="about">
        <h2 class="section-title">🌱 О проекте «Зелёное право»</h2>
        <div class="cards">
            <div class="card">
                <h3>🎯 Наша цель</h3>
                <p>Сделать экологическое право понятным и доступным для каждого. Мы хотим, чтобы люди не терпели свалки и выбросы, а знали, как их остановить.</p>
            </div>
            <div class="card">
                <h3>📊 Что мы выяснили</h3>
                <p>Опрос 127 человек показал: <strong>68%</strong> сталкиваются с экологическими нарушениями, но только <strong>11%</strong> предпринимают действия. Главная причина — незнание, куда обращаться и как составлять документы.</p>
            </div>
            <div class="card">
                <h3>🌎 Сравнение с другими странами</h3>
                <p>В Европе и США действуют единые порталы с шаблонами жалоб, горячие линии и экологические суды. В России такая система только формируется — и мы хотим стать её частью.</p>
            </div>
            <div class="card">
                <h3>🚀 Дальнейшее развитие</h3>
                <p>Планируем добавить интерактивную карту нарушений, личные кабинеты, базу судебных решений и интеграцию с государственными сервисами. Проект открыт для волонтёров и партнёров.</p>
            </div>
        </div>
        <div style="text-align: center; margin-top: 2rem;">
            <p>🔗 Сайт создан в рамках научно-исследовательской работы Давыдовой Василисы, Академическая гимназия №56, Санкт-Петербург.</p>
            <p>✉️ По вопросам сотрудничества: <a href="mailto:greenlaw@example.com" style="color: var(--primary);">greenlaw@example.com</a></p>
        </div>
    </section>
</main>

<footer>
