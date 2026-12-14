<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>أوصاف — حجز الطلعات</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script id="tailwind-config">
    globalThis.tailwind = globalThis.tailwind || {};
    globalThis.tailwind.config = {
      theme: {
        extend: {
          colors: {
            'accent': '#C49A6C',
            'success': '#2E6B3E',
            'light-primary': '#311908',
            'light-on-primary': '#FFFFFF',
            'light-primary-container': '#4A2E1B',
            'light-on-primary-container': '#FFEDE4',
            'light-secondary': '#7A582F',
            'light-secondary-container': '#FECF9D',
            'light-on-secondary-container': '#2B1700',
            'light-error': '#BA1A1A',
            'light-error-container': '#FFDAD6',
            'light-on-error-container': '#93000A',
            'light-surface': '#FFF8F4',
            'light-surface-container-lowest': '#FFFFFF',
            'light-surface-container-low': '#FFF1E7',
            'light-surface-container': '#FFEAD8',
            'light-on-surface': '#281807',
            'light-on-surface-variant': '#50443E',
            'light-outline-variant': '#D4C3BB',
          },
          fontFamily: {
            'display': ['"Cairo"', 'sans-serif'],
            'headline': ['"Cairo"', 'sans-serif'],
            'body': ['"Tajawal"', 'sans-serif'],
          },
        },
      },
    };
  </script>
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@600;700&family=Tajawal:wght@400;500;700&display=swap" rel="stylesheet">
  <style>
    [hidden] { display: none !important; }
  </style>
