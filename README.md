# aljazi-2027
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Aljazi — 2027 Dashboard</title>
  <style>
    :root {
      --bg: #fdfbf9;
      --card: #ffffff;
      --text: #18181b;
      --muted: #6b7280;
      --border: #e5e7eb;
      --accent: #ec4899;
      --accent-soft: #fce7f3;
      --accent-2: #06b6d4;
      --shadow: 0 8px 30px rgba(0,0,0,0.06);
      --radius: 20px;
    }
    [data-theme="dark"] {
      --bg: #0f0f12;
      --card: #1a1a21;
      --text: #f4f4f5;
      --muted: #a1a1aa;
      --border: #272732;
      --accent-soft: rgba(236,72,153,0.18);
      --shadow: 0 8px 30px rgba(0,0,0,0.4);
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Tahoma, sans-serif;
      background: var(--bg);
      color: var(--text);
      padding-bottom: 90px;
      line-height: 1.5;
      transition: background 0.25s, color 0.25s;
    }
    .serif { font-family: Georgia, "Times New Roman", serif; }
    header {
      position: sticky; top: 0; z-index: 40;
      background: rgba(253,251,249,0.85);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid var(--border);
      padding: 12px 16px;
      display: flex; align-items: center; justify-content: space-between; gap: 10px;
    }
    [data-theme="dark"] header { background: rgba(15,15,18,0.85); }
    .brand { font-size: 1.35rem; font-weight: 800; letter-spacing: 0.5px; }
    .brand span { color: var(--accent); }
    .top-actions { display: flex; gap: 6px; flex-wrap: wrap; }
    button, .btn {
      font-family: inherit; font-size: 0.85rem; font-weight: 600;
      border: 1px solid var(--border); background: var(--card); color: var(--text);
      padding: 7px 12px; border-radius: 999px; cursor: pointer;
      transition: transform 0.1s, background 0.2s, border-color 0.2s;
    }
    button:active { transform: scale(0.96); }
    .btn-accent { background: var(--accent); color: #fff; border-color: var(--accent); }
    .btn-soft { background: var(--accent-soft); color: var(--accent); border-color: transparent; }
    .container { max-width: 1050px; margin: 0 auto; padding: 16px; }
    .card {
      background: var(--card); border: 1px solid var(--border);
      border-radius: var(--radius); padding: 18px;
      box-shadow: var(--shadow); margin-bottom: 16px;
    }
    /* Magazine Cover */
    .cover {
      display: grid; grid-template-columns: 1fr 1.15fr; gap: 18px; align-items: center;
      background: linear-gradient(135deg, var(--card) 0%, var(--accent-soft) 100%);
      overflow: hidden; position: relative;
    }
    @media (max-width: 700px) { .cover { grid-template-columns: 1fr; } }
    .cover-art {
      position: relative; border-radius: 16px; overflow: hidden;
      aspect-ratio: 4/5; max-height: 360px; width: 100%;
      background: #18181b; display: flex; align-items: center; justify-content: center;
    }
    .cover-art img, .cover-art svg { width: 100%; height: 100%; object-fit: cover; display: block; }
    .img-controls {
      position: absolute; bottom: 10px; left: 10px; display: flex; gap: 6px;
    }
    .img-controls button {
      background: rgba(0,0,0,0.65); color: #fff; border: none; padding: 5px 10px; font-size: 0.78rem;
    }
    .mag-title { font-size: 2.3rem; line-height: 1.05; font-weight: 900; margin-bottom: 6px; }
    .mag-sub { color: var(--muted); font-size: 0.95rem; margin-bottom: 14px; }
    .progress-wrap {
      background: var(--border); height: 10px; border-radius: 999px; overflow: hidden; margin: 8px 0;
    }
    .progress-bar {
      background: linear-gradient(90deg, var(--accent), var(--accent-2));
      height: 100%; width: 0%; transition: width 0.3s;
    }
    /* Grid */
    .grid-3 { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 14px; }
    .grid-sec { display: grid; grid-template-columns: repeat(auto-fill, minmax(145px, 1fr)); gap: 10px; }
    .sec-tile {
      background: var(--card); border: 1px solid var(--border); border-radius: 16px;
      padding: 14px; cursor: pointer; text-align: center; transition: 0.2s;
    }
    .sec-tile:hover { border-color: var(--accent); transform: translateY(-2px); }
    .sec-tile .ico { font-size: 1.5rem; margin-bottom: 4px; }
    .sec-tile .cnt { font-size: 0.78rem; color: var(--muted); }
    /* Items */
    .item {
      display: flex; align-items: flex-start; justify-content: space-between; gap: 10px;
      padding: 12px; border: 1px solid var(--border); border-radius: 14px; margin-bottom: 8px;
      background: var(--bg);
    }
    .item.done .item-text { text-decoration: line-through; opacity: 0.6; }
    .badge {
      font-size: 0.7rem; padding: 2px 7px; border-radius: 999px;
      background: var(--accent-soft); color: var(--accent); font-weight: 700; margin-inline-start: 6px;
    }
    .form-row { display: flex; gap: 8px; flex-wrap: wrap; margin-bottom: 12px; }
    input, select, textarea {
      font-family: inherit; font-size: 0.9rem; padding: 9px 12px;
      border: 1px solid var(--border); border-radius: 12px;
      background: var(--card); color: var(--text); flex: 1; min-width: 140px;
    }
    /* Vision Cards */
    .vision-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(210px, 1fr)); gap: 14px; }
    .vision-card {
      border: 1px solid var(--border); border-radius: 16px; overflow: hidden; background: var(--card);
    }
    .vision-img { position: relative; aspect-ratio: 4/3; background: var(--accent-soft); overflow: hidden; }
    .vision-img img, .vision-img svg { width: 100%; height: 100%; object-fit: cover; display: block; }
    .vision-body { padding: 10px 12px; }
    /* Bottom Nav */
    .bottom-nav {
      position: fixed; bottom: 0; left: 0; right: 0; z-index: 50;
      background: var(--card); border-top: 1px solid var(--border);
      display: flex; justify-content: space-around; padding: 8px 6px 14px;
    }
    .nav-btn {
      border: none; background: transparent; color: var(--muted);
      display: flex; flex-direction: column; align-items: center; gap: 2px;
      font-size: 0.72rem; padding: 4px 8px; border-radius: 10px;
    }
    .nav-btn.active { color: var(--accent); background: var(--accent-soft); }
    .nav-btn span { font-size: 1.2rem; }
    .hidden { display: none !important; }
    .color-dot {
      width: 28px; height: 28px; border-radius: 50%; border: 2px solid var(--card);
      box-shadow: 0 0 0 1px var(--border); cursor: pointer; display: inline-block;
    }
  </style>
