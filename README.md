<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Portal Terpadu PKN — Prodi Administrasi Bisnis, FISIP Universitas Yudharta Pasuruan</title>
  
  <!-- Google Fonts: Inter & Plus Jakarta Sans -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Plus+Jakarta+Sans:wght@600;700;800&display=swap" rel="stylesheet">
  
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  
  <!-- Lucide Icons CDN -->
  <script src="https://unpkg.com/lucide@latest"></script>

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            display: ['Plus Jakarta Sans', 'sans-serif'],
          },
          colors: {
            navy: {
              50: '#f0f4fa',
              100: '#d9e3f2',
              200: '#b6c9e6',
              600: '#1e4287',
              700: '#17346c',
              800: '#122854',
              900: '#0c1c3d',
            },
            gold: {
              400: '#fbbf24',
              500: '#f59e0b',
              600: '#d97706',
            }
          }
        }
      }
    }
  </script>

  <style>
    /* Custom scrollbar & subtle utility styles */
    ::-webkit-scrollbar {
      width: 8px;
      height: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #f1f5f9;
    }
    ::-webkit-scrollbar-thumb {
      background: #cbd5e1;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #94a3b8;
    }
    .glass-nav {
      background: rgba(255, 255, 255, 0.92);
      backdrop-filter: blur(12px);
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 antialiased selection:bg-navy-800 selection:text-white">

  <!-- ==================== 1. HEADER & NAVIGASI RESPONSIF ==================== -->
  <header class="sticky top-0 z-40 glass-nav border-b border-slate-200/80 shadow-sm">
    <!-- Top Bar Info Akademik -->
    <div class="bg-navy-900 text-slate-200 text-xs py-1.5 px-4">
      <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-2">
        <div class="flex items-center gap-2">
          <span class="inline-block w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
          <span>Tahun Akademik 2026/2027 — Semester Ganjil &bull; Layanan Pendaftaran PKN Dibuka</span>
        </div>
        <div class="hidden sm:flex items-center gap-4">
          <span>FISIP Universitas Yudharta Pasuruan</span>
          <button onclick="openConfigModal()" class="inline-flex items-center gap-1 text-gold-400 hover:text-gold-300 font-medium transition">
            <i data-lucide="settings" class="w-3.5 h-3.5"></i>
            <span>Koneksi Apps Script</span>
          </button>
        </div>
      </div>
    </div>

    <!-- Main Navbar -->
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-16 md:h-20">
        <!-- Logo & Identitas Portal -->
        <a href="#beranda" class="flex items-center gap-3 group">
          <div class="w-10 h-10 md:w-11 md:h-11 rounded-xl bg-gradient-to-br from-navy-800 to-navy-600 flex items-center justify-center text-white shadow-md ring-2 ring-gold-500/40 group-hover:scale-105 transition">
            <i data-lucide="graduation-cap" class="w-6 h-6 text-gold-400"></i>
          </div>
          <div>
            <div class="flex items-center gap-2">
              <span class="font-display font-extrabold text-base md:text-lg text-navy-900 tracking-tight leading-none">
                Portal Terpadu PKN
              </span>
              <span class="hidden sm:inline-block px-2 py-0.5 text-[10px] font-bold uppercase tracking-wider bg-amber-100 text-amber-800 rounded-md">
                S1 Admin Bisnis
              </span>
            </div>
            <p class="text-xs text-slate-500 font-medium mt-0.5 leading-tight">
              Prodi Administrasi Bisnis &bull; FISIP Univ. Yudharta Pasuruan
            </p>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden lg:flex items-center gap-1">
          <a href="#beranda" class="px-3.5 py-2 rounded-lg text-sm font-medium text-slate-700 hover:text-navy-800 hover:bg-navy-50 transition">Beranda</a>
          <a href="#alur" class="px-3.5 py-2 rounded-lg text-sm font-medium text-slate-700 hover:text-navy-800 hover:bg-navy-50 transition">Alur & Jadwal</a>
          <a href="#layanan" class="px-3.5 py-2 rounded-lg text-sm font-medium text-slate-700 hover:text-navy-800 hover:bg-navy-50 transition">Layanan Pendaftaran</a>
          <a href="#cek-status" class="px-3.5 py-2 rounded-lg text-sm font-medium text-slate-700 hover:text-navy-800 hover:bg-navy-50 transition">Cek Status / Dosbing</a>
          <a href="#dokumen" class="px-3.5 py-2 rounded-lg text-sm font-medium text-slate-700 hover:text-navy-800 hover:bg-navy-50 transition">Unduh Dokumen</a>
          <a href="#faq" class="px-3.5 py-2 rounded-lg text-sm font-medium text-slate-700 hover:text-navy-800 hover:bg-navy-50 transition">FAQ</a>
        </nav>

        <!-- Action Button & Mobile Toggle -->
        <div class="flex items-center gap-2">
          <button onclick="openServiceModal('izin')" class="hidden sm:inline-flex items-center gap-2 bg-navy-800 hover:bg-navy-700 text-white text-sm font-semibold px-4 py-2.5 rounded-xl shadow-sm transition">
            <i data-lucide="file-plus-2" class="w-4 h-4 text-gold-400"></i>
            <span>Ajukan PKN</span>
          </button>
          <button id="mobile-menu-btn" aria-label="Buka Menu" class="lg:hidden p-2.5 rounded-xl text-slate-700 hover:bg-slate-100 border border-slate-200 transition">
            <i data-lucide="menu" class="w-5 h-5"></i>
          </button>
        </div>
      </div>
    </div>

    <!-- Mobile Dropdown Navigation -->
    <div id="mobile-menu" class="hidden lg:hidden bg-white border-t border-slate-200 px-4 pt-3 pb-5 space-y-1.5 shadow-lg">
      <a href="#beranda" onclick="closeMobileMenu()" class="block px-3.5 py-2.5 rounded-xl text-sm font-medium text-slate-700 hover:bg-navy-50 hover:text-navy-800">Beranda</a>
      <a href="#alur" onclick="closeMobileMenu()" class="block px-3.5 py-2.5 rounded-xl text-sm font-medium text-slate-700 hover:bg-navy-50 hover:text-navy-800">Alur & Jadwal</a>
      <a href="#layanan" onclick="closeMobileMenu()" class="block px-3.5 py-2.5 rounded-xl text-sm font-medium text-slate-700 hover:bg-navy-50 hover:text-navy-800">Layanan Pendaftaran</a>
      <a href="#cek-status" onclick="closeMobileMenu()" class="block px-3.5 py-2.5 rounded-xl text-sm font-medium text-slate-700 hover:bg-navy-50 hover:text-navy-800">Cek Status / Dosbing</a>
      <a href="#dokumen" onclick="closeMobileMenu()" class="block px-3.5 py-2.5 rounded-xl text-sm font-medium text-slate-700 hover:bg-navy-50 hover:text-navy-800">Unduh Dokumen</a>
      <a href="#faq" onclick="closeMobileMenu()" class="block px-3.5 py-2.5 rounded-xl text-sm font-medium text-slate-700 hover:bg-navy-50 hover:text-navy-800">FAQ</a>
      <div class="pt-2 border-t border-slate-100 flex flex-col gap-2">
        <button onclick="closeMobileMenu(); openServiceModal('izin')" class="w-full flex items-center justify-center gap-2 bg-navy-800 text-white text-sm font-semibold py-2.5 rounded-xl">
          <i data-lucide="file-plus-2" class="w-4 h-4 text-gold-400"></i>
          <span>Ajukan Surat Izin PKN</span>
        </button>
        <button onclick="closeMobileMenu(); openConfigModal()" class="w-full flex items-center justify-center gap-2 bg-slate-100 text-slate-700 text-xs font-medium py-2 rounded-xl">
          <i data-lucide="settings" class="w-3.5 h-3.5"></i>
          <span>Pengaturan Endpoint Google Apps Script</span>
        </button>
      </div>
    </div>
  </header>

  <!-- ==================== 2. HERO SECTION & STATISTIK ==================== -->
  <section id="beranda" class="relative overflow-hidden bg-gradient-to-br from-navy-900 via-navy-800 to-navy-700 text-white pt-12 pb-20 md:pt-16 md:pb-24">
    <!-- Subtle Decorative Background Grid -->
    <div class="absolute inset-0 opacity-10 pointer-events-none" style="background-image: radial-gradient(#fbbf24 1px, transparent 1px); background-size: 28px 28px;"></div>
    <div class="absolute -top-24 -right-24 w-96 h-96 rounded-full bg-gold-500/10 blur-3xl pointer-events-none"></div>

    <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="grid lg:grid-cols-12 gap-10 items-center">
        <!-- Hero Text -->
        <div class="lg:col-span-7 space-y-6">
          <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-white/10 border border-white/15 text-gold-400 text-xs sm:text-sm font-semibold">
            <i data-lucide="award" class="w-4 h-4"></i>
            <span>Fakultas Ilmu Sosial dan Ilmu Politik (FISIP) &bull; UYP</span>
          </div>

          <h1 class="font-display text-3xl sm:text-4xl lg:text-5xl font-extrabold tracking-tight leading-tight">
            Layanan Digital <span class="text-gold-400">Praktik Kerja Nyata (PKN)</span> Administrasi Bisnis
          </h1>

          <p class="text-slate-200 text-base sm:text-lg leading-relaxed max-w-2xl">
            Sistem administrasi terpadu bagi mahasiswa Program Studi S1 Administrasi Bisnis Universitas Yudharta Pasuruan untuk pengajuan surat pengantar instansi, penetapan dosen pembimbing, pelaporan kegiatan, hingga pendaftaran seminar PKN.
          </p>

          <div class="flex flex-wrap items-center gap-3 pt-2">
            <a href="#layanan" class="inline-flex items-center gap-2 bg-gold-500 hover:bg-gold-400 text-navy-900 font-bold px-6 py-3.5 rounded-xl shadow-lg shadow-amber-500/20 transition">
              <i data-lucide="send" class="w-4 h-4"></i>
              <span>Daftar PKN Sekarang</span>
            </a>
            <a href="#cek-status" class="inline-flex items-center gap-2 bg-white/10 hover:bg-white/20 text-white border border-white/20 font-semibold px-6 py-3.5 rounded-xl transition">
              <i data-lucide="search" class="w-4 h-4 text-gold-400"></i>
              <span>Cek Pembimbing</span>
            </a>
          </div>
        </div>

        <!-- Hero Right Card: Jadwal & Status Berjalan -->
        <div class="lg:col-span-5">
          <div class="bg-white/10 backdrop-blur-md border border-white/15 rounded-2xl p-6 shadow-2xl space-y-5">
            <div class="flex items-center justify-between border-b border-white/15 pb-4">
              <div>
                <p class="text-xs uppercase tracking-wider text-gold-400 font-bold">Informasi Akademik Aktif</p>
                <h2 class="font-display text-lg font-bold text-white mt-0.5">Gelombang I — TA 2026/2027</h2>
              </div>
              <span class="px-3 py-1 rounded-full text-xs font-bold bg-emerald-500/20 text-emerald-300 border border-emerald-400/30">
                Pendaftaran Aktif
              </span>
            </div>

            <div class="space-y-3 text-sm">
              <div class="flex items-start justify-between gap-2 bg-navy-900/50 p-3 rounded-xl">
                <span class="text-slate-300">Pengajuan Surat Pengantar</span>
                <span class="font-semibold text-white text-right">1 Des – 20 Des 2026</span>
              </div>
              <div class="flex items-start justify-between gap-2 bg-navy-900/50 p-3 rounded-xl">
                <span class="text-slate-300">Pembekalan Mahasiswa PKN</span>
                <span class="font-semibold text-gold-400 text-right">28 Desember 2026</span>
              </div>
              <div class="flex items-start justify-between gap-2 bg-navy-900/50 p-3 rounded-xl">
                <span class="text-slate-300">Pelaksanaan di Instansi</span>
                <span class="font-semibold text-white text-right">Januari – Februari 2027</span>
              </div>
            </div>

            <div class="pt-1 flex items-center justify-between text-xs text-slate-300">
              <span>Status Koneksi Database:</span>
              <span id="endpoint-badge" class="inline-flex items-center gap-1.5 font-semibold text-amber-300">
                <span class="w-2 h-2 rounded-full bg-amber-400"></span>
                Mode Simulasi Lokal
              </span>
            </div>
          </div>
        </div>
      </div>

      <!-- 3 Kartu Ringkasan Informasi Penting -->
      <div class="grid sm:grid-cols-3 gap-4 md:gap-6 mt-12">
        <div class="bg-white text-slate-800 rounded-2xl p-5 shadow-lg border border-slate-100 flex items-start gap-4">
          <div class="w-12 h-12 rounded-xl bg-navy-50 text-navy-700 flex items-center justify-center shrink-0">
            <i data-lucide="calendar-check" class="w-6 h-6"></i>
          </div>
          <div>
            <p class="text-xs font-bold uppercase tracking-wider text-slate-400">Periode Pendaftaran</p>
            <h3 class="font-display font-bold text-lg text-navy-900 mt-0.5">1 – 20 Desember 2026</h3>
            <p class="text-xs text-slate-500 mt-1">Verifikasi berkas TU maksimal 2 hari kerja.</p>
          </div>
        </div>

        <div class="bg-white text-slate-800 rounded-2xl p-5 shadow-lg border border-slate-100 flex items-start gap-4">
          <div class="w-12 h-12 rounded-xl bg-amber-50 text-amber-600 flex items-center justify-center shrink-0">
            <i data-lucide="book-open-check" class="w-6 h-6"></i>
          </div>
          <div>
            <p class="text-xs font-bold uppercase tracking-wider text-slate-400">Syarat Minimal SKS</p>
            <h3 class="font-display font-bold text-lg text-navy-900 mt-0.5">Minimal 100 SKS Lulus</h3>
            <p class="text-xs text-slate-500 mt-1">IPK minimal 2.75 & tanpa nilai E pada mata kuliah inti.</p>
          </div>
        </div>

        <div class="bg-white text-slate-800 rounded-2xl p-5 shadow-lg border border-slate-100 flex items-start gap-4">
          <div class="w-12 h-12 rounded-xl bg-emerald-50 text-emerald-600 flex items-center justify-center shrink-0">
            <i data-lucide="clock" class="w-6 h-6"></i>
          </div>
          <div>
            <p class="text-xs font-bold uppercase tracking-wider text-slate-400">Durasi Pelaksanaan</p>
            <h3 class="font-display font-bold text-lg text-navy-900 mt-0.5">30 – 45 Hari Kerja</h3>
            <p class="text-xs text-slate-500 mt-1">Setara 4 SKS pada instansi pemerintah, BUMN, atau swasta.</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ==================== 3. ALUR PROSEDUR PKN (TIMELINE INTERAKTIF) ==================== -->
  <section id="alur" class="py-16 md:py-20 bg-white border-b border-slate-200/80">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="max-w-3xl mx-auto text-center mb-12">
        <span class="inline-block px-3 py-1 rounded-full bg-navy-50 text-navy-700 text-xs font-bold uppercase tracking-wider mb-3">
          Panduan Tahapan
        </span>
        <h2 class="font-display text-2xl sm:text-3xl font-extrabold text-navy-900">
          Alur Prosedur Pelaksanaan PKN
        </h2>
        <p class="text-slate-600 mt-2 text-sm sm:text-base">
          Klik pada setiap tahapan di bawah ini untuk melihat rincian persyaratan dokumen dan ketentuan akademik yang berlaku.
        </p>
      </div>

      <!-- Grid 6 Tahapan Interaktif -->
      <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-5" id="timeline-steps">
        <!-- Diisi oleh JavaScript -->
      </div>

      <!-- Panel Detail Tahapan Terpilih -->
      <div id="step-detail-box" class="mt-8 bg-navy-50/70 border border-navy-100 rounded-2xl p-6 transition-all">
        <div class="flex flex-col md:flex-row md:items-center justify-between gap-4">
          <div class="space-y-1.5">
            <div class="flex items-center gap-2">
              <span id="detail-step-badge" class="px-2.5 py-0.5 rounded-md bg-navy-800 text-white text-xs font-bold">Tahap 1</span>
              <h3 id="detail-step-title" class="font-display font-bold text-lg text-navy-900">Pengajuan Surat Pengantar Instansi</h3>
            </div>
            <p id="detail-step-desc" class="text-sm text-slate-700 leading-relaxed">
              Mahasiswa menentukan instansi/perusahaan tujuan yang relevan dengan bidang Administrasi Bisnis (Pemasaran, SDM, Keuangan, Operasional, atau Administrasi Perkantoran), lalu mengisi formulir pengajuan surat pengantar melalui portal ini.
            </p>
            <p id="detail-step-req" class="text-xs font-semibold text-navy-700 pt-1">
              Dokumen Dibutuhkan: Transkrip Nilai Sementara & KRS Semester Berjalan.
            </p>
          </div>
          <div class="shrink-0">
            <button id="detail-step-action" onclick="openServiceModal('izin')" class="inline-flex items-center gap-2 bg-navy-800 hover:bg-navy-700 text-white text-sm font-semibold px-4 py-2.5 rounded-xl transition">
              <span>Buka Form Tahap Ini</span>
              <i data-lucide="arrow-right" class="w-4 h-4"></i>
            </button>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ==================== 4. PANEL LAYANAN & FORM PENGAJUAN ==================== -->
  <section id="layanan" class="py-16 md:py-20 bg-slate-50">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex flex-col md:flex-row md:items-end justify-between mb-10 gap-4">
        <div>
          <span class="inline-block px-3 py-1 rounded-full bg-amber-100 text-amber-800 text-xs font-bold uppercase tracking-wider mb-3">
            Layanan Mandiri Mahasiswa
          </span>
          <h2 class="font-display text-2xl sm:text-3xl font-extrabold text-navy-900">
            Pengajuan Administrasi PKN Online
          </h2>
          <p class="text-slate-600 mt-2 text-sm sm:text-base max-w-2xl">
            Pilih layanan sesuai tahap PKN Anda. Data pengajuan dapat langsung disimulasikan atau dikirim otomatis ke Google Sheets Prodi jika URL Web App Apps Script sudah dihubungkan.
          </p>
        </div>
        <button onclick="openConfigModal()" class="self-start md:self-auto inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-white border border-slate-200 hover:border-navy-600 text-slate-700 text-xs font-semibold shadow-sm transition">
          <i data-lucide="database" class="w-4 h-4 text-navy-700"></i>
          <span>Konfigurasi Google Sheets API</span>
        </button>
      </div>

      <!-- 3 Kartu Layanan Utama -->
      <div class="grid md:grid-cols-3 gap-6">
        <!-- Layanan A -->
        <div class="bg-white rounded-2xl border border-slate-200/90 p-6 shadow-sm hover:shadow-md transition flex flex-col justify-between">
          <div>
            <div class="w-12 h-12 rounded-xl bg-navy-800 text-gold-400 flex items-center justify-center mb-5 shadow-sm">
              <i data-lucide="file-signature" class="w-6 h-6"></i>
            </div>
            <span class="text-xs font-bold text-navy-600 uppercase tracking-wider">Layanan 01</span>
            <h3 class="font-display font-bold text-xl text-navy-900 mt-1">
              Surat Permohonan Izin PKN
            </h3>
            <p class="text-sm text-slate-600 mt-2.5 leading-relaxed">
              Pengajuan surat pengantar resmi dari Dekan FISIP Universitas Yudharta Pasuruan yang ditujukan kepada pimpinan instansi/perusahaan lokasi PKN.
            </p>
            <ul class="mt-4 space-y-2 text-xs text-slate-600 border-t border-slate-100 pt-4">
              <li class="flex items-center gap-2"><i data-lucide="check-circle-2" class="w-4 h-4 text-emerald-600 shrink-0"></i> Dapat diajukan individu maupun kelompok (maks. 3 orang)</li>
              <li class="flex items-center gap-2"><i data-lucide="check-circle-2" class="w-4 h-4 text-emerald-600 shrink-0"></i> Output nomor surat & draf siap cetak TU</li>
            </ul>
          </div>
          <button onclick="openServiceModal('izin')" class="mt-6 w-full inline-flex items-center justify-center gap-2 bg-navy-800 hover:bg-navy-700 text-white font-semibold text-sm py-3 px-4 rounded-xl transition">
            <span>Ajukan Surat Izin</span>
            <i data-lucide="arrow-up-right" class="w-4 h-4"></i>
          </button>
        </div>

        <!-- Layanan B -->
        <div class="bg-white rounded-2xl border-2 border-gold-400/80 p-6 shadow-md hover:shadow-lg transition flex flex-col justify-between relative">
          <div class="absolute -top-3 right-5 bg-gold-500 text-navy-900 text-[11px] font-extrabold px-3 py-0.5 rounded-full uppercase tracking-wide shadow-sm">
            Wajib Setelah Diterima Instansi
          </div>
          <div>
            <div class="w-12 h-12 rounded-xl bg-amber-500 text-navy-900 flex items-center justify-center mb-5 shadow-sm">
              <i data-lucide="users" class="w-6 h-6"></i>
            </div>
            <span class="text-xs font-bold text-amber-700 uppercase tracking-wider">Layanan 02</span>
            <h3 class="font-display font-bold text-xl text-navy-900 mt-1">
              Pendaftaran Peserta & Kelompok PKN
            </h3>
            <p class="text-sm text-slate-600 mt-2.5 leading-relaxed">
              Registrasi resmi peserta PKN setelah mendapatkan surat balasan penerimaan dari instansi, sekaligus pengajuan ploting Dosen Pembimbing Lapangan (DPL).
            </p>
            <ul class="mt-4 space-y-2 text-xs text-slate-600 border-t border-slate-100 pt-4">
              <li class="flex items-center gap-2"><i data-lucide="check-circle-2" class="w-4 h-4 text-emerald-600 shrink-0"></i> Input nama instansi & bidang konsentrasi</li>
              <li class="flex items-center gap-2"><i data-lucide="check-circle-2" class="w-4 h-4 text-emerald-600 shrink-0"></i> Penerbitan SK Dosen Pembimbing Prodi</li>
            </ul>
          </div>
          <button onclick="openServiceModal('peserta')" class="mt-6 w-full inline-flex items-center justify-center gap-2 bg-gold-500 hover:bg-gold-400 text-navy-900 font-bold text-sm py-3 px-4 rounded-xl transition">
            <span>Daftar Peserta PKN</span>
            <i data-lucide="arrow-up-right" class="w-4 h-4"></i>
          </button>
        </div>

        <!-- Layanan C -->
        <div class="bg-white rounded-2xl border border-slate-200/90 p-6 shadow-sm hover:shadow-md transition flex flex-col justify-between">
          <div>
            <div class="w-12 h-12 rounded-xl bg-emerald-700 text-white flex items-center justify-center mb-5 shadow-sm">
              <i data-lucide="presentation" class="w-6 h-6"></i>
            </div>
            <span class="text-xs font-bold text-emerald-700 uppercase tracking-wider">Layanan 03</span>
            <h3 class="font-display font-bold text-xl text-navy-900 mt-1">
              Pendaftaran Ujian / Seminar PKN
            </h3>
            <p class="text-sm text-slate-600 mt-2.5 leading-relaxed">
              Pendaftaran seminar hasil Praktik Kerja Nyata bagi mahasiswa yang telah menyelesaikan masa magang serta mendapat persetujuan laporan dari Dosen Pembimbing.
            </p>
            <ul class="mt-4 space-y-2 text-xs text-slate-600 border-t border-slate-100 pt-4">
              <li class="flex items-center gap-2"><i data-lucide="check-circle-2" class="w-4 h-4 text-emerald-600 shrink-0"></i> Wajib melengkapi minimal 6x bimbingan</li>
              <li class="flex items-center gap-2"><i data-lucide="check-circle-2" class="w-4 h-4 text-emerald-600 shrink-0"></i> Melampirkan lembar penilaian instansi</li>
            </ul>
          </div>
          <button onclick="openServiceModal('seminar')" class="mt-6 w-full inline-flex items-center justify-center gap-2 bg-emerald-700 hover:bg-emerald-600 text-white font-semibold text-sm py-3 px-4 rounded-xl transition">
            <span>Daftar Seminar PKN</span>
            <i data-lucide="arrow-up-right" class="w-4 h-4"></i>
          </button>
        </div>
      </div>

      <!-- Riwayat Simulasi Pengajuan Sesi Ini -->
      <div id="submission-history-wrapper" class="hidden mt-8 bg-white rounded-2xl border border-emerald-200 p-6 shadow-sm">
        <div class="flex items-center justify-between mb-4">
          <div class="flex items-center gap-2">
            <span class="w-2.5 h-2.5 rounded-full bg-emerald-500"></span>
            <h3 class="font-display font-bold text-base text-navy-900">Riwayat Pengajuan Anda (Sesi Browser Ini)</h3>
          </div>
          <button onclick="clearLocalSubmissions()" class="text-xs text-rose-600 hover:underline font-medium">Hapus Riwayat Lokal</button>
        </div>
        <div id="submission-history-list" class="grid sm:grid-cols-2 lg:grid-cols-3 gap-4"></div>
      </div>
    </div>
  </section>

  <!-- ==================== 5. CEK STATUS & DOSEN PEMBIMBING ==================== -->
  <section id="cek-status" class="py-16 md:py-20 bg-white border-y border-slate-200/80">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="max-w-3xl mx-auto text-center mb-10">
        <span class="inline-block px-3 py-1 rounded-full bg-navy-50 text-navy-700 text-xs font-bold uppercase tracking-wider mb-3">
          Transparansi Akademik
        </span>
        <h2 class="font-display text-2xl sm:text-3xl font-extrabold text-navy-900">
          Cek Status PKN & Dosen Pembimbing
        </h2>
        <p class="text-slate-600 mt-2 text-sm sm:text-base">
          Masukkan <strong>NIM</strong> atau <strong>Nama Mahasiswa</strong> untuk memantau status verifikasi administrasi dan dosen pembimbing lapangan yang ditetapkan Prodi.
        </p>
      </div>

      <!-- Search & Filter Controls -->
      <div class="bg-slate-50 border border-slate-200 rounded-2xl p-4 sm:p-6 mb-6">
        <div class="grid md:grid-cols-12 gap-4 items-center">
          <div class="md:col-span-7 relative">
            <i data-lucide="search" class="w-5 h-5 text-slate-400 absolute left-3.5 top-1/2 -translate-y-1/2"></i>
            <input 
              type="text" 
              id="search-student-input" 
              placeholder="Cari berdasarkan NIM (misal: 23102010) atau Nama Mahasiswa..." 
              class="w-full pl-11 pr-4 py-3 rounded-xl bg-white border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-navy-600 focus:border-navy-600 transition"
            />
          </div>
          <div class="md:col-span-3">
            <select id="filter-status-select" class="w-full py-3 px-3.5 rounded-xl bg-white border border-slate-300 text-sm font-medium text-slate-700 focus:outline-none focus:ring-2 focus:ring-navy-600">
              <option value="ALL">Semua Status PKN</option>
              <option value="Disetujui">Disetujui</option>
              <option value="Sedang Berjalan">Sedang Berjalan</option>
              <option value="Siap Seminar">Siap Seminar</option>
              <option value="Selesai">Selesai</option>
            </select>
          </div>
          <div class="md:col-span-2">
            <button onclick="resetStudentSearch()" class="w-full py-3 px-4 rounded-xl bg-white hover:bg-slate-100 border border-slate-300 text-slate-700 text-sm font-semibold transition">
              Reset Filter
            </button>
          </div>
        </div>
      </div>

      <!-- Responsive Table -->
      <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse">
            <thead>
              <tr class="bg-navy-900 text-white text-xs uppercase tracking-wider">
                <th class="py-3.5 px-4 font-semibold">NIM</th>
                <th class="py-3.5 px-4 font-semibold">Nama Mahasiswa & Konsentrasi</th>
                <th class="py-3.5 px-4 font-semibold">Instansi Lokasi PKN</th>
                <th class="py-3.5 px-4 font-semibold">Dosen Pembimbing</th>
                <th class="py-3.5 px-4 font-semibold text-center">Status</th>
              </tr>
            </thead>
            <tbody id="student-table-body" class="divide-y divide-slate-200 text-sm">
              <!-- Diisi otomatis oleh JavaScript -->
            </tbody>
          </table>
        </div>
        <div id="empty-search-state" class="hidden py-12 px-4 text-center">
          <div class="w-12 h-12 rounded-full bg-slate-100 text-slate-400 flex items-center justify-center mx-auto mb-3">
            <i data-lucide="user-x" class="w-6 h-6"></i>
          </div>
          <p class="font-semibold text-slate-700">Data mahasiswa tidak ditemukan</p>
          <p class="text-xs text-slate-500 mt-1">Periksa kembali penulisan NIM atau nama mahasiswa yang dicari.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- ==================== 6. PUSAT UNDUHAN DOKUMEN & TEMPLATE ==================== -->
  <section id="dokumen" class="py-16 md:py-20 bg-slate-50">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex flex-col md:flex-row md:items-end justify-between mb-10 gap-4">
        <div>
          <span class="inline-block px-3 py-1 rounded-full bg-navy-100 text-navy-800 text-xs font-bold uppercase tracking-wider mb-3">
            Berkas & Format Resmi
          </span>
          <h2 class="font-display text-2xl sm:text-3xl font-extrabold text-navy-900">
            Pusat Unduhan Dokumen & Template PKN
          </h2>
          <p class="text-slate-600 mt-2 text-sm sm:text-base max-w-2xl">
            Gunakan format dokumen resmi Prodi S1 Administrasi Bisnis berikut. Anda dapat melihat pratinjau struktur isi maupun mengunduh template langsung.
          </p>
        </div>
      </div>

      <div id="documents-grid" class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
        <!-- Diisi oleh JavaScript -->
      </div>
    </div>
  </section>

  <!-- ==================== 7. PENGUMUMAN & FAQ (ACCORDION) ==================== -->
  <section id="faq" class="py-16 md:py-20 bg-white border-t border-slate-200/80">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="grid lg:grid-cols-12 gap-10">
        <!-- Kolom Kiri: Pengumuman Terkini -->
        <div class="lg:col-span-5 space-y-6">
          <div>
            <span class="inline-block px-3 py-1 rounded-full bg-amber-100 text-amber-800 text-xs font-bold uppercase tracking-wider mb-3">
              Papan Informasi
            </span>
            <h2 class="font-display text-2xl font-extrabold text-navy-900">
              Pengumuman Terbaru
            </h2>
            <p class="text-sm text-slate-600 mt-1">Informasi resmi dari Ketua Program Studi & TU FISIP.</p>
          </div>

          <div class="space-y-4">
            <article class="p-5 rounded-2xl bg-navy-50/70 border border-navy-100 space-y-2">
              <div class="flex items-center justify-between text-xs">
                <span class="px-2.5 py-0.5 rounded-md bg-navy-800 text-white font-bold">Penting</span>
                <span class="text-slate-500 font-medium">5 Desember 2026</span>
              </div>
              <h3 class="font-display font-bold text-base text-navy-900">
                Jadwal Pembekalan Wajib Mahasiswa PKN Gelombang I
              </h3>
              <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                Seluruh mahasiswa pendaftar PKN wajib hadir pada pembekalan teknis penyusunan laporan dan etika profesi pada <strong>Senin, 28 Desember 2026 pukul 09.00 WIB</strong> di Aula Gedung FISIP Lantai 2.
              </p>
            </article>

            <article class="p-5 rounded-2xl bg-slate-50 border border-slate-200/90 space-y-2">
              <div class="flex items-center justify-between text-xs">
                <span class="px-2.5 py-0.5 rounded-md bg-amber-500 text-navy-900 font-bold">Batas Berkas</span>
                <span class="text-slate-500 font-medium">1 Desember 2026</span>
              </div>
              <h3 class="font-display font-bold text-base text-navy-900">
                Batas Akhir Unggah Surat Balasan Instansi
              </h3>
              <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                Mahasiswa yang telah menerima surat persetujuan magang dari perusahaan/instansi diharapkan segera mengunggah bukti penerimaan paling lambat <strong>23 Desember 2026</strong> untuk penerbitan SK Pembimbing.
              </p>
            </article>

            <article class="p-5 rounded-2xl bg-slate-50 border border-slate-200/90 space-y-2">
              <div class="flex items-center justify-between text-xs">
                <span class="px-2.5 py-0.5 rounded-md bg-emerald-100 text-emerald-800 font-bold">Ketentuan Baru</span>
                <span class="text-slate-500 font-medium">24 November 2026</span>
              </div>
              <h3 class="font-display font-bold text-base text-navy-900">
                Pembaruan Format Logbook Digital & Penilaian Mitra
              </h3>
              <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                Lembar penilaian pembimbing lapangan (pamong) wajib dibubuhi stempel basah instansi dan dilampirkan pada bagian lampiran laporan akhir sebelum mendaftar seminar.
              </p>
            </article>
          </div>
        </div>

        <!-- Kolom Kanan: FAQ Accordion -->
        <div class="lg:col-span-7 space-y-6">
          <div>
            <span class="inline-block px-3 py-1 rounded-full bg-navy-50 text-navy-700 text-xs font-bold uppercase tracking-wider mb-3">
              Tanya Jawab
            </span>
            <h2 class="font-display text-2xl font-extrabold text-navy-900">
              Pertanyaan yang Sering Diajukan (FAQ)
            </h2>
            <p class="text-sm text-slate-600 mt-1">Jawaban cepat seputar aturan akademik PKN Administrasi Bisnis.</p>
          </div>

          <div id="faq-accordion" class="space-y-3">
            <!-- Diisi oleh JavaScript -->
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ==================== 8. FOOTER INFORMATIF ==================== -->
  <footer class="bg-navy-900 text-slate-300 pt-14 pb-8">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8 pb-10 border-b border-white/10">
        <!-- Kolom 1: Identitas -->
        <div class="lg:col-span-2 space-y-4">
          <div class="flex items-center gap-3">
            <div class="w-10 h-10 rounded-xl bg-navy-800 border border-gold-500/40 flex items-center justify-center text-gold-400">
              <i data-lucide="graduation-cap" class="w-6 h-6"></i>
            </div>
            <div>
              <h3 class="font-display font-bold text-white text-base">
                Portal Terpadu PKN — Administrasi Bisnis
              </h3>
              <p class="text-xs text-slate-400">FISIP Universitas Yudharta Pasuruan</p>
            </div>
          </div>
          <p class="text-sm text-slate-400 leading-relaxed max-w-md">
            Wadah layanan akademik dan administrasi Praktik Kerja Nyata (PKN) untuk mendukung kesiapan profesional mahasiswa Program Studi S1 Administrasi Bisnis di dunia kerja dan industri.
          </p>
          <div class="flex flex-wrap gap-2 pt-1">
            <span class="px-3 py-1 rounded-lg bg-white/5 border border-white/10 text-xs text-slate-300">Akreditasi Baik Sekali</span>
            <span class="px-3 py-1 rounded-lg bg-white/5 border border-white/10 text-xs text-slate-300">The Multicultural University</span>
          </div>
        </div>

        <!-- Kolom 2: Alamat Sekretariat -->
        <div class="space-y-3">
          <h4 class="font-display font-bold text-white text-sm uppercase tracking-wider">Sekretariat TU FISIP</h4>
          <ul class="space-y-2.5 text-sm text-slate-400">
            <li class="flex items-start gap-2.5">
              <i data-lucide="map-pin" class="w-4 h-4 text-gold-400 shrink-0 mt-1"></i>
              <span>Jl. Yudharta No. 07 (Pesantren Ngalah), Sengonagung, Kec. Purwosari, Kab. Pasuruan, Jawa Timur 67162</span>
            </li>
            <li class="flex items-center gap-2.5">
              <i data-lucide="building-2" class="w-4 h-4 text-gold-400 shrink-0"></i>
              <span>Gedung FISIP Lantai 1 — Ruang Tata Usaha</span>
            </li>
          </ul>
        </div>

        <!-- Kolom 3: Jam Layanan & Kontak -->
        <div class="space-y-3">
          <h4 class="font-display font-bold text-white text-sm uppercase tracking-wider">Jam Layanan & Kontak</h4>
          <ul class="space-y-2.5 text-sm text-slate-400">
            <li class="flex items-start gap-2.5">
              <i data-lucide="clock" class="w-4 h-4 text-gold-400 shrink-0 mt-1"></i>
              <span>Sabtu – Kamis: 08.00 – 15.00 WIB<br><span class="text-xs text-slate-500">(Hari Jumat Libur Akademik Kampus)</span></span>
            </li>
            <li class="flex items-center gap-2.5">
              <i data-lucide="mail" class="w-4 h-4 text-gold-400 shrink-0"></i>
              <span>adbis.fisip@yudharta.ac.id</span>
            </li>
            <li class="flex items-center gap-2.5">
              <i data-lucide="phone" class="w-4 h-4 text-gold-400 shrink-0"></i>
              <span>(0343) 611186 &bull; Ext. FISIP</span>
            </li>
          </ul>
        </div>
      </div>

      <div class="pt-6 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-slate-500">
        <p>&copy; 2026 Program Studi S1 Administrasi Bisnis — FISIP Universitas Yudharta Pasuruan.</p>
        <p>Siap di-host di GitHub Pages &bull; Terintegrasi Google Apps Script</p>
      </div>
    </div>
  </footer>

  <!-- ==================== MODAL 1: FORM PENGAJUAN LAYANAN PKN ==================== -->
  <div id="service-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-sm p-4 overflow-y-auto">
    <div class="bg-white rounded-2xl max-w-2xl w-full shadow-2xl border border-slate-200 overflow-hidden my-8 animate-fadeIn">
      <!-- Modal Header -->
      <div class="bg-navy-900 text-white px-6 py-4 flex items-center justify-between">
        <div>
          <span id="modal-service-tag" class="text-[11px] font-bold uppercase tracking-wider text-gold-400">Layanan 01</span>
          <h3 id="modal-service-title" class="font-display font-bold text-lg">Pengajuan Surat Permohonan Izin PKN</h3>
        </div>
        <button onclick="closeServiceModal()" class="p-2 rounded-lg text-slate-300 hover:text-white hover:bg-white/10 transition">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>

      <!-- Modal Form -->
      <form id="pkn-submission-form" class="p-6 space-y-4">
        <input type="hidden" id="form-service-type" value="izin" />

        <div class="grid sm:grid-cols-2 gap-4">
          <div>
            <label class="block text-xs font-bold text-slate-700 uppercase tracking-wide mb-1.5">NIM Mahasiswa *</label>
            <input type="text" id="input-nim" required placeholder="Contoh: 2310201045" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-navy-600" />
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 uppercase tracking-wide mb-1.5">Nama Lengkap *</label>
            <input type="text" id="input-nama" required placeholder="Nama sesuai KTM" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-navy-600" />
          </div>
        </div>

        <div class="grid sm:grid-cols-2 gap-4">
          <div>
            <label class="block text-xs font-bold text-slate-700 uppercase tracking-wide mb-1.5">Konsentrasi Peminatan *</label>
            <select id="input-konsentrasi" required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-navy-600">
              <option value="Manajemen Pemasaran & Bisnis Digital">Manajemen Pemasaran & Bisnis Digital</option>
              <option value="Manajemen Sumber Daya Manusia (SDM)">Manajemen Sumber Daya Manusia (SDM)</option>
              <option value="Manajemen Keuangan & Perbankan">Manajemen Keuangan & Perbankan</option>
              <option value="Administrasi Perkantoran & Kebijakan Bisnis">Administrasi Perkantoran & Kebijakan Bisnis</option>
            </select>
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 uppercase tracking-wide mb-1.5">No. WhatsApp Aktif *</label>
            <input type="tel" id="input-wa" required placeholder="0812xxxxxxxx" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-navy-600" />
          </div>
        </div>

        <div>
          <label class="block text-xs font-bold text-slate-700 uppercase tracking-wide mb-1.5">Nama Instansi / Perusahaan Tujuan *</label>
          <input type="text" id="input-instansi" required placeholder="Contoh: PT. Telkom Indonesia (Persero) Tbk. Witel Pasuruan" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-navy-600" />
        </div>

        <div>
          <label class="block text-xs font-bold text-slate-700 uppercase tracking-wide mb-1.5">Alamat Lengkap Instansi *</label>
          <textarea id="input-alamat" rows="2" required placeholder="Jalan, Kecamatan, Kota/Kabupaten instansi tujuan..." class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-navy-600"></textarea>
        </div>

        <div>
          <label id="label-topik" class="block text-xs font-bold text-slate-700 uppercase tracking-wide mb-1.5">Rencana Bidang Penempatan / Topik PKN *</label>
          <input type="text" id="input-topik" required placeholder="Contoh: Analisis Pelayanan Pelanggan & Administrasi Niaga" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-navy-600" />
        </div>

        <div class="bg-amber-50 border border-amber-200 rounded-xl p-3 text-xs text-amber-900 flex items-start gap-2.5">
          <i data-lucide="info" class="w-4 h-4 text-amber-600 shrink-0 mt-0.5"></i>
          <span>Setelah dikirim, sistem akan membuat bukti pratinjau pengajuan (dan otomatis mengirim ke Google Sheets jika Endpoint Apps Script sudah dikonfigurasi).</span>
        </div>

        <div class="pt-2 flex flex-wrap items-center justify-end gap-3 border-t border-slate-100">
          <button type="button" onclick="closeServiceModal()" class="px-4 py-2.5 rounded-xl border border-slate-300 text-slate-700 text-sm font-semibold hover:bg-slate-50 transition">
            Batal
          </button>
          <button type="submit" id="btn-submit-form" class="inline-flex items-center gap-2 bg-navy-800 hover:bg-navy-700 text-white text-sm font-bold px-6 py-2.5 rounded-xl shadow-sm transition">
            <i data-lucide="send" class="w-4 h-4 text-gold-400"></i>
            <span>Kirim Pengajuan Sekarang</span>
          </button>
        </div>
      </form>
    </div>
  </div>

  <!-- ==================== MODAL 2: PRATINJAU DOKUMEN / BUKTI PENGAJUAN ==================== -->
  <div id="preview-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-sm p-4 overflow-y-auto">
    <div class="bg-white rounded-2xl max-w-2xl w-full shadow-2xl border border-slate-200 overflow-hidden my-8">
      <div class="bg-navy-900 text-white px-6 py-4 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <i data-lucide="file-text" class="w-5 h-5 text-gold-400"></i>
          <h3 id="preview-modal-title" class="font-display font-bold text-base sm:text-lg">Pratinjau Dokumen</h3>
        </div>
        <button onclick="closePreviewModal()" class="p-2 rounded-lg text-slate-300 hover:text-white hover:bg-white/10 transition">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>
      <div class="p-6">
        <pre id="preview-modal-content" class="bg-slate-50 border border-slate-200 rounded-xl p-4 text-xs sm:text-sm font-mono text-slate-800 whitespace-pre-wrap leading-relaxed max-h-96 overflow-y-auto"></pre>
        <div class="mt-5 flex flex-wrap items-center justify-end gap-3">
          <button onclick="copyPreviewText()" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl border border-slate-300 hover:bg-slate-50 text-slate-700 text-sm font-semibold transition">
            <i data-lucide="copy" class="w-4 h-4"></i>
            <span>Salin Teks</span>
          </button>
          <button id="preview-download-btn" class="inline-flex items-center gap-2 bg-navy-800 hover:bg-navy-700 text-white text-sm font-semibold px-5 py-2.5 rounded-xl transition">
            <i data-lucide="download" class="w-4 h-4 text-gold-400"></i>
            <span>Unduh File (.txt)</span>
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- ==================== MODAL 3: KONFIGURASI GOOGLE APPS SCRIPT ==================== -->
  <div id="config-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-sm p-4">
    <div class="bg-white rounded-2xl max-w-lg w-full shadow-2xl border border-slate-200 overflow-hidden">
      <div class="bg-navy-900 text-white px-6 py-4 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <i data-lucide="settings" class="w-5 h-5 text-gold-400"></i>
          <h3 class="font-display font-bold text-base">Integrasi Google Apps Script Web App</h3>
        </div>
        <button onclick="closeConfigModal()" class="p-2 rounded-lg text-slate-300 hover:text-white hover:bg-white/10 transition">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>
      <div class="p-6 space-y-4">
        <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
          Karena GitHub Pages bersifat statis, admin Prodi dapat menempelkan URL <strong>Web App Google Apps Script</strong> (`https://script.google.com/macros/s/.../exec`) di bawah ini agar setiap pengajuan mahasiswa otomatis tersimpan ke Google Sheets.
        </p>
        <div>
          <label class="block text-xs font-bold text-slate-700 uppercase mb-1.5">URL Web App Google Apps Script</label>
          <input type="url" id="gas-endpoint-input" placeholder="https://script.google.com/macros/s/AKfycb.../exec" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-navy-600" />
        </div>
        <div class="flex items-center justify-between pt-2">
          <button type="button" onclick="resetGasEndpoint()" class="text-xs font-semibold text-rose-600 hover:underline">
            Gunakan Mode Simulasi Lokal
          </button>
          <div class="flex gap-2">
            <button type="button" onclick="closeConfigModal()" class="px-4 py-2 rounded-xl border border-slate-300 text-sm font-semibold text-slate-700">Tutup</button>
            <button type="button" onclick="saveGasEndpoint()" class="px-5 py-2 rounded-xl bg-navy-800 hover:bg-navy-700 text-white text-sm font-semibold">Simpan URL</button>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- ==================== TOAST NOTIFICATION ==================== -->
  <div id="toast-notification" class="fixed bottom-5 right-5 z-50 hidden items-center gap-3 bg-navy-900 text-white px-4 py-3.5 rounded-xl shadow-xl border border-white/15 max-w-sm">
    <i data-lucide="check-circle-2" class="w-5 h-5 text-emerald-400 shrink-0"></i>
    <p id="toast-message" class="text-xs sm:text-sm font-medium"></p>
  </div>

  <!-- ==================== JAVASCRIPT LOGIC ==================== -->
  <script>
    // Inisialisasi ikon Lucide
    lucide.createIcons();

    // ---------------- DATA SAMPEL REALISTIS ADMINISTRASI BISNIS UYP ----------------
    const sampleStudents = [
      {
        nim: "2310201008",
        nama: "Ahmad Rizal Firmansyah",
        konsentrasi: "Manajemen Pemasaran & Bisnis Digital",
        instansi: "PT. Bank Rakyat Indonesia (Persero) Tbk. KC Pasuruan",
        dosbing: "Dr. H. M. Nurul Huda, S.Sos., M.Si.",
        status: "Sedang Berjalan"
      },
      {
        nim: "2310201014",
        nama: "Siti Nur Fadilah",
        konsentrasi: "Manajemen Sumber Daya Manusia (SDM)",
        instansi: "Dinas Penanaman Modal dan Pelayanan Terpadu Satu Pintu (DPMPTSP) Kab. Pasuruan",
        dosbing: "Any Urwatul Wusko, S.AB., M.AB.",
        status: "Siap Seminar"
      },
      {
        nim: "2310201021",
        nama: "Muhammad Ilham Maulana",
        konsentrasi: "Manajemen Keuangan & Perbankan",
        instansi: "PT. HM Sampoerna Tbk. Plant Sukorejo Pasuruan",
        dosbing: "Dr. M. Dayat, M.M.",
        status: "Disetujui"
      },
      {
        nim: "2310201029",
        nama: "Dewi Anggraini Putri",
        konsentrasi: "Administrasi Perkantoran & Kebijakan Bisnis",
        instansi: "Kantor Pelayanan Kekayaan Negara dan Lelang (KPKNL) Sidoarjo",
        dosbing: "Lailatul Qomariyah, S.AB., M.AB.",
        status: "Selesai"
      },
      {
        nim: "2310201035",
        nama: "Bagus Pratama Putra",
        konsentrasi: "Manajemen Pemasaran & Bisnis Digital",
        instansi: "PT. Telkom Indonesia (Persero) Tbk. Witel Pasuruan",
        dosbing: "Any Urwatul Wusko, S.AB., M.AB.",
        status: "Sedang Berjalan"
      },
      {
        nim: "2310201042",
        nama: "Nabila Khairunnisa",
        konsentrasi: "Manajemen Sumber Daya Manusia (SDM)",
        instansi: "PT. Amerta Indah Otsuka — Kejayan Pasuruan",
        dosbing: "Dr. H. M. Nurul Huda, S.Sos., M.Si.",
        status: "Siap Seminar"
      },
      {
        nim: "2310201051",
        nama: "Fajar Shodiq Al-Amin",
        konsentrasi: "Administrasi Perkantoran & Kebijakan Bisnis",
        instansi: "Badan Pendapatan Daerah (BAPENDA) Kabupaten Pasuruan",
        dosbing: "Rizal Ula Ananta Fauzi, S.E., M.M.",
        status: "Disetujui"
      }
    ];

    // ---------------- DATA 6 TAHAP ALUR PKN ----------------
    const pknSteps = [
      {
        step: 1,
        title: "Pengajuan Surat Pengantar Instansi",
        short: "Isi form pengajuan surat permohonan izin PKN ke perusahaan/instansi tujuan.",
        desc: "Mahasiswa menentukan instansi/perusahaan tujuan yang relevan dengan bidang Administrasi Bisnis (Pemasaran, SDM, Keuangan, Operasional, atau Administrasi Perkantoran), lalu mengisi formulir pengajuan surat pengantar melalui portal ini.",
        req: "Dokumen Dibutuhkan: Transkrip Nilai Sementara (min. 100 SKS) & KRS Semester Berjalan.",
        serviceType: "izin",
        btnText: "Ajukan Surat Pengantar"
      },
      {
        step: 2,
        title: "Verifikasi TU & Penerbitan Surat",
        short: "Validasi syarat SKS oleh TU FISIP dan penandatanganan surat oleh Dekan.",
        desc: "Staf Tata Usaha FISIP memverifikasi kelengkapan syarat akademik mahasiswa dalam waktu maksimal 2 hari kerja. Surat pengantar resmi dapat diambil di ruang TU FISIP atau diunduh salinannya.",
        req: "Output: Surat Pengantar Resmi Dekan FISIP Universitas Yudharta Pasuruan.",
        serviceType: "izin",
        btnText: "Cek Layanan Surat"
      },
      {
        step: 3,
        title: "Penetapan Dosen Pembimbing",
        short: "Unggah surat balasan instansi & registrasi peserta untuk mendapat SK Dosbing.",
        desc: "Setelah memperoleh surat penerimaan dari instansi tujuan, mahasiswa wajib mendaftarkan diri sebagai peserta PKN aktif agar Ketua Prodi Administrasi Bisnis menerbitkan SK Dosen Pembimbing Lapangan.",
        req: "Dokumen Dibutuhkan: Scan Surat Balasan Penerimaan dari Instansi.",
        serviceType: "peserta",
        btnText: "Daftar Peserta & Dosbing"
      },
      {
        step: 4,
        title: "Pelaksanaan PKN & Logbook",
        short: "Magang selama 30–45 hari kerja disertai pengisian catatan kegiatan harian.",
        desc: "Mahasiswa melaksanakan praktik kerja sesuai jam operasional instansi dengan menjaga etika almamater, mengisi logbook kegiatan harian yang diparaf pamong instansi, serta berkonsultasi dengan Dosen Pembimbing.",
        req: "Ketentuan: Minimal 6 kali bimbingan terstruktur & nilai pamong berstempel instansi.",
        serviceType: "peserta",
        btnText: "Unduh Format Logbook"
      },
      {
        step: 5,
        title: "Pendaftaran Ujian / Seminar PKN",
        short: "Daftar seminar hasil PKN setelah draf laporan disetujui Dosen Pembimbing.",
        desc: "Setelah selesai magang dan draf laporan disetujui (ACC) oleh Dosen Pembimbing, mahasiswa mendaftarkan jadwal seminar hasil PKN untuk mempresentasikan temuan analisis administrasi bisnis di lokasi magang.",
        req: "Dokumen Dibutuhkan: Lembar ACC Dosbing, Logbook, & Form Penilaian Instansi.",
        serviceType: "seminar",
        btnText: "Daftar Seminar PKN"
      },
      {
        step: 6,
        title: "Revisi & Unggah Laporan Akhir",
        short: "Penyerahan laporan terjilid dan pengesahan nilai akhir mata kuliah PKN.",
        desc: "Mahasiswa menyelesaikan revisi pasca-seminar (maksimal 7 hari kerja), meminta pengesahan Ketua Prodi & Dekan, lalu menyerahkan 1 eksemplar laporan ke Perpustakaan/Prodi untuk input nilai KHS.",
        req: "Output: Nilai Akhir Mata Kuliah Praktik Kerja Nyata (4 SKS) pada SIAKAD.",
        serviceType: "seminar",
        btnText: "Lihat Template Laporan"
      }
    ];

    // ---------------- DATA DOKUMEN & TEMPLATE ----------------
    const pknDocuments = [
      {
        id: "pedoman",
        title: "Buku Pedoman PKN Administrasi Bisnis",
        category: "Panduan Resmi",
        format: "TXT / Ringkasan Standar",
        size: "Edisi 2026",
        desc: "Ketentuan umum, tata tertib mahasiswa di instansi, bobot penilaian pamong & dosen, serta sistematika penulisan laporan PKN.",
        filename: "Pedoman_PKN_AdminBisnis_UYP_2026.txt",
        content: `RINGKASAN PEDOMAN PRAKTIK KERJA NYATA (PKN)
PROGRAM STUDI S1 ADMINISTRASI BISNIS
FAKULTAS ILMU SOSIAL DAN ILMU POLITIK
UNIVERSITAS YUDHARTA PASURUAN

A. TUJUAN PKN
Memberikan pengalaman kerja nyata bagi mahasiswa Administrasi Bisnis dalam menerapkan teori manajemen pemasaran, SDM, keuangan, operasional, dan administrasi perkantoran.

B. PERSYARATAN AKADEMIK
1. Terdaftar sebagai mahasiswa aktif pada semester berjalan.
2. Telah menempuh minimal 100 SKS dengan IPK >= 2.75.
3. Tidak memiliki nilai E pada mata kuliah wajib program studi.

C. KOMPONEN PENILAIAN
1. Nilai Pembimbing Lapangan (Pamong Instansi) : 40%
2. Nilai Bimbingan & Kedisiplinan (Dosbing)    : 30%
3. Nilai Ujian / Seminar Laporan PKN           : 30%`
      },
      {
        id: "kesediaan",
        title: "Form Kesediaan Instansi / Mitra PKN",
        category: "Formulir Mitra",
        format: "Template Surat",
        size: "Siap Cetak",
        desc: "Format surat keterangan kesediaan menerima mahasiswa PKN apabila instansi belum memiliki format surat balasan tersendiri.",
        filename: "Form_Kesediaan_Instansi_PKN_UYP.txt",
        content: `SURAT KETERANGAN KESEDIAAN MENERIMA MAHASISWA PKN
Nomor: ....../....../2026

Yang bertanda tangan di bawah ini:
Nama Pimpinan / HRD : ....................................................
Jabatan             : ....................................................
Nama Instansi       : ....................................................
Alamat Instansi     : ....................................................

Menyatakan BERSEDIA menerima mahasiswa Program Studi S1 Administrasi Bisnis, FISIP Universitas Yudharta Pasuruan:
1. Nama / NIM : .................................... / ....................
2. Nama / NIM : .................................... / ....................

Untuk melaksanakan Praktik Kerja Nyata (PKN) terhitung mulai tanggal ............ s.d. ............ 2027.

Pasuruan, .................... 2026
Pimpinan / Pembimbing Lapangan,

(Tanda Tangan & Stempel Instansi)`
      },
      {
        id: "logbook",
        title: "Lembar Bimbingan & Logbook Harian PKN",
        category: "Logbook Kegiatan",
        format: "Template Tabel",
        size: "Wajib Diisi",
        desc: "Catatan aktivitas kerja harian di instansi serta kartu kendali konsultasi penyusunan laporan dengan Dosen Pembimbing.",
        filename: "Template_Logbook_dan_Bimbingan_PKN.txt",
        content: `LOGBOOK KEGIATAN HARIAN PRAKTIK KERJA NYATA (PKN)
PRODI S1 ADMINISTRASI BISNIS - FISIP UNIV. YUDHARTA PASURUAN

Nama Mahasiswa : ........................................
NIM            : ........................................
Instansi PKN   : ........................................
Pembimbing     : ........................................

----------------------------------------------------------------------
No | Hari/Tanggal | Uraian Aktivitas / Pekerjaan | Paraf Pamong
----------------------------------------------------------------------
1  |              |                              |
2  |              |                              |
3  |              |                              |
4  |              |                              |
5  |              |                              |
----------------------------------------------------------------------

Mengetahui,
Pembimbing Lapangan (Instansi)          Dosen Pembimbing Prodi


(...........................)           (...........................)`
      },
      {
        id: "laporan",
        title: "Template Sistematika Laporan Akhir PKN",
        category: "Format Laporan",
        format: "Outline Bab I–V",
        size: "Standar Prodi",
        desc: "Struktur resmi penulisan laporan PKN mulai dari halaman pengesahan, profil perusahaan, analisis masalah bisnis, hingga saran.",
        filename: "Template_Sistematika_Laporan_PKN_Adbis.txt",
        content: `SISTEMATIKA LAPORAN AKHIR PRAKTIK KERJA NYATA (PKN)
PRODI S1 ADMINISTRASI BISNIS - FISIP UNIVERSITAS YUDHARTA PASURUAN

HALAMAN JUDUL (COVER)
HALAMAN PENGESAHAN (Dosen Pembimbing, Ketua Prodi, Dekan FISIP)
KATA PENGANTAR
DAFTAR ISI, DAFTAR TABEL, DAFTAR GAMBAR, DAFTAR LAMPIRAN

BAB I PENDAHULUAN
  1.1 Latar Belakang Pemilihan Lokasi PKN
  1.2 Tujuan dan Manfaat Praktik Kerja Nyata
  1.3 Waktu dan Tempat Pelaksanaan PKN

BAB II GAMBARAN UMUM INSTANSI / PERUSAHAAN
  2.1 Sejarah Singkat dan Profil Instansi
  2.2 Visi, Misi, dan Struktur Organisasi
  2.3 Bidang Usaha / Layanan Utama

BAB III PELAKSANAAN DAN PEMBAHASAN
  3.1 Deskripsi Bidang Kerja Selama PKN
  3.2 Analisis Permasalahan Administrasi Bisnis (Pemasaran/SDM/Keuangan/Operasional)
  3.3 Solusi dan Rekomendasi Manajerial

BAB IV PENUTUP
  4.1 Kesimpulan
  4.2 Saran bagi Instansi dan Program Studi

DAFTAR PUSTAKA
LAMPIRAN (Surat Izin, Surat Balasan, Logbook, Form Nilai Pamong, Dokumentasi)`
      },
      {
        id: "penilaian",
        title: "Lembar Penilaian Pembimbing Lapangan",
        category: "Instrumen Nilai",
        format: "Form Penilaian",
        size: "Rahasia/Amplop",
        desc: "Rubrik evaluasi kinerja mahasiswa selama magang (kedisiplinan, inisiatif, kerja sama tim, dan penguasaan administrasi).",
        filename: "Lembar_Penilaian_Instansi_PKN_UYP.txt",
        content: `LEMBAR PENILAIAN PEMBIMBING LAPANGAN (PAMONG INSTANSI)
PRAKTIK KERJA NYATA (PKN) - PRODI ADMINISTRASI BISNIS UYP

Nama Mahasiswa : ........................................
NIM            : ........................................
Instansi       : ........................................

ASPEK PENILAIAN (Skala 0 - 100):
1. Kedisiplinan & Ketepatan Waktu Kerja      : ........
2. Etika Profesi & Komunikasi Organisasi     : ........
3. Kemampuan Kerja Sama Tim (Teamwork)       : ........
4. Penguasaan Tugas Administrasi Bisnis      : ........
5. Inisiatif & Tanggung Jawab Penyelesaian   : ........
-------------------------------------------------------
RATA-RATA NILAI INSTANSI                     : ........

Pasuruan, .................... 2027
Pembimbing Lapangan,

(Nama Terang, Tanda Tangan & Stempel Basah)`
      },
      {
        id: "berita-acara",
        title: "Berita Acara Seminar Hasil PKN",
        category: "Berkas Ujian",
        format: "Form Seminar",
        size: "Syarat Kelulusan",
        desc: "Dokumen resmi pelaksanaan ujian seminar laporan PKN yang ditandatangani oleh Dosen Penguji / Pembimbing.",
        filename: "Berita_Acara_Seminar_PKN_UYP.txt",
        content: `BERITA ACARA UJIAN SEMINAR PRAKTIK KERJA NYATA (PKN)
PRODI S1 ADMINISTRASI BISNIS - FISIP UNIVERSITAS YUDHARTA PASURUAN

Pada hari ini ............ tanggal ...... bulan ............ tahun 2027, telah dilaksanakan Ujian Seminar Laporan Praktik Kerja Nyata (PKN) atas nama:

Nama Mahasiswa : ........................................
NIM            : ........................................
Judul Laporan  : ........................................
Lokasi PKN     : ........................................

Dinyatakan: [ LULUS / LULUS DENGAN REVISI / MENGULANG ]
Nilai Seminar : ........ (Huruf: ....)

Dosen Pembimbing / Penguji,


(........................................)`
      }
    ];

    // ---------------- DATA FAQ ----------------
    const faqItems = [
      {
        q: "Berapa syarat minimal SKS untuk mendaftar Praktik Kerja Nyata (PKN)?",
        a: "Mahasiswa Prodi S1 Administrasi Bisnis wajib telah menempuh dan lulus minimal 100 SKS dengan IPK paling rendah 2.75 serta tidak memiliki nilai E pada mata kuliah wajib program studi."
      },
      {
        q: "Apakah pelaksanaan PKN dilakukan secara individu atau berkelompok?",
        a: "PKN dapat dilaksanakan secara individu maupun berkelompok maksimal 3 (tiga) orang mahasiswa dalam satu instansi/perusahaan yang sama, dengan penempatan unit/divisi dan fokus topik laporan yang berbeda."
      },
      {
        q: "Kriteria instansi atau perusahaan seperti apa yang diperbolehkan sebagai lokasi PKN?",
        a: "Instansi harus berbadan hukum jelas dan memiliki struktur organisasi serta fungsi administrasi bisnis yang terukur, seperti instansi pemerintah (Dinas/Pemkab/Kecamatan), BUMN/BUMD, lembaga keuangan/perbankan, koperasi berbadan hukum, maupun perusahaan swasta skala menengah hingga besar."
      },
      {
        q: "Berapa lama durasi pelaksanaan PKN di instansi?",
        a: "Durasi pelaksanaan PKN adalah minimal 30 hari kerja hingga 45 hari kerja efektif (setara 1,5 sampai 2 bulan) mengikuti jam kerja resmi instansi mitra."
      },
      {
        q: "Bagaimana jika instansi meminta surat pengantar sebelum menetapkan kuota penerimaan?",
        a: "Mahasiswa dapat mengajukan Surat Permohonan Izin PKN terlebih dahulu melalui Layanan 01 di portal ini. Setelah instansi menerbitkan surat balasan penerimaan, barulah mahasiswa mendaftar di Layanan 02 untuk mendapatkan SK Dosen Pembimbing."
      }
    ];

    // ---------------- RENDER TIMELINE STEPS ----------------
    function renderTimelineSteps(activeStep = 1) {
      const container = document.getElementById("timeline-steps");
      container.innerHTML = pknSteps.map(item => {
        const isActive = item.step === activeStep;
        return `
          <button 
            type="button"
            onclick="selectTimelineStep(${item.step})"
            class="text-left p-5 rounded-2xl border transition-all flex flex-col justify-between ${
              isActive 
                ? 'bg-navy-900 text-white border-navy-900 shadow-lg ring-2 ring-gold-400' 
                : 'bg-white hover:bg-slate-50 text-slate-800 border-slate-200 shadow-sm'
            }"
          >
            <div>
              <div class="flex items-center justify-between mb-3">
                <span class="w-8 h-8 rounded-lg flex items-center justify-center font-display font-extrabold text-sm ${
                  isActive ? 'bg-gold-500 text-navy-900' : 'bg-navy-50 text-navy-800'
                }">
                  0${item.step}
                </span>
                <span class="text-[11px] font-semibold uppercase tracking-wider ${
                  isActive ? 'text-gold-400' : 'text-slate-400'
                }">
                  Tahap ${item.step}
                </span>
              </div>
              <h3 class="font-display font-bold text-base ${isActive ? 'text-white' : 'text-navy-900'}">
                ${item.title}
              </h3>
              <p class="text-xs mt-1.5 leading-relaxed ${isActive ? 'text-slate-300' : 'text-slate-600'}">
                ${item.short}
              </p>
            </div>
            <div class="mt-4 pt-3 border-t ${isActive ? 'border-white/15 text-gold-400' : 'border-slate-100 text-navy-700'} flex items-center justify-between text-xs font-semibold">
              <span>Lihat rincian</span>
              <i data-lucide="chevron-right" class="w-4 h-4"></i>
            </div>
          </button>
        `;
      }).join("");
      lucide.createIcons();
    }

    function selectTimelineStep(stepNumber) {
      renderTimelineSteps(stepNumber);
      const data = pknSteps.find(s => s.step === stepNumber);
      if (!data) return;

      document.getElementById("detail-step-badge").textContent = `Tahap ${data.step}`;
      document.getElementById("detail-step-title").textContent = data.title;
      document.getElementById("detail-step-desc").textContent = data.desc;
      document.getElementById("detail-step-req").textContent = data.req;

      const actionBtn = document.getElementById("detail-step-action");
      actionBtn.innerHTML = `<span>${data.btnText}</span><i data-lucide="arrow-right" class="w-4 h-4"></i>`;
      actionBtn.onclick = () => {
        if (data.step === 4) {
          openDocumentPreview("logbook");
        } else if (data.step === 6) {
          openDocumentPreview("laporan");
        } else {
          openServiceModal(data.serviceType);
        }
      };
      lucide.createIcons();
    }

    // ---------------- RENDER TABEL STATUS MAHASISWA ----------------
    function getStatusBadge(status) {
      const styles = {
        "Disetujui": "bg-sky-100 text-sky-800 border-sky-200",
        "Sedang Berjalan": "bg-amber-100 text-amber-800 border-amber-200",
        "Siap Seminar": "bg-purple-100 text-purple-800 border-purple-200",
        "Selesai": "bg-emerald-100 text-emerald-800 border-emerald-200"
      };
      const cls = styles[status] || "bg-slate-100 text-slate-700 border-slate-200";
      return `<span class="inline-flex items-center px-2.5 py-1 rounded-full text-xs font-bold border ${cls}">${status}</span>`;
    }

    function renderStudentTable(list) {
      const tbody = document.getElementById("student-table-body");
      const emptyState = document.getElementById("empty-search-state");

      if (!list.length) {
        tbody.innerHTML = "";
        emptyState.classList.remove("hidden");
        return;
      }

      emptyState.classList.add("hidden");
      tbody.innerHTML = list.map(mhs => `
        <tr class="hover:bg-slate-50/90 transition">
          <td class="py-3.5 px-4 font-mono text-xs font-bold text-navy-800 whitespace-nowrap">${mhs.nim}</td>
          <td class="py-3.5 px-4">
            <div class="font-semibold text-slate-900">${mhs.nama}</div>
            <div class="text-xs text-slate-500">${mhs.konsentrasi}</div>
          </td>
          <td class="py-3.5 px-4 text-slate-700 max-w-xs">${mhs.instansi}</td>
          <td class="py-3.5 px-4 font-medium text-navy-900">${mhs.dosbing}</td>
          <td class="py-3.5 px-4 text-center whitespace-nowrap">${getStatusBadge(mhs.status)}</td>
        </tr>
      `).join("");
    }

    function filterStudents() {
      const keyword = document.getElementById("search-student-input").value.trim().toLowerCase();
      const statusFilter = document.getElementById("filter-status-select").value;

      // Gabungkan data sampel dengan data pengajuan lokal jika ada
      const localSubmissions = JSON.parse(localStorage.getItem("uyp_pkn_submissions") || "[]");
      const mappedLocal = localSubmissions.map(sub => ({
        nim: sub.nim,
        nama: sub.nama,
        konsentrasi: sub.konsentrasi,
        instansi: sub.instansi,
        dosbing: "Menunggu Ploting Prodi",
        status: "Disetujui"
      }));

      const combined = [...mappedLocal, ...sampleStudents];

      const filtered = combined.filter(item => {
        const matchText = item.nim.toLowerCase().includes(keyword) || item.nama.toLowerCase().includes(keyword);
        const matchStatus = statusFilter === "ALL" || item.status === statusFilter;
        return matchText && matchStatus;
      });

      renderStudentTable(filtered);
    }

    function resetStudentSearch() {
      document.getElementById("search-student-input").value = "";
      document.getElementById("filter-status-select").value = "ALL";
      filterStudents();
    }

    document.getElementById("search-student-input").addEventListener("input", filterStudents);
    document.getElementById("filter-status-select").addEventListener("change", filterStudents);

    // ---------------- RENDER PUSAT DOKUMEN ----------------
    function renderDocuments() {
      const grid = document.getElementById("documents-grid");
      grid.innerHTML = pknDocuments.map(doc => `
        <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm hover:shadow-md transition flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between gap-2 mb-3">
              <span class="px-2.5 py-1 rounded-lg bg-navy-50 text-navy-700 text-xs font-bold">${doc.category}</span>
              <span class="text-xs text-slate-400 font-medium">${doc.size}</span>
            </div>
            <h3 class="font-display font-bold text-base text-navy-900">${doc.title}</h3>
            <p class="text-xs sm:text-sm text-slate-600 mt-2 leading-relaxed">${doc.desc}</p>
          </div>
          <div class="mt-5 pt-4 border-t border-slate-100 flex items-center gap-2">
            <button onclick="openDocumentPreview('${doc.id}')" class="flex-1 inline-flex items-center justify-center gap-1.5 py-2 px-3 rounded-xl border border-slate-300 hover:bg-slate-50 text-slate-700 text-xs font-semibold transition">
              <i data-lucide="eye" class="w-3.5 h-3.5"></i>
              <span>Pratinjau</span>
            </button>
            <button onclick="downloadTextFile('${doc.filename}', '${doc.id}')" class="flex-1 inline-flex items-center justify-center gap-1.5 py-2 px-3 rounded-xl bg-navy-800 hover:bg-navy-700 text-white text-xs font-semibold transition">
              <i data-lucide="download" class="w-3.5 h-3.5 text-gold-400"></i>
              <span>Unduh</span>
            </button>
          </div>
        </div>
      `).join("");
      lucide.createIcons();
    }

    // ---------------- RENDER FAQ ACCORDION ----------------
    function renderFaq() {
      const container = document.getElementById("faq-accordion");
      container.innerHTML = faqItems.map((item, idx) => `
        <div class="border border-slate-200 rounded-2xl overflow-hidden bg-slate-50/50">
          <button 
            type="button" 
            onclick="toggleFaq(${idx})"
            class="w-full px-5 py-4 text-left flex items-center justify-between gap-4 hover:bg-slate-50 transition"
          >
            <span class="font-display font-bold text-sm sm:text-base text-navy-900">${item.q}</span>
            <i id="faq-icon-${idx}" data-lucide="chevron-down" class="w-5 h-5 text-navy-700 shrink-0 transition-transform duration-200"></i>
          </button>
          <div id="faq-answer-${idx}" class="${idx === 0 ? '' : 'hidden'} px-5 pb-4 text-xs sm:text-sm text-slate-600 leading-relaxed border-t border-slate-200/60 pt-3 bg-white">
            ${item.a}
          </div>
        </div>
      `).join("");
      lucide.createIcons();
      if (faqItems.length > 0) {
        document.getElementById("faq-icon-0").classList.add("rotate-180");
      }
    }

    function toggleFaq(index) {
      const answer = document.getElementById(`faq-answer-${index}`);
      const icon = document.getElementById(`faq-icon-${index}`);
      answer.classList.toggle("hidden");
      icon.classList.toggle("rotate-180");
    }

    // ---------------- MODAL LAYANAN & SUBMIT FORM ----------------
    const serviceMeta = {
      izin: {
        tag: "Layanan 01 — Surat Pengantar",
        title: "Pengajuan Surat Permohonan Izin PKN",
        topikLabel: "Rencana Bidang Penempatan / Topik PKN *"
      },
      peserta: {
        tag: "Layanan 02 — Registrasi Aktif",
        title: "Pendaftaran Peserta & Kelompok PKN",
        topikLabel: "Nomor Surat Balasan Instansi & Bidang Divisi *"
      },
      seminar: {
        tag: "Layanan 03 — Ujian Akhir PKN",
        title: "Pendaftaran Ujian / Seminar Laporan PKN",
        topikLabel: "Judul Lengkap Laporan Akhir PKN *"
      }
    };

    function openServiceModal(type) {
      const meta = serviceMeta[type] || serviceMeta.izin;
      document.getElementById("form-service-type").value = type;
      document.getElementById("modal-service-tag").textContent = meta.tag;
      document.getElementById("modal-service-title").textContent = meta.title;
      document.getElementById("label-topik").textContent = meta.topikLabel;

      const modal = document.getElementById("service-modal");
      modal.classList.remove("hidden");
      modal.classList.add("flex");
    }

    function closeServiceModal() {
      const modal = document.getElementById("service-modal");
      modal.classList.add("hidden");
      modal.classList.remove("flex");
    }

    document.getElementById("pkn-submission-form").addEventListener("submit", async function(e) {
      e.preventDefault();

      const btn = document.getElementById("btn-submit-form");
      const originalHtml = btn.innerHTML;
      btn.disabled = true;
      btn.innerHTML = `<span>Memproses Pengajuan...</span>`;

      const type = document.getElementById("form-service-type").value;
      const payload = {
        id: "PKN-" + Math.floor(100000 + Math.random() * 900000),
        timestamp: new Date().toLocaleString("id-ID"),
        layanan: serviceMeta[type].title,
        nim: document.getElementById("input-nim").value.trim(),
        nama: document.getElementById("input-nama").value.trim(),
        konsentrasi: document.getElementById("input-konsentrasi").value,
        wa: document.getElementById("input-wa").value.trim(),
        instansi: document.getElementById("input-instansi").value.trim(),
        alamat: document.getElementById("input-alamat").value.trim(),
        topik: document.getElementById("input-topik").value.trim()
      };

      // Cek apakah endpoint Google Apps Script sudah diatur
      const gasUrl = localStorage.getItem("uyp_gas_endpoint");
      if (gasUrl) {
        try {
          await fetch(gasUrl, {
            method: "POST",
            mode: "no-cors",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify(payload)
          });
        } catch (err) {
          console.warn("Pengiriman ke GAS endpoint gagal, menyimpan lokal:", err);
        }
      }

      // Simpan ke localStorage untuk riwayat & tabel cek status
      const existing = JSON.parse(localStorage.getItem("uyp_pkn_submissions") || "[]");
      existing.unshift(payload);
      localStorage.setItem("uyp_pkn_submissions", JSON.stringify(existing));

      btn.disabled = false;
      btn.innerHTML = originalHtml;
      closeServiceModal();
      this.reset();

      renderLocalSubmissions();
      filterStudents();
      showToast(`Pengajuan ${payload.id} berhasil direkam!`);

      // Tampilkan bukti pratinjau pengajuan otomatis
      const receiptText = `BUKTI PENGAJUAN ADMINISTRASI PKN ONLINE
PRODI S1 ADMINISTRASI BISNIS — FISIP UNIV. YUDHARTA PASURUAN
================================================================
Kode Registrasi : ${payload.id}
Waktu Pengajuan : ${payload.timestamp}
Jenis Layanan   : ${payload.layanan}

DATA MAHASISWA
NIM             : ${payload.nim}
Nama Lengkap    : ${payload.nama}
Konsentrasi     : ${payload.konsentrasi}
No. WhatsApp    : ${payload.wa}

DATA INSTANSI & TOPIK
Instansi Tujuan : ${payload.instansi}
Alamat Instansi : ${payload.alamat}
Topik / Keterangan: ${payload.topik}
================================================================
Catatan: Tunjukkan bukti ini ke Staf TU FISIP untuk verifikasi berkas.`;

      openCustomPreview(`Bukti Pengajuan (${payload.id})`, `${payload.id}_${payload.nim}.txt`, receiptText);
    });

    function renderLocalSubmissions() {
      const list = JSON.parse(localStorage.getItem("uyp_pkn_submissions") || "[]");
      const wrapper = document.getElementById("submission-history-wrapper");
      const container = document.getElementById("submission-history-list");

      if (!list.length) {
        wrapper.classList.add("hidden");
        return;
      }

      wrapper.classList.remove("hidden");
      container.innerHTML = list.map(item => `
        <div class="p-4 rounded-xl bg-slate-50 border border-slate-200 space-y-1.5">
          <div class="flex items-center justify-between">
            <span class="font-mono text-xs font-bold text-navy-800">${item.id}</span>
            <span class="text-[11px] text-emerald-700 font-bold bg-emerald-100 px-2 py-0.5 rounded">Terkirim</span>
          </div>
          <p class="font-bold text-sm text-slate-900">${item.nama} (${item.nim})</p>
          <p class="text-xs text-slate-600 line-clamp-1">${item.instansi}</p>
          <p class="text-[11px] text-slate-400 pt-1">${item.layanan}</p>
        </div>
      `).join("");
    }

    function clearLocalSubmissions() {
      localStorage.removeItem("uyp_pkn_submissions");
      renderLocalSubmissions();
      filterStudents();
      showToast("Riwayat simulasi lokal telah dibersihkan.");
    }

    // ---------------- MODAL PRATINJAU & UNDUH DOKUMEN ----------------
    let currentPreviewFilename = "dokumen_pkn.txt";

    function openDocumentPreview(docId) {
      const doc = pknDocuments.find(d => d.id === docId);
      if (!doc) return;
      openCustomPreview(doc.title, doc.filename, doc.content);
    }

    function openCustomPreview(title, filename, content) {
      currentPreviewFilename = filename;
      document.getElementById("preview-modal-title").textContent = title;
      document.getElementById("preview-modal-content").textContent = content;

      const dlBtn = document.getElementById("preview-download-btn");
      dlBtn.onclick = () => triggerDownload(filename, content);

      const modal = document.getElementById("preview-modal");
      modal.classList.remove("hidden");
      modal.classList.add("flex");
    }

    function closePreviewModal() {
      const modal = document.getElementById("preview-modal");
      modal.classList.add("hidden");
      modal.classList.remove("flex");
    }

    function downloadTextFile(filename, docId) {
      const doc = pknDocuments.find(d => d.id === docId);
      if (!doc) return;
      triggerDownload(filename, doc.content);
    }

    function triggerDownload(filename, textContent) {
      const blob = new Blob([textContent], { type: "text/plain;charset=utf-8" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = filename;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
      showToast(`Mengunduh ${filename}...`);
    }

    function copyPreviewText() {
      const text = document.getElementById("preview-modal-content").textContent;
      const tempArea = document.createElement("textarea");
      tempArea.value = text;
      document.body.appendChild(tempArea);
      tempArea.select();
      document.execCommand("copy");
      document.body.removeChild(tempArea);
      showToast("Isi dokumen berhasil disalin ke clipboard.");
    }

    // ---------------- KONFIGURASI GOOGLE APPS SCRIPT ENDPOINT ----------------
    function openConfigModal() {
      const savedUrl = localStorage.getItem("uyp_gas_endpoint") || "";
      document.getElementById("gas-endpoint-input").value = savedUrl;
      const modal = document.getElementById("config-modal");
      modal.classList.remove("hidden");
      modal.classList.add("flex");
    }

    function closeConfigModal() {
      const modal = document.getElementById("config-modal");
      modal.classList.add("hidden");
      modal.classList.remove("flex");
    }

    function saveGasEndpoint() {
      const val = document.getElementById("gas-endpoint-input").value.trim();
      if (!val) {
        resetGasEndpoint();
        return;
      }
      localStorage.setItem("uyp_gas_endpoint", val);
      updateEndpointBadge();
      closeConfigModal();
      showToast("Endpoint Google Apps Script berhasil disimpan!");
    }

    function resetGasEndpoint() {
      localStorage.removeItem("uyp_gas_endpoint");
      document.getElementById("gas-endpoint-input").value = "";
      updateEndpointBadge();
      closeConfigModal();
      showToast("Beralih ke Mode Simulasi Lokal.");
    }

    function updateEndpointBadge() {
      const badge = document.getElementById("endpoint-badge");
      const savedUrl = localStorage.getItem("uyp_gas_endpoint");
      if (savedUrl) {
        badge.className = "inline-flex items-center gap-1.5 font-semibold text-emerald-300";
        badge.innerHTML = `<span class="w-2 h-2 rounded-full bg-emerald-400"></span>Terhubung Google Sheets`;
      } else {
        badge.className = "inline-flex items-center gap-1.5 font-semibold text-amber-300";
        badge.innerHTML = `<span class="w-2 h-2 rounded-full bg-amber-400"></span>Mode Simulasi Lokal`;
      }
    }

    // ---------------- MOBILE MENU & TOAST ----------------
    const mobileMenuBtn = document.getElementById("mobile-menu-btn");
    const mobileMenu = document.getElementById("mobile-menu");

    mobileMenuBtn.addEventListener("click", () => {
      mobileMenu.classList.toggle("hidden");
    });

    function closeMobileMenu() {
      mobileMenu.classList.add("hidden");
    }

    let toastTimeout;
    function showToast(msg) {
      const toast = document.getElementById("toast-notification");
      document.getElementById("toast-message").textContent = msg;
      toast.classList.remove("hidden");
      toast.classList.add("flex");
      clearTimeout(toastTimeout);
      toastTimeout = setTimeout(() => {
        toast.classList.add("hidden");
        toast.classList.remove("flex");
      }, 3500);
    }

    // ---------------- INISIALISASI HALAMAN ----------------
    renderTimelineSteps(1);
    filterStudents();
    renderDocuments();
    renderFaq();
    renderLocalSubmissions();
    updateEndpointBadge();
  </script>
</body>
</html>
