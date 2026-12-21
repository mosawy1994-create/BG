<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>نظام إدارة المخزن والعُهد المتكامل - Smart IT Warehouse Pro</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Cairo -->
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800;900&display=swap" rel="stylesheet">
  <!-- JsBarcode for 1D Barcodes -->
  <script src="https://cdn.jsdelivr.net/npm/jsbarcode@3.11.6/dist/JsBarcode.all.min.js"></script>
  <!-- QRCode.js for QR Codes -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
  <!-- HTML5-QRCode for Camera Scanning -->
  <script src="https://unpkg.com/html5-qrcode@2.3.8/html5-qrcode.min.js"></script>
  <!-- Lucide Icons -->
  <script src="https://unpkg.com/lucide@latest"></script>

  <style>
    body {
      font-family: 'Cairo', sans-serif;
      background-color: #f1f5f9;
    }

    @media print {
      body * {
        visibility: hidden;
      }
      #print-modal-area, #print-modal-area * {
        visibility: visible;
      }
      #print-modal-area {
        position: absolute;
        left: 0;
        top: 0;
        width: 100%;
        background: white !important;
        padding: 15px;
      }
      .no-print {
        display: none !important;
      }
      .sticker-grid-print {
        display: grid !important;
        grid-template-columns: repeat(3, 1fr) !important;
        gap: 12px !important;
      }
      .sticker-card {
        border: 1.5px solid #000 !important;
        page-break-inside: avoid;
      }
    }

    #reader {
      border: none !important;
      border-radius: 1rem;
      overflow: hidden;
    }
    #reader video {
      border-radius: 1rem;
      object-fit: cover;
    }
  </style>
