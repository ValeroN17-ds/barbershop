<!DOCTYPE html>
<html lang="uk">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="color-scheme" content="light dark">
<title>Black Gand: барбершоп у Києві</title>
<meta name="description" content="">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Caveat:wght@700&family=Oswald:wght@500;700&family=Source+Serif+4:wght@400;600&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#EEF0EE; --surface:#FFFFFF; --text:#16233A; --muted:#55627A; --line:#CBD1CF;
  --red:#C23B32; --red-hover:#A82F27; --red-text:#B3302A;
  --blue:#1F3F73; --sel:#1F3F73; --brass:#B58B3C; --focus:#1F3F73;
  --board:#172A46; --ok:#1E7B45;
  --tileA:#EEF0EE; --tileB:#16233A;
}
@media (prefers-color-scheme:dark){
  :root{
    --bg:#0F1A2D; --surface:#16243C; --text:#E7EAEA; --muted:#A3AEC2; --line:#2B3C58;
    --red-text:#FF8E85; --blue:#5B84C4; --sel:#2D5AA6; --focus:#8FB3F0;
    --board:#0A1322; --ok:#6FD39A;
    --tileA:#26354F; --tileB:#0A1322;
  }
}

*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{
  margin:0; background:var(--bg); color:var(--text);
  font:400 1.0625rem/1.65 "Source Serif 4",Georgia,serif;
}
h1,h2,h3,.logo,.price,.btn,.tel,legend,.lang button{font-family:Oswald,"Arial Narrow",sans-serif}
a{color:inherit}
:focus-visible{outline:3px solid var(--focus);outline-offset:3px}
.wrap{max-width:1080px;margin:0 auto;padding:0 20px}