</head>
<body>

<header>
  <div class="brand serif"><span id="headerName">Aljazi</span> · 2027</div>
  <div class="top-actions">
    <button id="lowEnergyBtn" class="btn-soft" onclick="toggleLowEnergy()">🔋 طاقة منخفضة</button>
    <button id="langBtn" onclick="toggleLang()">EN</button>
    <button id="themeBtn" onclick="toggleTheme()">🌙</button>
  </div>
</header>

<div class="container" id="app"></div>

<nav class="bottom-nav">
  <button class="nav-btn active" data-view="home" onclick="go('home')"><span>✨</span><b data-i18n="navHome">الغلاف</b></button>
  <button class="nav-btn" data-view="tasks" onclick="go('tasks')"><span>✅</span><b data-i18n="navTasks">المهام</b></button>
  <button class="nav-btn" data-view="vision" onclick="go('vision')"><span>🖼️</span><b data-i18n="navVision">الرؤية</b></button>
  <button class="nav-btn" data-view="goals" onclick="go('goals')"><span>🎯</span><b data-i18n="navGoals">الأهداف</b></button>
  <button class="nav-btn" data-view="settings" onclick="go('settings')"><span>⚙️</span><b data-i18n="navSettings">الإعدادات</b></button>
</nav>

<input type="file" id="hiddenFileInput" accept="image/*" class="hidden" />
<input type="file" id="backupFileInput" accept=".json,application/json" class="hidden" />

<script>
const STORAGE_KEY = 'aljazi_2027_dashboard_v1';

