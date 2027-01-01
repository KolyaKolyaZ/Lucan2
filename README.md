# Lucan2
Shop
<!DOCTYPE html>
<html lang="uk">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Lucan Barber Tracker</title>
  <meta name="theme-color" content="#111827" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="Lucan Barber" />
  <link id="pwa-manifest" rel="manifest" href="" />
  <style>
    :root {
      --bg: #0f172a;
      --card: #1e293b;
      --card-2: #0b1220;
      --text: #f8fafc;
      --muted: #94a3b8;
      --accent: #f59e0b;
      --accent-2: #10b981;
      --danger: #ef4444;
      --border: #334155;
      --radius: 14px;
    }
    * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      padding-bottom: 84px;
    }
    header {
      position: sticky;
      top: 0;
      z-index: 20;
      background: rgba(15, 23, 42, 0.94);
      backdrop-filter: blur(10px);
      border-bottom: 1px solid var(--border);
      padding: 14px 16px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
    }
    header h1 { margin: 0; font-size: 18px; font-weight: 700; }
    header small { display: block; color: var(--muted); font-size: 12px; }
    .header-actions { display: flex; gap: 8px; }
    button, input, select {
      font: inherit;
      border-radius: 10px;
      border: 1px solid var(--border);
      background: var(--card-2);
      color: var(--text);
      padding: 10px 12px;
    }
    button { cursor: pointer; font-weight: 600; }
    button.primary { background: var(--accent); color: #111827; border-color: var(--accent); }
    button.success { background: var(--accent-2); color: #052e16; border-color: var(--accent-2); }
    button.danger { background: rgba(239, 68, 68, 0.16); color: #fca5a5; border-color: rgba(239, 68, 68, 0.4); }
    button.ghost { background: var(--card); }
    main { max-width: 780px; margin: 0 auto; padding: 16px; }
    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 16px;
      margin-bottom: 14px;
    }
    .grid-2 { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 10px; }
    .grid-3 { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 10px; }
    @media (max-width: 600px) { .grid-2, .grid-3 { grid-template-columns: 1fr; } }
    .kpi-label { color: var(--muted); font-size: 12px; }
    .kpi-val { font-size: 22px; font-weight: 800; margin-top: 4px; }
    .masked { filter: blur(7px); user-select: none; }
    .row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 10px 0;
      border-bottom: 1px solid rgba(148, 163, 184, 0.15);
      gap: 10px;
    }
    .row:last-child { border-bottom: none; }
    .muted { color: var(--muted); font-size: 13px; }
    label { display: block; font-size: 12px; color: var(--muted); margin-bottom: 4px; }
    .field { margin-bottom: 10px; }
    .tab-panel { display: none; }
    .tab-panel.active { display: block; }
    nav.bottom-nav {
      position: fixed;
      bottom: 0; left: 0; right: 0;
      z-index: 30;
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      background: var(--card-2);
      border-top: 1px solid var(--border);
    }
    nav.bottom-nav button {
      border: none;
      border-radius: 0;
      background: transparent;
      color: var(--muted);
      padding: 12px 4px;
      font-size: 12px;
    }
    nav.bottom-nav button.active {
      color: var(--accent);
      background: rgba(245, 158, 11, 0.08);
    }
    .badge {
      display: inline-block;
      padding: 2px 8px;
      border-radius: 999px;
      font-size: 11px;
      background: rgba(16, 185, 129, 0.18);
      color: #6ee7b7;
    }
    .pin-box { max-width: 340px; margin: 24px auto; text-align: center; }
    .status-dot { display: inline-block; width: 8px; height: 8px; border-radius: 50%; background: var(--accent-2); margin-right: 6px; }
  </style>
</head>
<body>
  <header>
    <div>
      <h1>Lucan Barber Tracker</h1>
      <small><span class="status-dot" id="sync-dot"></span><span id="sync-status">Локально (localStorage)</span></small>
    </div>
    <div class="header-actions">
      <button class="ghost" id="btn-privacy" onclick="togglePrivacy()">Приватність</button>
      <button class="ghost" onclick="syncPull()">Синхр.</button>
    </div>
  </header>

  <main>
    <!-- КАСА / ЗАПИСИ -->
    <section id="tab-pos" class="tab-panel active">
      <div class="grid-3">
        <div class="card">
          <div class="kpi-label">Виручка (сьогодні)</div>
          <div class="kpi-val priv" id="kpi-rev">€0.00</div>
        </div>
        <div class="card">
          <div class="kpi-label">Витрати (сьогодні)</div>
          <div class="kpi-val priv" id="kpi-exp">€0.00</div>
        </div>
        <div class="card">
          <div class="kpi-label">ПДВ / VAT (13.5%)</div>
          <div class="kpi-val priv" id="kpi-vat">€0.00</div>
        </div>
      </div>

      <div class="card">
        <h3 style="margin-top:0">Новий запис</h3>
        <div class="grid-2">
          <div class="field">
            <label>Тип</label>
            <select id="entry-type">
              <option value="income">Послуга / Виручка</option>
              <option value="expense">Витрата</option>
            </select>
          </div>
          <div class="field">
            <label>Майстер / Категорія</label>
            <input id="entry-staff" list="staff-list" placeholder="Напр. Veysel / Оренда" />
            <datalist id="staff-list">
              <option value="Veysel Al"></option>
              <option value="Gulzada"></option>
              <option value="Oksana"></option>
              <option value="Nicole"></option>
              <option value="Elizabeth"></option>
              <option value="Ying Yi"></option>
              <option value="Матеріали"></option>
              <option value="Оренда"></option>
            </datalist>
          </div>
          <div class="field">
            <label>Сума (€)</label>
            <input id="entry-amount" type="number" step="0.01" min="0" placeholder="25.00" />
          </div>
          <div class="field">
            <label>Оплата</label>
            <select id="entry-method">
              <option value="card">Картка</option>
              <option value="cash">Готівка</option>
            </select>
          </div>
        </div>
        <div class="field">
          <label>Нотатка</label>
          <input id="entry-note" placeholder="Стрижка / борода / закупівля" />
        </div>
        <button class="primary" style="width:100%" onclick="addEntry()">Зберегти запис</button>
      </div>

      <div class="card">
        <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px">
          <h3 style="margin:0">Останні записи</h3>
          <span class="badge" id="entry-count">0</span>
        </div>
        <div id="entries-list"></div>
      </div>
    </section>

    <!-- ЗВІТИ (PIN) -->
    <section id="tab-reports" class="tab-panel">
      <div id="reports-lock" class="card pin-box">
        <h3>PIN-доступ до звітів</h3>
        <p class="muted">Введіть PIN (за замовчуванням 1234)</p>
        <input id="pin-reports-input" type="password" inputmode="numeric" maxlength="8" placeholder="PIN" style="width:100%;text-align:center;margin-bottom:10px" />
        <button class="primary" style="width:100%" onclick="unlockSection('reports')">Розблокувати</button>
      </div>
      <div id="reports-content" style="display:none">
        <div class="card">
          <div style="display:flex;justify-content:space-between;align-items:center">
            <h3 style="margin:0">Підсумок за період</h3>
            <button class="ghost" onclick="lockAll()">Заблокувати</button>
          </div>
          <div id="report-summary" style="margin-top:12px"></div>
        </div>
        <div class="card">
          <h3 style="margin-top:0">Експорт / Резервна копія</h3>
          <div class="grid-2">
            <button class="ghost" onclick="exportCSV()">Завантажити CSV</button>
            <button class="danger" onclick="clearLocalData()">Очистити локальні дані</button>
          </div>
        </div>
      </div>
    </section>

    <!-- ЗАРПЛАТА (PIN) -->
    <section id="tab-payroll" class="tab-panel">
      <div id="payroll-lock" class="card pin-box">
        <h3>PIN-доступ до зарплат</h3>
        <p class="muted">Введіть PIN (за замовчуванням 1234)</p>
        <input id="pin-payroll-input" type="password" inputmode="numeric" maxlength="8" placeholder="PIN" style="width:100%;text-align:center;margin-bottom:10px" />
        <button class="primary" style="width:100%" onclick="unlockSection('payroll')">Розблокувати</button>
      </div>
      <div id="payroll-content" style="display:none">
        <div class="card">
          <div style="display:flex;justify-content:space-between;align-items:center">
            <h3 style="margin:0">Розрахунок по майстрах</h3>
            <button class="ghost" onclick="lockAll()">Заблокувати</button>
          </div>
          <div class="field" style="margin-top:12px">
            <label>Відсоток комісії майстра (%)</label>
            <input id="commission-rate" type="number" min="0" max="100" value="50" onchange="renderAll()" />
          </div>
          <div id="payroll-list"></div>
        </div>
      </div>
    </section>

    <!-- НАЛАШТУВАННЯ (PIN) -->
    <section id="tab-settings" class="tab-panel">
      <div id="settings-lock" class="card pin-box">
        <h3>PIN-доступ до налаштувань</h3>
        <p class="muted">Введіть PIN (за замовчуванням 1234)</p>
        <input id="pin-settings-input" type="password" inputmode="numeric" maxlength="8" placeholder="PIN" style="width:100%;text-align:center;margin-bottom:10px" />
        <button class="primary" style="width:100%" onclick="unlockSection('settings')">Розблокувати</button>
      </div>
      <div id="settings-content" style="display:none">
        <div class="card">
          <h3 style="margin-top:0">Безпека та ПДВ</h3>
          <div class="grid-2">
            <div class="field">
              <label>Новий PIN</label>
              <input id="cfg-pin" type="password" inputmode="numeric" placeholder="1234" />
            </div>
            <div class="field">
              <label>Ставка VAT (%)</label>
              <input id="cfg-vat" type="number" step="0.1" value="13.5" />
            </div>
          </div>
          <button class="success" onclick="saveSettings()">Зберегти налаштування</button>
        </div>

        <div class="card">
          <h3 style="margin-top:0">Хмарна синхронізація (Firebase Realtime DB)</h3>
          <p class="muted">Вкажіть однаковий URL бази та кімнату на 2–3 телефонах.</p>
          <div class="field">
            <label>Database URL (без слеша в кінці)</label>
            <input id="cfg-fb-url" placeholder="https://your-project-default-rtdb.europe-west1.firebasedatabase.app" />
          </div>
          <div class="field">
            <label>Кімната / Ключ</label>
            <input id="cfg-fb-room" placeholder="lucan-barber-2027" />
          </div>
          <div class="grid-2">
            <button class="primary" onclick="saveSettings()">Зберегти хмару</button>
            <button class="ghost" onclick="syncPush()">Відправити в хмару</button>
          </div>
        </div>
      </div>
    </section>
  </main>

  <nav class="bottom-nav">
    <button class="active" data-tab="pos" onclick="switchTab('pos', this)">Каса</button>
    <button data-tab="reports" onclick="switchTab('reports', this)">Звіти</button>
    <button data-tab="payroll" onclick="switchTab('payroll', this)">Зарплати</button>
    <button data-tab="settings" onclick="switchTab('settings', this)">Налаштування</button>
  </nav>

  <script>
    const STORAGE_KEY = 'lucan_barber_tracker_v1';
    const DEFAULT_STATE = {
      pin: '1234',
      vatRate: 13.5,
      privacy: false,
      fbUrl: '',
      fbRoom: 'lucan-barber',
      entries: []
    };

    let state = loadState();
    let unlocked = { reports: false, payroll: false, settings: false };

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        return raw ? { ...DEFAULT_STATE, ...JSON.parse(raw) } : { ...DEFAULT_STATE };
      } catch {
        return { ...DEFAULT_STATE };
      }
    }

    function saveState() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
    }

    function switchTab(tab, btn) {
      document.querySelectorAll('.tab-panel').forEach(el => el.classList.remove('active'));
      document.getElementById('tab-' + tab).classList.add('active');
      document.querySelectorAll('nav.bottom-nav button').forEach(b => b.classList.remove('active'));
      if (btn) btn.classList.add('active');
      renderAll();
    }

    function unlockSection(section) {
      const input = document.getElementById('pin-' + section + '-input');
      if (input.value === state.pin) {
        unlocked[section] = true;
        input.value = '';
        renderLocks();
        renderAll();
      } else {
        alert('Невірний PIN');
      }
    }

    function lockAll() {
      unlocked = { reports: false, payroll: false, settings: false };
      renderLocks();
    }

    function renderLocks() {
      ['reports', 'payroll', 'settings'].forEach(sec => {
        document.getElementById(sec + '-lock').style.display = unlocked[sec] ? 'none' : 'block';
        document.getElementById(sec + '-content').style.display = unlocked[sec] ? 'block' : 'none';
      });
    }

    function togglePrivacy() {
      state.privacy = !state.privacy;
      saveState();
      renderAll();
    }

    function addEntry() {
      const type = document.getElementById('entry-type').value;
      const staff = (document.getElementById('entry-staff').value || 'Загальне').trim();
      const amount = parseFloat(document.getElementById('entry-amount').value);
      const method = document.getElementById('entry-method').value;
      const note = (document.getElementById('entry-note').value || '').trim();
      if (!amount || amount <= 0) return alert('Введіть коректну суму');

      state.entries.unshift({
        id: Date.now().toString(36) + Math.random().toString(36).slice(2, 6),
        ts: new Date().toISOString(),
        type, staff, amount, method, note
      });
      saveState();
      document.getElementById('entry-amount').value = '';
      document.getElementById('entry-note').value = '';
      renderAll();
      if (state.fbUrl) syncPush(true);
    }

    function deleteEntry(id) {
      state.entries = state.entries.filter(e => e.id !== id);
      saveState();
      renderAll();
    }

    function saveSettings() {
      const newPin = document.getElementById('cfg-pin').value.trim();
      const newVat = parseFloat(document.getElementById('cfg-vat').value);
      const fbUrl = document.getElementById('cfg-fb-url').value.trim().replace(/\/+$/, '');
      const fbRoom = (document.getElementById('cfg-fb-room').value.trim() || 'lucan-barber').replace(/[^a-zA-Z0-9_-]/g, '');
      if (newPin) state.pin = newPin;
      if (!isNaN(newVat) && newVat >= 0) state.vatRate = newVat;
      state.fbUrl = fbUrl;
      state.fbRoom = fbRoom;
      document.getElementById('cfg-pin').value = '';
      saveState();
      alert('Налаштування збережено');
      renderAll();
    }

    async function syncPush(silent = false) {
      if (!state.fbUrl) return silent || alert('Вкажіть Firebase Database URL у Налаштуваннях');
      const url = `${state.fbUrl}/rooms/${state.fbRoom}.json`; try { const res = await fetch(url, { method: 'PUT', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ updatedAt: new Date().toISOString(), entries: state.entries }) }); if (!res.ok) throw new Error('HTTP ' + res.status); document.getElementById('sync-status').textContent = 'Хмара оновлена'; if (!silent) alert('Дані відправлено в хмару'); } catch (e) { document.getElementById('sync-status').textContent = 'Помилка синхр.'; if (!silent) alert('Помилка синхронізації: ' + e.message); } }  async function syncPull() { if (!state.fbUrl) return alert('Вкажіть Firebase Database URL у Налаштуваннях'); const url = `${state.fbUrl}/rooms/${state.fbRoom}.json`; try { const res = await fetch(url); if (!res.ok) throw new Error('HTTP ' + res.status); const data = await res.json(); if (data && Array.isArray(data.entries)) { const map = new Map(); [...data.entries, ...state.entries].forEach(item => map.set(item.id, item)); state.entries = Array.from(map.values()).sort((a, b) => b.ts.localeCompare(a.ts)); saveState(); renderAll(); document.getElementById('sync-status').textContent = 'Синхронізовано'; } } catch (e) { alert('Не вдалося завантажити з хмари: ' + e.message); } }  function exportCSV() { const rows = [['id', 'date', 'type', 'staff', 'amount', 'method', 'note']]; state.entries.forEach(e => rows.push([e.id, e.ts, e.type, e.staff, e.amount, e.method, e.note])); const csv = rows.map(r => r.map(v => `"${String(v ?? '').replace(/"/g, '""')}"`).join(',')).join('\n');
      const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
      const a = document.createElement('a');
      a.href = URL.createObjectURL(blob);
      a.download = `lucan-barber-${new Date().toISOString().slice(0, 10)}.csv`; a.click(); }  function clearLocalData() { if (!confirm('Видалити всі локальні записи?')) return; state.entries = []; saveState(); renderAll(); }  function fmt(n) { return '€' + Number(n \vert{}\vert{} 0).toFixed(2); }  function renderAll() { const today = new Date().toISOString().slice(0, 10); const todayEntries = state.entries.filter(e => e.ts.slice(0, 10) === today); const rev = todayEntries.filter(e => e.type === 'income').reduce((s, e) => s + e.amount, 0); const exp = todayEntries.filter(e => e.type === 'expense').reduce((s, e) => s + e.amount, 0); const vat = rev * (state.vatRate / 100);  document.getElementById('kpi-rev').textContent = fmt(rev); document.getElementById('kpi-exp').textContent = fmt(exp); document.getElementById('kpi-vat').textContent = fmt(vat); document.getElementById('entry-count').textContent = state.entries.length;  document.querySelectorAll('.priv').forEach(el => { el.classList.toggle('masked', state.privacy); }); document.getElementById('btn-privacy').textContent = state.privacy ? 'Показати' : 'Приватність'; document.getElementById('sync-status').textContent = state.fbUrl ? `Хмара: ${state.fbRoom}` : 'Локально (localStorage)';

      const list = document.getElementById('entries-list');
      if (!state.entries.length) {
        list.innerHTML = '<p class="muted">Записів ще немає.</p>';
      } else {
        list.innerHTML = state.entries.slice(0, 40).map(e => `
          <div class="row">
            <div>
              <strong>${e.type === 'income' ? '+' : '-'}${fmt(e.amount)}</strong>
              <span class="muted">· ${e.staff} ·${e.method === 'card' ? 'Картка' : 'Готівка'}</span>
              <div class="muted">${e.note \vert{}\vert{} ''} ·${new Date(e.ts).toLocaleString('uk-UA')}</div>
            </div>
            <button class="danger" onclick="deleteEntry('${e.id}')">×</button>
          </div>
        `).join('');
      }

      if (unlocked.reports) {
        const totalRev = state.entries.filter(e => e.type === 'income').reduce((s, e) => s + e.amount, 0);
        const totalExp = state.entries.filter(e => e.type === 'expense').reduce((s, e) => s + e.amount, 0);
        const totalVat = totalRev * (state.vatRate / 100);
        document.getElementById('report-summary').innerHTML = `
          <div class="row"><span>Загальна виручка</span><strong>${fmt(totalRev)}</strong></div>
          <div class="row"><span>Загальні витрати</span><strong>${fmt(