.top{border-bottom:1px solid var(--line)}
.bar{display:flex;align-items:center;justify-content:space-between;gap:20px;min-height:68px}
.logo{font-size:1.7rem;font-weight:700;letter-spacing:.02em;text-decoration:none}
nav{display:flex;gap:26px}
nav a{text-decoration:none;color:var(--muted)}
nav a:hover{color:var(--text)}
.right{display:flex;align-items:center;gap:20px}
.tel{font-weight:500;font-size:1.1rem;text-decoration:none}
.lang{display:flex;border:1.5px solid var(--line);border-radius:3px;overflow:hidden}
.lang button{
  padding:6px 12px;border:0;background:transparent;color:var(--text);
  font-size:.95rem;font-weight:500;letter-spacing:.04em;cursor:pointer;
}
.lang button+button{border-left:1.5px solid var(--line)}
.lang button[aria-pressed="true"]{background:var(--sel);color:#fff}

.hero{padding:56px 0 76px}
.hero-grid{display:grid;grid-template-columns:1fr auto;gap:40px;align-items:center}
.status{
  display:inline-flex;align-items:center;gap:10px;margin:0 0 22px;
  padding:6px 16px 6px 14px;border:1.5px solid var(--line);border-radius:999px;
  background:var(--surface);font-size:.95rem;
}
.dot{width:10px;height:10px;border-radius:50%;background:var(--muted)}
.status.open .dot{background:#2E9B57}
.status.closed .dot{background:var(--red)}
h1{font-size:clamp(2.9rem,8.4vw,5.6rem);line-height:1;margin:0 0 22px;font-weight:700;letter-spacing:.01em}
.lead{max-width:33rem;font-size:1.2rem;color:var(--muted);margin:0 0 30px}
.hero-actions{display:flex;align-items:center;gap:26px;flex-wrap:wrap}
.btn{
  display:inline-block;padding:14px 30px;background:var(--red);color:#fff;border:0;border-radius:3px;
  font-size:1.15rem;font-weight:500;letter-spacing:.03em;text-decoration:none;cursor:pointer;
}
.btn:hover{background:var(--red-hover)}
.link{text-underline-offset:4px}

.pole{display:flex;flex-direction:column;align-items:center;filter:drop-shadow(0 10px 14px rgba(0,0,0,.2))}
.cap{display:block;width:66px;height:22px;background:linear-gradient(90deg,#8A6620,#E3BC6B 40%,#8A6620)}
.cap.top{border-radius:34px 34px 4px 4px}
.cap.bottom{border-radius:4px 4px 34px 34px}
.tube{position:relative;width:54px;height:clamp(250px,36vw,390px);overflow:hidden;background:#fff}
.stripes{
  position:absolute;left:0;right:0;top:-104px;bottom:0;
  background:repeating-linear-gradient(-45deg,#C23B32 0 18px,#fff 18px 36px,#1F3F73 36px 54px,#fff 54px 72px);
  animation:spin 3.2s linear infinite;
}
.tube::after{
  content:"";position:absolute;inset:0;
  background:linear-gradient(90deg,rgba(0,0,0,.3),rgba(255,255,255,.4) 28%,rgba(255,255,255,0) 55%,rgba(0,0,0,.32));
}
@keyframes spin{to{transform:translateY(101.82px)}}
@media (prefers-reduced-motion:reduce){
  html{scroll-behavior:auto}
  .stripes{animation:none}
}

.sec{padding:68px 0}
.sec.tight{padding-top:20px}
.sec-head{margin-bottom:30px}
h2{font-size:clamp(1.9rem,4.6vw,2.8rem);font-weight:500;margin:0 0 8px;line-height:1.1}
.sec-head p{margin:0;color:var(--muted);max-width:36rem}

.two{display:grid;grid-template-columns:minmax(0,640px) 1fr;gap:48px;align-items:start}
.board{
  background:var(--board);color:#F1F2EE;padding:36px 38px;
  outline:2px solid var(--brass);outline-offset:-12px;
}
.board ul{list-style:none;margin:0;padding:0}
.row{display:flex;align-items:baseline;gap:12px;padding:9px 0;font-size:1.15rem}
.leader{flex:1;border-bottom:2px dotted rgba(241,242,238,.35);transform:translateY(-4px)}
.price{font-size:1.45rem;font-weight:500;color:#E3BC6B;white-space:nowrap}
.notes p{margin:0 0 16px;color:var(--muted);max-width:26rem}
.notes p:first-child{color:var(--text);font-size:1.2rem}
.notes .scrap{
  position:relative;margin-top:34px;padding:18px 20px 16px;max-width:19rem;
  background:#F7EBB0;color:#2B2514;font:700 1.55rem/1.25 Caveat,cursive;
  transform:rotate(-2.4deg);box-shadow:0 8px 16px rgba(0,0,0,.18);
}
.notes .scrap::before{
  content:"";position:absolute;top:-12px;left:50%;width:78px;height:24px;margin-left:-39px;
  background:rgba(185,195,205,.55);transform:rotate(3deg);box-shadow:0 1px 3px rgba(0,0,0,.15);
}

.masters{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:36px}
.polaroid{
  margin:0 0 20px;width:176px;padding:10px 10px 6px;background:#fff;
  box-shadow:0 1px 0 rgba(0,0,0,.08),0 10px 20px rgba(0,0,0,.2);
  transform:rotate(var(--tilt,0deg));
}
.polaroid .photo{height:158px;display:grid;place-items:center;font:700 3.6rem Oswald,sans-serif;color:#fff}
.polaroid figcaption h3{margin:0;padding:8px 0 4px;text-align:center;font:700 1.8rem/1.1 Caveat,cursive;color:#16233A}
.master .exp{margin:0 0 8px;color:var(--muted);font-size:.98rem}
.master p:last-child{margin:0}

.book{background:var(--surface);border-top:1px solid var(--line);border-bottom:1px solid var(--line)}
.book-grid{display:grid;grid-template-columns:1fr 1fr;gap:30px 44px}
fieldset{border:0;padding:0;margin:0;min-width:0}
legend,label.l{display:block;font-size:1.15rem;font-weight:500;margin-bottom:10px;padding:0}
.hint{font-weight:400;font-size:.95rem;color:var(--muted);margin-left:8px;font-family:"Source Serif 4",Georgia,serif}
.wide{grid-column:1/-1}
input,select{
  width:100%;padding:12px 14px;border:1.5px solid var(--line);background:var(--bg);color:var(--text);
  font:inherit;border-radius:3px;
}
.chips{display:flex;flex-wrap:wrap;gap:8px}
.chip{
  padding:9px 15px;border:1.5px solid var(--line);background:var(--bg);color:var(--text);
  border-radius:3px;font:inherit;font-size:.98rem;cursor:pointer;
}
.chip:hover:not(:disabled){border-color:var(--sel)}
.chip[aria-pressed="true"]{background:var(--sel);border-color:var(--sel);color:#fff}
.chip:disabled{opacity:.45;text-decoration:line-through;cursor:not-allowed}
.empty{margin:12px 0 0;color:var(--muted)}
.msg{margin:16px 0 0;min-height:1.7em}
.msg.ok{color:var(--ok)}
.msg.err{color:var(--red-text)}

.quotes{display:grid;grid-template-columns:1fr 1fr;gap:34px 48px}
blockquote{margin:0;padding:4px 0 4px 22px;border-left:4px solid var(--red)}
blockquote p{margin:0;font-size:1.15rem}
blockquote.big{grid-column:1/-1}
blockquote.big p{font-size:clamp(1.4rem,3vw,1.9rem);line-height:1.4;max-width:46rem}
cite{display:block;margin-top:10px;color:var(--muted);font-style:normal;font-size:.98rem}

.contacts{display:grid;grid-template-columns:1fr 1fr;gap:48px}
.contacts h3{font-size:1.3rem;font-weight:500;margin:0 0 10px}
.contacts p{margin:0 0 14px}
table{width:100%;border-collapse:collapse}
td{padding:9px 0;border-bottom:1px solid var(--line)}
td:last-child{text-align:right}
tr.today td{font-weight:600}

.floor{height:48px;background:repeating-conic-gradient(var(--tileA) 0 25%,var(--tileB) 0 50%) 0 0/48px 48px}
footer{padding:22px 0 34px;color:var(--muted);font-size:.95rem}

@media (max-width:760px){
  nav{display:none}
  .tel{display:none}
  .hero{padding:36px 0 52px}
  .hero-grid{gap:18px}
  .tube{width:42px;height:250px}
  .cap{width:52px;height:18px}
  .two,.book-grid,.quotes,.contacts{grid-template-columns:1fr}
  .board{padding:28px 24px}
  .sec{padding:48px 0}
  .sec.tight{padding-top:12px}
  .quotes{gap:28px}
}
</style>
</head>
<body>

<header class="top">
  <div class="wrap bar">
    <a class="logo" href="#top">Black Gand</a>
    <nav data-i18n-aria="navLabel" aria-label="Розділи сторінки">
      <a href="#prices" data-i18n="navPrices">Ціни</a>
      <a href="#masters" data-i18n="navMasters">Майстри</a>
      <a href="#book" data-i18n="navBook">Запис</a>
      <a href="#contacts" data-i18n="navContacts">Адреса</a>
    </nav>
    <div class="right">
      <a class="tel" href="tel:+380000000000">+38 000 000 00 00</a>
      <div class="lang" role="group" aria-label="Мова / Language">
        <button type="button" data-lang="uk" aria-pressed="true" lang="uk">UA</button>
        <button type="button" data-lang="en" aria-pressed="false" lang="en">EN</button>
      </div>
    </div>
  </div>
</header>

<main id="top">

  <section class="hero">
    <div class="wrap hero-grid">
      <div>
        <p class="status" id="status"><span class="dot" aria-hidden="true"></span><span id="statusText"></span></p>
        <h1 data-i18n="heroTitle"></h1>
        <p class="lead" data-i18n="heroLead"></p>
        <div class="hero-actions">
          <a class="btn" href="#book" data-i18n="bookBtn"></a>
          <a class="link" href="#prices" data-i18n="seePrices"></a>
        </div>
      </div>
      <div class="pole" aria-hidden="true">
        <span class="cap top"></span>
        <div class="tube"><div class="stripes"></div></div>
        <span class="cap bottom"></span>
      </div>
    </div>
  </section>

  <section class="sec tight" id="prices">
    <div class="wrap">
      <div class="sec-head">
        <h2 data-i18n="pricesTitle"></h2>
      </div>
      <div class="two">
        <div class="board">
          <ul id="priceList"></ul>
        </div>
        <div class="notes">
          <p data-i18n="note1"></p>
          <p data-i18n="note2"></p>
          <p data-i18n="note3"></p>
          <p class="scrap" data-i18n="note4"></p>
        </div>
      </div>
    </div>
  </section>

  <section class="sec" id="masters">
    <div class="wrap">
      <div class="sec-head">
        <h2 data-i18n="mastersTitle"></h2>
        <p data-i18n="mastersLead"></p>
      </div>
      <div class="masters">
        <article class="master" style="--tilt:-2.2deg">
          <figure class="polaroid">
            <div class="photo" style="background:#C23B32" aria-hidden="true" data-i18n="m1init"></div>
            <figcaption><h3 data-i18n="m1name"></h3></figcaption>
          </figure>
          <p class="exp" data-i18n="m1exp"></p>
          <p data-i18n="m1bio"></p>
        </article>
        <article class="master" style="--tilt:1.6deg">
          <figure class="polaroid">
            <div class="photo" style="background:#1F3F73" aria-hidden="true" data-i18n="m2init"></div>
            <figcaption><h3 data-i18n="m2name"></h3></figcaption>
          </figure>
          <p class="exp" data-i18n="m2exp"></p>
          <p data-i18n="m2bio"></p>
        </article>
        <article class="master" style="--tilt:-1deg">
          <figure class="polaroid">
            <div class="photo" style="background:#B58B3C;color:#16233A" aria-hidden="true" data-i18n="m3init"></div>
            <figcaption><h3 data-i18n="m3name"></h3></figcaption>
          </figure>
          <p class="exp" data-i18n="m3exp"></p>
          <p data-i18n="m3bio"></p>
        </article>
      </div>
    </div>
  </section>

  <section class="sec book" id="book">
    <div class="wrap">
      <div class="sec-head">
        <h2 data-i18n="bookTitle"></h2>
        <p data-i18n="bookLead"></p>
      </div>
      <form id="bookForm" class="book-grid" novalidate>
        <div>
          <label class="l" for="service" data-i18n="lblService"></label>
          <select id="service"></select>
        </div>
        <fieldset>
          <legend data-i18n="lblMaster"></legend>
          <div class="chips" id="masterChips"></div>
        </fieldset>
        <fieldset class="wide">
          <legend data-i18n="lblDay"></legend>
          <div class="chips" id="dayChips"></div>
        </fieldset>
        <fieldset class="wide">
          <legend><span data-i18n="lblTime"></span><span class="hint" data-i18n="tzNote"></span></legend>
          <div class="chips" id="slots"></div>
          <p class="empty" id="empty" hidden data-i18n="emptySlots"></p>
        </fieldset>
        <div>
          <label class="l" for="name" data-i18n="lblName"></label>
          <input id="name" name="name" type="text" autocomplete="given-name">
        </div>
        <div>
          <label class="l" for="phone" data-i18n="lblPhone"></label>
          <input id="phone" name="phone" type="tel" autocomplete="tel" placeholder="+__ ___ ___ __ __">
        </div>
        <div class="wide">
          <button class="btn" type="submit" data-i18n="bookBtn"></button>
          <p class="msg" id="msg" role="status" aria-live="polite"></p>
        </div>
      </form>
    </div>
  </section>

  <section class="sec">
    <div class="wrap">
      <div class="sec-head">
        <h2 data-i18n="reviewsTitle"></h2>
      </div>
      <div class="quotes">
        <blockquote class="big">
          <p data-i18n="q1"></p>
          <cite data-i18n="q1by"></cite>
        </blockquote>
        <blockquote>
          <p data-i18n="q2"></p>
          <cite data-i18n="q2by"></cite>
        </blockquote>
        <blockquote>
          <p data-i18n="q3"></p>
          <cite data-i18n="q3by"></cite>
        </blockquote>
      </div>
    </div>
  </section>

  <section class="sec tight" id="contacts">
    <div class="wrap contacts">
      <div>
        <h3 data-i18n="findUs"></h3>
        <p><span data-i18n="addr"></span><br><span data-i18n="door"></span></p>
        <p><a href="https://www.google.com/maps/search/?api=1&amp;query=Kyiv+Prykladna+12" data-i18n="openMap"></a></p>
        <p><span data-i18n="phoneLabel"></span> <a href="tel:+380000000000">+38 000 000 00 00</a></p>
      </div>
      <div>
        <h3 data-i18n="whenWork"></h3>
        <table>
          <tr id="rowWeek"><td data-i18n="rowWeek"></td><td>10:00–20:00</td></tr>
          <tr id="rowSun"><td data-i18n="rowSun"></td><td>11:00–18:00</td></tr>
        </table>
      </div>
    </div>
  </section>

</main>

<div class="floor" aria-hidden="true"></div>
<footer>
  <div class="wrap" data-i18n="footer"></div>
</footer>

<script>
const T = {
  uk: {
    pageTitle: 'Black Gand: барбершоп у Києві',
    pageDesc: 'Барбершоп Black Gand: чоловічі стрижки, борода, королівське гоління. Три майстри, онлайн-запис, кава безкоштовно.',
    navLabel: 'Розділи сторінки',
    navPrices: 'Ціни', navMasters: 'Майстри', navBook: 'Запис', navContacts: 'Адреса',
    heroTitle: 'Стрижемо без поспіху',
    heroLead: 'Три крісла, троє майстрів і кава, яку наливаємо самі. Приходьте за записом, а якщо є вільне крісло, то й просто так.',
    bookBtn: 'Записатись', seePrices: 'Дивитись ціни',
    pricesTitle: 'Скільки це коштує',
    note1: 'Що на дошці, те й платите. Без «а ще борода окремо» в кінці.',
    note2: 'Оплата карткою або готівкою. Запис можна скасувати за 3 години до візиту: просто напишіть чи зателефонуйте.',
    note3: 'Чай і кава безкоштовно, навіть якщо ви прийшли тільки подивитись.',
    note4: 'Приведи друга й отримай знижку 10%.',
    mastersTitle: 'Хто вас стрижтиме',
    mastersLead: 'Усі троє працюють тут з відкриття. Вибирайте майстра під стиль або запишіться до першого вільного.',
    m1init: 'А', m1name: 'Андрій', m1exp: '9 років за кріслом',
    m1bio: 'Класика, ножиці, тиша. Розмовляє, якщо ви почали першим, і не ображається, якщо ні.',
    m2init: 'М', m2name: 'Макс', m2exp: '5 років за кріслом',
    m2bio: 'Фейди, текстура, усе, що зараз у стрічці. Перед стрижкою дивиться референс і перепитує, чи правильно зрозумів.',
    m3init: 'О', m3name: 'Олена', m3exp: '7 років за кріслом',
    m3bio: 'Борода й королівське гоління небезпечною бритвою. Гарячий рушник входить у ціну.',
    bookTitle: 'Запис на стрижку',
    bookLead: 'Оберіть послугу, майстра й вільний час. Ми передзвонимо й підтвердимо запис.',
    lblService: 'Послуга', lblMaster: 'Майстер', lblDay: 'День', lblTime: 'Час', tzNote: 'за київським часом',
    emptySlots: 'На цей день усе зайнято. Оберіть інший день або майстра.',
    lblName: 'Імʼя', lblPhone: 'Телефон',
    reviewsTitle: 'Що кажуть ті, хто вже сидів у кріслі',
    q1: 'Прийшов з фотографією зі своїх 2016-го. Макс не засміявся, і вийшло навіть краще, ніж на фото.', q1by: 'Денис',
    q2: 'Приводжу сина, йому сім. Сидить рівно, бо тут є що розглядати.', q2by: 'Ірина',
    q3: 'Королівське гоління раз на місяць. Єдина година, коли я не дивлюсь у телефон.', q3by: 'Тарас',
    findUs: 'Де нас знайти',
    addr: 'Київ, вул. Прикладна, 12',
    door: 'Двері з червоно-синім стовпом, не промахнетесь.',
    openMap: 'Відкрити на карті', phoneLabel: 'Телефон:',
    whenWork: 'Коли працюємо', rowWeek: 'Пн–Сб', rowSun: 'Неділя',
    footer: '© 2026 Black Gand',
    currency: 'грн', today: 'Сьогодні', tomorrow: 'Завтра',
    openUntil: h => 'Відкрито до ' + h,
    closedToday: h => 'Зачинено, відкриваємось сьогодні о ' + h,
    closedTomorrow: h => 'Зачинено, відкриваємось завтра о ' + h,
    errTime: 'Оберіть час запису.',
    errName: 'Вкажіть імʼя.',
    errPhone: 'Введіть номер телефону повністю, щоб ми могли підтвердити запис.',
    okMsg: (name, svc, master, when, time, phone) =>
      name + ', записали вас: ' + svc + ', ' + master + ', ' + when + ' о ' + time + '. Передзвонимо на ' + phone + ', щоб підтвердити.'
  },
  en: {
    pageTitle: 'Black Gand: barbershop in Kyiv',
    pageDesc: 'Black Gand barbershop in Kyiv: haircuts, beard trims and royal shaves. Three barbers, online booking, free coffee.',
    navLabel: 'Page sections',
    navPrices: 'Prices', navMasters: 'Barbers', navBook: 'Book', navContacts: 'Find us',
    heroTitle: 'Haircuts without the rush',
    heroLead: 'Three chairs, three barbers, and coffee we pour ourselves. Book ahead, or just walk in if a chair is free.',
    bookBtn: 'Book now', seePrices: 'See prices',
    pricesTitle: 'What it costs',
    note1: 'What\u2019s on the board is what you pay. No \u201Cand the beard is extra\u201D at the end.',
    note2: 'Card or cash. Free cancellation up to 3 hours before your visit: just text or call.',
    note3: 'Tea and coffee are free, even if you only came to look around.',
    note4: 'Bring a friend, get 10% off.',
    mastersTitle: 'Who\u2019s cutting your hair',
    mastersLead: 'All three have been here since opening day. Pick a barber for your style, or take the first free chair.',
    m1init: 'A', m1name: 'Andriy', m1exp: '9 years behind the chair',
    m1bio: 'Classic cuts, scissors, quiet. Talks if you start the conversation, and doesn\u2019t mind if you don\u2019t.',
    m2init: 'M', m2name: 'Max', m2exp: '5 years behind the chair',
    m2bio: 'Fades, texture, whatever is in your feed right now. Checks your reference first and asks if he got it right.',
    m3init: 'O', m3name: 'Olena', m3exp: '7 years behind the chair',
    m3bio: 'Beards and straight-razor shaves. A hot towel comes with it.',
    bookTitle: 'Book a haircut',
    bookLead: 'Pick a service, a barber and a free time. We\u2019ll call to confirm.',
    lblService: 'Service', lblMaster: 'Barber', lblDay: 'Day', lblTime: 'Time', tzNote: 'Kyiv time',
    emptySlots: 'Everything is taken that day. Try another day or barber.',
    lblName: 'Name', lblPhone: 'Phone',
    reviewsTitle: 'What people say after sitting in the chair',
    q1: 'Came in with a photo of my 2016 self. Max didn\u2019t laugh, and it came out better than the photo.', q1by: 'Denys',
    q2: 'I bring my son, he\u2019s seven. He sits still because there\u2019s plenty to look at.', q2by: 'Iryna',
    q3: 'A royal shave once a month. The only hour I don\u2019t look at my phone.', q3by: 'Taras',
    findUs: 'Find us',
    addr: 'Kyiv, Prykladna St., 12',
    door: 'Look for the door with the red and blue pole.',
    openMap: 'Open on map', phoneLabel: 'Phone:',
    whenWork: 'Opening hours', rowWeek: 'Mon–Sat', rowSun: 'Sunday',
    footer: '© 2026 Black Gand',
    currency: 'UAH', today: 'Today', tomorrow: 'Tomorrow',
    openUntil: h => 'Open until ' + h,
    closedToday: h => 'Closed, opens today at ' + h,
    closedTomorrow: h => 'Closed, opens tomorrow at ' + h,
    errTime: 'Pick a time.',
    errName: 'Enter your name.',
    errPhone: 'Enter your full phone number so we can confirm your booking.',
    okMsg: (name, svc, master, when, time, phone) =>
      name + ', you\u2019re booked: ' + svc + ', ' + master + ', ' + when + ' at ' + time + '. We\u2019ll call ' + phone + ' to confirm.'
  }
};
const LOCALE = { uk: 'uk-UA', en: 'en-GB' };

const SERVICES = [
  { p: 450, n: { uk: 'Чоловіча стрижка', en: 'Haircut' } },
  { p: 300, n: { uk: 'Стрижка машинкою', en: 'Clipper cut' } },
  { p: 350, n: { uk: 'Дитяча стрижка, до 12 років', en: 'Kids\u2019 haircut, under 12' } },
  { p: 300, n: { uk: 'Борода', en: 'Beard trim' } },
  { p: 700, n: { uk: 'Стрижка і борода', en: 'Haircut and beard' } },
  { p: 500, n: { uk: 'Королівське гоління', en: 'Royal shave' } },
  { p: 150, n: { uk: 'Укладка', en: 'Styling' } }
];
const MASTERS = [
  { id: 'any', n: { uk: 'Будь-який майстер', en: 'Any barber' } },
  { id: 'andriy', n: { uk: 'Андрій', en: 'Andriy' } },
  { id: 'max', n: { uk: 'Макс', en: 'Max' } },
  { id: 'olena', n: { uk: 'Олена', en: 'Olena' } }
];
const HOURS = { 0: [11, 18], 1: [10, 20], 2: [10, 20], 3: [10, 20], 4: [10, 20], 5: [10, 20], 6: [10, 20] };

const $ = id => document.getElementById(id);
const pad = h => String(h).padStart(2, '0') + ':00';

function detectLang() {
  const q = new URLSearchParams(location.search).get('lang');
  if (q && T[q]) return q;
  try { const s = localStorage.getItem('lang'); if (s && T[s]) return s; } catch (e) {}
  return (navigator.language || '').toLowerCase().startsWith('uk') ? 'uk' : 'en';
}
let lang = detectLang();
const t = k => T[lang][k];
const L = o => o[lang];

function applyStatic() {
  document.documentElement.lang = lang;
  document.title = t('pageTitle');
  document.querySelector('meta[name="description"]').setAttribute('content', t('pageDesc'));
  document.querySelectorAll('[data-i18n]').forEach(el => { el.textContent = t(el.dataset.i18n); });
  document.querySelectorAll('[data-i18n-aria]').forEach(el => { el.setAttribute('aria-label', t(el.dataset.i18nAria)); });
  document.querySelectorAll('.lang button').forEach(b => {
    b.setAttribute('aria-pressed', String(b.dataset.lang === lang));
  });
}

function renderServices() {
  const ul = $('priceList'), sel = $('service');
  const keep = sel.value || '0';
  ul.replaceChildren();
  sel.replaceChildren();
  SERVICES.forEach((s, i) => {
    const li = document.createElement('li');
    li.className = 'row';
    const name = document.createElement('span');
    name.textContent = L(s.n);
    const leader = document.createElement('span');
    leader.className = 'leader';
    const price = document.createElement('span');
    price.className = 'price';
    price.textContent = s.p + ' ' + t('currency');
    li.append(name, leader, price);
    ul.append(li);

    const o = document.createElement('option');
    o.value = i;
    o.textContent = L(s.n) + ', ' + s.p + ' ' + t('currency');
    sel.append(o);
  });
  sel.value = keep;
}

function updateStatus() {
  const now = new Date();
  const [o, c] = HOURS[now.getDay()];
  const h = now.getHours() + now.getMinutes() / 60;
  let open = false, text;
  if (h >= o && h < c) {
    open = true;
    text = t('openUntil')(pad(c));
  } else if (h < o) {
    text = t('closedToday')(pad(o));
  } else {
    text = t('closedTomorrow')(pad(HOURS[(now.getDay() + 1) % 7][0]));
  }
  $('status').className = 'status ' + (open ? 'open' : 'closed');
  $('statusText').textContent = text;
}
setInterval(updateStatus, 60000);

$(new Date().getDay() === 0 ? 'rowSun' : 'rowWeek').className = 'today';

const state = { day: 0, time: null, master: 'any' };
const days = [...Array(7)].map((_, i) => {
  const d = new Date();
  d.setHours(0, 0, 0, 0);
  d.setDate(d.getDate() + i);
  return d;
});
const dayKey = d => d.getFullYear() + '-' + (d.getMonth() + 1) + '-' + d.getDate();

function hash(s) {
  let h = 2166136261;
  for (const ch of s) { h ^= ch.charCodeAt(0); h = Math.imul(h, 16777619); }
  return (h >>> 0) % 100;
}
// demo data: busy slots are faked from the date
const busyFor = (d, m, hr) => hash(dayKey(d) + m + hr) < 40;
const isBusy = (d, m, hr) =>
  m === 'any' ? MASTERS.slice(1).every(x => busyFor(d, x.id, hr)) : busyFor(d, m, hr);
const isPast = (d, hr) => d.toDateString() === new Date().toDateString() && hr <= new Date().getHours();

function chip(label, pressed, onClick) {
  const b = document.createElement('button');
  b.type = 'button';
  b.className = 'chip';
  b.textContent = label;
  b.setAttribute('aria-pressed', String(pressed));
  b.addEventListener('click', onClick);
  return b;
}

function dayLabel(d, i) {
  if (i === 0) return t('today');
  if (i === 1) return t('tomorrow');
  return d.toLocaleDateString(LOCALE[lang], { weekday: 'short' }) + ' ' + d.getDate();
}

function renderMasters() {
  $('masterChips').replaceChildren(...MASTERS.map(m =>
    chip(L(m.n), state.master === m.id, () => { state.master = m.id; renderMasters(); renderSlots(); })
  ));
}

function renderDays() {
  $('dayChips').replaceChildren(...days.map((d, i) =>
    chip(dayLabel(d, i), state.day === i, () => { state.day = i; state.time = null; renderDays(); renderSlots(); })
  ));
}

function renderSlots() {
  const d = days[state.day];
  const [o, c] = HOURS[d.getDay()];
  const items = [];
  let free = 0;
  for (let hr = o; hr < c; hr++) {
    const off = isPast(d, hr) || isBusy(d, state.master, hr);
    if (off && state.time === hr) state.time = null;
    if (!off) free++;
    const b = chip(pad(hr), state.time === hr, () => { state.time = hr; renderSlots(); });
    b.disabled = off;
    items.push(b);
  }
  $('slots').replaceChildren(...items);
  $('empty').hidden = free > 0;
}

function say(text, kind) {
  const m = $('msg');
  m.textContent = text;
  m.className = 'msg ' + kind;
}

$('bookForm').addEventListener('submit', e => {
  e.preventDefault();
  const name = $('name').value.trim();
  const phone = $('phone').value.trim();
  if (state.time === null) return say(t('errTime'), 'err');
  if (!name) return say(t('errName'), 'err');
  if (phone.replace(/\D/g, '').length < 8) return say(t('errPhone'), 'err');

  const svc = L(SERVICES[$('service').value].n).toLowerCase();
  const master = MASTERS.find(m => m.id === state.master);
  const masterName = master.id === 'any' ? L(master.n).toLowerCase() : L(master.n);
  const when = days[state.day].toLocaleDateString(LOCALE[lang], { weekday: 'long', day: 'numeric', month: 'long' });

  // TODO: send the booking (Telegram bot, Formspree or own backend). For now it only shows a confirmation.
  say(t('okMsg')(name, svc, masterName, when, pad(state.time), phone), 'ok');
});

function setLang(l) {
  lang = l;
  try { localStorage.setItem('lang', l); } catch (e) {}
  applyStatic();
  renderServices();
  renderMasters();
  renderDays();
  renderSlots();
  updateStatus();
  $('msg').textContent = '';
  $('msg').className = 'msg';
}
document.querySelectorAll('.lang button').forEach(b => {
  b.addEventListener('click', () => setLang(b.dataset.lang));
});

setLang(lang);
</script>
</body>
</html>