const I18N = {
  ar: {
    navHome: 'الغلاف', navTasks: 'المهام', navVision: 'الرؤية', navGoals: 'الأهداف', navSettings: 'الإعدادات',
    lowEnergyOn: '🔋 وضع الطاقة المنخفضة: شغّال', lowEnergyOff: '🔋 طاقة منخفضة',
    level: 'المستوى', xp: 'نقطة إيجابية', sample: 'مثال',
    quickAddLink: 'إضافة رابط سريع (Pinterest / YouTube)', addBtn: 'إضافة',
    allSections: 'كل المجالات (14 قسماً)', topThree: 'أهم 3 أقسام لك',
    coverTag: 'إصدار التخرج 2027', coverDesc: 'عالمك الخاص يجمع أهدافك، إلهامك، ويومك بهدوء وأناقة — بدون عقاب أو إحساس بالذنب.',
    uploadImg: '📷 تغيير الصورة', resetImg: '↺ أصلية',
    settingsTitle: 'الإعدادات والتخصيص', nameLabel: 'الاسم الظاهر في التطبيق',
    colorLabel: 'لون التمييز', backupBtn: '💾 حفظ نسخة احتياطية', restoreBtn: '📂 استعادة نسخة',
    clearSamplesBtn: '🧹 مسح كل الأمثلة والبدء من الصفر', backHome: '← رجوع للغلاف',
    empty: 'لا توجد عناصر بعد — أضيفي أول عنصر لك!', placeholderText: 'اكتبي هنا...', placeholderLink: 'رابط Pinterest أو YouTube (اختياري)'
  },
  en: {
    navHome: 'Cover', navTasks: 'Tasks', navVision: 'Vision', navGoals: 'Goals', navSettings: 'Settings',
    lowEnergyOn: '🔋 Low Energy: ON', lowEnergyOff: '🔋 Low Energy',
    level: 'Level', xp: 'Positive XP', sample: 'Sample',
    quickAddLink: 'Quick Link Add (Pinterest / YouTube)', addBtn: 'Add',
    allSections: 'All Sections (14)', topThree: 'Your Top 3 Sections',
    coverTag: 'Graduation Edition 2027', coverDesc: 'Your personal world for goals, inspiration, and calm daily planning — zero guilt, zero penalties.',
    uploadImg: '📷 Change Image', resetImg: '↺ Default',
    settingsTitle: 'Settings & Customization', nameLabel: 'Display Name',
    colorLabel: 'Accent Color', backupBtn: '💾 Save Backup', restoreBtn: '📂 Restore Backup',
    clearSamplesBtn: '🧹 Clear All Examples & Start Fresh', backHome: '← Back to Cover',
    empty: 'No items yet — add your first one!', placeholderText: 'Write here...', placeholderLink: 'Pinterest or YouTube link (optional)'
  }
};

const SECTIONS = [
  { id: 'tasks', ico: '✅', ar: 'مخطط ومهام', en: 'Planner & Tasks' },
  { id: 'goals', ico: '🎯', ar: 'أهداف', en: 'Goals' },
  { id: 'vision', ico: '🖼️', ar: 'لوحة رؤية', en: 'Vision Board' },
  { id: 'study', ico: '📚', ar: 'دراسة', en: 'Study' },
  { id: 'work', ico: '💼', ar: 'عمل ومشاريع', en: 'Work & Projects' },
  { id: 'journal', ico: '📝', ar: 'يوميات', en: 'Journal' },
  { id: 'media', ico: '🎬', ar: 'كتب وأفلام', en: 'Books & Movies' },
  { id: 'music', ico: '🎵', ar: 'موسيقى', en: 'Music' },
  { id: 'travel', ico: '✈️', ar: 'سفر وأماكن', en: 'Travel & Places' },
  { id: 'fashion', ico: '👗', ar: 'أزياء', en: 'Fashion' },
  { id: 'health', ico: '🌿', ar: 'صحة', en: 'Health & Wellness' },
  { id: 'money', ico: '💰', ar: 'مال', en: 'Finance' },
  { id: 'worship', ico: '🌙', ar: 'عبادة', en: 'Worship' },
  { id: 'hobbies', ico: '🎨', ar: 'هوايات', en: 'Hobbies' }
];

