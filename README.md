<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>SchoolOS AI</title>
<link rel="manifest" href="manifest.json">
<meta name="theme-color" content="#2563eb">
<link rel="icon" href="icons/icon-192.png">
<link rel="apple-touch-icon" href="icons/icon-192.png">
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;background:#f4f6fb;color:#1e293b;min-height:100vh}
header{background:#2563eb;color:#fff;padding:16px;display:flex;justify-content:space-between;align-items:center}
header h1{font-size:18px}
.screen{display:none;padding:16px;max-width:520px;margin:0 auto}
.screen.active{display:block}
h2{font-size:20px;margin:8px 0 14px}
.card{background:#fff;border-radius:14px;padding:14px;margin-bottom:12px;box-shadow:0 1px 3px rgba(0,0,0,.06)}
label{display:block;font-size:14px;color:#475569;margin:10px 0 4px}
select,input{width:100%;padding:12px;border:1px solid #cbd5e1;border-radius:10px;font-size:16px;background:#fff}
button{width:100%;padding:14px;border:0;border-radius:12px;background:#2563eb;color:#fff;font-size:16px;margin-top:14px;cursor:pointer}
button.secondary{background:#e2e8f0;color:#1e293b}
button.voice{background:#16a34a}
.role-btn{background:#fff;color:#1e293b;border:1px solid #cbd5e1;text-align:left;margin-top:8px}
.chips{display:flex;flex-wrap:wrap;gap:8px;margin-top:10px}
.chip{background:#dbeafe;color:#1e40af;border:0;border-radius:20px;padding:8px 12px;font-size:14px;width:auto;margin:0}
#chat{min-height:180px;display:flex;flex-direction:column;gap:8px;margin-bottom:10px}
.msg{padding:10px 12px;border-radius:12px;font-size:15px;line-height:1.4;max-width:90%}
.user{background:#dbeafe;align-self:flex-end}
.agent{background:#f1f5f9;align-self:flex-start}
.note{font-size:12px;color:#64748b;margin-top:10px}
.row{display:flex;gap:8px;align-items:center}
.row input{flex:1}
.row button{width:auto;margin:0;padding:12px 16px}
</style>
</head>
<body>
<header><h1>SchoolOS AI</h1><span id="who" style="font-size:13px"></span></header>

<!-- 1. Регион и школа -->
<section class="screen active" id="s-school">
  <h2>Выбор школы</h2>
  <div class="card">
    <label>Язык / Dil / Language</label>
    <select id="lang"><option value="ru">Русский</option><option value="tm">Türkmen</option><option value="en">English</option></select>
    <label>Велаят</label>
    <select id="velayat"><option value="">— выберите —</option></select>
    <label>Этрап</label>
    <select id="etrap" disabled><option value="">— выберите —</option></select>
    <label>Номер школы</label>
    <select id="school" disabled><option value="">— выберите —</option></select>
    <button id="btn-school" disabled>Далее</button>
  </div>
  <p class="note">Демо-данные. Реальные списки велаятов, этрапов и школ загружаются из реестра министерства.</p>
</section>

<!-- 2. Роль -->
<section class="screen" id="s-role">
  <h2>Ваша роль</h2>
  <div class="card" id="roles"></div>
  <button class="secondary" onclick="show('s-school')">Назад</button>
</section>

<!-- 3. Вход -->
<section class="screen" id="s-login">
  <h2>Вход</h2>
  <div class="card">
    <label>Телефон</label>
    <input id="phone" type="tel" placeholder="+993 ...">
    <button id="btn-sms">Получить код</button>
    <label>Код из SMS</label>
    <input id="code" inputmode="numeric" placeholder="Демо: 1234">
    <button id="btn-login">Войти</button>
  </div>
  <p class="note">В прототипе код всегда 1234. В боевой версии код приходит по SMS.</p>
  <button class="secondary" onclick="show('s-role')">Назад</button>
</section>

<!-- 4. Главный экран с агентом -->
<section class="screen" id="s-home">
  <h2 id="home-title">Главная</h2>
  <div class="card">
    <div id="chat"></div>
    <div class="row">
      <input id="q" placeholder="Напишите команду или нажмите микрофон">
      <button class="voice" id="mic" title="Голосовой ввод" aria-label="Голосовой ввод">🎤</button>
    </div>
    <button id="send">Отправить</button>
    <div class="chips">
      <button class="chip" data-q="Какие журналы не заполнены?">Незаполненные журналы</button>
      <button class="chip" data-q="Покажи расписание на сегодня">Расписание</button>
      <button class="chip" data-q="Сделай сводку по посещаемости за неделю">Сводка посещаемости</button>
      <button class="chip" data-q="Подготовь напоминание родителям 7Б о собрании">Напоминание родителям</button>
    </div>
  </div>
  <div class="card note">Агент только готовит действия. Отправка сообщений и изменение данных выполняются после подтверждения пользователя.</div>
  <button class="secondary" onclick="logout()">Выйти</button>
</section>

<!-- 5. Экран директора: подтверждения -->
<section class="screen" id="s-director">
  <h2>Директор: подтверждения</h2>
  <div class="card">
    <b>Новые учителя</b>
    <div id="pending-teachers"></div>
  </div>
  <div class="card">
    <b>Действия агента, ждут подтверждения</b>
    <div id="pending-actions"></div>
  </div>
  <div class="card">
    <b>Журнал подтверждённых действий</b>
    <div id="done-log" class="note">Пока пусто</div>
  </div>
  <button class="secondary" onclick="show('s-home')">Открыть агента</button>
  <button class="secondary" onclick="logout()">Выйти</button>
</section>

<!-- 6. Сводка для этрапа / велаята (только агрегаты, без персональных данных) -->
<section class="screen" id="s-summary">
  <h2>Сводка по этрапу</h2>
  <div class="card">
    <table style="width:100%;border-collapse:collapse;font-size:14px">
      <tr style="text-align:left;color:#475569"><th>Школа</th><th>Журналы</th><th>Посещаемость</th></tr>
      <tr><td>Школа №1</td><td>96%</td><td>94%</td></tr>
      <tr><td>Школа №2</td><td>88%</td><td>91%</td></tr>
      <tr><td>Школа №3</td><td>100%</td><td>97%</td></tr>
    </table>
    <p class="note">Демо-данные. Показаны только агрегаты по школам, персональные данные учеников не выводятся.</p>
  </div>
  <div class="card">
    <b>Агент: краткий вывод</b>
    <p style="font-size:15px;margin-top:6px">Демо: в школе №2 есть 3 незаполненных журнала. Рекомендую напомнить завучу.</p>
  </div>
  <button class="secondary" onclick="show('s-home')">Открыть агента</button>
  <button class="secondary" onclick="logout()">Выйти</button>
</section>

<script>
const VELAYATS = {
  "Ашхабад": {"Центральный этрап": ["Школа №1", "Школа №2"]},
  "Ахал": {"Анау этрап": ["Школа №3"]},
  "Балкан": {"Бальканабат этрап": ["Школа №5"]},
};
const ROLES = [
  ["teacher","Учитель"],["class","Классный руководитель"],["deputy","Завуч"],
  ["director","Директор"],["district","Сотрудник этрапа"],["region","Сотрудник велаята"]
];
const state = {role:null, school:null, user:null};
const $ = id => document.getElementById(id);

function show(id){ document.querySelectorAll('.screen').forEach(s=>s.classList.remove('active')); $(id).classList.add('active'); }

// Регион → этрап → школа
for (const v in VELAYATS) $('velayat').insertAdjacentHTML('beforeend', `<option>${v}</option>`);
$('velayat').onchange = () => {
  const e = $('etrap'); e.innerHTML = '<option value="">— выберите —</option>';
  const vel = VELAYATS[$('velayat').value] || {};
  for (const x in vel) e.insertAdjacentHTML('beforeend', `<option>${x}</option>`);
  e.disabled = !Object.keys(vel).length; $('school').disabled = true; $('btn-school').disabled = true;
};
$('etrap').onchange = () => {
  const s = $('school'); s.innerHTML = '<option value="">— выберите —</option>';
  const list = (VELAYATS[$('velayat').value] || {})[$('etrap').value] || [];
  list.forEach(x => s.insertAdjacentHTML('beforeend', `<option>${x}</option>`));
  s.disabled = !list.length; $('btn-school').disabled = true;
};
$('school').onchange = () => { $('btn-school').disabled = !$('school').value; };
$('btn-school').onclick = () => {
  state.school = `${$('velayat').value}, ${$('etrap').value}, ${$('school').value}`;
  renderRoles(); show('s-role');
};

function renderRoles(){
  $('roles').innerHTML = ROLES.map(([k,t]) => `<button class="role-btn" onclick="pickRole('${k}','${t}')">${t}</button>`).join('');
}
function pickRole(k,t){ state.role = t; show('s-login'); }

$('btn-sms').onclick = () => alert('Демо: код 1234');
$('btn-login').onclick = () => {
  if ($('code').value.trim() !== '1234') { alert('Неверный код (демо: 1234)'); return; }
  state.user = $('phone').value || 'Пользователь';
  $('who').textContent = state.role;
  $('home-title').textContent = `${state.role}: ${state.school}`;
  $('chat').innerHTML = '';
  if (state.role === 'Директор') { renderDirector(); show('s-director'); return; }
  if (state.role === 'Сотрудник этрапа' || state.role === 'Сотрудник велаята') { show('s-summary'); return; }
  addMsg('agent', 'Здравствуйте! Я помогу с журналом, расписанием и отчётами. Что сделать?');
  show('s-home');
};

// Ответы агента (демо: правила, без внешних сервисов)
function agentReply(q){
  const t = q.toLowerCase();
  if (t.includes('журнал')) return 'Демо: не заполнены журналы 5Б (тема урока за 11.12) и 6А (оценки за 10.12). Напомнить учителям? Ответьте «да» для подтверждения.';
  if (t.includes('расписан')) return 'Демо: сегодня 5Б — русский язык 13:15–14:00, 6А — русский язык 14:55–15:40. Конфликтов не найдено.';
  if (t.includes('посещаем')) return 'Демо: сводка за неделю готова. Средняя посещаемость 94%. Подробный отчёт можно выгрузить после подтверждения.';
  if (t.includes('напомин') || t.includes('родител')) return 'Демо: черновик: «Уважаемые родители! Собрание класса 7Б состоится в среду в 17:00». Отправить после подтверждения директора?';
  if (t === 'да') return 'Демо: подтверждение получено. Действие поставлено в очередь (в прототипе не отправляется).';
  return 'Демо: я понял запрос. В боевой версии здесь будет ответ по данным вашей школы.';
}
function addMsg(who, text){
  const d = document.createElement('div'); d.className = 'msg ' + (who === 'user' ? 'user' : 'agent');
  d.textContent = text; $('chat').appendChild(d); d.scrollIntoView({block:'end'});
}
function ask(text){
  if (!text.trim()) return;
  addMsg('user', text); addMsg('agent', agentReply(text)); $('q').value = '';
}
$('send').onclick = () => ask($('q').value);
$('q').onkeydown = e => { if (e.key === 'Enter') ask($('q').value); };
document.querySelectorAll('.chip').forEach(b => b.onclick = () => ask(b.dataset.q));

// Голосовой ввод (Web Speech API, если браузер поддерживает)
const SR = window.SpeechRecognition || window.webkitSpeechRecognition;
$('mic').onclick = () => {
  if (!SR) { alert('Голосовой ввод не поддерживается этим браузером. Используйте Chrome на Android.'); return; }
  const r = new SR(); r.lang = 'ru-RU'; r.interimResults = false;
  r.onresult = e => ask(e.results[0][0].transcript);
  r.onerror = () => alert('Не удалось распознать речь. Попробуйте ещё раз.');
  r.start();
};


// Директор: подтверждения (демо-данные в памяти)
const pending = {
  teachers: [
    {id:1, name:'Иванова А.А.', subj:'учитель математики'},
    {id:2, name:'Мырат Б.', subj:'учитель английского языка'}
  ],
  actions: [
    {id:101, text:'Напоминание родителям 7Б о собрании (среда 17:00)'},
    {id:102, text:'Напоминание учителю 5Б: заполнить журнал за 11.12'}
  ],
  log: []
};
function renderDirector(){
  $('pending-teachers').innerHTML = pending.teachers.length ? pending.teachers.map(t =>
    `<div class="row" style="margin-top:8px"><div style="flex:1">${t.name}<br><span class="note">${t.subj}</span></div>
     <button onclick="decideTeacher(${t.id},true)">Принять</button>
     <button class="secondary" onclick="decideTeacher(${t.id},false)">Отказ</button></div>`).join('')
    : '<p class="note">Нет новых заявок</p>';
  $('pending-actions').innerHTML = pending.actions.length ? pending.actions.map(a =>
    `<div style="margin-top:8px"><div>${a.text}</div>
     <div class="row" style="margin-top:6px"><button onclick="decideAction(${a.id},true)">Подтвердить</button>
     <button class="secondary" onclick="decideAction(${a.id},false)">Отменить</button></div></div>`).join('')
    : '<p class="note">Нет действий, ждущих решения</p>';
  $('done-log').innerHTML = pending.log.length ? pending.log.map(x => `<div>• ${x}</div>`).join('') : 'Пока пусто';
}
function decideTeacher(id, ok){
  const t = pending.teachers.find(x => x.id === id);
  pending.teachers = pending.teachers.filter(x => x.id !== id);
  pending.log.push(`${ok ? 'Принят' : 'Отклонён'} учитель: ${t.name}`);
  renderDirector();
}
function decideAction(id, ok){
  const a = pending.actions.find(x => x.id === id);
  pending.actions = pending.actions.filter(x => x.id !== id);
  pending.log.push(`${ok ? 'Подтверждено' : 'Отменено'}: ${a.text}`);
  renderDirector();
}

function logout(){ state.user = null; show('s-school'); }

// PWA: регистрация service worker
if ('serviceWorker' in navigator) navigator.serviceWorker.register('sw.js');
</script>
</body>
</html>
