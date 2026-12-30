<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>Taxi Tải Win Đoàn Đà Nẵng | Thuê Xe Tải Chở Đồ & Chuyển Trọ Trọn Gói</title>
  <meta name="description" content="Taxi tải Win Đoàn Đà Nẵng - Dịch vụ thuê xe tải chở đồ 500kg - 2 tấn, chuyển trọ trọn gói (A-Z), chuyển phòng trọ sinh viên giá rẻ, chuyển nhà chung cư, bốc xếp tháo lắp nội thất. Hotline: 0916.157.707." />

  <!-- Open Graph / Thumbnail chia sẻ link là Logo trang web -->
  <meta property="og:type" content="website" />
  <meta property="og:site_name" content="Taxi Tải Win Đoàn" />
  <meta property="og:title" content="Taxi Tải Win Đoàn Đà Nẵng - Thuê Xe Tải & Chuyển Trọ Trọn Gói" />
  <meta property="og:description" content="Dịch vụ Taxi tải giá rẻ tại Đà Nẵng: Thuê xe tải chở đồ, chuyển trọ sinh viên, chuyển nhà trọn gói A-Z, bốc xếp tháo lắp nội thất. Gọi ngay 0916.157.707." />
  <meta property="og:url" content="https://taxitaiwindoan.com/" />
  <meta property="og:image" content="https://drive.google.com/thumbnail?id=11r6ds6LhVeXomuHB5bTdk1xeQ_1o8fnJ&sz=w1000" />
  <meta property="og:image:alt" content="Logo Taxi Tải Win Đoàn Đà Nẵng" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=11r6ds6LhVeXomuHB5bTdk1xeQ_1o8fnJ&sz=w1000" />

  <!-- Favicon dùng Logo -->
  <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=11r6ds6LhVeXomuHB5bTdk1xeQ_1o8fnJ&sz=w256" />

  <!-- Google Fonts: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
          },
          colors: {
            brand: {
              dark: '#0A2647',
              primary: '#144272',
              mid: '#205295',
              accent: '#E85D04',
              gold: '#F59E0B',
              light: '#F4F7FB',
            }
          }
        }
      }
    };
  </script>

  <style>
    /* ======================================================
       RESET & CHỐNG TRÀN VIỀN / LỆCH SANG PHẢI TUYỆT ĐỐI
    ====================================================== */
    *, *::before, *::after {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
      overflow-x: hidden;
      width: 100%;
      max-width: 100%;
    }

    body {
      margin: 0;
      padding: 0;
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
      font-family: 'Inter', sans-serif;
      color: #1E293B;
      background-color: #FFFFFF;
      -webkit-font-smoothing: antialiased;
    }

    /* Container chuẩn 98% chiều ngang màn hình máy tính */
    .flatsome-container {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 12px;
      padding-right: 12px;
    }

    @media (min-width: 1024px) {
      .flatsome-container {
        width: 98%;
        max-width: 98%;
        padding-left: 8px;
        padding-right: 8px;
      }
    }

    /* ======================================================
       BANNER CHUẨN KÍCH THƯỚC:
       - Điện thoại: tỷ lệ 300 x 250 px
       - Máy tính: tỷ lệ 1920 x 1000 px
    ====================================================== */
    .hero-slider-wrapper {
      position: relative;
      width: 100%;
      overflow: hidden;
      background-color: #0A2647;
    }

    /* Mobile: đúng tỷ lệ 300x250 */
    .hero-slide {
      position: relative;
      width: 100%;
      flex: 0 0 100%;
      aspect-ratio: 300 / 250;
      min-height: 250px;
      overflow: hidden;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    /* Tablet nhỏ */
    @media (min-width: 640px) {
      .hero-slide {
        aspect-ratio: 16 / 9;
        min-height: 320px;
      }
    }

    /* Máy tính: đúng tỷ lệ 1920 x 1000 */
    @media (min-width: 1024px) {
      .hero-slide {
        aspect-ratio: 1920 / 1000;
        min-height: 460px;
        max-height: 1000px;
      }
    }

    /* Hiệu ứng trượt mượt sang phải (track dịch chuyển mượt) */
    .hero-track {
      display: flex;
      width: 100%;
      transition: transform 0.65s cubic-bezier(0.25, 0.8, 0.25, 1);
      will-change: transform;
    }

    /* ======================================================
       FLATSOME DROPDOWN MENU DESKTOP
    ====================================================== */
    .nav-dropdown-parent {
      position: relative;
    }

    .nav-dropdown-menu {
      position: absolute;
      top: 100%;
      left: 0;
      min-width: 260px;
      background: #FFFFFF;
      border: 1px solid #E2E8F0;
      border-top: 2px solid #E85D04;
      border-radius: 0 0 10px 10px;
      box-shadow: 0 12px 28px rgba(10, 38, 71, 0.14);
      opacity: 0;
      visibility: hidden;
      transform: translateY(6px);
      transition: all 0.2s ease;
      z-index: 60;
      padding: 6px 0;
    }

    .nav-dropdown-parent:hover .nav-dropdown-menu,
    .nav-dropdown-parent:focus-within .nav-dropdown-menu,
    .nav-dropdown-parent.open .nav-dropdown-menu {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }

    /* ======================================================
       FLATSOME SECTION TITLE DIVIDER
    ====================================================== */
    .flatsome-section-title {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 12px;
      margin-bottom: 1.25rem;
    }

    .flatsome-section-title::before,
    .flatsome-section-title::after {
      content: "";
      flex: 1;
      height: 2px;
      background: #E2E8F0;
    }

    .flatsome-section-title h2 {
      font-weight: 700;
      text-transform: uppercase;
      color: #0A2647;
      letter-spacing: 0.02em;
      text-align: center;
      margin: 0;
    }

    /* ======================================================
       FLATSOME PRODUCT CARD & BADGE % GIẢM GIÁ GÓC TRÁI TRÊN
    ====================================================== */
    .flatsome-card {
      background: #FFFFFF;
      border: 1px solid #E2E8F0;
      border-radius: 10px;
      overflow: hidden;
      transition: box-shadow 0.2s ease, transform 0.2s ease;
      display: flex;
      flex-direction: column;
      height: 100%;
    }

    .flatsome-card:hover {
      box-shadow: 0 10px 24px rgba(10, 38, 71, 0.1);
      transform: translateY(-2px);
    }

    .flatsome-discount-badge {
      position: absolute;
      top: 8px;
      left: 8px;
      z-index: 10;
      background-color: #E85D04;
      color: #FFFFFF;
      font-size: 11px;
      font-weight: 700;
      width: 40px;
      height: 40px;
      border-radius: 9999px;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 3px 8px rgba(232, 93, 4, 0.35);
      line-height: 1;
    }

    /* ======================================================
       FLOATING CONTACT BUTTONS (ZALO, FACEBOOK, HOTLINE)
    ====================================================== */
    .floating-contact {
      position: fixed;
      right: 12px;
      bottom: 16px;
      z-index: 70;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    @media (min-width: 768px) {
      .floating-contact {
        right: 20px;
        bottom: 24px;
        gap: 12px;
      }
    }

    @keyframes softPulse {
      0% { box-shadow: 0 0 0 0 rgba(232, 93, 4, 0.55); }
      70% { box-shadow: 0 0 0 12px rgba(232, 93, 4, 0); }
      100% { box-shadow: 0 0 0 0 rgba(232, 93, 4, 0); }
    }

    .pulse-hotline {
      animation: softPulse 2s infinite;
    }

    /* Ẩn thanh cuộn phụ nhưng vẫn mượt */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>

<body class="bg-white text-slate-800">

  <!-- ======================================================
       HEADER FLATSOME 2 HÀNG:
       - Hàng trên: Logo gọn nhỏ + Tìm kiếm + Giỏ hàng (KHÔNG có nút Gọi ngay)
       - Hàng dưới: Danh mục gọn gàng 1 hàng (không xuống dòng tên danh mục) có dropdown
  ====================================================== -->
  <header id="trang-chu" class="sticky top-0 z-50 bg-white shadow-sm border-b border-slate-200 w-full">

    <!-- HÀNG TRÊN: Logo - Tìm kiếm - Giỏ hàng -->
    <div class="flatsome-container py-2.5">
      <div class="flex items-center justify-between gap-2 sm:gap-4">

        <!-- Nút Menu Mobile (chỉ hiện trên màn hình nhỏ) -->
        <button id="mobileMenuBtn" type="button" aria-label="Mở danh mục"
          class="lg:hidden inline-flex items-center justify-center w-9 h-9 rounded-lg border border-slate-200 text-brand-dark hover:bg-slate-100 shrink-0">
          <i class="fa-solid fa-bars text-base"></i>
        </button>

        <!-- Logo chỉnh gọn nhỏ lại -->
        <a href="#trang-chu" class="flex items-center gap-2 shrink-0 min-w-0">
          <img
            src="https://drive.google.com/thumbnail?id=11r6ds6LhVeXomuHB5bTdk1xeQ_1o8fnJ&sz=w400"
            data-fallback="https://lh3.googleusercontent.com/d/11r6ds6LhVeXomuHB5bTdk1xeQ_1o8fnJ=w400"
            data-placeholder="https://placehold.co/160x64/0A2647/FFFFFF?text=WIN+DOAN"
            onerror="handleImgError(this)"
            alt="Logo Taxi Tải Win Đoàn"
            class="h-9 sm:h-11 w-auto max-w-[115px] sm:max-w-[140px] object-contain rounded"
          />
          <div class="hidden sm:flex flex-col leading-tight">
            <span class="text-[13px] font-extrabold text-brand-dark tracking-tight uppercase">Taxi Tải Win Đoàn</span>
            <span class="text-[11px] text-slate-500 font-medium">taxitaiwindoan.com</span>
          </div>
        </a>

        <!-- Thanh Tìm Kiếm (Desktop & Tablet) -->
        <div class="hidden md:flex flex-1 max-w-xl mx-2 relative">
          <input
            id="desktopSearchInput"
            type="text"
            placeholder="Tìm dịch vụ: thuê xe tải 1 tấn, chuyển trọ sinh viên, bốc xếp..."
            class="w-full h-10 pl-4 pr-11 text-[13px] bg-slate-50 border border-slate-300 rounded-full focus:outline-none focus:border-brand-primary focus:bg-white transition"
          />
          <button
            id="desktopSearchBtn"
            type="button"
            aria-label="Tìm kiếm"
            class="absolute right-1 top-1 h-8 w-9 rounded-full bg-brand-primary text-white hover:bg-brand-dark flex items-center justify-center transition">
            <i class="fa-solid fa-magnifying-glass text-xs"></i>
          </button>
          <!-- Kết quả tìm kiếm nhanh -->
          <div id="searchResultsBox" class="hidden absolute left-0 right-0 top-11 bg-white border border-slate-200 rounded-xl shadow-xl z-50 max-h-72 overflow-y-auto p-2"></div>
        </div>

        <!-- Khu vực bên phải: Nút tìm kiếm mobile + Giỏ hàng -->
        <div class="flex items-center gap-2 shrink-0">
          <!-- Nút mở ô tìm kiếm trên điện thoại -->
          <button id="mobileSearchToggle" type="button" aria-label="Tìm kiếm"
            class="md:hidden inline-flex items-center justify-center w-9 h-9 rounded-lg border border-slate-200 text-brand-dark hover:bg-slate-100">
            <i class="fa-solid fa-magnifying-glass text-sm"></i>
          </button>

          <!-- Nút Giỏ hàng chuẩn Flatsome -->
          <button id="openCartBtn" type="button"
            class="inline-flex items-center gap-1.5 px-3 h-9 sm:h-10 rounded-lg bg-brand-light border border-slate-200 hover:border-brand-primary text-brand-dark transition">
            <span class="hidden sm:inline text-[12px] font-semibold">Giỏ hàng</span>
            <span class="relative inline-flex items-center justify-center">
              <i class="fa-solid fa-cart-shopping text-sm text-brand-primary"></i>
              <span id="cartCountBadge"
                class="ml-1 inline-flex items-center justify-center min-w-[18px] h-[18px] px-1 text-[10px] font-bold text-white bg-brand-accent rounded-full">
                0
              </span>
            </span>
          </button>
        </div>
      </div>

      <!-- Ô tìm kiếm thả xuống trên điện thoại -->
      <div id="mobileSearchBar" class="hidden md:hidden mt-2.5 relative">
        <input
          id="mobileSearchInput"
          type="text"
          placeholder="Tìm dịch vụ chở đồ, chuyển trọ, xe tải..."
          class="w-full h-9 pl-3.5 pr-10 text-[12px] bg-slate-50 border border-slate-300 rounded-full focus:outline-none focus:border-brand-primary"
        />
        <button id="mobileSearchBtn" type="button" aria-label="Tìm kiếm"
          class="absolute right-1 top-1 h-7 w-8 rounded-full bg-brand-primary text-white flex items-center justify-center">
          <i class="fa-solid fa-magnifying-glass text-[11px]"></i>
        </button>
        <div id="mobileSearchResultsBox" class="hidden mt-1.5 bg-white border border-slate-200 rounded-xl shadow-lg max-h-60 overflow-y-auto p-2"></div>
      </div>
    </div>

    <!-- HÀNG DƯỚI: Thanh Danh Mục Desktop (Chữ nhỏ gọn, viết liền 1 hàng, không xuống dòng tên danh mục, có Dropdown) -->
    <nav aria-label="Danh mục chính" class="hidden lg:block bg-brand-dark text-white border-t border-brand-primary/40">
      <div class="flatsome-container">
        <ul class="flex flex-wrap items-center justify-center gap-x-5 xl:gap-x-7 py-0 m-0 list-none">
          <li>
            <a href="#trang-chu" class="block py-2.5 text-[12px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:text-brand-gold transition">
              Trang chủ
            </a>
          </li>

          <!-- Dropdown DỊCH VỤ -->
          <li class="nav-dropdown-parent">
            <a href="#dich-vu" class="flex items-center gap-1.5 py-2.5 text-[12px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:text-brand-gold transition">
              <span>Dịch vụ</span>
              <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <ul class="nav-dropdown-menu list-none m-0">
              <li><a href="#dich-vu" onclick="filterServicesById('thue-xe-tai')" class="block px-4 py-2 text-[12.5px] text-slate-700 hover:bg-brand-light hover:text-brand-primary font-medium whitespace-nowrap">Thuê xe tải chở đồ</a></li>
              <li><a href="#dich-vu" onclick="filterServicesById('chuyen-tro-tron-goi')" class="block px-4 py-2 text-[12.5px] text-slate-700 hover:bg-brand-light hover:text-brand-primary font-medium whitespace-nowrap">Chuyển trọ trọn gói (A-Z)</a></li>
              <li><a href="#dich-vu" onclick="filterServicesById('chuyen-tro-sinh-vien')" class="block px-4 py-2 text-[12.5px] text-slate-700 hover:bg-brand-light hover:text-brand-primary font-medium whitespace-nowrap">Chuyển phòng trọ sinh viên (Giá rẻ)</a></li>
              <li><a href="#dich-vu" onclick="filterServicesById('chuyen-nha-chung-cu')" class="block px-4 py-2 text-[12.5px] text-slate-700 hover:bg-brand-light hover:text-brand-primary font-medium whitespace-nowrap">Chuyển nhà / Căn hộ chung cư</a></li>
              <li><a href="#dich-vu" onclick="filterServicesById('chuyen-van-phong')" class="block px-4 py-2 text-[12.5px] text-slate-700 hover:bg-brand-light hover:text-brand-primary font-medium whitespace-nowrap">Chuyển văn phòng nhỏ</a></li>
              <li><a href="#dich-vu" onclick="filterServicesById('boc-xep-thao-lap')" class="block px-4 py-2 text-[12.5px] text-slate-700 hover:bg-brand-light hover:text-brand-primary font-medium whitespace-nowrap">Dịch vụ bốc xếp / Tháo lắp nội thất</a></li>
            </ul>
          </li>

          <!-- Dropdown BẢNG GIÁ -->
          <li class="nav-dropdown-parent">
            <a href="#bang-gia" class="flex items-center gap-1.5 py-2.5 text-[12px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:text-brand-gold transition">
              <span>Bảng giá</span>
              <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <ul class="nav-dropdown-menu list-none m-0">
              <li><a href="#bang-gia" onclick="switchPriceTab('tab-tai-trong')" class="block px-4 py-2 text-[12.5px] text-slate-700 hover:bg-brand-light hover:text-brand-primary font-medium whitespace-nowrap">Bảng giá thuê xe theo tải trọng</a></li>
              <li><a href="#bang-gia" onclick="switchPriceTab('tab-chuyen-tro')" class="block px-4 py-2 text-[12.5px] text-slate-700 hover:bg-brand-light hover:text-brand-primary font-medium whitespace-nowrap">Bảng giá gói chuyển trọ trọn gói</a></li>
              <li><a href="#bang-gia" onclick="switchPriceTab('tab-phu-phi')" class="block px-4 py-2 text-[12.5px] text-slate-700 hover:bg-brand-light hover:text-brand-primary font-medium whitespace-nowrap">Phụ phí (chờ, đi tỉnh, bưng bê lên lầu)</a></li>
            </ul>
          </li>

          <li>
            <a href="#quy-trinh" class="block py-2.5 text-[12px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:text-brand-gold transition">
              Quy trình
            </a>
          </li>

          <li>
            <a href="#tin-tuc" class="block py-2.5 text-[12px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:text-brand-gold transition">
              Tin tức
            </a>
          </li>

          <li>
            <a href="#lien-he" class="block py-2.5 text-[12px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:text-brand-gold transition">
              Liên hệ
            </a>
          </li>
        </ul>
      </div>
    </nav>

    <!-- HÀNG DANH MỤC GỌN TRÊN ĐIỆN THOẠI (Dropdown nhanh) -->
    <div class="lg:hidden bg-brand-dark text-white border-t border-brand-primary/40">
      <div class="flatsome-container py-1.5 flex items-center justify-between gap-2">
        <span class="text-[11px] font-semibold uppercase tracking-wide text-slate-200 whitespace-nowrap">Danh mục nhanh</span>
        <div class="flex items-center gap-3 overflow-x-auto no-scrollbar">
          <a href="#dich-vu" class="text-[11px] font-medium whitespace-nowrap hover:text-brand-gold">Dịch vụ</a>
          <a href="#bang-gia" class="text-[11px] font-medium whitespace-nowrap hover:text-brand-gold">Bảng giá</a>
          <a href="#quy-trinh" class="text-[11px] font-medium whitespace-nowrap hover:text-brand-gold">Quy trình</a>
          <a href="#tin-tuc" class="text-[11px] font-medium whitespace-nowrap hover:text-brand-gold">Tin tức</a>
          <a href="#lien-he" class="text-[11px] font-medium whitespace-nowrap hover:text-brand-gold">Liên hệ</a>
        </div>
      </div>
    </div>
  </header>

  <!-- ======================================================
       MOBILE SLIDE-OUT MENU (Gọn gàng, có nút dropdown từng mục)
  ====================================================== -->
  <div id="mobileDrawerBackdrop" class="hidden fixed inset-0 bg-slate-900/50 z-50 lg:hidden"></div>
  <aside id="mobileDrawer"
    class="fixed top-0 left-0 bottom-0 w-[280px] max-w-[84vw] bg-white z-50 shadow-2xl transform -translate-x-full transition-transform duration-300 lg:hidden flex flex-col">
    <div class="flex items-center justify-between px-4 py-3 bg-brand-dark text-white">
      <span class="text-[13px] font-bold uppercase tracking-wide">Danh mục Win Đoàn</span>
      <button id="closeMobileDrawer" type="button" aria-label="Đóng menu" class="w-8 h-8 rounded-lg hover:bg-white/10 flex items-center justify-center">
        <i class="fa-solid fa-xmark text-base"></i>
      </button>
    </div>

    <div class="flex-1 overflow-y-auto p-3 space-y-1 text-[13px]">
      <a href="#trang-chu" onclick="closeDrawer()" class="block px-3 py-2.5 rounded-lg font-semibold text-brand-dark hover:bg-brand-light uppercase">Trang chủ</a>

      <!-- Mobile Dropdown Dịch vụ -->
      <div class="border-t border-slate-100 pt-1">
        <div class="flex items-center justify-between">
          <a href="#dich-vu" onclick="closeDrawer()" class="flex-1 px-3 py-2.5 font-semibold text-brand-dark uppercase">Dịch vụ</a>
          <button type="button" onclick="toggleMobileSubmenu('mob-sub-dichvu', this)" aria-label="Mở rộng Dịch vụ"
            class="w-9 h-9 rounded-lg hover:bg-slate-100 flex items-center justify-center text-slate-600">
            <i class="fa-solid fa-chevron-down text-xs transition-transform"></i>
          </button>
        </div>
        <div id="mob-sub-dichvu" class="hidden pl-4 pr-2 pb-2 space-y-1">
          <a href="#dich-vu" onclick="closeDrawer(); filterServicesById('thue-xe-tai')" class="block px-3 py-2 rounded-md text-[12.5px] text-slate-600 hover:bg-brand-light hover:text-brand-primary">Thuê xe tải chở đồ</a>
          <a href="#dich-vu" onclick="closeDrawer(); filterServicesById('chuyen-tro-tron-goi')" class="block px-3 py-2 rounded-md text-[12.5px] text-slate-600 hover:bg-brand-light hover:text-brand-primary">Chuyển trọ trọn gói (A-Z)</a>
          <a href="#dich-vu" onclick="closeDrawer(); filterServicesById('chuyen-tro-sinh-vien')" class="block px-3 py-2 rounded-md text-[12.5px] text-slate-600 hover:bg-brand-light hover:text-brand-primary">Chuyển phòng trọ sinh viên (Giá rẻ)</a>
          <a href="#dich-vu" onclick="closeDrawer(); filterServicesById('chuyen-nha-chung-cu')" class="block px-3 py-2 rounded-md text-[12.5px] text-slate-600 hover:bg-brand-light hover:text-brand-primary">Chuyển nhà / Căn hộ chung cư</a>
          <a href="#dich-vu" onclick="closeDrawer(); filterServicesById('chuyen-van-phong')" class="block px-3 py-2 rounded-md text-[12.5px] text-slate-600 hover:bg-brand-light hover:text-brand-primary">Chuyển văn phòng nhỏ</a>
          <a href="#dich-vu" onclick="closeDrawer(); filterServicesById('boc-xep-thao-lap')" class="block px-3 py-2 rounded-md text-[12.5px] text-slate-600 hover:bg-brand-light hover:text-brand-primary">Dịch vụ bốc xếp / Tháo lắp nội thất</a>
        </div>
      </div>

      <!-- Mobile Dropdown Bảng giá -->
      <div class="border-t border-slate-100 pt-1">
        <div class="flex items-center justify-between">
          <a href="#bang-gia" onclick="closeDrawer()" class="flex-1 px-3 py-2.5 font-semibold text-brand-dark uppercase">Bảng giá</a>
          <button type="button" onclick="toggleMobileSubmenu('mob-sub-banggia', this)" aria-label="Mở rộng Bảng giá"
            class="w-9 h-9 rounded-lg hover:bg-slate-100 flex items-center justify-center text-slate-600">
            <i class="fa-solid fa-chevron-down text-xs transition-transform"></i>
          </button>
        </div>
        <div id="mob-sub-banggia" class="hidden pl-4 pr-2 pb-2 space-y-1">
          <a href="#bang-gia" onclick="closeDrawer(); switchPriceTab('tab-tai-trong')" class="block px-3 py-2 rounded-md text-[12.5px] text-slate-600 hover:bg-brand-light hover:text-brand-primary">Giá thuê xe theo tải trọng</a>
          <a href="#bang-gia" onclick="closeDrawer(); switchPriceTab('tab-chuyen-tro')" class="block px-3 py-2 rounded-md text-[12.5px] text-slate-600 hover:bg-brand-light hover:text-brand-primary">Giá gói chuyển trọ trọn gói</a>
          <a href="#bang-gia" onclick="closeDrawer(); switchPriceTab('tab-phu-phi')" class="block px-3 py-2 rounded-md text-[12.5px] text-slate-600 hover:bg-brand-light hover:text-brand-primary">Phụ phí (chờ, đi tỉnh, lên lầu)</a>
        </div>
      </div>

      <a href="#quy-trinh" onclick="closeDrawer()" class="block border-t border-slate-100 px-3 py-2.5 rounded-lg font-semibold text-brand-dark hover:bg-brand-light uppercase">Quy trình</a>
      <a href="#tin-tuc" onclick="closeDrawer()" class="block border-t border-slate-100 px-3 py-2.5 rounded-lg font-semibold text-brand-dark hover:bg-brand-light uppercase">Tin tức</a>
      <a href="#lien-he" onclick="closeDrawer()" class="block border-t border-slate-100 px-3 py-2.5 rounded-lg font-semibold text-brand-dark hover:bg-brand-light uppercase">Liên hệ</a>
    </div>

    <div class="p-3 bg-brand-light border-t border-slate-200 text-[12px] text-slate-600">
      <p class="font-semibold text-brand-dark">Taxi Tải Win Đoàn - Đà Nẵng</p>
      <p class="mt-0.5">Hotline: <a href="tel:0916157707" class="font-bold text-brand-accent">0916.157.707</a></p>
    </div>
  </aside>

  <!-- ======================================================
       SECTION 1: 2 BANNER TỰ TRƯỢT CHUYÊN NGHIỆP (3 GIÂY)
       - Desktop: 1920 x 1000 px | Mobile: 300 x 250 px
       - Nền đậm đọc rõ chữ, chữ & ảnh nằm gọn bên trong, cách xa viền
  ====================================================== -->
  <section aria-label="Banner nổi bật" class="w-full bg-slate-100 py-2 sm:py-3">
    <div class="flatsome-container">
      <div id="heroSlider" class="hero-slider-wrapper rounded-xl shadow-md">
        <div id="heroTrack" class="hero-track">

          <!-- BANNER 1 -->
          <div class="hero-slide">
            <!-- Ảnh nền thực tế dịch vụ -->
            <img
              src="https://drive.google.com/thumbnail?id=1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I&sz=w1600"
              data-fallback="https://lh3.googleusercontent.com/d/1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I=w1600"
              data-placeholder="https://placehold.co/1920x1000/0A2647/FFFFFF?text=Taxi+Tai+Win+Doan"
              onerror="handleImgError(this)"
              alt="Taxi tải Win Đoàn Đà Nẵng chở đồ chuyên nghiệp"
              class="absolute inset-0 w-full h-full object-cover object-center"
            />
            <!-- Lớp phủ nền đậm giúp chữ cực kỳ nổi bật và dễ đọc -->
            <div class="absolute inset-0 bg-gradient-to-r from-[#071A33]/95 via-[#0A2647]/88 to-[#0A2647]/78"></div>

            <!-- Nội dung nằm trọn bên trong, cách xa viền banner ở mọi kích thước -->
            <div class="relative z-10 w-full h-full flex items-center justify-center px-8 py-6 sm:px-14 sm:py-10 lg:px-24 lg:py-14">
              <div class="w-full max-w-5xl grid grid-cols-1 md:grid-cols-12 items-center gap-4 lg:gap-10">
                <div class="md:col-span-7 text-center md:text-left">
                  <p class="text-[10px] sm:text-xs lg:text-sm font-bold uppercase tracking-widest text-brand-gold mb-1.5 sm:mb-3">
                    Taxi Tải Win Đoàn • Đà Nẵng
                  </p>
                  <h1 class="text-[16px] sm:text-2xl lg:text-4xl xl:text-5xl font-extrabold text-white leading-tight mb-2 sm:mb-4">
                    Thuê Xe Tải Chở Đồ &amp; Chuyển Trọ Trọn Gói A-Z
                  </h1>
                  <p class="text-[11px] sm:text-sm lg:text-base text-slate-200 leading-relaxed mb-3.5 sm:mb-6 max-w-xl mx-auto md:mx-0">
                    Đội xe tải 500kg – 2 tấn có mặt sau 15 phút tại Đà Nẵng. Báo giá minh bạch, không phát sinh chi phí.
                  </p>
                  <div class="flex flex-wrap items-center justify-center md:justify-start gap-2 sm:gap-3">
                    <a href="#bao-gia-nhanh" class="px-4 py-2 sm:px-6 sm:py-3 rounded-lg bg-brand-accent hover:bg-orange-600 text-white text-[11px] sm:text-sm font-bold shadow-lg transition">
                      Nhận báo giá ngay
                    </a>
                    <a href="tel:0916157707" class="px-4 py-2 sm:px-6 sm:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white text-[11px] sm:text-sm font-semibold transition">
                      0916.157.707
                    </a>
                  </div>
                </div>

                <!-- Khung ảnh minh họa nằm gọn bên trong banner trên tablet/desktop -->
                <div class="hidden md:flex md:col-span-5 justify-end">
                  <div class="w-full max-w-[380px] aspect-[4/3] rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl bg-brand-dark">
                    <img
                      src="https://drive.google.com/thumbnail?id=1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0&sz=w1000"
                      data-fallback="https://lh3.googleusercontent.com/d/1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0=w1000"
                      data-placeholder="https://placehold.co/600x450/144272/FFFFFF?text=Chuyen+Tro+A-Z"
                      onerror="handleImgError(this)"
                      alt="Dịch vụ chuyển trọ trọn gói Đà Nẵng"
                      class="w-full h-full object-cover"
                    />
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- BANNER 2 -->
          <div class="hero-slide">
            <img
              src="https://drive.google.com/thumbnail?id=1hvF4nn-FpxdWRdYVaqrwEmZa6ZKeLY3n&sz=w1600"
              data-fallback="https://lh3.googleusercontent.com/d/1hvF4nn-FpxdWRdYVaqrwEmZa6ZKeLY3n=w1600"
              data-placeholder="https://placehold.co/1920x1000/144272/FFFFFF?text=Chuyen+Nha+Sinh+Vien"
              onerror="handleImgError(this)"
              alt="Chuyển nhà căn hộ và chuyển phòng trọ sinh viên Đà Nẵng"
              class="absolute inset-0 w-full h-full object-cover object-center"
            />
            <!-- Lớp phủ nền đậm giúp chữ cực kỳ rõ nét -->
            <div class="absolute inset-0 bg-gradient-to-r from-[#0B1F3A]/95 via-[#102E52]/88 to-[#0B1F3A]/80"></div>

            <!-- Nội dung nằm trọn bên trong, cách xa viền banner -->
            <div class="relative z-10 w-full h-full flex items-center justify-center px-8 py-6 sm:px-14 sm:py-10 lg:px-24 lg:py-14">
              <div class="w-full max-w-5xl grid grid-cols-1 md:grid-cols-12 items-center gap-4 lg:gap-10">
                <div class="md:col-span-7 text-center md:text-left">
                  <p class="text-[10px] sm:text-xs lg:text-sm font-bold uppercase tracking-widest text-brand-gold mb-1.5 sm:mb-3">
                    Ưu Đãi Sinh Viên &amp; Gia Đình Đà Nẵng
                  </p>
                  <h2 class="text-[16px] sm:text-2xl lg:text-4xl xl:text-5xl font-extrabold text-white leading-tight mb-2 sm:mb-4">
                    Chuyển Phòng Trọ Sinh Viên &amp; Căn Hộ Giá Rẻ
                  </h2>
                  <p class="text-[11px] sm:text-sm lg:text-base text-slate-200 leading-relaxed mb-3.5 sm:mb-6 max-w-xl mx-auto md:mx-0">
                    Hỗ trợ đóng gói, bốc xếp cẩn thận, tháo lắp giường tủ và nội thất an toàn tuyệt đối 24/7.
                  </p>
                  <div class="flex flex-wrap items-center justify-center md:justify-start gap-2 sm:gap-3">
                    <a href="#bang-gia" class="px-4 py-2 sm:px-6 sm:py-3 rounded-lg bg-brand-gold hover:bg-amber-500 text-brand-dark text-[11px] sm:text-sm font-extrabold shadow-lg transition">
                      Xem bảng giá cước
                    </a>
                    <a href="#dich-vu" class="px-4 py-2 sm:px-6 sm:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white text-[11px] sm:text-sm font-semibold transition">
                      Xem dịch vụ
                    </a>
                  </div>
                </div>

                <!-- Khung ảnh minh họa nằm gọn bên trong banner -->
                <div class="hidden md:flex md:col-span-5 justify-end">
                  <div class="w-full max-w-[380px] aspect-[4/3] rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl bg-brand-dark">
                    <img
                      src="https://drive.google.com/thumbnail?id=1wVJURAIBSqDqaTltm5w27VGSk_c0__Zt&sz=w1000"
                      data-fallback="https://lh3.googleusercontent.com/d/1wVJURAIBSqDqaTltm5w27VGSk_c0__Zt=w1000"
                      data-placeholder="https://placehold.co/600x450/0A2647/FFFFFF?text=Chuyen+Phong+Tro"
                      onerror="handleImgError(this)"
                      alt="Chuyển phòng trọ sinh viên giá rẻ"
                      class="w-full h-full object-cover"
                    />
                  </div>
                </div>
              </div>
            </div>
          </div>

        </div>

        <!-- Nút điều hướng trái / phải nhỏ gọn -->
        <button id="prevBannerBtn" type="button" aria-label="Banner trước"
          class="absolute left-2 sm:left-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/40 hover:bg-black/65 text-white flex items-center justify-center transition">
          <i class="fa-solid fa-chevron-left text-[11px] sm:text-sm"></i>
        </button>
        <button id="nextBannerBtn" type="button" aria-label="Banner tiếp theo"
          class="absolute right-2 sm:right-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/40 hover:bg-black/65 text-white flex items-center justify-center transition">
          <i class="fa-solid fa-chevron-right text-[11px] sm:text-sm"></i>
        </button>

        <!-- Chấm chỉ báo Slide -->
        <div class="absolute bottom-2.5 sm:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
          <button type="button" onclick="goToSlide(0)" aria-label="Xem banner 1"
            class="banner-dot w-6 h-1.5 rounded-full bg-brand-gold transition-all"></button>
          <button type="button" onclick="goToSlide(1)" aria-label="Xem banner 2"
            class="banner-dot w-2.5 h-1.5 rounded-full bg-white/50 transition-all"></button>
        </div>
      </div>
    </div>
  </section>

  <!-- ======================================================
       SECTION 2: DỊCH VỤ TAXI TẢI WIN ĐOÀN (CHUẨN FLATSOME)
       - Điện thoại: 2 cột (grid-cols-2), không tràn tên sản phẩm
       - Tên sản phẩm chữ nhỏ chuẩn Flatsome
       - Giá gạch ngang & giá ưu đãi, % giảm giá ở góc trái bên trên
       - Không gắn nhãn dán thừa trên trang chủ
  ====================================================== -->
  <section id="dich-vu" class="py-8 sm:py-10 bg-white">
    <div class="flatsome-container">

      <!-- Tiêu đề chuẩn Flatsome -->
      <div class="flatsome-section-title">
        <h2 class="text-[15px] sm:text-lg lg:text-xl">Dịch Vụ Vận Chuyển Win Đoàn</h2>
      </div>

      <!-- Bộ lọc danh mục gọn gàng -->
      <div class="flex flex-wrap items-center justify-center gap-1.5 sm:gap-2 mb-6">
        <button type="button" onclick="filterServicesByCat('all', this)"
          class="svc-filter-btn px-3 py-1.5 rounded-full text-[11.5px] sm:text-[12.5px] font-semibold bg-brand-dark text-white transition">
          Tất cả dịch vụ
        </button>
        <button type="button" onclick="filterServicesByCat('xe-tai', this)"
          class="svc-filter-btn px-3 py-1.5 rounded-full text-[11.5px] sm:text-[12.5px] font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition">
          Thuê xe tải
        </button>
        <button type="button" onclick="filterServicesByCat('chuyen-tro', this)"
          class="svc-filter-btn px-3 py-1.5 rounded-full text-[11.5px] sm:text-[12.5px] font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition">
          Chuyển trọ &amp; Nhà
        </button>
        <button type="button" onclick="filterServicesByCat('boc-xep', this)"
          class="svc-filter-btn px-3 py-1.5 rounded-full text-[11.5px] sm:text-[12.5px] font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition">
          Văn phòng &amp; Bốc xếp
        </button>
      </div>

      <!-- Lưới sản phẩm/dịch vụ: 2 cột mobile, 3 cột tablet, 4 cột desktop -->
      <div id="servicesGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-3 sm:gap-4 lg:gap-5">
        <!-- Render động bằng JavaScript để đồng bộ với Tìm kiếm & Giỏ hàng -->
      </div>
    </div>
  </section>

  <!-- ======================================================
       SECTION 3: BẢNG GIÁ CHI TIẾT (CHUẨN UX TABS FLATSOME)
       1. Bảng giá thuê xe theo tải trọng (500kg, 1 tấn, 1.5 tấn, 2 tấn...)
       2. Bảng giá gói chuyển trọ trọn gói
       3. Phụ phí (phí chờ, phí đi tỉnh, phí bưng bê lên lầu)
  ====================================================== -->
  <section id="bang-gia" class="py-8 sm:py-10 bg-brand-light border-y border-slate-200/80">
    <div class="flatsome-container">
      <div class="flatsome-section-title">
        <h2 class="text-[15px] sm:text-lg lg:text-xl">Bảng Giá Taxi Tải Đà Nẵng</h2>
      </div>

      <!-- Tabs chuyển đổi bảng giá -->
      <div class="flex flex-wrap items-center justify-center gap-2 mb-6">
        <button id="btn-tab-tai-trong" type="button" onclick="switchPriceTab('tab-tai-trong')"
          class="price-tab-btn px-3.5 py-2 rounded-lg text-[12px] sm:text-[13px] font-semibold bg-brand-primary text-white shadow-sm transition">
          Giá xe theo tải trọng
        </button>
        <button id="btn-tab-chuyen-tro" type="button" onclick="switchPriceTab('tab-chuyen-tro')"
          class="price-tab-btn px-3.5 py-2 rounded-lg text-[12px] sm:text-[13px] font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-primary transition">
          Gói chuyển trọ trọn gói
        </button>
        <button id="btn-tab-phu-phi" type="button" onclick="switchPriceTab('tab-phu-phi')"
          class="price-tab-btn px-3.5 py-2 rounded-lg text-[12px] sm:text-[13px] font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-primary transition">
          Phụ phí vận chuyển
        </button>
      </div>

      <!-- TAB 1: Bảng giá thuê xe theo tải trọng -->
      <div id="tab-tai-trong" class="price-tab-panel bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden">
        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse min-w-[540px]">
            <thead>
              <tr class="bg-brand-dark text-white text-[12px] sm:text-[13px]">
                <th class="py-3 px-4 font-semibold">Loại xe / Tải trọng</th>
                <th class="py-3 px-4 font-semibold">Kích thước thùng (D×R×C)</th>
                <th class="py-3 px-4 font-semibold">Giá mở cửa (4km đầu)</th>
                <th class="py-3 px-4 font-semibold">Từ km thứ 5 – 20</th>
                <th class="py-3 px-4 font-semibold">Trên 20km</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-slate-200 text-[12.5px] sm:text-[13.5px]">
              <tr class="hover:bg-slate-50">
                <td class="py-3 px-4 font-bold text-brand-dark">Xe tải 500kg (Thùng kín / Mui bạt)</td>
                <td class="py-3 px-4 text-slate-600">2.0m × 1.3m × 1.3m</td>
                <td class="py-3 px-4 font-bold text-brand-accent">180.000đ</td>
                <td class="py-3 px-4">12.000đ / km</td>
                <td class="py-3 px-4">10.000đ / km</td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-3 px-4 font-bold text-brand-dark">Xe tải 1 tấn</td>
                <td class="py-3 px-4 text-slate-600">3.0m × 1.6m × 1.6m</td>
                <td class="py-3 px-4 font-bold text-brand-accent">250.000đ</td>
                <td class="py-3 px-4">14.000đ / km</td>
                <td class="py-3 px-4">11.000đ / km</td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-3 px-4 font-bold text-brand-dark">Xe tải 1.5 tấn</td>
                <td class="py-3 px-4 text-slate-600">3.5m × 1.7m × 1.7m</td>
                <td class="py-3 px-4 font-bold text-brand-accent">320.000đ</td>
                <td class="py-3 px-4">16.000đ / km</td>
                <td class="py-3 px-4">13.000đ / km</td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-3 px-4 font-bold text-brand-dark">Xe tải 2 tấn – 2.5 tấn</td>
                <td class="py-3 px-4 text-slate-600">4.3m × 1.8m × 1.8m</td>
                <td class="py-3 px-4 font-bold text-brand-accent">420.000đ</td>
                <td class="py-3 px-4">18.000đ / km</td>
                <td class="py-3 px-4">15.000đ / km</td>
              </tr>
            </tbody>
          </table>
        </div>
        <div class="px-4 py-3 bg-slate-50 border-t border-slate-200 text-[12px] text-slate-600 flex flex-wrap items-center justify-between gap-2">
          <span>* Giá đã bao gồm tài xế hỗ trợ sắp xếp hàng trên thùng xe. Gọi <strong>0916.157.707</strong> để chốt giá chính xác theo cung đường.</span>
          <a href="#bao-gia-nhanh" class="text-brand-primary font-semibold hover:underline">Đặt xe ngay &rarr;</a>
        </div>
      </div>

      <!-- TAB 2: Bảng giá gói chuyển trọ trọn gói -->
      <div id="tab-chuyen-tro" class="price-tab-panel hidden bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden">
        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse min-w-[540px]">
            <thead>
              <tr class="bg-brand-dark text-white text-[12px] sm:text-[13px]">
                <th class="py-3 px-4 font-semibold">Gói dịch vụ trọn gói</th>
                <th class="py-3 px-4 font-semibold">Phù hợp với</th>
                <th class="py-3 px-4 font-semibold">Bao gồm</th>
                <th class="py-3 px-4 font-semibold">Giá tham khảo</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-slate-200 text-[12.5px] sm:text-[13.5px]">
              <tr class="hover:bg-slate-50">
                <td class="py-3 px-4 font-bold text-brand-dark">Chuyển trọ sinh viên (Giá rẻ)</td>
                <td class="py-3 px-4 text-slate-600">Phòng 10–15m², đồ cá nhân ít</td>
                <td class="py-3 px-4 text-slate-600">Xe tải 500kg + Tài xế phụ bưng đồ</td>
                <td class="py-3 px-4 font-bold text-brand-accent">250.000đ – 450.000đ</td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-3 px-4 font-bold text-brand-dark">Chuyển trọ trọn gói (A-Z)</td>
                <td class="py-3 px-4 text-slate-600">Phòng trọ gia đình 20–30m²</td>
                <td class="py-3 px-4 text-slate-600">Xe 1–1.5 tấn + 2 nhân viên bốc xếp, tháo lắp cơ bản</td>
                <td class="py-3 px-4 font-bold text-brand-accent">650.000đ – 1.200.000đ</td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-3 px-4 font-bold text-brand-dark">Chuyển nhà / Căn hộ chung cư</td>
                <td class="py-3 px-4 text-slate-600">Căn hộ 1–3PN, nhà nguyên căn</td>
                <td class="py-3 px-4 text-slate-600">Xe tải phù hợp + Bọc màng PE, thùng carton, tháo lắp tủ giường</td>
                <td class="py-3 px-4 font-bold text-brand-accent">1.400.000đ – 2.800.000đ</td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-3 px-4 font-bold text-brand-dark">Chuyển văn phòng nhỏ</td>
                <td class="py-3 px-4 text-slate-600">Văn phòng 5–15 nhân sự</td>
                <td class="py-3 px-4 text-slate-600">Tháo lắp bàn ghế, đóng gói hồ sơ &amp; máy tính an toàn</td>
                <td class="py-3 px-4 font-bold text-brand-accent">1.500.000đ – 3.200.000đ</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

      <!-- TAB 3: Phụ phí (phí chờ, phí đi tỉnh, phí bưng bê lên lầu) -->
      <div id="tab-phu-phi" class="price-tab-panel hidden bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden">
        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse min-w-[540px]">
            <thead>
              <tr class="bg-brand-dark text-white text-[12px] sm:text-[13px]">
                <th class="py-3 px-4 font-semibold">Loại phụ phí</th>
                <th class="py-3 px-4 font-semibold">Quy định áp dụng</th>
                <th class="py-3 px-4 font-semibold">Mức phụ phí</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-slate-200 text-[12.5px] sm:text-[13.5px]">
              <tr class="hover:bg-slate-50">
                <td class="py-3 px-4 font-bold text-brand-dark">Phí thời gian chờ</td>
                <td class="py-3 px-4 text-slate-600">Miễn phí 30 phút bốc xếp đầu tiên, tính từ phút thứ 31</td>
                <td class="py-3 px-4 font-bold text-brand-accent">60.000đ – 80.000đ / giờ</td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-3 px-4 font-bold text-brand-dark">Phí bưng bê lên lầu (Thang bộ)</td>
                <td class="py-3 px-4 text-slate-600">Áp dụng từ tầng 2 trở lên khi không có thang máy</td>
                <td class="py-3 px-4 font-bold text-brand-accent">50.000đ – 100.000đ / tầng</td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-3 px-4 font-bold text-brand-dark">Phí đi tỉnh (Quảng Nam, Huế...)</td>
                <td class="py-3 px-4 text-slate-600">Tính theo km đường dài ưu đãi, giảm đến 50% chiều về trong ngày</td>
                <td class="py-3 px-4 font-bold text-brand-accent">Từ 10.000đ / km</td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-3 px-4 font-bold text-brand-dark">Phí hẻm sâu / Tăng bo xe đẩy</td>
                <td class="py-3 px-4 text-slate-600">Hẻm nhỏ xe tải không vào được, khoảng cách trên 30m</td>
                <td class="py-3 px-4 font-bold text-brand-accent">100.000đ – 200.000đ / lần</td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-3 px-4 font-bold text-brand-dark">Tháo lắp giường, tủ, máy lạnh</td>
                <td class="py-3 px-4 text-slate-600">Theo yêu cầu thực tế của khách hàng</td>
                <td class="py-3 px-4 font-bold text-brand-accent">100.000đ – 350.000đ / món</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>
  </section>

  <!-- ======================================================
       SECTION 4: QUY TRÌNH ĐẶT XE & VẬN CHUYỂN (4 BƯỚC GỌN ĐẸP)
  ====================================================== -->
  <section id="quy-trinh" class="py-8 sm:py-10 bg-white">
    <div class="flatsome-container">
      <div class="flatsome-section-title">
        <h2 class="text-[15px] sm:text-lg lg:text-xl">Quy Trình Đặt Xe &amp; Vận Chuyển</h2>
      </div>

      <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-5">
        <div class="p-4 sm:p-5 rounded-xl bg-brand-light border border-slate-200 text-center">
          <div class="w-10 h-10 sm:w-12 sm:h-12 mx-auto mb-3 rounded-full bg-brand-primary text-white font-extrabold text-sm sm:text-base flex items-center justify-center shadow">
            01
          </div>
          <h3 class="text-[13px] sm:text-[14px] font-bold text-brand-dark mb-1.5">Tiếp Nhận Thông Tin</h3>
          <p class="text-[11.5px] sm:text-[12.5px] text-slate-600 leading-relaxed">
            Khách hàng gọi 0916.157.707 hoặc gửi Zalo/Form thông tin đồ đạc và điểm đi – đến tại Đà Nẵng.
          </p>
        </div>

        <div class="p-4 sm:p-5 rounded-xl bg-brand-light border border-slate-200 text-center">
          <div class="w-10 h-10 sm:w-12 sm:h-12 mx-auto mb-3 rounded-full bg-brand-primary text-white font-extrabold text-sm sm:text-base flex items-center justify-center shadow">
            02
          </div>
          <h3 class="text-[13px] sm:text-[14px] font-bold text-brand-dark mb-1.5">Tư Vấn &amp; Báo Giá</h3>
          <p class="text-[11.5px] sm:text-[12.5px] text-slate-600 leading-relaxed">
            Win Đoàn chọn đúng tải trọng xe phù hợp, báo giá trọn gói rõ ràng, cam kết không phát sinh.
          </p>
        </div>

        <div class="p-4 sm:p-5 rounded-xl bg-brand-light border border-slate-200 text-center">
          <div class="w-10 h-10 sm:w-12 sm:h-12 mx-auto mb-3 rounded-full bg-brand-primary text-white font-extrabold text-sm sm:text-base flex items-center justify-center shadow">
            03
          </div>
          <h3 class="text-[13px] sm:text-[14px] font-bold text-brand-dark mb-1.5">Bốc Xếp &amp; Vận Chuyển</h3>
          <p class="text-[11.5px] sm:text-[12.5px] text-slate-600 leading-relaxed">
            Xe đến đúng giờ hẹn, đội ngũ hỗ trợ đóng gói, tháo lắp nội thất và vận chuyển an toàn.
          </p>
        </div>

        <div class="p-4 sm:p-5 rounded-xl bg-brand-light border border-slate-200 text-center">
          <div class="w-10 h-10 sm:w-12 sm:h-12 mx-auto mb-3 rounded-full bg-brand-accent text-white font-extrabold text-sm sm:text-base flex items-center justify-center shadow">
            04
          </div>
          <h3 class="text-[13px] sm:text-[14px] font-bold text-brand-dark mb-1.5">Nghiệm Thu &amp; Thanh Toán</h3>
          <p class="text-[11.5px] sm:text-[12.5px] text-slate-600 leading-relaxed">
            Kiểm tra nguyên vẹn tài sản tại nơi ở mới, lắp đặt hoàn chỉnh rồi mới tiến hành thanh toán.
          </p>
        </div>
      </div>
    </div>
  </section>

  <!-- ======================================================
       SECTION 5: FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ
  ====================================================== -->
  <section id="bao-gia-nhanh" class="py-8 sm:py-10 bg-brand-dark text-white">
    <div class="flatsome-container">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-8 items-center">
        <!-- Cột giới thiệu ngắn -->
        <div class="lg:col-span-5 space-y-3">
          <p class="text-[11px] font-bold uppercase tracking-widest text-brand-gold">Hỗ trợ 24/7 tại Đà Nẵng</p>
          <h2 class="text-xl sm:text-2xl lg:text-3xl font-extrabold leading-tight">
            Đăng Ký Yêu Cầu &amp; Nhận Báo Giá Miễn Phí
          </h2>
          <p class="text-[13px] text-slate-300 leading-relaxed">
            Để lại thông tin tuyến đường và nhu cầu chuyển đồ, nhân viên điều phối <strong>Taxi Tải Win Đoàn</strong> sẽ liên hệ báo giá tốt nhất trong vòng 5 phút.
          </p>
          <ul class="space-y-2 pt-1 text-[13px] text-slate-200">
            <li class="flex items-center gap-2"><i class="fa-solid fa-circle-check text-brand-gold"></i> Phục vụ nhanh tất cả các quận tại Đà Nẵng</li>
            <li class="flex items-center gap-2"><i class="fa-solid fa-circle-check text-brand-gold"></i> Giảm giá đặc biệt cho sinh viên &amp; chuyển trọ</li>
            <li class="flex items-center gap-2"><i class="fa-solid fa-circle-check text-brand-gold"></i> Đền bù 100% nếu xảy ra hư hỏng do vận chuyển</li>
          </ul>
        </div>

        <!-- Cột Form yêu cầu -->
        <div class="lg:col-span-7 bg-white text-slate-800 rounded-xl p-5 sm:p-6 shadow-xl">
          <form id="quoteForm" class="space-y-3.5">
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
              <div>
                <label for="qName" class="block text-[12px] font-semibold text-slate-700 mb-1">Họ và tên *</label>
                <input id="qName" type="text" required placeholder="Nguyễn Văn A"
                  class="w-full h-10 px-3 text-[13px] border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary" />
              </div>
              <div>
                <label for="qPhone" class="block text-[12px] font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                <input id="qPhone" type="tel" required placeholder="0916.xxx.xxx"
                  class="w-full h-10 px-3 text-[13px] border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary" />
              </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
              <div>
                <label for="qService" class="block text-[12px] font-semibold text-slate-700 mb-1">Chọn dịch vụ</label>
                <select id="qService"
                  class="w-full h-10 px-3 text-[13px] border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-brand-primary">
                  <option value="Thuê xe tải chở đồ">Thuê xe tải chở đồ</option>
                  <option value="Chuyển trọ trọn gói (A-Z)">Chuyển trọ trọn gói (A-Z)</option>
                  <option value="Chuyển phòng trọ sinh viên (Giá rẻ)">Chuyển phòng trọ sinh viên (Giá rẻ)</option>
                  <option value="Chuyển nhà / Căn hộ chung cư">Chuyển nhà / Căn hộ chung cư</option>
                  <option value="Chuyển văn phòng nhỏ">Chuyển văn phòng nhỏ</option>
                  <option value="Dịch vụ bốc xếp / Tháo lắp nội thất">Dịch vụ bốc xếp / Tháo lắp nội thất</option>
                </select>
              </div>
              <div>
                <label for="qTruck" class="block text-[12px] font-semibold text-slate-700 mb-1">Loại xe dự kiến</label>
                <select id="qTruck"
                  class="w-full h-10 px-3 text-[13px] border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-brand-primary">
                  <option value="Xe tải 500kg">Xe tải 500kg (Từ 180k)</option>
                  <option value="Xe tải 1 tấn">Xe tải 1 tấn (Từ 250k)</option>
                  <option value="Xe tải 1.5 tấn">Xe tải 1.5 tấn (Từ 320k)</option>
                  <option value="Xe tải 2 tấn">Xe tải 2 tấn (Từ 420k)</option>
                  <option value="Cần tư vấn loại xe">Chưa rõ - Cần tư vấn</option>
                </select>
              </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
              <div>
                <label for="qFrom" class="block text-[12px] font-semibold text-slate-700 mb-1">Điểm đi (Đà Nẵng)</label>
                <input id="qFrom" type="text" placeholder="VD: Hòa Khánh, Liên Chiểu..."
                  class="w-full h-10 px-3 text-[13px] border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary" />
              </div>
              <div>
                <label for="qTo" class="block text-[12px] font-semibold text-slate-700 mb-1">Điểm đến</label>
                <input id="qTo" type="text" placeholder="VD: Hải Châu / Sơn Trà..."
                  class="w-full h-10 px-3 text-[13px] border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary" />
              </div>
            </div>

            <div>
              <label for="qNote" class="block text-[12px] font-semibold text-slate-700 mb-1">Ghi chú đồ đạc / Thời gian chuyển</label>
              <textarea id="qNote" rows="2" placeholder="VD: Có 1 tủ lạnh, 1 máy giặt, 5 thùng đồ, tầng 2 có thang bộ..."
                class="w-full p-3 text-[13px] border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary"></textarea>
            </div>

            <button type="submit"
              class="w-full h-11 rounded-lg bg-brand-accent hover:bg-orange-600 text-white font-bold text-[13.5px] uppercase tracking-wide shadow transition">
              Gửi yêu cầu báo giá ngay
            </button>
          </form>
        </div>
      </div>
    </div>
  </section>

  <!-- ======================================================
       SECTION 6: DANH MỤC CÁC BÀI VIẾT / TIN TỨC TRANG CHỦ
       Sử dụng đúng 3 ảnh Google Drive bạn cung cấp
  ====================================================== -->
  <section id="tin-tuc" class="py-8 sm:py-10 bg-white">
    <div class="flatsome-container">
      <div class="flatsome-section-title">
        <h2 class="text-[15px] sm:text-lg lg:text-xl">Tin Tức &amp; Kinh Nghiệm Vận Chuyển</h2>
      </div>

      <!-- Danh mục bài viết gọn gàng -->
      <div class="flex flex-wrap items-center justify-center gap-1.5 sm:gap-2 mb-6">
        <button type="button" onclick="filterPosts('all', this)"
          class="post-filter-btn px-3 py-1.5 rounded-full text-[11.5px] sm:text-[12px] font-semibold bg-brand-dark text-white transition">
          Tất cả bài viết
        </button>
        <button type="button" onclick="filterPosts('kinh-nghiem', this)"
          class="post-filter-btn px-3 py-1.5 rounded-full text-[11.5px] sm:text-[12px] font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition">
          Kinh nghiệm chuyển trọ
        </button>
        <button type="button" onclick="filterPosts('meo-thue-xe', this)"
          class="post-filter-btn px-3 py-1.5 rounded-full text-[11.5px] sm:text-[12px] font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition">
          Mẹo thuê xe tải
        </button>
        <button type="button" onclick="filterPosts('tin-win-doan', this)"
          class="post-filter-btn px-3 py-1.5 rounded-full text-[11.5px] sm:text-[12px] font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition">
          Hoạt động Win Đoàn
        </button>
      </div>

      <!-- Lưới bài viết -->
      <div id="postsGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4 sm:gap-5">
        <!-- Render động từ mảng bài viết -->
      </div>
    </div>
  </section>

  <!-- ======================================================
       SECTION 7: LIÊN HỆ - BẢN ĐỒ GOOGLE MAPS & FANPAGE FACEBOOK TRANG CHỦ
  ====================================================== -->
  <section id="lien-he" class="py-8 sm:py-10 bg-brand-light border-t border-slate-200">
    <div class="flatsome-container">
      <div class="flatsome-section-title">
        <h2 class="text-[15px] sm:text-lg lg:text-xl">Bản Đồ &amp; Fanpage Taxi Tải Win Đoàn</h2>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-stretch">

        <!-- Cột 1: Bản đồ Google Maps Đà Nẵng -->
        <div class="lg:col-span-7 bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
          <div class="px-4 py-3 border-b border-slate-100 flex items-center justify-between gap-2">
            <div class="flex items-center gap-2 min-w-0">
              <i class="fa-solid fa-location-dot text-brand-accent"></i>
              <h3 class="text-[13px] sm:text-[14px] font-bold text-brand-dark truncate">Vị Trí Hoạt Động: Đà Nẵng</h3>
            </div>
            <a href="https://maps.google.com/?q=Da+Nang,Vietnam" target="_blank" rel="noopener noreferrer"
              class="text-[11.5px] font-semibold text-brand-primary hover:underline whitespace-nowrap">
              Mở Google Maps &rarr;
            </a>
          </div>
          <div class="w-full flex-1 min-h-[280px] sm:min-h-[340px] bg-slate-100">
            <iframe
              title="Bản đồ Taxi Tải Win Đoàn tại Đà Nẵng"
              src="https://www.google.com/maps?q=%C4%90%C3%A0%20N%E1%BA%B5ng,%20Vi%E1%BB%87t%20Nam&output=embed"
              class="w-full h-full min-h-[280px] sm:min-h-[340px] border-0"
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade">
            </iframe>
          </div>
        </div>

        <!-- Cột 2: Fanpage Facebook ngoài trang chủ -->
        <div class="lg:col-span-5 bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
          <div class="px-4 py-3 border-b border-slate-100 flex items-center justify-between gap-2">
            <div class="flex items-center gap-2 min-w-0">
              <i class="fa-brands fa-facebook text-[#1877F2] text-base"></i>
              <h3 class="text-[13px] sm:text-[14px] font-bold text-brand-dark truncate">Fanpage Chính Thức</h3>
            </div>
            <a href="https://www.facebook.com/profile.php?id=61590587132042" target="_blank" rel="noopener noreferrer"
              class="text-[11.5px] font-semibold text-[#1877F2] hover:underline whitespace-nowrap">
              Theo dõi &rarr;
            </a>
          </div>

          <!-- Thẻ thông tin Fanpage rõ ràng + nhúng Facebook Page Plugin -->
          <div class="p-4 flex-1 flex flex-col justify-between gap-3">
            <div class="flex items-center gap-3 p-3 rounded-xl bg-slate-50 border border-slate-200">
              <img
                src="https://drive.google.com/thumbnail?id=11r6ds6LhVeXomuHB5bTdk1xeQ_1o8fnJ&sz=w300"
                data-fallback="https://lh3.googleusercontent.com/d/11r6ds6LhVeXomuHB5bTdk1xeQ_1o8fnJ=w300"
                data-placeholder="https://placehold.co/100x100/0A2647/FFFFFF?text=WD"
                onerror="handleImgError(this)"
                alt="Avatar Fanpage Taxi Tải Win Đoàn"
                class="w-14 h-14 rounded-full object-contain bg-white border border-slate-200 p-1 shrink-0"
              />
              <div class="min-w-0 flex-1">
                <h4 class="text-[14px] font-bold text-brand-dark truncate">Taxi Tải Win Đoàn - Đà Nẵng</h4>
                <p class="text-[12px] text-slate-500 mt-0.5">Vận tải • Chuyển trọ • Chuyển nhà trọn gói</p>
                <p class="text-[12px] text-brand-accent font-semibold mt-0.5">Hotline: 0916.157.707</p>
              </div>
            </div>

            <!-- Facebook Page Plugin chính thức -->
            <div class="w-full rounded-lg overflow-hidden border border-slate-200 bg-slate-50 min-h-[160px] flex items-center justify-center">
              <iframe
                title="Fanpage Facebook Taxi Tải Win Đoàn"
                src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fprofile.php%3Fid%3D61590587132042&tabs=&width=380&height=155&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                width="380"
                height="155"
                style="border:none;overflow:hidden;width:100%;max-width:100%;"
                scrolling="no"
                frameborder="0"
                allowfullscreen="true"
                allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share">
              </iframe>
            </div>

            <div class="grid grid-cols-2 gap-2.5">
              <a href="https://www.facebook.com/profile.php?id=61590587132042" target="_blank" rel="noopener noreferrer"
                class="flex items-center justify-center gap-2 py-2.5 px-3 rounded-lg bg-[#1877F2] hover:bg-blue-700 text-white text-[12px] font-bold transition">
                <i class="fa-brands fa-facebook-f"></i>
                <span>Vào Fanpage</span>
              </a>
              <a href="https://zalo.me/0916157707" target="_blank" rel="noopener noreferrer"
                class="flex items-center justify-center gap-2 py-2.5 px-3 rounded-lg bg-[#0068FF] hover:bg-blue-600 text-white text-[12px] font-bold transition">
                <i class="fa-solid fa-comment-dots"></i>
                <span>Nhắn Zalo</span>
              </a>
            </div>
          </div>
        </div>

      </div>
    </div>
  </section>

  <!-- ======================================================
       FOOTER CHUẨN FLATSOME (GỌN ĐẸP, ĐẦY ĐỦ THÔNG TIN)
  ====================================================== -->
  <footer class="bg-brand-dark text-slate-300 pt-9 pb-6">
    <div class="flatsome-container">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 pb-7 border-b border-white/10">

        <!-- Cột 1: Thông tin thương hiệu -->
        <div>
          <div class="flex items-center gap-2.5 mb-3">
            <img
              src="https://drive.google.com/thumbnail?id=11r6ds6LhVeXomuHB5bTdk1xeQ_1o8fnJ&sz=w300"
              data-fallback="https://lh3.googleusercontent.com/d/11r6ds6LhVeXomuHB5bTdk1xeQ_1o8fnJ=w300"
              data-placeholder="https://placehold.co/120x48/FFFFFF/0A2647?text=WIN+DOAN"
              onerror="handleImgError(this)"
              alt="Logo Taxi Tải Win Đoàn"
              class="h-10 w-auto bg-white rounded px-1.5 py-0.5 object-contain"
            />
            <span class="text-white font-extrabold text-[14px] uppercase">Taxi Tải Win Đoàn</span>
          </div>
          <p class="text-[12.5px] leading-relaxed text-slate-300">
            Đơn vị cung cấp dịch vụ xe tải chở hàng, chuyển phòng trọ sinh viên, chuyển nhà và văn phòng trọn gói uy tín hàng đầu tại Đà Nẵng.
          </p>
        </div>

        <!-- Cột 2: Thông tin liên hệ -->
        <div>
          <h4 class="text-white font-bold text-[13px] uppercase mb-3 tracking-wide">Thông Tin Liên Hệ</h4>
          <ul class="space-y-2 text-[12.5px]">
            <li class="flex items-start gap-2">
              <i class="fa-solid fa-location-dot text-brand-gold mt-1"></i>
              <span>Địa chỉ: Đà Nẵng (Phục vụ 24/7 các quận nội thành &amp; đi tỉnh)</span>
            </li>
            <li class="flex items-center gap-2">
              <i class="fa-solid fa-phone text-brand-gold"></i>
              <a href="tel:0916157707" class="hover:text-white font-semibold">0916.157.707</a>
            </li>
            <li class="flex items-center gap-2">
              <i class="fa-solid fa-globe text-brand-gold"></i>
              <span>taxitaiwindoan.com</span>
            </li>
          </ul>
        </div>

        <!-- Cột 3: Dịch vụ chính -->
        <div>
          <h4 class="text-white font-bold text-[13px] uppercase mb-3 tracking-wide">Dịch Vụ Nổi Bật</h4>
          <ul class="space-y-1.5 text-[12.5px]">
            <li><a href="#dich-vu" onclick="filterServicesById('thue-xe-tai')" class="hover:text-brand-gold transition">Thuê xe tải chở đồ</a></li>
            <li><a href="#dich-vu" onclick="filterServicesById('chuyen-tro-tron-goi')" class="hover:text-brand-gold transition">Chuyển trọ trọn gói (A-Z)</a></li>
            <li><a href="#dich-vu" onclick="filterServicesById('chuyen-tro-sinh-vien')" class="hover:text-brand-gold transition">Chuyển phòng trọ sinh viên</a></li>
            <li><a href="#dich-vu" onclick="filterServicesById('chuyen-nha-chung-cu')" class="hover:text-brand-gold transition">Chuyển nhà / Căn hộ chung cư</a></li>
            <li><a href="#dich-vu" onclick="filterServicesById('boc-xep-thao-lap')" class="hover:text-brand-gold transition">Bốc xếp &amp; Tháo lắp nội thất</a></li>
          </ul>
        </div>

        <!-- Cột 4: Hỗ trợ nhanh -->
        <div>
          <h4 class="text-white font-bold text-[13px] uppercase mb-3 tracking-wide">Hỗ Trợ Khách Hàng</h4>
          <ul class="space-y-1.5 text-[12.5px]">
            <li><a href="#bang-gia" onclick="switchPriceTab('tab-tai-trong')" class="hover:text-brand-gold transition">Bảng giá xe theo tải trọng</a></li>
            <li><a href="#bang-gia" onclick="switchPriceTab('tab-chuyen-tro')" class="hover:text-brand-gold transition">Bảng giá chuyển trọ trọn gói</a></li>
            <li><a href="#bang-gia" onclick="switchPriceTab('tab-phu-phi')" class="hover:text-brand-gold transition">Quy định phụ phí vận chuyển</a></li>
            <li><a href="#quy-trinh" class="hover:text-brand-gold transition">Quy trình đặt xe nhanh</a></li>
          </ul>
        </div>

      </div>

      <div class="pt-4 text-center text-[12px] text-slate-400">
        &copy; 2026 Taxi Tải Win Đoàn (taxitaiwindoan.com) – Đà Nẵng. Thiết kế tối ưu giao diện Flatsome.
      </div>
    </div>
  </footer>

  <!-- ======================================================
       CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE
       Tương thích mượt trên cả máy tính và điện thoại
  ====================================================== -->
  <div class="floating-contact">
    <!-- Zalo -->
    <a href="https://zalo.me/0916157707" target="_blank" rel="noopener noreferrer" aria-label="Chat Zalo 0916.157.707"
      class="group flex items-center gap-2 bg-[#0068FF] hover:bg-blue-600 text-white rounded-full p-2.5 sm:px-3.5 sm:py-2.5 shadow-lg transition">
      <span class="w-6 h-6 rounded-full bg-white text-[#0068FF] font-extrabold text-[11px] flex items-center justify-center shrink-0">
        Zalo
      </span>
      <span class="hidden md:inline text-[12px] font-bold pr-1 whitespace-nowrap">Chat Zalo</span>
    </a>

    <!-- Facebook -->
    <a href="https://www.facebook.com/profile.php?id=61590587132042" target="_blank" rel="noopener noreferrer" aria-label="Fanpage Facebook Taxi Tải Win Đoàn"
      class="group flex items-center gap-2 bg-[#1877F2] hover:bg-blue-700 text-white rounded-full p-2.5 sm:px-3.5 sm:py-2.5 shadow-lg transition">
      <span class="w-6 h-6 rounded-full bg-white text-[#1877F2] flex items-center justify-center shrink-0">
        <i class="fa-brands fa-facebook-f text-xs"></i>
      </span>
      <span class="hidden md:inline text-[12px] font-bold pr-1 whitespace-nowrap">Facebook</span>
    </a>

    <!-- Hotline -->
    <a href="tel:0916157707" aria-label="Gọi Hotline 0916.157.707"
      class="pulse-hotline flex items-center gap-2 bg-brand-accent hover:bg-orange-600 text-white rounded-full p-2.5 sm:px-3.5 sm:py-2.5 shadow-lg transition">
      <span class="w-6 h-6 rounded-full bg-white text-brand-accent flex items-center justify-center shrink-0">
        <i class="fa-solid fa-phone-volume text-xs"></i>
      </span>
      <span class="hidden md:inline text-[12px] font-bold pr-1 whitespace-nowrap">0916.157.707</span>
    </a>
  </div>

  <!-- ======================================================
       FLATSOME SLIDE-OUT CART DRAWER (GIỎ HÀNG DỊCH VỤ)
  ====================================================== -->
  <div id="cartBackdrop" class="hidden fixed inset-0 bg-slate-900/50 z-50"></div>
  <aside id="cartDrawer"
    class="fixed top-0 right-0 bottom-0 w-[320px] max-w-[90vw] bg-white z-50 shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col">
    <div class="flex items-center justify-between px-4 py-3 bg-brand-dark text-white">
      <h3 class="text-[13.5px] font-bold uppercase tracking-wide">Giỏ Dịch Vụ Đã Chọn</h3>
      <button id="closeCartBtn" type="button" aria-label="Đóng giỏ hàng" class="w-8 h-8 rounded-lg hover:bg-white/10 flex items-center justify-center">
        <i class="fa-solid fa-xmark"></i>
      </button>
    </div>

    <div id="cartItemsList" class="flex-1 overflow-y-auto p-4 space-y-3">
      <!-- Render giỏ hàng -->
    </div>

    <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
      <div class="flex items-center justify-between text-[13.5px]">
        <span class="font-medium text-slate-600">Tạm tính:</span>
        <span id="cartTotalText" class="font-extrabold text-brand-accent text-base">0đ</span>
      </div>
      <button id="checkoutCartBtn" type="button"
        class="w-full py-2.5 rounded-lg bg-brand-accent hover:bg-orange-600 text-white font-bold text-[13px] uppercase transition">
        Gửi yêu cầu đặt dịch vụ
      </button>
    </div>
  </aside>

  <!-- ======================================================
       MODAL CHI TIẾT DỊCH VỤ / BÀI VIẾT / THÔNG BÁO (KHÔNG DÙNG ALERT)
  ====================================================== -->
  <div id="infoModal" class="hidden fixed inset-0 z-50 bg-slate-900/60 flex items-center justify-center p-3 sm:p-5">
    <div class="bg-white rounded-xl max-w-lg w-full max-h-[88vh] overflow-y-auto shadow-2xl">
      <div class="flex items-center justify-between px-4 py-3 border-b border-slate-200 sticky top-0 bg-white">
        <h3 id="modalTitle" class="text-[14px] sm:text-[15px] font-bold text-brand-dark pr-2">Chi tiết</h3>
        <button id="closeInfoModal" type="button" aria-label="Đóng hộp thoại" class="w-8 h-8 rounded-lg hover:bg-slate-100 flex items-center justify-center text-slate-600">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <div id="modalBody" class="p-4 sm:p-5 text-[13px] text-slate-700 leading-relaxed"></div>
    </div>
  </div>

  <!-- TOAST THÔNG BÁO GỌN NHẸ -->
  <div id="toastBox"
    class="fixed bottom-5 left-1/2 -translate-x-1/2 z-[80] hidden px-4 py-2.5 rounded-lg bg-brand-dark text-white text-[12.5px] font-medium shadow-xl max-w-[90vw] text-center">
  </div>

  <!-- ======================================================
       JAVASCRIPT: SLIDER 3 GIÂY, DỊCH VỤ FLATSOME, BẢNG GIÁ,
       GIỎ HÀNG, TÌM KIẾM, BÀI VIẾT & FORM BÁO GIÁ
  ====================================================== -->
  <script>
    // 1. Xử lý dự phòng tải ảnh Google Drive an toàn (Thumbnail -> lh3 -> Placeholder)
    function handleImgError(img) {
      try {
        const step = img.getAttribute('data-err-step') || '0';
        if (step === '0' && img.dataset.fallback) {
          img.setAttribute('data-err-step', '1');
          img.src = img.dataset.fallback;
        } else if (step !== '2' && img.dataset.placeholder) {
          img.setAttribute('data-err-step', '2');
          img.src = img.dataset.placeholder;
        }
      } catch (e) {
        // Giữ nguyên ảnh an toàn
      }
    }

    // 2. Dữ liệu Dịch vụ (đúng 6 ảnh & tên danh mục thực tế + 2 gói xe tải phổ biến cho lưới 4 cột cân đối)
    const servicesData = [
      {
        id: 'thue-xe-tai',
        cat: 'xe-tai',
        catLabel: 'Thuê xe tải',
        name: 'Thuê xe tải chở đồ Đà Nẵng (500kg – 2 tấn)',
        oldPrice: 220000,
        price: 180000,
        discount: 18,
        unit: '/chuyến',
        driveId: '1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I',
        desc: 'Cho thuê xe tải thùng kín, mui bạt đời mới tải trọng 500kg, 1 tấn, 1.5 tấn, 2 tấn chở hàng nội thành Đà Nẵng và đi tỉnh. Tài xế thông thạo đường phố, có mặt nhanh sau 15 phút.'
      },
      {
        id: 'chuyen-tro-tron-goi',
        cat: 'chuyen-tro',
        catLabel: 'Chuyển trọ A-Z',
        name: 'Chuyển trọ trọn gói (A-Z) tại Đà Nẵng',
        oldPrice: 780000,
        price: 650000,
        discount: 17,
        unit: '/gói',
        driveId: '1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0',
        desc: 'Dịch vụ chuyển phòng trọ trọn gói từ A-Z: cung cấp thùng carton, bọc chống sốc tủ lạnh/máy giặt, tháo lắp giường tủ và sắp xếp gọn gàng tại phòng mới.'
      },
      {
        id: 'chuyen-tro-sinh-vien',
        cat: 'chuyen-tro',
        catLabel: 'Ưu đãi sinh viên',
        name: 'Chuyển phòng trọ sinh viên (Giá rẻ)',
        oldPrice: 320000,
        price: 250000,
        discount: 22,
        unit: '/chuyến',
        driveId: '1wVJURAIBSqDqaTltm5w27VGSk_c0__Zt',
        desc: 'Gói chuyển phòng trọ siêu tiết kiệm dành riêng cho sinh viên các trường đại học, cao đẳng tại Đà Nẵng. Hỗ trợ bưng bê nhanh gọn, không thu thêm phụ phí bất hợp lý.'
      },
      {
        id: 'chuyen-nha-chung-cu',
        cat: 'chuyen-tro',
        catLabel: 'Chuyển nhà',
        name: 'Chuyển nhà / Căn hộ chung cư trọn gói',
        oldPrice: 1750000,
        price: 1400000,
        discount: 20,
        unit: '/gói',
        driveId: '1hvF4nn-FpxdWRdYVaqrwEmZa6ZKeLY3n',
        desc: 'Chuyển nhà nguyên căn và căn hộ chung cư chuyên nghiệp tại Đà Nẵng. Quy trình đóng gói cẩn thận đồ dễ vỡ, nội thất gỗ, điện tử và đảm bảo đúng quy định ban quản lý tòa nhà.'
      },
      {
        id: 'chuyen-van-phong',
        cat: 'boc-xep',
        catLabel: 'Văn phòng',
        name: 'Chuyển văn phòng nhỏ trọn gói Đà Nẵng',
        oldPrice: 1800000,
        price: 1500000,
        discount: 17,
        unit: '/gói',
        driveId: '14bYOmXe7wOl4GHeUJvYHZzbIewwdfkeN',
        desc: 'Di dời bàn ghế làm việc, hồ sơ tài liệu, máy tính, máy in nhanh chóng vào cuối tuần hoặc ngoài giờ hành chính để không gián đoạn hoạt động doanh nghiệp.'
      },
      {
        id: 'boc-xep-thao-lap',
        cat: 'boc-xep',
        catLabel: 'Bốc xếp & Nội thất',
        name: 'Dịch vụ bốc xếp / Tháo lắp nội thất',
        oldPrice: 350000,
        price: 290000,
        discount: 17,
        unit: '/nhân sự',
        driveId: '1WmhFO-N9owwlmwGlJu7yyVgqdJyw8k3D',
        desc: 'Đội ngũ bốc xếp khỏe mạnh, giàu kinh nghiệm tháo lắp giường gỗ, tủ quần áo, bàn làm việc, kệ tivi và bưng bê hàng nặng lên tầng cao an toàn.'
      },
      {
        id: 'xe-tai-1-tan',
        cat: 'xe-tai',
        catLabel: 'Xe theo tải trọng',
        name: 'Thuê xe tải 1 tấn chở hàng nội thành',
        oldPrice: 300000,
        price: 250000,
        discount: 17,
        unit: '/4km đầu',
        driveId: '1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I',
        desc: 'Xe tải 1 tấn thùng rộng 3m phù hợp chở nội thất gia đình, hàng hóa kinh doanh, đồ chuyển trọ nhiều vật dụng cồng kềnh trong nội thành Đà Nẵng.'
      },
      {
        id: 'xe-tai-15-tan',
        cat: 'xe-tai',
        catLabel: 'Xe theo tải trọng',
        name: 'Thuê xe tải 1.5 tấn – 2 tấn đi tỉnh',
        oldPrice: 400000,
        price: 320000,
        discount: 20,
        unit: '/4km đầu',
        driveId: '1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0',
        desc: 'Chuyên tuyến Đà Nẵng – Quảng Nam – Hội An – Tam Kỳ – Huế và các tỉnh miền Trung với cước phí siêu ưu đãi, hỗ trợ giảm giá chuyến khứ hồi trong ngày.'
      }
    ];

    // 3. Dữ liệu Tin tức / Bài viết (đúng 3 ảnh Google Drive bạn gửi)
    const postsData = [
      {
        id: 'post-1',
        cat: 'kinh-nghiem',
        catLabel: 'Kinh nghiệm chuyển trọ',
        date: '15/12/2026',
        title: 'Kinh Nghiệm Chuyển Phòng Trọ Sinh Viên Đà Nẵng Tiết Kiệm Nhất',
        excerpt: 'Hướng dẫn phân loại đồ đạc, tận dụng thùng carton và cách chọn khung giờ thuê xe tải nhỏ để tiết kiệm đến 30% chi phí chuyển trọ.',
        driveId: '1jYpAHLvOQwCXmjZDAGpvbT0TvMxIvr76',
        content: 'Để chuyển phòng trọ nhanh gọn và tiết kiệm tại Đà Nẵng, bạn nên phân loại quần áo, sách vở vào các thùng carton vừa tay trước 1 ngày. Các vật dụng dễ vỡ như bát đĩa cần lót giấy báo cẩn thận. Khi đặt xe tải Win Đoàn (0916.157.707), hãy báo trước số lượng đồ đạc lớn như tủ lạnh, máy giặt để điều phối chọn đúng xe 500kg hoặc 1 tấn, tránh phát sinh thêm chuyến.'
      },
      {
        id: 'post-2',
        cat: 'meo-thue-xe',
        catLabel: 'Mẹo thuê xe tải',
        date: '20/12/2026',
        title: 'Cách Chọn Tải Trọng Xe Tải 500kg, 1 Tấn Hay 1.5 Tấn Khi Chuyển Nhà',
        excerpt: 'Chọn đúng kích thước thùng xe giúp đồ đạc xếp gọn trong 1 chuyến duy nhất, đảm bảo an toàn nội thất và tối ưu ngân sách.',
        driveId: '1ZxESJj2puuNI7S6QaaI9rb2q1Pep5d_0',
        content: 'Phòng trọ sinh viên ít đồ nên chọn xe tải 500kg (thùng dài 2m) dễ vào hẻm nhỏ Đà Nẵng. Phòng trọ gia đình có thêm tủ lạnh, máy giặt và giường nhỏ nên dùng xe 1 tấn (thùng 3m). Đối với căn hộ chung cư hoặc nhà nguyên căn nhiều nội thất gỗ, xe tải 1.5 tấn đến 2 tấn sẽ giúp chở trọn bộ đồ đạc chỉ trong một chuyến duy nhất.'
      },
      {
        id: 'post-3',
        cat: 'tin-win-doan',
        catLabel: 'Hoạt động Win Đoàn',
        date: '26/12/2026',
        title: 'Lưu Ý Khi Tháo Lắp Nội Thất & Bốc Xếp Đồ Điện Tử Tại Chung Cư',
        excerpt: 'Đóng gói đúng kỹ thuật tủ lạnh, máy giặt, tivi và đánh dấu ốc vít tủ gỗ giúp quá trình lắp đặt ở nhà mới nhanh và bền đẹp.',
        driveId: '1ZE7jS4g09LBQeNh3lzlClqg_kW9xxaHt',
        content: 'Trước khi vận chuyển tủ lạnh 2-3 giờ, bạn nên rút nguồn điện và xả sạch nước đọng. Khi tháo giường tủ gỗ công nghiệp, đội ngũ kỹ thuật Taxi Tải Win Đoàn luôn đánh số từng tấm ván, gom ốc vít vào túi zip riêng và bọc màng PE chống trầy xước toàn bộ bề mặt gỗ trước khi đưa vào thang máy chung cư.'
      }
    ];

    // Định dạng tiền tệ VNĐ
    function formatVND(num) {
      return Number(num).toLocaleString('vi-VN') + 'đ';
    }

    // ======================================================
    // RENDER DANH SÁCH DỊCH VỤ CHUẨN FLATSOME
    // ======================================================
    function renderServices(list) {
      const grid = document.getElementById('servicesGrid');
      if (!grid) return;

      grid.innerHTML = list.map(item => `
        <article class="flatsome-card" data-id="${item.id}">
          <div class="relative aspect-[4/3] w-full bg-slate-100 overflow-hidden cursor-pointer" onclick="openServiceDetail('${item.id}')">
            <span class="flatsome-discount-badge">-${item.discount}%</span>
            <img
              src="https://drive.google.com/thumbnail?id=${item.driveId}&sz=w700"
              data-fallback="https://lh3.googleusercontent.com/d/${item.driveId}=w700"
              data-placeholder="https://placehold.co/600x450/0A2647/FFFFFF?text=${encodeURIComponent(item.catLabel)}"
              onerror="handleImgError(this)"
              alt="${item.name}"
              loading="lazy"
              class="w-full h-full object-cover transition-transform duration-300 hover:scale-105"
            />
          </div>

          <div class="p-2.5 sm:p-3.5 flex flex-col flex-1 justify-between">
            <div>
              <p class="text-[10px] uppercase tracking-wide text-slate-400 font-semibold mb-1 truncate">
                ${item.catLabel}
              </p>
              <h3 onclick="openServiceDetail('${item.id}')"
                class="text-[12px] sm:text-[13px] font-semibold text-slate-800 hover:text-brand-primary cursor-pointer leading-snug break-words mb-2">
                ${item.name}
              </h3>
            </div>

            <div>
              <!-- Giá gạch ngang & giá giảm chuẩn Flatsome -->
              <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5 mb-2.5">
                <span class="text-[11px] sm:text-[12px] text-slate-400 line-through">${formatVND(item.oldPrice)}</span>
                <span class="text-[13px] sm:text-[14px] font-extrabold text-brand-accent">${formatVND(item.price)}</span>
                <span class="text-[10.5px] text-slate-500">${item.unit}</span>
              </div>

              <button type="button" onclick="addToCart('${item.id}')"
                class="w-full py-2 px-2 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-[11.5px] sm:text-[12px] font-semibold transition flex items-center justify-center gap-1.5">
                <i class="fa-solid fa-cart-plus text-[11px]"></i>
                <span>Đặt dịch vụ</span>
              </button>
            </div>
          </div>
        </article>
      `).join('');
    }

    function filterServicesByCat(cat, btnEl) {
      document.querySelectorAll('.svc-filter-btn').forEach(btn => {
        btn.classList.remove('bg-brand-dark', 'text-white');
        btn.classList.add('bg-slate-100', 'text-slate-700');
      });
      if (btnEl) {
        btnEl.classList.remove('bg-slate-100', 'text-slate-700');
        btnEl.classList.add('bg-brand-dark', 'text-white');
      }
      if (cat === 'all') {
        renderServices(servicesData);
      } else {
        renderServices(servicesData.filter(s => s.cat === cat));
      }
    }

    function filterServicesById(id) {
      renderServices(servicesData);
      setTimeout(() => {
        openServiceDetail(id);
      }, 220);
    }

    // ======================================================
    // RENDER BÀI VIẾT / TIN TỨC TRANG CHỦ
    // ======================================================
    function renderPosts(list) {
      const grid = document.getElementById('postsGrid');
      if (!grid) return;

      grid.innerHTML = list.map(post => `
        <article class="flatsome-card">
          <div class="relative aspect-[16/10] w-full bg-slate-100 overflow-hidden cursor-pointer" onclick="openPostDetail('${post.id}')">
            <img
              src="https://drive.google.com/thumbnail?id=${post.driveId}&sz=w800"
              data-fallback="https://lh3.googleusercontent.com/d/${post.driveId}=w800"
              data-placeholder="https://placehold.co/800x500/144272/FFFFFF?text=Tin+Tuc+Win+Doan"
              onerror="handleImgError(this)"
              alt="${post.title}"
              loading="lazy"
              class="w-full h-full object-cover transition-transform duration-300 hover:scale-105"
            />
          </div>
          <div class="p-4 flex flex-col flex-1 justify-between">
            <div>
              <div class="flex items-center justify-between text-[11px] text-slate-400 mb-1.5">
                <span class="font-semibold text-brand-primary uppercase">${post.catLabel}</span>
                <span>${post.date}</span>
              </div>
              <h3 onclick="openPostDetail('${post.id}')"
                class="text-[13.5px] sm:text-[14.5px] font-bold text-brand-dark hover:text-brand-accent cursor-pointer leading-snug mb-2">
                ${post.title}
              </h3>
              <p class="text-[12.5px] text-slate-600 leading-relaxed mb-3">
                ${post.excerpt}
              </p>
            </div>
            <button type="button" onclick="openPostDetail('${post.id}')"
              class="self-start text-[12px] font-bold text-brand-primary hover:text-brand-accent transition">
              Xem chi tiết &rarr;
            </button>
          </div>
        </article>
      `).join('');
    }

    function filterPosts(cat, btnEl) {
      document.querySelectorAll('.post-filter-btn').forEach(btn => {
        btn.classList.remove('bg-brand-dark', 'text-white');
        btn.classList.add('bg-slate-100', 'text-slate-700');
      });
      if (btnEl) {
        btnEl.classList.remove('bg-slate-100', 'text-slate-700');
        btnEl.classList.add('bg-brand-dark', 'text-white');
      }
      if (cat === 'all') {
        renderPosts(postsData);
      } else {
        renderPosts(postsData.filter(p => p.cat === cat));
      }
    }

    // ======================================================
    // CHUYỂN TAB BẢNG GIÁ
    // ======================================================
    function switchPriceTab(tabId) {
      document.querySelectorAll('.price-tab-panel').forEach(panel => {
        panel.classList.add('hidden');
      });
      const targetPanel = document.getElementById(tabId);
      if (targetPanel) targetPanel.classList.remove('hidden');

      document.querySelectorAll('.price-tab-btn').forEach(btn => {
        btn.classList.remove('bg-brand-primary', 'text-white', 'shadow-sm');
        btn.classList.add('bg-white', 'text-slate-700', 'border', 'border-slate-200');
      });

      const activeBtn = document.getElementById('btn-' + tabId);
      if (activeBtn) {
        activeBtn.classList.remove('bg-white', 'text-slate-700', 'border', 'border-slate-200');
        activeBtn.classList.add('bg-brand-primary', 'text-white', 'shadow-sm');
      }
    }

    // ======================================================
    // BANNER TỰ TRƯỢT 3 GIÂY (CHUYÊN NGHIỆP, HỖ TRỢ VUỐT MOBILE)
    // ======================================================
    let currentSlide = 0;
    const totalSlides = 2;
    let sliderTimer = null;

    function updateBannerUI() {
      const track = document.getElementById('heroTrack');
      if (track) {
        track.style.transform = `translateX(-${currentSlide * 100}%)`;
      }
      document.querySelectorAll('.banner-dot').forEach((dot, idx) => {
        if (idx === currentSlide) {
          dot.classList.remove('w-2.5', 'bg-white/50');
          dot.classList.add('w-6', 'bg-brand-gold');
        } else {
          dot.classList.remove('w-6', 'bg-brand-gold');
          dot.classList.add('w-2.5', 'bg-white/50');
        }
      });
    }

    function goToSlide(index) {
      currentSlide = (index + totalSlides) % totalSlides;
      updateBannerUI();
      resetSliderTimer();
    }

    function nextSlide() {
      currentSlide = (currentSlide + 1) % totalSlides;
      updateBannerUI();
    }

    function prevSlide() {
      currentSlide = (currentSlide - 1 + totalSlides) % totalSlides;
      updateBannerUI();
    }

    function resetSliderTimer() {
      if (sliderTimer) clearInterval(sliderTimer);
      sliderTimer = setInterval(nextSlide, 3000); // Tự trượt đúng 3 giây
    }

    // ======================================================
    // GIỎ HÀNG FLATSOME (THÊM / XÓA / TĂNG GIẢM SỐ LƯỢNG)
    // ======================================================
    let cart = [];

    function addToCart(serviceId) {
      const svc = servicesData.find(s => s.id === serviceId);
      if (!svc) return;

      const existing = cart.find(c => c.id === serviceId);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ ...svc, qty: 1 });
      }
      updateCartUI();
      showToast(`Đã thêm "${svc.name}" vào giỏ dịch vụ.`);
    }

    function changeCartQty(serviceId, delta) {
      const item = cart.find(c => c.id === serviceId);
      if (!item) return;
      item.qty += delta;
      if (item.qty <= 0) {
        cart = cart.filter(c => c.id !== serviceId);
      }
      updateCartUI();
    }

    function updateCartUI() {
      const badge = document.getElementById('cartCountBadge');
      const listEl = document.getElementById('cartItemsList');
      const totalEl = document.getElementById('cartTotalText');

      const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
      const totalMoney = cart.reduce((sum, item) => sum + (item.price * item.qty), 0);

      if (badge) badge.textContent = totalQty;
      if (totalEl) totalEl.textContent = formatVND(totalMoney);

      if (!listEl) return;
      if (cart.length === 0) {
        listEl.innerHTML = `
          <div class="text-center py-10 text-slate-400 text-[13px]">
            <i class="fa-solid fa-truck-fast text-3xl mb-2 opacity-40"></i>
            <p>Chưa có dịch vụ nào trong giỏ.</p>
          </div>
        `;
        return;
      }

      listEl.innerHTML = cart.map(item => `
        <div class="flex gap-3 p-2.5 rounded-lg border border-slate-200 bg-white">
          <img
            src="https://drive.google.com/thumbnail?id=${item.driveId}&sz=w200"
            data-fallback="https://lh3.googleusercontent.com/d/${item.driveId}=w200"
            data-placeholder="https://placehold.co/120x90/0A2647/FFFFFF?text=WD"
            onerror="handleImgError(this)"
            alt="${item.name}"
            class="w-14 h-14 rounded-md object-cover shrink-0"
          />
          <div class="flex-1 min-w-0">
            <h4 class="text-[12px] font-semibold text-slate-800 leading-snug mb-1">${item.name}</h4>
            <p class="text-[12px] font-bold text-brand-accent mb-1.5">${formatVND(item.price)}</p>
            <div class="flex items-center gap-2">
              <button type="button" onclick="changeCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-slate-300 text-xs hover:bg-slate-100">-</button>
              <span class="text-[12px] font-semibold">${item.qty}</span>
              <button type="button" onclick="changeCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-slate-300 text-xs hover:bg-slate-100">+</button>
            </div>
          </div>
        </div>
      `).join('');
    }

    function openCart() {
      document.getElementById('cartBackdrop').classList.remove('hidden');
      document.getElementById('cartDrawer').classList.remove('translate-x-full');
    }

    function closeCart() {
      document.getElementById('cartBackdrop').classList.add('hidden');
      document.getElementById('cartDrawer').classList.add('translate-x-full');
    }

    // ======================================================
    // MODAL XEM CHI TIẾT DỊCH VỤ & BÀI VIẾT
    // ======================================================
    function openModal(title, htmlContent) {
      document.getElementById('modalTitle').textContent = title;
      document.getElementById('modalBody').innerHTML = htmlContent;
      document.getElementById('infoModal').classList.remove('hidden');
    }

    function closeModal() {
      document.getElementById('infoModal').classList.add('hidden');
    }

    function openServiceDetail(id) {
      const svc = servicesData.find(s => s.id === id);
      if (!svc) return;
      openModal(svc.name, `
        <div class="space-y-3.5">
          <div class="relative aspect-[16/10] rounded-xl overflow-hidden bg-slate-100">
            <span class="flatsome-discount-badge">-${svc.discount}%</span>
            <img
              src="https://drive.google.com/thumbnail?id=${svc.driveId}&sz=w900"
              data-fallback="https://lh3.googleusercontent.com/d/${svc.driveId}=w900"
              data-placeholder="https://placehold.co/800x500/0A2647/FFFFFF?text=Win+Doan"
              onerror="handleImgError(this)"
              alt="${svc.name}"
              class="w-full h-full object-cover"
            />
          </div>
          <div class="flex items-baseline gap-2">
            <span class="text-sm text-slate-400 line-through">${formatVND(svc.oldPrice)}</span>
            <span class="text-xl font-extrabold text-brand-accent">${formatVND(svc.price)}</span>
            <span class="text-xs text-slate-500">${svc.unit}</span>
          </div>
          <p class="text-slate-700 leading-relaxed">${svc.desc}</p>
          <div class="grid grid-cols-2 gap-2.5 pt-2">
            <button type="button" onclick="addToCart('${svc.id}'); closeModal(); openCart();"
              class="py-2.5 px-3 rounded-lg bg-brand-primary hover:bg-brand-dark text-white font-bold text-[12.5px] transition">
              Thêm vào giỏ
            </button>
            <a href="tel:0916157707"
              class="py-2.5 px-3 rounded-lg bg-brand-accent hover:bg-orange-600 text-white font-bold text-[12.5px] text-center transition">
              Gọi 0916.157.707
            </a>
          </div>
        </div>
      `);
    }

    function openPostDetail(id) {
      const post = postsData.find(p => p.id === id);
      if (!post) return;
      openModal(post.title, `
        <div class="space-y-3.5">
          <img
            src="https://drive.google.com/thumbnail?id=${post.driveId}&sz=w900"
            data-fallback="https://lh3.googleusercontent.com/d/${post.driveId}=w900"
            data-placeholder="https://placehold.co/800x500/144272/FFFFFF?text=Tin+Tuc"
            onerror="handleImgError(this)"
            alt="${post.title}"
            class="w-full aspect-[16/10] object-cover rounded-xl"
          />
          <p class="text-[11.5px] text-slate-400 font-semibold">${post.catLabel} • ${post.date}</p>
          <p class="text-slate-700 leading-relaxed">${post.content}</p>
          <div class="p-3 rounded-lg bg-brand-light border border-slate-200 text-[12.5px]">
            Cần thuê xe tải hoặc chuyển trọ tại Đà Nẵng? Liên hệ ngay <strong>Taxi Tải Win Đoàn</strong> qua số <a href="tel:0916157707" class="text-brand-accent font-bold">0916.157.707</a>.
          </div>
        </div>
      `);
    }

    // ======================================================
    // TÌM KIẾM NHANH TRÊN HEADER (DESKTOP & MOBILE)
    // ======================================================
    function performSearch(query, boxEl) {
      const q = (query || '').trim().toLowerCase();
      if (!q) {
        boxEl.classList.add('hidden');
        boxEl.innerHTML = '';
        return;
      }
      const matched = servicesData.filter(s =>
        s.name.toLowerCase().includes(q) || s.catLabel.toLowerCase().includes(q)
      );
      if (matched.length === 0) {
        boxEl.innerHTML = `<p class="p-2.5 text-[12px] text-slate-500">Không tìm thấy dịch vụ phù hợp cho "${query}".</p>`;
      } else {
        boxEl.innerHTML = matched.map(item => `
          <button type="button" onclick="openServiceDetail('${item.id}'); document.getElementById('${boxEl.id}').classList.add('hidden');"
            class="w-full text-left flex items-center gap-2.5 p-2 rounded-lg hover:bg-brand-light transition">
            <img
              src="https://drive.google.com/thumbnail?id=${item.driveId}&sz=w150"
              data-fallback="https://lh3.googleusercontent.com/d/${item.driveId}=w150"
              data-placeholder="https://placehold.co/80x60/0A2647/FFFFFF?text=WD"
              onerror="handleImgError(this)"
              alt="${item.name}"
              class="w-10 h-10 rounded object-cover shrink-0"
            />
            <div class="min-w-0 flex-1">
              <p class="text-[12px] font-semibold text-slate-800 truncate">${item.name}</p>
              <p class="text-[11.5px] font-bold text-brand-accent">${formatVND(item.price)} ${item.unit}</p>
            </div>
          </button>
        `).join('');
      }
      boxEl.classList.remove('hidden');
    }

    // ======================================================
    // MENU MOBILE & DROPDOWN
    // ======================================================
    function openDrawer() {
      document.getElementById('mobileDrawerBackdrop').classList.remove('hidden');
      document.getElementById('mobileDrawer').classList.remove('-translate-x-full');
    }

    function closeDrawer() {
      document.getElementById('mobileDrawerBackdrop').classList.add('hidden');
      document.getElementById('mobileDrawer').classList.add('-translate-x-full');
    }

    function toggleMobileSubmenu(id, btn) {
      const el = document.getElementById(id);
      if (!el) return;
      el.classList.toggle('hidden');
      const icon = btn.querySelector('i');
      if (icon) icon.classList.toggle('rotate-180');
    }

    // Toast thông báo thay thế alert()
    let toastTimer = null;
    function showToast(msg) {
      const box = document.getElementById('toastBox');
      if (!box) return;
      box.textContent = msg;
      box.classList.remove('hidden');
      if (toastTimer) clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        box.classList.add('hidden');
      }, 2800);
    }

    // ======================================================
    // KHỞI TẠO SỰ KIỆN KHI TẢI TRANG
    // ======================================================
    window.addEventListener('DOMContentLoaded', () => {
      renderServices(servicesData);
      renderPosts(postsData);
      updateCartUI();
      updateBannerUI();
      resetSliderTimer();

      // Sự kiện nút Banner
      document.getElementById('nextBannerBtn').addEventListener('click', () => {
        nextSlide();
        resetSliderTimer();
      });
      document.getElementById('prevBannerBtn').addEventListener('click', () => {
        prevSlide();
        resetSliderTimer();
      });

      // Tạm dừng khi rê chuột vào banner trên máy tính & hỗ trợ vuốt trên điện thoại
      const sliderEl = document.getElementById('heroSlider');
      sliderEl.addEventListener('mouseenter', () => { if (sliderTimer) clearInterval(sliderTimer); });
      sliderEl.addEventListener('mouseleave', resetSliderTimer);

      let touchStartX = 0;
      sliderEl.addEventListener('touchstart', (e) => {
        touchStartX = e.changedTouches[0].screenX;
      }, { passive: true });
      sliderEl.addEventListener('touchend', (e) => {
        const diff = e.changedTouches[0].screenX - touchStartX;
        if (Math.abs(diff) > 40) {
          if (diff < 0) nextSlide();
          else prevSlide();
          resetSliderTimer();
        }
      }, { passive: true });

      // Sự kiện Drawer Mobile
      document.getElementById('mobileMenuBtn').addEventListener('click', openDrawer);
      document.getElementById('closeMobileDrawer').addEventListener('click', closeDrawer);
      document.getElementById('mobileDrawerBackdrop').addEventListener('click', closeDrawer);

      // Sự kiện Giỏ hàng
      document.getElementById('openCartBtn').addEventListener('click', openCart);
      document.getElementById('closeCartBtn').addEventListener('click', closeCart);
      document.getElementById('cartBackdrop').addEventListener('click', closeCart);

      document.getElementById('checkoutCartBtn').addEventListener('click', () => {
        if (cart.length === 0) {
          showToast('Vui lòng chọn ít nhất 1 dịch vụ trước khi đặt.');
          return;
        }
        const summary = cart.map(c => `• ${c.name} (SL: ${c.qty})`).join('<br>');
        closeCart();
        openModal('Xác nhận đặt dịch vụ Win Đoàn', `
          <div class="space-y-3">
            <p>Cảm ơn bạn đã chọn <strong>Taxi Tải Win Đoàn</strong>. Danh sách dịch vụ bạn quan tâm:</p>
            <div class="p-3 rounded-lg bg-brand-light border border-slate-200 text-[12.5px]">${summary}</div>
            <p class="text-[12.5px] text-slate-600">Hãy điền số điện thoại vào mục <strong>Báo giá nhanh</strong> hoặc bấm gọi trực tiếp để xe đến ngay sau 15 phút:</p>
            <div class="flex gap-2.5 pt-1">
              <a href="tel:0916157707" class="flex-1 py-2.5 rounded-lg bg-brand-accent text-white font-bold text-center text-[12.5px]">Gọi 0916.157.707</a>
              <a href="#bao-gia-nhanh" onclick="closeModal()" class="flex-1 py-2.5 rounded-lg bg-brand-primary text-white font-bold text-center text-[12.5px]">Điền form báo giá</a>
            </div>
          </div>
        `);
      });

      // Sự kiện Tìm kiếm Desktop & Mobile
      const dInput = document.getElementById('desktopSearchInput');
      const dBox = document.getElementById('searchResultsBox');
      dInput.addEventListener('input', () => performSearch(dInput.value, dBox));
      document.getElementById('desktopSearchBtn').addEventListener('click', () => performSearch(dInput.value, dBox));

      const mToggle = document.getElementById('mobileSearchToggle');
      const mBar = document.getElementById('mobileSearchBar');
      const mInput = document.getElementById('mobileSearchInput');
      const mBox = document.getElementById('mobileSearchResultsBox');
      mToggle.addEventListener('click', () => {
        mBar.classList.toggle('hidden');
        if (!mBar.classList.contains('hidden')) mInput.focus();
      });
      mInput.addEventListener('input', () => performSearch(mInput.value, mBox));
      document.getElementById('mobileSearchBtn').addEventListener('click', () => performSearch(mInput.value, mBox));

      document.addEventListener('click', (e) => {
        if (!e.target.closest('#desktopSearchInput') && !e.target.closest('#searchResultsBox')) {
          dBox.classList.add('hidden');
        }
      });

      // Sự kiện Modal
      document.getElementById('closeInfoModal').addEventListener('click', closeModal);
      document.getElementById('infoModal').addEventListener('click', (e) => {
        if (e.target.id === 'infoModal') closeModal();
      });

      // Sự kiện Form Yêu Cầu & Báo Giá
      document.getElementById('quoteForm').addEventListener('submit', (e) => {
        e.preventDefault();
        const name = document.getElementById('qName').value.trim();
        const phone = document.getElementById('qPhone').value.trim();
        const service = document.getElementById('qService').value;
        const truck = document.getElementById('qTruck').value;
        const from = document.getElementById('qFrom').value.trim() || 'Đà Nẵng';
        const to = document.getElementById('qTo').value.trim() || 'Đà Nẵng';

        openModal('Đã tiếp nhận yêu cầu báo giá', `
          <div class="space-y-3">
            <p class="text-emerald-700 font-semibold"><i class="fa-solid fa-circle-check mr-1"></i> Gửi yêu cầu thành công!</p>
            <p>Cảm ơn <strong>${name}</strong>. Nhân viên điều phối <strong>Taxi Tải Win Đoàn</strong> sẽ gọi lại số <strong>${phone}</strong> trong vòng 5 phút.</p>
            <div class="p-3 rounded-lg bg-brand-light border border-slate-200 text-[12.5px] space-y-1">
              <p><strong>Dịch vụ:</strong> ${service}</p>
              <p><strong>Loại xe:</strong> ${truck}</p>
              <p><strong>Tuyến đường:</strong> ${from} &rarr; ${to}</p>
            </div>
            <button type="button" onclick="closeModal()" class="w-full py-2.5 rounded-lg bg-brand-dark text-white font-bold text-[12.5px]">Đóng thông báo</button>
          </div>
        `);
        e.target.reset();
      });
    });
  </script>
</body>
</html>