function svgArt(type) {
  if (type === 'cover') return `<svg viewBox="0 0 400 500" xmlns="http://www.w3.org/2000/svg"><defs><linearGradient id="g1" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#fdf2f8"/><stop offset="50%" stop-color="#fbcfe8"/><stop offset="100%" stop-color="#e0f2fe"/></linearGradient></defs><rect width="400" height="500" fill="url(#g1)"/><circle cx="310" cy="110" r="85" fill="#ec4899" opacity="0.18"/><circle cx="80" cy="390" r="110" fill="#06b6d4" opacity="0.16"/><rect x="24" y="24" width="352" height="452" rx="18" fill="none" stroke="#18181b" stroke-width="1.5" opacity="0.3"/><text x="200" y="95" text-anchor="middle" font-family="Georgia,serif" font-size="48" font-weight="900" fill="#18181b">2027</text><text x="200" y="130" text-anchor="middle" font-family="sans-serif" font-size="13" letter-spacing="4" fill="#ec4899" font-weight="700">EDITORIAL ISSUE</text><text x="200" y="275" text-anchor="middle" font-family="Georgia,serif" font-size="38" font-style="italic" fill="#18181b">Aljazi</text><text x="200" y="310" text-anchor="middle" font-family="sans-serif" font-size="12" letter-spacing="2" fill="#52525b">DREAM · CREATE · GRADUATE</text></svg>`;
  if (type === 'ocean') return `<svg viewBox="0 0 400 300" xmlns="http://www.w3.org/2000/svg"><defs><linearGradient id="go" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stop-color="#06b6d4"/><stop offset="100%" stop-color="#0e7490"/></linearGradient></defs><rect width="400" height="300" fill="url(#go)"/><path d="M0 190 Q100 150 200 190 T400 190 L400 300 L0 300 Z" fill="#fff" opacity="0.22"/><path d="M0 220 Q100 185 200 220 T400 220 L400 300 L0 300 Z" fill="#fff" opacity="0.18"/><text x="200" y="120" text-anchor="middle" font-family="Georgia,serif" font-size="36" fill="#fff" font-weight="700">SUMMER</text><text x="200" y="152" text-anchor="middle" font-family="sans-serif" font-size="12" letter-spacing="3" fill="#e0f2fe">OCEAN & TRAVEL</text></svg>`;
  if (type === 'brushes') return `<svg viewBox="0 0 400 300" xmlns="http://www.w3.org/2000/svg"><rect width="400" height="300" fill="#fff7ed"/><rect x="40" y="50" width="90" height="200" rx="45" fill="#ec4899" opacity="0.75"/><rect x="155" y="30" width="90" height="240" rx="45" fill="#06b6d4" opacity="0.65"/><rect x="270" y="70" width="90" height="160" rx="45" fill="#facc15" opacity="0.6"/><text x="200" y="158" text-anchor="middle" font-family="Georgia,serif" font-size="30" fill="#18181b" font-weight="800">CREATE</text></svg>`;
  return `<svg viewBox="0 0 400 300" xmlns="http://www.w3.org/2000/svg"><rect width="400" height="300" fill="#18181b"/><rect x="20" y="20" width="360" height="260" fill="none" stroke="#fce7f3" stroke-width="2" opacity="0.5"/><text x="200" y="145" text-anchor="middle" font-family="Georgia,serif" font-size="34" fill="#fce7f3" font-style="italic">Classic Chic</text><text x="200" y="180" text-anchor="middle" font-family="sans-serif" font-size="12" letter-spacing="3" fill="#ec4899">VISION 2027</text></svg>`;
}

const DEFAULT_STATE = {
  name: 'Aljazi',
  lang: 'ar',
  theme: 'light',
  accent: '#ec4899',
  lowEnergy: false,
  xp: 40,
  coverImg: null,
  hiddenSections: [],
  items: [
    { id: 1, sec: 'tasks', text: 'مراجعة درس الرياضيات بخط اليد', done: false, sample: true, link: '' },
    { id: 2, sec: 'tasks', text: 'المشي 10,000 خطوة اليوم', done: true, sample: true, link: '' },
    { id: 3, sec: 'goals', text: 'التخرج بتفوق واختيار الجامعة الأنسب', done: false, sample: true, link: '' },
    { id: 4, sec: 'goals', text: 'إطلاق هوية مرجان على تيك توك وإنستقرام', done: false, sample: true, link: '' },
    { id: 5, sec: 'vision', text: 'إلهام الصيف والسفر 2027', done: false, sample: true, art: 'ocean', img: null },
    { id: 6, sec: 'vision', text: 'إلهام الألوان والفن والتصميم', done: false, sample: true, art: 'brushes', img: null },
    { id: 7, sec: 'vision', text: 'ستايل كلاسيك أنيق', done: false, sample: true, art: 'classic', img: null },
    { id: 8, sec: 'study', text: 'حل تمارين الفيزياء قبل الاختبار', done: false, sample: true, link: '' },
    { id: 9, sec: 'media', text: 'مشاهدة حلقة أو قراءة فصل من كتاب سيرة', done: false, sample: true, link: 'https://www.youtube.com' },
    { id: 10, sec: 'fashion', text: 'لوحة تنسيقات عبايات في Pinterest', done: false, sample: true, link: 'https://www.pinterest.com' },
    { id: 11, sec: 'health', text: 'تمارين يوغا وتنفس عميق 10 دقائق', done: false, sample: true, link: '' },
    { id: 12, sec: 'travel', text: 'تخطيط رحلة التخرج الصيفية', done: false, sample: true, link: '' }
  ]
};

