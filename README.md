<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
  <title>Quảng Cáo Nội Thất Hoàng Đại Phát | Thi Công Bảng Hiệu Đà Nẵng - hoangdaiphat.com</title>
  <meta name="description" content="Quảng Cáo Nội Thất Hoàng Đại Phát chuyên thiết kế, gia công và thi công bảng hiệu chữ nổi Mica, Inox, hộp đèn LED, mặt dựng Alu, vách CNC tại Đà Nẵng. Hotline: 0906.659.773.">

  <!-- Meta Thumbnail / Open Graph khi chia sẻ link trang web (sử dụng Logo Hoàng Đại Phát) -->
  <meta property="og:type" content="website">
  <meta property="og:site_name" content="Quảng Cáo Nội Thất Hoàng Đại Phát">
  <meta property="og:url" content="https://hoangdaiphat.com">
  <meta property="og:title" content="Quảng Cáo Nội Thất Hoàng Đại Phát - Thi Công Bảng Hiệu & Nội Thất Đà Nẵng">
  <meta property="og:description" content="Chuyên bảng hiệu chữ nổi Mica, Inox 304, hộp đèn LED, mặt dựng Alu, vách ngăn CNC giá xưởng tại 113/50 Hoàng Văn Thái, Hòa Khánh, Đà Nẵng. Hotline: 0906.659.773.">
  <meta property="og:image" content="https://lh3.googleusercontent.com/d/1ARismTy5ooNf976FGB7alzI1ZjmMyodx=w1000">
  <meta property="og:image:secure_url" content="https://lh3.googleusercontent.com/d/1ARismTy5ooNf976FGB7alzI1ZjmMyodx=w1000">
  <meta property="og:image:width" content="1200">
  <meta property="og:image:height" content="630">
  <meta name="twitter:card" content="summary_large_image">
  <meta name="twitter:title" content="Quảng Cáo Nội Thất Hoàng Đại Phát - hoangdaiphat.com">
  <meta name="twitter:description" content="Thi công bảng hiệu quảng cáo, chữ nổi, hộp đèn LED, mặt dựng Alu chuyên nghiệp tại Đà Nẵng.">
  <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1ARismTy5ooNf976FGB7alzI1ZjmMyodx=w1000">

  <!-- Favicon Logo -->
  <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1ARismTy5ooNf976FGB7alzI1ZjmMyodx=w256">

  <!-- Google Font: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            brand: {
              navy: '#132238',      // Xanh đen hoàng gia theo tone bảng hiệu & logo
              navyLight: '#1E3454',
              gold: '#D49B27',      // Vàng kim sang trọng (Hoàng Đại Phát)
              goldDark: '#B37E14',
              goldLight: '#FDF6E7',
              red: '#C81E1E',       // Đỏ nổi bật cho giá & giảm giá chuẩn Flatsome
              surface: '#F7F8FA',
            }
          }
        }
      }
    }
  </script>

  <style>
    /* Thiết lập chống tràn viền ngang tuyệt đối cho cả PC và Mobile */
    *, *::before, *::after {
      box-sizing: border-box;
    }
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
      font-family: 'Inter', sans-serif;
      background-color: #FFFFFF;
      color: #1E293B;
      scroll-behavior: smooth;
    }

    /* Container chuẩn 98% màn hình trên máy tính, full gọn gàng trên điện thoại */
    .hdp-container {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 12px;
      padding-right: 12px;
    }
    @media (min-width: 1024px) {
      .hdp-container {
        width: 98%;
        max-width: 98%;
        padding-left: 8px;
        padding-right: 8px;
      }
    }

    /* Tỷ lệ chính xác cho Banner: Mobile 300x250 (6:5) và Desktop 1920x1000 (1.92:1) */
    .hdp-banner-frame {
      position: relative;
      width: 100%;
      aspect-ratio: 300 / 250;
      overflow: hidden;
    }
    @media (min-width: 768px) {
      .hdp-banner-frame {
        aspect-ratio: 1920 / 1000;
      }
    }

    /* Hiệu ứng trượt mượt cho Banner 3 giây */
    .hdp-slide {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      opacity: 0;
      visibility: hidden;
      transition: opacity 0.65s ease-in-out, visibility 0.65s ease-in-out;
      z-index: 1;
    }
    .hdp-slide.active {
      opacity: 1;
      visibility: visible;
      z-index: 2;
    }

    /* Tiêu đề Section chuẩn Flatsome UX Builder (đường gạch ngang hai bên) */
    .flatsome-section-title {
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 2px solid #E5E7EB;
      padding-bottom: 8px;
      margin-bottom: 16px;
      position: relative;
    }
    .flatsome-section-title h2 {
      position: relative;
      display: inline-block;
      margin: 0;
    }
    .flatsome-section-title h2::after {
      content: "";
      position: absolute;
      left: 0;
      bottom: -10px;
      width: 100%;
      height: 2px;
      background-color: #D49B27;
    }

    /* Dropdown menu chuẩn Flatsome trên PC */
    .nav-item-dropdown {
      position: relative;
    }
    .nav-dropdown-panel {
      display: none;
      position: absolute;
      top: 100%;
      left: 0;
      z-index: 60;
      padding-top: 6px;
    }
    .nav-item-dropdown:hover .nav-dropdown-panel,
    .nav-item-dropdown:focus-within .nav-dropdown-panel {
      display: block;
    }

    /* Ẩn thanh cuộn nhưng vẫn vuốt được ở dải danh mục nhanh mobile */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }

    /* Hiệu ứng rung nhẹ cho nút Hotline nổi */
    @keyframes hdpPulse {
      0%, 100% { box-shadow: 0 0 0 0 rgba(200, 30, 30, 0.45); }
      50% { box-shadow: 0 0 0 10px rgba(200, 30, 30, 0); }
    }
    .hotline-pulse {
      animation: hdpPulse 2s infinite;
    }
  </style>
