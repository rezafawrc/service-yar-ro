<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="theme-color" content="#0f172a" />
  <title>سرویس‌یار RO</title>
  <style>
    :root {
      --bg: #0b1220;
      --panel: #131c2e;
      --panel-2: #19253d;
      --text: #e2e8f0;
      --muted: #94a3b8;
      --accent: #06b6d4;
      --accent-2: #14b8a6;
      --ok: #22c55e;
      --warn: #f59e0b;
      --bad: #ef4444;
      --border: #27354f;
    }
    * { box-sizing: border-box; font-family: Tahoma, "Vazirmatn", sans-serif; }
    body {
      margin: 0;
      background: var(--bg);
      color: var(--text);
      padding-bottom: 76px;
    }
    header {
      position: sticky;
      top: 0;
      z-index: 20;
      background: rgba(15, 23, 42, 0.96);
      border-bottom: 1px solid var(--border);
      padding: 12px 16px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
    }
    header h1 { margin: 0; font-size: 1.05rem; color: #f8fafc; }
    header small { color: var(--muted); display: block; font-size: 0.75rem; }
    .container { max-width: 780px; margin: 0 auto; padding: 14px; }
    .card {
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 14px;
      margin-bottom: 12px;
    }
    .card h2 { margin: 0 0 10px; font-size: 0.98rem; color: #67e8f9; }
    .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(170px, 1fr)); gap: 10px; }
    label { display: block; font-size: 0.8rem; color: var(--muted); margin-bottom: 4px; }
    input, select, textarea {
      width: 100%;
      background: var(--panel-2);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 9px 10px;
      font-size: 0.9rem;
    }
    textarea { min-height: 74px; resize: vertical; }
    button {
      background: var(--accent);
      color: #042f2e;
      border: none;
      border-radius: 10px;
      padding: 9px 13px;
      font-weight: 700;
      cursor: pointer;
      font-size: 0.86rem;
    }
    button.secondary { background: var(--panel-2); color: var(--text); border: 1px solid var(--border); }
    button.danger { background: #7f1d1d; color: #fecaca; }
    button.small { padding: 5px 9px; font-size: 0.78rem; }
    .row { display: flex; gap: 8px; flex-wrap: wrap; align-items: center; }
    .mode-switch { display: inline-flex; background: var(--panel-2); border-radius: 10px; padding: 3px; border: 1px solid var(--border); }
    .mode-switch button { background: transparent; color: var(--muted); padding: 6px 10px; }
    .mode-switch button.active { background: var(--accent-2); color: #042f2e; }
    .pill { display: inline-block; padding: 3px 8px; border-radius: 999px; font-size: 0.75rem; background: var(--panel-2); border: 1px solid var(--border); }
    .ok { color: var(--ok); }
    .warn { color: var(--warn); }
    .bad { color: var(--bad); }
    .item-row {
      display: flex; justify-content: space-between; align-items: center; gap: 8px;
      padding: 8px 10px; background: var(--panel-2); border-radius: 10px; margin-top: 6px;
      border: 1px solid var(--border);
    }
    .stats { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; }
    .stat { background: var(--panel-2); border: 1px solid var(--border); border-radius: 10px; padding: 10px; text-align: center; }
    .stat strong { display: block; font-size: 1rem; color: #67e8f9; margin-top: 3px; }
    nav.bottom {
      position: fixed; bottom: 0; left: 0; right: 0; z-index: 30;
      background: #0f172a; border-top: 1px solid var(--border);
      display: grid; grid-template-columns: repeat(5, 1fr);
    }
    nav.bottom button {
      background: transparent; color: var(--muted); border-radius: 0; padding: 10px 4px; font-size: 0.76rem;
    }
    nav.bottom button.active { color: #67e8f9; border-top: 2px solid var(--accent); }
    .tab { display: none; }
    .tab.active { display: block; }
    .invoice-box {
      background: #ffffff; color: #0f172a; border-radius: 12px; padding: 16px; margin-top: 10px;
    }
    .invoice-box table { width: 100%; border-collapse: collapse; margin-top: 10px; font-size: 0.86rem; }
    .invoice-box th, .invoice-box td { border: 1px solid #cbd5e1; padding: 6px 8px; text-align: right; }
    @media print {
      header, nav.bottom, .no-print { display: none !important; }
      body { background: #fff; color: #000; padding: 0; }
      .container { max-width: 100%; padding: 0; }
      .card { border: none; padding: 0; background: #fff; }
    }
  </style>
</head>
<body>
  <header>
    <div>
      <h1 id="hdr-brand">سرویس‌یار RO</h1>
      <small id="hdr-meta">مدیریت سرویس، انبار و فاکتور</small>
    </div>
    <div class="mode-switch no-print">
      <button type="button" id="btn-home" class="active" onclick="setMode('home')">خانگی</button>
      <button type="button" id="btn-cafe" onclick="setMode('cafe')">کافه (+۳۵٪)</button>
    </div>
  </header>

  <main class="container">
    <!-- 1. ثبت سرویس -->
    <section id="tab-service" class="tab active">
      <div class="card">
        <h2>ثبت سرویس جدید</h2>
        <div class="grid">
          <div>
            <label>عنوان احترام</label>
            <select id="svc-honorific">
              <option value="آقای">آقای</option>
              <option value="خانم">خانم</option>
              <option value="مدیریت محترم">مدیریت محترم</option>
              <option value="">بدون عنوان</option>
            </select>
          </div>
          <div>
            <label>نام مشتری / کافه</label>
            <input id="svc-name" placeholder="مثلاً کافه آوا یا رضایی" />
          </div>
          <div>
            <label>شماره تماس</label>
            <input id="svc-phone" placeholder="09..." />
          </div>
          <div>
            <label>تاریخ سرویس (<span id="svc-date-shamsi">-</span>)</label>
            <input type="date" id="svc-date" onchange="updateDatePreview()" />
          </div>
          <div>
            <label>دوره یادآوری بعدی (ماه)</label>
            <input type="number" id="svc-interval" value="6" min="1" max="24" />
          </div>
          <div>
            <label>اجرت پایه (تومان)</label>
            <input type="number" id="svc-labor" value="450000" step="10000" oninput="renderCalc()" />
          </div>
        </div>

        <div class="grid" style="margin-top:10px;">
          <div>
            <label>TDS ورودی (ppm)</label>
            <input type="number" id="svc-tds-in" oninput="renderDiag()" />
          </div>
          <div>
            <label>TDS خروجی (ppm)</label>
            <input type="number" id="svc-tds-out" oninput="renderDiag()" />
          </div>
          <div>
            <label>فشار باد مخزن (psi)</label>
            <input type="number" id="svc-tank" step="0.5" oninput="renderDiag()" />
          </div>
          <div>
            <label>فشار پمپ (psi)</label>
            <input type="number" id="svc-pump" oninput="renderDiag()" />
          </div>
        </div>
        <div id="diag-status" class="pill" style="margin-top:8px;">وضعیت فنی: منتظر ثبت اعداد</div>
      </div>

      <div class="card">
        <h2>اقلام مصرفی انبار</h2>
        <div class="row no-print">
          <select id="svc-item-select" style="flex:1; min-width:200px;"></select>
          <input type="number" id="svc-item-qty" value="1" min="1" style="width:76px;" />
          <button type="button" onclick="addUsedItem()">افزودن</button>
        </div>
        <div id="used-items-list"></div>
      </div>

      <div class="card">
        <h2>توضیحات فنی و جمع‌بندی</h2>
        <textarea id="svc-notes" placeholder="توضیحات شیر میکس، کربن‌گیری، وضعیت بویلر یا یادداشت تحویل..."></textarea>
        <div class="stats" style="margin-top:10px;">
          <div class="stat">هزینه قطعات<strong id="calc-parts">0</strong></div>
          <div class="stat">جمع فاکتور<strong id="calc-total">0</strong></div>
          <div class="stat">سود تخمینی<strong id="calc-profit">0</strong></div>
        </div>
        <div class="row no-print" style="margin-top:12px;">
          <button type="button" onclick="saveService()">ثبت سرویس و صدور فاکتور</button>
          <button type="button" class="secondary" onclick="clearServiceForm()">پاک کردن فرم</button>
        </div>
      </div>
    </section>

    <!-- 2. یادآوری -->
    <section id="tab-reminders" class="tab">
      <div class="card">
        <h2>یادآوری سرویس مشتریان</h2>
        <div id="reminders-list"></div>
      </div>
    </section>

    <!-- 3. انبار -->
    <section id="tab-inventory" class="tab">
      <div class="card">
        <h2>افزودن آیتم جدید به انبار</h2>
        <div class="grid">
          <div><label>نام آیتم</label><input id="inv-name" placeholder="مثلاً فیلتر جامبو PP" /></div>
          <div><label>دسته</label><input id="inv-cat" placeholder="پیش‌تصفیه / کافه / قطعه" /></div>
          <div><label>موجودی</label><input type="number" id="inv-qty" value="5" min="0" /></div>
          <div><label>قیمت خرید (تومان)</label><input type="number" id="inv-buy" value="120000" /></div>
          <div><label>قیمت فروش (تومان)</label><input type="number" id="inv-sell" value="220000" /></div>
        </div>
        <button type="button" style="margin-top:10px;" onclick="addInventoryItem()">ذخیره در انبار</button>
      </div>
      <div class="card">
        <h2>موجودی فعلی انبار</h2>
        <div id="inventory-list"></div>
      </div>
    </section>

    <!-- 4. عیب‌یابی -->
    <section id="tab-troubleshoot" class="tab">
      <div class="card">
        <h2>استانداردها و عیب‌یابی سریع</h2>
        <div class="item-row"><div><strong>TDS خانگی:</strong> ۳۰–۷۰ ppm | <strong>کافه:</strong> ۷۰–۱۲۰ ppm (بهینه ۹۰–۱۰۰)</div></div>
        <div class="item-row"><div><strong>باد مخزن (خالی):</strong> ۵–۷ psi | <strong>فشار پمپ:</strong> ۷۰–۱۰۰ psi</div></div>
        <div class="item-row"><div><strong>TDS بالا:</strong> چک شیر میکس، اورینگ هوزینگ ممبران یا تعویض ممبران</div></div>
        <div class="item-row"><div><strong>پمپ قطع نمی‌شود:</strong> چک سوئیچ فشار بالا، شیر یک‌طرفه یا چهارراهی</div></div>
      </div>
    </section>

    <!-- 5. فاکتور و بکاپ -->
    <section id="tab-invoice" class="tab">
      <div class="card no-print">
        <h2>مشخصات کسب‌وکار من</h2>
        <div class="grid">
          <div><label>نام برند</label><input id="prof-brand" oninput="saveProfile()" /></div>
          <div><label>نام تکنسین</label><input id="prof-tech" oninput="saveProfile()" /></div>
          <div><label>شماره تماس</label><input id="prof-phone" oninput="saveProfile()" /></div>
          <div><label>شهر</label><input id="prof-city" oninput="saveProfile()" /></div>
        </div>
      </div>

      <div class="card no-print">
        <h2>سوابق و بکاپ</h2>
        <div class="row">
          <select id="invoice-select" style="flex:1; min-width:220px;" onchange="renderInvoice()"></select>
          <button type="button" onclick="window.print()">چاپ / PDF</button>
          <button type="button" class="secondary" onclick="exportCSV()">خروجی CSV</button>
          <button type="button" class="secondary" onclick="exportJSON()">بکاپ JSON</button>
          <label class="pill" style="cursor:pointer;">
            بازیابی JSON <input type="file" accept=".json" style="display:none;" onchange="importJSON(event)" />
          </label>
        </div>
      </div>

      <div id="invoice-preview" class="invoice-box"></div>
    </section>
  </main>

  <nav class="bottom">
    <button type="button" class="active" onclick="switchTab('service', this)">ثبت سرویس</button>
    <button type="button" onclick="switchTab('reminders', this)">یادآوری</button>
    <button type="button" onclick="switchTab('inventory', this)">انبار</button>
    <button type="button" onclick="switchTab('troubleshoot', this)">عیب‌یابی</button>
    <button type="button" onclick="switchTab('invoice', this)">فاکتور</button>
  </nav>

  <script>
    const STORAGE_KEY = "service_yar_ro_v1";
    const defaultData = {
      mode: "home",
      profile: { brand: "سرویس‌یار RO", tech: "", phone: "", city: "" },
      inventory: [
        { id: "i1", name: "پک پیش‌تصفیه ۳ مرحله", cat: "پیش‌تصفیه", qty: 10, buy: 260000, sell: 480000 },
        { id: "i2", name: "فیلتر جامبو PP", cat: "کافه", qty: 6, buy: 220000, sell: 390000 },
        { id: "i3", name: "ممبران RO", cat: "غشا", qty: 4, buy: 650000, sell: 1150000 },
        { id: "i4", name: "پست‌کربن + مینرال", cat: "مرحله ۵-۶", qty: 8, buy: 240000, sell: 440000 }
      ],
      records: []
    };

    let state = loadState();
    let usedItems = [];

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return structuredClone(defaultData);
        const parsed = JSON.parse(raw);
        return {
          mode: parsed.mode || "home",
          profile: { ...defaultData.profile, ...(parsed.profile || {}) },
          inventory: Array.isArray(parsed.inventory) ? parsed.inventory : defaultData.inventory,
          records: Array.isArray(parsed.records) ? parsed.records : []
        };
      } catch {
        return structuredClone(defaultData);
      }
    }

    function saveState() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
    }

    function todayISO() {
      return new Date().toISOString().slice(0, 10);
    }

    function addMonths(dateStr, months) {
      const base = new Date((dateStr || todayISO()) + "T12:00:00");
      base.setMonth(base.getMonth() + Number(months || 6));
      return base.toISOString().slice(0, 10);
    }

    function toShamsi(dateStr) {
      if (!dateStr) return "-";
      const d = new Date(dateStr + "T12:00:00");
      if (Number.isNaN(d.getTime())) return dateStr;
      try {
        return new Intl.DateTimeFormat("fa-IR-u-ca-persian", {
          year: "numeric", month: "2-digit", day: "2-digit"
        }).format(d);
      } catch {
        return dateStr;
      }
    }

    function fmt(n) {
      return Number(n || 0).toLocaleString("fa-IR") + " تومان";
    }

    function setMode(mode) {
      state.mode = mode;
      document.getElementById("btn-home").classList.toggle("active", mode === "home");
      document.getElementById("btn-cafe").classList.toggle("active", mode === "cafe");
      if (mode === "cafe") {
        document.getElementById("svc-honorific").value = "مدیریت محترم";
        document.getElementById("svc-interval").value = 2;
      } else {
        document.getElementById("svc-interval").value = 6;
      }
      saveState();
      renderCalc();
      renderDiag();
    }

    function switchTab(tab, btn) {
      document.querySelectorAll(".tab").forEach(el => el.classList.remove("active"));
      document.getElementById("tab-" + tab).classList.add("active");
      document.querySelectorAll("nav.bottom button").forEach(b => b.classList.remove("active"));
      if (btn) btn.classList.add("active");
      if (tab === "reminders") renderReminders();
      if (tab === "inventory") renderInventory();
      if (tab === "invoice") { renderInvoiceSelect(); renderInvoice(); }
    }

    function updateDatePreview() {
      const val = document.getElementById("svc-date").value || todayISO();
      document.getElementById("svc-date-shamsi").textContent = toShamsi(val);
    }

    function renderDiag() {
      const tdsOut = Number(document.getElementById("svc-tds-out").value || 0);
      const tank = Number(document.getElementById("svc-tank").value || 0);
      const msgs = [];
      if (tdsOut > 0) {
        if (state.mode === "cafe") {
          msgs.push(tdsOut >= 70 && tdsOut <= 120 ? "TDS کافه استاندارد" : "TDS کافه خارج از بازه");
        } else {
          msgs.push(tdsOut >= 30 && tdsOut <= 70 ? "TDS خانگی استاندارد" : "TDS خانگی نیاز به بررسی");
        }
      }
      if (tank > 0) {
        msgs.push(tank >= 5 && tank <= 7 ? "باد مخزن نرمال" : "تنظیم باد مخزن لازم است");
      }
      document.getElementById("diag-status").textContent = "وضعیت فنی: " + (msgs.length ? msgs.join(" | ") : "منتظر ثبت اعداد");
    }

    function renderItemSelect() {
      const sel = document.getElementById("svc-item-select");
      sel.innerHTML = state.inventory.map(i =>
        `<option value="${i.id}">${i.name} (موجودی: ${i.qty} | ${fmt(i.sell)})</option>`
      ).join("");
    }

    function addUsedItem() {
      const id = document.getElementById("svc-item-select").value;
      const qty = Math.max(1, Number(document.getElementById("svc-item-qty").value || 1));
      const inv = state.inventory.find(x => x.id === id);
      if (!inv) return;
      const existing = usedItems.find(x => x.id === id);
      if (existing) existing.qty += qty;
      else usedItems.push({ id: inv.id, name: inv.name, qty, buy: inv.buy, sell: inv.sell });
      renderUsedItems();
      renderCalc();
    }

    function removeUsedItem(id) {
      usedItems = usedItems.filter(x => x.id !== id);
      renderUsedItems();
      renderCalc();
    }

    function renderUsedItems() {
      const box = document.getElementById("used-items-list");
      if (!usedItems.length) {
        box.innerHTML = `<small style="color:var(--muted);">هنوز موردی انتخاب نشده است.</small>`;
        return;
      }
      box.innerHTML = usedItems.map(u => `
        <div class="item-row">
          <span>${u.name} × ${u.qty} (${fmt(u.sell * u.qty)})</span>
          <button type="button" class="danger small" onclick="removeUsedItem('${u.id}')">حذف</button>
        </div>
      `).join("");
    }

    function renderCalc() {
      const mult = state.mode === "cafe" ? 1.35 : 1;
      const labor = Math.round(Number(document.getElementById("svc-labor").value || 0) * mult);
      const partsSell = usedItems.reduce((s, x) => s + x.sell * x.qty, 0);
      const partsBuy = usedItems.reduce((s, x) => s + x.buy * x.qty, 0);
      const total = labor + partsSell;
      const profit = total - partsBuy;
      document.getElementById("calc-parts").textContent = fmt(partsSell);
      document.getElementById("calc-total").textContent = fmt(total);
      document.getElementById("calc-profit").textContent = fmt(profit);
      return { labor, partsSell, partsBuy, total, profit };
    }

    function saveService() {
      const name = document.getElementById("svc-name").value.trim();
      if (!name) { alert("نام مشتری یا کافه را وارد کن."); return; }
      const date = document.getElementById("svc-date").value || todayISO();
      const interval = Math.max(1, Number(document.getElementById("svc-interval").value || 6));
      const calc = renderCalc();

      for (const u of usedItems) {
        const inv = state.inventory.find(x => x.id === u.id);
        if (inv) inv.qty = Math.max(0, inv.qty - u.qty);
      }

      const rec = {
        id: "INV-" + (state.records.length + 101),
        mode: state.mode,
        honorific: document.getElementById("svc-honorific").value,
        name,
        phone: document.getElementById("svc-phone").value.trim(),
        date,
        nextDate: addMonths(date, interval),
        tdsIn: document.getElementById("svc-tds-in").value,
        tdsOut: document.getElementById("svc-tds-out").value,
        tank: document.getElementById("svc-tank").value,
        pump: document.getElementById("svc-pump").value,
        notes: document.getElementById("svc-notes").value.trim(),
        items: structuredClone(usedItems),
        ...calc
      };

      state.records.unshift(rec);
      saveState();
      clearServiceForm();
      renderItemSelect();
      renderInvoiceSelect();
      renderInvoice();
      switchTab("invoice", document.querySelectorAll("nav.bottom button")[4]);
    }

    function clearServiceForm() {
      ["svc-name", "svc-phone", "svc-tds-in", "svc-tds-out", "svc-tank", "svc-pump", "svc-notes"].forEach(id => {
        document.getElementById(id).value = "";
      });
      usedItems = [];
      renderUsedItems();
      renderCalc();
      renderDiag();
    }

    function renderReminders() {
      const box = document.getElementById("reminders-list");
      if (!state.records.length) {
        box.innerHTML = `<small style="color:var(--muted);">هنوز سرویسی ثبت نشده است.</small>`;
        return;
      }
      box.innerHTML = state.records.map(r => {
        const fullName = [r.honorific, r.name].filter(Boolean).join(" ");
        const msg = `سلام ${fullName}، زمان سرویس دوره‌ای دستگاه تصفیه آب در تاریخ ${toShamsi(r.nextDate)} است.`;
        return `
          <div class="item-row">
            <div>
              <strong>${fullName}</strong> <span class="pill">${r.mode === "cafe" ? "کافه" : "خانگی"}</span><br/>
              <small style="color:var(--muted);">سرویس بعدی: ${toShamsi(r.nextDate)} | تماس: ${r.phone || "-"}</small>
            </div>
            <button type="button" class="small secondary" onclick="copyText('${msg.replace(/'/g, "\\'")}')">کپی پیام</button>
          </div>
        `;
      }).join("");
    }

    function copyText(txt) {
      navigator.clipboard?.writeText(txt);
      alert("متن یادآوری کپی شد.");
    }

    function addInventoryItem() {
      const name = document.getElementById("inv-name").value.trim();
      if (!name) return;
      state.inventory.push({
        id: "i" + Date.now(),
        name,
        cat: document.getElementById("inv-cat").value.trim() || "عمومی",
        qty: Number(document.getElementById("inv-qty").value || 0),
        buy: Number(document.getElementById("inv-buy").value || 0),
        sell: Number(document.getElementById("inv-sell").value || 0)
      });
      saveState();
      document.getElementById("inv-name").value = "";
      renderInventory();
      renderItemSelect();
    }

    function renderInventory() {
      const box = document.getElementById("inventory-list");
      box.innerHTML = state.inventory.map(i => `
        <div class="item-row">
          <div><strong>${i.name}</strong> <span class="pill">${i.cat}</span><br/><small style="color:var(--muted);">موجودی: ${i.qty} | فروش: ${fmt(i.sell)}</small></div>
          <div class="row">
            <button type="button" class="small secondary" onclick="changeQty('${i.id}', 1)">+</button>
            <button type="button" class="small secondary" onclick="changeQty('${i.id}', -1)">-</button>
          </div>
        </div>
      `).join("");
    }

    function changeQty(id, delta) {
      const item = state.inventory.find(x => x.id === id);
      if (!item) return;
      item.qty = Math.max(0, item.qty + delta);
      saveState();
      renderInventory();
      renderItemSelect();
    }

    function saveProfile() {
      state.profile = {
        brand: document.getElementById("prof-brand").value.trim() || "سرویس‌یار RO",
        tech: document.getElementById("prof-tech").value.trim(),
        phone: document.getElementById("prof-phone").value.trim(),
        city: document.getElementById("prof-city").value.trim()
      };
      saveState();
      applyProfileHeader();
      renderInvoice();
    }

    function applyProfileHeader() {
      document.getElementById("hdr-brand").textContent = state.profile.brand || "سرویس‌یار RO";
      document.getElementById("hdr-meta").textContent = [state.profile.tech, state.profile.city, state.profile.phone].filter(Boolean).join(" | ") || "مدیریت سرویس، انبار و فاکتور";
    }

    function renderInvoiceSelect() {
      const sel = document.getElementById("invoice-select");
      sel.innerHTML = state.records.map(r => `<option value="${r.id}">${r.id} - ${[r.honorific, r.name].filter(Boolean).join(" ")} (${toShamsi(r.date)})</option>`).join("");
    }

    function renderInvoice() {
      const box = document.getElementById("invoice-preview");
      const id = document.getElementById("invoice-select").value;
      const r = state.records.find(x => x.id === id) || state.records[0];
      if (!r) {
        box.innerHTML = "<p>هنوز فاکتوری ثبت نشده است.</p>";
        return;
      }
      const rows = (r.items || []).map(i => `<tr><td>${i.name}</td><td>${i.qty}</td><td>${fmt(i.sell)}</td><td>${fmt(i.sell * i.qty)}</td></tr>`).join("");
      box.innerHTML = `
        <div style="display:flex;justify-content:space-between;flex-wrap:wrap;gap:8px;">
          <div><strong>${state.profile.brand}</strong><br/><small>${[state.profile.tech, state.profile.phone, state.profile.city].filter(Boolean).join(" - ")}</small></div>
          <div><strong>شماره: ${r.id}</strong><br/><small>تاریخ: ${toShamsi(r.date)} | بعدی: ${toShamsi(r.nextDate)}</small></div>
        </div>
        <hr style="margin:10px 0;border:none;border-top:1px solid #cbd5e1;" />
        <div>مشتری: <strong>${[r.honorific, r.name].filter(Boolean).join(" ")}</strong> (${r.mode === "cafe" ? "کافه" : "خانگی"}) | تماس: ${r.phone || "-"}</div>
        <div style="margin-top:4px;font-size:0.85rem;">TDS ورودی/خروجی: ${r.tdsIn || "-"} / ${r.tdsOut || "-"} | مخزن: ${r.tank || "-"} psi | پمپ: ${r.pump || "-"} psi</div>
        <table>
          <thead><tr><th>شرح</th><th>تعداد</th><th>فی</th><th>جمع</th></tr></thead>
          <tbody>
            <tr><td>اجرت سرویس</td><td>۱</td><td>${fmt(r.labor)}</td><td>${fmt(r.labor)}</td></tr>
            ${rows}
          </tbody>
        </table>
        <div style="margin-top:10px;text-align:left;"><strong>جمع کل: ${fmt(r.total)}</strong></div>
        ${r.notes ? `<div style="margin-top:8px;font-size:0.85rem;">توضیحات: ${r.notes}</div>` : ""}
      `;
    }

    function exportCSV() {
      const headers = ["شماره", "تاریخ", "سررسید بعدی", "نوع", "عنوان", "نام", "تماس", "TDS_ورودی", "TDS_خروجی", "جمع_کل", "سود", "توضیحات"];
      const lines = [headers.join(",")];
      for (const r of state.records) {
        const vals = [r.id, toShamsi(r.date), toShamsi(r.nextDate), r.mode, r.honorific, r.name, r.phone, r.tdsIn, r.tdsOut, r.total, r.profit, r.notes]
          .map(v => `"${String(v ?? "").replace(/"/g, '""')}"`);
        lines.push(vals.join(","));
      }
      downloadFile("service-yar-ro.csv", "\uFEFF" + lines.join("\n"), "text/csv;charset=utf-8;");
    }

    function exportJSON() {
      downloadFile("service-yar-ro-backup.json", JSON.stringify(state, null, 2), "application/json");
    }

    function importJSON(e) {
      const file = e.target.files?.[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = () => {
        try {
          const parsed = JSON.parse(reader.result);
          state = { ...defaultData, ...parsed };
          saveState();
          initUI();
          alert("بکاپ با موفقیت بازیابی شد.");
        } catch {
          alert("فایل JSON معتبر نیست.");
        }
      };
      reader.readAsText(file);
    }

    function downloadFile(filename, content, type) {
      const blob = new Blob([content], { type });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = filename;
      a.click();
      URL.revokeObjectURL(url);
    }

    function initUI() {
      document.getElementById("svc-date").value = todayISO();
      updateDatePreview();
      document.getElementById("prof-brand").value = state.profile.brand;
      document.getElementById("prof-tech").value = state.profile.tech;
      document.getElementById("prof-phone").value = state.profile.phone;
      document.getElementById("prof-city").value = state.profile.city;
      document.getElementById("btn-home").classList.toggle("active", state.mode === "home");
      document.getElementById("btn-cafe").classList.toggle("active", state.mode === "cafe");
      applyProfileHeader();
      renderItemSelect();
      renderUsedItems();
      renderCalc();
      renderInventory();
      renderReminders();
      renderInvoiceSelect();
      renderInvoice();
    }

    initUI();
  </script>
</body>
</html>