let state = loadState();
let currentView = 'home';

function loadState() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    return raw ? { ...DEFAULT_STATE, ...JSON.parse(raw) } : structuredClone(DEFAULT_STATE);
  } catch { return structuredClone(DEFAULT_STATE); }
}
function saveState() {
  try { localStorage.setItem(STORAGE_KEY, JSON.stringify(state)); }
  catch { alert(state.lang === 'ar' ? 'مساحة الحفظ في المتصفح ممتلئة، جربي صورة أصغر.' : 'Storage is full, try a smaller image.'); }
}
function t(k) { return I18N[state.lang][k] || k; }
function secTitle(s) { return state.lang === 'ar' ? s.ar : s.en; }

function applyThemeAndLang() {
  document.documentElement.lang = state.lang;
  document.documentElement.dir = state.lang === 'ar' ? 'rtl' : 'ltr';
  document.documentElement.setAttribute('data-theme', state.theme);
  document.documentElement.style.setProperty('--accent', state.accent);
  document.getElementById('headerName').textContent = state.name;
  document.getElementById('langBtn').textContent = state.lang === 'ar' ? 'EN' : 'عربي';
  document.getElementById('themeBtn').textContent = state.theme === 'dark' ? '☀️' : '🌙';
  document.getElementById('lowEnergyBtn').textContent = state.lowEnergy ? t('lowEnergyOn') : t('lowEnergyOff');
  document.querySelectorAll('[data-i18n]').forEach(el => el.textContent = t(el.dataset.i18n));
  document.querySelectorAll('.nav-btn').forEach(b => b.classList.toggle('active', b.dataset.view === currentView));
}

function toggleLang() { state.lang = state.lang === 'ar' ? 'en' : 'ar'; saveState(); render(); }
function toggleTheme() { state.theme = state.theme === 'dark' ? 'light' : 'dark'; saveState(); render(); }
function toggleLowEnergy() { state.lowEnergy = !state.lowEnergy; saveState(); render(); }
function go(view) { currentView = view; render(); window.scrollTo({ top: 0, behavior: 'smooth' }); }

function addXP(n) { state.xp = Math.max(0, state.xp + n); saveState(); }
function getLevel() {
  const lvl = Math.floor(state.xp / 100) + 1;
  const pct = state.xp % 100;
  return { lvl, pct };
}

function toggleDone(id) {
  const it = state.items.find(x => x.id === id);
  if (!it) return;
  it.done = !it.done;
  if (it.done) addXP(15);
  saveState(); render();
}
function delItem(id) {
  state.items = state.items.filter(x => x.id !== id);
  saveState(); render();
}
function addItem(secId) {
  const txt = document.getElementById('newItemText').value.trim();
  const lnk = (document.getElementById('newItemLink')?.value || '').trim();
  if (!txt) return;
  state.items.unshift({
    id: Date.now(), sec: secId, text: txt, done: false, sample: false, link: lnk, art: 'classic', img: null
  });
  addXP(10); saveState(); render();
}
function quickAddLink() {
  const url = document.getElementById('quickUrl').value.trim();
  const title = document.getElementById('quickTitle').value.trim() || (state.lang === 'ar' ? 'رابط محفوظ' : 'Saved Link');
  const sec = document.getElementById('quickSec').value;
  if (!url) return;
  state.items.unshift({ id: Date.now(), sec, text: title, done: false, sample: false, link: url, art: 'brushes', img: null });
  addXP(10); saveState(); render();
}