</head>
<body class="bg-white text-slate-800 antialiased">

  <!-- ===================================================================== -->
  <!-- HEADER CHUẨN FLATSOME: HÀNG TRÊN (LOGO + TÌM KIẾM + GIỎ HÀNG)        -->
  <!-- HÀNG DƯỚI (DANH MỤC 1 HÀNG GỌN ĐẸP, KHÔNG NÚT GỌI NGAY ĐỂ TRÁNH TRÀN) -->
  <!-- ===================================================================== -->
  <header id="site-header" class="sticky top-0 z-50 bg-white border-b border-slate-200 shadow-sm w-full">

    <!-- HÀNG 1: Logo thu gọn + Thanh tìm kiếm + Giỏ hàng -->
    <div class="border-b border-slate-100 bg-white">
      <div class="hdp-container py-2 sm:py-2.5 flex items-center justify-between gap-2 sm:gap-4">

        <!-- Nút mở menu trên Mobile -->
        <button id="mobile-menu-open" type="button" aria-label="Mở danh mục"
          class="lg:hidden flex items-center justify-center w-9 h-9 rounded-lg border border-slate-200 text-brand-navy hover:bg-slate-50 shrink-0">
          <i class="fa-solid fa-bars text-base"></i>
        </button>

        <!-- Logo Hoàng Đại Phát (chỉnh gọn nhỏ tinh tế) -->
        <a href="#trang-chu" class="flex items-center gap-2 shrink-0 group">
          <img
            src="https://lh3.googleusercontent.com/d/1ARismTy5ooNf976FGB7alzI1ZjmMyodx=w400"
            data-drive-id="1ARismTy5ooNf976FGB7alzI1ZjmMyodx"
            referrerpolicy="no-referrer"
            alt="Logo Quảng Cáo Nội Thất Hoàng Đại Phát"
            class="h-8 sm:h-10 w-auto max-w-[125px] sm:max-w-[165px] object-contain rounded"
            onerror="handleDriveImageError(this, 'HOÀNG ĐẠI PHÁT')"
          >
          <div class="hidden xl:flex flex-col leading-tight">
            <span class="text-[13px] font-extrabold text-brand-navy tracking-tight uppercase">Hoàng Đại Phát</span>
            <span class="text-[10px] font-medium text-brand-goldDark tracking-wide">Quảng Cáo &amp; Nội Thất Đà Nẵng</span>
          </div>
        </a>

        <!-- Ô tìm kiếm sản phẩm / dịch vụ -->
        <form id="header-search-form" class="flex-1 max-w-xl mx-1 sm:mx-3" onsubmit="handleSearchSubmit(event)">
          <div class="relative flex items-center w-full">
            <input
              id="header-search-input"
              type="text"
              placeholder="Tìm bảng hiệu chữ nổi, hộp đèn LED, mặt dựng Alu..."
              class="w-full h-9 sm:h-10 pl-3 pr-10 text-xs sm:text-sm bg-slate-50 border border-slate-300 rounded-lg focus:outline-none focus:border-brand-gold focus:bg-white transition"
            >
            <button type="submit" aria-label="Tìm kiếm"
              class="absolute right-1 top-1/2 -translate-y-1/2 w-7 h-7 sm:w-8 sm:h-8 flex items-center justify-center rounded-md bg-brand-navy text-white hover:bg-brand-gold transition">
              <i class="fa-solid fa-magnifying-glass text-xs"></i>
            </button>
          </div>
        </form>

        <!-- Nút Giỏ hàng (không để nút gọi ngay trên header tránh tràn viền) -->
        <button id="cart-open-btn" type="button" onclick="toggleCartDrawer(true)"
          class="flex items-center gap-1.5 sm:gap-2 px-2.5 sm:px-3.5 h-9 sm:h-10 rounded-lg border border-slate-200 bg-slate-50 hover:border-brand-gold hover:bg-brand-goldLight transition shrink-0">
          <div class="relative">
            <i class="fa-solid fa-bag-shopping text-brand-navy text-sm sm:text-base"></i>
            <span id="cart-badge-count"
              class="absolute -top-2 -right-2.5 min-w-[17px] h-[17px] px-1 rounded-full bg-brand-red text-white text-[10px] font-bold flex items-center justify-center">0</span>
          </div>
          <span class="hidden sm:inline text-xs font-semibold text-brand-navy whitespace-nowrap">Giỏ hàng</span>
        </button>

      </div>
    </div>

    <!-- HÀNG 2: THANH DANH MỤC (PC: chữ nhỏ gọn trên 1 hàng, không xuống dòng tên danh mục) -->
    <nav aria-label="Danh mục chính" class="hidden lg:block bg-brand-navy text-white w-full">
      <div class="hdp-container">
        <ul class="flex flex-wrap items-center justify-center gap-x-1 xl:gap-x-3 py-0.5">

          <li>
            <a href="#trang-chu" onclick="resetCategoryFilter()"
              class="inline-flex items-center px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap text-brand-gold hover:text-white transition">
              TRANG CHỦ
            </a>
          </li>

          <li>
            <a href="#gioi-thieu"
              class="inline-flex items-center px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap text-slate-100 hover:text-brand-gold transition">
              GIỚI THIỆU
            </a>
          </li>

          <!-- Dropdown Dịch vụ / Loại bảng hiệu -->
          <li class="nav-item-dropdown">
            <a href="#dich-vu"
              class="inline-flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap text-slate-100 hover:text-brand-gold transition">
              <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
              <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <!-- Mega Menu gọn gàng, căn giữa để không bao giờ tràn màn hình -->
            <div class="nav-dropdown-panel !left-1/2 !-translate-x-1/2 w-[780px] max-w-[92vw]">
              <div class="bg-white text-slate-800 rounded-xl shadow-2xl border border-slate-200 p-5 grid grid-cols-3 gap-5">
                <div>
                  <a href="#nhom-chu-noi" onclick="filterBySection('chu-noi')" class="block text-[12px] font-bold text-brand-navy uppercase border-b border-brand-gold/40 pb-1.5 mb-2 hover:text-brand-goldDark">
                    Bảng hiệu chữ nổi
                  </a>
                  <ul class="space-y-1.5 text-[12px] text-slate-600">
                    <li><a href="#nhom-chu-noi" onclick="openProductById('p1')" class="hover:text-brand-goldDark block">• Chữ nổi Mica (có đèn / không đèn)</a></li>
                    <li><a href="#nhom-chu-noi" onclick="openProductById('p2')" class="hover:text-brand-goldDark block">• Chữ nổi Inox (vàng gương, xước, đồng)</a></li>
                    <li><a href="#nhom-chu-noi" onclick="openProductById('p3')" class="hover:text-brand-goldDark block">• Chữ nổi Tôn sơn tĩnh điện</a></li>
                    <li><a href="#nhom-chu-noi" onclick="openProductById('p4')" class="hover:text-brand-goldDark block">• Chữ nổi Alu</a></li>
                  </ul>

                  <a href="#nhom-led" onclick="filterBySection('led')" class="block text-[12px] font-bold text-brand-navy uppercase border-b border-brand-gold/40 pb-1.5 mt-4 mb-2 hover:text-brand-goldDark">
                    Bảng hiệu đèn LED &amp; Điện tử
                  </a>
                  <ul class="space-y-1.5 text-[12px] text-slate-600">
                    <li><a href="#nhom-led" onclick="openProductById('p9')" class="hover:text-brand-goldDark block">• Bảng hiệu LED ma trận (chạy chữ)</a></li>
                    <li><a href="#nhom-led" onclick="openProductById('p10')" class="hover:text-brand-goldDark block">• Đèn LED Neon Sign nghệ thuật</a></li>
                    <li><a href="#nhom-led" onclick="openProductById('p11')" class="hover:text-brand-goldDark block">• Màn hình LED quảng cáo</a></li>
                  </ul>
                </div>

                <div>
                  <a href="#nhom-hop-den" onclick="filterBySection('hop-den')" class="block text-[12px] font-bold text-brand-navy uppercase border-b border-brand-gold/40 pb-1.5 mb-2 hover:text-brand-goldDark">
                    Bảng hiệu hộp đèn
                  </a>
                  <ul class="space-y-1.5 text-[12px] text-slate-600">
                    <li><a href="#nhom-hop-den" onclick="openProductById('p5')" class="hover:text-brand-goldDark block">• Hộp đèn bạt Hiflex / bạt 3M</a></li>
                    <li><a href="#nhom-hop-den" onclick="openProductById('p6')" class="hover:text-brand-goldDark block">• Hộp đèn Mica hút nổi (tròn, vuông, elip)</a></li>
                    <li><a href="#nhom-hop-den" onclick="openProductById('p7')" class="hover:text-brand-goldDark block">• Hộp đèn siêu mỏng (tranh điện)</a></li>
                    <li><a href="#nhom-hop-den" onclick="openProductById('p8')" class="hover:text-brand-goldDark block">• Hộp đèn LED vẫy</a></li>
                  </ul>

                  <a href="#nhom-mat-dung" onclick="filterBySection('mat-dung')" class="block text-[12px] font-bold text-brand-navy uppercase border-b border-brand-gold/40 pb-1.5 mt-4 mb-2 hover:text-brand-goldDark">
                    Mặt dựng &amp; Trang trí nội ngoại thất
                  </a>
                  <ul class="space-y-1.5 text-[12px] text-slate-600">
                    <li><a href="#nhom-mat-dung" onclick="openProductById('p12')" class="hover:text-brand-goldDark block">• Ốp mặt dựng Alu (Aluminium)</a></li>
                    <li><a href="#nhom-mat-dung" onclick="openProductById('p13')" class="hover:text-brand-goldDark block">• Vách ngăn CNC / Cắt khắc Laser</a></li>
                    <li><a href="#nhom-mat-dung" onclick="openProductById('p14')" class="hover:text-brand-goldDark block">• Tranh dán tường, decal kính văn phòng</a></li>
                  </ul>
                </div>

                <div>
                  <a href="#nhom-nganh-nghe" onclick="filterBySection('nganh-nghe')" class="block text-[12px] font-bold text-brand-navy uppercase border-b border-brand-gold/40 pb-1.5 mb-2 hover:text-brand-goldDark">
                    Dịch vụ theo ngành nghề
                  </a>
                  <ul class="space-y-1.5 text-[12px] text-slate-600">
                    <li><a href="#nhom-nganh-nghe" onclick="openProductById('p15')" class="hover:text-brand-goldDark block">• Bảng hiệu Spa / Thẩm mỹ viện</a></li>
                    <li><a href="#nhom-nganh-nghe" onclick="openProductById('p16')" class="hover:text-brand-goldDark block">• Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng</a></li>
                    <li><a href="#nhom-nganh-nghe" onclick="openProductById('p17')" class="hover:text-brand-goldDark block">• Bảng hiệu Shop thời trang / Showroom</a></li>
                    <li><a href="#nhom-nganh-nghe" onclick="openProductById('p18')" class="hover:text-brand-goldDark block">• Bảng hiệu Công ty / Văn phòng / Nhà xưởng</a></li>
                  </ul>
                  <div class="mt-4 p-3 rounded-lg bg-brand-goldLight border border-brand-gold/30">
                    <p class="text-[11px] font-semibold text-brand-navy">Tư vấn &amp; khảo sát tận nơi tại Đà Nẵng</p>
                    <a href="#bao-gia-form" class="mt-2 inline-block text-[11px] font-bold text-brand-red hover:underline">Đăng ký nhận báo giá &rarr;</a>
                  </div>
                </div>
              </div>
            </div>
          </li>

          <!-- Dropdown Dự án đã làm -->
          <li class="nav-item-dropdown">
            <a href="#du-an"
              class="inline-flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap text-slate-100 hover:text-brand-gold transition">
              <span>DỰ ÁN ĐÃ LÀM</span>
              <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="nav-dropdown-panel w-64">
              <div class="bg-white text-slate-800 rounded-xl shadow-xl border border-slate-200 py-2">
                <a href="#du-an" onclick="openProductById('pr1')" class="block px-4 py-2 text-[12px] hover:bg-brand-goldLight hover:text-brand-navy">Bảng hiệu mặt tiền / Mặt dựng Alu</a>
                <a href="#du-an" onclick="openProductById('pr2')" class="block px-4 py-2 text-[12px] hover:bg-brand-goldLight hover:text-brand-navy">Hộp đèn / LED vẫy</a>
                <a href="#du-an" onclick="openProductById('pr3')" class="block px-4 py-2 text-[12px] hover:bg-brand-goldLight hover:text-brand-navy">Backdrop lễ tân / Văn phòng</a>
                <a href="#du-an" onclick="openProductById('pr4')" class="block px-4 py-2 text-[12px] hover:bg-brand-goldLight hover:text-brand-navy">Chữ nổi nghệ thuật / Neon Sign</a>
              </div>
            </div>
          </li>

          <li>
            <a href="#bang-gia"
              class="inline-flex items-center px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap text-slate-100 hover:text-brand-gold transition">
              BẢNG GIÁ
            </a>
          </li>

          <li>
            <a href="#tin-tuc"
              class="inline-flex items-center px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap text-slate-100 hover:text-brand-gold transition">
              TIN TỨC
            </a>
          </li>

          <li>
            <a href="#lien-he"
              class="inline-flex items-center px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap text-slate-100 hover:text-brand-gold transition">
              LIÊN HỆ
            </a>
          </li>

        </ul>
      </div>
    </nav>

    <!-- Dải danh mục cuộn nhanh gọn trên điện thoại (hiển thị đẹp dưới header mobile) -->
    <div class="lg:hidden bg-brand-navy text-white border-t border-white/10">
      <div class="flex items-center gap-1 overflow-x-auto no-scrollbar px-2 py-1.5">
        <a href="#trang-chu" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded bg-brand-gold text-brand-navy">Trang chủ</a>
        <a href="#gioi-thieu" class="px-2.5 py-1 text-[11px] font-medium uppercase whitespace-nowrap rounded hover:bg-white/10">Giới thiệu</a>
        <a href="#dich-vu" class="px-2.5 py-1 text-[11px] font-medium uppercase whitespace-nowrap rounded hover:bg-white/10">Dịch vụ / Bảng hiệu</a>
        <a href="#du-an" class="px-2.5 py-1 text-[11px] font-medium uppercase whitespace-nowrap rounded hover:bg-white/10">Dự án đã làm</a>
        <a href="#bang-gia" class="px-2.5 py-1 text-[11px] font-medium uppercase whitespace-nowrap rounded hover:bg-white/10">Bảng giá</a>
        <a href="#tin-tuc" class="px-2.5 py-1 text-[11px] font-medium uppercase whitespace-nowrap rounded hover:bg-white/10">Tin tức</a>
        <a href="#lien-he" class="px-2.5 py-1 text-[11px] font-medium uppercase whitespace-nowrap rounded hover:bg-white/10">Liên hệ</a>
      </div>
    </div>
  </header>

  <!-- ===================================================================== -->
  <!-- MOBILE OFF-CANVAS MENU (CHUẨN FLATSOME)                               -->
  <!-- ===================================================================== -->
  <div id="mobile-drawer-overlay" class="fixed inset-0 bg-black/50 z-[70] hidden" onclick="toggleMobileMenu(false)"></div>
  <aside id="mobile-drawer"
    class="fixed top-0 left-0 bottom-0 w-[290px] max-w-[85vw] bg-white z-[75] -translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
    <div class="flex items-center justify-between px-4 py-3 bg-brand-navy text-white">
      <span class="text-xs font-bold uppercase tracking-wider text-brand-gold">Danh Mục Hoàng Đại Phát</span>
      <button type="button" onclick="toggleMobileMenu(false)" class="w-8 h-8 flex items-center justify-center rounded-lg hover:bg-white/10">
        <i class="fa-solid fa-xmark text-base"></i>
      </button>
    </div>
    <div class="flex-1 overflow-y-auto divide-y divide-slate-100 text-[13px]">
      <a href="#trang-chu" onclick="toggleMobileMenu(false)" class="block px-4 py-3 font-semibold text-brand-navy">TRANG CHỦ</a>
      <a href="#gioi-thieu" onclick="toggleMobileMenu(false)" class="block px-4 py-3 font-semibold text-brand-navy">GIỚI THIỆU</a>

      <!-- Accordion Dịch vụ -->
      <div>
        <button type="button" onclick="toggleAccordion('mob-acc-dv')"
          class="w-full flex items-center justify-between px-4 py-3 font-semibold text-brand-navy">
          <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
          <i class="fa-solid fa-chevron-down text-xs text-slate-400"></i>
        </button>
        <div id="mob-acc-dv" class="hidden bg-slate-50 px-4 pb-3 space-y-2.5 text-[12px]">
          <div>
            <p class="font-bold text-brand-goldDark mb-1">Bảng hiệu chữ nổi</p>
            <a href="#nhom-chu-noi" onclick="toggleMobileMenu(false)" class="block py-0.5 text-slate-600">• Chữ nổi Mica vàng, viền inox</a>
            <a href="#nhom-chu-noi" onclick="toggleMobileMenu(false)" class="block py-0.5 text-slate-600">• Chữ nổi Inox vàng đồng 304</a>
            <a href="#nhom-chu-noi" onclick="toggleMobileMenu(false)" class="block py-0.5 text-slate-600">• Chữ Tôn Sơn Tĩnh Điện</a>
            <a href="#nhom-chu-noi" onclick="toggleMobileMenu(false)" class="block py-0.5 text-slate-600">• Chữ nổi Alu</a>
          </div>
          <div>
            <p class="font-bold text-brand-goldDark mb-1">Bảng hiệu hộp đèn</p>
            <a href="#nhom-hop-den" onclick="toggleMobileMenu(false)" class="block py-0.5 text-slate-600">• Hộp đèn in bạt Hiflex</a>
            <a href="#nhom-hop-den" onclick="toggleMobileMenu(false)" class="block py-0.5 text-slate-600">• Hộp đèn hút nổi mica 40x60cm</a>
            <a href="#nhom-hop-den" onclick="toggleMobileMenu(false)" class="block py-0.5 text-slate-600">• Hộp đèn siêu mỏng</a>
            <a href="#nhom-hop-den" onclick="toggleMobileMenu(false)" class="block py-0.5 text-slate-600">• Hộp Đèn LED Vẫy</a>
          </div>
          <div>
            <p class="font-bold text-brand-goldDark mb-1">Bảng hiệu LED &amp; Điện tử</p>
            <a href="#nhom-led" onclick="toggleMobileMenu(false)" class="block py-0.5 text-slate-600">• Biển LED ma trận</a>
            <a href="#nhom-led" onclick="toggleMobileMenu(false)" class="block py-0.5 text-slate-600">• Thi công đèn Neon Sign LED</a>
            <a href="#nhom-led" onclick="toggleMobileMenu(false)" class="block py-0.5 text-slate-600">• Màn hình LED quảng cáo</a>
          </div>
          <div>
            <p class="font-bold text-brand-goldDark mb-1">Mặt dựng &amp; Nội ngoại thất</p>
            <a href="#nhom-mat-dung" onclick="toggleMobileMenu(false)" class="block py-0.5 text-slate-600">• Thi công tấm ALu</a>
            <a href="#nhom-mat-dung" onclick="toggleMobileMenu(false)" class="block py-0.5 text-slate-600">• Vách ngăn CNC</a>
            <a href="#nhom-mat-dung" onclick="toggleMobileMenu(false)" class="block py-0.5 text-slate-600">• Tranh Dán Tường 3D</a>
          </div>
          <div>
            <p class="font-bold text-brand-goldDark mb-1">Dịch vụ theo ngành nghề</p>
            <a href="#nhom-nganh-nghe" onclick="toggleMobileMenu(false)" class="block py-0.5 text-slate-600">• Bảng Quảng Cáo Spa</a>
            <a href="#nhom-nganh-nghe" onclick="toggleMobileMenu(false)" class="block py-0.5 text-slate-600">• Bảng hiệu Quán Cafe</a>
            <a href="#nhom-nganh-nghe" onclick="toggleMobileMenu(false)" class="block py-0.5 text-slate-600">• Bảng hiệu Shop thời trang</a>
            <a href="#nhom-nganh-nghe" onclick="toggleMobileMenu(false)" class="block py-0.5 text-slate-600">• Bảng hiệu Công ty</a>
          </div>
        </div>
      </div>

      <!-- Accordion Dự án -->
      <div>
        <button type="button" onclick="toggleAccordion('mob-acc-da')"
          class="w-full flex items-center justify-between px-4 py-3 font-semibold text-brand-navy">
          <span>DỰ ÁN ĐÃ LÀM</span>
          <i class="fa-solid fa-chevron-down text-xs text-slate-400"></i>
        </button>
        <div id="mob-acc-da" class="hidden bg-slate-50 px-4 pb-3 space-y-1.5 text-[12px] text-slate-600">
          <a href="#du-an" onclick="toggleMobileMenu(false)" class="block py-0.5">• Quán sữa chua cô Tây (Mặt dựng Alu)</a>
          <a href="#du-an" onclick="toggleMobileMenu(false)" class="block py-0.5">• Văn phòng bảo hiểm nhân thọ Hàn Quốc</a>
          <a href="#du-an" onclick="toggleMobileMenu(false)" class="block py-0.5">• Backdrop Quầy Lễ Tân</a>
          <a href="#du-an" onclick="toggleMobileMenu(false)" class="block py-0.5">• Chữ nổi nghệ thuật</a>
        </div>
      </div>

      <a href="#bang-gia" onclick="toggleMobileMenu(false)" class="block px-4 py-3 font-semibold text-brand-navy">BẢNG GIÁ</a>
      <a href="#tin-tuc" onclick="toggleMobileMenu(false)" class="block px-4 py-3 font-semibold text-brand-navy">TIN TỨC</a>
      <a href="#lien-he" onclick="toggleMobileMenu(false)" class="block px-4 py-3 font-semibold text-brand-navy">LIÊN HỆ</a>
    </div>
    <div class="p-4 bg-slate-50 border-t border-slate-200 text-xs text-slate-600 space-y-1">
      <p class="font-bold text-brand-navy">hoangdaiphat.com</p>
      <p><i class="fa-solid fa-location-dot text-brand-gold mr-1"></i>113/50 Hoàng Văn Thái, Hòa Khánh, Đà Nẵng</p>
      <p><i class="fa-solid fa-phone text-brand-red mr-1"></i>0906.659.773</p>
    </div>
  </aside>

  <!-- ===================================================================== -->
  <!-- MAIN CONTENT                                                          -->
  <!-- ===================================================================== -->
  <main id="trang-chu" class="w-full">

    <!-- =================================================================== -->
    <!-- HERO SLIDER: 2 ẢNH BANNER TỰ TRƯỢT 3 GIÂY                           -->
    <!-- PC: 1920x1000 px | MOBILE: 300x250 px                               -->
    <!-- CHỮ & HÌNH NẰM TRỌN BÊN TRONG, CÁCH XA VIỀN BANNER, KHÔNG THIẾU CHỮ -->
    <!-- =================================================================== -->
    <section aria-label="Banner Quảng Cáo Hoàng Đại Phát" class="w-full bg-brand-navy">
      <div class="hdp-container !px-0 md:!px-2 py-0 md:py-3">
        <div class="hdp-banner-frame md:rounded-2xl shadow-lg bg-brand-navy select-none">

          <!-- BANNER SLIDE 1 -->
          <div class="hdp-slide active" data-slide="0">
            <!-- Nền phối gradient sang trọng theo màu logo -->
            <div class="absolute inset-0 bg-gradient-to-br from-[#0E1A2B] via-[#162944] to-[#1E3A5F]"></div>
            <!-- Vòng sáng trang trí tinh tế -->
            <div class="absolute -top-24 -right-24 w-72 h-72 md:w-[460px] md:h-[460px] rounded-full bg-brand-gold/15 blur-3xl pointer-events-none"></div>
            <div class="absolute -bottom-24 -left-24 w-64 h-64 md:w-[380px] md:h-[380px] rounded-full bg-brand-red/10 blur-3xl pointer-events-none"></div>

            <!-- Khung an toàn cách xa 4 viền banner (Mobile padding rộng, PC padding rất rộng) -->
            <div class="relative z-10 w-full h-full flex items-center px-8 py-6 sm:px-14 sm:py-10 md:px-20 md:py-14 lg:px-28 lg:py-20">
              <div class="w-full grid grid-cols-1 md:grid-cols-12 gap-4 md:gap-8 items-center">

                <!-- Nội dung chữ nổi bật, rõ nét, không sát viền -->
                <div class="md:col-span-7 text-left space-y-2 sm:space-y-3 md:space-y-5">
                  <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-[0.16em] text-brand-gold">
                    QUẢNG CÁO NỘI THẤT HOÀNG ĐẠI PHÁT
                  </p>
                  <h1 class="text-[17px] sm:text-2xl md:text-4xl lg:text-5xl font-extrabold text-white leading-[1.2] tracking-tight">
                    THI CÔNG BẢNG HIỆU <br class="hidden sm:inline">
                    <span class="text-brand-gold">CHỮ NỔI INOX &amp; MICA</span> ĐẲNG CẤP
                  </h1>
                  <p class="text-[11px] sm:text-xs md:text-base text-slate-200 leading-relaxed max-w-xl">
                    Gia công trực tiếp tại xưởng Hòa Khánh, Đà Nẵng. Thi công sắc nét mặt dựng Alu, chữ nổi Mica viền Inox, bảo hành bền đẹp dài lâu.
                  </p>
                  <div class="pt-1 md:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                    <a href="#bao-gia-form"
                      class="inline-flex items-center gap-1.5 px-3.5 py-2 sm:px-5 sm:py-2.5 md:px-6 md:py-3 rounded-lg bg-brand-gold hover:bg-brand-goldDark text-brand-navy font-bold text-[11px] sm:text-xs md:text-sm shadow-md transition">
                      <span>Nhận Báo Giá Xưởng</span>
                      <i class="fa-solid fa-arrow-right text-[10px]"></i>
                    </a>
                    <a href="#dich-vu"
                      class="inline-flex items-center px-3 py-2 sm:px-4 sm:py-2.5 md:px-5 md:py-3 rounded-lg border border-white/40 text-white hover:bg-white/10 font-semibold text-[11px] sm:text-xs md:text-sm transition">
                      Xem Mẫu Thực Tế
                    </a>
                  </div>
                </div>

                <!-- Khung ảnh thực tế nằm gọn hoàn toàn bên trong banner (hiển thị từ tablet/PC) -->
                <div class="hidden md:grid md:col-span-5 grid-cols-2 gap-3 lg:gap-4 items-center">
                  <div class="rounded-xl overflow-hidden border-2 border-brand-gold/50 shadow-2xl aspect-square bg-slate-900">
                    <img
                      src="https://lh3.googleusercontent.com/d/1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut=w800"
                      data-drive-id="1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut"
                      referrerpolicy="no-referrer"
                      alt="Chữ nổi mica vàng, viền inox vàng gương"
                      class="w-full h-full object-cover"
                      onerror="handleDriveImageError(this, 'Chữ nổi Mica Inox')"
                    >
                  </div>
                  <div class="rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl aspect-square bg-slate-900 translate-y-4">
                    <img
                      src="https://lh3.googleusercontent.com/d/1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy=w800"
                      data-drive-id="1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy"
                      referrerpolicy="no-referrer"
                      alt="Chữ nổi inox vàng đồng 304"
                      class="w-full h-full object-cover"
                      onerror="handleDriveImageError(this, 'Chữ nổi Inox 304')"
                    >
                  </div>
                </div>

              </div>
            </div>
          </div>

          <!-- BANNER SLIDE 2 -->
          <div class="hdp-slide" data-slide="1">
            <!-- Nền phối gradient đỏ đô - xanh đen sang trọng -->
            <div class="absolute inset-0 bg-gradient-to-br from-[#1B1222] via-[#15243A] to-[#261A14]"></div>
            <div class="absolute -bottom-24 -right-20 w-72 h-72 md:w-[460px] md:h-[460px] rounded-full bg-brand-gold/20 blur-3xl pointer-events-none"></div>

            <!-- Khung an toàn cách xa 4 viền banner -->
            <div class="relative z-10 w-full h-full flex items-center px-8 py-6 sm:px-14 sm:py-10 md:px-20 md:py-14 lg:px-28 lg:py-20">
              <div class="w-full grid grid-cols-1 md:grid-cols-12 gap-4 md:gap-8 items-center">

                <!-- Nội dung chữ nổi bật, rõ nét, cách xa viền -->
                <div class="md:col-span-7 text-left space-y-2 sm:space-y-3 md:space-y-5">
                  <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-[0.16em] text-brand-gold">
                    THIẾT KẾ &amp; THI CÔNG TRỌN GÓI ĐÀ NẴNG
                  </p>
                  <h2 class="text-[17px] sm:text-2xl md:text-4xl lg:text-5xl font-extrabold text-white leading-[1.2] tracking-tight">
                    HỘP ĐÈN LED, NEON SIGN <br class="hidden sm:inline">
                    <span class="text-brand-gold">&amp; TRANG TRÍ NỘI THẤT</span>
                  </h2>
                  <p class="text-[11px] sm:text-xs md:text-base text-slate-200 leading-relaxed max-w-xl">
                    Hộp đèn hút nổi, màn hình LED, vách ngăn CNC, backdrop văn phòng, bảng hiệu Spa – Cafe – Showroom nổi bật cả ngày lẫn đêm.
                  </p>
                  <div class="pt-1 md:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                    <a href="#du-an"
                      class="inline-flex items-center gap-1.5 px-3.5 py-2 sm:px-5 sm:py-2.5 md:px-6 md:py-3 rounded-lg bg-brand-gold hover:bg-brand-goldDark text-brand-navy font-bold text-[11px] sm:text-xs md:text-sm shadow-md transition">
                      <span>Xem Dự Án Đã Làm</span>
                      <i class="fa-solid fa-arrow-right text-[10px]"></i>
                    </a>
                    <a href="#bang-gia"
                      class="inline-flex items-center px-3 py-2 sm:px-4 sm:py-2.5 md:px-5 md:py-3 rounded-lg border border-white/40 text-white hover:bg-white/10 font-semibold text-[11px] sm:text-xs md:text-sm transition">
                      Tham Khảo Bảng Giá
                    </a>
                  </div>
                </div>

                <!-- Khung ảnh thực tế nằm gọn bên trong banner -->
                <div class="hidden md:grid md:col-span-5 grid-cols-2 gap-3 lg:gap-4 items-center">
                  <div class="rounded-xl overflow-hidden border-2 border-brand-gold/50 shadow-2xl aspect-square bg-slate-900">
                    <img
                      src="https://lh3.googleusercontent.com/d/1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z=w800"
                      data-drive-id="1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z"
                      referrerpolicy="no-referrer"
                      alt="Thi công đèn Neon Sign LED"
                      class="w-full h-full object-cover"
                      onerror="handleDriveImageError(this, 'Neon Sign LED')"
                    >
                  </div>
                  <div class="rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl aspect-square bg-slate-900 translate-y-4">
                    <img
                      src="https://lh3.googleusercontent.com/d/1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6=w800"
                      data-drive-id="1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6"
                      referrerpolicy="no-referrer"
                      alt="Backdrop Quầy Lễ Tân"
                      class="w-full h-full object-cover"
                      onerror="handleDriveImageError(this, 'Backdrop Lễ Tân')"
                    >
                  </div>
                </div>

              </div>
            </div>
          </div>

          <!-- Nút chuyển trái / phải gọn gàng sát mép ngoài -->
          <button type="button" onclick="changeSlide(-1)" aria-label="Banner trước"
            class="absolute left-1.5 sm:left-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-9 sm:h-9 rounded-full bg-black/35 hover:bg-brand-gold text-white hover:text-brand-navy flex items-center justify-center transition">
            <i class="fa-solid fa-chevron-left text-xs sm:text-sm"></i>
          </button>
          <button type="button" onclick="changeSlide(1)" aria-label="Banner sau"
            class="absolute right-1.5 sm:right-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-9 sm:h-9 rounded-full bg-black/35 hover:bg-brand-gold text-white hover:text-brand-navy flex items-center justify-center transition">
            <i class="fa-solid fa-chevron-right text-xs sm:text-sm"></i>
          </button>

          <!-- Chấm điều hướng slider -->
          <div class="absolute bottom-2.5 sm:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
            <button type="button" onclick="goToSlide(0)" aria-label="Banner 1"
              class="hdp-dot w-6 h-1.5 rounded-full bg-brand-gold transition-all"></button>
            <button type="button" onclick="goToSlide(1)" aria-label="Banner 2"
              class="hdp-dot w-2.5 h-1.5 rounded-full bg-white/50 transition-all"></button>
          </div>

        </div>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- THANH LỌC NHANH DANH MỤC TRANG CHỦ (CHỮ NHỎ GỌN CHUẨN FLATSOME)     -->
    <!-- =================================================================== -->
    <section class="bg-brand-surface border-b border-slate-200 py-3">
      <div class="hdp-container">
        <div class="flex flex-wrap items-center justify-center gap-1.5 sm:gap-2">
          <button type="button" onclick="filterBySection('all')" data-filter="all"
            class="cat-tab-btn px-3 py-1.5 rounded-lg text-[11px] sm:text-xs font-semibold bg-brand-navy text-white transition">
            Tất cả dịch vụ
          </button>
          <button type="button" onclick="filterBySection('chu-noi')" data-filter="chu-noi"
            class="cat-tab-btn px-3 py-1.5 rounded-lg text-[11px] sm:text-xs font-semibold bg-white border border-slate-200 text-slate-700 hover:border-brand-gold transition">
            Bảng hiệu chữ nổi
          </button>
          <button type="button" onclick="filterBySection('hop-den')" data-filter="hop-den"
            class="cat-tab-btn px-3 py-1.5 rounded-lg text-[11px] sm:text-xs font-semibold bg-white border border-slate-200 text-slate-700 hover:border-brand-gold transition">
            Bảng hiệu hộp đèn
          </button>
          <button type="button" onclick="filterBySection('led')" data-filter="led"
            class="cat-tab-btn px-3 py-1.5 rounded-lg text-[11px] sm:text-xs font-semibold bg-white border border-slate-200 text-slate-700 hover:border-brand-gold transition">
            Đèn LED &amp; Điện tử
          </button>
          <button type="button" onclick="filterBySection('mat-dung')" data-filter="mat-dung"
            class="cat-tab-btn px-3 py-1.5 rounded-lg text-[11px] sm:text-xs font-semibold bg-white border border-slate-200 text-slate-700 hover:border-brand-gold transition">
            Mặt dựng &amp; Nội ngoại thất
          </button>
          <button type="button" onclick="filterBySection('nganh-nghe')" data-filter="nganh-nghe"
            class="cat-tab-btn px-3 py-1.5 rounded-lg text-[11px] sm:text-xs font-semibold bg-white border border-slate-200 text-slate-700 hover:border-brand-gold transition">
            Theo ngành nghề
          </button>
        </div>
      </div>
    </section>

    <!-- Kết quả tìm kiếm (chỉ hiện khi người dùng nhập từ khóa) -->
    <section id="search-results-section" class="hidden py-6 bg-amber-50/40 border-b border-amber-200/70">
      <div class="hdp-container">
        <div class="flex items-center justify-between mb-4">
          <h2 id="search-results-title" class="text-sm sm:text-base font-bold text-brand-navy uppercase">Kết quả tìm kiếm</h2>
          <button type="button" onclick="clearSearch()" class="text-xs font-semibold text-brand-red hover:underline">
            Xóa tìm kiếm &times;
          </button>
        </div>
        <div id="search-results-grid" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-3 sm:gap-4"></div>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- KHU VỰC DỊCH VỤ / LOẠI BẢNG HIỆU (5 NHÓM - 18 SẢN PHẨM CHUẨN)       -->
    <!-- Mobile: 2 cột | Tên sản phẩm chữ nhỏ chuẩn Flatsome, không thiếu chữ -->
    <!-- Giá & giảm giá chuẩn Flatsome | % giảm giá ở góc trái bên trên      -->
    <!-- =================================================================== -->
    <div id="dich-vu" class="py-6 sm:py-8 space-y-8 sm:space-y-10">

      <!-- NHÓM 1: BẢNG HIỆU CHỮ NỔI -->
      <section id="nhom-chu-noi" data-group="chu-noi" class="product-group-section hdp-container">
        <div class="flatsome-section-title">
          <h2 class="text-xs sm:text-sm md:text-base font-bold text-brand-navy uppercase tracking-wide">
            Bảng hiệu chữ nổi
          </h2>
          <span class="text-[11px] text-slate-500 hidden sm:inline">Mica • Inox 304 • Tôn sơn tĩnh điện • Alu</span>
        </div>
        <div id="grid-chu-noi" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-3 sm:gap-4"></div>
      </section>

      <!-- NHÓM 2: BẢNG HIỆU HỘP ĐÈN -->
      <section id="nhom-hop-den" data-group="hop-den" class="product-group-section hdp-container">
        <div class="flatsome-section-title">
          <h2 class="text-xs sm:text-sm md:text-base font-bold text-brand-navy uppercase tracking-wide">
            Bảng hiệu hộp đèn
          </h2>
          <span class="text-[11px] text-slate-500 hidden sm:inline">Hiflex / 3M • Mica hút nổi • Siêu mỏng • LED vẫy</span>
        </div>
        <div id="grid-hop-den" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-3 sm:gap-4"></div>
      </section>

      <!-- NHÓM 3: BẢNG HIỆU ĐÈN LED & ĐIỆN TỬ -->
      <section id="nhom-led" data-group="led" class="product-group-section hdp-container">
        <div class="flatsome-section-title">
          <h2 class="text-xs sm:text-sm md:text-base font-bold text-brand-navy uppercase tracking-wide">
            Bảng hiệu đèn LED &amp; Điện tử
          </h2>
          <span class="text-[11px] text-slate-500 hidden sm:inline">LED ma trận • Neon Sign • Màn hình LED</span>
        </div>
        <div id="grid-led" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-3 gap-3 sm:gap-4"></div>
      </section>

      <!-- NHÓM 4: MẶT DỰNG & TRANG TRÍ NỘI NGOẠI THẤT -->
      <section id="nhom-mat-dung" data-group="mat-dung" class="product-group-section hdp-container">
        <div class="flatsome-section-title">
          <h2 class="text-xs sm:text-sm md:text-base font-bold text-brand-navy uppercase tracking-wide">
            Mặt dựng &amp; Trang trí nội ngoại thất
          </h2>
          <span class="text-[11px] text-slate-500 hidden sm:inline">Ốp tấm Alu • Vách ngăn CNC • Tranh dán tường 3D</span>
        </div>
        <div id="grid-mat-dung" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-3 gap-3 sm:gap-4"></div>
      </section>

      <!-- NHÓM 5: DỊCH VỤ THEO NGÀNH NGHỀ -->
      <section id="nhom-nganh-nghe" data-group="nganh-nghe" class="product-group-section hdp-container">
        <div class="flatsome-section-title">
          <h2 class="text-xs sm:text-sm md:text-base font-bold text-brand-navy uppercase tracking-wide">
            Dịch vụ theo ngành nghề
          </h2>
          <span class="text-[11px] text-slate-500 hidden sm:inline">Spa • Quán Cafe • Shop thời trang • Công ty</span>
        </div>
        <div id="grid-nganh-nghe" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-3 sm:gap-4"></div>
      </section>

    </div>

    <!-- =================================================================== -->
    <!-- DỰ ÁN ĐÃ LÀM (4 CÔNG TRÌNH TIÊU BIỂU)                               -->
    <!-- =================================================================== -->
    <section id="du-an" class="py-8 sm:py-10 bg-brand-surface border-y border-slate-200">
      <div class="hdp-container">
        <div class="flatsome-section-title">
          <h2 class="text-xs sm:text-sm md:text-base font-bold text-brand-navy uppercase tracking-wide">
            Dự án đã làm
          </h2>
          <span class="text-[11px] text-slate-500 hidden sm:inline">Thi công thực tế tại Đà Nẵng &amp; khu vực lân cận</span>
        </div>
        <div id="grid-du-an" class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4"></div>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- GIỚI THIỆU NGẮN GỌN (DỄ TÁI TẠO TRÊN UX BUILDER FLATSOME)           -->
    <!-- =================================================================== -->
    <section id="gioi-thieu" class="py-8 sm:py-10 bg-white">
      <div class="hdp-container">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center bg-brand-surface rounded-2xl border border-slate-200 p-5 sm:p-8">
          <div class="lg:col-span-7 space-y-3">
            <h2 class="text-base sm:text-xl font-extrabold text-brand-navy uppercase">
              Về Quảng Cáo Nội Thất Hoàng Đại Phát
            </h2>
            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
              Tọa lạc tại <strong>113/50 Hoàng Văn Thái, Hòa Khánh, Đà Nẵng</strong>, <strong>Quảng Cáo Nội Thất Hoàng Đại Phát</strong> là đơn vị trực tiếp thiết kế, gia công và thi công trọn gói các hạng mục bảng hiệu quảng cáo, ốp mặt dựng Aluminium, chữ nổi Inox – Mica, hộp đèn LED, vách ngăn CNC và trang trí nội ngoại thất cho cửa hàng, spa, quán cafe, showroom và doanh nghiệp.
            </p>
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 pt-2">
              <div class="bg-white p-3 rounded-xl border border-slate-200 text-center">
                <p class="text-base sm:text-lg font-extrabold text-brand-goldDark">100%</p>
                <p class="text-[11px] text-slate-600 mt-0.5">Gia công tại xưởng</p>
              </div>
              <div class="bg-white p-3 rounded-xl border border-slate-200 text-center">
                <p class="text-base sm:text-lg font-extrabold text-brand-goldDark">Miễn phí</p>
                <p class="text-[11px] text-slate-600 mt-0.5">Khảo sát &amp; tư vấn</p>
              </div>
              <div class="bg-white p-3 rounded-xl border border-slate-200 text-center">
                <p class="text-base sm:text-lg font-extrabold text-brand-goldDark">Đúng hẹn</p>
                <p class="text-[11px] text-slate-600 mt-0.5">Thi công nhanh gọn</p>
              </div>
              <div class="bg-white p-3 rounded-xl border border-slate-200 text-center">
                <p class="text-base sm:text-lg font-extrabold text-brand-goldDark">12-24 Tháng</p>
                <p class="text-[11px] text-slate-600 mt-0.5">Bảo hành tận tâm</p>
              </div>
            </div>
          </div>
          <div class="lg:col-span-5 grid grid-cols-2 gap-3">
            <div class="rounded-xl overflow-hidden aspect-[4/3] border border-slate-200 bg-white">
              <img
                src="https://lh3.googleusercontent.com/d/1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc=w700"
                data-drive-id="1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc"
                referrerpolicy="no-referrer"
                alt="Thi công mặt dựng Alu Hoàng Đại Phát"
                class="w-full h-full object-cover"
                onerror="handleDriveImageError(this, 'Thi công Alu')"
              >
            </div>
            <div class="rounded-xl overflow-hidden aspect-[4/3] border border-slate-200 bg-white">
              <img
                src="https://lh3.googleusercontent.com/d/1PJ9_XZlkv3TxRKt6_VQ69kOn0x-ayG3u=w700"
                data-drive-id="1PJ9_XZlkv3TxRKt6_VQ69kOn0x-ayG3u"
                referrerpolicy="no-referrer"
                alt="Gia công vách ngăn CNC Hoàng Đại Phát"
                class="w-full h-full object-cover"
                onerror="handleDriveImageError(this, 'Vách CNC')"
              >
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- BẢNG GIÁ THAM KHẢO                                                  -->
    <!-- =================================================================== -->
    <section id="bang-gia" class="py-8 sm:py-10 bg-brand-surface border-t border-slate-200">
      <div class="hdp-container">
        <div class="flatsome-section-title">
          <h2 class="text-xs sm:text-sm md:text-base font-bold text-brand-navy uppercase tracking-wide">
            Bảng giá thi công tham khảo
          </h2>
          <a href="#bao-gia-form" class="text-xs font-semibold text-brand-red hover:underline">Nhận báo giá chi tiết &rarr;</a>
        </div>

        <div class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm">
          <div class="overflow-x-auto">
            <table class="w-full text-left border-collapse text-xs sm:text-sm">
              <thead>
                <tr class="bg-brand-navy text-white">
                  <th class="py-3 px-3 sm:px-4 font-semibold">Hạng mục thi công</th>
                  <th class="py-3 px-3 sm:px-4 font-semibold">Quy cách / Vật liệu</th>
                  <th class="py-3 px-3 sm:px-4 font-semibold whitespace-nowrap">Đơn giá tham khảo</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-slate-200">
                <tr class="hover:bg-slate-50">
                  <td class="py-2.5 px-3 sm:px-4 font-semibold text-brand-navy">Ốp mặt dựng Alu (Aluminium)</td>
                  <td class="py-2.5 px-3 sm:px-4 text-slate-600">Khung sắt hộp mạ kẽm, tấm Alu Alcorest/Trieuchen ngoài trời 3mm</td>
                  <td class="py-2.5 px-3 sm:px-4 font-bold text-brand-red whitespace-nowrap">480.000đ - 680.000đ /m²</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-2.5 px-3 sm:px-4 font-semibold text-brand-navy">Chữ nổi Mica viền Inox có LED</td>
                  <td class="py-2.5 px-3 sm:px-4 text-slate-600">Mặt Mica Đài Loan 3mm, hông Inox vàng gương 304, LED Hàn Quốc</td>
                  <td class="py-2.5 px-3 sm:px-4 font-bold text-brand-red whitespace-nowrap">2.800.000đ - 4.200.000đ /m²</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-2.5 px-3 sm:px-4 font-semibold text-brand-navy">Chữ nổi Inox vàng đồng 304</td>
                  <td class="py-2.5 px-3 sm:px-4 text-slate-600">Inox 304 dày 1mm cắt laser hàn kín, chống gỉ sét ngoài trời</td>
                  <td class="py-2.5 px-3 sm:px-4 font-bold text-brand-red whitespace-nowrap">3.200.000đ - 4.800.000đ /m²</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-2.5 px-3 sm:px-4 font-semibold text-brand-navy">Hộp đèn bạt Hiflex / Hộp đèn hút nổi</td>
                  <td class="py-2.5 px-3 sm:px-4 text-slate-600">Khung nhôm/sắt chống gỉ, nguồn LED siêu sáng chống nước</td>
                  <td class="py-2.5 px-3 sm:px-4 font-bold text-brand-red whitespace-nowrap">650.000đ - 1.350.000đ /sp</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-2.5 px-3 sm:px-4 font-semibold text-brand-navy">Đèn Neon Sign LED &amp; Biển LED ma trận</td>
                  <td class="py-2.5 px-3 sm:px-4 text-slate-600">LED Neon silicon uốn theo mẫu thiết kế, mạch điều khiển wifi</td>
                  <td class="py-2.5 px-3 sm:px-4 font-bold text-brand-red whitespace-nowrap">950.000đ - 4.500.000đ /m²</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-2.5 px-3 sm:px-4 font-semibold text-brand-navy">Vách ngăn CNC &amp; Tranh dán tường 3D</td>
                  <td class="py-2.5 px-3 sm:px-4 text-slate-600">Gỗ MDF chống ẩm / tấm nhựa PVC cắt CNC sắc nét, in UV sắc màu</td>
                  <td class="py-2.5 px-3 sm:px-4 font-bold text-brand-red whitespace-nowrap">320.000đ - 1.250.000đ /m²</td>
                </tr>
              </tbody>
            </table>
          </div>
          <div class="px-4 py-2.5 bg-brand-goldLight text-[11px] sm:text-xs text-slate-700 border-t border-brand-gold/20">
            * Lưu ý: Đơn giá thực tế phụ thuộc vào kích thước, vị trí lắp đặt và chất liệu lựa chọn. Liên hệ hotline <strong>0906.659.773</strong> để được khảo sát miễn phí tại Đà Nẵng.
          </div>
        </div>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- DANH MỤC CÁC BÀI VIẾT TRANG CHỦ (TIN TỨC & KINH NGHIỆM)             -->
    <!-- =================================================================== -->
    <section id="tin-tuc" class="py-8 sm:py-10 bg-white border-t border-slate-200">
      <div class="hdp-container">
        <div class="flatsome-section-title">
          <h2 class="text-xs sm:text-sm md:text-base font-bold text-brand-navy uppercase tracking-wide">
            Tin tức &amp; Kiến thức bảng hiệu
          </h2>
          <div class="hidden sm:flex items-center gap-2 text-[11px]">
            <button type="button" onclick="filterPosts('all')" class="post-cat-btn font-bold text-brand-navy underline">Tất cả</button>
            <span class="text-slate-300">|</span>
            <button type="button" onclick="filterPosts('Kinh nghiệm')" class="post-cat-btn text-slate-500 hover:text-brand-navy">Kinh nghiệm</button>
            <span class="text-slate-300">|</span>
            <button type="button" onclick="filterPosts('Tư vấn vật liệu')" class="post-cat-btn text-slate-500 hover:text-brand-navy">Tư vấn vật liệu</button>
            <span class="text-slate-300">|</span>
            <button type="button" onclick="filterPosts('Xu hướng thiết kế')" class="post-cat-btn text-slate-500 hover:text-brand-navy">Xu hướng thiết kế</button>
          </div>
        </div>

        <div id="blog-posts-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ + FANPAGE + GOOGLE MAPS            -->
    <!-- =================================================================== -->
    <section id="bao-gia-form" class="py-8 sm:py-10 bg-brand-surface border-t border-slate-200">
      <div class="hdp-container space-y-8">

        <!-- HÀNG 1: FORM YÊU CẦU TƯ VẤN & BÁO GIÁ NHANH -->
        <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
          <div class="grid grid-cols-1 lg:grid-cols-12">
            <div class="lg:col-span-5 bg-brand-navy text-white p-6 sm:p-8 flex flex-col justify-between">
              <div class="space-y-3">
                <p class="text-[11px] font-bold uppercase tracking-widest text-brand-gold">Đăng ký tư vấn miễn phí</p>
                <h2 class="text-lg sm:text-2xl font-extrabold leading-snug">
                  Gửi Yêu Cầu &amp; Nhận Báo Giá Trực Tiếp Tại Xưởng
                </h2>
                <p class="text-xs sm:text-sm text-slate-300 leading-relaxed">
                  Để lại thông tin hạng mục bạn cần làm. Đội ngũ kỹ thuật <strong>Hoàng Đại Phát</strong> sẽ gọi lại tư vấn chất liệu tối ưu chi phí và hẹn lịch đo đạc tận nơi tại Đà Nẵng.
                </p>
              </div>
              <div class="mt-6 pt-5 border-t border-white/15 space-y-2 text-xs sm:text-sm">
                <p class="flex items-start gap-2.5">
                  <i class="fa-solid fa-location-dot text-brand-gold mt-1"></i>
                  <span>113/50 Hoàng Văn Thái, Hòa Khánh, Đà Nẵng</span>
                </p>
                <p class="flex items-center gap-2.5">
                  <i class="fa-solid fa-phone text-brand-gold"></i>
                  <a href="tel:0906659773" class="font-bold text-white hover:text-brand-gold">0906.659.773</a>
                </p>
                <p class="flex items-center gap-2.5">
                  <i class="fa-solid fa-globe text-brand-gold"></i>
                  <span>hoangdaiphat.com</span>
                </p>
              </div>
            </div>

            <div class="lg:col-span-7 p-6 sm:p-8">
              <form id="quote-form" onsubmit="handleQuoteSubmit(event)" class="space-y-4">
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <div>
                    <label for="q-name" class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên *</label>
                    <input id="q-name" type="text" required placeholder="Nhập họ tên của bạn"
                      class="w-full h-10 px-3 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-gold">
                  </div>
                  <div>
                    <label for="q-phone" class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                    <input id="q-phone" type="tel" required placeholder="VD: 0906.659.773"
                      class="w-full h-10 px-3 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-gold">
                  </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <div>
                    <label for="q-service" class="block text-xs font-semibold text-slate-700 mb-1">Loại bảng hiệu / Dịch vụ</label>
                    <select id="q-service"
                      class="w-full h-10 px-3 text-sm border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-brand-gold">
                      <option value="Bảng hiệu chữ nổi (Mica / Inox / Alu / Tôn)">Bảng hiệu chữ nổi (Mica / Inox / Alu / Tôn)</option>
                      <option value="Bảng hiệu hộp đèn (Hiflex / Hút nổi / LED vẫy)">Bảng hiệu hộp đèn (Hiflex / Hút nổi / LED vẫy)</option>
                      <option value="Bảng hiệu LED ma trận / Neon Sign / Màn hình LED">Bảng hiệu LED ma trận / Neon Sign / Màn hình LED</option>
                      <option value="Ốp mặt dựng Alu / Vách ngăn CNC / Tranh 3D">Ốp mặt dựng Alu / Vách ngăn CNC / Tranh 3D</option>
                      <option value="Bảng hiệu trọn gói Spa / Cafe / Shop / Công ty">Bảng hiệu trọn gói Spa / Cafe / Shop / Công ty</option>
                      <option value="Backdrop lễ tân / Văn phòng">Backdrop lễ tân / Văn phòng</option>
                    </select>
                  </div>
                  <div>
                    <label for="q-size" class="block text-xs font-semibold text-slate-700 mb-1">Kích thước dự kiến (nếu có)</label>
                    <input id="q-size" type="text" placeholder="VD: Ngang 4m x Cao 1.2m"
                      class="w-full h-10 px-3 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-gold">
                  </div>
                </div>

                <div>
                  <label for="q-note" class="block text-xs font-semibold text-slate-700 mb-1">Mô tả yêu cầu &amp; địa chỉ thi công</label>
                  <textarea id="q-note" rows="3" placeholder="Nhập nội dung cần tư vấn, mẫu bảng hiệu mong muốn hoặc khu vực thi công tại Đà Nẵng..."
                    class="w-full p-3 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-gold"></textarea>
                </div>

                <div id="quote-feedback" class="hidden p-3 rounded-lg text-xs sm:text-sm font-medium"></div>

                <div class="flex flex-wrap items-center justify-between gap-3">
                  <button type="submit"
                    class="px-6 py-2.5 rounded-lg bg-brand-navy hover:bg-brand-gold hover:text-brand-navy text-white text-xs sm:text-sm font-bold transition shadow-sm">
                    <i class="fa-solid fa-paper-plane mr-1.5"></i>Gửi Yêu Cầu Báo Giá
                  </button>
                  <span class="text-[11px] text-slate-500">Phản hồi nhanh trong 15 phút giờ hành chính</span>
                </div>
              </form>
            </div>
          </div>
        </div>

        <!-- HÀNG 2: ĐƯA GOOGLE MAPS & FANPAGE FACEBOOK RA NGOÀI TRANG CHỦ -->
        <div id="lien-he" class="grid grid-cols-1 lg:grid-cols-12 gap-6">

          <!-- Cột Trái: Bản đồ Google Maps (113/50 Hoàng Văn Thái, Hòa Khánh, Đà Nẵng) -->
          <div class="lg:col-span-7 bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
            <div class="px-4 py-3 border-b border-slate-100 flex items-center justify-between gap-2">
              <div class="flex items-center gap-2 min-w-0">
                <i class="fa-solid fa-map-location-dot text-brand-red shrink-0"></i>
                <h3 class="text-xs sm:text-sm font-bold text-brand-navy uppercase truncate">
                  Bản đồ chỉ đường - 113/50 Hoàng Văn Thái, Hòa Khánh, Đà Nẵng
                </h3>
              </div>
              <a href="https://www.google.com/maps/search/?api=1&query=113%2F50+Ho%C3%A0ng+V%C4%83n+Th%C3%A1i%2C+H%C3%B2a+Kh%C3%A1nh%2C+%C4%90%C3%A0+N%E1%BA%B5ng"
                target="_blank" rel="noopener noreferrer"
                class="text-[11px] font-semibold text-brand-goldDark hover:underline whitespace-nowrap shrink-0">
                Mở Google Maps &rarr;
              </a>
            </div>
            <div class="w-full h-[320px] sm:h-[360px] bg-slate-100">
              <iframe
                title="Bản đồ Quảng Cáo Nội Thất Hoàng Đại Phát - 113/50 Hoàng Văn Thái, Hòa Khánh, Đà Nẵng"
                src="https://maps.google.com/maps?q=113%2F50%20Ho%C3%A0ng%20V%C4%83n%20Th%C3%A1i%2C%20H%C3%B2a%20Kh%C3%A1nh%2C%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                width="100%"
                height="100%"
                style="border:0;"
                allowfullscreen=""
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade">
              </iframe>
            </div>
          </div>

          <!-- Cột Phải: Fanpage Facebook chính thức ra ngoài trang chủ -->
          <div class="lg:col-span-5 bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
            <div class="px-4 py-3 border-b border-slate-100 flex items-center justify-between gap-2">
              <div class="flex items-center gap-2 min-w-0">
                <i class="fa-brands fa-facebook text-[#1877F2] text-base shrink-0"></i>
                <h3 class="text-xs sm:text-sm font-bold text-brand-navy uppercase truncate">
                  Fanpage Quảng Cáo Nội Thất Hoàng Đại Phát
                </h3>
              </div>
              <a href="https://www.facebook.com/banghieuquangcaonoithatHoangdaiphat"
                target="_blank" rel="noopener noreferrer"
                class="text-[11px] font-semibold text-[#1877F2] hover:underline whitespace-nowrap shrink-0">
                Theo dõi &rarr;
              </a>
            </div>

            <!-- Khung nhúng Fanpage + Thẻ liên kết trực tiếp đảm bảo luôn hiển thị đẹp -->
            <div class="p-4 flex-1 flex flex-col justify-between gap-4">
              <div class="w-full overflow-hidden rounded-xl border border-slate-200 bg-slate-50 flex justify-center">
                <iframe
                  title="Fanpage Quảng Cáo Nội Thất Hoàng Đại Phát"
                  src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2FbanghieuquangcaonoithatHoangdaiphat&tabs=timeline&width=440&height=230&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                  width="440"
                  height="230"
                  style="border:none;overflow:hidden;max-width:100%;"
                  scrolling="no"
                  frameborder="0"
                  allowfullscreen="true"
                  allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share">
                </iframe>
              </div>

              <!-- Thẻ giới thiệu nhanh Fanpage giúp khách bấm xem ngay trên mọi trình duyệt -->
              <div class="flex items-center justify-between gap-3 p-3 rounded-xl bg-slate-50 border border-slate-200">
                <div class="flex items-center gap-3 min-w-0">
                  <img
                    src="https://lh3.googleusercontent.com/d/1ARismTy5ooNf976FGB7alzI1ZjmMyodx=w200"
                    data-drive-id="1ARismTy5ooNf976FGB7alzI1ZjmMyodx"
                    referrerpolicy="no-referrer"
                    alt="Fanpage Hoàng Đại Phát"
                    class="w-11 h-11 rounded-lg object-contain bg-white border border-slate-200 p-1 shrink-0"
                    onerror="handleDriveImageError(this, 'HĐP')"
                  >
                  <div class="min-w-0">
                    <p class="text-xs font-bold text-brand-navy truncate">Quảng Cáo Nội Thất Hoàng Đại Phát</p>
                    <p class="text-[11px] text-slate-500 truncate">facebook.com/banghieuquangcaonoithatHoangdaiphat</p>
                  </div>
                </div>
                <a href="https://www.facebook.com/banghieuquangcaonoithatHoangdaiphat" target="_blank" rel="noopener noreferrer"
                  class="px-3 py-1.5 rounded-lg bg-[#1877F2] hover:bg-blue-700 text-white text-[11px] font-semibold whitespace-nowrap shrink-0 transition">
                  <i class="fa-brands fa-facebook-f mr-1"></i>Xem trang
                </a>
              </div>
            </div>
          </div>

        </div>
      </div>
    </section>

  </main>

  <!-- ===================================================================== -->
  <!-- FOOTER CHUẨN FLATSOME (4 CỘT GỌN GÀNG)                                -->
  <!-- ===================================================================== -->
  <footer class="bg-brand-navy text-slate-200 pt-10 pb-20 sm:pb-10">
    <div class="hdp-container">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8 pb-8 border-b border-white/10">

        <!-- Cột 1: Thông tin công ty -->
        <div class="space-y-3">
          <div class="inline-block bg-white p-1.5 rounded-lg">
            <img
              src="https://lh3.googleusercontent.com/d/1ARismTy5ooNf976FGB7alzI1ZjmMyodx=w320"
              data-drive-id="1ARismTy5ooNf976FGB7alzI1ZjmMyodx"
              referrerpolicy="no-referrer"
              alt="Logo Hoàng Đại Phát"
              class="h-8 w-auto object-contain"
              onerror="handleDriveImageError(this, 'HOÀNG ĐẠI PHÁT')"
            >
          </div>
          <p class="text-xs text-slate-300 leading-relaxed">
            <strong>Quảng Cáo Nội Thất Hoàng Đại Phát</strong> – Chuyên tư vấn, thiết kế và thi công bảng hiệu quảng cáo, chữ nổi, hộp đèn LED, ốp Alu và nội thất CNC uy tín tại Đà Nẵng.
          </p>
        </div>

        <!-- Cột 2: Liên hệ -->
        <div class="space-y-2.5 text-xs">
          <h4 class="text-xs font-bold uppercase tracking-wider text-brand-gold">Thông tin liên hệ</h4>
          <p class="flex items-start gap-2">
            <i class="fa-solid fa-location-dot text-brand-gold mt-0.5"></i>
            <span>113/50 Hoàng Văn Thái, Hòa Khánh, Đà Nẵng</span>
          </p>
          <p class="flex items-center gap-2">
            <i class="fa-solid fa-phone text-brand-gold"></i>
            <a href="tel:0906659773" class="hover:text-brand-gold font-semibold">0906.659.773</a>
          </p>
          <p class="flex items-center gap-2">
            <i class="fa-solid fa-globe text-brand-gold"></i>
            <a href="https://hoangdaiphat.com" class="hover:text-brand-gold">hoangdaiphat.com</a>
          </p>
          <p class="flex items-center gap-2">
            <i class="fa-brands fa-facebook text-brand-gold"></i>
            <a href="https://www.facebook.com/banghieuquangcaonoithatHoangdaiphat" target="_blank" rel="noopener noreferrer" class="hover:text-brand-gold">
              Fanpage Hoàng Đại Phát
            </a>
          </p>
        </div>

        <!-- Cột 3: Danh mục dịch vụ -->
        <div class="space-y-2 text-xs">
          <h4 class="text-xs font-bold uppercase tracking-wider text-brand-gold">Dịch vụ chính</h4>
          <ul class="space-y-1.5 text-slate-300">
            <li><a href="#nhom-chu-noi" class="hover:text-brand-gold">Bảng hiệu chữ nổi Mica, Inox, Alu</a></li>
            <li><a href="#nhom-hop-den" class="hover:text-brand-gold">Bảng hiệu hộp đèn Hiflex, Hút nổi, LED vẫy</a></li>
            <li><a href="#nhom-led" class="hover:text-brand-gold">Bảng hiệu LED ma trận, Neon Sign, Màn hình LED</a></li>
            <li><a href="#nhom-mat-dung" class="hover:text-brand-gold">Ốp mặt dựng Alu, Vách ngăn CNC, Tranh 3D</a></li>
            <li><a href="#nhom-nganh-nghe" class="hover:text-brand-gold">Thi công bảng hiệu Spa, Cafe, Shop, Công ty</a></li>
          </ul>
        </div>

        <!-- Cột 4: Liên kết nhanh -->
        <div class="space-y-2 text-xs">
          <h4 class="text-xs font-bold uppercase tracking-wider text-brand-gold">Hỗ trợ khách hàng</h4>
          <ul class="space-y-1.5 text-slate-300">
            <li><a href="#gioi-thieu" class="hover:text-brand-gold">Giới thiệu xưởng gia công</a></li>
            <li><a href="#du-an" class="hover:text-brand-gold">Dự án đã hoàn thiện</a></li>
            <li><a href="#bang-gia" class="hover:text-brand-gold">Bảng giá tham khảo</a></li>
            <li><a href="#tin-tuc" class="hover:text-brand-gold">Tin tức &amp; kinh nghiệm làm bảng hiệu</a></li>
            <li><a href="#bao-gia-form" class="hover:text-brand-gold">Gửi yêu cầu khảo sát &amp; báo giá</a></li>
          </ul>
        </div>

      </div>

      <div class="pt-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-[11px] text-slate-400">
        <p>&copy; 2026 Quảng Cáo Nội Thất Hoàng Đại Phát (hoangdaiphat.com). All rights reserved.</p>
        <p>Địa chỉ: 113/50 Hoàng Văn Thái, Hòa Khánh, Đà Nẵng</p>
      </div>
    </div>
  </footer>

  <!-- ===================================================================== -->
  <!-- CỤM NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE (PC & MOBILE)        -->
  <!-- ===================================================================== -->
  <div class="fixed bottom-4 right-3 sm:bottom-6 sm:right-5 z-[65] flex flex-col items-end gap-2.5">

    <!-- Nút Zalo -->
    <a href="https://zalo.me/0906659773" target="_blank" rel="noopener noreferrer" aria-label="Chat Zalo Hoàng Đại Phát"
      class="group flex items-center gap-2 bg-[#0068FF] hover:bg-blue-700 text-white rounded-full p-2.5 sm:px-3.5 sm:py-2.5 shadow-lg transition">
      <span class="w-6 h-6 rounded-full bg-white text-[#0068FF] font-extrabold text-[11px] flex items-center justify-center shrink-0">Zalo</span>
      <span class="hidden sm:inline text-xs font-bold whitespace-nowrap">Chat Zalo</span>
    </a>

    <!-- Nút Facebook -->
    <a href="https://www.facebook.com/banghieuquangcaonoithatHoangdaiphat" target="_blank" rel="noopener noreferrer" aria-label="Fanpage Facebook Hoàng Đại Phát"
      class="group flex items-center gap-2 bg-[#1877F2] hover:bg-blue-800 text-white rounded-full p-2.5 sm:px-3.5 sm:py-2.5 shadow-lg transition">
      <span class="w-6 h-6 rounded-full bg-white/15 flex items-center justify-center shrink-0">
        <i class="fa-brands fa-facebook-f text-sm"></i>
      </span>
      <span class="hidden sm:inline text-xs font-bold whitespace-nowrap">Facebook</span>
    </a>

    <!-- Nút Hotline nổi bật -->
    <a href="tel:0906659773" aria-label="Gọi Hotline 0906.659.773"
      class="hotline-pulse flex items-center gap-2 bg-brand-red hover:bg-red-800 text-white rounded-full px-3 py-2.5 sm:px-4 sm:py-2.5 shadow-xl transition">
      <span class="w-6 h-6 rounded-full bg-white/20 flex items-center justify-center shrink-0">
        <i class="fa-solid fa-phone-volume text-xs"></i>
      </span>
      <span class="text-xs font-extrabold whitespace-nowrap">0906.659.773</span>
    </a>

  </div>

  <!-- ===================================================================== -->
  <!-- MODAL CHI TIẾT SẢN PHẨM / DỰ ÁN (QUICK VIEW CHUẨN FLATSOME)           -->
  <!-- ===================================================================== -->
  <div id="product-modal" class="fixed inset-0 z-[80] hidden items-center justify-center bg-black/60 p-3 sm:p-4" onclick="closeProductModal(event)">
    <div class="bg-white rounded-2xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl border border-slate-200" onclick="event.stopPropagation()">
      <div class="flex items-center justify-between px-4 py-3 border-b border-slate-100 sticky top-0 bg-white z-10">
        <span id="modal-category" class="text-[11px] font-bold uppercase text-brand-goldDark">Danh mục</span>
        <button type="button" onclick="closeProductModal()" class="w-8 h-8 rounded-lg hover:bg-slate-100 flex items-center justify-center text-slate-500">
          <i class="fa-solid fa-xmark text-base"></i>
        </button>
      </div>
      <div class="p-4 sm:p-6 grid grid-cols-1 sm:grid-cols-2 gap-5">
        <div class="relative rounded-xl overflow-hidden bg-slate-100 border border-slate-200 aspect-square">
          <span id="modal-discount" class="absolute top-2.5 left-2.5 z-10 px-2 py-1 rounded-full bg-brand-red text-white text-[11px] font-bold"></span>
          <img id="modal-img" src="" alt="" referrerpolicy="no-referrer" class="w-full h-full object-cover">
        </div>
        <div class="flex flex-col justify-between space-y-4">
          <div class="space-y-2.5">
            <h3 id="modal-title" class="text-base sm:text-lg font-bold text-brand-navy leading-snug"></h3>
            <div class="flex items-baseline gap-2.5">
              <span id="modal-old-price" class="text-xs text-slate-400 line-through"></span>
              <span id="modal-price" class="text-lg font-extrabold text-brand-red"></span>
            </div>
            <p id="modal-desc" class="text-xs sm:text-sm text-slate-600 leading-relaxed"></p>
            <ul class="text-xs text-slate-600 space-y-1 pt-1">
              <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Khảo sát &amp; lên thiết kế 2D/3D tận nơi tại Đà Nẵng</li>
              <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Gia công sắc nét tại xưởng 113/50 Hoàng Văn Thái</li>
              <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Bảo hành kỹ thuật &amp; hệ thống LED 12 - 24 tháng</li>
            </ul>
          </div>
          <div class="flex flex-col gap-2 pt-2">
            <button id="modal-add-cart" type="button"
              class="w-full py-2.5 rounded-lg bg-brand-navy hover:bg-brand-gold hover:text-brand-navy text-white text-xs sm:text-sm font-bold transition">
              <i class="fa-solid fa-cart-plus mr-1.5"></i>Thêm vào giỏ báo giá
            </button>
            <a href="https://zalo.me/0906659773" target="_blank" rel="noopener noreferrer"
              class="w-full py-2.5 rounded-lg bg-[#0068FF] hover:bg-blue-700 text-white text-center text-xs sm:text-sm font-bold transition">
              Tư vấn nhanh qua Zalo: 0906.659.773
            </a>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- MODAL ĐỌC BÀI VIẾT TIN TỨC                                            -->
  <!-- ===================================================================== -->
  <div id="article-modal" class="fixed inset-0 z-[80] hidden items-center justify-center bg-black/60 p-3 sm:p-4" onclick="closeArticleModal(event)">
    <div class="bg-white rounded-2xl max-w-2xl w-full max-h-[88vh] overflow-y-auto shadow-2xl border border-slate-200" onclick="event.stopPropagation()">
      <div class="flex items-center justify-between px-5 py-3.5 border-b border-slate-100 sticky top-0 bg-white z-10">
        <span id="art-cat" class="text-[11px] font-bold uppercase text-brand-goldDark"></span>
        <button type="button" onclick="closeArticleModal()" class="w-8 h-8 rounded-lg hover:bg-slate-100 flex items-center justify-center text-slate-500">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <div class="p-5 sm:p-6 space-y-4">
        <h3 id="art-title" class="text-lg sm:text-xl font-extrabold text-brand-navy leading-snug"></h3>
        <p id="art-meta" class="text-xs text-slate-400"></p>
        <div class="rounded-xl overflow-hidden aspect-[16/9] bg-slate-100">
          <img id="art-img" src="" alt="" referrerpolicy="no-referrer" class="w-full h-full object-cover">
        </div>
        <div id="art-body" class="text-xs sm:text-sm text-slate-700 leading-relaxed space-y-3"></div>
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- NGĂN KÉO GIỎ HÀNG BÁO GIÁ (CART DRAWER CHUẨN FLATSOME)                -->
  <!-- ===================================================================== -->
  <div id="cart-overlay" class="fixed inset-0 bg-black/50 z-[75] hidden" onclick="toggleCartDrawer(false)"></div>
  <aside id="cart-drawer"
    class="fixed top-0 right-0 bottom-0 w-[340px] max-w-[90vw] bg-white z-[80] translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
    <div class="flex items-center justify-between px-4 py-3.5 bg-brand-navy text-white">
      <span class="text-xs font-bold uppercase tracking-wider">Giỏ Hàng / Danh Sách Báo Giá</span>
      <button type="button" onclick="toggleCartDrawer(false)" class="w-8 h-8 flex items-center justify-center rounded-lg hover:bg-white/10">
        <i class="fa-solid fa-xmark"></i>
      </button>
    </div>
    <div id="cart-items-container" class="flex-1 overflow-y-auto p-4 space-y-3">
      <p class="text-xs text-slate-500 text-center py-8">Chưa có sản phẩm nào trong giỏ.</p>
    </div>
    <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
      <div class="flex items-center justify-between text-sm font-bold">
        <span class="text-slate-700">Tạm tính:</span>
        <span id="cart-total-price" class="text-brand-red">0đ</span>
      </div>
      <button type="button" onclick="proceedCartToQuote()"
        class="w-full py-2.5 rounded-lg bg-brand-navy hover:bg-brand-gold hover:text-brand-navy text-white text-xs font-bold uppercase transition">
        Gửi danh sách nhận báo giá
      </button>
    </div>
  </aside>

  <!-- Thông báo Toast gọn nhẹ (không bao giờ dùng alert) -->
  <div id="hdp-toast"
    class="fixed bottom-20 left-1/2 -translate-x-1/2 z-[90] px-4 py-2.5 rounded-xl bg-brand-navy text-white text-xs font-semibold shadow-xl opacity-0 pointer-events-none transition-opacity duration-300 whitespace-nowrap">
  </div>

  <!-- ===================================================================== -->
  <!-- JAVASCRIPT: DỮ LIỆU SẢN PHẨM, DỰ ÁN, BÀI VIẾT, SLIDER & TƯƠNG TÁC     -->
  <!-- ===================================================================== -->
  <script>
    // =========================================================================
    // 1. HÀM TẠO LINK ẢNH GOOGLE DRIVE ỔN ĐỊNH + FALLBACK TỰ ĐỘNG
    // =========================================================================
    function driveImgUrl(id, size = 800) {
      return `https://lh3.googleusercontent.com/d/${id}=w${size}`;
    }

    function handleDriveImageError(img, fallbackLabel) {
      const id = img.getAttribute('data-drive-id');
      const stage = img.getAttribute('data-fallback-stage') || '0';
      if (stage === '0' && id) {
        img.setAttribute('data-fallback-stage', '1');
        img.src = `https://drive.google.com/thumbnail?id=${id}&sz=w800`;
      } else {
        img.onerror = null;
        const text = encodeURIComponent(fallbackLabel || 'Hoang Dai Phat');
        img.src = `https://placehold.co/600x600/132238/D49B27?text=${text}`;
      }
    }

    // =========================================================================
    // 2. DỮ LIỆU SẢN PHẨM CHÍNH XÁC THEO DANH MỤC & ẢNH GOOGLE DRIVE
    // =========================================================================
    const PRODUCTS = [
      // --- Bảng hiệu chữ nổi ---
      {
        id: 'p1',
        group: 'chu-noi',
        category: 'Chữ nổi Mica',
        name: 'Chữ nổi mica vàng, viền inox vàng gương',
        driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
        oldPrice: 3800000,
        price: 3200000,
        unit: '/m²',
        discount: 16,
        desc: 'Chữ nổi mặt mica vàng Đài Loan kết hợp viền inox vàng gương 304 sắc nét, có tùy chọn gắn đèn LED sáng mặt hoặc không đèn, sang trọng và bền màu ngoài trời.'
      },
      {
        id: 'p2',
        group: 'chu-noi',
        category: 'Chữ nổi Inox',
        name: 'Chữ nổi inox vàng đồng 304',
        driveId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
        oldPrice: 4200000,
        price: 3600000,
        unit: '/m²',
        discount: 14,
        desc: 'Gia công chữ nổi inox 304 vàng đồng cao cấp (vàng gương, trắng xước, đồng xước), cắt laser chính xác, chống oxy hóa tuyệt đối trong điều kiện khí hậu biển Đà Nẵng.'
      },
      {
        id: 'p3',
        group: 'chu-noi',
        category: 'Chữ nổi Tôn',
        name: 'Chữ Tôn Sơn Tĩnh Điện',
        driveId: '1TshEeIrMXrAU_l5PWq8F-oRKmQSUlcOV',
        oldPrice: 2600000,
        price: 2150000,
        unit: '/m²',
        discount: 17,
        desc: 'Chữ nổi tôn mạ kẽm sơn tĩnh điện theo màu thương hiệu, kết cấu chắc chắn, chịu gió bão cực tốt, phù hợp làm bảng hiệu khổ lớn, nhà xưởng và tòa nhà.'
      },
      {
        id: 'p4',
        group: 'chu-noi',
        category: 'Chữ nổi Alu',
        name: 'Chữ nổi Alu',
        driveId: '11x4Xh18vRUX0F8TfJ6fsrQTIcqeaw48K',
        oldPrice: 1950000,
        price: 1650000,
        unit: '/m²',
        discount: 15,
        desc: 'Chữ nổi Aluminium nhẹ, bền, đa dạng màu sắc (vàng gương, đen bóng, trắng, đỏ...), chi phí tối ưu cho mặt tiền cửa hàng và công ty.'
      },

      // --- Bảng hiệu hộp đèn ---
      {
        id: 'p5',
        group: 'hop-den',
        category: 'Hộp đèn bạt Hiflex / 3M',
        name: 'Hộp đèn in bạt Hiflex',
        driveId: '1ZEvhtp7yak4WrE_QgIMjtqWc6b2pjO0i',
        oldPrice: 850000,
        price: 680000,
        unit: '/m²',
        discount: 20,
        desc: 'Hộp đèn khung sắt mạ kẽm căng bạt Hiflex xuyên sáng hoặc bạt 3M in UV sắc nét, chiếu sáng đồng đều ban đêm, giá thành tiết kiệm.'
      },
      {
        id: 'p6',
        group: 'hop-den',
        category: 'Hộp đèn Mica hút nổi',
        name: 'Hộp đèn hút nổi mica chữ nhật 40cmx60cm',
        driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
        oldPrice: 1250000,
        price: 990000,
        unit: '/bộ',
        discount: 21,
        desc: 'Hộp đèn mica hút nổi 2 mặt kích thước 40cm x 60cm (nhận làm tròn, vuông, elip theo yêu cầu), khung nhôm định hình bền đẹp, ánh sáng LED nổi bật.'
      },
      {
        id: 'p7',
        group: 'hop-den',
        category: 'Hộp đèn siêu mỏng',
        name: 'Hộp đèn siêu mỏng',
        driveId: '1yuCXyWds67pZro1BWb9Nutx4vB1TJnV_',
        oldPrice: 1500000,
        price: 1280000,
        unit: '/bộ',
        discount: 15,
        desc: 'Hộp đèn siêu mỏng (tranh điện) dày chỉ 1.5–2.5cm, hình ảnh in backlit film sắc nét, dễ thay thế nội dung menu cho quán cafe, spa, thang máy, showroom.'
      },
      {
        id: 'p8',
        group: 'hop-den',
        category: 'Hộp đèn LED vẫy',
        name: 'Hộp Đèn LED Vẫy',
        driveId: '1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8',
        oldPrice: 1850000,
        price: 1490000,
        unit: '/bộ',
        discount: 19,
        desc: 'Hộp đèn LED vẫy 2 mặt thu hút ánh nhìn người đi đường từ hai chiều, tiết kiệm điện năng, hiệu ứng nhấp nháy nổi bật giúp tăng khách ghé cửa hàng.'
      },

      // --- Bảng hiệu đèn LED & Điện tử ---
      {
        id: 'p9',
        group: 'led',
        category: 'LED ma trận',
        name: 'Biển LED ma trận',
        driveId: '1-IwyYV303hzGkMaMufQrhDC9A6xWaV0E',
        oldPrice: 4800000,
        price: 3950000,
        unit: '/m²',
        discount: 18,
        desc: 'Biển LED ma trận chạy chữ đổi nội dung dễ dàng qua điện thoại/wifi, độ sáng cao hiển thị rõ cả ban ngày, phù hợp nhà thuốc, ngân hàng, tiệm vàng, cửa hàng.'
      },
      {
        id: 'p10',
        group: 'led',
        category: 'Đèn LED Neon Sign',
        name: 'Thi công đèn Neon Sign LED',
        driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
        oldPrice: 1400000,
        price: 1150000,
        unit: '/bộ',
        discount: 18,
        desc: 'Đèn LED Neon Sign uốn chữ nghệ thuật theo logo hoặc slogan trên nền mica trong suốt, an toàn điện 12V, tạo điểm nhấn check-in cực đẹp cho quán cafe, bar, spa.'
      },
      {
        id: 'p11',
        group: 'led',
        category: 'Màn hình LED',
        name: 'Màn hình LED quảng cáo',
        driveId: '1USMMiH87hI6eHzomjhOg3mscwjYdpV3t',
        oldPrice: 14500000,
        price: 12500000,
        unit: '/m²',
        discount: 14,
        desc: 'Thi công màn hình LED quảng cáo trong nhà và ngoài trời (P2.5, P3, P4, P5...) trình chiếu video sắc nét, độ bền cao, hỗ trợ lắp đặt trọn gói tại Đà Nẵng.'
      },

      // --- Mặt dựng & Trang trí nội ngoại thất ---
      {
        id: 'p12',
        group: 'mat-dung',
        category: 'Ốp mặt dựng Alu',
        name: 'Thi công tấm ALu',
        driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
        oldPrice: 650000,
        price: 550000,
        unit: '/m²',
        discount: 15,
        desc: 'Thi công ốp tấm Aluminium (Alu) mặt tiền công trình, showroom, cửa hàng với khung xương sắt hộp kiên cố, đi ron keo thẩm mỹ, chống thấm và cách nhiệt tốt.'
      },
      {
        id: 'p13',
        group: 'mat-dung',
        category: 'Vách ngăn CNC / Laser',
        name: 'Vách ngăn CNC',
        driveId: '1PJ9_XZlkv3TxRKt6_VQ69kOn0x-ayG3u',
        oldPrice: 1350000,
        price: 1120000,
        unit: '/m²',
        discount: 17,
        desc: 'Cắt khắc vách ngăn CNC hoa văn tinh xảo trên gỗ MDF chống ẩm, tấm nhựa PVC, Alu trang trí phòng khách, văn phòng, spa, nhà hàng.'
      },
      {
        id: 'p14',
        group: 'mat-dung',
        category: 'Tranh dán tường & Decal',
        name: 'Tranh Dán Tường 3D',
        driveId: '1gEF5dyPZVWtx-t0U232AD8dkFRMuYv0Z',
        oldPrice: 420000,
        price: 340000,
        unit: '/m²',
        discount: 19,
        desc: 'In và thi công tranh dán tường 3D vải lụa kim tuyến, decal mờ dán kính văn phòng sắc nét, chống ẩm mốc, mang lại chiều sâu hiện đại cho không gian.'
      },

      // --- Dịch vụ theo ngành nghề ---
      {
        id: 'p15',
        group: 'nganh-nghe',
        category: 'Bảng hiệu Spa / Thẩm mỹ',
        name: 'Bảng Quảng Cáo Spa',
        driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
        oldPrice: 7500000,
        price: 6200000,
        unit: '/trọn gói',
        discount: 17,
        desc: 'Thiết kế & thi công bảng quảng cáo Spa, Thẩm mỹ viện sang trọng với chữ nổi inox vàng gương, nền Alu/thanh lam sóng và ánh sáng LED hắt chân tinh tế.'
      },
      {
        id: 'p16',
        group: 'nganh-nghe',
        category: 'Bảng hiệu Cafe / Nhà hàng',
        name: 'Bảng hiệu Quán Cafe',
        driveId: '1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC',
        oldPrice: 5800000,
        price: 4850000,
        unit: '/trọn gói',
        discount: 16,
        desc: 'Thi công bảng hiệu quán Cafe, Trà sữa, Nhà hàng phong cách hiện đại, vintage hoặc tối giản kết hợp hộp đèn vẫy và đèn Neon tạo dấu ấn riêng.'
      },
      {
        id: 'p17',
        group: 'nganh-nghe',
        category: 'Bảng hiệu Shop / Showroom',
        name: 'Bảng hiệu Shop thời trang',
        driveId: '1TCAAv9Svq_kbrKWU32xEGsK7FveSN614',
        oldPrice: 6800000,
        price: 5600000,
        unit: '/trọn gói',
        discount: 18,
        desc: 'Bảng hiệu shop thời trang, showroom mỹ phẩm – phụ kiện nổi bật chuẩn nhận diện thương hiệu, gia công tỉ mỉ từng đường nét chữ nổi.'
      },
      {
        id: 'p18',
        group: 'nganh-nghe',
        category: 'Bảng hiệu Công ty',
        name: 'Bảng hiệu Công ty',
        driveId: '1C0Z2-gJ7DzmXoYHUz5zqADlBntYW5nOY',
        oldPrice: 4500000,
        price: 3800000,
        unit: '/trọn gói',
        discount: 16,
        desc: 'Thi công bảng hiệu Công ty, Văn phòng, Nhà xưởng, biển tên inox ăn mòn/mica chuẩn quy định pháp lý và thể hiện sự chuyên nghiệp của doanh nghiệp.'
      }
    ];

    // =========================================================================
    // 3. DỮ LIỆU DỰ ÁN ĐÃ LÀM (4 HẠNG MỤC THỰC TẾ)
    // =========================================================================
    const PROJECTS = [
      {
        id: 'pr1',
        group: 'du-an',
        category: 'Bảng hiệu mặt tiền / Mặt dựng Alu',
        name: 'Quán sữa chua cô Tây',
        driveId: '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc',
        oldPrice: 9200000,
        price: 7800000,
        unit: '/công trình',
        discount: 15,
        desc: 'Dự án thi công trọn gói mặt dựng Alu kết hợp chữ nổi mica phát sáng mặt tiền cho Quán sữa chua cô Tây – nổi bật, thu hút khách hàng trẻ.'
      },
      {
        id: 'pr2',
        group: 'du-an',
        category: 'Hộp đèn / LED vẫy',
        name: 'Văn phòng bảo hiểm nhân thọ Hàn Quốc',
        driveId: '1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb',
        oldPrice: 6500000,
        price: 5500000,
        unit: '/công trình',
        discount: 15,
        desc: 'Hạng mục hộp đèn quảng cáo và hệ thống biển LED vẫy chuẩn nhận diện cho Văn phòng bảo hiểm nhân thọ Hàn Quốc tại Đà Nẵng.'
      },
      {
        id: 'pr3',
        group: 'du-an',
        category: 'Backdrop lễ tân / Văn phòng',
        name: 'Backdrop Quầy Lễ Tân',
        driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
        oldPrice: 8500000,
        price: 7200000,
        unit: '/công trình',
        discount: 15,
        desc: 'Thiết kế và thi công Backdrop Quầy Lễ Tân văn phòng sang trọng với logo chữ nổi gắn đèn hắt sáng, nâng tầm hình ảnh thương hiệu khi tiếp đón đối tác.'
      },
      {
        id: 'pr4',
        group: 'du-an',
        category: 'Chữ nổi nghệ thuật / Neon Sign',
        name: 'Chữ nổi nghệ thuật',
        driveId: '1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e',
        oldPrice: 4600000,
        price: 3900000,
        unit: '/công trình',
        discount: 15,
        desc: 'Hạng mục chữ nổi nghệ thuật kết hợp ánh sáng Neon Sign trang trí không gian kinh doanh ấn tượng, gia công trực tiếp tại xưởng Hoàng Đại Phát.'
      }
    ];

    // =========================================================================
    // 4. DỮ LIỆU BÀI VIẾT TIN TỨC TRANG CHỦ
    // =========================================================================
    const BLOG_POSTS = [
      {
        id: 'b1',
        category: 'Kinh nghiệm',
        date: '15/12/2026',
        title: 'Kinh nghiệm chọn bảng hiệu chữ nổi Mica hay Inox bền đẹp tại Đà Nẵng',
        excerpt: 'So sánh độ bền, tính thẩm mỹ và chi phí giữa chữ nổi Mica viền Inox và Inox 304 nguyên khối trong khí hậu nắng gió miền Trung.',
        driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
        content: `
          <p>Tại Đà Nẵng với đặc thù khí hậu nắng gắt và hơi muối biển, việc chọn vật liệu làm bảng hiệu quyết định trực tiếp đến tuổi thọ mặt tiền kinh doanh.</p>
          <p><strong>1. Chữ nổi Mica mặt sáng, viền Inox 304:</strong> Là lựa chọn hàng đầu cho cửa hàng mở cửa buổi tối như Spa, Shop thời trang, Quán Cafe. Mặt mica xuyên sáng giúp LED phát huy tối đa hiệu quả, trong khi hông Inox 304 chống gỉ sét và tạo độ bóng sang trọng.</p>
          <p><strong>2. Chữ nổi Inox vàng đồng 304:</strong> Phù hợp cho văn phòng công ty, thẩm mỹ viện cao cấp, showroom yêu thích vẻ đẹp đẳng cấp, bền bỉ trên 7–10 năm.</p>
          <p>Liên hệ <strong>Hoàng Đại Phát (0906.659.773)</strong> để xem mẫu vật liệu thực tế trước khi thi công.</p>
        `
      },
      {
        id: 'b2',
        category: 'Tư vấn vật liệu',
        date: '10/12/2026',
        title: 'Ốp mặt dựng Alu ngoài trời: Nên chọn độ dày nhôm bao nhiêu?',
        excerpt: 'Hướng dẫn phân biệt tấm Alu trong nhà và ngoài trời (PVDF) để mặt tiền không bị phai màu, cong vênh sau nhiều mùa mưa bão.',
        driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
        content: `
          <p>Nhiều chủ cửa hàng thường băn khoăn vì sao cùng là bảng hiệu ốp Alu nhưng mức giá lại chênh lệch đáng kể. Sự khác biệt nằm ở độ dày lớp nhôm và hệ khung xương bên trong.</p>
          <p>Với mặt tiền ngoài trời, <strong>Hoàng Đại Phát</strong> luôn khuyến nghị dùng tấm Alu dày 3mm, độ dày nhôm từ 0.21mm trở lên sơn phủ PVDF chống tia UV, kết hợp khung sắt hộp mạ kẽm hàn chống gỉ.</p>
          <p>Nhờ gia công đúng kỹ thuật soi rãnh và bơm keo silicon chuyên dụng, mặt dựng giữ được độ phẳng mịn và bền màu nhiều năm liền.</p>
        `
      },
      {
        id: 'b3',
        category: 'Xu hướng thiết kế',
        date: '04/12/2026',
        title: 'Top mẫu hộp đèn mica hút nổi & đèn Neon Sign hút khách cho quán Cafe',
        excerpt: 'Kết hợp hộp đèn vẫy 40x60cm ngoài trời cùng góc đèn Neon Sign bên trong giúp tăng tỷ lệ khách ghé quán và chụp ảnh check-in.',
        driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
        content: `
          <p>Trong lĩnh vực F&amp;B (Cafe, Trà sữa, Nhà hàng), bảng hiệu không chỉ để nhận diện mà còn là điểm nhấn thẩm mỹ thu hút khách hàng từ xa.</p>
          <p>Combo được nhiều khách hàng tại Hòa Khánh, Liên Chiểu và trung tâm Đà Nẵng lựa chọn nhất gồm: <strong>Hộp đèn hút nổi mica 40x60cm</strong> treo vuông góc mặt đường để người đi xe dễ thấy + <strong>Đèn Neon Sign LED</strong> trang trí quầy pha chế hoặc tường check-in.</p>
          <p>Chi phí trọn gói hợp lý nhưng mang lại hiệu quả nhận diện vượt trội cả ngày lẫn đêm.</p>
        `
      },
      {
        id: 'b4',
        category: 'Kinh nghiệm',
        date: '26/11/2026',
        title: 'Thiết kế Backdrop quầy lễ tân văn phòng chuyên nghiệp, chuẩn nhận diện',
        excerpt: 'Những lưu ý quan trọng về kích thước logo, ánh sáng hắt chân và chất liệu vách nền khi thi công khu vực lễ tân công ty.',
        driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
        content: `
          <p>Quầy lễ tân là "bộ mặt" đầu tiên khi khách hàng và đối tác bước vào doanh nghiệp. Một vách Backdrop cân đối về tỷ lệ sẽ tạo niềm tin ngay từ ánh nhìn đầu tiên.</p>
          <p>Tại <strong>Quảng Cáo Nội Thất Hoàng Đại Phát</strong>, chúng tôi kết hợp linh hoạt tấm ốp vân đá PVC, lam sóng gỗ, vách CNC cùng bộ logo chữ nổi Inox/Mica có đèn LED hắt sáng dịu mắt.</p>
          <p>Đội ngũ kỹ thuật luôn khảo sát thực tế, dựng phối cảnh trực quan và lắp đặt gọn gàng ngoài giờ hành chính nếu văn phòng yêu cầu.</p>
        `
      }
    ];

    const ALL_ITEMS = [...PRODUCTS, ...PROJECTS];
    let cart = [];

    // =========================================================================
    // 5. FORMAT GIÁ TIỀN VIỆT NAM
    // =========================================================================
    function formatVND(num) {
      return num.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.') + 'đ';
    }

    // =========================================================================
    // 6. RENDER CARD SẢN PHẨM CHUẨN FLATSOME
    // - % giảm giá ở góc trái bên trên
    // - Tên sản phẩm chữ nhỏ chuẩn Flatsome, hiển thị đầy đủ không thiếu chữ
    // - Giá gạch ngang + giá khuyến mãi chuẩn Flatsome
    // - Mobile chia 2 cột rõ ràng
    // =========================================================================
    function createProductCardHTML(item) {
      return `
        <article class="group bg-white rounded-xl border border-slate-200 hover:border-brand-gold/80 hover:shadow-md transition flex flex-col overflow-hidden">
          <!-- Khung ảnh vuông 1:1 + Badge % giảm giá ở góc trái bên trên -->
          <div class="relative aspect-square bg-slate-100 overflow-hidden cursor-pointer" onclick="openProductById('${item.id}')">
            <span class="absolute top-2 left-2 z-10 min-w-[38px] h-[22px] px-1.5 rounded-full bg-brand-red text-white text-[10px] sm:text-[11px] font-bold flex items-center justify-center shadow">
              -${item.discount}%
            </span>
            <img
              src="${driveImgUrl(item.driveId, 700)}"
              data-drive-id="${item.driveId}"
              referrerpolicy="no-referrer"
              loading="lazy"
              alt="${item.name}"
              class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
              onerror="handleDriveImageError(this, '${item.name.replace(/'/g, '')}')"
            >
          </div>

          <!-- Nội dung chữ nhỏ chuẩn Flatsome, không tràn viền, không cắt mất chữ -->
          <div class="p-2.5 sm:p-3 flex-1 flex flex-col justify-between gap-1.5">
            <div class="space-y-1">
              <p class="text-[10px] text-slate-400 uppercase tracking-wide break-words leading-tight">
                ${item.category}
              </p>
              <h3 onclick="openProductById('${item.id}')"
                class="text-[12px] sm:text-[13px] font-medium text-slate-800 hover:text-brand-goldDark leading-snug break-words cursor-pointer">
                ${item.name}
              </h3>
            </div>

            <div class="pt-1 space-y-2">
              <!-- Giá & giảm giá chuẩn Flatsome -->
              <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5 leading-tight">
                <span class="text-[10.5px] sm:text-[11.5px] text-slate-400 line-through">
                  ${formatVND(item.oldPrice)}
                </span>
                <span class="text-[12.5px] sm:text-[13.5px] font-bold text-brand-red">
                  ${formatVND(item.price)}<span class="text-[10px] font-normal text-slate-500">${item.unit}</span>
                </span>
              </div>

              <!-- Nút thêm giỏ hàng nhỏ gọn -->
              <button type="button" onclick="addToCart('${item.id}')"
                class="w-full py-1.5 px-2 rounded-lg bg-slate-100 hover:bg-brand-navy text-brand-navy hover:text-white text-[11px] font-semibold transition flex items-center justify-center gap-1">
                <i class="fa-solid fa-cart-plus text-[10px]"></i>
                <span>Thêm vào giỏ</span>
              </button>
            </div>
          </div>
        </article>
      `;
    }

    function renderAllGrids() {
      const groups = ['chu-noi', 'hop-den', 'led', 'mat-dung', 'nganh-nghe'];
      groups.forEach(group => {
        const el = document.getElementById(`grid-${group}`);
        if (el) {
          const items = PRODUCTS.filter(p => p.group === group);
          el.innerHTML = items.map(createProductCardHTML).join('');
        }
      });

      const projectGrid = document.getElementById('grid-du-an');
      if (projectGrid) {
        projectGrid.innerHTML = PROJECTS.map(createProductCardHTML).join('');
      }

      renderBlogPosts('all');
    }

    // =========================================================================
    // 7. RENDER BÀI VIẾT TIN TỨC TRANG CHỦ
    // =========================================================================
    function renderBlogPosts(category) {
      const grid = document.getElementById('blog-posts-grid');
      if (!grid) return;
      const filtered = category === 'all' ? BLOG_POSTS : BLOG_POSTS.filter(b => b.category === category);
      grid.innerHTML = filtered.map(post => `
        <article onclick="openArticleModal('${post.id}')"
          class="group bg-white rounded-xl border border-slate-200 hover:border-brand-gold hover:shadow-md transition overflow-hidden flex flex-col cursor-pointer">
          <div class="aspect-[16/10] bg-slate-100 overflow-hidden">
            <img
              src="${driveImgUrl(post.driveId, 700)}"
              data-drive-id="${post.driveId}"
              referrerpolicy="no-referrer"
              loading="lazy"
              alt="${post.title}"
              class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
              onerror="handleDriveImageError(this, 'Tin tức')"
            >
          </div>
          <div class="p-3.5 flex-1 flex flex-col justify-between space-y-2">
            <div class="space-y-1.5">
              <div class="flex items-center justify-between text-[10.5px] text-slate-400">
                <span class="font-semibold text-brand-goldDark uppercase">${post.category}</span>
                <span>${post.date}</span>
              </div>
              <h3 class="text-[13px] font-bold text-brand-navy group-hover:text-brand-goldDark leading-snug">
                ${post.title}
              </h3>
              <p class="text-[11.5px] text-slate-600 leading-relaxed">
                ${post.excerpt}
              </p>
            </div>
            <span class="text-[11px] font-semibold text-brand-navy group-hover:text-brand-red inline-flex items-center gap-1 pt-1">
              Đọc chi tiết <i class="fa-solid fa-arrow-right text-[9px]"></i>
            </span>
          </div>
        </article>
      `).join('');
    }

    function filterPosts(cat) {
      renderBlogPosts(cat);
      document.querySelectorAll('.post-cat-btn').forEach(btn => {
        const isMatch = (cat === 'all' && btn.textContent.trim() === 'Tất cả') || btn.textContent.trim() === cat;
        btn.classList.toggle('font-bold', isMatch);
        btn.classList.toggle('text-brand-navy', isMatch);
        btn.classList.toggle('underline', isMatch);
        btn.classList.toggle('text-slate-500', !isMatch);
      });
    }

    // =========================================================================
    // 8. BANNER TỰ TRƯỢT 3 GIÂY (3000ms)
    // =========================================================================
    let currentSlide = 0;
    const totalSlides = 2;
    let sliderTimer = null;

    function updateSliderUI() {
      const slides = document.querySelectorAll('.hdp-slide');
      const dots = document.querySelectorAll('.hdp-dot');
      slides.forEach((slide, idx) => {
        slide.classList.toggle('active', idx === currentSlide);
      });
      dots.forEach((dot, idx) => {
        if (idx === currentSlide) {
          dot.classList.add('w-6', 'bg-brand-gold');
          dot.classList.remove('w-2.5', 'bg-white/50');
        } else {
          dot.classList.remove('w-6', 'bg-brand-gold');
          dot.classList.add('w-2.5', 'bg-white/50');
        }
      });
    }

    function changeSlide(step) {
      currentSlide = (currentSlide + step + totalSlides) % totalSlides;
      updateSliderUI();
      restartSliderTimer();
    }

    function goToSlide(index) {
      currentSlide = index;
      updateSliderUI();
      restartSliderTimer();
    }

    function restartSliderTimer() {
      if (sliderTimer) clearInterval(sliderTimer);
      sliderTimer = setInterval(() => {
        currentSlide = (currentSlide + 1) % totalSlides;
        updateSliderUI();
      }, 3000); // Tự trượt đúng 3 giây
    }

    // =========================================================================
    // 9. LỌC DANH MỤC & TÌM KIẾM SẢN PHẨM
    // =========================================================================
    function filterBySection(group) {
      document.querySelectorAll('.product-group-section').forEach(sec => {
        if (group === 'all' || sec.getAttribute('data-group') === group) {
          sec.classList.remove('hidden');
        } else {
          sec.classList.add('hidden');
        }
      });

      document.querySelectorAll('.cat-tab-btn').forEach(btn => {
        const active = btn.getAttribute('data-filter') === group;
        btn.classList.toggle('bg-brand-navy', active);
        btn.classList.toggle('text-white', active);
        btn.classList.toggle('bg-white', !active);
        btn.classList.toggle('text-slate-700', !active);
      });
    }

    function resetCategoryFilter() {
      filterBySection('all');
      clearSearch();
    }

    function handleSearchSubmit(e) {
      e.preventDefault();
      const input = document.getElementById('header-search-input');
      const query = (input.value || '').trim().toLowerCase();
      const section = document.getElementById('search-results-section');
      const grid = document.getElementById('search-results-grid');
      const title = document.getElementById('search-results-title');

      if (!query) {
        clearSearch();
        return;
      }

      const matches = ALL_ITEMS.filter(item =>
        item.name.toLowerCase().includes(query) ||
        item.category.toLowerCase().includes(query) ||
        item.desc.toLowerCase().includes(query)
      );

      section.classList.remove('hidden');
      title.textContent = `Kết quả tìm kiếm cho "${input.value.trim()}" (${matches.length})`;

      if (matches.length === 0) {
        grid.innerHTML = `<p class="col-span-full text-xs sm:text-sm text-slate-500 py-4">Không tìm thấy sản phẩm phù hợp. Vui lòng thử từ khóa khác như: mica, inox, alu, hộp đèn, LED, spa, cafe...</p>`;
      } else {
        grid.innerHTML = matches.map(createProductCardHTML).join('');
      }
      section.scrollIntoView({ behavior: 'smooth', block: 'start' });
    }

    function clearSearch() {
      const input = document.getElementById('header-search-input');
      if (input) input.value = '';
      document.getElementById('search-results-section').classList.add('hidden');
    }

    // =========================================================================
    // 10. MODAL CHI TIẾT SẢN PHẨM & MODAL BÀI VIẾT
    // =========================================================================
    function openProductById(id) {
      const item = ALL_ITEMS.find(p => p.id === id);
      if (!item) return;
      const modal = document.getElementById('product-modal');
      document.getElementById('modal-category').textContent = item.category;
      document.getElementById('modal-title').textContent = item.name;
      document.getElementById('modal-discount').textContent = `-${item.discount}%`;
      document.getElementById('modal-old-price').textContent = formatVND(item.oldPrice);
      document.getElementById('modal-price').textContent = `${formatVND(item.price)} ${item.unit}`;
      document.getElementById('modal-desc').textContent = item.desc;

      const img = document.getElementById('modal-img');
      img.removeAttribute('data-fallback-stage');
      img.setAttribute('data-drive-id', item.driveId);
      img.src = driveImgUrl(item.driveId, 900);
      img.alt = item.name;
      img.onerror = function() { handleDriveImageError(this, item.name); };

      const addBtn = document.getElementById('modal-add-cart');
      addBtn.onclick = function() {
        addToCart(item.id);
        closeProductModal();
      };

      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeProductModal() {
      const modal = document.getElementById('product-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function openArticleModal(id) {
      const post = BLOG_POSTS.find(b => b.id === id);
      if (!post) return;
      document.getElementById('art-cat').textContent = post.category;
      document.getElementById('art-title').textContent = post.title;
      document.getElementById('art-meta').textContent = `Đăng ngày ${post.date} • Quảng Cáo Nội Thất Hoàng Đại Phát`;
      document.getElementById('art-body').innerHTML = post.content;

      const img = document.getElementById('art-img');
      img.removeAttribute('data-fallback-stage');
      img.setAttribute('data-drive-id', post.driveId);
      img.src = driveImgUrl(post.driveId, 900);
      img.alt = post.title;
      img.onerror = function() { handleDriveImageError(this, post.title); };

      const modal = document.getElementById('article-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeArticleModal() {
      const modal = document.getElementById('article-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    // =========================================================================
    // 11. GIỎ HÀNG & FORM YÊU CẦU BÁO GIÁ
    // =========================================================================
    function showToast(msg) {
      const toast = document.getElementById('hdp-toast');
      toast.textContent = msg;
      toast.classList.remove('opacity-0');
      toast.classList.add('opacity-100');
      setTimeout(() => {
        toast.classList.remove('opacity-100');
        toast.classList.add('opacity-0');
      }, 2400);
    }

    function addToCart(id) {
      const item = ALL_ITEMS.find(p => p.id === id);
      if (!item) return;
      const existing = cart.find(c => c.id === id);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ ...item, qty: 1 });
      }
      renderCart();
      showToast(`Đã thêm "${item.name}" vào giỏ`);
    }

    function updateCartQty(id, delta) {
      const idx = cart.findIndex(c => c.id === id);
      if (idx === -1) return;
      cart[idx].qty += delta;
      if (cart[idx].qty <= 0) {
        cart.splice(idx, 1);
      }
      renderCart();
    }

    function renderCart() {
      const badge = document.getElementById('cart-badge-count');
      const container = document.getElementById('cart-items-container');
      const totalEl = document.getElementById('cart-total-price');

      const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
      const totalMoney = cart.reduce((sum, item) => sum + item.price * item.qty, 0);

      badge.textContent = totalQty;
      totalEl.textContent = formatVND(totalMoney);

      if (cart.length === 0) {
        container.innerHTML = `<p class="text-xs text-slate-500 text-center py-8">Chưa có sản phẩm nào trong giỏ.</p>`;
        return;
      }

      container.innerHTML = cart.map(item => `
        <div class="flex items-center gap-3 p-2.5 rounded-xl border border-slate-200 bg-white">
          <img src="${driveImgUrl(item.driveId, 200)}" data-drive-id="${item.driveId}" referrerpolicy="no-referrer"
            alt="${item.name}" class="w-14 h-14 rounded-lg object-cover shrink-0 bg-slate-100"
            onerror="handleDriveImageError(this, 'SP')">
          <div class="flex-1 min-w-0">
            <p class="text-xs font-semibold text-brand-navy leading-snug break-words">${item.name}</p>
            <p class="text-xs font-bold text-brand-red mt-0.5">${formatVND(item.price)}</p>
            <div class="flex items-center gap-2 mt-1.5">
              <button type="button" onclick="updateCartQty('${item.id}', -1)"
                class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">-</button>
              <span class="text-xs font-semibold">${item.qty}</span>
              <button type="button" onclick="updateCartQty('${item.id}', 1)"
                class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">+</button>
            </div>
          </div>
        </div>
      `).join('');
    }

    function toggleCartDrawer(open) {
      const overlay = document.getElementById('cart-overlay');
      const drawer = document.getElementById('cart-drawer');
      if (open) {
        overlay.classList.remove('hidden');
        drawer.classList.remove('translate-x-full');
      } else {
        overlay.classList.add('hidden');
        drawer.classList.add('translate-x-full');
      }
    }

    function proceedCartToQuote() {
      toggleCartDrawer(false);
      const noteEl = document.getElementById('q-note');
      if (cart.length > 0 && noteEl) {
        const summary = cart.map(c => `- ${c.name} (SL: ${c.qty})`).join('\n');
        noteEl.value = `Tôi muốn nhận báo giá cho các hạng mục:\n${summary}`;
      }
      document.getElementById('bao-gia-form').scrollIntoView({ behavior: 'smooth' });
      showToast('Đã chuyển danh sách xuống Form báo giá');
    }

    function handleQuoteSubmit(e) {
      e.preventDefault();
      const name = document.getElementById('q-name').value.trim();
      const phone = document.getElementById('q-phone').value.trim();
      const service = document.getElementById('q-service').value;
      const feedback = document.getElementById('quote-feedback');

      if (!name || !phone) return;

      feedback.className = 'p-3 rounded-lg text-xs sm:text-sm font-medium bg-emerald-50 text-emerald-800 border border-emerald-200';
      feedback.innerHTML = `Cảm ơn <strong>${name}</strong>! Yêu cầu báo giá <strong>${service}</strong> đã được ghi nhận. Hoàng Đại Phát sẽ liên hệ qua số <strong>${phone}</strong> trong thời gian sớm nhất.`;
      feedback.classList.remove('hidden');
      document.getElementById('quote-form').reset();
      showToast('Gửi yêu cầu báo giá thành công!');
    }

    // =========================================================================
    // 12. MENU MOBILE & ACCORDION
    // =========================================================================
    function toggleMobileMenu(open) {
      const overlay = document.getElementById('mobile-drawer-overlay');
      const drawer = document.getElementById('mobile-drawer');
      if (open) {
        overlay.classList.remove('hidden');
        drawer.classList.remove('-translate-x-full');
      } else {
        overlay.classList.add('hidden');
        drawer.classList.add('-translate-x-full');
      }
    }

    function toggleAccordion(id) {
      const el = document.getElementById(id);
      if (el) el.classList.toggle('hidden');
    }

    document.getElementById('mobile-menu-open').addEventListener('click', () => toggleMobileMenu(true));

    // Khởi tạo toàn bộ giao diện khi tải trang xong
    window.addEventListener('DOMContentLoaded', () => {
      renderAllGrids();
      renderCart();
      updateSliderUI();
      restartSliderTimer();
    });
  </script>
</body>
</html>
