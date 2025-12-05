<!DOCTYPE html>
<html lang="kk">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Ж. Аймауытов атындағы жалпы орта білім беру мектебі</title>
  <meta name="description" content="Ж. Аймауытов атындағы жалпы орта білім беру мектебі — ресми сайт. Жаңалықтар, қабылдау, оқу процесі, байланыс." />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap" rel="stylesheet">
  <style>
    :root{
      --primary:#0b4aa0;
      --accent:#0563c1;
      --muted:#6b7280;
      --bg:#f7f9fc;
      --card:#ffffff;
      --maxw:1100px;
      --radius:12px;
    }
    *{box-sizing:border-box}
    body{
      font-family:Inter,system-ui,Segoe UI,Arial;
      margin:0;
      background:var(--bg);
      color:#0b2540;
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
      line-height:1.45;
    }
    a{color:var(--primary);text-decoration:none}
    header.top{
      background:linear-gradient(90deg,var(--primary),var(--accent));
      color:white;padding:18px 16px;
      position:sticky;top:0;z-index:30;
      box-shadow:0 2px 8px rgba(6,30,54,0.12);
    }
    .top .wrap{max-width:var(--maxw);margin:0 auto;display:flex;gap:12px;align-items:center;justify-content:space-between}
    .brand{display:flex;gap:12px;align-items:center}
    .brand .logo{
      width:54px;height:54px;border-radius:8px;background:white;color:var(--primary);
      display:flex;align-items:center;justify-content:center;font-weight:700;font-size:18px;
      box-shadow:0 2px 6px rgba(0,0,0,0.08)
    }
    nav.main{display:flex;gap:12px;align-items:center}
    nav.main a{color:white;padding:8px 10px;border-radius:8px;font-weight:600}
    nav.main a:hover{background:rgba(255,255,255,0.08)}
    /* hero */
    .hero{
      max-width:var(--maxw);margin:22px auto;padding:22px;background:linear-gradient(180deg,rgba(255,255,255,0.9),rgba(255,255,255,0.7));
      border-radius:var(--radius);display:grid;grid-template-columns:1fr 340px;gap:18px;align-items:center;
      box-shadow:0 8px 30px rgba(18,42,82,0.06)
    }
    .hero .intro h1{margin:0 0 8px;font-size:22px;color:var(--primary)}
    .hero .intro p{margin:0;color:var(--muted)}
    .quick-links{display:flex;flex-direction:column;gap:10px}
    .quick-links a{background:var(--card);padding:12px;border-radius:10px;text-align:center;font-weight:600;box-shadow:0 3px 10px rgba(8,34,76,0.06)}
    /* slider (news) */
    .slider{position:relative;border-radius:10px;overflow:hidden;background:#002b5c;color:white;height:170px;padding:16px;display:flex;flex-direction:column;justify-content:center}
    .slider .slides{display:flex;transition:transform .45s ease}
    .slide{min-width:100%;padding:10px}
    .slider .dots{position:absolute;left:12px;bottom:12px;display:flex;gap:6px}
    .dot{width:10px;height:10px;border-radius:50%;background:rgba(255,255,255,0.45);cursor:pointer}
    .dot.active{background:white}
    /* sections */
    .container{max-width:var(--maxw);margin:20px auto;padding:8px}
    section.card{background:var(--card);padding:18px;border-radius:12px;margin-bottom:14px;box-shadow:0 6px 20px rgba(22,42,80,0.04)}
    section.card h2{margin-top:0;color:var(--primary);font-size:18px}
    .grid-3{display:grid;grid-template-columns:repeat(3,1fr);gap:14px}
    .grid-2{display:grid;grid-template-columns:1fr 1fr;gap:12px}
    ul.simple{padding-left:18px;color:var(--muted)}
    /* teachers/admin table */
    table{width:100%;border-collapse:collapse}
    table th,table td{padding:8px;border-bottom:1px solid #eef2f6;text-align:left}
    table th{background:#f4f7fb;color:var(--muted);font-weight:600}
    /* gallery */
    .gallery{display:grid;grid-template-columns:repeat(4,1fr);gap:8px}
    .gallery img{width:100%;height:110px;object-fit:cover;border-radius:8px;cursor:pointer}
    /* forms */
    form.row{display:grid;grid-template-columns:1fr 1fr;gap:10px}
    input[type="text"],input[type="email"],select,textarea{width:100%;padding:10px;border-radius:8px;border:1px solid #e4e7ee}
    button.btn{background:var(--primary);color:white;padding:10px 14px;border-radius:8px;border:0;font-weight:700;cursor:pointer}
    /* footer */
    footer{max-width:var(--maxw);margin:22px auto;padding:18px;color:var(--muted);text-align:center;font-size:14px}
    /* responsive */
    @media (max-width:980px){
      .hero{grid-template-columns:1fr}
      .grid-3{grid-template-columns:repeat(2,1fr)}
      .gallery{grid-template-columns:repeat(3,1fr)}
      nav.main{display:none}
    }
    @media (max-width:640px){
      .grid-3{grid-template-columns:1fr}
      .gallery{grid-template-columns:repeat(2,1fr)}
      form.row{grid-template-columns:1fr}
      header.top .wrap{gap:8px}
    }
    /* small utilities */
    .muted{color:var(--muted)}
    .badge{display:inline-block;padding:6px 8px;border-radius:8px;background:#eef6ff;color:var(--accent);font-weight:600}
    .small{font-size:13px}
    .center{text-align:center}
    .link-row{display:flex;gap:12px;flex-wrap:wrap}
    /* modal image */
    .modal{position:fixed;inset:0;background:rgba(3,12,30,0.6);display:none;align-items:center;justify-content:center;z-index:80}
    .modal .imgwrap{max-width:90%;max-height:90%}
    .modal img{width:100%;height:auto;border-radius:8px}
    .calendar-list{display:flex;gap:8px;flex-wrap:wrap}
    .calendar-item{background:#fff;padding:8px;border-radius:8px;box-shadow:0 4px 12px rgba(5,50,100,0.04)}
  </style>
</head>
<body>

<header class="top" id="top">
  <div class="wrap">
    <div class="brand">
      <div class="logo" aria-hidden="true">ЖА</div>
      <div>
        <div style="font-weight:700">Ж. Аймауытов атындағы жалпы орта білім беру мектебі</div>
        <div class="small muted">Білім — болашақтың кілті</div>
      </div>
    </div>

    <nav class="main" aria-label="Негізгі мәзір">
      <a href="#home">Басты бет</a>
      <a href="#about">Мектеп туралы</a>
      <a href="#students">Оқушыларға</a>
      <a href="#parents">Ата-аналар</a>
      <a href="#teachers">Мұғалімдер</a>
      <a href="#news">Жаңалықтар</a>
      <a href="#admissions">Қабылдау</a>
      <a href="#contacts">Байланыс</a>
    </nav>
  </div>
</header>

<!-- HERO -->
<main id="home" class="hero" role="main" aria-labelledby="hero-title">
  <div class="intro">
    <h1 id="hero-title">Ж. Аймауытов атындағы жалпы орта білім беру мектебі</h1>
    <p>Сапалы білім, шығармашылыққа кең мүмкіндіктер — оқушыларымыздың табысты болашағы үшін.</p>

    <div style="margin-top:14px" class="link-row">
      <a class="badge" href="#school-calendar">Күнтізбе</a>
      <a class="badge" href="#admissions">Қабылдау</a>
      <a class="badge" href="#contacts">Байланыс</a>
    </div>
  </div>

  <aside>
    <!-- NEWS SLIDER -->
    <div class="slider" aria-live="polite" aria-atomic="true">
      <div class="slides" id="slides">
        <div class="slide">
          <strong>Республикалық олимпиада: оқушымыз І орын алды</strong>
          <div class="small muted">12 қараша 2025 — Математика пәні</div>
        </div>
        <div class="slide">
          <strong>«Жас талант» байқауы — мектеп жеңімпаздары</strong>
          <div class="small muted">28 қазан 2025 — Әдебиет, музыка</div>
        </div>
        <div class="slide">
          <strong>Жаңа кітапхана және IT кабинеті ашылды</strong>
          <div class="small muted">03 қыркүйек 2025</div>
        </div>
      </div>
      <div class="dots" id="dots"></div>
    </div>

    <!-- Quick links -->
    <div style="margin-top:12px" class="quick-links">
      <a href="#school-calendar">Мектеп күнтізбесі</a>
      <a href="#admissions">Онлайн өтініш беру</a>
      <a href="#contacts">Кері байланыс</a>
    </div>
  </aside>
</main>

<div class="container">

  <!-- 1. Мектеп туралы -->
  <section id="about" class="card" aria-labelledby="about-title">
    <h2 id="about-title">Мектеп туралы</h2>

    <div class="grid-2">
      <div>
        <h3>Тарихы</h3>
        <p class="muted">Мектеп XIX ғасырдың соңында құрылып, жергілікті қоғамның білім беру орталығына айналды. (Бұл жерде мектептің нақты тарихын толықтырыңыз.)</p>

        <h3 style="margin-top:12px">Миссия</h3>
        <p>Оқушыларға жан-жақты білім, сыни ойлау және азаматтық құндылықтарды тәрбиелеу.</p>

        <h3 style="margin-top:12px">Көру (Vision)</h3>
        <p>Білімді, жауапты және шығармашылық тұлғаларды тәрбиелейтін мектеп болу.</p>
      </div>

      <div>
        <h3>Әкімшілік құрам</h3>
        <table aria-label="Әкімшілік">
          <thead><tr><th>Аты-жөні</th><th>Лауазымы</th></tr></thead>
          <tbody>
            <tr><td>Бекболат Нұрланұлы</td><td>Мектеп директоры</td></tr>
            <tr><td>Амангелді Саша</td><td>Директордың оқу ісі жөніндегі орынбасары</td></tr>
            <tr><td>Жанар Төлегенқызы</td><td>Директордың тәрбие жұмысы жөніндегі орынбасары</td></tr>
          </tbody>
        </table>

        <h3 style="margin-top:12px">Материалдық база</h3>
        <ul class="simple">
          <li>Интерактивті кабинеттер</li>
          <li>Спорт залы, ашық алаң</li>
          <li>Кітапхана, оқушылар компьютер класы</li>
        </ul>
      </div>
    </div>

    <h3 style="margin-top:12px">Ұстаздар құрамы</h3>
    <p class="muted">Біздің педагогтер — жоғары және бірінші санатты, тәжірибелі мамандар.</p>
    <ul class="simple">
      <li>Айжан Мұратқызы — қазақ тілі мен әдебиеті</li>
      <li>Серік Талғатұлы — математика</li>
      <li>Данияр Ержанұлы — информатика</li>
    </ul>

    <h3 style="margin-top:12px">Жетістіктер</h3>
    <ul class="simple">
      <li>Республикалық олимпиадалар жүлдегерлері</li>
      <li>Облыстық шығармашылық байқаулар жеңістері</li>
    </ul>
  </section>

  <!-- 2. Оқушыларға -->
  <section id="students" class="card" aria-labelledby="students-title">
    <h2 id="students-title">Оқушыларға</h2>

    <div class="grid-3">
      <div>
        <h4>Сынып кестесі</h4>
        <p class="muted">Сынып кестесін, ай сайынғы/апталық өзгерістерді мына жерден таба аласыз.</p>
        <!-- Example timetable -->
        <table aria-label="Сынып кестесі">
          <thead><tr><th>Уақыты</th><th>Пән</th></tr></thead>
          <tbody>
            <tr><td>09:00 - 09:45</td><td>1-сынып: Қазақ тілі</td></tr>
            <tr><td>10:00 - 10:45</td><td>1-сынып: Математика</td></tr>
          </tbody>
        </table>
      </div>

      <div>
        <h4>Үйірмелер</h4>
        <ul class="simple">
          <li>Физика-математика үйірмесі</li>
          <li>Музыка және өнер</li>
          <li>Робототехника</li>
        </ul>
      </div>

      <div>
        <h4>Олимпиадалар мен байқаулар</h4>
        <p class="muted">Өткізілетін байқаулар, алдын ала жазылу және нәтижелер бойынша ақпарат.</p>
      </div>
    </div>

    <div style="margin-top:12px" class="grid-2">
      <div>
        <h4>Мектеп формасы</h4>
        <p class="muted">Мектеп формасының ережелері мен стилі — міндетті және мерекелік күндерге арналған үлгілер.</p>
      </div>
      <div>
        <h4>Мектепішілік ережелер</h4>
        <ul class="simple">
          <li>Уақытында келу</li>
          <li>Үй тапсырмасын орындау</li>
          <li>Тәртіп пен құрмет</li>
        </ul>
      </div>
    </div>
  </section>

  <!-- 3. Ата-аналарға -->
  <section id="parents" class="card" aria-labelledby="parents-title">
    <h2 id="parents-title">Ата-аналарға</h2>

    <div class="grid-3">
      <div>
        <h4>Ата-аналар комитеті</h4>
        <p class="muted">Комитеттің құрамымен және жиналыс кестесімен танысыңыз.</p>
      </div>

      <div>
        <h4>Құжаттар тізімі</h4>
        <ul class="simple">
          <li>Туу туралы куәлік (көшірме)</li>
          <li>Медициналық анықтама</li>
          <li>Электрондық өтініш және т.б.</li>
        </ul>
      </div>

      <div>
        <h4>Тамақтану мәзірі</h4>
        <p class="muted">Апталық мәзір: жылдам және толық мәзірді PDF форматында орналастырыңыз.</p>
      </div>
    </div>

    <h4 style="margin-top:12px">Қауіпсіздік ережелері</h4>
    <p class="muted">Мектептің қауіпсіздік шаралары (камералар, алғашқы көмек, эвакуация жоспары) — ата-аналарға ашық.</p>
  </section>

  <!-- 4. Мұғалімдерге -->
  <section id="teachers" class="card" aria-labelledby="teachers-title">
    <h2 id="teachers-title">Мұғалімдерге</h2>

    <div class="grid-2">
      <div>
        <h4>Әдістемелік материалдар</h4>
        <p class="muted">Сабақ жоспарлары, презентациялар, тапсырмалар — мұнда жүктеу сілтемелері қойылады.</p>
      </div>
      <div>
        <h4>ӘБ (әдістемелік бірлестік) парақшалары</h4>
        <p class="muted">Әр пәндік бірлестіктің парақшалары — жоспарлар, жиналыс хаттамалары.</p>
      </div>
    </div>

    <h4 style="margin-top:12px">Пайдалы ресурстар</h4>
    <ul class="simple">
      <li><a href="#" target="_blank">Оқу-әдістемелік портал</a></li>
      <li><a href="#" target="_blank">Электрондық оқу құралдары</a></li>
    </ul>
  </section>

  <!-- 5. Жаңалықтар / Медиа -->
  <section id="news" class="card" aria-labelledby="news-title">
    <h2 id="news-title">Жаңалықтар / Медиа</h2>

    <div class="grid-2">
      <div>
        <h4>Жаңалықтар таспасы</h4>
        <article style="margin-bottom:8px">
          <strong>Облыстық олимпиада нәтижелері</strong>
          <div class="small muted">05.11.2025 — бірнеше оқушымыз жеңіске жетті</div>
          <p class="muted">Толығырақ: <a href="#">материал</a></p>
        </article>
        <article>
          <strong>Спорттық мереке</strong>
          <div class="small muted">22.10.2025 — мектепішілік жарыс</div>
          <p class="muted">Фотогалереяға өту үшін төменге қараңыз.</p>
        </article>
      </div>

      <div>
        <h4>Фото галерея</h4>
        <div class="gallery" id="gallery">
          <!-- TODO: ауыстырыңыз суреттермен -->
          <img src="https://images.unsplash.com/photo-1529070538774-1843cb3265df?w=800&q=60" alt="Фото 1" />
          <img src="https://images.unsplash.com/photo-1523978591478-c753949ff840?w=800&q=60" alt="Фото 2" />
          <img src="https://images.unsplash.com/photo-1532619187600-0b2f1f3a7c3a?w=800&q=60" alt="Фото 3" />
          <img src="https://images.unsplash.com/photo-1555949963-aa79dcee981d?w=800&q=60" alt="Фото 4" />
        </div>

        <h4 style="margin-top:10px">Видео галерея</h4>
        <div>
          <!-- Placeholder video thumbnails -->
          <div style="display:flex;gap:8px;flex-wrap:wrap">
            <a href="#" class="small">▶ Мектептық мереке — 2025</a>
            <a href="#" class="small">▶ Оқушылардың жетістіктері</a>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- 6. Қабылдау -->
  <section id="admissions" class="card" aria-labelledby="admissions-title">
    <h2 id="admissions-title">Қабылдау (Admissions)</h2>

    <div class="grid-2">
      <div>
        <h4>Қажетті құжаттар</h4>
        <ul class="simple">
          <li>Туу туралы куәлік (көшірме)</li>
          <li>Медициналық анықтама</li>
          <li>Фотосурет — 2 дана</li>
        </ul>

        <h4 style="margin-top:8px">Қабылдау ережелері</h4>
        <p class="muted">Қабылдау мерзімі, қажетті критерийлер және комиссия туралы ақпарат осында орналасады.</p>
      </div>

      <div>
        <h4>Онлайн өтініш беру формасы</h4>
        <form id="admission-form" onsubmit="return submitAdmission(event)">
          <div class="row">
            <input type="text" id="app-name" placeholder="Оқушының толық аты" required />
            <input type="text" id="app-parent" placeholder="Ата-анасының/қамқоршының аты" required />
            <input type="email" id="app-email" placeholder="Электрондық пошта" required />
            <input type="text" id="app-phone" placeholder="Телефон (мысалы +7...)" required />
            <select id="app-grade" required>
              <option value="">Қабылданатын сынып</option>
              <option>1 сынып</option>
              <option>2 сынып</option>
              <option>3 сынып</option>
            </select>
            <textarea id="app-note" placeholder="Қосымша ақпарат (медициналық ескертпелер және т.б.)" rows="3"></textarea>
          </div>
          <div style="margin-top:8px">
            <button class="btn" type="submit">Өтініш жіберу</button>
            <span id="admission-msg" class="small muted" style="margin-left:8px"></span>
          </div>
        </form>
      </div>
    </div>
  </section>

  <!-- 7. Оқу процесі -->
  <section id="learning" class="card" aria-labelledby="learning-title">
    <h2 id="learning-title">Оқу процесі</h2>

    <div class="grid-3">
      <div>
        <h4>Оқу жоспары</h4>
        <p class="muted">Жылдық оқу жоспарлары, пәндер бойынша бағдарламалар — жүктеу (PDF) сілтемесі.</p>
      </div>

      <div>
        <h4>Бағдарламалар</h4>
        <ul class="simple">
          <li>Бастауыш</li>
          <li>Орта мектебі</li>
          <li>Профиль бағыттары</li>
        </ul>
      </div>

      <div>
        <h4>Электрондық журнал</h4>
        <p class="muted">Электрондық журналға сілтеме: <a href="#" target="_blank">Kundelik</a> (немесе мектеп қолданатын жүйе).</p>
      </div>
    </div>
  </section>

  <!-- 8. Мектеп күнтізбесі -->
  <section id="school-calendar" class="card" aria-labelledby="calendar-title">
    <h2 id="calendar-title">Мектеп күнтізбесі</h2>

    <div class="calendar-list">
      <div class="calendar-item">
        <strong>01.01.2026</strong>
        <div class="small muted">Жаңа жыл — каникул</div>
      </div>
      <div class="calendar-item">
        <strong>08.03.2026</strong>
        <div class="small muted">Халықаралық әйелдер күні — мереке</div>
      </div>
      <div class="calendar-item">
        <strong>20.05.2026</strong>
        <div class="small muted">Мерекелік саптық сабақ</div>
      </div>
    </div>

    <p class="muted small" style="margin-top:10px">Толық күнтізбені PDF түрінде жүктеп қоюға болады.</p>
  </section>

  <!-- 9. Байланыс -->
  <section id="contacts" class="card" aria-labelledby="contacts-title">
    <h2 id="contacts-title">Байланыс</h2>

    <div class="grid-2">
      <div>
        <h4>Мектеп мекенжайы</h4>
        <p>Облыс / Аудан / Қала / Көше, үй нөмірі — <span class="muted">(осы жерге нақты мекенжай енгізіңіз)</span></p>
        <p>Телефон: <strong>+7 (727) XXX-XX-XX</strong></p>
        <p>Email: <strong>school@example.kz</strong></p>

        <h4 style="margin-top:10px">Құрылтайшы ұйым</h4>
        <p class="muted">Облыстық білім бөлімі / Қалалық әкімдік туралы қысқаша ақпарат.</p>
      </div>

      <div>
        <h4>Кері байланыс формасы</h4>
        <form id="contact-form" onsubmit="return submitContact(event)">
          <input type="text" id="c-name" placeholder="Сіздің атыңыз" required />
          <input type="email" id="c-email" placeholder="Email" required />
          <input type="text" id="c-subject" placeholder="Тақырып" />
          <textarea id="c-message" placeholder="Хабарлама" rows="4" required></textarea>
          <div style="margin-top:8px">
            <button class="btn" type="submit">Жіберу</button>
            <span id="contact-msg" class="small muted" style="margin-left:8px"></span>
          </div>
        </form>

        <h4 style="margin-top:12px">Әлеуметтік желілер</h4>
        <div class="link-row">
          <a href="#" target="_blank">Facebook</a>
          <a href="#" target="_blank">Instagram</a>
          <a href="#" target="_blank">YouTube</a>
        </div>
      </div>
    </div>
  </section>

</div>

<!-- modal for gallery -->
<div id="modal" class="modal" role="dialog" aria-modal="true" aria-hidden="true">
  <div class="imgwrap">
    <img id="modal-img" src="" alt="Көрініс" />
  </div>
</div>

<footer>
  © <span id="year"></span> Ж. Аймауытов атындағы жалпы орта білім беру мектебі — Барлық құқықтар қорғалған.
  <div class="small muted" style="margin-top:6px">Мектеп сайтының демо нұсқасы. Сайтты толық іске қосу үшін файлдарды серверге жүктеп, нақты деректерді енгізіңіз.</div>
</footer>

<script>
  // set year
  document.getElementById('year').textContent = new Date().getFullYear();

  /* --- NEWS SLIDER (simple) --- */
  const slidesEl = document.getElementById('slides');
  const dotsEl = document.getElementById('dots');
  const slides = slidesEl.children;
  let cur = 0;
  for(let i=0;i<slides.length;i++){
    const d = document.createElement('div'); d.className='dot'; d.dataset.i=i;
    d.addEventListener('click',()=>goTo(i)); dotsEl.appendChild(d);
  }
  const dots = dotsEl.children;
  function updateSlider(){
    slidesEl.style.transform = 'translateX('+(-cur*100)+'%)';
    for(let i=0;i<dots.length;i++)dots[i].classList.toggle('active', i===cur);
  }
  function goTo(i){ cur=i; updateSlider(); }
  function next(){ cur = (cur+1)%slides.length; updateSlider(); }
  updateSlider();
  let sliderInterval = setInterval(next,4000);
  // pause on hover
  document.querySelector('.slider').addEventListener('mouseover', ()=> clearInterval(sliderInterval));
  document.querySelector('.slider').addEventListener('mouseleave', ()=> sliderInterval = setInterval(next,4000));

  /* --- GALLERY MODAL --- */
  const gallery = document.getElementById('gallery');
  const modal = document.getElementById('modal');
  const modalImg = document.getElementById('modal-img');
  gallery.addEventListener('click', (e) => {
    if(e.target.tagName === 'IMG'){
      modalImg.src = e.target.src;
      modal.style.display = 'flex';
      modal.setAttribute('aria-hidden','false');
    }
  });
  modal.addEventListener('click', ()=>{ modal.style.display='none'; modal.setAttribute('aria-hidden','true'); });

  /* --- Forms (client-side demo) --- */
  function submitContact(e){
    e.preventDefault();
    const name = document.getElementById('c-name').value.trim();
    const email = document.getElementById('c-email').value.trim();
    const msg = document.getElementById('c-message').value.trim();
    if(!name || !email || !msg){ document.getElementById('contact-msg').textContent='Өтініш: барлық міндетті өрістерді толтырыңыз.'; return false; }
    // NOTE: replace this with AJAX to backend or email service
    document.getElementById('contact-msg').textContent='Хабарлама жіберілді. Рақмет!';
    e.target.reset();
    return false;
  }

  function submitAdmission(e){
    e.preventDefault();
    const nm = document.getElementById('app-name').value.trim();
    const ph = document.getElementById('app-phone').value.trim();
    if(!nm || !ph){ document.getElementById('admission-msg').textContent = 'Барлық міндетті өрістерді толтырыңыз.'; return false; }
    // TODO: POST to server endpoint (example below)
    // fetch('/api/admissions', {method:'POST', body: new FormData(e.target)})
    document.getElementById('admission-msg').textContent = 'Өтініш қабылданды. Біздің маман хабарласады.';
    e.target.reset();
    return false;
  }

  // Accessibility: keyboard close modal
  document.addEventListener('keydown', (ev) => {
    if(ev.key === 'Escape' && modal.style.display === 'flex'){ modal.style.display='none'; modal.setAttribute('aria-hidden','true'); }
  });

  /* --- Smooth scroll for internal links --- */
  document.querySelectorAll('a[href^="#"]').forEach(a=>{
    a.addEventListener('click', function(e){
      const t = document.querySelector(this.getAttribute('href'));
      if(t){ e.preventDefault(); t.scrollIntoView({behavior:'smooth',block:'start'}); }
    });
  });

</script>

</body>
</html>