</head>
<body class="bg-light-surface-container-low text-light-on-surface font-body antialiased">

  <div class="min-h-screen max-w-md mx-auto bg-light-surface flex flex-col relative shadow-lg border-x border-light-outline-variant/40">

    <!-- Header -->
    <header class="sticky top-0 z-20 bg-light-surface border-b border-light-outline-variant px-4 py-3 flex items-center justify-between gap-3">
      <button type="button" id="home-logo-btn" class="text-right">
        <span class="block font-display text-lg font-bold text-light-on-surface leading-tight">أوصاف</span>
        <span class="block text-xs text-light-on-surface-variant">حجز طلعات الخيل</span>
      </button>

      <button type="button" id="coach-btn" class="px-3 py-1.5 rounded-full bg-light-surface-container-low text-light-primary border border-light-outline-variant font-headline text-xs font-bold hover:bg-light-surface-container transition-colors">
        لوحة المدرب
      </button>
    </header>

    <!-- Main -->
    <main class="flex-1 p-4 flex flex-col gap-5">

      <!-- ==================== VIEW: RIDES (TRAINEES) ==================== -->
      <section id="view-rides" class="flex flex-col gap-4">
        <div class="flex items-center justify-between">
          <h1 class="font-headline text-xl font-bold text-light-on-surface">الطلعات المتاحة</h1>
          <span id="rides-count" class="text-xs font-bold text-light-secondary">0 طلعة</span>
        </div>

        <div id="rides-list" class="flex flex-col gap-3"></div>
      </section>

      <!-- ==================== VIEW: COACH DASHBOARD ==================== -->
      <section id="view-coach" hidden class="flex flex-col gap-5">
        <div class="flex items-center justify-between">
          <h1 class="font-headline text-xl font-bold text-light-on-surface">لوحة المدرب</h1>
          <button type="button" id="coach-logout-btn" class="px-3 py-1.5 rounded-full bg-light-error-container text-light-on-error-container text-xs font-bold">
            خروج
          </button>
        </div>

        <!-- Add Ride Form -->
        <div class="rounded-xl bg-light-surface-container-lowest border border-light-outline-variant p-4 flex flex-col gap-3">
          <h2 class="font-headline text-base font-bold text-light-on-surface">إضافة طلعة جديدة</h2>
          <form id="add-ride-form" class="flex flex-col gap-3">
            <div>
              <label for="ride-title" class="block text-xs font-bold text-light-on-surface-variant mb-1">اسم الطلعة</label>
              <input id="ride-title" type="text" required placeholder="مثال: طلعة الغروب" class="w-full rounded-lg border border-light-outline-variant bg-light-surface px-3 py-2 text-sm focus:border-light-primary focus:outline-none">
            </div>
            <div>
              <label for="ride-when" class="block text-xs font-bold text-light-on-surface-variant mb-1">متى الطلعة</label>
              <input id="ride-when" type="text" required placeholder="مثال: الخميس • 5:00 م" class="w-full rounded-lg border border-light-outline-variant bg-light-surface px-3 py-2 text-sm focus:border-light-primary focus:outline-none">
            </div>
            <div>
              <label for="ride-horses" class="block text-xs font-bold text-light-on-surface-variant mb-1">كم خيل متاح</label>
              <input id="ride-horses" type="number" min="1" max="50" value="4" required class="w-full rounded-lg border border-light-outline-variant bg-light-surface px-3 py-2 text-sm focus:border-light-primary focus:outline-none">
            </div>
            <button type="submit" class="w-full py-2.5 rounded-lg bg-light-primary text-light-on-primary font-headline text-sm font-bold hover:bg-light-primary-container transition-colors">
              نشر الطلعة
            </button>
          </form>
        </div>

        <!-- Coach Rides List -->
        <div class="flex flex-col gap-2">
          <h2 class="font-headline text-base font-bold text-light-on-surface">الطلعات المنشورة</h2>
          <div id="coach-rides-list" class="flex flex-col gap-2"></div>
        </div>

        <!-- Coach Bookings List -->
        <div class="flex flex-col gap-2">
          <h2 class="font-headline text-base font-bold text-light-on-surface">حجوزات المتدربين</h2>
          <div id="coach-bookings-list" class="flex flex-col gap-2"></div>
        </div>
      </section>

    </main>

    <!-- Booking Modal -->
    <div id="book-modal" hidden class="fixed inset-0 z-40 bg-light-on-surface/50 flex items-end justify-center max-w-md mx-auto">
      <div class="w-full rounded-t-2xl bg-light-surface-container-lowest p-5 flex flex-col gap-4 border-t border-light-outline-variant">
        <div class="flex items-start justify-between gap-2">
          <div>
            <h3 id="book-modal-title" class="font-headline text-lg font-bold text-light-on-surface">حجز طلعة</h3>
            <p id="book-modal-when" class="text-sm text-light-on-surface-variant"></p>
          </div>
          <button type="button" id="close-book-modal" class="w-8 h-8 rounded-full bg-light-surface-container-low text-light-on-surface font-bold">×</button>
        </div>

        <form id="book-form" class="flex flex-col gap-3">
          <div>
            <label for="rider-name" class="block text-xs font-bold text-light-on-surface-variant mb-1">اسم المتدرب</label>
            <input id="rider-name" type="text" required placeholder="اكتب اسمك" class="w-full rounded-lg border border-light-outline-variant bg-light-surface px-3 py-2 text-sm focus:border-light-primary focus:outline-none">
          </div>
          <div>
            <label for="rider-phone" class="block text-xs font-bold text-light-on-surface-variant mb-1">رقم الجوال</label>
            <input id="rider-phone" type="tel" required placeholder="05XXXXXXXX" dir="ltr" class="w-full rounded-lg border border-light-outline-variant bg-light-surface px-3 py-2 text-sm text-left focus:border-light-primary focus:outline-none">
          </div>
          <div class="flex items-center justify-between p-3 rounded-lg bg-light-surface-container-low border border-light-outline-variant">
            <span class="text-sm font-medium text-light-on-surface">عدد الخيل المطلوبة</span>
            <div class="flex items-center gap-3">
              <button type="button" id="dec-horses-btn" class="w-8 h-8 rounded-full bg-light-surface-container-lowest border border-light-outline-variant font-bold">-</button>
              <span id="book-horses-count" class="font-headline text-base font-bold">1</span>
              <button type="button" id="inc-horses-btn" class="w-8 h-8 rounded-full bg-light-surface-container-lowest border border-light-outline-variant font-bold">+</button>
            </div>
          </div>
          <button type="submit" class="w-full py-2.5 rounded-lg bg-light-primary text-light-on-primary font-headline text-sm font-bold hover:bg-light-primary-container transition-colors">
            تأكيد الحجز
          </button>
        </form>
      </div>
    </div>

    <!-- Coach Login Modal -->
    <div id="login-modal" hidden class="fixed inset-0 z-40 bg-light-on-surface/50 flex items-center justify-center p-4 max-w-md mx-auto">
      <div class="w-full rounded-2xl bg-light-surface-container-lowest p-5 flex flex-col gap-3 border border-light-outline-variant shadow-xl">
        <div class="flex items-center justify-between">
          <h3 class="font-headline text-lg font-bold text-light-on-surface">دخول المدرب</h3>
          <button type="button" id="close-login-modal" class="w-8 h-8 rounded-full bg-light-surface-container-low text-light-on-surface font-bold">×</button>
        </div>
        <form id="login-form" class="flex flex-col gap-3">
          <input id="coach-pass" type="password" required placeholder="أدخل الرقم السري" dir="ltr" class="w-full rounded-lg border border-light-outline-variant bg-light-surface px-3 py-2 text-sm text-center focus:border-light-primary focus:outline-none">
          <p id="login-error" hidden class="text-xs font-bold text-light-error text-center">الرقم السري غير صحيح</p>
          <button type="submit" class="w-full py-2.5 rounded-lg bg-light-primary text-light-on-primary font-headline text-sm font-bold hover:bg-light-primary-container transition-colors">
            دخول
          </button>
        </form>
      </div>
    </div>

    <!-- Toast -->
    <div id="toast" hidden class="fixed bottom-5 left-1/2 -translate-x-1/2 z-50 px-4 py-2 rounded-full bg-light-primary text-light-on-primary text-xs font-bold shadow-md whitespace-nowrap"></div>

  </div>

  <script>
    const COACH_PASS = 'Qjdhts8253';

    const state = {
      rides: [],
      bookings: [],
      coachAuthed: false,
      bookingTarget: null,
      bookingCount: 1
    };

    function loadData() {
      let wn = null;
      try {
        if (window.name && window.name.startsWith('AWSAF_RIDES:')) {
          wn = JSON.parse(window.name.slice(12));
        }
      } catch (e) {}

      try {
        const r = localStorage.getItem('awsaf_only_rides_v1');
        state.rides = r ? JSON.parse(r) : (wn && wn.rides ? wn.rides : []);
      } catch (e) {
        state.rides = wn && wn.rides ? wn.rides : [];
      }

      try {
        const b = localStorage.getItem('awsaf_only_bookings_v1');
        state.bookings = b ? JSON.parse(b) : (wn && wn.bookings ? wn.bookings : []);
      } catch (e) {
        state.bookings = wn && wn.bookings ? wn.bookings : [];
      }
    }

    function saveData() {
      try {
        window.name = 'AWSAF_RIDES:' + JSON.stringify({ rides: state.rides, bookings: state.bookings });
      } catch (e) {}
      try {
        localStorage.setItem('awsaf_only_rides_v1', JSON.stringify(state.rides));
        localStorage.setItem('awsaf_only_bookings_v1', JSON.stringify(state.bookings));
      } catch (e) {}
    }

    function showToast(msg) {
      const el = document.getElementById('toast');
      el.textContent = msg;
      el.removeAttribute('hidden');
      clearTimeout(el._t);
      el._t = setTimeout(() => el.setAttribute('hidden', ''), 2500);
    }

    function showView(view) {
      if (view === 'coach') {
        document.getElementById('view-rides').setAttribute('hidden', '');
        document.getElementById('view-coach').removeAttribute('hidden');
        renderCoach();
      } else {
        document.getElementById('view-coach').setAttribute('hidden', '');
        document.getElementById('view-rides').removeAttribute('hidden');
        renderRides();
      }
    }

    function renderRides() {
      const list = document.getElementById('rides-list');
      document.getElementById('rides-count').textContent = state.rides.length + ' طلعة';

      if (state.rides.length === 0) {
        list.innerHTML = `
          <div class="rounded-xl bg-light-surface-container-lowest border border-light-outline-variant p-6 text-center">
            <p class="font-headline text-base font-bold text-light-on-surface">لا توجد طلعات متاحة حالياً</p>
            <p class="text-sm text-light-on-surface-variant mt-1">عندما يضيف المدرب طلعة جديدة ستظهر هنا للحجز.</p>
          </div>
        `;
        return;
      }

      list.innerHTML = state.rides.map((r) => {
        const full = r.horses <= 0;
        return `
          <article class="rounded-xl bg-light-surface-container-lowest border border-light-outline-variant p-4 flex flex-col gap-3 shadow-sm">
            <div class="flex items-start justify-between gap-2">
              <div>
                <h2 class="font-headline text-base font-bold text-light-on-surface">${r.title}</h2>
                <p class="text-sm text-light-on-surface-variant mt-0.5">${r.when}</p>
              </div>
              <span class="px-2.5 py-1 rounded-full text-xs font-bold ${full ? 'bg-light-error-container text-light-on-error-container' : 'bg-light-secondary-container text-light-on-secondary-container'}">
                ${full ? 'مكتمل' : r.horses + ' خيل متاح'}
              </span>
            </div>
            <button type="button" data-book-id="${r.id}" ${full ? 'disabled' : ''} class="book-btn w-full py-2 rounded-lg font-headline text-sm font-bold ${full ? 'bg-light-surface-container text-light-on-surface-variant cursor-not-allowed' : 'bg-light-primary text-light-on-primary hover:bg-light-primary-container'}">
              ${full ? 'اكتمل العدد' : 'احجز في الطلعة'}
            </button>
          </article>
        `;
      }).join('');
    }

    function renderCoach() {
      const cRides = document.getElementById('coach-rides-list');
      cRides.innerHTML = state.rides.length ? state.rides.map((r) => `
        <div class="rounded-lg bg-light-surface-container-lowest border border-light-outline-variant p-3 flex items-center justify-between gap-2">
          <div>
            <p class="font-headline text-sm font-bold text-light-on-surface">${r.title}</p>
            <p class="text-xs text-light-on-surface-variant">${r.when} • المتبقي: ${r.horses} خيل</p>
          </div>
          <button type="button" data-del-ride="${r.id}" class="del-ride-btn px-3 py-1 rounded-md bg-light-error-container text-light-on-error-container text-xs font-bold">حذف</button>
        </div>
      `).join('') : '<p class="text-xs text-light-on-surface-variant text-center py-3 border border-dashed border-light-outline-variant rounded-lg">لا توجد طلعات مضافة.</p>';

      const cBookings = document.getElementById('coach-bookings-list');
      cBookings.innerHTML = state.bookings.length ? state.bookings.map((b) => `
        <div class="rounded-lg bg-light-surface-container-lowest border border-light-outline-variant p-3 flex items-center justify-between gap-2">
          <div>
            <p class="font-headline text-sm font-bold text-light-on-surface">${b.riderName} (${b.horses} خيل)</p>
            <p class="text-xs text-light-on-surface-variant">${b.rideTitle} • ${b.when} • ${b.riderPhone}</p>
          </div>
          <button type="button" data-del-booking="${b.id}" class="del-booking-btn px-3 py-1 rounded-md bg-light-error-container text-light-on-error-container text-xs font-bold">حذف</button>
        </div>
      `).join('') : '<p class="text-xs text-light-on-surface-variant text-center py-3 border border-dashed border-light-outline-variant rounded-lg">لا توجد حجوزات حتى الآن.</p>';
    }

    // Events
    document.getElementById('home-logo-btn').addEventListener('click', () => showView('rides'));

    document.getElementById('coach-btn').addEventListener('click', () => {
      if (state.coachAuthed) {
        showView('coach');
      } else {
        document.getElementById('coach-pass').value = '';
        document.getElementById('login-error').setAttribute('hidden', '');
        document.getElementById('login-modal').removeAttribute('hidden');
        setTimeout(() => document.getElementById('coach-pass').focus(), 50);
      }
    });

    document.getElementById('close-login-modal').addEventListener('click', () => {
      document.getElementById('login-modal').setAttribute('hidden', '');
    });

    document.getElementById('login-form').addEventListener('submit', (e) => {
      e.preventDefault();
      const val = document.getElementById('coach-pass').value.trim();
      if (val === COACH_PASS) {
        state.coachAuthed = true;
        document.getElementById('login-modal').setAttribute('hidden', '');
        showView('coach');
      } else {
        document.getElementById('login-error').removeAttribute('hidden');
      }
    });

    document.getElementById('coach-logout-btn').addEventListener('click', () => {
      state.coachAuthed = false;
      showView('rides');
    });

    document.getElementById('add-ride-form').addEventListener('submit', (e) => {
      e.preventDefault();
      const title = document.getElementById('ride-title').value.trim();
      const when = document.getElementById('ride-when').value.trim();
      const horses = Number(document.getElementById('ride-horses').value) || 1;

      state.rides.unshift({
        id: 'r_' + Date.now(),
        title,
        when,
        horses
      });

      saveData();
      e.target.reset();
      document.getElementById('ride-horses').value = 4;
      renderCoach();
      showToast('تمت إضافة الطلعة');
    });

    document.addEventListener('click', (e) => {
      const bookBtn = e.target.closest('.book-btn');
      if (bookBtn) {
        const ride = state.rides.find((r) => r.id === bookBtn.dataset.bookId);
        if (!ride || ride.horses <= 0) return;
        state.bookingTarget = ride;
        state.bookingCount = 1;
        document.getElementById('book-modal-title').textContent = ride.title;
        document.getElementById('book-modal-when').textContent = ride.when + ' • المتاح: ' + ride.horses + ' خيل';
        document.getElementById('book-horses-count').textContent = '1';
        document.getElementById('book-form').reset();
        document.getElementById('book-modal').removeAttribute('hidden');
        return;
      }

      const delRide = e.target.closest('.del-ride-btn');
      if (delRide) {
        const id = delRide.dataset.delRide;
        state.rides = state.rides.filter((r) => r.id !== id);
        saveData();
        renderCoach();
        showToast('تم حذف الطلعة');
        return;
      }

      const delBooking = e.target.closest('.del-booking-btn');
      if (delBooking) {
        const id = delBooking.dataset.delBooking;
        state.bookings = state.bookings.filter((b) => b.id !== id);
        saveData();
        renderCoach();
        showToast('تم حذف الحجز');
      }
    });

    document.getElementById('close-book-modal').addEventListener('click', () => {
      document.getElementById('book-modal').setAttribute('hidden', '');
    });

    document.getElementById('dec-horses-btn').addEventListener('click', () => {
      state.bookingCount = Math.max(1, state.bookingCount - 1);
      document.getElementById('book-horses-count').textContent = state.bookingCount;
    });

    document.getElementById('inc-horses-btn').addEventListener('click', () => {
      if (!state.bookingTarget) return;
      state.bookingCount = Math.min(state.bookingTarget.horses, state.bookingCount + 1);
      document.getElementById('book-horses-count').textContent = state.bookingCount;
    });

    document.getElementById('book-form').addEventListener('submit', (e) => {
      e.preventDefault();
      const ride = state.bookingTarget;
      if (!ride || ride.horses < state.bookingCount) return;

      const riderName = document.getElementById('rider-name').value.trim();
      const riderPhone = document.getElementById('rider-phone').value.trim();

      ride.horses = Math.max(0, ride.horses - state.bookingCount);
      state.bookings.unshift({
        id: 'b_' + Date.now(),
        rideId: ride.id,
        rideTitle: ride.title,
        when: ride.when,
        riderName,
        riderPhone,
        horses: state.bookingCount
      });

      saveData();
      document.getElementById('book-modal').setAttribute('hidden', '');
      renderRides();
      showToast('تم تسجيل حجزك بنجاح');
    });

    // Init
    loadData();
    renderRides();
  </script>
</body>
</html>
