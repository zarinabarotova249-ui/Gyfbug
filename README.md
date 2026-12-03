```html
<!DOCTYPE html>
<html lang="tg">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Паёмрасон — Чат ва Паёмҳо</title>
  <!-- Tailwind CSS барои дизайн ва мутобиқшавӣ ба телефон ва компютер -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Шрифти муосир -->
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
  <style>
    * {
      font-family: 'Inter', sans-serif;
      -webkit-tap-highlight-color: transparent;
    }
    /* Пинҳон кардани скроллбари зиёдатӣ ва зебо кардани он */
    ::-webkit-scrollbar {
      width: 5px;
      height: 5px;
    }
    ::-webkit-scrollbar-track {
      background: transparent;
    }
    ::-webkit-scrollbar-thumb {
      background: rgba(148, 163, 184, 0.4);
      border-radius: 9999px;
    }
    /* Нақши пасзаминаи чат */
    .chat-bg {
      background-color: #efeae2;
      background-image: radial-gradient(#cbd5e1 0.85px, transparent 0.85px);
      background-size: 18px 18px;
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .animate-fade-in {
      animation: fadeIn 0.2s ease-out forwards;
    }
  </style>
</head>
<body class="bg-slate-100 text-slate-800 h-screen w-screen overflow-hidden flex items-center justify-center">

  <!-- Контейнери асосии барнома -->
  <div id="app-container" class="w-full h-full sm:max-w-md md:max-w-lg sm:h-[94vh] sm:rounded-3xl bg-white shadow-2xl overflow-hidden flex flex-col relative border border-slate-200/80">

    <!-- Паёмҳои огоҳӣ (Notification Toast ба ҷои alert) -->
    <div id="toast-box" class="hidden fixed top-4 left-1/2 -translate-x-1/2 z-50 max-w-[90vw] sm:max-w-sm px-4 py-3 rounded-2xl shadow-xl text-sm font-medium text-white transition-all duration-300 flex items-center gap-2.5">
      <span id="toast-icon"></span>
      <span id="toast-text"></span>
    </div>

    <!-- Экрани интизорӣ (Loading) ҳангоми санҷиши ҳолати аккаунт -->
    <div id="loading-screen" class="flex-1 flex flex-col items-center justify-center p-6 bg-white z-40">
      <div class="w-12 h-12 border-4 border-sky-500 border-t-transparent rounded-full animate-spin mb-4"></div>
      <p class="text-slate-500 text-sm font-medium">Пайвастшавӣ ба сервер...</p>
    </div>

    <!-- ===================================================================== -->
    <!-- 1. ЭКРАНИ ЛОГИН ВА РЕГИСТРАТСИЯ                                       -->
    <!-- ===================================================================== -->
    <div id="auth-screen" class="hidden flex-1 flex flex-col justify-between p-6 sm:p-8 bg-gradient-to-b from-sky-50 via-white to-slate-50 overflow-y-auto">
      
      <!-- Сарлавҳаи болои экрани вуруд -->
      <div class="text-center mt-4 sm:mt-6">
        <div class="w-16 h-16 mx-auto bg-gradient-to-tr from-sky-500 to-blue-600 rounded-2xl shadow-lg shadow-sky-500/30 flex items-center justify-center text-white mb-4">
          <svg class="w-9 h-9" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M8 12h.01M12 12h.01M16 12h.01M21 12c0 4.418-4.03 8-9 8a9.863 9.863 0 01-4.255-.949L3 20l1.395-3.72C3.512 15.042 3 13.574 3 12c0-4.418 4.03-8 9-8s9 3.582 9 8z" />
          </svg>
        </div>
        <h1 id="auth-title" class="text-2xl font-bold text-slate-900">Хуш омадед!</h1>
        <p id="auth-subtitle" class="text-sm text-slate-500 mt-1">Барои даромадан почта ва пароли худро ворид кунед</p>
      </div>

      <!-- ФОРМАИ ЛОГИН (Танҳо Почта ва Парол) -->
      <form id="login-form" class="space-y-4 my-6 animate-fade-in">
        <div>
          <label class="block text-xs font-semibold text-slate-600 uppercase tracking-wider mb-1.5 ml-1">Почта (Email)</label>
          <input type="email" id="login-email" required placeholder="misol@gmail.com"
            class="w-full px-4 py-3.5 rounded-2xl bg-slate-100/90 border border-slate-200 focus:bg-white focus:border-sky-500 focus:ring-4 focus:ring-sky-500/10 outline-none transition text-sm" />
        </div>

        <div>
          <label class="block text-xs font-semibold text-slate-600 uppercase tracking-wider mb-1.5 ml-1">Парол</label>
          <input type="password" id="login-password" required placeholder="••••••••"
            class="w-full px-4 py-3.5 rounded-2xl bg-slate-100/90 border border-slate-200 focus:bg-white focus:border-sky-500 focus:ring-4 focus:ring-sky-500/10 outline-none transition text-sm" />
        </div>

        <button type="submit" id="login-submit-btn"
          class="w-full py-3.5 px-6 rounded-2xl bg-gradient-to-r from-sky-500 to-blue-600 hover:from-sky-600 hover:to-blue-700 text-white font-semibold shadow-lg shadow-sky-500/25 active:scale-[0.99] transition flex items-center justify-center gap-2 mt-2">
          <span>Логин (Даромадан)</span>
        </button>
      </form>

      <!-- ФОРМАИ РЕГИСТРАТСИЯ (Ном, Почта ва 2 Парол) -->
      <form id="register-form" class="hidden space-y-3.5 my-4 animate-fade-in">
        <div>
          <label class="block text-xs font-semibold text-slate-600 uppercase tracking-wider mb-1 ml-1">Ном</label>
          <input type="text" id="reg-name" required placeholder="Номи шумо (масалан: Алишер)"
            class="w-full px-4 py-3 rounded-2xl bg-slate-100/90 border border-slate-200 focus:bg-white focus:border-sky-500 focus:ring-4 focus:ring-sky-500/10 outline-none transition text-sm" />
        </div>

        <div>
          <label class="block text-xs font-semibold text-slate-600 uppercase tracking-wider mb-1 ml-1">Почта (Email)</label>
          <input type="email" id="reg-email" required placeholder="misol@gmail.com"
            class="w-full px-4 py-3 rounded-2xl bg-slate-100/90 border border-slate-200 focus:bg-white focus:border-sky-500 focus:ring-4 focus:ring-sky-500/10 outline-none transition text-sm" />
        </div>

        <div>
          <label class="block text-xs font-semibold text-slate-600 uppercase tracking-wider mb-1 ml-1">Парол</label>
          <input type="password" id="reg-password" required minlength="6" placeholder="Ҳадди ақал 6 аломат"
            class="w-full px-4 py-3 rounded-2xl bg-slate-100/90 border border-slate-200 focus:bg-white focus:border-sky-500 focus:ring-4 focus:ring-sky-500/10 outline-none transition text-sm" />
        </div>

        <div>
          <label class="block text-xs font-semibold text-slate-600 uppercase tracking-wider mb-1 ml-1">Такрори парол (Пароли 2-юм)</label>
          <input type="password" id="reg-password-confirm" required minlength="6" placeholder="Паролро дубора нависед"
            class="w-full px-4 py-3 rounded-2xl bg-slate-100/90 border border-slate-200 focus:bg-white focus:border-sky-500 focus:ring-4 focus:ring-sky-500/10 outline-none transition text-sm" />
        </div>

        <button type="submit" id="reg-submit-btn"
          class="w-full py-3.5 px-6 rounded-2xl bg-gradient-to-r from-emerald-500 to-teal-600 hover:from-emerald-600 hover:to-teal-700 text-white font-semibold shadow-lg shadow-emerald-500/25 active:scale-[0.99] transition flex items-center justify-center gap-2 mt-2">
          <span>Сохтани аккаунт</span>
        </button>
      </form>

      <!-- Тугмаҳои поён барои гузариш байни Логин ва Регистрация -->
      <div class="pt-4 border-t border-slate-200/80 text-center">
        <div id="switch-to-register-box">
          <p class="text-xs text-slate-500 mb-2">Ҳоло аккаунт надоред?</p>
          <button type="button" id="btn-show-register"
            class="w-full py-3 px-5 rounded-2xl bg-slate-100 hover:bg-slate-200/80 text-slate-800 font-semibold text-sm transition active:scale-[0.99]">
            Регистрация
          </button>
        </div>

        <div id="switch-to-login-box" class="hidden">
          <p class="text-xs text-slate-500 mb-2">Аллакай аккаунт доред?</p>
          <button type="button" id="btn-show-login"
            class="w-full py-3 px-5 rounded-2xl bg-slate-100 hover:bg-slate-200/80 text-slate-800 font-semibold text-sm transition active:scale-[0.99]">
            Логин
          </button>
        </div>
      </div>
    </div>

    <!-- ===================================================================== -->
    <!-- 2. ЭКРАНИ МЕНЮИ АСОСӢ (ПОИСК, СЕХАТА ВА РӮЙХАТИ ИСТИФОДАБАРАНДАГОН)   -->
    <!-- ===================================================================== -->
    <div id="menu-screen" class="hidden flex-1 flex flex-col h-full bg-white overflow-hidden">
      
      <!-- Панели боло: Сехата (☰) ва Поиск -->
      <header class="px-4 py-3 bg-white border-b border-slate-100 flex items-center gap-3 shadow-sm z-10">
        <!-- Тугмаи Сехата (Hamburger Menu) -->
        <button id="open-drawer-btn" aria-label="Меню"
          class="p-2.5 rounded-2xl bg-slate-100 hover:bg-slate-200/80 text-slate-700 active:scale-95 transition flex-shrink-0">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
          </svg>
        </button>

        <!-- Қуттии Поиск (Ҷустуҷӯ) -->
        <div class="relative flex-1">
          <span class="absolute inset-y-0 left-3.5 flex items-center text-slate-400 pointer-events-none">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m0 0A7.5 7.5 0 104.5 4.5a7.5 7.5 0 0012.15 12.15z" />
            </svg>
          </span>
          <input type="text" id="search-users-input" placeholder="Поиск (Ҷустуҷӯи одамон)..."
            class="w-full pl-10 pr-4 py-2.5 rounded-2xl bg-slate-100 border border-transparent focus:bg-white focus:border-sky-400 focus:ring-2 focus:ring-sky-500/15 outline-none text-sm transition" />
        </div>
      </header>

      <!-- Зерсарлавҳаи рӯйхати аккаунтҳо -->
      <div class="px-4 py-2.5 bg-slate-50/80 border-b border-slate-100 flex items-center justify-between">
        <span class="text-xs font-semibold uppercase tracking-wider text-slate-500">Аккаунтҳои бақайдгирифташуда</span>
        <span id="users-count-badge" class="text-xs font-bold px-2.5 py-0.5 rounded-full bg-sky-100 text-sky-700">0</span>
      </div>

      <!-- Рӯйхати истифодабарандагони ҳақиқӣ аз Firestore -->
      <div id="users-list-container" class="flex-1 overflow-y-auto divide-y divide-slate-100">
        <!-- Ҳолати холӣ ё боргирӣ -->
        <div id="users-empty-state" class="flex flex-col items-center justify-center h-full p-8 text-center text-slate-400">
          <svg class="w-14 h-14 mb-3 text-slate-300" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0z" />
          </svg>
          <p class="text-sm font-medium text-slate-600">Ҳоло дигар аккаунт ёфт нашуд</p>
          <p class="text-xs mt-1">Вақте ки каси дигар регистратсия мекунад, аккаунти ӯ дар ин ҷо пайдо мешавад.</p>
        </div>
      </div>
    </div>

    <!-- ===================================================================== -->
    <!-- 3. ПАНЕЛИ ПАҲЛӮИИ СЕХАТА (ПРОФИЛ, ИЗМЕНИТЬ АКС, ИЗМЕНИТЬ НОМ, ВЫЙТИ)  -->
    <!-- ===================================================================== -->
    <div id="profile-drawer" class="hidden absolute inset-0 z-30 flex">
      <!-- Пасзаминаи тира -->
      <div id="drawer-backdrop" class="fixed inset-0 bg-slate-900/50 backdrop-blur-xs transition-opacity"></div>

      <!-- Қуттии асосии менюи сехата -->
      <div class="relative w-4/5 max-w-xs h-full bg-white shadow-2xl flex flex-col justify-between z-10 animate-fade-in">
        
        <div>
          <!-- Дар болои боло: Тугмаи Назад -->
          <div class="p-3 bg-gradient-to-r from-sky-600 to-blue-600 text-white flex items-center justify-between">
            <button id="drawer-back-btn"
              class="flex items-center gap-1.5 px-3 py-2 rounded-xl bg-white/15 hover:bg-white/25 active:scale-95 transition text-sm font-semibold">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7" />
              </svg>
              <span>Назад</span>
            </button>
            <span class="text-xs font-medium opacity-80 pr-2">Профили ман</span>
          </div>

          <!-- Маълумоти профили корбар (Акс, Ном, Почта) -->
          <div class="p-5 bg-gradient-to-b from-sky-600 to-blue-700 text-white flex flex-col items-center text-center">
            <div class="relative mb-3">
              <img id="drawer-avatar-img" src="" alt="Акси профил"
                class="hidden w-20 h-20 rounded-full object-cover border-4 border-white/30 shadow-md bg-white" />
              <div id="drawer-avatar-fallback"
                class="w-20 h-20 rounded-full bg-white/20 border-4 border-white/30 flex items-center justify-center text-2xl font-bold shadow-md">
                ?
              </div>
            </div>
            <h2 id="drawer-user-name" class="text-lg font-bold truncate max-w-full">Номи корбар</h2>
            <p id="drawer-user-email" class="text-xs text-sky-100 truncate max-w-full mt-0.5">email@example.com</p>
          </div>

          <!-- Тугмаҳои идоракунии профил -->
          <div class="p-4 space-y-2.5">
            <!-- Изменить акс профил -->
            <label for="profile-photo-input"
              class="w-full flex items-center gap-3.5 p-3.5 rounded-2xl bg-slate-50 hover:bg-sky-50 text-slate-700 hover:text-sky-700 border border-slate-200/70 cursor-pointer transition active:scale-[0.99]">
              <div class="w-10 h-10 rounded-xl bg-sky-100 text-sky-600 flex items-center justify-center flex-shrink-0">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M3 9a2 2 0 012-2h.93a2 2 0 001.664-.89l.812-1.22A2 2 0 0110.07 4h3.86a2 2 0 011.664.89l.812 1.22A2 2 0 0018.07 7H19a2 2 0 012 2v9a2 2 0 01-2 2H5a2 2 0 01-2-2V9z" />
                  <path stroke-linecap="round" stroke-linejoin="round" d="M15 13a3 3 0 11-6 0 3 3 0 016 0z" />
                </svg>
              </div>
              <div class="text-left">
                <p class="text-sm font-semibold">Изменить акс профил</p>
                <p class="text-[11px] text-slate-400">Интихоби акси нав аз галерея</p>
              </div>
            </label>
            <input type="file" id="profile-photo-input" accept="image/*" class="hidden" />

            <!-- Изменить ном -->
            <button type="button" id="btn-open-edit-name"
              class="w-full flex items-center gap-3.5 p-3.5 rounded-2xl bg-slate-50 hover:bg-sky-50 text-slate-700 hover:text-sky-700 border border-slate-200/70 transition active:scale-[0.99]">
              <div class="w-10 h-10 rounded-xl bg-amber-100 text-amber-600 flex items-center justify-center flex-shrink-0">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z" />
                </svg>
              </div>
              <div class="text-left">
                <p class="text-sm font-semibold">Изменить ном</p>
                <p class="text-[11px] text-slate-400">Иваз кардани номи профил</p>
              </div>
            </button>

            <!-- Қуттии пинҳонии ивази ном -->
            <div id="edit-name-box" class="hidden p-3.5 rounded-2xl bg-slate-100 border border-slate-200 space-y-2.5 animate-fade-in">
              <label class="block text-xs font-semibold text-slate-600">Номи навро нависед:</label>
              <input type="text" id="new-name-input" placeholder="Номи нав..."
                class="w-full px-3.5 py-2.5 rounded-xl bg-white border border-slate-300 focus:border-sky-500 outline-none text-sm" />
              <div class="flex gap-2">
                <button type="button" id="btn-save-name"
                  class="flex-1 py-2 rounded-xl bg-sky-600 hover:bg-sky-700 text-white text-xs font-semibold transition">
                  Сабт кардан
                </button>
                <button type="button" id="btn-cancel-name"
                  class="px-3 py-2 rounded-xl bg-slate-200 hover:bg-slate-300 text-slate-700 text-xs font-semibold transition">
                  Бекор
                </button>
              </div>
            </div>
          </div>
        </div>

        <!-- Дар поён: Тугмаи Выйти -->
        <div class="p-4 border-t border-slate-100">
          <button type="button" id="btn-logout"
            class="w-full py-3.5 px-4 rounded-2xl bg-rose-50 hover:bg-rose-100 text-rose-600 font-semibold text-sm flex items-center justify-center gap-2 border border-rose-200/70 active:scale-[0.99] transition">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M17 16l4-4m0 0l-4-4m4 4H7m6 4v1a3 3 0 01-3 3H6a3 3 0 01-3-3V7a3 3 0 013-3h4a3 3 0 013 3v1" />
            </svg>
            <span>Выйти (Баромадан)</span>
          </button>
        </div>

      </div>
    </div>

    <!-- ===================================================================== -->
    <!-- 4. ЭКРАНИ ЧАТ (НАВИШТАНИ ПАЁМ, ФИРИСТОДАНИ АКС ВА ТУГМАИ НАЗАД)       -->
    <!-- ===================================================================== -->
    <div id="chat-screen" class="hidden flex-1 flex flex-col h-full bg-white overflow-hidden">
      
      <!-- Панели болои чат бо тугмаи Назад ва маълумоти ҳамсуҳбат -->
      <header class="px-3 py-2.5 bg-white border-b border-slate-200/80 flex items-center gap-2.5 shadow-xs z-10">
        <!-- Тугмаи Назад -->
        <button id="chat-back-btn"
          class="flex items-center gap-1 px-3 py-2 rounded-2xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-semibold text-sm active:scale-95 transition flex-shrink-0">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7" />
          </svg>
          <span>Назад</span>
        </button>

        <!-- Аватар ва номи шахси интихобшуда -->
        <div class="flex items-center gap-2.5 min-w-0 flex-1">
          <img id="chat-peer-img" src="" alt="" class="hidden w-10 h-10 rounded-full object-cover border border-slate-200 flex-shrink-0" />
          <div id="chat-peer-fallback" class="w-10 h-10 rounded-full bg-gradient-to-tr from-sky-500 to-indigo-500 text-white font-bold flex items-center justify-center flex-shrink-0">
            ?
          </div>
          <div class="min-w-0">
            <h3 id="chat-peer-name" class="text-sm font-bold text-slate-900 truncate">Номи корбар</h3>
            <p id="chat-peer-email" class="text-[11px] text-slate-500 truncate">email@example.com</p>
          </div>
        </div>
      </header>

      <!-- Минтақаи паёмҳо -->
      <div id="chat-messages-container" class="flex-1 overflow-y-auto p-4 space-y-3 chat-bg">
        <!-- Паёмҳо дар ин ҷо ба таври зинда намоиш дода мешаванд -->
      </div>

      <!-- Панели поёни чат: Интихоби акс, Навиштани матн ва Фиристодан -->
      <form id="chat-send-form" class="p-2.5 sm:p-3 bg-white border-t border-slate-200 flex items-center gap-2">
        <!-- Тугмаи фиристодани акс -->
        <label for="chat-image-input" title="Фиристодани акс"
          class="p-3 rounded-2xl bg-slate-100 hover:bg-sky-100 text-slate-600 hover:text-sky-600 cursor-pointer active:scale-95 transition flex-shrink-0">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z" />
          </svg>
        </label>
        <input type="file" id="chat-image-input" accept="image/*" class="hidden" />

        <!-- Майдони навиштани паём -->
        <input type="text" id="chat-message-input" placeholder="Паём нависед..." autocomplete="off"
          class="flex-1 px-4 py-3 rounded-2xl bg-slate-100 border border-transparent focus:bg-white focus:border-sky-400 outline-none text-sm transition" />

        <!-- Тугмаи фиристодан -->
        <button type="submit" id="chat-send-btn"
          class="p-3 rounded-2xl bg-sky-600 hover:bg-sky-700 text-white shadow-md shadow-sky-500/25 active:scale-95 transition flex-shrink-0">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 19l9 2-9-18-9 18 9-2zm0 0v-8" />
          </svg>
        </button>
      </form>
    </div>

    <!-- Модали кушодани акс дар экрани пурра -->
    <div id="image-preview-modal" class="hidden fixed inset-0 z-50 bg-black/90 flex flex-col items-center justify-center p-4">
      <button id="close-image-modal" class="self-end mb-3 px-4 py-2 rounded-xl bg-white/20 text-white text-sm font-semibold hover:bg-white/30">
        Пӯшидан ✕
      </button>
      <img id="modal-full-image" src="" alt="Акс" class="max-w-full max-h-[82vh] rounded-2xl object-contain shadow-2xl" />
    </div>

  </div>

  <!-- ===================================================================== -->
  <!-- ҚИСМИ FIREBASE SDK ВА МАНТИҚИ ПУРРАИ БАРНОМА (MODULAR JS v11)         -->
  <!-- ===================================================================== -->
  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/11.0.2/firebase-app.js";
    import {
      getAuth,
      createUserWithEmailAndPassword,
      signInWithEmailAndPassword,
      signOut,
      onAuthStateChanged,
      updateProfile
    } from "https://www.gstatic.com/firebasejs/11.0.2/firebase-auth.js";
    import {
      getFirestore,
      doc,
      setDoc,
      getDoc,
      updateDoc,
      collection,
      onSnapshot,
      addDoc,
      query,
      orderBy,
      serverTimestamp
    } from "https://www.gstatic.com/firebasejs/11.0.2/firebase-firestore.js";

    // Танзимоти асосии Firebase-и шумо
    const firebaseConfig = {
      apiKey: "AIzaSyAMz5V511zqYs3yqSvr8MlGdmEhfSw8moM",
      authDomain: "veybimv.firebaseapp.com",
      projectId: "veybimv",
      storageBucket: "veybimv.firebasestorage.app",
      messagingSenderId: "275069005776",
      appId: "1:275069005776:web:47700829353e68275e53d5",
      measurementId: "G-Y3EC68XZ6J"
    };

    // Оғози Firebase, Auth ва Firestore
    const app = initializeApp(firebaseConfig);
    const auth = getAuth(app);
    const db = getFirestore(app);

    // Тағйирёбандаҳои ҳолати барнома
    let currentUser = null;
    let currentUserProfile = null;
    let allUsers = [];
    let selectedPeer = null;
    let unsubscribeUsers = null;
    let unsubscribeMessages = null;

    // Унсурҳои DOM
    const loadingScreen = document.getElementById("loading-screen");
    const authScreen = document.getElementById("auth-screen");
    const menuScreen = document.getElementById("menu-screen");
    const chatScreen = document.getElementById("chat-screen");
    const profileDrawer = document.getElementById("profile-drawer");

    const loginForm = document.getElementById("login-form");
    const registerForm = document.getElementById("register-form");
    const switchToRegisterBox = document.getElementById("switch-to-register-box");
    const switchToLoginBox = document.getElementById("switch-to-login-box");
    const authTitle = document.getElementById("auth-title");
    const authSubtitle = document.getElementById("auth-subtitle");

    // Функсияи намоиши огоҳӣ (Toast)
    let toastTimer = null;
    function showToast(message, type = "info") {
      const box = document.getElementById("toast-box");
      const text = document.getElementById("toast-text");
      const icon = document.getElementById("toast-icon");

      box.className = "fixed top-4 left-1/2 -translate-x-1/2 z-50 max-w-[90vw] sm:max-w-sm px-4 py-3 rounded-2xl shadow-xl text-sm font-medium text-white transition-all duration-300 flex items-center gap-2.5";
      if (type === "error") {
        box.classList.add("bg-rose-600");
        icon.textContent = "⚠️";
      } else if (type === "success") {
        box.classList.add("bg-emerald-600");
        icon.textContent = "✅";
      } else {
        box.classList.add("bg-slate-800");
        icon.textContent = "ℹ️";
      }

      text.textContent = message;
      box.classList.remove("hidden");

      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        box.classList.add("hidden");
      }, 4000);
    }

    // Тарҷумаи хатогиҳои Firebase ба забони тоҷикӣ
    function formatFirebaseError(err) {
      const code = err?.code || "";
      if (code.includes("auth/invalid-credential") || code.includes("auth/wrong-password") || code.includes("auth/user-not-found")) {
        return "Почта ё парол нодуруст аст!";
      }
      if (code.includes("auth/email-already-in-use")) {
        return "Ин почта аллакай ба қайд гирифта шудааст!";
      }
      if (code.includes("auth/weak-password")) {
        return "Парол бояд ҳадди ақал 6 аломат дошта бошад!";
      }
      if (code.includes("auth/invalid-email")) {
        return "Формати почта нодуруст аст!";
      }
      if (code.includes("permission-denied")) {
        return "Дастрасӣ ба Firestore маҳдуд аст. Дар Firebase Console қоидаҳои Firestore-ро фаъол кунед.";
      }
      return err.message || "Хатогӣ рух дод. Боз кӯшиш кунед.";
    }

    // Фишурдани акс (барои профил ва фиристодан дар чат) то ки зуд ва бе мушкил кор кунад
    function compressImageToDataURL(file, maxSize = 600, quality = 0.72) {
      return new Promise((resolve, reject) => {
        const reader = new FileReader();
        reader.onload = (event) => {
          const img = new Image();
          img.onload = () => {
            const canvas = document.createElement("canvas");
            let width = img.width;
            let height = img.height;

            if (width > height) {
              if (width > maxSize) {
                height = Math.round((height * maxSize) / width);
                width = maxSize;
              }
            } else {
              if (height > maxSize) {
                width = Math.round((width * maxSize) / height);
                height = maxSize;
              }
            }

            canvas.width = width;
            canvas.height = height;
            const ctx = canvas.getContext("2d");
            ctx.drawImage(img, 0, 0, width, height);
            resolve(canvas.toDataURL("image/jpeg", quality));
          };
          img.onerror = reject;
          img.src = event.target.result;
        };
        reader.onerror = reject;
        reader.readAsDataURL(file);
      });
    }

    // Назорати намоиши экранҳо
    function showScreen(screenName) {
      loadingScreen.classList.add("hidden");
      authScreen.classList.add("hidden");
      menuScreen.classList.add("hidden");
      chatScreen.classList.add("hidden");

      if (screenName === "auth") authScreen.classList.remove("hidden");
      if (screenName === "menu") menuScreen.classList.remove("hidden");
      if (screenName === "chat") chatScreen.classList.remove("hidden");
    }

    // =====================================================================
    // ГУЗАРИШ БАЙНИ ЛОГИН ВА РЕГИСТРАТСИЯ
    // =====================================================================
    document.getElementById("btn-show-register").addEventListener("click", () => {
      loginForm.classList.add("hidden");
      switchToRegisterBox.classList.add("hidden");
      registerForm.classList.remove("hidden");
      switchToLoginBox.classList.remove("hidden");
      authTitle.textContent = "Регистрация";
      authSubtitle.textContent = "Барои сохтани аккаунт ном, почта ва 2 паролро ворид кунед";
    });

    document.getElementById("btn-show-login").addEventListener("click", () => {
      registerForm.classList.add("hidden");
      switchToLoginBox.classList.add("hidden");
      loginForm.classList.remove("hidden");
      switchToRegisterBox.classList.remove("hidden");
      authTitle.textContent = "Хуш омадед!";
      authSubtitle.textContent = "Барои даромадан почта ва пароли худро ворид кунед";
    });

    // =====================================================================
    // ЛОГИН (ДАРОМАДАН БО ПОЧТА ВА ПАРОЛ)
    // =====================================================================
    loginForm.addEventListener("submit", async (e) => {
      e.preventDefault();
      const email = document.getElementById("login-email").value.trim();
      const password = document.getElementById("login-password").value;
      const btn = document.getElementById("login-submit-btn");

      btn.disabled = true;
      btn.innerHTML = `<span>Интизор шавед...</span>`;

      try {
        await signInWithEmailAndPassword(auth, email, password);
        showToast("Шумо бомуваффақият ворид шудед!", "success");
        loginForm.reset();
      } catch (error) {
        showToast(formatFirebaseError(error), "error");
      } finally {
        btn.disabled = false;
        btn.innerHTML = `<span>Логин (Даромадан)</span>`;
      }
    });

    // =====================================================================
    // РЕГИСТРАТСИЯ (НОМ, ПОЧТА ВА 2 ПАРОЛ)
    // =====================================================================
    registerForm.addEventListener("submit", async (e) => {
      e.preventDefault();
      const name = document.getElementById("reg-name").value.trim();
      const email = document.getElementById("reg-email").value.trim();
      const pass1 = document.getElementById("reg-password").value;
      const pass2 = document.getElementById("reg-password-confirm").value;
      const btn = document.getElementById("reg-submit-btn");

      if (!name) {
        showToast("Лутфан номи худро ворид кунед!", "error");
        return;
      }
      if (pass1 !== pass2) {
        showToast("Паролҳо бо ҳам мувофиқат намекунанд!", "error");
        return;
      }

      btn.disabled = true;
      btn.innerHTML = `<span>Сохтани аккаунт...</span>`;

      try {
        const userCredential = await createUserWithEmailAndPassword(auth, email, pass1);
        const user = userCredential.user;

        await updateProfile(user, { displayName: name });

        // Сабти корбари ҳақиқӣ дар базаи Firestore
        await setDoc(doc(db, "users", user.uid), {
          uid: user.uid,
          name: name,
          email: email,
          photoURL: "",
          createdAt: serverTimestamp()
        });

        showToast("Аккаунт сохта шуд!", "success");
        registerForm.reset();
      } catch (error) {
        showToast(formatFirebaseError(error), "error");
      } finally {
        btn.disabled = false;
        btn.innerHTML = `<span>Сохтани аккаунт</span>`;
      }
    });

    // =====================================================================
    // САНҶИШИ ҲОЛАТИ АККАУНТ (AUTH STATE)
    // =====================================================================
    onAuthStateChanged(auth, async (user) => {
      if (user) {
        currentUser = user;
        await ensureUserDocument(user);
        listenToCurrentUserProfile(user.uid);
        listenToAllUsers();
        showScreen("menu");
      } else {
        currentUser = null;
        currentUserProfile = null;
        selectedPeer = null;
        if (unsubscribeUsers) unsubscribeUsers();
        if (unsubscribeMessages) unsubscribeMessages();
        profileDrawer.classList.add("hidden");
        showScreen("auth");
      }
    });

    // Боварӣ ҳосил кардан, ки ҳуҷҷати корбар дар Firestore мавҷуд аст
    async function ensureUserDocument(user) {
      try {
        const ref = doc(db, "users", user.uid);
        const snap = await getDoc(ref);
        if (!snap.exists()) {
          await setDoc(ref, {
            uid: user.uid,
            name: user.displayName || user.email.split("@")[0],
            email: user.email,
            photoURL: "",
            createdAt: serverTimestamp()
          });
        }
      } catch (e) {
        console.error("Error ensuring user doc:", e);
      }
    }

    // Навсозии зиндаи профили худи корбар дар менюи сехата
    function listenToCurrentUserProfile(uid) {
      onSnapshot(doc(db, "users", uid), (snap) => {
        if (!snap.exists()) return;
        currentUserProfile = snap.data();

        const name = currentUserProfile.name || "Корбар";
        const email = currentUserProfile.email || currentUser.email;
        const photoURL = currentUserProfile.photoURL || "";

        document.getElementById("drawer-user-name").textContent = name;
        document.getElementById("drawer-user-email").textContent = email;

        const imgEl = document.getElementById("drawer-avatar-img");
        const fallbackEl = document.getElementById("drawer-avatar-fallback");

        if (photoURL) {
          imgEl.src = photoURL;
          imgEl.classList.remove("hidden");
          fallbackEl.classList.add("hidden");
        } else {
          imgEl.classList.add("hidden");
          fallbackEl.classList.remove("hidden");
          fallbackEl.textContent = name.charAt(0).toUpperCase();
        }
      });
    }

    // =====================================================================
    // ГИРИФТАНИ РӮЙХАТИ АККАУНТҲОИ ҲАҚИҚӢ ВА ПОИСК
    // =====================================================================
    function listenToAllUsers() {
      if (unsubscribeUsers) unsubscribeUsers();
      const usersRef = collection(db, "users");

      unsubscribeUsers = onSnapshot(usersRef, (snapshot) => {
        allUsers = [];
        snapshot.forEach((docSnap) => {
          const data = docSnap.data();
          // Танҳо аккаунтҳои дигар одамонро нишон медиҳем (бе ягон демо аккаунт)
          if (data.uid && data.uid !== currentUser.uid) {
            allUsers.push(data);
          }
        });
        renderUsersList();
      }, (error) => {
        showToast(formatFirebaseError(error), "error");
      });
    }

    function renderUsersList() {
      const container = document.getElementById("users-list-container");
      const emptyState = document.getElementById("users-empty-state");
      const countBadge = document.getElementById("users-count-badge");
      const searchQuery = document.getElementById("search-users-input").value.trim().toLowerCase();

      const filtered = allUsers.filter((u) => {
        const n = (u.name || "").toLowerCase();
        const e = (u.email || "").toLowerCase();
        return n.includes(searchQuery) || e.includes(searchQuery);
      });

      countBadge.textContent = filtered.length;

      // Пок кардани элементҳои қаблӣ ба ғайр аз emptyState
      Array.from(container.children).forEach((child) => {
        if (child.id !== "users-empty-state") child.remove();
      });

      if (filtered.length === 0) {
        emptyState.classList.remove("hidden");
        return;
      }

      emptyState.classList.add("hidden");

      filtered.forEach((userItem) => {
        const row = document.createElement("button");
        row.type = "button";
        row.className = "w-full px-4 py-3.5 flex items-center gap-3.5 hover:bg-sky-50/70 active:bg-sky-100/70 transition text-left";

        const initial = (userItem.name || "?").charAt(0).toUpperCase();
        const avatarHTML = userItem.photoURL
          ? `<img src="${userItem.photoURL}" alt="" class="w-12 h-12 rounded-full object-cover border border-slate-200 flex-shrink-0" />`
          : `<div class="w-12 h-12 rounded-full bg-gradient-to-tr from-sky-500 to-blue-600 text-white font-bold text-lg flex items-center justify-center flex-shrink-0 shadow-xs">${initial}</div>`;

        row.innerHTML = `
          ${avatarHTML}
          <div class="min-w-0 flex-1">
            <div class="flex items-center justify-between">
              <p class="text-sm font-bold text-slate-900 truncate">${escapeHTML(userItem.name || "Корбар")}</p>
              <span class="text-[11px] font-medium text-sky-600 bg-sky-50 px-2 py-0.5 rounded-full">Чат →</span>
            </div>
            <p class="text-xs text-slate-500 truncate mt-0.5">${escapeHTML(userItem.email || "")}</p>
          </div>
        `;

        row.addEventListener("click", () => openChatWithUser(userItem));
        container.appendChild(row);
      });
    }

    // Поиск дар вақти воқеӣ
    document.getElementById("search-users-input").addEventListener("input", renderUsersList);

    // =====================================================================
    // МЕНЮИ СЕХАТА (ИЗМЕНИТЬ АКС ПРОФИЛ, ИЗМЕНИТЬ НОМ, ВЫЙТИ, НАЗАД)
    // =====================================================================
    document.getElementById("open-drawer-btn").addEventListener("click", () => {
      profileDrawer.classList.remove("hidden");
    });

    function closeDrawer() {
      profileDrawer.classList.add("hidden");
      document.getElementById("edit-name-box").classList.add("hidden");
    }

    document.getElementById("drawer-back-btn").addEventListener("click", closeDrawer);
    document.getElementById("drawer-backdrop").addEventListener("click", closeDrawer);

    // Изменить акс профил
    document.getElementById("profile-photo-input").addEventListener("change", async (e) => {
      const file = e.target.files[0];
      if (!file || !currentUser) return;

      try {
        showToast("Боргузории акси профил...", "info");
        const compressedBase64 = await compressImageToDataURL(file, 320, 0.78);
        await updateDoc(doc(db, "users", currentUser.uid), {
          photoURL: compressedBase64
        });
        showToast("Акси профил нав карда шуд!", "success");
      } catch (error) {
        showToast(formatFirebaseError(error), "error");
      } finally {
        e.target.value = "";
      }
    });

    // Изменить ном
    document.getElementById("btn-open-edit-name").addEventListener("click", () => {
      const box = document.getElementById("edit-name-box");
      const input = document.getElementById("new-name-input");
      box.classList.remove("hidden");
      input.value = currentUserProfile?.name || "";
      input.focus();
    });

    document.getElementById("btn-cancel-name").addEventListener("click", () => {
      document.getElementById("edit-name-box").classList.add("hidden");
    });

    document.getElementById("btn-save-name").addEventListener("click", async () => {
      const newName = document.getElementById("new-name-input").value.trim();
      if (!newName) {
        showToast("Ном наметавонад холӣ бошад!", "error");
        return;
      }

      try {
        await updateDoc(doc(db, "users", currentUser.uid), { name: newName });
        await updateProfile(currentUser, { displayName: newName });
        document.getElementById("edit-name-box").classList.add("hidden");
        showToast("Номи шумо нав карда шуд!", "success");
      } catch (error) {
        showToast(formatFirebaseError(error), "error");
      }
    });

    // Выйти аз аккаунт
    document.getElementById("btn-logout").addEventListener("click", async () => {
      try {
        await signOut(auth);
        showToast("Шумо аз аккаунт баромадед.", "info");
      } catch (error) {
        showToast(formatFirebaseError(error), "error");
      }
    });

    // =====================================================================
    // ЧАТ: КУШОДАН, НАВИШТАНИ ПАЁМ, ФИРИСТОДАНИ АКС ВА НАЗАД
    // =====================================================================
    function getChatId(uid1, uid2) {
      return [uid1, uid2].sort().join("_");
    }

    function openChatWithUser(peer) {
      selectedPeer = peer;
      const peerName = peer.name || "Корбар";
      const peerEmail = peer.email || "";

      document.getElementById("chat-peer-name").textContent = peerName;
      document.getElementById("chat-peer-email").textContent = peerEmail;

      const imgEl = document.getElementById("chat-peer-img");
      const fallbackEl = document.getElementById("chat-peer-fallback");

      if (peer.photoURL) {
        imgEl.src = peer.photoURL;
        imgEl.classList.remove("hidden");
        fallbackEl.classList.add("hidden");
      } else {
        imgEl.classList.add("hidden");
        fallbackEl.classList.remove("hidden");
        fallbackEl.textContent = peerName.charAt(0).toUpperCase();
      }

      showScreen("chat");
      listenToMessages(peer.uid);
    }

    // Тугмаи Назад дар дохили чат
    document.getElementById("chat-back-btn").addEventListener("click", () => {
      if (unsubscribeMessages) unsubscribeMessages();
      selectedPeer = null;
      showScreen("menu");
    });

    // Гӯш кардани паёмҳои чат дар вақти воқеӣ
    function listenToMessages(peerUid) {
      if (unsubscribeMessages) unsubscribeMessages();

      const chatId = getChatId(currentUser.uid, peerUid);
      const messagesRef = collection(db, "chats", chatId, "messages");
      const q = query(messagesRef, orderBy("createdAt", "asc"));

      const container = document.getElementById("chat-messages-container");
      container.innerHTML = `<div class="text-center text-xs text-slate-400 my-4">Боргирии паёмҳо...</div>`;

      unsubscribeMessages = onSnapshot(q, (snapshot) => {
        container.innerHTML = "";

        if (snapshot.empty) {
          container.innerHTML = `
            <div class="flex flex-col items-center justify-center h-full text-center p-6">
              <div class="bg-white/85 backdrop-blur-xs px-4 py-3 rounded-2xl shadow-xs text-xs text-slate-600">
                Ҳоло паёме нест. Аввалин шуда салом нависед ё акс фиристед! 👋
              </div>
            </div>
          `;
          return;
        }

        snapshot.forEach((docSnap) => {
          const msg = docSnap.data();
          const isMine = msg.senderId === currentUser.uid;
          const timeText = formatTimestamp(msg.createdAt);

          const wrapper = document.createElement("div");
          wrapper.className = `flex ${isMine ? "justify-end" : "justify-start"} animate-fade-in`;

          const bubble = document.createElement("div");
          bubble.className = `max-w-[78%] sm:max-w-[72%] rounded-2xl px-3.5 py-2.5 shadow-xs ${
            isMine
              ? "bg-sky-600 text-white rounded-br-sm"
              : "bg-white text-slate-800 rounded-bl-sm border border-slate-200/70"
          }`;

          let contentHTML = "";
          if (msg.imageUrl) {
            contentHTML += `
              <img src="${msg.imageUrl}" alt="Акс"
                class="rounded-xl max-h-64 w-auto object-cover mb-1.5 cursor-pointer hover:opacity-95 transition chat-msg-photo" />
            `;
          }
          if (msg.text) {
            contentHTML += `<p class="text-sm leading-relaxed break-words whitespace-pre-wrap">${escapeHTML(msg.text)}</p>`;
          }

          contentHTML += `
            <div class="text-[10px] mt-1 text-right ${isMine ? "text-sky-100" : "text-slate-400"}">
              ${timeText}
            </div>
          `;

          bubble.innerHTML = contentHTML;

          // Имкони калон кардани акс ҳангоми пахш
          const photoEl = bubble.querySelector(".chat-msg-photo");
          if (photoEl) {
            photoEl.addEventListener("click", () => {
              document.getElementById("modal-full-image").src = msg.imageUrl;
              document.getElementById("image-preview-modal").classList.remove("hidden");
            });
          }

          wrapper.appendChild(bubble);
          container.appendChild(wrapper);
        });

        // Поён фаровардани скролл ба паёми охирин
        container.scrollTop = container.scrollHeight;
      }, (error) => {
        showToast(formatFirebaseError(error), "error");
      });
    }

    // Фиристодани паёми матнӣ
    document.getElementById("chat-send-form").addEventListener("submit", async (e) => {
      e.preventDefault();
      if (!selectedPeer || !currentUser) return;

      const input = document.getElementById("chat-message-input");
      const text = input.value.trim();
      if (!text) return;

      input.value = "";
      const chatId = getChatId(currentUser.uid, selectedPeer.uid);

      try {
        await addDoc(collection(db, "chats", chatId, "messages"), {
          senderId: currentUser.uid,
          receiverId: selectedPeer.uid,
          text: text,
          imageUrl: "",
          createdAt: serverTimestamp()
        });
      } catch (error) {
        showToast(formatFirebaseError(error), "error");
      }
    });

    // Фиристодани акс дар чат
    document.getElementById("chat-image-input").addEventListener("change", async (e) => {
      const file = e.target.files[0];
      if (!file || !selectedPeer || !currentUser) return;

      const chatId = getChatId(currentUser.uid, selectedPeer.uid);

      try {
        showToast("Фиристодани акс...", "info");
        const compressedImage = await compressImageToDataURL(file, 720, 0.72);
        await addDoc(collection(db, "chats", chatId, "messages"), {
          senderId: currentUser.uid,
          receiverId: selectedPeer.uid,
          text: "",
          imageUrl: compressedImage,
          createdAt: serverTimestamp()
        });
      } catch (error) {
        showToast(formatFirebaseError(error), "error");
      } finally {
        e.target.value = "";
      }
    });

    // Пӯшидани модали акс
    document.getElementById("close-image-modal").addEventListener("click", () => {
      document.getElementById("image-preview-modal").classList.add("hidden");
    });

    // Ёвар-функсияҳо барои форматкунии вақт ва муҳофизати матн
    function formatTimestamp(ts) {
      if (!ts || !ts.toDate) return "Ҳозир";
      const d = ts.toDate();
      const hours = String(d.getHours()).padStart(2, "0");
      const mins = String(d.getMinutes()).padStart(2, "0");
      return `${hours}:${mins}`;
    }

    function escapeHTML(str) {
      const div = document.createElement("div");
      div.textContent = str;
      return div.innerHTML;
    }
  </script>
</body>
</html>
```