</head>
<body class="text-slate-800 pb-24 md:pb-12">

  <!-- Toast Container -->
  <div id="toast-container" class="fixed top-4 left-1/2 -translate-x-1/2 z-[120] flex flex-col gap-2 w-11/12 max-w-md pointer-events-none"></div>

  <!-- ==================== LOGIN SCREEN OVERLAY ==================== -->
  <div id="login-screen" class="fixed inset-0 bg-slate-900/95 backdrop-blur-md z-[110] flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-md w-full p-6 md:p-8 shadow-2xl space-y-6 border border-slate-200">
      <div class="text-center space-y-2">
        <div class="bg-indigo-600 w-16 h-16 rounded-2xl flex items-center justify-center mx-auto text-white shadow-lg shadow-indigo-500/40">
          <svg xmlns="http://www.w3.org/2000/svg" class="w-9 h-9" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M20 13c0 5-3.5 7.5-7.66 8.95a1 1 0 0 1-.67-.01C7.5 20.5 4 18 4 13V6a1 1 0 0 1 1-1c2 0 4.5-1.2 6.24-2.72a1.17 1.17 0 0 1 1.52 0C14.51 3.81 17 5 19 5a1 1 0 0 1 1 1z"/>
            <path d="m9 12 2 2 4-4"/>
          </svg>
        </div>
        <h2 class="text-xl md:text-2xl font-black text-slate-900">تسجيل الدخول للنظام</h2>
        <p class="text-xs text-slate-500 font-semibold">Smart IT Inventory & Warehouse Pro</p>
      </div>

      <div id="login-error-msg" class="hidden bg-rose-50 border border-rose-200 text-rose-700 text-xs font-extrabold rounded-xl p-3 text-center"></div>

      <div class="space-y-4">
        <div>
          <label class="block text-xs font-extrabold text-slate-700 mb-1">اسم المستخدم (Username)</label>
          <input type="text" id="login-username" autocomplete="username" placeholder="مثال: admin" class="w-full bg-slate-50 border border-slate-300 rounded-xl px-3.5 py-3 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-indigo-500" />
        </div>

        <div>
          <label class="block text-xs font-extrabold text-slate-700 mb-1">كلمة المرور (Password)</label>
          <input type="password" id="login-password" autocomplete="current-password" placeholder="••••" class="w-full bg-slate-50 border border-slate-300 rounded-xl px-3.5 py-3 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-indigo-500" />
        </div>

        <button type="button" id="login-submit-btn" onclick="executeLoginNow()" class="w-full bg-indigo-600 hover:bg-indigo-700 active:bg-indigo-800 cursor-pointer text-white py-3.5 rounded-xl text-sm font-black shadow-lg shadow-indigo-200 transition flex items-center justify-center gap-2">
          دخول للنظام
        </button>
      </div>

      <div class="bg-slate-50 border border-slate-200 rounded-2xl p-3 text-center text-[11px] text-slate-600 space-y-1.5">
        <p class="font-bold text-slate-800">بيانات الدخول الافتراضية للمدير (Admin):</p>
        <p>اسم المستخدم: <code class="bg-white px-2 py-0.5 rounded border font-black text-indigo-700">admin</code> | كلمة المرور: <code class="bg-white px-2 py-0.5 rounded border font-black text-indigo-700">1234</code></p>
        <p class="text-xs text-indigo-700 pt-1.5 font-black border-t border-slate-200">تصميم وتطوير: El-sawy Tech</p>
      </div>
    </div>
  </div>

  <!-- ==================== ISOLATED ZERO-DEPENDENCY LOGIN SCRIPT ==================== -->
  <script>
    function showLoginError(text) {
      var box = document.getElementById('login-error-msg');
      if (box) {
        box.textContent = text;
        box.classList.remove('hidden');
        box.style.display = 'block';
      }
    }

    function executeLoginNow() {
      var uInput = document.getElementById('login-username');
      var pInput = document.getElementById('login-password');
      var uname = (uInput ? uInput.value : '').trim().toLowerCase();
      var pass = (pInput ? pInput.value : '').trim();

      if (!uname || !pass) {
        showLoginError('من فضلك اكتب اسم المستخدم وكلمة المرور أولاً');
        return;
      }

      var matchedUser = null;
      if (typeof users !== 'undefined' && Array.isArray(users)) {
        for (var i = 0; i < users.length; i++) {
          var u = users[i];
          if (u && String(u.username || '').trim().toLowerCase() === uname && String(u.password || '').trim() === pass) {
            matchedUser = u;
            break;
          }
        }
      }

      if (!matchedUser && uname === 'admin' && pass === '1234') {
        matchedUser = {
          id: 'user_admin',
          displayName: 'مدير النظام (Admin)',
          username: 'admin',
          password: '1234',
          role: 'admin',
          permissions: {
            canAdd: true,
            canDispatch: true,
            canEdit: true,
            canDelete: true,
            canManageCompanies: true,
            canManageFields: true,
            canBackup: true
          }
        };
      }

      if (!matchedUser) {
        showLoginError('اسم المستخدم أو كلمة المرور غير صحيحة!');
        return;
      }

      var errBox = document.getElementById('login-error-msg');
      if (errBox) errBox.style.display = 'none';

      var screen = document.getElementById('login-screen');
      if (screen) {
        screen.classList.add('hidden');
        screen.style.display = 'none';
      }

      if (typeof completeAppLogin === 'function') {
        try {
          completeAppLogin(matchedUser);
        } catch (err) {
          console.error(err);
        }
      }
    }

    document.getElementById('login-username').addEventListener('keydown', function (e) {
      if (e.key === 'Enter') {
        e.preventDefault();
        document.getElementById('login-password').focus();
      }
    });

    document.getElementById('login-password').addEventListener('keydown', function (e) {
      if (e.key === 'Enter') {
        e.preventDefault();
        executeLoginNow();
      }
    });
  </script>

  <!-- ==================== TOP HEADER ==================== -->
  <header class="bg-slate-900 text-white shadow-lg sticky top-0 z-40">
    <div class="max-w-7xl mx-auto px-4 py-3 flex flex-wrap items-center justify-between gap-3">
      <!-- Brand & Auto-Save Status -->
      <div class="flex items-center gap-3">
        <div class="bg-indigo-600 p-2.5 rounded-2xl shadow-lg shadow-indigo-500/30">
          <i data-lucide="boxes" class="w-6 h-6 text-white"></i>
        </div>
        <div>
          <div class="flex items-center gap-2 flex-wrap">
            <h1 class="text-base md:text-lg font-black tracking-tight">إدارة المخزن والعُهد (IT Pro)</h1>
            <span id="autosave-badge" class="text-[11px] font-bold px-2.5 py-0.5 rounded-full bg-emerald-500/20 text-emerald-300 border border-emerald-500/30 flex items-center gap-1">
              ✓ محفوظ تلقائياً
            </span>
            <span id="autobackup-status-badge" class="text-[11px] font-bold px-2.5 py-0.5 rounded-full bg-amber-500/20 text-amber-300 border border-amber-500/30 flex items-center gap-1">
              ⏰ باكب تلقائي: 3:30 م (مصر)
            </span>
          </div>
          <p class="text-[11px] text-slate-400">نوتك • نيو بوكس • بي اند جي • بركات | <span class="text-indigo-300 font-bold">تصميم وتطوير: El-sawy Tech</span></p>
        </div>
      </div>

      <!-- Top Action Controls (Role-Based) -->
      <div class="flex flex-wrap items-center gap-2">
        <div class="flex items-center gap-2 bg-slate-800 border border-slate-700 px-3 py-1.5 rounded-xl">
          <div class="flex items-center gap-1.5">
            <span class="w-2 h-2 rounded-full bg-emerald-400"></span>
            <span id="current-user-display" class="text-xs font-extrabold text-white">مدير النظام</span>
            <span id="current-user-role-badge" class="text-[10px] font-black px-1.5 py-0.5 rounded bg-indigo-600 text-white">Admin</span>
          </div>
          <button onclick="logoutUser()" title="تبديل المستخدم / خروج" class="text-rose-400 hover:text-rose-300 mr-1 p-1 rounded-lg hover:bg-slate-700 transition flex items-center gap-1 text-[11px] font-bold">
            <i data-lucide="log-out" class="w-3.5 h-3.5"></i>
            <span class="hidden sm:inline">خروج</span>
          </button>
        </div>

        <button id="btn-manage-users" onclick="openUsersModal()" class="hidden bg-purple-600 hover:bg-purple-500 text-white px-3 py-2 rounded-xl text-xs font-extrabold flex items-center gap-1.5 shadow-sm transition">
          <i data-lucide="users" class="w-4 h-4"></i>
          المستخدمين والصلاحيات
        </button>

        <button id="btn-add-asset" onclick="openAddModal()" class="bg-indigo-600 hover:bg-indigo-500 text-white px-3.5 py-2 rounded-xl text-xs md:text-sm font-extrabold flex items-center gap-1.5 shadow-md transition">
          <i data-lucide="plus-circle" class="w-4 h-4"></i>
          + إضافة صنف
        </button>

        <button id="btn-add-company" onclick="openAddCompanyModal()" class="bg-slate-800 hover:bg-slate-700 border border-slate-700 text-slate-200 px-3 py-2 rounded-xl text-xs font-bold flex items-center gap-1.5 transition">
          <i data-lucide="building-2" class="w-4 h-4 text-sky-400"></i>
          <span class="hidden lg:inline">+ شركة</span>
        </button>

        <button id="btn-manage-fields" onclick="openFieldsModal()" class="bg-slate-800 hover:bg-slate-700 border border-slate-700 text-slate-200 px-3 py-2 rounded-xl text-xs font-bold flex items-center gap-1.5 transition">
          <i data-lucide="columns" class="w-4 h-4 text-amber-400"></i>
          <span class="hidden lg:inline">الخانات</span>
        </button>
      </div>
    </div>

    <!-- Desktop Navigation Tabs -->
    <nav class="bg-slate-800/95 border-t border-slate-700/70 hidden md:block">
      <div class="max-w-7xl mx-auto px-4 flex items-center justify-between py-2">
        <div class="flex gap-2">
          <button onclick="switchTab('warehouse')" id="tab-btn-warehouse" class="tab-btn flex items-center gap-2 px-4 py-2 rounded-xl text-xs font-extrabold transition bg-indigo-600 text-white">
            <i data-lucide="layers" class="w-4 h-4"></i>
            1. المخزن والفئات والعُهد
          </button>
          <button onclick="switchTab('scanner')" id="tab-btn-scanner" class="tab-btn flex items-center gap-2 px-4 py-2 rounded-xl text-xs font-extrabold transition text-slate-300 hover:bg-slate-700">
            <i data-lucide="scan-line" class="w-4 h-4"></i>
            2. سكان بالموبايل (صرف واستلام)
          </button>
          <button onclick="switchTab('labels')" id="tab-btn-labels" class="tab-btn flex items-center gap-2 px-4 py-2 rounded-xl text-xs font-extrabold transition text-slate-300 hover:bg-slate-700">
            <i data-lucide="printer" class="w-4 h-4"></i>
            3. طباعة ملصقات الباركود
          </button>
        </div>

        <!-- Backup & Export Quick Bar -->
        <div id="backup-controls-desktop" class="flex items-center gap-2">
          <button onclick="selectAutoBackupFolder()" id="btn-set-backup-folder" title="اختر مجلد الحفظ المباشر للباكب" class="bg-amber-600 hover:bg-amber-500 text-white px-3 py-1.5 rounded-lg text-xs font-bold flex items-center gap-1 transition">
            <i data-lucide="folder-check" class="w-3.5 h-3.5"></i>
            <span id="backup-folder-label">تحديد مجلد الحفظ</span>
          </button>
          <button onclick="testAutoBackupNow()" title="تجربة الباكب التلقائي فوراً للتأكد من نزول الملف" class="bg-sky-600 hover:bg-sky-500 text-white px-2.5 py-1.5 rounded-lg text-xs font-bold flex items-center gap-1 transition">
            <i data-lucide="play-circle" class="w-3.5 h-3.5"></i>
            تجربة التلقائي
          </button>
          <button onclick="exportCSV()" class="bg-emerald-600 hover:bg-emerald-500 text-white px-3 py-1.5 rounded-lg text-xs font-bold flex items-center gap-1 transition">
            <i data-lucide="file-spreadsheet" class="w-3.5 h-3.5"></i>
            تصدير Excel
          </button>
          <button onclick="downloadBackup()" class="bg-slate-700 hover:bg-slate-600 text-white px-3 py-1.5 rounded-lg text-xs font-bold flex items-center gap-1 transition">
            <i data-lucide="download" class="w-3.5 h-3.5 text-amber-400"></i>
            باكب يدوي (JSON)
          </button>
          <label class="bg-slate-700 hover:bg-slate-600 text-white px-3 py-1.5 rounded-lg text-xs font-bold flex items-center gap-1 cursor-pointer transition">
            <i data-lucide="upload" class="w-3.5 h-3.5 text-sky-400"></i>
            استرجاع باكب
            <input type="file" accept=".json" onchange="restoreBackup(event)" class="hidden" />
          </label>
        </div>
      </div>
    </nav>
  </header>

  <!-- ==================== MAIN CONTAINER ==================== -->
  <main class="max-w-7xl mx-auto px-4 pt-6 space-y-6">

    <!-- LIVE COMPANY STOCK DASHBOARD CARDS -->
    <section>
      <div class="flex items-center justify-between mb-3">
        <h2 class="text-sm font-extrabold text-slate-700 flex items-center gap-2">
          <i data-lucide="bar-chart-3" class="w-4 h-4 text-indigo-600"></i>
          أرصدة المخزن الحية حسب الشركة (اضغط على أي شركة للفلترة)
        </h2>
        <button onclick="clearCompanyFilter()" id="reset-filter-btn" class="hidden text-xs font-bold text-indigo-600 hover:underline">
          عرض كل الشركات
        </button>
      </div>
      <div id="company-cards-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>
    </section>

    <!-- ==================== TAB 1: CATEGORIZED ACCORDION & TABLE ==================== -->
    <section id="tab-warehouse" class="tab-content space-y-4">
      <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-4 md:p-5 space-y-4">
        
        <div class="flex flex-col gap-3">
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-2.5">
            <div class="relative">
              <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute right-3 top-1/2 -translate-y-1/2"></i>
              <input type="text" id="search-input" onkeyup="renderInventoryView()" placeholder="بحث بالباركود، الموظف، الموديل، السيريال..." class="w-full bg-slate-50 border border-slate-300 rounded-xl pr-9 pl-3 py-2 text-xs font-bold focus:outline-none focus:ring-2 focus:ring-indigo-500" />
            </div>

            <select id="filter-company" onchange="renderInventoryView()" class="bg-slate-50 border border-slate-300 rounded-xl px-3 py-2 text-xs font-bold focus:outline-none focus:ring-2 focus:ring-indigo-500">
              <option value="">كل الشركات</option>
            </select>

            <select id="filter-status" onchange="renderInventoryView()" class="bg-slate-50 border border-slate-300 rounded-xl px-3 py-2 text-xs font-bold focus:outline-none focus:ring-2 focus:ring-indigo-500">
              <option value="">كل الحالات (متاح ومنصرف)</option>
              <option value="متاح في المخزن">متاح في المخزن (In Stock)</option>
              <option value="عهدة موظف">عهدة موظف (Assigned)</option>
            </select>

            <select id="filter-type" onchange="renderInventoryView()" class="bg-slate-50 border border-slate-300 rounded-xl px-3 py-2 text-xs font-bold focus:outline-none focus:ring-2 focus:ring-indigo-500">
              <option value="">كل الفئات والأصناف</option>
            </select>
          </div>

          <div class="flex flex-wrap items-center justify-between gap-2 pt-2 border-t border-slate-100">
            <div class="inline-flex bg-slate-100 p-1 rounded-xl border border-slate-200">
              <button onclick="setViewMode('category')" id="view-btn-category" class="px-3.5 py-1.5 rounded-lg text-xs font-extrabold transition bg-white text-indigo-700 shadow-sm flex items-center gap-1.5">
                <i data-lucide="folder-kanban" class="w-3.5 h-3.5"></i>
                عرض بالفئات (مجمّع)
              </button>
              <button onclick="setViewMode('table')" id="view-btn-table" class="px-3.5 py-1.5 rounded-lg text-xs font-extrabold transition text-slate-600 hover:text-slate-900 flex items-center gap-1.5">
                <i data-lucide="table" class="w-3.5 h-3.5"></i>
                عرض الجدول الكامل
              </button>
            </div>

            <div id="accordion-bulk-btns" class="flex items-center gap-2">
              <button onclick="toggleAllCategories(true)" class="text-xs font-bold text-indigo-600 hover:bg-indigo-50 px-2.5 py-1 rounded-lg transition">
                فتح كل الفئات
              </button>
              <span class="text-slate-300">|</span>
              <button onclick="toggleAllCategories(false)" class="text-xs font-bold text-slate-600 hover:bg-slate-100 px-2.5 py-1 rounded-lg transition">
                طي الكل
              </button>
            </div>

            <div id="backup-controls-mobile" class="flex flex-wrap items-center gap-2 md:hidden w-full pt-2 border-t border-slate-100">
              <button onclick="selectAutoBackupFolder()" class="bg-amber-600 text-white px-3 py-2 rounded-xl text-xs font-bold flex items-center gap-1">
                <i data-lucide="folder-check" class="w-3.5 h-3.5"></i>
                مجلد الحفظ
              </button>
              <button onclick="testAutoBackupNow()" class="bg-sky-600 text-white px-3 py-2 rounded-xl text-xs font-bold flex items-center gap-1">
                <i data-lucide="play-circle" class="w-3.5 h-3.5"></i>
                تجربة
              </button>
              <button onclick="exportCSV()" class="bg-emerald-600 text-white px-3 py-2 rounded-xl text-xs font-bold flex items-center gap-1">
                <i data-lucide="file-spreadsheet" class="w-3.5 h-3.5"></i>
                Excel
              </button>
              <button onclick="downloadBackup()" class="bg-slate-800 text-white px-3 py-2 rounded-xl text-xs font-bold flex items-center gap-1">
                <i data-lucide="download" class="w-3.5 h-3.5 text-amber-400"></i>
                باكب
              </button>
              <label class="bg-amber-100 text-amber-900 px-3 py-2 rounded-xl text-xs font-bold flex items-center gap-1 cursor-pointer">
                <i data-lucide="upload" class="w-3.5 h-3.5"></i>
                استرجاع
                <input type="file" accept=".json" onchange="restoreBackup(event)" class="hidden" />
              </label>
            </div>
          </div>
        </div>

        <div id="category-accordion-container" class="space-y-3"></div>

        <div id="flat-table-container" class="hidden overflow-x-auto rounded-xl border border-slate-200">
          <table class="w-full text-right border-collapse">
            <thead id="table-head" class="bg-slate-100 text-slate-700 text-xs font-extrabold border-b border-slate-200"></thead>
            <tbody id="table-body" class="divide-y divide-slate-100 text-xs md:text-sm"></tbody>
          </table>
        </div>

      </div>
    </section>

    <!-- ==================== TAB 2: MOBILE CAMERA SCANNER ==================== -->
    <section id="tab-scanner" class="tab-content hidden">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
        <div class="lg:col-span-6 bg-white rounded-2xl shadow-sm border border-slate-200 p-5 space-y-4">
          <div class="flex items-center justify-between">
            <h3 class="text-base font-extrabold flex items-center gap-2">
              <i data-lucide="camera" class="w-5 h-5 text-indigo-600"></i>
              مسح الباركود بالكاميرا
            </h3>
            <div class="flex gap-2">
              <button id="start-cam-btn" onclick="startScanner()" class="bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-bold px-3.5 py-2 rounded-xl flex items-center gap-1.5">
                <i data-lucide="play" class="w-4 h-4"></i>
                تشغيل الكاميرا
              </button>
              <button id="stop-cam-btn" onclick="stopScanner()" class="hidden bg-rose-600 hover:bg-rose-700 text-white text-xs font-bold px-3.5 py-2 rounded-xl flex items-center gap-1.5">
                <i data-lucide="square" class="w-4 h-4"></i>
                إيقاف
              </button>
            </div>
          </div>

          <div class="relative bg-slate-900 rounded-2xl overflow-hidden min-h-[260px] flex items-center justify-center border-2 border-dashed border-slate-300">
            <div id="reader" class="w-full"></div>
            <div id="cam-placeholder" class="text-center p-6 text-slate-300">
              <i data-lucide="scan-line" class="w-12 h-12 mx-auto mb-2 text-indigo-400"></i>
              <p class="text-sm font-bold">اضغط "تشغيل الكاميرا" ووجهها للباركود</p>
              <p class="text-xs text-slate-400 mt-1">هيفتحلك الصنف فوراً للصرف أو المرتجع</p>
            </div>
          </div>

          <div class="pt-2 border-t border-slate-100">
            <label class="block text-xs font-bold text-slate-600 mb-1">أو اكتب كود الباركود يدوياً:</label>
            <div class="flex gap-2">
              <input type="text" id="manual-scan-code" placeholder="مثال: NB-471" class="flex-1 bg-slate-50 border border-slate-300 rounded-xl px-3.5 py-2 text-sm font-extrabold uppercase" />
              <button onclick="lookupScannedCode(document.getElementById('manual-scan-code').value)" class="bg-slate-800 hover:bg-slate-700 text-white px-4 py-2 rounded-xl text-xs font-bold">
                بحث
              </button>
            </div>
          </div>
        </div>

        <div class="lg:col-span-6 bg-white rounded-2xl shadow-sm border border-slate-200 p-5">
          <h3 class="text-base font-extrabold mb-4 flex items-center gap-2">
            <i data-lucide="zap" class="w-5 h-5 text-amber-500"></i>
            نتيجة المسح والإجراء السريع
          </h3>
          <div id="scan-result-box" class="bg-slate-50 rounded-2xl p-6 text-center border border-slate-200 text-slate-400">
            <i data-lucide="qr-code" class="w-12 h-12 mx-auto mb-2 opacity-50"></i>
            <p class="text-sm font-bold">في انتظار مسح أي باركود...</p>
            <p class="text-xs mt-1">عند مسح الكود سيظهر هنا زر الصرف لموظف أو الإرجاع للمخزن فوراً</p>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== TAB 3: BATCH BARCODE PRINTING ==================== -->
    <section id="tab-labels" class="tab-content hidden">
      <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-5 space-y-4">
        <div class="flex flex-wrap items-center justify-between gap-3 pb-3 border-b border-slate-100">
          <div>
            <h3 class="text-base font-extrabold text-slate-800">طباعة ملصقات الباركود والـ QR للأصناف</h3>
            <p class="text-xs text-slate-500">اختر الشركة أو الفئة لطباعة الملصقات جاهزة للّصق</p>
          </div>
          <div class="flex flex-wrap items-center gap-2">
            <select id="label-company-filter" onchange="renderBatchLabels()" class="bg-slate-50 border border-slate-300 rounded-xl px-3 py-2 text-xs font-bold">
              <option value="">كل الشركات</option>
            </select>
            <select id="label-type-filter" onchange="renderBatchLabels()" class="bg-slate-50 border border-slate-300 rounded-xl px-3 py-2 text-xs font-bold">
              <option value="">كل الفئات</option>
            </select>
            <button onclick="printElement('batch-labels-grid', true)" class="bg-indigo-600 hover:bg-indigo-700 text-white px-4 py-2 rounded-xl text-xs font-extrabold flex items-center gap-1.5 shadow-sm">
              <i data-lucide="printer" class="w-4 h-4"></i>
              طباعة الملصقات (Print)
            </button>
          </div>
        </div>

        <div id="batch-labels-grid" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4 max-h-[620px] overflow-y-auto p-1"></div>
      </div>
    </section>

    <!-- SYSTEM FOOTER CREDIT -->
    <footer class="text-center text-xs text-slate-500 py-3 border-t border-slate-200/80">
      <p class="font-extrabold text-slate-700">تصميم وتطوير: <span class="text-indigo-700 font-black">El-sawy Tech</span> — نظام إدارة المخزن والعُهد المتكامل</p>
    </footer>

  </main>

  <!-- ==================== MOBILE BOTTOM NAV ==================== -->
  <nav class="md:hidden fixed bottom-0 left-0 right-0 bg-white border-t border-slate-200 shadow-lg z-40 grid grid-cols-3">
    <button onclick="switchTab('warehouse')" id="mob-btn-warehouse" class="mob-btn flex flex-col items-center justify-center py-2.5 text-indigo-600 font-extrabold text-[11px] gap-1">
      <i data-lucide="layers" class="w-5 h-5"></i>
      <span>الفئات والعُهد</span>
    </button>
    <button onclick="switchTab('scanner')" id="mob-btn-scanner" class="mob-btn flex flex-col items-center justify-center py-2.5 text-slate-500 font-bold text-[11px] gap-1">
      <i data-lucide="scan-line" class="w-5 h-5"></i>
      <span>سكان بالكاميرا</span>
    </button>
    <button onclick="switchTab('labels')" id="mob-btn-labels" class="mob-btn flex flex-col items-center justify-center py-2.5 text-slate-500 font-bold text-[11px] gap-1">
      <i data-lucide="printer" class="w-5 h-5"></i>
      <span>الباركود</span>
    </button>
  </nav>

  <!-- ==================== MODAL 1: ADD / EDIT ITEM ==================== -->
  <div id="item-modal" class="fixed inset-0 bg-slate-900/75 backdrop-blur-sm z-50 hidden items-center justify-center p-4 overflow-y-auto">
    <div class="bg-white rounded-3xl max-w-xl w-full p-6 shadow-2xl space-y-4 my-8">
      <div class="flex items-center justify-between border-b border-slate-100 pb-3">
        <h3 id="item-modal-title" class="text-base md:text-lg font-black text-slate-800 flex items-center gap-2">
          <i data-lucide="package-plus" class="w-5 h-5 text-indigo-600"></i>
          إضافة صنف / جهاز جديد للمخزن
        </h3>
        <button onclick="closeModal('item-modal')" class="text-slate-400 hover:text-slate-600 p-1">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>

      <form onsubmit="saveItemForm(event)" class="space-y-4">
        <input type="hidden" id="edit-item-id" />

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-extrabold text-slate-700 mb-1">الشركة التابع لها الصنف *</label>
            <select id="form-company" onchange="onCompanyOrTypeChange()" required class="w-full bg-slate-50 border border-slate-300 rounded-xl px-3.5 py-2.5 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-indigo-500"></select>
          </div>

          <div>
            <label class="block text-xs font-extrabold text-slate-700 mb-1">الفئة / نوع الصنف *</label>
            <select id="form-type" onchange="handleTypeSelectChange()" required class="w-full bg-slate-50 border border-slate-300 rounded-xl px-3.5 py-2.5 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-indigo-500">
              <option value="لابتوب">لابتوب (Laptop)</option>
              <option value="كمبيوتر مكتبي (PC)">كمبيوتر مكتبي (PC)</option>
              <option value="شاشة">شاشة (Monitor)</option>
              <option value="ماوس">ماوس (Mouse)</option>
              <option value="بادات ماوس">بادات ماوس (Mouse Pad)</option>
              <option value="كيبورد">كيبورد (Keyboard)</option>
              <option value="طابعة">طابعة (Printer)</option>
              <option value="راوتر / سويتش">راوتر / سويتش</option>
              <option value="أخرى">أخرى (اكتب فئة جديدة يدوياً)</option>
            </select>
          </div>
        </div>

        <div id="custom-type-box" class="hidden">
          <label class="block text-xs font-extrabold text-indigo-700 mb-1">اكتب اسم الفئة / الصنف المخصص *</label>
          <input type="text" id="form-custom-type" placeholder="مثال: سماعات / كابلات HDMI / هارد خارجي..." class="w-full bg-indigo-50/50 border border-indigo-300 rounded-xl px-3.5 py-2.5 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-indigo-500" />
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-12 gap-3 bg-indigo-50/60 p-3.5 rounded-2xl border border-indigo-100">
          <div class="sm:col-span-8">
            <label class="block text-xs font-extrabold text-indigo-950 mb-1 flex items-center justify-between">
              <span>بداية كود الباركود (تسلسل تلقائي +1)</span>
              <span class="text-[10px] text-indigo-600 font-bold">تلقائي ✓</span>
            </label>
            <div class="flex gap-1.5">
              <input type="text" id="form-barcode" required class="w-full bg-white border border-indigo-200 rounded-xl px-3 py-2 text-sm font-black text-indigo-800 uppercase focus:outline-none focus:ring-2 focus:ring-indigo-500" />
              <button type="button" onclick="regenerateAutoBarcode()" title="توليد كود جديد" class="bg-indigo-600 hover:bg-indigo-700 text-white px-3 py-2 rounded-xl text-xs font-bold flex items-center gap-1 shrink-0 transition">
                <i data-lucide="refresh-cw" class="w-3.5 h-3.5"></i>
                تحديث
              </button>
            </div>
          </div>

          <div class="sm:col-span-4" id="quantity-box">
            <label class="block text-xs font-extrabold text-indigo-950 mb-1">الكمية المضافة</label>
            <input type="number" id="form-quantity" value="1" min="1" max="200" class="w-full bg-white border border-indigo-200 rounded-xl px-3 py-2 text-sm font-black text-center text-slate-900 focus:outline-none focus:ring-2 focus:ring-indigo-500" />
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-extrabold text-slate-700 mb-1">المورد / الشركة الموردة</label>
            <input type="text" id="form-supplier" placeholder="مثال: العربية للحسابات / كيمو ستور" class="w-full bg-slate-50 border border-slate-300 rounded-xl px-3.5 py-2.5 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-indigo-500" />
          </div>
          <div>
            <label class="block text-xs font-extrabold text-slate-700 mb-1">الموديل / المواصفات</label>
            <input type="text" id="form-model" placeholder="مثال: لاب توب HP G8" class="w-full bg-slate-50 border border-slate-300 rounded-xl px-3.5 py-2.5 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-indigo-500" />
          </div>
        </div>

        <div id="dynamic-form-fields" class="grid grid-cols-1 sm:grid-cols-2 gap-3"></div>

        <div class="flex justify-end gap-2 pt-3 border-t border-slate-100">
          <button type="button" onclick="closeModal('item-modal')" class="px-4 py-2.5 rounded-xl text-xs font-bold text-slate-600 hover:bg-slate-100">إلغاء</button>
          <button type="submit" class="px-6 py-2.5 rounded-xl text-xs md:text-sm font-extrabold bg-indigo-600 hover:bg-indigo-700 text-white shadow-lg shadow-indigo-200 flex items-center gap-1.5">
            <i data-lucide="check-circle-2" class="w-4 h-4"></i>
            حفظ وإضافة للمخزن
          </button>
        </div>
      </form>
    </div>
  </div>

  <!-- ==================== MODAL 2: ASSIGN TO EMPLOYEE ==================== -->
  <div id="assign-modal" class="fixed inset-0 bg-slate-900/75 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-md w-full p-6 shadow-2xl space-y-4">
      <div class="flex items-center justify-between border-b border-slate-100 pb-3">
        <h3 class="text-base font-black text-slate-800 flex items-center gap-2">
          <i data-lucide="user-plus" class="w-5 h-5 text-emerald-600"></i>
          صرف عهدة لموظف (خصم من المخزن)
        </h3>
        <button onclick="closeModal('assign-modal')" class="text-slate-400 hover:text-slate-600 p-1">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>

      <div id="assign-item-summary" class="bg-slate-50 p-3 rounded-xl border border-slate-200 text-xs space-y-1"></div>

      <form onsubmit="confirmAssign(event)" class="space-y-4">
        <input type="hidden" id="assign-item-id" />
        <div>
          <label class="block text-xs font-extrabold text-slate-700 mb-1">اسم الموظف المستلم *</label>
          <input type="text" id="assign-emp-name" required placeholder="مثال: أحمد محمد / شيماء" class="w-full bg-slate-50 border border-slate-300 rounded-xl px-3.5 py-2.5 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-emerald-500" />
        </div>
        <div>
          <label class="block text-xs font-extrabold text-slate-700 mb-1">القسم / الإدارة</label>
          <input type="text" id="assign-emp-dept" placeholder="مثال: اوبريشن / الحسابات / IT" class="w-full bg-slate-50 border border-slate-300 rounded-xl px-3.5 py-2.5 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-emerald-500" />
        </div>
        <div class="flex justify-end gap-2 pt-2">
          <button type="button" onclick="closeModal('assign-modal')" class="px-4 py-2 rounded-xl text-xs font-bold text-slate-600 hover:bg-slate-100">إلغاء</button>
          <button type="submit" class="px-5 py-2.5 rounded-xl text-xs font-extrabold bg-emerald-600 hover:bg-emerald-700 text-white shadow-md flex items-center gap-1.5">
            <i data-lucide="check" class="w-4 h-4"></i>
            تأكيد الصرف والخصم
          </button>
        </div>
      </form>
    </div>
  </div>

  <!-- ==================== MODAL 3: USERS & PERMISSIONS ==================== -->
  <div id="users-modal" class="fixed inset-0 bg-slate-900/80 backdrop-blur-sm z-50 hidden items-center justify-center p-4 overflow-y-auto">
    <div class="bg-white rounded-3xl max-w-3xl w-full p-6 shadow-2xl space-y-5 my-8">
      <div class="flex items-center justify-between border-b border-slate-100 pb-3">
        <h3 class="text-base md:text-lg font-black text-slate-900 flex items-center gap-2">
          <i data-lucide="shield" class="w-5 h-5 text-purple-600"></i>
          إدارة المستخدمين والصلاحيات (Users & Permissions)
        </h3>
        <button onclick="closeModal('users-modal')" class="text-slate-400 hover:text-slate-600 p-1">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>

      <form onsubmit="saveUserForm(event)" class="bg-slate-50 border border-slate-200 rounded-2xl p-4 space-y-4">
        <input type="hidden" id="edit-user-id" />
        <div class="flex items-center justify-between">
          <h4 id="user-form-title" class="text-xs font-black text-indigo-700">+ إضافة مستخدم جديد وتحديد صلاحياته</h4>
          <button type="button" id="cancel-user-edit-btn" onclick="resetUserForm()" class="hidden text-xs font-bold text-rose-600 hover:underline">إلغاء التعديل</button>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
          <div>
            <label class="block text-[11px] font-extrabold text-slate-700 mb-1">الاسم المعروض *</label>
            <input type="text" id="u-display-name" required placeholder="مثال: أحمد (مساعد مخزن)" class="w-full bg-white border border-slate-300 rounded-xl px-3 py-2 text-xs font-bold" />
          </div>
          <div>
            <label class="block text-[11px] font-extrabold text-slate-700 mb-1">اسم المستخدم للدخول *</label>
            <input type="text" id="u-username" required placeholder="مثال: ahmed" class="w-full bg-white border border-slate-300 rounded-xl px-3 py-2 text-xs font-bold" dir="ltr" />
          </div>
          <div>
            <label class="block text-[11px] font-extrabold text-slate-700 mb-1">كلمة المرور *</label>
            <input type="text" id="u-password" required placeholder="مثال: 123456" class="w-full bg-white border border-slate-300 rounded-xl px-3 py-2 text-xs font-bold" dir="ltr" />
          </div>
        </div>

        <div>
          <label class="block text-[11px] font-extrabold text-slate-700 mb-2">الصلاحيات المسموحة لهذا المستخدم:</label>
          <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-2 text-xs">
            <label class="flex items-center gap-2 bg-white p-2.5 rounded-xl border border-slate-200 cursor-pointer hover:border-indigo-300">
              <input type="checkbox" id="perm-canAdd" class="w-4 h-4 text-indigo-600 rounded" checked />
              <span class="font-bold text-slate-700">إضافة أصناف جديدة</span>
            </label>
            <label class="flex items-center gap-2 bg-white p-2.5 rounded-xl border border-slate-200 cursor-pointer hover:border-indigo-300">
              <input type="checkbox" id="perm-canDispatch" class="w-4 h-4 text-indigo-600 rounded" checked />
              <span class="font-bold text-slate-700">صرف ومرتجع عُهد</span>
            </label>
            <label class="flex items-center gap-2 bg-white p-2.5 rounded-xl border border-slate-200 cursor-pointer hover:border-indigo-300">
              <input type="checkbox" id="perm-canEdit" class="w-4 h-4 text-indigo-600 rounded" />
              <span class="font-bold text-slate-700">تعديل بيانات الأصناف</span>
            </label>
            <label class="flex items-center gap-2 bg-white p-2.5 rounded-xl border border-slate-200 cursor-pointer hover:border-indigo-300">
              <input type="checkbox" id="perm-canDelete" class="w-4 h-4 text-rose-600 rounded" />
              <span class="font-bold text-slate-700">حذف أصناف</span>
            </label>
            <label class="flex items-center gap-2 bg-white p-2.5 rounded-xl border border-slate-200 cursor-pointer hover:border-indigo-300">
              <input type="checkbox" id="perm-canManageCompanies" class="w-4 h-4 text-indigo-600 rounded" />
              <span class="font-bold text-slate-700">إضافة شركات جديدة</span>
            </label>
            <label class="flex items-center gap-2 bg-white p-2.5 rounded-xl border border-slate-200 cursor-pointer hover:border-indigo-300">
              <input type="checkbox" id="perm-canManageFields" class="w-4 h-4 text-indigo-600 rounded" />
              <span class="font-bold text-slate-700">إدارة الخانات الإضافية</span>
            </label>
            <label class="flex items-center gap-2 bg-white p-2.5 rounded-xl border border-slate-200 cursor-pointer hover:border-indigo-300">
              <input type="checkbox" id="perm-canBackup" class="w-4 h-4 text-indigo-600 rounded" />
              <span class="font-bold text-slate-700">باكب وتصدير Excel</span>
            </label>
          </div>
        </div>

        <div class="flex justify-end">
          <button type="submit" class="bg-purple-600 hover:bg-purple-700 text-white px-5 py-2.5 rounded-xl text-xs font-extrabold shadow-sm transition">
            حفظ بيانات المستخدم
          </button>
        </div>
      </form>

      <div class="overflow-x-auto rounded-2xl border border-slate-200">
        <table class="w-full text-right border-collapse text-xs">
          <thead class="bg-slate-100 text-slate-700 font-extrabold border-b border-slate-200">
            <tr>
              <th class="py-2.5 px-3">الاسم</th>
              <th class="py-2.5 px-3">اسم المستخدم</th>
              <th class="py-2.5 px-3">كلمة المرور</th>
              <th class="py-2.5 px-3">الصلاحيات</th>
              <th class="py-2.5 px-3 text-center">تحكم</th>
            </tr>
          </thead>
          <tbody id="users-table-body" class="divide-y divide-slate-100"></tbody>
        </table>
      </div>
    </div>
  </div>

  <!-- ==================== MODAL 4: ADD NEW COMPANY ==================== -->
  <div id="company-modal" class="fixed inset-0 bg-slate-900/75 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-md w-full p-6 shadow-2xl space-y-4">
      <div class="flex items-center justify-between border-b border-slate-100 pb-3">
        <h3 class="text-base font-black text-slate-800 flex items-center gap-2">
          <i data-lucide="building-2" class="w-5 h-5 text-sky-600"></i>
          إضافة شركة جديدة
        </h3>
        <button onclick="closeModal('company-modal')" class="text-slate-400 hover:text-slate-600 p-1">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>
      <form onsubmit="saveNewCompany(event)" class="space-y-4">
        <div>
          <label class="block text-xs font-extrabold text-slate-700 mb-1">اسم الشركة *</label>
          <input type="text" id="new-company-name" required placeholder="مثال: شركة الأمل" class="w-full bg-slate-50 border border-slate-300 rounded-xl px-3.5 py-2.5 text-sm font-bold" />
        </div>
        <div>
          <label class="block text-xs font-extrabold text-slate-700 mb-1">رمز الباركود المختصر للشركة (بالإنجليزية)</label>
          <input type="text" id="new-company-prefix" maxlength="4" placeholder="مثال: AML (اختياري)" class="w-full bg-slate-50 border border-slate-300 rounded-xl px-3.5 py-2.5 text-sm font-bold uppercase" />
        </div>
        <div class="flex justify-end gap-2">
          <button type="button" onclick="closeModal('company-modal')" class="px-4 py-2 rounded-xl text-xs font-bold text-slate-600">إلغاء</button>
          <button type="submit" class="px-5 py-2 rounded-xl text-xs font-extrabold bg-indigo-600 text-white">إضافة الشركة</button>
        </div>
      </form>
    </div>
  </div>

  <!-- ==================== MODAL 5: MANAGE CUSTOM FIELDS ==================== -->
  <div id="fields-modal" class="fixed inset-0 bg-slate-900/75 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-md w-full p-6 shadow-2xl space-y-4">
      <div class="flex items-center justify-between border-b border-slate-100 pb-3">
        <h3 class="text-base font-black text-slate-800 flex items-center gap-2">
          <i data-lucide="columns" class="w-5 h-5 text-amber-500"></i>
          إدارة الخانات والأعمدة الإضافية
        </h3>
        <button onclick="closeModal('fields-modal')" class="text-slate-400 hover:text-slate-600 p-1">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>
      <p class="text-xs text-slate-500">أضف أي خانة إضافية تريدها (مثل: السيريال نمبر، الرامات، ملاحظات) وستظهر في الجدول والإضافة والتصدير.</p>

      <form onsubmit="addCustomField(event)" class="flex gap-2">
        <input type="text" id="new-field-name" required placeholder="اسم الخانة الجديدة..." class="flex-1 bg-slate-50 border border-slate-300 rounded-xl px-3.5 py-2 text-xs font-bold" />
        <button type="submit" class="bg-indigo-600 hover:bg-indigo-700 text-white px-4 py-2 rounded-xl text-xs font-extrabold">+ إضافة</button>
      </form>

      <div id="custom-fields-list" class="space-y-2 max-h-52 overflow-y-auto pt-2"></div>
    </div>
  </div>

  <!-- ==================== MODAL 6: PRINT PREVIEW ==================== -->
  <div id="print-preview-modal" class="fixed inset-0 bg-slate-900/80 backdrop-blur-sm z-50 hidden items-center justify-center p-4 overflow-y-auto">
    <div class="bg-white rounded-3xl max-w-2xl w-full p-6 shadow-2xl space-y-4 my-8">
      <div class="flex items-center justify-between border-b border-slate-100 pb-3 no-print">
        <h3 id="print-modal-title" class="text-base font-black text-slate-800">معاينة الطباعة</h3>
        <div class="flex items-center gap-2">
          <button onclick="window.print()" class="bg-indigo-600 hover:bg-indigo-700 text-white px-4 py-2 rounded-xl text-xs font-extrabold flex items-center gap-1.5">
            <i data-lucide="printer" class="w-4 h-4"></i>
            طباعة الآن
          </button>
          <button onclick="closeModal('print-preview-modal')" class="text-slate-400 hover:text-slate-600 p-1">
            <i data-lucide="x" class="w-5 h-5"></i>
          </button>
        </div>
      </div>

      <div id="print-modal-area" class="p-2"></div>
    </div>
  </div>

  <script>
    // ==================== SAFE STORAGE WRAPPER ====================
    var memoryFallbackStorage = {};

    function safeReadStorage(storageName, key) {
      try {
        var store = window[storageName];
        if (!store) return memoryFallbackStorage[storageName + '_' + key] || null;
        return store.getItem(key);
      } catch (e) {
        return memoryFallbackStorage[storageName + '_' + key] || null;
      }
    }

    function safeWriteStorage(storageName, key, val) {
      memoryFallbackStorage[storageName + '_' + key] = val;
      try {
        var store = window[storageName];
        if (store) store.setItem(key, val);
      } catch (e) {}
    }

    function safeRemoveStorage(storageName, key) {
      delete memoryFallbackStorage[storageName + '_' + key];
      try {
        var store = window[storageName];
        if (store) store.removeItem(key);
      } catch (e) {}
    }

    function safeGetJSON(storageName, key, fallback) {
      try {
        var raw = safeReadStorage(storageName, key);
        if (!raw) return fallback;
        var parsed = JSON.parse(raw);
        return parsed !== null ? parsed : fallback;
      } catch (e) {
        return fallback;
      }
    }

    function safeCreateIcons() {
      try {
        if (window.lucide && typeof window.lucide.createIcons === 'function') {
          window.lucide.createIcons();
        }
      } catch (e) {}
    }

    // ==================== DEFAULT DATA & AUTHENTICATION ====================
    const DEFAULT_COMPANIES = [
      { name: 'نوتك', prefix: 'NT' },
      { name: 'نيو بوكس', prefix: 'NB' },
      { name: 'بي اند جي', prefix: 'BG' },
      { name: 'بركات', prefix: 'BRK' }
    ];

    const DEFAULT_CUSTOM_FIELDS = ['السيريال نمبر', 'ملاحظات'];

    const DEFAULT_ADMIN_USER = {
      id: 'user_admin',
      displayName: 'مدير النظام (Admin)',
      username: 'admin',
      password: '1234',
      role: 'admin',
      permissions: {
        canAdd: true,
        canDispatch: true,
        canEdit: true,
        canDelete: true,
        canManageCompanies: true,
        canManageFields: true,
        canBackup: true
      }
    };

    let loadedCompanies = safeGetJSON('localStorage', 'wh_companies_v3', null);
    let companies = Array.isArray(loadedCompanies) ? loadedCompanies : [...DEFAULT_COMPANIES];
    DEFAULT_COMPANIES.forEach(def => {
      if (!companies.some(c => c && c.name === def.name)) companies.push(def);
    });

    let loadedFields = safeGetJSON('localStorage', 'wh_fields_v3', null);
    let customFields = Array.isArray(loadedFields) ? loadedFields : [...DEFAULT_CUSTOM_FIELDS];

    let loadedItems = safeGetJSON('localStorage', 'wh_items_v3', []);
    let items = Array.isArray(loadedItems) ? loadedItems : [];

    let loadedUsers = safeGetJSON('localStorage', 'wh_users_v4', null);
    let users = Array.isArray(loadedUsers) && loadedUsers.length > 0 ? loadedUsers : [{ ...DEFAULT_ADMIN_USER }];
    if (!users.some(u => u && u.role === 'admin')) {
      users.unshift({ ...DEFAULT_ADMIN_USER });
    }

    let currentUser = safeGetJSON('sessionStorage', 'wh_active_user_v4', null);
    let activeCompanyFilter = '';
    let currentViewMode = 'category';
    let expandedCategories = new Set();

    let html5QrCode = null;
    let isScanning = false;

    if (items.length === 0 && !safeReadStorage('localStorage', 'wh_init_v3')) {
      items = [
        {
          id: 'item_1',
          barcode: 'NB-001',
          company: 'نيو بوكس',
          type: 'لابتوب',
          supplier: 'العربية للحسابات',
          model: 'لاب توب HP G8',
          status: 'متاح في المخزن',
          employee: '',
          department: '',
          custom: { 'السيريال نمبر': 'SN-88101', 'ملاحظات': 'جديد بالكرتونة' },
          updatedAt: new Date().toLocaleDateString('ar-EG')
        },
        {
          id: 'item_2',
          barcode: 'NB-002',
          company: 'نيو بوكس',
          type: 'لابتوب',
          supplier: 'العربية للحسابات',
          model: 'لاب توب HP G8',
          status: 'متاح في المخزن',
          employee: '',
          department: '',
          custom: { 'السيريال نمبر': 'SN-88102', 'ملاحظات': 'جديد بالكرتونة' },
          updatedAt: new Date().toLocaleDateString('ar-EG')
        },
        {
          id: 'item_3',
          barcode: 'NB-003',
          company: 'نيو بوكس',
          type: 'بادات ماوس',
          supplier: 'كيمو ستور',
          model: 'بادات ماوس',
          status: 'عهدة موظف',
          employee: 'شيماء',
          department: 'اوبريشن',
          custom: { 'السيريال نمبر': '-', 'ملاحظات': '' },
          updatedAt: new Date().toLocaleDateString('ar-EG')
        }
      ];
      safeWriteStorage('localStorage', 'wh_init_v3', 'true');
      persistAll();
    }

    // ==================== PERSISTENCE ====================
    function persistAll() {
      safeWriteStorage('localStorage', 'wh_companies_v3', JSON.stringify(companies));
      safeWriteStorage('localStorage', 'wh_fields_v3', JSON.stringify(customFields));
      safeWriteStorage('localStorage', 'wh_items_v3', JSON.stringify(items));
      safeWriteStorage('localStorage', 'wh_users_v4', JSON.stringify(users));

      const badge = document.getElementById('autosave-badge');
      if (badge) {
        badge.innerHTML = `<i data-lucide="check-circle" class="w-3 h-3"></i> محفوظ تلقائياً (${new Date().toLocaleTimeString('ar-EG', { hour: '2-digit', minute: '2-digit' })})`;
      }
      renderDashboardCards();
      populateDropdowns();
      renderInventoryView();
      safeCreateIcons();
    }

    // ==================== AUTH & PERMISSIONS ====================
    async function completeAppLogin(found) {
      currentUser = found;
      safeWriteStorage('sessionStorage', 'wh_active_user_v4', JSON.stringify(found));
      applyUserPermissions();
      showToast(`أهلاً بك يا ${found.displayName} 👋`, 'success');

      if (autoBackupDirHandle) {
        await verifyOrRequestDirPermission(autoBackupDirHandle, true);
      }
      await checkScheduledAutoBackup();
    }

    function logoutUser() {
      currentUser = null;
      safeRemoveStorage('sessionStorage', 'wh_active_user_v4');
      document.getElementById('login-username').value = '';
      document.getElementById('login-password').value = '';
      const screen = document.getElementById('login-screen');
      screen.classList.remove('hidden');
      screen.style.display = 'flex';
    }

    function hasPerm(permKey) {
      if (!currentUser) return false;
      if (currentUser.role === 'admin') return true;
      return Boolean(currentUser.permissions && currentUser.permissions[permKey]);
    }

    function applyUserPermissions() {
      if (!currentUser) return;
      document.getElementById('current-user-display').textContent = currentUser.displayName;
      const roleBadge = document.getElementById('current-user-role-badge');
      if (currentUser.role === 'admin') {
        roleBadge.textContent = 'Admin';
        roleBadge.className = 'text-[10px] font-black px-1.5 py-0.5 rounded bg-purple-600 text-white';
        document.getElementById('btn-manage-users').classList.remove('hidden');
      } else {
        roleBadge.textContent = 'User';
        roleBadge.className = 'text-[10px] font-black px-1.5 py-0.5 rounded bg-sky-600 text-white';
        document.getElementById('btn-manage-users').classList.add('hidden');
      }

      document.getElementById('btn-add-asset').classList.toggle('hidden', !hasPerm('canAdd'));
      document.getElementById('btn-add-company').classList.toggle('hidden', !hasPerm('canManageCompanies'));
      document.getElementById('btn-manage-fields').classList.toggle('hidden', !hasPerm('canManageFields'));
      document.getElementById('backup-controls-desktop').classList.toggle('hidden', !hasPerm('canBackup'));
      document.getElementById('backup-controls-mobile').classList.toggle('hidden', !hasPerm('canBackup'));

      renderInventoryView();
    }

    // ==================== USERS & PERMISSIONS MODAL ====================
    function openUsersModal() {
      if (!currentUser || currentUser.role !== 'admin') return;
      resetUserForm();
      renderUsersTable();
      const m = document.getElementById('users-modal');
      m.classList.remove('hidden');
      m.classList.add('flex');
      safeCreateIcons();
    }

    function resetUserForm() {
      document.getElementById('edit-user-id').value = '';
      document.getElementById('user-form-title').textContent = '+ إضافة مستخدم جديد وتحديد صلاحياته';
      document.getElementById('cancel-user-edit-btn').classList.add('hidden');
      document.getElementById('u-display-name').value = '';
      document.getElementById('u-username').value = '';
      document.getElementById('u-username').disabled = false;
      document.getElementById('u-password').value = '';

      ['canAdd', 'canDispatch'].forEach(k => document.getElementById('perm-' + k).checked = true);
      ['canEdit', 'canDelete', 'canManageCompanies', 'canManageFields', 'canBackup'].forEach(k => document.getElementById('perm-' + k).checked = false);
    }

    function editUser(id) {
      const u = users.find(x => x.id === id);
      if (!u) return;
      document.getElementById('edit-user-id').value = u.id;
      document.getElementById('user-form-title').textContent = `تعديل بيانات وصلاحيات: ${u.displayName}`;
      document.getElementById('cancel-user-edit-btn').classList.remove('hidden');
      document.getElementById('u-display-name').value = u.displayName;
      document.getElementById('u-username').value = u.username;
      document.getElementById('u-username').disabled = (u.role === 'admin');
      document.getElementById('u-password').value = u.password;

      const keys = ['canAdd', 'canDispatch', 'canEdit', 'canDelete', 'canManageCompanies', 'canManageFields', 'canBackup'];
      keys.forEach(k => {
        document.getElementById('perm-' + k).checked = (u.role === 'admin') ? true : Boolean(u.permissions && u.permissions[k]);
        document.getElementById('perm-' + k).disabled = (u.role === 'admin');
      });
    }

    function saveUserForm(e) {
      e.preventDefault();
      const editId = document.getElementById('edit-user-id').value;
      const displayName = document.getElementById('u-display-name').value.trim();
      const username = document.getElementById('u-username').value.trim();
      const password = document.getElementById('u-password').value.trim();

      const perms = {
        canAdd: document.getElementById('perm-canAdd').checked,
        canDispatch: document.getElementById('perm-canDispatch').checked,
        canEdit: document.getElementById('perm-canEdit').checked,
        canDelete: document.getElementById('perm-canDelete').checked,
        canManageCompanies: document.getElementById('perm-canManageCompanies').checked,
        canManageFields: document.getElementById('perm-canManageFields').checked,
        canBackup: document.getElementById('perm-canBackup').checked
      };

      if (editId) {
        const idx = users.findIndex(u => u.id === editId);
        if (idx > -1) {
          users[idx].displayName = displayName;
          users[idx].username = username;
          users[idx].password = password;
          if (users[idx].role !== 'admin') {
            users[idx].permissions = perms;
          }
          if (currentUser && currentUser.id === editId) {
            currentUser = users[idx];
            safeWriteStorage('sessionStorage', 'wh_active_user_v4', JSON.stringify(currentUser));
            applyUserPermissions();
          }
          showToast('تم تحديث بيانات المستخدم بنجاح!', 'success');
        }
      } else {
        if (users.some(u => u.username.toLowerCase() === username.toLowerCase())) {
          showToast('اسم المستخدم موجود بالفعل، اختر اسماً آخر', 'error');
          return;
        }
        users.push({
          id: 'user_' + Date.now(),
          displayName,
          username,
          password,
          role: 'user',
          permissions: perms
        });
        showToast(`تم إنشاء حساب المستخدم (${displayName}) بنجاح!`, 'success');
      }

      persistAll();
      resetUserForm();
      renderUsersTable();
    }

    function deleteUser(id) {
      const u = users.find(x => x.id === id);
      if (!u || u.role === 'admin') return;
      users = users.filter(x => x.id !== id);
      persistAll();
      renderUsersTable();
      showToast('تم حذف المستخدم', 'info');
    }

    function renderUsersTable() {
      const tbody = document.getElementById('users-table-body');
      const permLabels = {
        canAdd: 'إضافة',
        canDispatch: 'صرف/مرتجع',
        canEdit: 'تعديل',
        canDelete: 'حذف',
        canManageCompanies: 'شركات',
        canManageFields: 'خانات',
        canBackup: 'باكب/Excel'
      };

      tbody.innerHTML = users.map(u => {
        const badges = u.role === 'admin'
          ? `<span class="bg-purple-100 text-purple-800 font-black px-2 py-0.5 rounded-full text-[10px]">كل الصلاحيات (Admin)</span>`
          : Object.entries(u.permissions || {})
              .filter(([, val]) => val)
              .map(([k]) => `<span class="bg-slate-100 text-slate-700 font-bold px-2 py-0.5 rounded-md text-[10px]">${permLabels[k] || k}</span>`)
              .join(' ') || `<span class="text-slate-400 text-[10px]">مشاهدة فقط (Read-Only)</span>`;

        return `
          <tr>
            <td class="py-2.5 px-3 font-extrabold text-slate-900">${u.displayName}</td>
            <td class="py-2.5 px-3 font-mono font-bold text-indigo-700">${u.username}</td>
            <td class="py-2.5 px-3 font-mono text-slate-600">${u.password}</td>
            <td class="py-2.5 px-3"><div class="flex flex-wrap gap-1">${badges}</div></td>
            <td class="py-2.5 px-3 text-center">
              <div class="flex items-center justify-center gap-1">
                <button onclick="editUser('${u.id}')" class="p-1.5 bg-indigo-50 text-indigo-700 hover:bg-indigo-100 rounded-lg" title="تعديل">
                  <i data-lucide="edit-3" class="w-3.5 h-3.5"></i>
                </button>
                ${u.role !== 'admin' ? `
                  <button onclick="deleteUser('${u.id}')" class="p-1.5 bg-rose-50 text-rose-700 hover:bg-rose-100 rounded-lg" title="حذف">
                    <i data-lucide="trash-2" class="w-3.5 h-3.5"></i>
                  </button>
                ` : ''}
              </div>
            </td>
          </tr>
        `;
      }).join('');
      safeCreateIcons();
    }

    // ==================== SEQUENTIAL AUTO-BARCODE GENERATOR ====================
    function getMaxNumericSuffix(prefix) {
      let maxNum = 0;
      const upperPrefix = prefix.toUpperCase() + '-';
      items.forEach(it => {
        const b = (it.barcode || '').toUpperCase();
        if (b.startsWith(upperPrefix)) {
          const numPart = parseInt(b.slice(upperPrefix.length), 10);
          if (!isNaN(numPart) && numPart > maxNum) {
            maxNum = numPart;
          }
        }
      });
      return maxNum;
    }

    function generateNextBarcodeForCompany(companyName) {
      const compObj = companies.find(c => c.name === companyName);
      const prefix = (compObj && compObj.prefix) ? compObj.prefix.toUpperCase() : 'IT';
      const nextNum = getMaxNumericSuffix(prefix) + 1;
      return `${prefix}-${String(nextNum).padStart(3, '0')}`;
    }

    function regenerateAutoBarcode() {
      const comp = document.getElementById('form-company').value;
      document.getElementById('form-barcode').value = generateNextBarcodeForCompany(comp);
    }

    function onCompanyOrTypeChange() {
      const editId = document.getElementById('edit-item-id').value;
      if (!editId) regenerateAutoBarcode();
    }

    function handleTypeSelectChange() {
      const val = document.getElementById('form-type').value;
      const customBox = document.getElementById('custom-type-box');
      if (val === 'أخرى') {
        customBox.classList.remove('hidden');
        document.getElementById('form-custom-type').focus();
      } else {
        customBox.classList.add('hidden');
      }
    }

    // ==================== TOAST NOTIFICATIONS ====================
    function showToast(msg, type = 'success') {
      const container = document.getElementById('toast-container');
      const div = document.createElement('div');
      const colors = {
        success: 'bg-emerald-600 text-white',
        info: 'bg-indigo-600 text-white',
        error: 'bg-rose-600 text-white'
      };
      div.className = `${colors[type] || colors.info} px-4 py-3 rounded-xl shadow-xl text-xs md:text-sm font-extrabold text-center transition-all duration-300`;
      div.textContent = msg;
      container.appendChild(div);
      setTimeout(() => {
        div.style.opacity = '0';
        setTimeout(() => div.remove(), 300);
      }, 4200);
    }

    // ==================== DASHBOARD CARDS ====================
    function renderDashboardCards() {
      const grid = document.getElementById('company-cards-grid');
      const resetBtn = document.getElementById('reset-filter-btn');
      resetBtn.classList.toggle('hidden', !activeCompanyFilter);

      grid.innerHTML = companies.map(comp => {
        const compItems = items.filter(i => i.company === comp.name);
        const total = compItems.length;
        const available = compItems.filter(i => i.status === 'متاح في المخزن').length;
        const assigned = compItems.filter(i => i.status === 'عهدة موظف').length;
        const isSelected = activeCompanyFilter === comp.name;

        return `
          <div onclick="toggleCompanyCardFilter('${comp.name}')" class="cursor-pointer rounded-2xl p-4 border-2 transition-all ${isSelected ? 'bg-indigo-50/70 border-indigo-600 shadow-md' : 'bg-white border-slate-200 hover:border-indigo-300 shadow-sm'}">
            <div class="flex items-center justify-between mb-3">
              <div class="flex items-center gap-2">
                <span class="bg-slate-900 text-white text-[10px] font-black px-2 py-0.5 rounded-md">${comp.prefix}</span>
                <h3 class="text-sm font-black text-slate-900">${comp.name}</h3>
              </div>
              <span class="text-xs font-extrabold text-slate-500">الإجمالي: <b class="text-slate-900">${total}</b></span>
            </div>
            <div class="grid grid-cols-2 gap-2 text-center">
              <div class="bg-emerald-50 border border-emerald-100 rounded-xl py-2 px-1">
                <p class="text-[10px] font-bold text-emerald-700">متاح بالمخزن</p>
                <p class="text-lg font-black text-emerald-800">${available}</p>
              </div>
              <div class="bg-amber-50 border border-amber-100 rounded-xl py-2 px-1">
                <p class="text-[10px] font-bold text-amber-700">عهدة موظفين</p>
                <p class="text-lg font-black text-amber-800">${assigned}</p>
              </div>
            </div>
          </div>
        `;
      }).join('');
    }

    function toggleCompanyCardFilter(companyName) {
      activeCompanyFilter = (activeCompanyFilter === companyName) ? '' : companyName;
      document.getElementById('filter-company').value = activeCompanyFilter;
      renderDashboardCards();
      renderInventoryView();
    }

    function clearCompanyFilter() {
      activeCompanyFilter = '';
      document.getElementById('filter-company').value = '';
      renderDashboardCards();
      renderInventoryView();
    }

    // ==================== DROPDOWNS & MODALS ====================
    function populateDropdowns() {
      const compOptions = companies.map(c => `<option value="${c.name}">${c.name} (${c.prefix})</option>`).join('');
      document.getElementById('form-company').innerHTML = compOptions;
      document.getElementById('filter-company').innerHTML = `<option value="">كل الشركات</option>` + compOptions;
      document.getElementById('label-company-filter').innerHTML = `<option value="">كل الشركات</option>` + compOptions;

      const uniqueTypes = [...new Set(items.map(i => i.type).filter(Boolean))];
      const typeOptions = uniqueTypes.map(t => `<option value="${t}">${t}</option>`).join('');
      document.getElementById('filter-type').innerHTML = `<option value="">كل الفئات والأصناف</option>` + typeOptions;
      document.getElementById('label-type-filter').innerHTML = `<option value="">كل الفئات</option>` + typeOptions;
    }

    function openAddModal(editId = null) {
      if (editId && !hasPerm('canEdit')) {
        showToast('ليس لديك صلاحية تعديل الأصناف', 'error');
        return;
      }
      if (!editId && !hasPerm('canAdd')) {
        showToast('ليس لديك صلاحية إضافة أصناف جديدة', 'error');
        return;
      }

      const modal = document.getElementById('item-modal');
      const title = document.getElementById('item-modal-title');
      const qtyBox = document.getElementById('quantity-box');
      const dynamicBox = document.getElementById('dynamic-form-fields');

      dynamicBox.innerHTML = customFields.map(field => `
        <div>
          <label class="block text-xs font-extrabold text-slate-700 mb-1">${field}</label>
          <input type="text" data-custom-field="${field}" placeholder="أدخل ${field}..." class="custom-field-input w-full bg-slate-50 border border-slate-300 rounded-xl px-3.5 py-2 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-indigo-500" />
        </div>
      `).join('');

      if (editId) {
        const item = items.find(i => i.id === editId);
        if (!item) return;
        title.innerHTML = `<i data-lucide="edit-3" class="w-5 h-5 text-indigo-600"></i> تعديل بيانات الصنف (${item.barcode})`;
        document.getElementById('edit-item-id').value = item.id;
        document.getElementById('form-company').value = item.company;

        const standardTypes = ['لابتوب', 'كمبيوتر مكتبي (PC)', 'شاشة', 'ماوس', 'بادات ماوس', 'كيبورد', 'طابعة', 'راوتر / سويتش'];
        if (standardTypes.includes(item.type)) {
          document.getElementById('form-type').value = item.type;
          document.getElementById('custom-type-box').classList.add('hidden');
        } else {
          document.getElementById('form-type').value = 'أخرى';
          document.getElementById('custom-type-box').classList.remove('hidden');
          document.getElementById('form-custom-type').value = item.type;
        }

        document.getElementById('form-barcode').value = item.barcode;
        document.getElementById('form-supplier').value = item.supplier || '';
        document.getElementById('form-model').value = item.model || '';
        qtyBox.classList.add('hidden');

        document.querySelectorAll('.custom-field-input').forEach(inp => {
          const fname = inp.getAttribute('data-custom-field');
          inp.value = (item.custom && item.custom[fname]) || '';
        });
      } else {
        title.innerHTML = `<i data-lucide="package-plus" class="w-5 h-5 text-indigo-600"></i> إضافة صنف / جهاز جديد للمخزن`;
        document.getElementById('edit-item-id').value = '';
        if (activeCompanyFilter) document.getElementById('form-company').value = activeCompanyFilter;
        document.getElementById('form-type').value = 'لابتوب';
        document.getElementById('custom-type-box').classList.add('hidden');
        document.getElementById('form-custom-type').value = '';
        document.getElementById('form-supplier').value = '';
        document.getElementById('form-model').value = '';
        document.getElementById('form-quantity').value = 1;
        qtyBox.classList.remove('hidden');

        regenerateAutoBarcode();
      }

      modal.classList.remove('hidden');
      modal.classList.add('flex');
      safeCreateIcons();
    }

    function saveItemForm(e) {
      e.preventDefault();
      const editId = document.getElementById('edit-item-id').value;
      const company = document.getElementById('form-company').value;
      let type = document.getElementById('form-type').value;
      if (type === 'أخرى') {
        type = document.getElementById('form-custom-type').value.trim() || 'صنف متنوع';
      }

      let startBarcode = document.getElementById('form-barcode').value.trim().toUpperCase();
      if (!startBarcode) {
        startBarcode = generateNextBarcodeForCompany(company);
      }

      const supplier = document.getElementById('form-supplier').value.trim();
      const model = document.getElementById('form-model').value.trim();
      const quantity = parseInt(document.getElementById('form-quantity').value, 10) || 1;

      const customData = {};
      document.querySelectorAll('.custom-field-input').forEach(inp => {
        customData[inp.getAttribute('data-custom-field')] = inp.value.trim();
      });

      if (editId) {
        const idx = items.findIndex(i => i.id === editId);
        if (idx > -1) {
          items[idx] = {
            ...items[idx],
            company,
            type,
            barcode: startBarcode,
            supplier,
            model,
            custom: customData,
            updatedAt: new Date().toLocaleDateString('ar-EG')
          };
          showToast(`تم تعديل الصنف ${startBarcode} بنجاح!`, 'success');
        }
      } else {
        const match = startBarcode.match(/^([A-Z0-9]+-)(\d+)$/);
        let basePrefix = '';
        let baseNum = 1;
        let padLen = 3;

        if (match) {
          basePrefix = match[1];
          baseNum = parseInt(match[2], 10);
          padLen = match[2].length;
        } else {
          const compObj = companies.find(c => c.name === company);
          basePrefix = ((compObj && compObj.prefix) ? compObj.prefix.toUpperCase() : 'IT') + '-';
          baseNum = getMaxNumericSuffix(basePrefix.slice(0, -1)) + 1;
        }

        const newBatch = [];
        for (let i = 0; i < quantity; i++) {
          let candidate = `${basePrefix}${String(baseNum + i).padStart(padLen, '0')}`;
          while (
            items.some(it => it.barcode.toUpperCase() === candidate) ||
            newBatch.some(nb => nb.barcode === candidate)
          ) {
            baseNum++;
            candidate = `${basePrefix}${String(baseNum + i).padStart(padLen, '0')}`;
          }

          newBatch.push({
            id: 'item_' + Date.now() + '_' + i,
            barcode: candidate,
            company,
            type,
            supplier,
            model,
            status: 'متاح في المخزن',
            employee: '',
            department: '',
            custom: { ...customData },
            updatedAt: new Date().toLocaleDateString('ar-EG')
          });
        }

        items = [...newBatch, ...items];
        expandedCategories.add(type);
        showToast(quantity > 1 ? `تمت إضافة ${quantity} أصناف بتسلسل دقيق (${newBatch[0].barcode} إلى ${newBatch[newBatch.length - 1].barcode})!` : `تمت إضافة الصنف (${newBatch[0].barcode}) للمخزن!`, 'success');
      }

      persistAll();
      closeModal('item-modal');
    }

    function closeModal(id) {
      const el = document.getElementById(id);
      el.classList.add('hidden');
      el.classList.remove('flex');
    }

    // ==================== ASSIGN & RETURN ====================
    function openAssignModal(id) {
      if (!hasPerm('canDispatch')) {
        showToast('ليس لديك صلاحية صرف العُهد للموظفين', 'error');
        return;
      }
      const item = items.find(i => i.id === id);
      if (!item) return;

      document.getElementById('assign-item-id').value = item.id;
      document.getElementById('assign-emp-name').value = '';
      document.getElementById('assign-emp-dept').value = '';
      document.getElementById('assign-item-summary').innerHTML = `
        <p><b>الباركود:</b> <span class="text-indigo-700 font-black">${item.barcode}</span> | <b>الشركة:</b> ${item.company}</p>
        <p><b>الفئة والصنف:</b> ${item.type} ${item.model ? '(' + item.model + ')' : ''}</p>
      `;

      const modal = document.getElementById('assign-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
      setTimeout(() => document.getElementById('assign-emp-name').focus(), 100);
    }

    function confirmAssign(e) {
      e.preventDefault();
      const id = document.getElementById('assign-item-id').value;
      const emp = document.getElementById('assign-emp-name').value.trim();
      const dept = document.getElementById('assign-emp-dept').value.trim();

      const idx = items.findIndex(i => i.id === id);
      if (idx > -1) {
        items[idx].status = 'عهدة موظف';
        items[idx].employee = emp;
        items[idx].department = dept;
        items[idx].updatedAt = new Date().toLocaleDateString('ar-EG');
        persistAll();
        showToast(`تم صرف (${items[idx].barcode}) للموظف (${emp}) وخصمه من المخزن!`, 'success');

        if (!document.getElementById('tab-scanner').classList.contains('hidden')) {
          lookupScannedCode(items[idx].barcode);
        }
      }
      closeModal('assign-modal');
    }

    function returnItemToWarehouse(id) {
      if (!hasPerm('canDispatch')) {
        showToast('ليس لديك صلاحية استلام المرتجعات', 'error');
        return;
      }
      const idx = items.findIndex(i => i.id === id);
      if (idx > -1) {
        const prevEmp = items[idx].employee;
        items[idx].status = 'متاح في المخزن';
        items[idx].employee = '';
        items[idx].department = '';
        items[idx].updatedAt = new Date().toLocaleDateString('ar-EG');
        persistAll();
        showToast(`تم إرجاع (${items[idx].barcode}) من (${prevEmp || 'الموظف'}) إلى المخزن!`, 'info');

        if (!document.getElementById('tab-scanner').classList.contains('hidden')) {
          lookupScannedCode(items[idx].barcode);
        }
      }
    }

    function deleteItem(id) {
      if (!hasPerm('canDelete')) {
        showToast('ليس لديك صلاحية حذف الأصناف', 'error');
        return;
      }
      items = items.filter(i => i.id !== id);
      persistAll();
      showToast('تم حذف الصنف من السجل', 'info');
    }

    // ==================== CATEGORIZED ACCORDION & FLAT TABLE VIEW ====================
    function setViewMode(mode) {
      currentViewMode = mode;
      const btnCat = document.getElementById('view-btn-category');
      const btnTab = document.getElementById('view-btn-table');
      const bulkBtns = document.getElementById('accordion-bulk-btns');

      if (mode === 'category') {
        btnCat.className = 'px-3.5 py-1.5 rounded-lg text-xs font-extrabold transition bg-white text-indigo-700 shadow-sm flex items-center gap-1.5';
        btnTab.className = 'px-3.5 py-1.5 rounded-lg text-xs font-extrabold transition text-slate-600 hover:text-slate-900 flex items-center gap-1.5';
        bulkBtns.classList.remove('hidden');
        document.getElementById('category-accordion-container').classList.remove('hidden');
        document.getElementById('flat-table-container').classList.add('hidden');
      } else {
        btnTab.className = 'px-3.5 py-1.5 rounded-lg text-xs font-extrabold transition bg-white text-indigo-700 shadow-sm flex items-center gap-1.5';
        btnCat.className = 'px-3.5 py-1.5 rounded-lg text-xs font-extrabold transition text-slate-600 hover:text-slate-900 flex items-center gap-1.5';
        bulkBtns.classList.add('hidden');
        document.getElementById('category-accordion-container').classList.add('hidden');
        document.getElementById('flat-table-container').classList.remove('hidden');
      }
      renderInventoryView();
    }

    function toggleCategoryCard(catName) {
      if (expandedCategories.has(catName)) {
        expandedCategories.delete(catName);
      } else {
        expandedCategories.add(catName);
      }
      renderInventoryView();
    }

    function toggleAllCategories(expand) {
      if (expand) {
        const filtered = getFilteredItems();
        filtered.forEach(it => expandedCategories.add(it.type || 'أخرى'));
      } else {
        expandedCategories.clear();
      }
      renderInventoryView();
    }

    function getFilteredItems() {
      const q = document.getElementById('search-input').value.trim().toLowerCase();
      const fComp = document.getElementById('filter-company').value;
      const fStatus = document.getElementById('filter-status').value;
      const fType = document.getElementById('filter-type').value;

      return items.filter(item => {
        const customVals = Object.values(item.custom || {}).join(' ').toLowerCase();
        const matchQ =
          item.barcode.toLowerCase().includes(q) ||
          item.company.toLowerCase().includes(q) ||
          item.type.toLowerCase().includes(q) ||
          (item.model && item.model.toLowerCase().includes(q)) ||
          (item.supplier && item.supplier.toLowerCase().includes(q)) ||
          (item.employee && item.employee.toLowerCase().includes(q)) ||
          customVals.includes(q);

        const matchComp = !fComp || item.company === fComp;
        const matchStatus = !fStatus || item.status === fStatus;
        const matchType = !fType || item.type === fType;
        return matchQ && matchComp && matchStatus && matchType;
      });
    }

    function buildTableRowsHTML(list) {
      const canDispatch = hasPerm('canDispatch');
      const canEdit = hasPerm('canEdit');
      const canDelete = hasPerm('canDelete');

      return list.map(item => {
        const isAvailable = item.status === 'متاح في المخزن';
        const statusPill = isAvailable
          ? `<span class="bg-emerald-100 text-emerald-800 text-[11px] font-extrabold px-2.5 py-1 rounded-full whitespace-nowrap">متاح في المخزن</span>`
          : `<span class="bg-amber-100 text-amber-900 text-[11px] font-extrabold px-2.5 py-1 rounded-full whitespace-nowrap">عهدة موظف</span>`;

        const dispatchBtn = canDispatch
          ? (isAvailable
              ? `<button onclick="openAssignModal('${item.id}')" class="bg-emerald-600 hover:bg-emerald-700 text-white text-[11px] font-extrabold px-2.5 py-1.5 rounded-lg transition whitespace-nowrap">صرف</button>`
              : `<button onclick="returnItemToWarehouse('${item.id}')" class="bg-amber-500 hover:bg-amber-600 text-white text-[11px] font-extrabold px-2.5 py-1.5 rounded-lg transition whitespace-nowrap">مرتجع</button>`)
          : '';

        const editBtn = canEdit
          ? `<button onclick="openAddModal('${item.id}')" title="تعديل" class="p-1.5 bg-slate-100 hover:bg-indigo-100 text-slate-700 hover:text-indigo-700 rounded-lg transition"><i data-lucide="edit-3" class="w-4 h-4"></i></button>`
          : '';

        const deleteBtn = canDelete
          ? `<button onclick="deleteItem('${item.id}')" title="حذف" class="p-1.5 bg-slate-100 hover:bg-rose-100 text-slate-700 hover:text-rose-700 rounded-lg transition"><i data-lucide="trash-2" class="w-4 h-4"></i></button>`
          : '';

        return `
          <tr class="hover:bg-slate-50 transition">
            <td class="py-2.5 px-3 font-black text-indigo-700 whitespace-nowrap">${item.barcode}</td>
            <td class="py-2.5 px-3 font-bold text-slate-800 whitespace-nowrap">${item.company}</td>
            <td class="py-2.5 px-3">
              <div class="font-extrabold text-slate-900">${item.model || item.type}</div>
              <div class="text-[10px] text-slate-400">${item.type}</div>
            </td>
            <td class="py-2.5 px-3 text-xs text-slate-600">${item.supplier || '-'}</td>
            <td class="py-2.5 px-3">${statusPill}</td>
            <td class="py-2.5 px-3">
              ${item.employee
                ? `<div class="font-extrabold text-slate-900">${item.employee}</div><div class="text-[11px] text-slate-500">${item.department || ''}</div>`
                : `<span class="text-slate-400 text-xs">-</span>`}
            </td>
            ${customFields.map(f => `<td class="py-2.5 px-3 text-xs text-slate-600">${(item.custom && item.custom[f]) || '-'}</td>`).join('')}
            <td class="py-2.5 px-3">
              <div class="flex items-center justify-center gap-1.5">
                ${dispatchBtn}
                ${editBtn}
                <button onclick="openReceiptPreview('${item.id}')" title="طباعة إيصال استلام عهدة" class="p-1.5 bg-slate-100 hover:bg-sky-100 text-slate-700 hover:text-sky-700 rounded-lg transition">
                  <i data-lucide="file-text" class="w-4 h-4"></i>
                </button>
                <button onclick="openSingleStickerPreview('${item.id}')" title="طباعة ملصق باركود" class="p-1.5 bg-slate-100 hover:bg-purple-100 text-slate-700 hover:text-purple-700 rounded-lg transition">
                  <i data-lucide="qr-code" class="w-4 h-4"></i>
                </button>
                ${deleteBtn}
              </div>
            </td>
          </tr>
        `;
      }).join('');
    }

    function getCategoryIconName(catName) {
      const n = catName.toLowerCase();
      if (n.includes('لاب') || n.includes('laptop')) return 'laptop';
      if (n.includes('كمبيوتر') || n.includes('pc') || n.includes('كيس')) return 'monitor-speaker';
      if (n.includes('شاشة') || n.includes('monitor')) return 'monitor';
      if (n.includes('باد') || n.includes('pad')) return 'square';
      if (n.includes('ماوس') || n.includes('mouse')) return 'mouse';
      if (n.includes('كيبورد') || n.includes('keyboard')) return 'keyboard';
      if (n.includes('طابع') || n.includes('print')) return 'printer';
      return 'package';
    }

    function renderInventoryView() {
      const filtered = getFilteredItems();
      const searchActive = document.getElementById('search-input').value.trim().length > 0;

      const tableHeadersHTML = `
        <tr>
          <th class="py-2.5 px-3">الباركود</th>
          <th class="py-2.5 px-3">الشركة</th>
          <th class="py-2.5 px-3">الموديل / الصنف</th>
          <th class="py-2.5 px-3">المورد</th>
          <th class="py-2.5 px-3">الحالة</th>
          <th class="py-2.5 px-3">الموظف المستلم</th>
          ${customFields.map(f => `<th class="py-2.5 px-3">${f}</th>`).join('')}
          <th class="py-2.5 px-3 text-center">إجراءات</th>
        </tr>
      `;

      document.getElementById('table-head').innerHTML = tableHeadersHTML;
      const tbody = document.getElementById('table-body');
      if (filtered.length === 0) {
        tbody.innerHTML = `<tr><td colspan="${7 + customFields.length}" class="text-center py-10 text-slate-400 font-bold">لا توجد أصناف مطابقة للبحث</td></tr>`;
      } else {
        tbody.innerHTML = buildTableRowsHTML(filtered);
      }

      const accContainer = document.getElementById('category-accordion-container');
      if (filtered.length === 0) {
        accContainer.innerHTML = `
          <div class="text-center py-12 text-slate-400 font-bold bg-slate-50 rounded-2xl border border-dashed border-slate-300">
            لا توجد فئات أو أصناف مطابقة للبحث. اضغط على "+ إضافة صنف" لإضافة أصناف جديدة.
          </div>
        `;
        safeCreateIcons();
        return;
      }

      const groups = {};
      filtered.forEach(item => {
        const cat = item.type || 'أخرى';
        if (!groups[cat]) groups[cat] = [];
        groups[cat].push(item);
      });

      accContainer.innerHTML = Object.entries(groups).map(([catName, catItems]) => {
        const total = catItems.length;
        const avail = catItems.filter(i => i.status === 'متاح في المخزن').length;
        const assigned = catItems.filter(i => i.status === 'عهدة موظف').length;
        const isOpen = searchActive || expandedCategories.has(catName);
        const iconName = getCategoryIconName(catName);

        const compBreakdown = {};
        catItems.forEach(it => {
          compBreakdown[it.company] = (compBreakdown[it.company] || 0) + 1;
        });
        const compBadges = Object.entries(compBreakdown)
          .map(([c, count]) => `<span class="text-[11px] font-bold bg-slate-100 text-slate-600 px-2 py-0.5 rounded-md">${c}: ${count}</span>`)
          .join(' ');

        return `
          <div class="border-2 rounded-2xl overflow-hidden transition-all ${isOpen ? 'border-indigo-300 shadow-md' : 'border-slate-200 hover:border-indigo-200'}">
            <div onclick="toggleCategoryCard('${catName.replace(/'/g, "\\'")}')" class="cursor-pointer bg-slate-50 hover:bg-indigo-50/40 p-4 flex flex-wrap items-center justify-between gap-3 select-none transition">
              <div class="flex items-center gap-3">
                <div class="w-11 h-11 rounded-xl flex items-center justify-center ${isOpen ? 'bg-indigo-600 text-white' : 'bg-white border border-slate-200 text-indigo-600'} shadow-sm transition">
                  <i data-lucide="${iconName}" class="w-5 h-5"></i>
                </div>
                <div>
                  <div class="flex items-center gap-2 flex-wrap">
                    <h3 class="text-base font-black text-slate-900">${catName}</h3>
                    <span class="bg-indigo-600 text-white text-xs font-black px-2.5 py-0.5 rounded-full">العدد: ${total}</span>
                  </div>
                  <div class="flex flex-wrap items-center gap-1.5 mt-1">
                    ${compBadges}
                  </div>
                </div>
              </div>

              <div class="flex items-center gap-2 sm:gap-3">
                <div class="flex items-center gap-1.5 bg-emerald-100/80 border border-emerald-200 text-emerald-900 px-3 py-1.5 rounded-xl text-xs font-extrabold">
                  <span class="w-2 h-2 rounded-full bg-emerald-500"></span>
                  <span>متاح بالمخزن: <b class="text-sm">${avail}</b></span>
                </div>
                <div class="flex items-center gap-1.5 bg-amber-100/80 border border-amber-200 text-amber-900 px-3 py-1.5 rounded-xl text-xs font-extrabold">
                  <span class="w-2 h-2 rounded-full bg-amber-500"></span>
                  <span>منصرف عُهد: <b class="text-sm">${assigned}</b></span>
                </div>
                <div class="p-1.5 rounded-lg bg-white border border-slate-200 text-slate-500">
                  <i data-lucide="${isOpen ? 'chevron-up' : 'chevron-down'}" class="w-5 h-5"></i>
                </div>
              </div>
            </div>

            <div class="${isOpen ? 'block' : 'hidden'} bg-white border-t border-slate-200 overflow-x-auto">
              <table class="w-full text-right border-collapse">
                <thead class="bg-slate-100/80 text-slate-600 text-[11px] font-extrabold border-b border-slate-200">
                  ${tableHeadersHTML}
                </thead>
                <tbody class="divide-y divide-slate-100 text-xs">
                  ${buildTableRowsHTML(catItems)}
                </tbody>
              </table>
            </div>
          </div>
        `;
      }).join('');

      safeCreateIcons();
    }

    // ==================== ADD COMPANY & CUSTOM FIELDS ====================
    function openAddCompanyModal() {
      if (!hasPerm('canManageCompanies')) {
        showToast('ليس لديك صلاحية إضافة شركات جديدة', 'error');
        return;
      }
      document.getElementById('new-company-name').value = '';
      document.getElementById('new-company-prefix').value = '';
      const m = document.getElementById('company-modal');
      m.classList.remove('hidden');
      m.classList.add('flex');
    }

    function saveNewCompany(e) {
      e.preventDefault();
      const name = document.getElementById('new-company-name').value.trim();
      let prefix = document.getElementById('new-company-prefix').value.trim().toUpperCase();
      if (!name) return;
      if (!prefix) prefix = 'CO' + (companies.length + 1);
      if (companies.some(c => c.name === name)) {
        showToast('هذه الشركة موجودة بالفعل!', 'error');
        return;
      }
      companies.push({ name, prefix });
      persistAll();
      closeModal('company-modal');
      showToast(`تمت إضافة شركة (${name}) برمز (${prefix})!`, 'success');
    }

    function openFieldsModal() {
      if (!hasPerm('canManageFields')) {
        showToast('ليس لديك صلاحية إدارة الخانات', 'error');
        return;
      }
      renderCustomFieldsList();
      const m = document.getElementById('fields-modal');
      m.classList.remove('hidden');
      m.classList.add('flex');
    }

    function renderCustomFieldsList() {
      const list = document.getElementById('custom-fields-list');
      list.innerHTML = customFields.map((f, idx) => `
        <div class="flex items-center justify-between bg-slate-50 border border-slate-200 px-3 py-2 rounded-xl text-xs font-bold">
          <span>${f}</span>
          <button onclick="removeCustomField(${idx})" class="text-rose-600 hover:bg-rose-50 p-1 rounded-lg">
            <i data-lucide="trash-2" class="w-4 h-4"></i>
          </button>
        </div>
      `).join('');
      safeCreateIcons();
    }

    function addCustomField(e) {
      e.preventDefault();
      const name = document.getElementById('new-field-name').value.trim();
      if (!name || customFields.includes(name)) return;
      customFields.push(name);
      document.getElementById('new-field-name').value = '';
      persistAll();
      renderCustomFieldsList();
      showToast(`تمت إضافة خانة (${name}) بنجاح!`, 'success');
    }

    function removeCustomField(index) {
      customFields.splice(index, 1);
      persistAll();
      renderCustomFieldsList();
    }

    // ==================== PRINT RECEIPT & BARCODE STICKERS ====================
    function openReceiptPreview(id) {
      const item = items.find(i => i.id === id);
      if (!item) return;

      document.getElementById('print-modal-title').textContent = `إيصال استلام عهدة - ${item.barcode}`;
      const area = document.getElementById('print-modal-area');

      const customRows = customFields.map(f => `
        <tr>
          <td class="border border-slate-300 p-2 font-bold bg-slate-50 w-1/3">${f}</td>
          <td class="border border-slate-300 p-2">${(item.custom && item.custom[f]) || '-'}</td>
        </tr>
      `).join('');

      area.innerHTML = `
        <div class="border-2 border-slate-800 rounded-2xl p-6 space-y-5 text-slate-900 bg-white">
          <div class="flex items-center justify-between border-b-2 border-slate-800 pb-4">
            <div>
              <h2 class="text-xl font-black">نموذج استلام عهدة أجهزة (IT)</h2>
              <p class="text-xs font-bold text-slate-600 mt-1">الشركة: ${item.company} | التاريخ: ${new Date().toLocaleDateString('ar-EG')}</p>
            </div>
            <div class="text-left">
              <span class="text-sm font-black border-2 border-slate-800 px-3 py-1 rounded-lg">${item.barcode}</span>
            </div>
          </div>

          <table class="w-full text-right border-collapse text-xs">
            <tr>
              <td class="border border-slate-300 p-2 font-bold bg-slate-50 w-1/3">اسم الموظف المستلم</td>
              <td class="border border-slate-300 p-2 font-black text-sm">${item.employee || '........................................'}</td>
            </tr>
            <tr>
              <td class="border border-slate-300 p-2 font-bold bg-slate-50">القسم / الإدارة</td>
              <td class="border border-slate-300 p-2">${item.department || '........................................'}</td>
            </tr>
            <tr>
              <td class="border border-slate-300 p-2 font-bold bg-slate-50">نوع الصنف / الفئة</td>
              <td class="border border-slate-300 p-2 font-bold">${item.type}</td>
            </tr>
            <tr>
              <td class="border border-slate-300 p-2 font-bold bg-slate-50">الموديل / المواصفات</td>
              <td class="border border-slate-300 p-2">${item.model || '-'}</td>
            </tr>
            ${customRows}
          </table>

          <p class="text-xs leading-relaxed text-slate-700 bg-slate-50 p-3 rounded-xl border border-slate-200">
            أقر أنا الموقع أدناه باستلامي العهدة الموضحة بياناتها أعلاه بحالة سليمة وصالحة للعمل، وأتعهد بالمحافظة عليها وإعادتها لإدارة تكنولوجيا المعلومات (IT) عند الطلب أو عند إخلاء الطرف.
          </p>

          <div class="grid grid-cols-2 gap-8 pt-6 text-center text-xs font-extrabold">
            <div>
              <p class="mb-8">توقيع الموظف المستلم</p>
              <p>........................................</p>
            </div>
            <div>
              <p class="mb-8">اعتماد مسؤول المخزن (${currentUser ? currentUser.displayName : 'IT'})</p>
              <p>........................................</p>
            </div>
          </div>
        </div>
      `;

      const m = document.getElementById('print-preview-modal');
      m.classList.remove('hidden');
      m.classList.add('flex');
    }

    function openSingleStickerPreview(id) {
      const item = items.find(i => i.id === id);
      if (!item) return;

      document.getElementById('print-modal-title').textContent = `ملصق باركود - ${item.barcode}`;
      const area = document.getElementById('print-modal-area');

      area.innerHTML = `
        <div class="flex justify-center py-6">
          <div class="sticker-card border-2 border-slate-900 rounded-xl p-4 w-64 text-center space-y-2 bg-white">
            <div class="flex justify-between items-center border-b border-slate-200 pb-1 text-xs font-black">
              <span>${item.company}</span>
              <span>${item.type}</span>
            </div>
            <div id="single-qr" class="flex justify-center py-1"></div>
            <svg id="single-barcode" class="w-full max-h-14"></svg>
          </div>
        </div>
      `;

      if (window.QRCode) {
        new QRCode(document.getElementById('single-qr'), {
          text: item.barcode,
          width: 80,
          height: 80
        });
      }
      if (window.JsBarcode) {
        JsBarcode('#single-barcode', item.barcode, {
          format: 'CODE128',
          width: 1.8,
          height: 36,
          fontSize: 13
        });
      }

      const m = document.getElementById('print-preview-modal');
      m.classList.remove('hidden');
      m.classList.add('flex');
    }

    function renderBatchLabels() {
      const grid = document.getElementById('batch-labels-grid');
      const compFilter = document.getElementById('label-company-filter').value;
      const typeFilter = document.getElementById('label-type-filter').value;
      const filtered = items.filter(i => (!compFilter || i.company === compFilter) && (!typeFilter || i.type === typeFilter));

      if (filtered.length === 0) {
        grid.innerHTML = `<div class="col-span-full text-center py-10 text-slate-400 font-bold">لا توجد أصناف لطباعة ملصقاتها</div>`;
        return;
      }

      grid.innerHTML = filtered.map((item, idx) => `
        <div class="sticker-card border border-slate-300 rounded-xl p-3 text-center bg-white flex flex-col items-center justify-between">
          <div class="w-full flex justify-between items-center border-b border-slate-100 pb-1 mb-1.5 text-[11px] font-black">
            <span class="text-indigo-700">${item.company}</span>
            <span class="text-slate-600">${item.type}</span>
          </div>
          <div id="batch-qr-${idx}" class="my-1"></div>
          <svg id="batch-bc-${idx}" class="w-full max-h-12"></svg>
        </div>
      `).join('');

      filtered.forEach((item, idx) => {
        if (window.QRCode) {
          new QRCode(document.getElementById(`batch-qr-${idx}`), {
            text: item.barcode,
            width: 64,
            height: 64
          });
        }
        try {
          if (window.JsBarcode) {
            JsBarcode(`#batch-bc-${idx}`, item.barcode, {
              format: 'CODE128',
              width: 1.5,
              height: 30,
              fontSize: 11,
              margin: 2
            });
          }
        } catch (e) {}
      });
    }

    function printElement(elementId, isGrid = false) {
      const source = document.getElementById(elementId).innerHTML;
      const area = document.getElementById('print-modal-area');
      document.getElementById('print-modal-title').textContent = 'طباعة ملصقات الباركود';
      area.innerHTML = `<div class="${isGrid ? 'sticker-grid-print grid grid-cols-3 gap-3' : ''}">${source}</div>`;
      const m = document.getElementById('print-preview-modal');
      m.classList.remove('hidden');
      m.classList.add('flex');
      setTimeout(() => window.print(), 300);
    }

    // ==================== NAVIGATION & CAMERA SCANNER ====================
    function switchTab(tab) {
      if (tab !== 'scanner' && isScanning) stopScanner();
      document.querySelectorAll('.tab-content').forEach(el => el.classList.add('hidden'));
      document.getElementById(`tab-${tab}`).classList.remove('hidden');

      document.querySelectorAll('.tab-btn').forEach(b => {
        b.classList.remove('bg-indigo-600', 'text-white');
        b.classList.add('text-slate-300', 'hover:bg-slate-700');
      });
      const deskBtn = document.getElementById(`tab-btn-${tab}`);
      if (deskBtn) {
        deskBtn.classList.add('bg-indigo-600', 'text-white');
        deskBtn.classList.remove('text-slate-300', 'hover:bg-slate-700');
      }

      document.querySelectorAll('.mob-btn').forEach(b => {
        b.classList.remove('text-indigo-600', 'font-extrabold');
        b.classList.add('text-slate-500', 'font-bold');
      });
      const mobBtn = document.getElementById(`mob-btn-${tab}`);
      if (mobBtn) {
        mobBtn.classList.add('text-indigo-600', 'font-extrabold');
        mobBtn.classList.remove('text-slate-500', 'font-bold');
      }

      if (tab === 'labels') renderBatchLabels();
    }

    async function startScanner() {
      try {
        if (!window.Html5Qrcode) {
          showToast('مكتبة الكاميرا غير متاحة أوفلاين، اكتب الكود يدوياً بالأسفل', 'error');
          return;
        }
        if (!html5QrCode) html5QrCode = new Html5Qrcode('reader');
        document.getElementById('cam-placeholder').classList.add('hidden');
        document.getElementById('start-cam-btn').classList.add('hidden');
        document.getElementById('stop-cam-btn').classList.remove('hidden');

        await html5QrCode.start(
          { facingMode: 'environment' },
          { fps: 12, qrbox: { width: 220, height: 180 } },
          (code) => lookupScannedCode(code),
          () => {}
        );
        isScanning = true;
      } catch (e) {
        showToast('تعذر فتح الكاميرا، اكتب الكود يدوياً بالأسفل', 'error');
      }
    }

    async function stopScanner() {
      if (html5QrCode && isScanning) {
        try { await html5QrCode.stop(); } catch (e) {}
        isScanning = false;
      }
      document.getElementById('cam-placeholder').classList.remove('hidden');
      document.getElementById('start-cam-btn').classList.remove('hidden');
      document.getElementById('stop-cam-btn').classList.add('hidden');
    }

    function lookupScannedCode(rawCode) {
      const code = (rawCode || '').trim().toUpperCase();
      if (!code) return;
      const box = document.getElementById('scan-result-box');
      const item = items.find(i => i.barcode.toUpperCase() === code);

      if (!item) {
        box.innerHTML = `
          <div class="text-center space-y-3 py-4">
            <span class="bg-rose-100 text-rose-800 text-xs font-extrabold px-3 py-1 rounded-full">كود غير مسجل: ${code}</span>
            <p class="text-sm font-bold text-slate-700">هذا الباركود غير موجود في المخزن حالياً</p>
            ${hasPerm('canAdd') ? `<button onclick="openAddModal()" class="bg-indigo-600 text-white px-4 py-2 rounded-xl text-xs font-extrabold">+ إضافته الآن للمخزن</button>` : ''}
          </div>
        `;
        return;
      }

      const isAvail = item.status === 'متاح في المخزن';
      const actionBtn = hasPerm('canDispatch')
        ? (isAvail
            ? `<button onclick="openAssignModal('${item.id}')" class="w-full bg-emerald-600 hover:bg-emerald-700 text-white py-3 rounded-xl text-sm font-extrabold shadow-md">صرف هذا الصنف لموظف الآن</button>`
            : `<button onclick="returnItemToWarehouse('${item.id}')" class="w-full bg-amber-500 hover:bg-amber-600 text-white py-3 rounded-xl text-sm font-extrabold shadow-md">استلام مرتجع وإعادته للمخزن</button>`)
        : `<p class="text-xs text-rose-600 font-bold text-center">ليس لديك صلاحية الصرف أو المرتجع</p>`;

      box.innerHTML = `
        <div class="text-right space-y-4">
          <div class="flex items-center justify-between border-b border-slate-200 pb-3">
            <div>
              <span class="text-xs font-bold text-slate-500">${item.company}</span>
              <h4 class="text-lg font-black text-indigo-700">${item.barcode} — ${item.type}</h4>
            </div>
            <span class="${isAvail ? 'bg-emerald-100 text-emerald-800' : 'bg-amber-100 text-amber-900'} text-xs font-extrabold px-3 py-1 rounded-full">
              ${item.status}
            </span>
          </div>

          <div class="text-xs space-y-1 text-slate-700">
            <p><b>الموديل:</b> ${item.model || '-'}</p>
            <p><b>المورد:</b> ${item.supplier || '-'}</p>
            ${!isAvail ? `<p><b>العهدة حالياً مع:</b> <span class="text-indigo-700 font-black">${item.employee}</span> (${item.department || '-'})</p>` : ''}
          </div>

          <div class="pt-2">${actionBtn}</div>
        </div>
      `;
    }

    // ==================== EGYPT TIME (Africa/Cairo) & BULLETPROOF AUTO-BACKUP ENGINE (3:30 PM) ====================
    const AUTO_BACKUP_STORAGE_KEY = 'wh_last_auto_backup_date_v2';
    let autoBackupDirHandle = null;
    let autoBackupInProgress = false;

    function getEgyptDateTimeParts() {
      const now = new Date();
      try {
        const formatter = new Intl.DateTimeFormat('en-GB', {
          timeZone: 'Africa/Cairo',
          year: 'numeric',
          month: '2-digit',
          day: '2-digit',
          hour: '2-digit',
          minute: '2-digit',
          second: '2-digit',
          hour12: false
        });
        const parts = {};
        formatter.formatToParts(now).forEach(p => {
          if (p.type !== 'literal') parts[p.type] = p.value;
        });
        const hourNum = parseInt(parts.hour, 10) % 24;
        const minuteNum = parseInt(parts.minute, 10);
        const secondNum = parseInt(parts.second, 10);
        const dateStr = `${parts.year}-${parts.month}-${parts.day}`;
        return { dateStr, hour: hourNum, minute: minuteNum, second: secondNum };
      } catch (e) {
        return {
          dateStr: now.toISOString().slice(0, 10),
          hour: now.getHours(),
          minute: now.getMinutes(),
          second: now.getSeconds()
        };
      }
    }

    function openBackupHandleDB() {
      return new Promise((resolve, reject) => {
        if (!window.indexedDB) return reject(new Error('No IndexedDB'));
        const req = indexedDB.open('wh_autobackup_db', 1);
        req.onupgradeneeded = () => {
          req.result.createObjectStore('handles');
        };
        req.onsuccess = () => resolve(req.result);
        req.onerror = () => reject(req.error);
      });
    }

    async function saveDirHandleToDB(handle) {
      try {
        const db = await openBackupHandleDB();
        const tx = db.transaction('handles', 'readwrite');
        tx.objectStore('handles').put(handle, 'desktop_dir');
      } catch (e) {}
    }

    async function loadDirHandleFromDB() {
      try {
        const db = await openBackupHandleDB();
        return await new Promise((resolve) => {
          const tx = db.transaction('handles', 'readonly');
          const req = tx.objectStore('handles').get('desktop_dir');
          req.onsuccess = () => resolve(req.result || null);
          req.onerror = () => resolve(null);
        });
      } catch (e) {
        return null;
      }
    }

    async function verifyOrRequestDirPermission(handle, askUser = false) {
      if (!handle) return false;
      try {
        const opts = { mode: 'readwrite' };
        if ((await handle.queryPermission(opts)) === 'granted') return true;
        if (askUser && (await handle.requestPermission(opts)) === 'granted') return true;
      } catch (e) {}
      return false;
    }

    function updateBackupFolderUI() {
      const labelEl = document.getElementById('backup-folder-label');
      const btnEl = document.getElementById('btn-set-backup-folder');
      const statusBadge = document.getElementById('autobackup-status-badge');
      const lastDate = safeReadStorage('localStorage', AUTO_BACKUP_STORAGE_KEY);

      if (autoBackupDirHandle) {
        if (labelEl) labelEl.textContent = `مجلد الحفظ: ${autoBackupDirHandle.name}`;
        if (btnEl) {
          btnEl.classList.remove('bg-amber-600', 'hover:bg-amber-500');
          btnEl.classList.add('bg-teal-600', 'hover:bg-teal-500');
        }
      }
      if (statusBadge) {
        statusBadge.innerHTML = `<i data-lucide="clock" class="w-3 h-3"></i> باكب 3:30 م (مصر)${lastDate ? ' • تم اليوم: ' + lastDate : ' • في الانتظار'}`;
        safeCreateIcons();
      }
    }

    async function selectAutoBackupFolder() {
      if (!hasPerm('canBackup')) {
        showToast('ليس لديك صلاحية إعداد النسخ الاحتياطي', 'error');
        return;
      }
      if (!('showDirectoryPicker' in window)) {
        showToast('متصفحك لا يدعم اختيار مجلد مباشر؛ سيتم تنزيل الملف في مجلد التنزيلات المحدد في المتصفح.', 'info');
        return;
      }
      try {
        const handle = await window.showDirectoryPicker({
          id: 'warehouse-desktop-backup',
          mode: 'readwrite',
          startIn: 'desktop'
        });
        autoBackupDirHandle = handle;
        await saveDirHandleToDB(handle);
        updateBackupFolderUI();
        showToast(`تم ربط مجلد (${handle.name}) بنجاح!`, 'success');
      } catch (err) {
        if (err.name !== 'AbortError') {
          showToast('تعذر تحديد المجلد، تأكد من منح الصلاحية للمتصفح.', 'error');
        }
      }
    }

    async function executeBackupSave(mode = 'auto') {
      // mode: 'auto' | 'manual'
      const isAutomatic = (mode === 'auto');
      const { dateStr } = getEgyptDateTimeParts();
      const fileName = `Warehouse_Backup_${dateStr}.json`;
      const payload = {
        version: '4.1',
        developer: 'El-sawy Tech',
        exportedAt: new Date().toISOString(),
        egyptDate: dateStr,
        backupType: isAutomatic ? 'scheduled_3_30pm_egypt' : 'manual',
        companies,
        customFields,
        items,
        users
      };
      const jsonString = JSON.stringify(payload, null, 2);

      // المحاولة 1: الكتابة المباشرة في المجلد المختار إذا كان الإذن متاحاً
      if (autoBackupDirHandle) {
        const permitted = await verifyOrRequestDirPermission(autoBackupDirHandle, !isAutomatic);
        if (permitted) {
          try {
            const fileHandle = await autoBackupDirHandle.getFileHandle(fileName, { create: true });
            const writable = await fileHandle.createWritable();
            await writable.write(jsonString);
            await writable.close();

            if (isAutomatic) {
              safeWriteStorage('localStorage', AUTO_BACKUP_STORAGE_KEY, dateStr);
              updateBackupFolderUI();
            }
            showToast(
              isAutomatic
                ? `⏰ تم حفظ الباكب التلقائي (3:30 م) داخل (${autoBackupDirHandle.name}) باسم ${fileName}`
                : `تم حفظ النسخة الاحتياطية اليدوية داخل (${autoBackupDirHandle.name}) باسم ${fileName}`,
              'success'
            );
            return true;
          } catch (err) {
            console.error('Direct folder write failed, falling back to browser download:', err);
          }
        }
      }

      // المحاولة 2: التنزيل المباشر في مجلد التنزيلات الافتراضي للمتصفح
      try {
        const blob = new Blob([jsonString], { type: 'application/json' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.style.display = 'none';
        a.href = url;
        a.download = fileName;
        document.body.appendChild(a);
        a.click();
        setTimeout(() => {
          document.body.removeChild(a);
          URL.revokeObjectURL(url);
        }, 1500);

        if (isAutomatic) {
          safeWriteStorage('localStorage', AUTO_BACKUP_STORAGE_KEY, dateStr);
          updateBackupFolderUI();
        }
        showToast(
          isAutomatic
            ? `⏰ تم تنزيل الباكب التلقائي (3:30 م بتوقيت مصر): ${fileName}`
            : `تم تحميل الباكب اليدوي: ${fileName}`,
          'success'
        );
        return true;
      } catch (err) {
        console.error('Download fallback failed:', err);
        return false;
      }
    }

    async function checkScheduledAutoBackup() {
      if (autoBackupInProgress) return;
      const { dateStr, hour, minute } = getEgyptDateTimeParts();
      const lastBackupDate = safeReadStorage('localStorage', AUTO_BACKUP_STORAGE_KEY);

      // الساعة 3:30 مساءً بتوقيت مصر (15:30) أو بعدها إذا لم تُؤخذ نسخة اليوم بعد
      const isTimeReached = (hour > 15) || (hour === 15 && minute >= 30);
      if (lastBackupDate !== dateStr && isTimeReached) {
        autoBackupInProgress = true;
        try {
          await executeBackupSave('auto');
        } finally {
          autoBackupInProgress = false;
        }
      }
    }

    // زر اختبار الباكب التلقائي فوراً
    async function testAutoBackupNow() {
      if (!hasPerm('canBackup')) {
        showToast('ليس لديك صلاحية النسخ الاحتياطي', 'error');
        return;
      }
      safeRemoveStorage('localStorage', AUTO_BACKUP_STORAGE_KEY);
      updateBackupFolderUI();
      await executeBackupSave('auto');
    }

    // إعادة تنشيط إذن المجلد عند أي ضغطة للمستخدم في الصفحة
    document.addEventListener('click', async () => {
      if (autoBackupDirHandle) {
        try {
          const state = await autoBackupDirHandle.queryPermission({ mode: 'readwrite' });
          if (state === 'prompt') {
            await autoBackupDirHandle.requestPermission({ mode: 'readwrite' });
            updateBackupFolderUI();
          }
        } catch (e) {}
      }
    }, { passive: true });

    // ==================== BACKUP, RESTORE & EXCEL EXPORT ====================
    function downloadBackup() {
      if (!hasPerm('canBackup')) {
        showToast('ليس لديك صلاحية تحميل النسخ الاحتياطية', 'error');
        return;
      }
      executeBackupSave('manual');
    }

    function restoreBackup(event) {
      if (!hasPerm('canBackup')) {
        showToast('ليس لديك صلاحية استرجاع النسخ الاحتياطية', 'error');
        return;
      }
      const file = event.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = function (e) {
        try {
          const data = JSON.parse(e.target.result);
          if (Array.isArray(data.items)) {
            items = data.items;
            if (Array.isArray(data.companies)) companies = data.companies;
            if (Array.isArray(data.customFields)) customFields = data.customFields;
            if (Array.isArray(data.users) && data.users.length > 0) users = data.users;
            persistAll();
            showToast(`تم استرجاع النسخة الاحتياطية وتنظيمها بالفئات بنجاح (${items.length} صنف)!`, 'success');
          } else {
            showToast('ملف النسخة الاحتياطية غير صحيح', 'error');
          }
        } catch (err) {
          showToast('حدث خطأ أثناء قراءة الملف', 'error');
        }
        event.target.value = '';
      };
      reader.readAsText(file);
    }

    function exportCSV() {
      if (!hasPerm('canBackup')) {
        showToast('ليس لديك صلاحية تصدير الإكسل', 'error');
        return;
      }
      if (items.length === 0) {
        showToast('لا توجد أصناف لتصديرها', 'error');
        return;
      }
      const { dateStr } = getEgyptDateTimeParts();
      const headers = ['الباركود', 'الشركة', 'الفئة / الصنف', 'الموديل', 'المورد', 'الحالة', 'الموظف المستلم', 'القسم', ...customFields, 'آخر تحديث'];
      const rows = items.map(it => [
        it.barcode,
        it.company,
        it.type,
        it.model,
        it.supplier,
        it.status,
        it.employee,
        it.department,
        ...customFields.map(f => (it.custom && it.custom[f]) || ''),
        it.updatedAt
      ].map(v => `"${String(v || '').replace(/"/g, '""')}"`).join(','));

      const csv = '\uFEFF' + [headers.join(','), ...rows].join('\n');
      const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `تقرير_المخزن_والعهد_${dateStr}.csv`;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      showToast('تم تصدير ملف Excel بنجاح!', 'success');
    }

    // ==================== INITIALIZE ====================
    async function initApp() {
      try {
        persistAll();
        if (currentUser) {
          const screen = document.getElementById('login-screen');
          if (screen) {
            screen.classList.add('hidden');
            screen.style.display = 'none';
          }
          applyUserPermissions();
        }
        autoBackupDirHandle = await loadDirHandleFromDB();
        updateBackupFolderUI();
        await checkScheduledAutoBackup();
        setInterval(checkScheduledAutoBackup, 10000);
      } catch (e) {
        console.error(e);
      } finally {
        safeCreateIcons();
      }
    }

    if (document.readyState === 'loading') {
      document.addEventListener('DOMContentLoaded', initApp);
    } else {
      initApp();
    }
  </script>
</body>
</html>
 <!-- ==================== APP + FIREBASE UNIFIED MODULE ==================== -->
  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";
    import { getDatabase, ref, set, onValue } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-database.js";

    const firebaseConfig = {
      apiKey: "AIzaSyCk01i6rcrXBtMn6tOzKa28zxH5heEcEgQ",
      authDomain: "bgshiping.firebaseapp.com",
      databaseURL: "https://bgshiping-default-rtdb.firebaseio.com",
      projectId: "bgshiping",
      storageBucket: "bgshiping.firebasestorage.app",
      messagingSenderId: "998379588488",
      appId: "1:998379588488:web:357fbf14caf5f9182cc83d",
      measurementId: "G-YTBZQT0BZ1"
    };

    const app = initializeApp(firebaseConfig);
    const db = getDatabase(app);
    const dbRef = ref(db, "bg_warehouse_sync");

    const DEFAULT_COMPANIES = [
      { name: 'نوتك', prefix: 'NT' },
      { name: 'نيو بوكس', prefix: 'NB' },
      { name: 'بي اند جي', prefix: 'BG' },
      { name: 'بركات', prefix: 'BRK' }
    ];
    const DEFAULT_CUSTOM_FIELDS = ['السيريال نمبر', 'ملاحظات'];
    const DEFAULT_ADMIN_USER = {
      id: 'user_admin',
      displayName: 'مدير النظام (Admin)',
      username: 'admin',
      password: '1234',
      role: 'admin',
      permissions: { canAdd: true, canDispatch: true, canEdit: true, canDelete: true, canManageCompanies: true, canManageFields: true, canBackup: true }
    };

    let companies = JSON.parse(localStorage.getItem('wh_companies_v3') || 'null') || [...DEFAULT_COMPANIES];
    let customFields = JSON.parse(localStorage.getItem('wh_fields_v3') || 'null') || [...DEFAULT_CUSTOM_FIELDS];
    let items = JSON.parse(localStorage.getItem('wh_items_v3') || '[]');
    let users = JSON.parse(localStorage.getItem('wh_users_v4') || 'null') || [{ ...DEFAULT_ADMIN_USER }];
    if (!users.some(u => u && u.role === 'admin')) users.unshift({ ...DEFAULT_ADMIN_USER });

    let currentUser = JSON.parse(sessionStorage.getItem('wh_active_user_v4') || 'null');
    let activeCompanyFilter = '';
    let currentViewMode = 'category';
    let expandedCategories = new Set();
    let html5QrCode = null;
    let isScanning = false;
    let lastLocalPush = 0;

    function safeCreateIcons() {
      try { if (window.lucide) window.lucide.createIcons(); } catch (e) {}
    }

    function showToast(msg, type = 'success') {
      const c = document.getElementById('toast-container');
      const d = document.createElement('div');
      d.className = `${type === 'error' ? 'bg-rose-600' : type === 'info' ? 'bg-indigo-600' : 'bg-emerald-600'} text-white px-4 py-3 rounded-xl shadow-xl text-xs font-extrabold text-center`;
      d.textContent = msg;
      c.appendChild(d);
      setTimeout(() => d.remove(), 3500);
    }

    function saveLocalOnly() {
      localStorage.setItem('wh_companies_v3', JSON.stringify(companies));
      localStorage.setItem('wh_fields_v3', JSON.stringify(customFields));
      localStorage.setItem('wh_items_v3', JSON.stringify(items));
      localStorage.setItem('wh_users_v4', JSON.stringify(users));
      renderAll();
    }

    function persistAll() {
      saveLocalOnly();
      lastLocalPush = Date.now();
      const badge = document.getElementById('autosave-badge');
      if (badge) badge.textContent = 'جاري الرفع...';
      set(dbRef, {
        companies,
        customFields,
        items,
        users,
        updatedAt: lastLocalPush
      }).then(() => {
        if (badge) badge.textContent = `✓ متزامن (${new Date().toLocaleTimeString('ar-EG', { hour: '2-digit', minute: '2-digit' })})`;
      }).catch(err => {
        if (badge) badge.textContent = '⚠ خطأ في الرفع';
        showToast('فشل الحفظ على Firebase: ' + err.message, 'error');
      });
    }

    onValue(dbRef, (snapshot) => {
      const data = snapshot.val();
      const badge = document.getElementById('autosave-badge');
      if (!data) {
        if (badge) badge.textContent = '✓ متصل (فارغ)';
        return;
      }
      if (data.updatedAt && Math.abs(data.updatedAt - lastLocalPush) < 2500) return;

      if (Array.isArray(data.companies)) companies = data.companies;
      if (Array.isArray(data.customFields)) customFields = data.customFields;
      if (Array.isArray(data.items)) items = data.items;
      if (Array.isArray(data.users) && data.users.length > 0) users = data.users;
      saveLocalOnly();
      if (badge) badge.textContent = `✓ متزامن لحظياً (${new Date().toLocaleTimeString('ar-EG', { hour: '2-digit', minute: '2-digit' })})`;
    }, (err) => {
      const badge = document.getElementById('autosave-badge');
      if (badge) badge.textContent = '⚠ غير متصل';
      showToast('خطأ قراءة Firebase: ' + err.message, 'error');
    });

    function renderAll() {
      renderDashboardCards();
      populateDropdowns();
      renderInventoryView();
      if (document.getElementById('users-modal').classList.contains('flex')) renderUsersTable();
      safeCreateIcons();
    }

    function hasPerm(k) {
      if (!currentUser) return false;
      if (currentUser.role === 'admin') return true;
      return Boolean(currentUser.permissions && currentUser.permissions[k]);
    }

    function applyUserPermissions() {
      if (!currentUser) return;
      document.getElementById('current-user-display').textContent = currentUser.displayName;
      const rb = document.getElementById('current-user-role-badge');
      rb.textContent = currentUser.role === 'admin' ? 'Admin' : 'User';
      rb.className = `text-[10px] font-black px-1.5 py-0.5 rounded text-white ${currentUser.role === 'admin' ? 'bg-purple-600' : 'bg-sky-600'}`;
      document.getElementById('btn-manage-users').classList.toggle('hidden', currentUser.role !== 'admin');
      document.getElementById('btn-add-asset').classList.toggle('hidden', !hasPerm('canAdd'));
      document.getElementById('btn-add-company').classList.toggle('hidden', !hasPerm('canManageCompanies'));
      document.getElementById('btn-manage-fields').classList.toggle('hidden', !hasPerm('canManageFields'));
      document.getElementById('backup-controls-desktop').classList.toggle('hidden', !hasPerm('canBackup'));
      renderInventoryView();
    }

    window.executeLoginNow = () => {
      const uname = document.getElementById('login-username').value.trim().toLowerCase();
      const pass = document.getElementById('login-password').value.trim();
      const errBox = document.getElementById('login-error-msg');
      const found = users.find(u => String(u.username || '').trim().toLowerCase() === uname && String(u.password || '').trim() === pass);
      if (!found) {
        errBox.textContent = 'اسم المستخدم أو كلمة المرور غير صحيحة!';
        errBox.classList.remove('hidden');
        return;
      }
      errBox.classList.add('hidden');
      currentUser = found;
      sessionStorage.setItem('wh_active_user_v4', JSON.stringify(found));
      document.getElementById('login-screen').classList.add('hidden');
      applyUserPermissions();
      showToast(`أهلاً بك يا ${found.displayName}`);
    };

    window.logoutUser = () => {
      currentUser = null;
      sessionStorage.removeItem('wh_active_user_v4');
      document.getElementById('login-username').value = '';
      document.getElementById('login-password').value = '';
      document.getElementById('login-screen').classList.remove('hidden');
    };

    document.getElementById('login-password').addEventListener('keydown', e => { if (e.key === 'Enter') window.executeLoginNow(); });

    function renderDashboardCards() {
      const grid = document.getElementById('company-cards-grid');
      document.getElementById('reset-filter-btn').classList.toggle('hidden', !activeCompanyFilter);
      grid.innerHTML = companies.map(comp => {
        const compItems = items.filter(i => i.company === comp.name);
        const avail = compItems.filter(i => i.status === 'متاح في المخزن').length;
        const assigned = compItems.filter(i => i.status === 'عهدة موظف').length;
        const sel = activeCompanyFilter === comp.name;
        return `
          <div onclick="toggleCompanyCardFilter('${comp.name}')" class="cursor-pointer rounded-2xl p-4 border-2 ${sel ? 'bg-indigo-50 border-indigo-600' : 'bg-white border-slate-200'}">
            <div class="flex justify-between mb-3">
              <div class="flex items-center gap-2"><span class="bg-slate-900 text-white text-[10px] font-black px-2 py-0.5 rounded">${comp.prefix}</span><h3 class="text-sm font-black">${comp.name}</h3></div>
              <span class="text-xs font-bold text-slate-500">الإجمالي: <b>${compItems.length}</b></span>
            </div>
            <div class="grid grid-cols-2 gap-2 text-center">
              <div class="bg-emerald-50 rounded-xl py-2"><p class="text-[10px] font-bold text-emerald-700">متاح</p><p class="text-lg font-black text-emerald-800">${avail}</p></div>
              <div class="bg-amber-50 rounded-xl py-2"><p class="text-[10px] font-bold text-amber-700">عهدة</p><p class="text-lg font-black text-amber-800">${assigned}</p></div>
            </div>
          </div>`;
      }).join('');
    }

    window.toggleCompanyCardFilter = (name) => {
      activeCompanyFilter = activeCompanyFilter === name ? '' : name;
      document.getElementById('filter-company').value = activeCompanyFilter;
      renderAll();
    };
    window.clearCompanyFilter = () => { activeCompanyFilter = ''; document.getElementById('filter-company').value = ''; renderAll(); };

    function populateDropdowns() {
      const co = companies.map(c => `<option value="${c.name}">${c.name} (${c.prefix})</option>`).join('');
      document.getElementById('form-company').innerHTML = co;
      document.getElementById('filter-company').innerHTML = `<option value="">كل الشركات</option>` + co;
      document.getElementById('label-company-filter').innerHTML = `<option value="">كل الشركات</option>` + co;
      const to = [...new Set(items.map(i => i.type).filter(Boolean))].map(t => `<option value="${t}">${t}</option>`).join('');
      document.getElementById('filter-type').innerHTML = `<option value="">كل الفئات</option>` + to;
      document.getElementById('label-type-filter').innerHTML = `<option value="">كل الفئات</option>` + to;
    }

    function getNextBarcode(companyName) {
      const c = companies.find(x => x.name === companyName);
      const prefix = (c && c.prefix ? c.prefix : 'IT').toUpperCase();
      let max = 0;
      items.forEach(it => {
        const b = (it.barcode || '').toUpperCase();
        if (b.startsWith(prefix + '-')) {
          const n = parseInt(b.slice(prefix.length + 1), 10);
          if (!isNaN(n) && n > max) max = n;
        }
      });
      return `${prefix}-${String(max + 1).padStart(3, '0')}`;
    }

    window.onCompanyOrTypeChange = () => {
      if (!document.getElementById('edit-item-id').value)
        document.getElementById('form-barcode').value = getNextBarcode(document.getElementById('form-company').value);
    };
    window.handleTypeSelectChange = () => {
      document.getElementById('custom-type-box').classList.toggle('hidden', document.getElementById('form-type').value !== 'أخرى');
    };

    window.openAddModal = (editId = null) => {
      if (editId && !hasPerm('canEdit')) return showToast('ليس لديك صلاحية التعديل', 'error');
      if (!editId && !hasPerm('canAdd')) return showToast('ليس لديك صلاحية الإضافة', 'error');
      document.getElementById('dynamic-form-fields').innerHTML = customFields.map(f =>
        `<div><label class="block text-xs font-extrabold mb-1">${f}</label><input type="text" data-custom-field="${f}" class="custom-field-input w-full bg-slate-50 border rounded-xl px-3 py-2 text-sm" /></div>`
      ).join('');
      if (editId) {
        const it = items.find(i => i.id === editId);
        document.getElementById('item-modal-title').textContent = `تعديل (${it.barcode})`;
        document.getElementById('edit-item-id').value = it.id;
        document.getElementById('form-company').value = it.company;
        document.getElementById('form-barcode').value = it.barcode;
        document.getElementById('form-supplier').value = it.supplier || '';
        document.getElementById('form-model').value = it.model || '';
        document.getElementById('quantity-box').classList.add('hidden');
        document.querySelectorAll('.custom-field-input').forEach(inp => inp.value = (it.custom && it.custom[inp.dataset.customField]) || '');
      } else {
        document.getElementById('item-modal-title').textContent = 'إضافة صنف جديد';
        document.getElementById('edit-item-id').value = '';
        if (activeCompanyFilter) document.getElementById('form-company').value = activeCompanyFilter;
        document.getElementById('form-barcode').value = getNextBarcode(document.getElementById('form-company').value);
        document.getElementById('form-supplier').value = '';
        document.getElementById('form-model').value = '';
        document.getElementById('form-quantity').value = 1;
        document.getElementById('quantity-box').classList.remove('hidden');
      }
      document.getElementById('item-modal').classList.remove('hidden');
      document.getElementById('item-modal').classList.add('flex');
    };

    window.saveItemForm = (e) => {
      e.preventDefault();
      const editId = document.getElementById('edit-item-id').value;
      const company = document.getElementById('form-company').value;
      let type = document.getElementById('form-type').value;
      if (type === 'أخرى') type = document.getElementById('form-custom-type').value.trim() || 'متنوع';
      const startBc = document.getElementById('form-barcode').value.trim().toUpperCase();
      const supplier = document.getElementById('form-supplier').value.trim();
      const model = document.getElementById('form-model').value.trim();
      const qty = parseInt(document.getElementById('form-quantity').value, 10) || 1;
      const custom = {};
      document.querySelectorAll('.custom-field-input').forEach(inp => custom[inp.dataset.customField] = inp.value.trim());

      if (editId) {
        const idx = items.findIndex(i => i.id === editId);
        if (idx > -1) items[idx] = { ...items[idx], company, type, barcode: startBc, supplier, model, custom, updatedAt: new Date().toLocaleDateString('ar-EG') };
      } else {
        const m = startBc.match(/^([A-Z0-9]+-)(\d+)$/);
        let pref = m ? m[1] : 'IT-';
        let num = m ? parseInt(m[2], 10) : items.length + 1;
        for (let i = 0; i < qty; i++) {
          let bc = `${pref}${String(num + i).padStart(3, '0')}`;
          while (items.some(x => x.barcode === bc)) { num++; bc = `${pref}${String(num + i).padStart(3, '0')}`; }
          items.unshift({ id: 'item_' + Date.now() + '_' + i, barcode: bc, company, type, supplier, model, status: 'متاح في المخزن', employee: '', department: '', custom: { ...custom }, updatedAt: new Date().toLocaleDateString('ar-EG') });
        }
        expandedCategories.add(type);
      }
      persistAll();
      window.closeModal('item-modal');
    };

    window.openAssignModal = (id) => {
      if (!hasPerm('canDispatch')) return showToast('ليس لديك صلاحية الصرف', 'error');
      const it = items.find(i => i.id === id);
      document.getElementById('assign-item-id').value = id;
      document.getElementById('assign-item-summary').innerHTML = `<b>${it.barcode}</b> - ${it.company} - ${it.type}`;
      document.getElementById('assign-modal').classList.remove('hidden');
      document.getElementById('assign-modal').classList.add('flex');
    };

    window.confirmAssign = (e) => {
      e.preventDefault();
      const idx = items.findIndex(i => i.id === document.getElementById('assign-item-id').value);
      if (idx > -1) {
        items[idx].status = 'عهدة موظف';
        items[idx].employee = document.getElementById('assign-emp-name').value.trim();
        items[idx].department = document.getElementById('assign-emp-dept').value.trim();
        items[idx].updatedAt = new Date().toLocaleDateString('ar-EG');
        persistAll();
      }
      window.closeModal('assign-modal');
    };

    window.returnItemToWarehouse = (id) => {
      if (!hasPerm('canDispatch')) return showToast('ليس لديك صلاحية المرتجع', 'error');
      const idx = items.findIndex(i => i.id === id);
      if (idx > -1) {
        items[idx].status = 'متاح في المخزن';
        items[idx].employee = '';
        items[idx].department = '';
        items[idx].updatedAt = new Date().toLocaleDateString('ar-EG');
        persistAll();
      }
    };

    window.deleteItem = (id) => {
      if (!hasPerm('canDelete')) return showToast('ليس لديك صلاحية الحذف', 'error');
      items = items.filter(i => i.id !== id);
      persistAll();
    };

    window.openUsersModal = () => {
      if (!currentUser || currentUser.role !== 'admin') return;
      window.resetUserForm();
      renderUsersTable();
      document.getElementById('users-modal').classList.remove('hidden');
      document.getElementById('users-modal').classList.add('flex');
    };

    window.resetUserForm = () => {
      document.getElementById('edit-user-id').value = '';
      document.getElementById('u-display-name').value = '';
      document.getElementById('u-username').value = '';
      document.getElementById('u-username').disabled = false;
      document.getElementById('u-password').value = '';
      document.getElementById('cancel-user-edit-btn').classList.add('hidden');
    };

    window.editUser = (id) => {
      const u = users.find(x => x.id === id);
      document.getElementById('edit-user-id').value = u.id;
      document.getElementById('u-display-name').value = u.displayName;
      document.getElementById('u-username').value = u.username;
      document.getElementById('u-username').disabled = u.role === 'admin';
      document.getElementById('u-password').value = u.password;
      document.getElementById('cancel-user-edit-btn').classList.remove('hidden');
    };

    window.saveUserForm = (e) => {
      e.preventDefault();
      const id = document.getElementById('edit-user-id').value;
      const displayName = document.getElementById('u-display-name').value.trim();
      const username = document.getElementById('u-username').value.trim();
      const password = document.getElementById('u-password').value.trim();
      const permissions = {
        canAdd: document.getElementById('perm-canAdd').checked,
        canDispatch: document.getElementById('perm-canDispatch').checked,
        canEdit: document.getElementById('perm-canEdit').checked,
        canDelete: document.getElementById('perm-canDelete').checked,
        canManageCompanies: document.getElementById('perm-canManageCompanies').checked,
        canManageFields: document.getElementById('perm-canManageFields').checked,
        canBackup: document.getElementById('perm-canBackup').checked
      };
      if (id) {
        const idx = users.findIndex(u => u.id === id);
        if (idx > -1) {
          users[idx] = { ...users[idx], displayName, username, password, permissions: users[idx].role === 'admin' ? users[idx].permissions : permissions };
        }
      } else {
        if (users.some(u => u.username.toLowerCase() === username.toLowerCase())) return showToast('المستخدم موجود بالفعل', 'error');
        users.push({ id: 'user_' + Date.now(), displayName, username, password, role: 'user', permissions });
      }
      persistAll();
      window.resetUserForm();
      renderUsersTable();
      showToast('تم حفظ المستخدم ومزامنته');
    };

    window.deleteUser = (id) => {
      users = users.filter(u => u.id !== id || u.role === 'admin');
      persistAll();
      renderUsersTable();
    };

    function renderUsersTable() {
      document.getElementById('users-table-body').innerHTML = users.map(u => `
        <tr>
          <td class="p-2.5 font-bold">${u.displayName}</td>
          <td class="p-2.5 font-mono text-indigo-700">${u.username}</td>
          <td class="p-2.5 font-mono">${u.password}</td>
          <td class="p-2.5">${u.role === 'admin' ? 'Admin' : 'User'}</td>
          <td class="p-2.5 text-center">
            <button onclick="editUser('${u.id}')" class="px-2 py-1 bg-indigo-50 text-indigo-700 rounded">تعديل</button>
            ${u.role !== 'admin' ? `<button onclick="deleteUser('${u.id}')" class="px-2 py-1 bg-rose-50 text-rose-700 rounded">حذف</button>` : ''}
          </td>
        </tr>`).join('');
    }

    window.openAddCompanyModal = () => { document.getElementById('company-modal').classList.remove('hidden'); document.getElementById('company-modal').classList.add('flex'); };
    window.saveNewCompany = (e) => {
      e.preventDefault();
      const name = document.getElementById('new-company-name').value.trim();
      const prefix = document.getElementById('new-company-prefix').value.trim().toUpperCase() || 'CO' + (companies.length + 1);
      if (!companies.some(c => c.name === name)) { companies.push({ name, prefix }); persistAll(); }
      window.closeModal('company-modal');
    };

    window.openFieldsModal = () => {
      document.getElementById('custom-fields-list').innerHTML = customFields.map((f, i) => `<div class="flex justify-between bg-slate-50 p-2 rounded-xl text-xs font-bold"><span>${f}</span><button onclick="removeCustomField(${i})" class="text-rose-600">حذف</button></div>`).join('');
      document.getElementById('fields-modal').classList.remove('hidden');
      document.getElementById('fields-modal').classList.add('flex');
    };
    window.addCustomField = (e) => {
      e.preventDefault();
      const n = document.getElementById('new-field-name').value.trim();
      if (n && !customFields.includes(n)) { customFields.push(n); persistAll(); window.openFieldsModal(); }
      document.getElementById('new-field-name').value = '';
    };
    window.removeCustomField = (i) => { customFields.splice(i, 1); persistAll(); window.openFieldsModal(); };

    window.closeModal = (id) => { const el = document.getElementById(id); el.classList.add('hidden'); el.classList.remove('flex'); };
    window.setViewMode = (m) => {
      currentViewMode = m;
      document.getElementById('category-accordion-container').classList.toggle('hidden', m !== 'category');
      document.getElementById('flat-table-container').classList.toggle('hidden', m !== 'table');
      renderInventoryView();
    };
    window.toggleCategoryCard = (n) => { expandedCategories.has(n) ? expandedCategories.delete(n) : expandedCategories.add(n); renderInventoryView(); };
    window.toggleAllCategories = (ex) => { ex ? items.forEach(i => expandedCategories.add(i.type || 'أخرى')) : expandedCategories.clear(); renderInventoryView(); };

    function getFilteredItems() {
      const q = document.getElementById('search-input').value.trim().toLowerCase();
      const fc = document.getElementById('filter-company').value;
      const fs = document.getElementById('filter-status').value;
      const ft = document.getElementById('filter-type').value;
      return items.filter(it =>
        (!fc || it.company === fc) && (!fs || it.status === fs) && (!ft || it.type === ft) &&
        (!q || (it.barcode + ' ' + it.company + ' ' + it.type + ' ' + (it.model || '') + ' ' + (it.employee || '')).toLowerCase().includes(q))
      );
    }

    window.renderInventoryView = () => {
      const list = getFilteredItems();
      const hdr = `<tr><th class="p-2.5">الباركود</th><th class="p-2.5">الشركة</th><th class="p-2.5">الموديل</th><th class="p-2.5">الحالة</th><th class="p-2.5">الموظف</th>${customFields.map(f => `<th class="p-2.5">${f}</th>`).join('')}<th class="p-2.5 text-center">إجراءات</th></tr>`;
      const rows = (arr) => arr.map(it => {
        const av = it.status === 'متاح في المخزن';
        return `<tr class="hover:bg-slate-50">
          <td class="p-2.5 font-black text-indigo-700">${it.barcode}</td>
          <td class="p-2.5 font-bold">${it.company}</td>
          <td class="p-2.5 font-bold">${it.model || it.type}</td>
          <td class="p-2.5"><span class="px-2 py-0.5 rounded-full text-[11px] font-bold ${av ? 'bg-emerald-100 text-emerald-800' : 'bg-amber-100 text-amber-900'}">${it.status}</span></td>
          <td class="p-2.5 font-bold">${it.employee || '-'}</td>
          ${customFields.map(f => `<td class="p-2.5">${(it.custom && it.custom[f]) || '-'}</td>`).join('')}
          <td class="p-2.5 text-center flex justify-center gap-1">
            ${av ? `<button onclick="openAssignModal('${it.id}')" class="bg-emerald-600 text-white px-2 py-1 rounded text-[11px] font-bold">صرف</button>` : `<button onclick="returnItemToWarehouse('${it.id}')" class="bg-amber-500 text-white px-2 py-1 rounded text-[11px] font-bold">مرتجع</button>`}
            <button onclick="openAddModal('${it.id}')" class="bg-slate-100 px-2 py-1 rounded text-[11px]">تعديل</button>
            <button onclick="deleteItem('${it.id}')" class="bg-rose-50 text-rose-700 px-2 py-1 rounded text-[11px]">حذف</button>
          </td>
        </tr>`;
      }).join('');

      document.getElementById('table-head').innerHTML = hdr;
      document.getElementById('table-body').innerHTML = list.length ? rows(list) : `<tr><td colspan="10" class="text-center p-8 text-slate-400 font-bold">لا توجد أصناف</td></tr>`;

      const groups = {};
      list.forEach(it => { const k = it.type || 'أخرى'; (groups[k] = groups[k] || []).push(it); });
      document.getElementById('category-accordion-container').innerHTML = Object.entries(groups).map(([cat, arr]) => {
        const isOpen = expandedCategories.has(cat);
        return `<div class="border-2 rounded-2xl overflow-hidden ${isOpen ? 'border-indigo-300' : 'border-slate-200'}">
          <div onclick="toggleCategoryCard('${cat}')" class="cursor-pointer bg-slate-50 p-4 flex justify-between items-center font-black">
            <span>${cat} (${arr.length})</span>
            <span class="text-xs text-emerald-700">متاح: ${arr.filter(x => x.status === 'متاح في المخزن').length} | عهدة: ${arr.filter(x => x.status !== 'متاح في المخزن').length}</span>
          </div>
          <div class="${isOpen ? 'block' : 'hidden'} overflow-x-auto"><table class="w-full text-right text-xs"><thead class="bg-slate-100 border-b">${hdr}</thead><tbody class="divide-y">${rows(arr)}</tbody></table></div>
        </div>`;
      }).join('') || `<div class="text-center p-8 text-slate-400 font-bold bg-slate-50 rounded-2xl border border-dashed">لا توجد أصناف حالياً</div>`;
    };

    window.switchTab = (t) => {
      document.querySelectorAll('.tab-content').forEach(el => el.classList.add('hidden'));
      document.getElementById('tab-' + t).classList.remove('hidden');
      if (t === 'labels') window.renderBatchLabels();
    };

    window.startScanner = async () => {
      if (!window.Html5Qrcode) return showToast('مكتبة الكاميرا غير متاحة', 'error');
      if (!html5QrCode) html5QrCode = new Html5Qrcode('reader');
      document.getElementById('cam-placeholder').classList.add('hidden');
      document.getElementById('start-cam-btn').classList.add('hidden');
      document.getElementById('stop-cam-btn').classList.remove('hidden');
      await html5QrCode.start({ facingMode: 'environment' }, { fps: 12, qrbox: { width: 220, height: 180 } }, code => window.lookupScannedCode(code), () => {});
      isScanning = true;
    };
    window.stopScanner = async () => {
      if (html5QrCode && isScanning) { await html5QrCode.stop(); isScanning = false; }
      document.getElementById('cam-placeholder').classList.remove('hidden');
      document.getElementById('start-cam-btn').classList.remove('hidden');
      document.getElementById('stop-cam-btn').classList.add('hidden');
    };
    window.lookupScannedCode = (raw) => {
      const code = (raw || '').trim().toUpperCase();
      const it = items.find(i => i.barcode === code);
      document.getElementById('scan-result-box').innerHTML = it
        ? `<div class="space-y-3 text-right"><b>${it.barcode}</b> - ${it.company} - ${it.type}<br/>${it.status === 'متاح في المخزن' ? `<button onclick="openAssignModal('${it.id}')" class="bg-emerald-600 text-white px-4 py-2 rounded-xl text-xs font-bold">صرف</button>` : `<button onclick="returnItemToWarehouse('${it.id}')" class="bg-amber-500 text-white px-4 py-2 rounded-xl text-xs font-bold">مرتجع</button>`}</div>`
        : `<div class="text-rose-600 font-bold">كود غير مسجل: ${code}</div>`;
    };

    window.renderBatchLabels = () => {
      const fc = document.getElementById('label-company-filter').value;
      const ft = document.getElementById('label-type-filter').value;
      const arr = items.filter(i => (!fc || i.company === fc) && (!ft || i.type === ft));
      const grid = document.getElementById('batch-labels-grid');
      grid.innerHTML = arr.map((it, idx) => `<div class="sticker-card border rounded-xl p-3 text-center bg-white"><div class="text-[11px] font-black">${it.company} - ${it.type}</div><div id="qr-${idx}" class="flex justify-center my-1"></div><svg id="bc-${idx}" class="w-full max-h-12"></svg></div>`).join('');
      arr.forEach((it, idx) => {
        if (window.QRCode) new QRCode(document.getElementById(`qr-${idx}`), { text: it.barcode, width: 64, height: 64 });
        if (window.JsBarcode) JsBarcode(`#bc-${idx}`, it.barcode, { format: 'CODE128', width: 1.5, height: 30, fontSize: 11 });
      });
    };

    window.printElement = (id, isGrid) => {
      document.getElementById('print-modal-area').innerHTML = `<div class="${isGrid ? 'sticker-grid-print grid grid-cols-3 gap-3' : ''}">${document.getElementById(id).innerHTML}</div>`;
      document.getElementById('print-preview-modal').classList.remove('hidden');
      document.getElementById('print-preview-modal').classList.add('flex');
      setTimeout(() => window.print(), 300);
    };

    window.downloadBackup = () => {
      const blob = new Blob([JSON.stringify({ companies, customFields, items, users }, null, 2)], { type: 'application/json' });
      const a = document.createElement('a'); a.href = URL.createObjectURL(blob); a.download = `Warehouse_Backup.json`; a.click();
    };
    window.restoreBackup = (e) => {
      const r = new FileReader();
      r.onload = ev => {
        const d = JSON.parse(ev.target.result);
        if (Array.isArray(d.items)) { items = d.items; if (d.companies) companies = d.companies; if (d.customFields) customFields = d.customFields; if (d.users) users = d.users; persistAll(); showToast('تم الاسترجاع والمزامنة'); }
      };
      r.readAsText(e.target.files[0]);
    };
    window.exportCSV = () => {
      const csv = '\uFEFF' + ['الباركود,الشركة,الفئة,الموديل,الحالة,الموظف', ...items.map(i => `${i.barcode},${i.company},${i.type},${i.model},${i.status},${i.employee}`)].join('\n');
      const a = document.createElement('a'); a.href = URL.createObjectURL(new Blob([csv], { type: 'text/csv;charset=utf-8;' })); a.download = 'inventory.csv'; a.click();
    };

    renderAll();
    if (currentUser) {
      document.getElementById('login-screen').classList.add('hidden');
      applyUserPermissions();
    }
  </script>
</body>
</html>
