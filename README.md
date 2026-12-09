<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>2D Kids Pre School (Sri Dharshan Education Trust) | Parent & Staff App</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@500;600;700&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --royal-navy: #1E3A8A;
      --butterfly-yellow: #FACC15;
      --coral-pink: #EC4899;
      --warm-white: #FFFDF7;
      --pale-sky: #EFF6FF;
    }
    body {
      font-family: 'Plus Jakarta Sans', sans-serif;
      background-color: #F3F6FA;
      color: #1E293B;
    }
    h1, h2, h3, .font-display {
      font-family: 'Fredoka', sans-serif;
    }
    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
  </style>
</head>
<body class="pb-24">

  <!-- Top App Bar -->
  <header class="sticky top-0 z-40 bg-white border-b border-slate-200 shadow-2xs">
    <div class="max-w-xl mx-auto px-4 py-3 flex items-center justify-between gap-2">
      <div class="flex items-center gap-2.5 min-w-0">
        <button id="back-to-home" onclick="navigateTo('home')" class="hidden w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 flex items-center justify-center text-slate-700 font-bold shrink-0" aria-label="Back">
          ←
        </button>
        <img
          src="logo.png"
          alt="2D Kids Pre School Logo"
          onerror="this.onerror=null;this.src='data:image/svg+xml;utf8,<svg xmlns=%22http://www.w3.org/2000/svg%22 viewBox=%220 0 80 80%22><circle cx=%2240%22 cy=%2240%22 r=%2238%22 fill=%22%23EFF6FF%22 stroke=%22%231E3A8A%22 stroke-width=%224%22/><text x=%2240%22 y=%2236%22 text-anchor=%22middle%22 font-family=%22Arial%22 font-weight=%22bold%22 font-size=%2215%22 fill=%22%231E3A8A%22>2D KIDS</text><text x=%2240%22 y=%2254%22 text-anchor=%22middle%22 font-size=%2215%22>🦋🦋</text></svg>';"
          class="w-10 h-10 rounded-full object-cover border border-[#1E3A8A]/30 bg-white shrink-0"
        />
        <div class="truncate">
          <h1 id="topbar-title" class="text-sm sm:text-base font-bold text-slate-900 leading-tight truncate">
            2D Kids Pre School (Sri Dharshan Education Trust)
          </h1>
          <p class="text-[11px] text-slate-500 truncate">Pattanam • Sugan Connect Portal</p>
        </div>
      </div>

      <button onclick="openStaffModal()" class="px-3 py-1.5 rounded-full bg-[#EFF6FF] hover:bg-blue-100 text-[#1E3A8A] text-[11px] font-bold shrink-0 border border-blue-200">
        Staff Portal
      </button>
    </div>
  </header>

  <main class="max-w-xl mx-auto px-3.5 pt-4 space-y-5">

    <!-- ==================== 1. HOME SCREEN ==================== -->
    <section id="screen-home" class="space-y-5">

      <!-- Quick Actions Grid -->
      <div class="bg-white rounded-3xl p-4 border border-slate-200/80 shadow-2xs">
        <h2 class="text-sm font-bold text-slate-800 mb-3.5">Quick Actions</h2>
        <div class="grid grid-cols-4 gap-y-4 gap-x-2 text-center">
          <button onclick="navigateTo('messages')" class="flex flex-col items-center gap-1.5 group">
            <span class="w-12 h-12 rounded-2xl bg-orange-500 text-white flex items-center justify-center text-xl shadow-xs group-active:scale-95 transition">✉️</span>
            <span class="text-[11px] font-medium text-slate-700 leading-tight">Message</span>
          </button>
          <button onclick="openLeaveModal()" class="flex flex-col items-center gap-1.5 group">
            <span class="w-12 h-12 rounded-2xl bg-indigo-600 text-white flex items-center justify-center text-xl shadow-xs group-active:scale-95 transition">✈️</span>
            <span class="text-[11px] font-medium text-slate-700 leading-tight">Apply For Leave</span>
          </button>
          <button onclick="navigateTo('calendar')" class="flex flex-col items-center gap-1.5 group">
            <span class="w-12 h-12 rounded-2xl bg-teal-600 text-white flex items-center justify-center text-xl shadow-xs group-active:scale-95 transition">📅</span>
            <span class="text-[11px] font-medium text-slate-700 leading-tight">Calendar</span>
          </button>
          <button onclick="navigateTo('fees')" class="flex flex-col items-center gap-1.5 group">
            <span class="w-12 h-12 rounded-2xl bg-cyan-600 text-white flex items-center justify-center text-xl shadow-xs group-active:scale-95 transition">💳</span>
            <span class="text-[11px] font-medium text-slate-700 leading-tight">Fees</span>
          </button>
          <button onclick="navigateTo('consents')" class="flex flex-col items-center gap-1.5 group">
            <span class="w-12 h-12 rounded-2xl bg-amber-500 text-white flex items-center justify-center text-xl shadow-xs group-active:scale-95 transition">📋</span>
            <span class="text-[11px] font-medium text-slate-700 leading-tight">Consents</span>
          </button>
          <button onclick="navigateTo('diary')" class="flex flex-col items-center gap-1.5 group">
            <span class="w-12 h-12 rounded-2xl bg-rose-500 text-white flex items-center justify-center text-xl shadow-xs group-active:scale-95 transition">📓</span>
            <span class="text-[11px] font-medium text-slate-700 leading-tight">Diary</span>
          </button>
          <button onclick="navigateTo('daycare')" class="flex flex-col items-center gap-1.5 group">
            <span class="w-12 h-12 rounded-2xl bg-emerald-600 text-white flex items-center justify-center text-xl shadow-xs group-active:scale-95 transition">🏡</span>
            <span class="text-[11px] font-medium text-slate-700 leading-tight">Day Care</span>
          </button>
          <button onclick="navigateTo('stories')" class="flex flex-col items-center gap-1.5 group">
            <span class="w-12 h-12 rounded-2xl bg-sky-600 text-white flex items-center justify-center text-xl shadow-xs group-active:scale-95 transition">📖</span>
            <span class="text-[11px] font-medium text-slate-700 leading-tight">Stories</span>
          </button>
        </div>
      </div>

      <!-- Highlights Banner -->
      <div class="bg-white rounded-3xl p-4 border border-slate-200/80 shadow-2xs space-y-2.5">
        <div class="flex items-center justify-between">
          <h2 class="text-sm font-bold text-slate-800">Highlights</h2>
          <span class="px-2.5 py-0.5 rounded-full bg-slate-100 text-slate-600 text-[11px] font-semibold">1/1</span>
        </div>
        <div class="rounded-2xl bg-gradient-to-r from-[#1E3A8A] to-blue-700 text-white p-4">
          <p class="text-[11px] uppercase tracking-wider text-yellow-300 font-bold">2D Kids Pre School • Pattanam</p>
          <h3 class="text-lg font-bold mt-1">Building a Strong Parent–School Partnership</h3>
          <p class="text-xs text-blue-100 mt-1 leading-relaxed">
            Daily Class Work, Home Work, Silambam & Kids Yoga updates, Center Head circulars, and Accounts fee notices in one place.
          </p>
          <div class="flex gap-2 mt-3">
            <button onclick="navigateTo('diary')" class="px-3.5 py-1.5 rounded-full bg-[#FACC15] text-[#1E3A8A] text-xs font-bold">
              Open Today's Diary
            </button>
            <button onclick="navigateTo('albums')" class="px-3.5 py-1.5 rounded-full bg-white/15 hover:bg-white/25 text-white text-xs font-semibold">
              View Albums
            </button>
          </div>
        </div>
      </div>

      <!-- Albums Strip -->
      <div class="bg-white rounded-3xl p-4 border border-slate-200/80 shadow-2xs space-y-3">
        <div class="flex items-center justify-between">
          <h2 class="text-sm font-bold text-slate-800">Albums</h2>
          <button onclick="navigateTo('albums')" class="text-xs font-bold text-[#1E3A8A]">View All &gt;</button>
        </div>
        <div class="grid grid-cols-2 gap-3">
          <div onclick="navigateTo('albums')" class="cursor-pointer rounded-2xl overflow-hidden border border-slate-200 bg-slate-50">
            <div class="h-24 bg-[#EFF6FF] flex items-center justify-center text-center p-2 border-b border-slate-200">
              <span class="text-xs font-display font-bold text-[#1E3A8A]">🦋 Cursive writing practice 🦋</span>
            </div>
            <p class="px-3 py-2 text-xs font-semibold text-slate-700 truncate">Cursive writing practice</p>
          </div>
          <div onclick="navigateTo('albums')" class="cursor-pointer rounded-2xl overflow-hidden border border-slate-200 bg-slate-50">
            <div class="h-24 bg-amber-100 flex items-center justify-center text-center p-2 border-b border-slate-200">
              <span class="text-xs font-display font-bold text-amber-900">🌻 Yellow day celebration 🌻</span>
            </div>
            <p class="px-3 py-2 text-xs font-semibold text-slate-700 truncate">Yellow day</p>
          </div>
        </div>
      </div>

      <!-- Messages Preview -->
      <div class="bg-white rounded-3xl p-4 border border-slate-200/80 shadow-2xs space-y-3">
        <div class="flex items-center justify-between">
          <h2 class="text-sm font-bold text-slate-800">Messages</h2>
          <button onclick="navigateTo('messages')" class="text-xs font-bold text-[#1E3A8A]">View All &gt;</button>
        </div>
        <div id="home-messages-preview" class="divide-y divide-slate-100"></div>
      </div>

      <!-- Calendar Preview -->
      <div class="bg-white rounded-3xl p-4 border border-slate-200/80 shadow-2xs space-y-3">
        <div class="flex items-center justify-between">
          <h2 class="text-sm font-bold text-slate-800">Calendar</h2>
          <button onclick="navigateTo('calendar')" class="text-xs font-bold text-[#1E3A8A]">View All &gt;</button>
        </div>
        <div onclick="navigateTo('calendar')" class="cursor-pointer flex items-center gap-3 p-2.5 rounded-2xl bg-slate-50 border border-slate-100">
          <div class="w-12 h-12 rounded-full border-2 border-[#1E3A8A] bg-white flex flex-col items-center justify-center shrink-0">
            <span class="text-xs font-bold text-[#1E3A8A] leading-none">25</span>
            <span class="text-[10px] text-slate-500">Fri</span>
          </div>
          <div>
            <p class="text-sm font-bold text-slate-800">Christmas</p>
            <p class="text-[11px] text-slate-500">December, 2026 • School Holiday</p>
          </div>
        </div>
      </div>

    </section>

    <!-- ==================== 2. DIARY SCREEN (CLASS WORK + HOME WORK) ==================== -->
    <section id="screen-diary" class="hidden space-y-4">
      <div class="bg-white rounded-3xl border border-slate-200 overflow-hidden shadow-2xs">
        <div class="flex items-center justify-between px-4 py-3 border-b border-slate-200 bg-white">
          <button onclick="stepDiaryDate(-1)" class="w-8 h-8 rounded-full hover:bg-slate-100 flex items-center justify-center text-slate-700 font-bold" aria-label="Previous Date">&lt;</button>
          <span id="diary-date-label" class="text-sm font-bold text-slate-800">09 Dec, 2026</span>
          <button onclick="stepDiaryDate(1)" class="w-8 h-8 rounded-full hover:bg-slate-100 flex items-center justify-center text-slate-700 font-bold" aria-label="Next Date">&gt;</button>
        </div>

        <div id="diary-content" class="p-4 space-y-4"></div>
      </div>
    </section>

    <!-- ==================== 3. MESSAGES SCREEN ==================== -->
    <section id="screen-messages" class="hidden space-y-3">
      <div class="bg-white rounded-3xl p-4 border border-slate-200 shadow-2xs space-y-3">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <h2 class="text-base font-bold text-slate-900">Messages & Circulars</h2>
          <div class="flex gap-1.5">
            <button onclick="openStaffModal('CENTER HEAD')" class="px-3 py-1.5 rounded-full bg-blue-50 border border-blue-200 text-[#1E3A8A] text-[11px] font-bold">
              + Staff Post
            </button>
            <button onclick="openLeaveModal()" class="px-3 py-1.5 rounded-full bg-[#FACC15] text-[#1E3A8A] text-[11px] font-bold">
              + Parent Note
            </button>
          </div>
        </div>
        <div id="full-messages-list" class="divide-y divide-slate-100"></div>
      </div>
    </section>

    <!-- ==================== 4. CALENDAR SCREEN ==================== -->
    <section id="screen-calendar" class="hidden space-y-3">
      <div class="bg-white rounded-3xl p-4 border border-slate-200 shadow-2xs space-y-4">
        <div class="flex items-center justify-between border-b border-slate-100 pb-3">
          <span class="text-xs text-slate-400">&lt;</span>
          <h2 class="text-sm font-bold text-slate-800">December, 2026</h2>
          <span class="text-xs text-slate-400">&gt;</span>
        </div>
        <div class="flex items-center gap-3 p-3 rounded-2xl bg-blue-50/70 border border-blue-100">
          <div class="w-12 h-12 rounded-full border-2 border-[#1E3A8A] bg-white flex flex-col items-center justify-center shrink-0">
            <span class="text-sm font-bold text-[#1E3A8A] leading-none">25</span>
            <span class="text-[10px] text-slate-500">Fri</span>
          </div>
          <div>
            <p class="text-sm font-bold text-slate-900">Christmas</p>
            <p class="text-xs text-slate-600">2D Kids Pre School • Pattanam</p>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== 5. FEES SCREEN ==================== -->
    <section id="screen-fees" class="hidden">
      <div class="bg-white rounded-3xl p-10 border border-slate-200 text-center space-y-2 shadow-2xs">
        <div class="w-12 h-12 rounded-2xl bg-blue-50 text-[#1E3A8A] flex items-center justify-center mx-auto text-xl">🧾</div>
        <h2 class="text-base font-bold text-slate-800">No fee Due</h2>
        <p class="text-xs text-slate-500">There are no fee cycles available right now. Check Messages for Accounts Team receipts & reminders.</p>
      </div>
    </section>

    <!-- ==================== 6. ALBUMS / CONSENTS / DAY CARE / STORIES ==================== -->
    <section id="screen-albums" class="hidden space-y-3">
      <div class="bg-white rounded-3xl p-4 border border-slate-200 shadow-2xs space-y-3">
        <h2 class="text-base font-bold text-slate-900">School Albums & Activities</h2>
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-xs">
          <div class="p-4 rounded-2xl bg-[#EFF6FF] border border-blue-100">
            <p class="font-bold text-[#1E3A8A]">Cursive writing practice</p>
            <p class="text-slate-600 mt-1">Handwriting & notebook activities at 2D Kids Pre School.</p>
          </div>
          <div class="p-4 rounded-2xl bg-amber-50 border border-amber-200">
            <p class="font-bold text-amber-900">Yellow day</p>
            <p class="text-slate-700 mt-1">Color celebration with children and teachers.</p>
          </div>
          <div class="p-4 rounded-2xl bg-pink-50 border border-pink-200">
            <p class="font-bold text-[#EC4899]">Silambam & Kids Yoga</p>
            <p class="text-slate-700 mt-1">Physical coordination, posture, and active play.</p>
          </div>
        </div>
      </div>
    </section>

    <section id="screen-consents" class="hidden">
      <div class="bg-white rounded-3xl p-5 border border-slate-200 shadow-2xs space-y-2 text-xs">
        <h2 class="text-base font-bold text-slate-900">Consents & Permissions</h2>
        <p class="text-slate-600">Activity, event participation, and pickup coordination records for Sri Dharshan Education Trust.</p>
      </div>
    </section>

    <section id="screen-daycare" class="hidden">
      <div class="bg-white rounded-3xl p-5 border border-slate-200 shadow-2xs space-y-2 text-xs">
        <h2 class="text-base font-bold text-slate-900">Day Care & Routines</h2>
        <p class="text-slate-600">Supervised daycare support, rest routines, and daily teacher updates in Pattanam.</p>
      </div>
    </section>

    <section id="screen-stories" class="hidden">
      <div class="bg-white rounded-3xl p-5 border border-slate-200 shadow-2xs space-y-2 text-xs">
        <h2 class="text-base font-bold text-slate-900">Stories & Learning Activities</h2>
        <p class="text-slate-600">Storytelling, rhymes, and early language activities for young learners.</p>
      </div>
    </section>

  </main>

  <!-- ==================== PARENT LEAVE / MESSAGE MODAL ==================== -->
  <div id="leave-modal" class="hidden fixed inset-0 z-50 bg-slate-900/50 flex items-end sm:items-center justify-center p-4">
    <div class="bg-white rounded-3xl w-full max-w-md p-5 shadow-xl space-y-3">
      <h3 class="text-base font-bold text-[#1E3A8A]">Apply For Leave / Send Parent Note</h3>
      <form onsubmit="submitLeaveOrMessage(event)" class="space-y-3 text-xs">
        <input id="l-student" type="text" required placeholder="Child Name & Class (e.g. Aarav • LKG)" class="w-full px-3.5 py-2.5 rounded-2xl border border-slate-200" />
        <input id="l-date" type="text" required value="09 Dec" class="w-full px-3.5 py-2.5 rounded-2xl border border-slate-200" />
        <textarea id="l-reason" rows="3" required placeholder="Leave reason or message for teacher / center head..." class="w-full px-3.5 py-2.5 rounded-2xl border border-slate-200"></textarea>
        <div class="flex gap-2 pt-1">
          <button type="button" onclick="closeLeaveModal()" class="w-1/2 py-2.5 rounded-full border border-slate-200 font-bold text-slate-600">Cancel</button>
          <button type="submit" class="w-1/2 py-2.5 rounded-full bg-[#1E3A8A] text-white font-bold">Send</button>
        </div>
      </form>
    </div>
  </div>

  <!-- ==================== ROLE-AWARE STAFF PORTAL MODAL ==================== -->
  <div id="staff-modal" class="hidden fixed inset-0 z-50 bg-slate-900/50 flex items-end sm:items-center justify-center p-4">
    <div class="bg-white rounded-3xl w-full max-w-md p-5 shadow-xl space-y-3">
      <div class="flex items-center justify-between">
        <h3 class="text-base font-bold text-[#1E3A8A]">School Staff Portal</h3>
        <button onclick="closeStaffModal()" class="text-xs text-slate-400 font-bold">✕</button>
      </div>

      <!-- Role Selection & PIN -->
      <div id="staff-lock-view" class="space-y-3 text-center py-2">
        <label class="block text-left text-[11px] font-bold text-slate-600">Select Staff Role</label>
        <select id="staff-role-select" class="w-full px-3.5 py-2.5 rounded-2xl border border-slate-200 bg-slate-50 text-xs font-bold text-slate-800">
          <option value="teacher">Teacher (Class Work & Home Work)</option>
          <option value="CENTER HEAD">Center Head (Circulars & Event Notices)</option>
          <option value="Accounts Team">Accounts Team (Fees & Receipts)</option>
        </select>
        <input id="staff-pin-val" type="password" maxlength="4" placeholder="Enter PIN (1234)" class="w-40 text-center tracking-widest text-lg font-bold px-3 py-2 rounded-2xl border border-slate-300" />
        <button onclick="verifyStaffPin()" class="w-full py-2.5 rounded-full bg-[#FACC15] text-[#1E3A8A] text-xs font-bold">Unlock Role</button>
      </div>

      <!-- Center Head & Accounts Team Message Form -->
      <form id="staff-msg-form" onsubmit="saveOfficialNote(event)" class="hidden space-y-2.5 text-xs">
        <div class="flex items-center justify-between px-3 py-2 rounded-xl bg-blue-50 text-[#1E3A8A] font-bold">
          <span>Posting as: <span id="active-sender-label">CENTER HEAD</span></span>
          <button type="button" onclick="resetStaffModal()" class="text-[11px] underline">Switch Role</button>
        </div>
        <input id="m-note-title" type="text" required placeholder="Subject / Title (e.g. Term 3 Fee Reminder / Sports Day Notice)" class="w-full px-3 py-2.5 rounded-2xl border border-slate-200" />
        <textarea id="m-note-body" rows="3" required placeholder="Write message, event notice, or fee receipt details for parents..." class="w-full px-3 py-2.5 rounded-2xl border border-slate-200"></textarea>
        <input id="m-note-link" type="url" placeholder="Optional Receipt / Circular Google Drive Link (https://...)" class="w-full px-3 py-2.5 rounded-2xl border border-slate-200" />
        <button type="submit" class="w-full py-3 rounded-full bg-[#1E3A8A] text-white font-bold">Send Note to Parents</button>
      </form>

      <!-- Teacher Diary & Homework Form -->
      <form id="staff-entry-form" onsubmit="saveStaffDiary(event)" class="hidden space-y-2.5 text-xs">
        <div class="flex items-center justify-between px-3 py-2 rounded-xl bg-emerald-50 text-emerald-900 font-bold">
          <span>Posting as: Class Teacher</span>
          <button type="button" onclick="resetStaffModal()" class="text-[11px] underline">Switch Role</button>
        </div>
        <select id="s-date" class="w-full px-3 py-2 rounded-2xl border border-slate-200 bg-slate-50 font-bold">
          <option value="09 Dec, 2026">09 Dec, 2026</option>
          <option value="08 Dec, 2026">08 Dec, 2026</option>
          <option value="07 Dec, 2026">07 Dec, 2026</option>
        </select>
        <textarea id="s-classwork" rows="2" required placeholder="Class work note (e.g. Sports day practice / Silambam)..." class="w-full px-3 py-2 rounded-2xl border border-slate-200"></textarea>
        <input id="s-hw-subject" type="text" required placeholder="Homework Subject (e.g. Literacy / Tamil / Numeracy)" class="w-full px-3 py-2 rounded-2xl border border-slate-200" />
        <textarea id="s-hw-task" rows="2" required placeholder="Daily Homework Assignment instructions..." class="w-full px-3 py-2 rounded-2xl border border-slate-200"></textarea>
        <button type="submit" class="w-full py-3 rounded-full bg-[#FACC15] text-[#1E3A8A] font-bold">Save to Diary</button>
      </form>
    </div>
  </div>

  <!-- Bottom Navigation Bar -->
  <nav class="fixed bottom-0 inset-x-0 z-30 bg-white border-t border-slate-200 px-2 py-2">
    <div class="max-w-xl mx-auto grid grid-cols-4 text-[11px] font-semibold text-slate-500">
      <button id="bnav-home" onclick="navigateTo('home')" class="flex flex-col items-center gap-0.5 text-[#1E3A8A]">
        <span>🏠</span><span>Home</span>
      </button>
      <button id="bnav-messages" onclick="navigateTo('messages')" class="flex flex-col items-center gap-0.5">
        <span>✉️</span><span>Messages</span>
      </button>
      <button id="bnav-diary" onclick="navigateTo('diary')" class="flex flex-col items-center gap-0.5">
        <span>📓</span><span>Diary</span>
      </button>
      <button id="bnav-albums" onclick="navigateTo('albums')" class="flex flex-col items-center gap-0.5">
        <span>🖼️</span><span>Albums</span>
      </button>
    </div>
  </nav>

  <script>
    const SCRIPT_URL = ""; // Optional: paste Google Apps Script Web App URL

    const ROLE_PINS = {
      "teacher": "1234",
      "CENTER HEAD": "1234",
      "Accounts Team": "1234"
    };
    let currentSenderRole = "teacher";

    const DATES = ["07 Dec, 2026", "08 Dec, 2026", "09 Dec, 2026"];
    let dateIdx = 2;

    let diaryByDate = JSON.parse(localStorage.getItem("2dk_hp_diary")) || {
      "09 Dec, 2026": null,
      "08 Dec, 2026": {
        classWork: "Sports Day Practice : Today, our little ones had a fun and energetic practice session for the upcoming Sports Day. Children actively practiced running races, warm-up exercises, and track coordination drills with great enthusiasm and team spirit.",
        homeworks: [
          { id: "h8-1", subject: "Literacy", detail: "Practice writing lowercase letters from a to z neatly in the English notebook." },
          { id: "h8-2", subject: "Hindi", detail: "Practice writing Hindi vowels (Swar / स्वर) in the Hindi notebook." }
        ]
      },
      "07 Dec, 2026": {
        classWork: "Sports Day Practice : Today, our little ones had a fun and energetic practice session for the upcoming Sports Day. Children actively practiced running races, warm-up exercises, and track coordination drills with great enthusiasm and team spirit.",
        homeworks: [
          { id: "h7-1", subject: "Tamil", detail: "Practice writing Tamil vowels from அ to ஊ (Uyir ezhuthukkal) in the Tamil notebook." },
          { id: "h7-2", subject: "Numeracy", detail: "Practice reading and writing number names from one to ten in the math notebook." }
        ]
      }
    };

    let messagesList = JSON.parse(localStorage.getItem("2dk_hp_msgs")) || [
      { sender: "teacher", date: "8 Dec", preview: "Attendance update recorded for the day." },
      { sender: "CENTER HEAD", date: "1 Dec", preview: "Dear Parents, Term 3 fees reminder & details." },
      { sender: "CENTER HEAD", date: "23 Nov", preview: "Dear Parents, Sports day and annual day fees notice." },
      { sender: "CENTER HEAD", date: "5 Oct", preview: "Dear Parent/Guardian, Orange day celebration update." },
      { sender: "Accounts Team", date: "17 Sep", preview: "Dear Parent, We are pleased to receive your payment. Fee Receipt attached." }
    ];

    let completedIds = JSON.parse(localStorage.getItem("2dk_hp_done")) || [];

    const SCREENS = ["home", "diary", "messages", "calendar", "fees", "albums", "consents", "daycare", "stories"];
    const TITLES = {
      home: "2D Kids Pre School (Sri Dharshan Education Trust)",
      diary: "Diary",
      messages: "Messages",
      calendar: "Calendar",
      fees: "Fees",
      albums: "Albums",
      consents: "Consents",
      daycare: "Day Care",
      stories: "Stories"
    };

    function navigateTo(name) {
      SCREENS.forEach(s => {
        document.getElementById("screen-" + s).classList.toggle("hidden", s !== name);
      });
      document.getElementById("topbar-title").textContent = TITLES[name] || TITLES.home;
      document.getElementById("back-to-home").classList.toggle("hidden", name === "home");

      ["home", "messages", "diary", "albums"].forEach(tab => {
        const el = document.getElementById("bnav-" + tab);
        if (el) el.className = `flex flex-col items-center gap-0.5 ${tab === name ? "text-[#1E3A8A] font-bold" : "text-slate-500"}`;
      });

      if (name === "diary") renderDiary();
      if (name === "messages") renderFullMessages();
      window.scrollTo({ top: 0, behavior: "smooth" });
    }

    function stepDiaryDate(delta) {
      dateIdx = Math.max(0, Math.min(DATES.length - 1, dateIdx + delta));
      renderDiary();
    }

    function renderDiary() {
      const dateStr = DATES[dateIdx];
      document.getElementById("diary-date-label").textContent = dateStr;
      const entry = diaryByDate[dateStr];
      const box = document.getElementById("diary-content");

      if (!entry) {
        box.innerHTML = `<div class="py-16 text-center text-sm text-slate-500">There is no diary for this date.</div>`;
        return;
      }

      const hwHtml = entry.homeworks.map(hw => {
        const isDone = completedIds.includes(hw.id);
        const waMsg = encodeURIComponent(`*2D Kids Pre School — Home Work (${dateStr})*\nSubject: ${hw.subject}\n${hw.detail}`);
        return `
          <div class="p-3.5 rounded-2xl bg-slate-50 border border-slate-200/80 space-y-2">
            <p class="text-xs font-bold text-slate-900">${hw.subject}: <span class="font-normal text-slate-700">${hw.detail}</span></p>
            <div class="flex items-center gap-2 pt-1">
              <button onclick="toggleDone('${hw.id}')" class="px-3 py-1 rounded-full text-[11px] font-bold ${isDone ? "bg-emerald-600 text-white" : "bg-[#FACC15] text-[#1E3A8A]"}">
                ${isDone ? "✓ Completed" : "Mark Done"}
              </button>
              <a href="https://wa.me/?text=${waMsg}" target="_blank" rel="noopener" class="px-3 py-1 rounded-full bg-emerald-50 border border-emerald-200 text-emerald-800 text-[11px] font-bold">
                WhatsApp
              </a>
            </div>
          </div>
        `;
      }).join("");

      box.innerHTML = `
        <div class="rounded-xl bg-emerald-600 text-white text-center py-2 text-xs font-bold tracking-wide">
          Class Teacher
        </div>

        <div class="space-y-1.5">
          <h3 class="text-sm font-bold text-slate-900">Class work</h3>
          <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">${entry.classWork}</p>
        </div>

        <div class="space-y-2.5 pt-2 border-t border-slate-100">
          <h3 class="text-sm font-bold text-slate-900">Home work</h3>
          <p class="text-xs font-semibold text-slate-700">Daily Homework Assignment</p>
          ${hwHtml}
        </div>
      `;
    }

    function toggleDone(id) {
      if (completedIds.includes(id)) {
        completedIds = completedIds.filter(x => x !== id);
      } else {
        completedIds.push(id);
      }
      localStorage.setItem("2dk_hp_done", JSON.stringify(completedIds));
      renderDiary();
    }

    function getRoleBadge(sender) {
      if (sender === "CENTER HEAD") return "bg-blue-50 text-[#1E3A8A] border-blue-200";
      if (sender === "Accounts Team") return "bg-emerald-50 text-emerald-800 border-emerald-200";
      return "bg-slate-100 text-slate-700 border-slate-200";
    }

    function renderMessages() {
      const preview = document.getElementById("home-messages-preview");
      preview.innerHTML = messagesList.slice(0, 3).map(m => `
        <div onclick="navigateTo('messages')" class="cursor-pointer py-2.5 flex items-start justify-between gap-2">
          <div class="min-w-0">
            <span class="inline-block px-2 py-0.5 rounded-full border text-[10px] font-bold mb-1 ${getRoleBadge(m.sender)}">${m.sender}</span>
            <p class="text-xs text-slate-600 truncate">${m.preview}</p>
          </div>
          <span class="text-[11px] text-slate-400 shrink-0">${m.date}</span>
        </div>
      `).join("");
    }

    function renderFullMessages() {
      const full = document.getElementById("full-messages-list");
      full.innerHTML = messagesList.map(m => `
        <div class="py-3 flex items-start justify-between gap-2">
          <div>
            <span class="inline-block px-2.5 py-0.5 rounded-full border text-[10px] font-bold mb-1 ${getRoleBadge(m.sender)}">${m.sender}</span>
            <p class="text-xs text-slate-700 mt-0.5 leading-relaxed">${m.preview}</p>
            ${m.link ? `<a href="${m.link}" target="_blank" rel="noopener" class="inline-block mt-1.5 text-[11px] font-bold text-[#1E3A8A] underline">Open Attached Receipt / Circular</a>` : ""}
          </div>
          <span class="text-[11px] text-slate-400 shrink-0">${m.date}</span>
        </div>
      `).join("");
    }

    function openLeaveModal() {
      document.getElementById("leave-modal").classList.remove("hidden");
    }

    function closeLeaveModal() {
      document.getElementById("leave-modal").classList.add("hidden");
    }

    async function submitLeaveOrMessage(e) {
      e.preventDefault();
      const student = document.getElementById("l-student").value.trim();
      const d = document.getElementById("l-date").value.trim();
      const reason = document.getElementById("l-reason").value.trim();
      const item = { sender: `Parent (${student})`, date: d, preview: reason };
      messagesList.unshift(item);
      localStorage.setItem("2dk_hp_msgs", JSON.stringify(messagesList));
      if (SCRIPT_URL) {
        try { await fetch(SCRIPT_URL, { method: "POST", body: JSON.stringify({ action: "message", ...item }) }); } catch (_) {}
      }
      e.target.reset();
      closeLeaveModal();
      renderMessages();
      renderFullMessages();
    }

    function openStaffModal(preselectRole) {
      resetStaffModal();
      if (preselectRole) {
        document.getElementById("staff-role-select").value = preselectRole;
      }
      document.getElementById("staff-modal").classList.remove("hidden");
    }

    function closeStaffModal() {
      document.getElementById("staff-modal").classList.add("hidden");
    }

    function resetStaffModal() {
      document.getElementById("staff-pin-val").value = "";
      document.getElementById("staff-lock-view").classList.remove("hidden");
      document.getElementById("staff-msg-form").classList.add("hidden");
      document.getElementById("staff-entry-form").classList.add("hidden");
    }

    function verifyStaffPin() {
      const role = document.getElementById("staff-role-select").value;
      const pin = document.getElementById("staff-pin-val").value.trim();
      if (pin !== ROLE_PINS[role]) {
        alert("Invalid PIN. Default PIN is 1234.");
        return;
      }
      currentSenderRole = role;
      document.getElementById("staff-lock-view").classList.add("hidden");

      if (role === "teacher") {
        document.getElementById("staff-entry-form").classList.remove("hidden");
        document.getElementById("staff-msg-form").classList.add("hidden");
      } else {
        document.getElementById("active-sender-label").textContent = role;
        document.getElementById("staff-msg-form").classList.remove("hidden");
        document.getElementById("staff-entry-form").classList.add("hidden");
      }
    }

    async function saveOfficialNote(e) {
      e.preventDefault();
      const title = document.getElementById("m-note-title").value.trim();
      const body = document.getElementById("m-note-body").value.trim();
      const link = document.getElementById("m-note-link").value.trim();
      const shortDate = new Date().toLocaleDateString("en-IN", { day: "numeric", month: "short" });

      const entry = {
        sender: currentSenderRole,
        date: shortDate,
        preview: `${title} — ${body}`,
        link: link
      };

      messagesList.unshift(entry);
      localStorage.setItem("2dk_hp_msgs", JSON.stringify(messagesList));

      if (SCRIPT_URL) {
        try {
          await fetch(SCRIPT_URL, { method: "POST", body: JSON.stringify({ action: "message", ...entry }) });
        } catch (_) {}
      }

      e.target.reset();
      closeStaffModal();
      renderMessages();
      renderFullMessages();
      navigateTo("messages");
    }

    async function saveStaffDiary(e) {
      e.preventDefault();
      const d = document.getElementById("s-date").value;
      const cw = document.getElementById("s-classwork").value.trim();
      const sub = document.getElementById("s-hw-subject").value.trim();
      const task = document.getElementById("s-hw-task").value.trim();

      const existing = diaryByDate[d] || { classWork: "", homeworks: [] };
      existing.classWork = cw;
      existing.homeworks.push({ id: "hw-" + Date.now(), subject: sub, detail: task });
      diaryByDate[d] = existing;

      localStorage.setItem("2dk_hp_diary", JSON.stringify(diaryByDate));
      if (SCRIPT_URL) {
        try { await fetch(SCRIPT_URL, { method: "POST", body: JSON.stringify({ action: "diary", date: d, classWork: cw, subject: sub, task }) }); } catch (_) {}
      }

      e.target.reset();
      closeStaffModal();
      dateIdx = DATES.indexOf(d) >= 0 ? DATES.indexOf(d) : dateIdx;
      navigateTo("diary");
    }

    renderMessages();
    renderDiary();
  </script>
</body>
</html>