function triggerImgUpload(targetType, id = null) {
  const inp = document.getElementById('hiddenFileInput');
  inp.onchange = (e) => {
    const file = e.target.files[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onload = () => {
      if (targetType === 'cover') state.coverImg = reader.result;
      else {
        const it = state.items.find(x => x.id === id);
        if (it) it.img = reader.result;
      }
      saveState(); render();
    };
    reader.readAsDataURL(file);
    inp.value = '';
  };
  inp.click();
}
function resetImg(targetType, id = null) {
  if (targetType === 'cover') state.coverImg = null;
  else {
    const it = state.items.find(x => x.id === id);
    if (it) it.img = null;
  }
  saveState(); render();
}

function renderHome() {
  const { lvl, pct } = getLevel();
  const visibleSecs = state.lowEnergy ? SECTIONS.slice(0, 3) : SECTIONS.filter(s => !state.hiddenSections.includes(s.id));
  const coverHTML = state.coverImg ? `<img src="${state.coverImg}" alt="Cover" />` : svgArt('cover');

  return `
    <div class="card cover">
      <div class="cover-art">
        ${coverHTML}
        <div class="img-controls">
          <button onclick="triggerImgUpload('cover')">${t('uploadImg')}</button>
          ${state.coverImg ? `<button onclick="resetImg('cover')">${t('resetImg')}</button>` : ''}
        </div>
      </div>
      <div>
        <div style="font-size:0.8rem;font-weight:700;color:var(--accent);letter-spacing:1.5px;text-transform:uppercase">${t('coverTag')}</div>
        <h1 class="mag-title serif">${state.name}</h1>
        <p class="mag-sub">${t('coverDesc')}</p>
        <div style="background:var(--card);border:1px solid var(--border);border-radius:14px;padding:12px 14px;margin-bottom:14px;">
          <div style="display:flex;justify-content:space-between;font-size:0.88rem;font-weight:700;">
            <span>🌱 ${t('level')} ${lvl}</span>
            <span style="color:var(--accent)">${state.xp} ${t('xp')}</span>
          </div>
          <div class="progress-wrap"><div class="progress-bar" style="width:${pct}%"></div></div>
        </div>
        <div style="display:flex;gap:8px;flex-wrap:wrap;">
          <button class="btn-accent" onclick="go('tasks')">✅ ${secTitle(SECTIONS[0])}</button>
          <button onclick="go('vision')">🖼️ ${secTitle(SECTIONS[2])}</button>
          <button onclick="go('goals')">🎯 ${secTitle(SECTIONS[1])}</button>
        </div>
      </div>
    </div>

    <div class="card">
      <h3 style="margin-bottom:10px;font-size:1rem;">🔗 ${t('quickAddLink')}</h3>
      <div class="form-row">
        <input id="quickTitle" placeholder="${t('placeholderText')}" />
        <input id="quickUrl" placeholder="${t('placeholderLink')}" />
        <select id="quickSec">
          ${SECTIONS.map(s => `<option value="${s.id}">${s.ico} ${secTitle(s)}</option>`).join('')}
        </select>
        <button class="btn-accent" onclick="quickAddLink()">${t('addBtn')}</button>
      </div>
    </div>

    <div class="card">
      <h3 style="margin-bottom:12px;">${state.lowEnergy ? t('topThree') : t('allSections')}</h3>
      <div class="grid-sec">
        ${visibleSecs.map(s => {
          const cnt = state.items.filter(x => x.sec === s.id).length;
          return `<div class="sec-tile" onclick="go('${s.id}')">
            <div class="ico">${s.ico}</div>
            <div style="font-weight:700;font-size:0.9rem;">${secTitle(s)}</div>
            <div class="cnt">${cnt}</div>
          </div>`;
        }).join('')}
      </div>
    </div>
  `;
}

function renderSection(secId) {
  const s = SECTIONS.find(x => x.id === secId);
  const items = state.items.filter(x => x.sec === secId);
  const isVision = secId === 'vision';

  let listHTML = '';
  if (!items.length) {
    listHTML = `<p style="color:var(--muted);text-align:center;padding:24px;">${t('empty')}</p>`;
  } else if (isVision) {
    listHTML = `<div class="vision-grid">${items.map(it => `
      <div class="vision-card">
        <div class="vision-img">
          ${it.img ? `<img src="${it.img}" alt="" />` : svgArt(it.art || 'classic')}
          <div class="img-controls">
            <button onclick="triggerImgUpload('item', ${it.id})">${t('uploadImg')}</button>
            ${it.img ? `<button onclick="resetImg('item', ${it.id})">${t('resetImg')}</button>` : ''}
          </div>
        </div>
        <div class="vision-body">
          <div style="font-weight:700;font-size:0.9rem;">${it.text} ${it.sample ? `<span class="badge">${t('sample')}</span>` : ''}</div>
          <div style="margin-top:8px;display:flex;justify-content:flex-end;">
            <button onclick="delItem(${it.id})" style="padding:3px 8px;font-size:0.75rem;">🗑️</button>
          </div>
        </div>
      </div>`).join('')}</div>`;
  } else {
    listHTML = items.map(it => `
      <div class="item ${it.done ? 'done' : ''}">
        <div style="display:flex;align-items:flex-start;gap:10px;flex:1;">
          <input type="checkbox" ${it.done ? 'checked' : ''} onchange="toggleDone(${it.id})" style="min-width:18px;width:18px;height:18px;margin-top:3px;flex:0;" />
          <div>
            <div class="item-text" style="font-weight:600;">${it.text} ${it.sample ? `<span class="badge">${t('sample')}</span>` : ''}</div>
            ${it.link ? `<a href="${it.link}" target="_blank" style="color:var(--accent);font-size:0.8rem;">🔗 ${it.link}</a>` : ''}
          </div>
        </div>
        <button onclick="delItem(${it.id})" style="padding:4px 8px;">🗑️</button>
      </div>`).join('');
  }

  return `
    <div class="card">
      <div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:14px;flex-wrap:wrap;gap:8px;">
        <h2>${s.ico} ${secTitle(s)}</h2>
        <button onclick="go('home')">${t('backHome')}</button>
      </div>
      <div class="form-row">
        <input id="newItemText" placeholder="${t('placeholderText')}" />
        ${isVision ? '' : `<input id="newItemLink" placeholder="${t('placeholderLink')}" />`}
        <button class="btn-accent" onclick="addItem('${secId}')">${t('addBtn')}</button>
      </div>
      ${listHTML}
    </div>
  `;
}

function renderSettings() {
  const colors = ['#ec4899', '#e11d48', '#06b6d4', '#8b5cf6', '#18181b'];
  return `
    <div class="card">
      <h2 style="margin-bottom:14px;">⚙️ ${t('settingsTitle')}</h2>
      <div style="margin-bottom:14px;">
        <label style="display:block;font-weight:700;margin-bottom:6px;">${t('nameLabel')}</label>
        <input value="${state.name}" oninput="state.name=this.value;saveState();document.getElementById('headerName').textContent=this.value;" />
      </div>
      <div style="margin-bottom:18px;">
        <label style="display:block;font-weight:700;margin-bottom:8px;">${t('colorLabel')}</label>
        <div style="display:flex;gap:10px;align-items:center;flex-wrap:wrap;">
          ${colors.map(c => `<span class="color-dot" style="background:${c}" onclick="state.accent='${c}';saveState();applyThemeAndLang();"></span>`).join('')}
          <input type="color" value="${state.accent}" onchange="state.accent=this.value;saveState();applyThemeAndLang();" style="min-width:44px;width:44px;height:34px;padding:2px;flex:0;" />
        </div>
      </div>
      <div style="display:flex;gap:10px;flex-wrap:wrap;">
        <button class="btn-accent" onclick="downloadBackup()">${t('backupBtn')}</button>
        <button onclick="restoreBackup()">${t('restoreBtn')}</button>
        <button onclick="clearSamples()" style="color:#dc2626;border-color:#fca5a5;">${t('clearSamplesBtn')}</button>
      </div>
    </div>
  `;
}

function downloadBackup() {
  const blob = new Blob([JSON.stringify(state, null, 2)], { type: 'application/json' });
  const a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = `aljazi-2027-backup.json`;
  a.click();
}
function restoreBackup() {
  const inp = document.getElementById('backupFileInput');
  inp.onchange = (e) => {
    const file = e.target.files[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onload = () => {
      try { state = { ...DEFAULT_STATE, ...JSON.parse(reader.result) }; saveState(); render(); }
      catch { alert(state.lang === 'ar' ? 'ملف النسخة غير صالح.' : 'Invalid backup file.'); }
    };
    reader.readAsText(file);
    inp.value = '';
  };
  inp.click();
}
function clearSamples() {
  state.items = state.items.filter(x => !x.sample);
  saveState(); render();
}

function render() {
  applyThemeAndLang();
  const app = document.getElementById('app');
  if (currentView === 'home') app.innerHTML = renderHome();
  else if (currentView === 'settings') app.innerHTML = renderSettings();
  else app.innerHTML = renderSection(currentView);
}

render();
</script>
</body>
</html>