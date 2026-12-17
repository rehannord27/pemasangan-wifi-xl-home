<html lang="id" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>XL Home WiFi - Internet Fiber Optik & FWA Nirkabel Cepat</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        skybrand: {
                            50: '#f0f9ff',
                            100: '#e0f2fe',
                            200: '#bae6fd',
                            300: '#7dd3fc',
                            400: '#38bdf8',
                            500: '#0ea5e9',
                            600: '#0284c7',
                            700: '#0369a1',
                            800: '#075985',
                            900: '#0c4a6e',
                        }
                    }
                }
            }
        }
    </script>
</head>
<body class="bg-skybrand-50 text-slate-800 antialiased selection:bg-skybrand-200 selection:text-skybrand-900">

    <!-- Navbar -->
    <nav class="fixed w-full z-50 bg-white/90 backdrop-blur-md border-b border-skybrand-100 shadow-sm">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-20">
                <!-- Logo -->
                <a href="#" class="flex items-center space-x-2">
                    <div class="w-10 h-10 bg-gradient-to-br from-skybrand-400 to-skybrand-600 rounded-xl flex items-center justify-center text-white shadow-md">
                        <i class="fa-solid fa-wifi text-xl"></i>
                    </div>
                    <div>
                        <span class="font-extrabold text-xl tracking-tight text-skybrand-700">XL Home</span>
                        <span class="block text-[10px] font-semibold text-skybrand-500 uppercase tracking-widest -mt-1">Fiber & FWA</span>
                    </div>
                </a>

                <!-- Desktop Menu -->
                <div class="hidden md:flex items-center space-x-8 font-medium text-slate-600">
                    <a href="#beranda" class="hover:text-skybrand-600 transition">Beranda</a>
                    <a href="#ftth" class="hover:text-skybrand-600 transition">Paket FTTH (Fiber)</a>
                    <a href="#fwa" class="hover:text-skybrand-600 transition">Paket FWA (Nirkabel)</a>
                    <a href="#pesan" class="hover:text-skybrand-600 transition">Cara Pesan</a>
                </div>

                <!-- CTA Button -->
                <div class="hidden md:flex items-center space-x-3">
                    <a href="https://www.instagram.com/_rehaaaaann?gwpx=MWtqdnE4YzUxNDlmYg==" target="_blank" class="p-2.5 text-pink-500 hover:bg-pink-50 rounded-full transition" title="Instagram">
                        <i class="fa-brands fa-instagram text-xl"></i>
                    </a>
                    <a href="https://wa.me/6281952882191?text=Halo%20Admin%2C%20saya%20ingin%20tanya%20pemasangan%20WiFi%20XL%20Home." target="_blank" class="bg-skybrand-500 hover:bg-skybrand-600 text-white px-5 py-2.5 rounded-full font-semibold shadow-md shadow-skybrand-200 transition flex items-center gap-2">
                        <i class="fa-brands fa-whatsapp text-lg"></i> Hubungi Kami
                    </a>
                </div>

                <!-- Mobile Menu Button -->
                <button id="mobile-menu-btn" class="md:hidden p-2 rounded-lg text-skybrand-700 hover:bg-skybrand-100 transition">
                    <i class="fa-solid fa-bars text-2xl"></i>
                </button>
            </div>
        </div>

        <!-- Mobile Menu Dropdown -->
        <div id="mobile-menu" class="hidden md:hidden bg-white border-t border-skybrand-100 px-4 pt-2 pb-6 space-y-3 shadow-lg">
            <a href="#beranda" class="block py-2 text-slate-700 font-medium hover:text-skybrand-600">Beranda</a>
            <a href="#ftth" class="block py-2 text-slate-700 font-medium hover:text-skybrand-600">Paket FTTH (Fiber Optik)</a>
            <a href="#fwa" class="block py-2 text-slate-700 font-medium hover:text-skybrand-600">Paket FWA (Nirkabel)</a>
            <a href="#pesan" class="block py-2 text-slate-700 font-medium hover:text-skybrand-600">Form Pemesanan</a>
            <div class="pt-3 flex gap-3">
                <a href="https://wa.me/6281952882191" target="_blank" class="flex-1 bg-skybrand-500 text-white text-center py-2.5 rounded-xl font-semibold flex items-center justify-center gap-2">
                    <i class="fa-brands fa-whatsapp"></i> WhatsApp
                </a>
                <a href="https://www.instagram.com/_rehaaaaann?gwpx=MWtqdnE4YzUxNDlmYg==" target="_blank" class="flex-1 bg-gradient-to-r from-purple-500 to-pink-500 text-white text-center py-2.5 rounded-xl font-semibold flex items-center justify-center gap-2">
                    <i class="fa-brands fa-instagram"></i> Instagram
                </a>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section id="beranda" class="pt-28 pb-16 lg:pt-36 lg:pb-24 bg-gradient-to-b from-skybrand-100 via-skybrand-50 to-white overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid lg:grid-cols-2 gap-12 items-center">
                <!-- Left Content -->
                <div class="space-y-6 text-center lg:text-left">
                    <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-white border border-skybrand-200 text-skybrand-700 font-semibold text-sm shadow-sm">
                        <span class="w-2 h-2 rounded-full bg-skybrand-500 animate-pulse"></span>
                        Promo Spesial: Buy 3 Get 4 Bulan!
                    </div>
                    <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 leading-tight">
                        Internet Rumah Cepat dengan <span class="text-transparent bg-clip-text bg-gradient-to-r from-skybrand-500 to-blue-600">XL Home</span>
                    </h1>
                    <p class="text-lg text-slate-600 max-w-2xl mx-auto lg:mx-0">
                        Pilih koneksi <strong>FTTH Fiber Optik</strong> yang super stabil, atau <strong>FWA Nirkabel</strong> yang lebih praktis tanpa ribet tarik kabel. Pasang hari ini, nikmati hiburan tanpa batas!
                    </p>
                    <div class="flex flex-col sm:flex-row gap-4 justify-center lg:justify-start pt-2">
                        <a href="#ftth" class="bg-skybrand-500 hover:bg-skybrand-600 text-white px-8 py-4 rounded-2xl font-bold shadow-lg shadow-skybrand-200 transition transform hover:-translate-y-0.5 flex items-center justify-center gap-2">
                            <i class="fa-solid fa-bolt"></i> Lihat Paket FTTH
                        </a>
                        <a href="#fwa" class="bg-white hover:bg-skybrand-50 text-skybrand-700 border-2 border-skybrand-200 px-8 py-4 rounded-2xl font-bold transition flex items-center justify-center gap-2">
                            <i class="fa-solid fa-tower-broadcast"></i> Lihat Paket FWA
                        </a>
                    </div>
                    <!-- Social Info Bar -->
                    <div class="pt-4 flex flex-wrap items-center justify-center lg:justify-start gap-6 text-sm font-medium text-slate-600">
                        <div class="flex items-center gap-2">
                            <i class="fa-brands fa-whatsapp text-green-500 text-xl"></i>
                            <span>0819-5288-2191</span>
                        </div>
                        <div class="flex items-center gap-2">
                            <i class="fa-brands fa-instagram text-pink-500 text-xl"></i>
                            <span>@_rehaaaaann</span>
                        </div>
                    </div>
                </div>

                <!-- Right Illustration -->
                <div class="relative">
                    <div class="bg-gradient-to-tr from-skybrand-400 to-blue-500 rounded-3xl p-8 sm:p-10 text-white shadow-2xl relative z-10">
                        <div class="flex justify-between items-start mb-8">
                            <div>
                                <p class="text-skybrand-100 text-sm font-medium uppercase tracking-wider">Pilihan Koneksi</p>
                                <h3 class="text-3xl sm:text-4xl font-extrabold mt-1">FTTH & FWA</h3>
                            </div>
                            <div class="bg-white/20 backdrop-blur-sm p-4 rounded-2xl">
                                <i class="fa-solid fa-wifi text-3xl"></i>
                            </div>
                        </div>
                        <div class="space-y-4">
                            <div class="bg-white/15 backdrop-blur-sm rounded-2xl p-4 flex items-center gap-4">
                                <div class="w-12 h-12 rounded-xl bg-white text-skybrand-600 flex items-center justify-center shrink-0">
                                    <i class="fa-solid fa-network-wired text-xl"></i>
                                </div>
                                <div>
                                    <h4 class="font-bold">FTTH (Fiber Optik)</h4>
                                    <p class="text-xs text-skybrand-100">Koneksi kabel serat optik simetris & super stabil</p>
                                </div>
                            </div>
                            <div class="bg-white/15 backdrop-blur-sm rounded-2xl p-4 flex items-center gap-4">
                                <div class="w-12 h-12 rounded-xl bg-white text-skybrand-600 flex items-center justify-center shrink-0">
                                    <i class="fa-solid fa-signal text-xl"></i>
                                </div>
                                <div>
                                    <h4 class="font-bold">FWA (Nirkabel / Wireless)</h4>
                                    <p class="text-xs text-skybrand-100">Plug & Play, tanpa tarik kabel, lebih praktis</p>
                                </div>
                            </div>
                        </div>
                    </div>
                    <!-- Decorative Blob -->
                    <div class="absolute -bottom-6 -right-6 w-48 h-48 bg-skybrand-200 rounded-full blur-3xl opacity-70 -z-0"></div>
                </div>
            </div>
        </div>
    </section>

    <!-- Penjelasan FTTH & FWA Section -->
    <section id="perbedaan" class="py-16 bg-skybrand-50/70 border-y border-skybrand-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto mb-12">
                <span class="text-skybrand-600 font-bold text-sm uppercase tracking-widest bg-white border border-skybrand-200 px-4 py-1.5 rounded-full shadow-sm">Kenali Jenis Koneksi</span>
                <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mt-4">Apa Itu WiFi FTTH & FWA?</h2>
                <p class="text-slate-600 mt-3">Pahami perbedaan keduanya agar Anda dapat memilih layanan internet yang paling sesuai dengan kebutuhan lokasi Anda.</p>
            </div>

            <div class="grid md:grid-cols-2 gap-8 max-w-5xl mx-auto">
                <!-- Card Penjelasan FTTH -->
                <div class="bg-white border border-skybrand-200 rounded-3xl p-8 shadow-sm hover:shadow-md transition">
                    <div class="flex items-center gap-4 mb-5">
                        <div class="w-14 h-14 rounded-2xl bg-skybrand-100 text-skybrand-600 flex items-center justify-center shrink-0">
                            <i class="fa-solid fa-network-wired text-2xl"></i>
                        </div>
                        <div>
                            <h3 class="text-xl font-extrabold text-slate-900">FTTH (Fiber To The Home)</h3>
                            <p class="text-sm font-semibold text-skybrand-600">Internet Kabel Serat Optik</p>
                        </div>
                    </div>
                    <p class="text-slate-600 text-sm leading-relaxed mb-5">
                        <strong>FTTH</strong> adalah layanan internet rumah yang menggunakan kabel <strong>serat optik (fiber optik)</strong> yang ditarik langsung dari jaringan pusat hingga ke dalam rumah Anda. Teknologi ini menawarkan koneksi yang sangat stabil, minim gangguan cuaca, dan kecepatan tinggi.
                    </p>
                    <ul class="space-y-2.5 text-sm text-slate-700">
                        <li class="flex items-center gap-2"><i class="fa-solid fa-circle-check text-skybrand-500"></i> Koneksi super stabil & simetris</li>
                        <li class="flex items-center gap-2"><i class="fa-solid fa-circle-check text-skybrand-500"></i> Cocok untuk gaming, streaming 4K, dan WFH</li>
                        <li class="flex items-center gap-2"><i class="fa-solid fa-circle-check text-skybrand-500"></i> Ideal untuk rumah tinggal tetap / kantor</li>
                    </ul>
                </div>

                <!-- Card Penjelasan FWA -->
                <div class="bg-white border border-skybrand-200 rounded-3xl p-8 shadow-sm hover:shadow-md transition">
                    <div class="flex items-center gap-4 mb-5">
                        <div class="w-14 h-14 rounded-2xl bg-blue-100 text-blue-600 flex items-center justify-center shrink-0">
                            <i class="fa-solid fa-tower-broadcast text-2xl"></i>
                        </div>
                        <div>
                            <h3 class="text-xl font-extrabold text-slate-900">FWA (Fixed Wireless Access)</h3>
                            <p class="text-sm font-semibold text-blue-600">Internet Nirkabel (Tanpa Kabel)</p>
                        </div>
                    </div>
                    <p class="text-slate-600 text-sm leading-relaxed mb-5">
                        <strong>FWA</strong> adalah layanan internet rumah <strong>nirkabel (wireless)</strong> yang menangkap sinyal dari menara pemancar (BTS) terdekat menggunakan modem khusus. Tidak perlu instalasi tarik kabel ke dalam rumah, cukup colok ke listrik (<em>plug & play</em>) dan langsung aktif.
                    </p>
                    <ul class="space-y-2.5 text-sm text-slate-700">
                        <li class="flex items-center gap-2"><i class="fa-solid fa-circle-check text-blue-500"></i> Lebih praktis, tanpa tarik kabel & bor dinding</li>
                        <li class="flex items-center gap-2"><i class="fa-solid fa-circle-check text-blue-500"></i> Aktivasi cepat & modem mudah dipindah</li>
                        <li class="flex items-center gap-2"><i class="fa-solid fa-circle-check text-blue-500"></i> Cocok untuk kos, kontrakan, atau area belum tercover kabel</li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <!-- FTTH Section -->
    <section id="ftth" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto mb-14">
                <span class="text-skybrand-600 font-bold text-sm uppercase tracking-widest bg-skybrand-50 px-4 py-1.5 rounded-full">Kabel Serat Optik</span>
                <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mt-4">Paket FTTH (Fiber To The Home)</h2>
                <p class="text-slate-600 mt-3">Internet unlimited tanpa FUP dengan koneksi fiber optik super stabil untuk rumah Anda.</p>
            </div>

            <!-- Pricing Grid FTTH -->
            <div class="grid md:grid-cols-2 lg:grid-cols-2 max-w-5xl mx-auto gap-8">
                
                <!-- 250 Mbps -->
                <div class="bg-skybrand-50/50 border border-skybrand-100 rounded-3xl p-7 hover:shadow-xl hover:border-skybrand-300 transition flex flex-col">
                    <div class="flex justify-between items-center mb-4">
                        <span class="bg-skybrand-100 text-skybrand-700 font-bold text-xs px-3 py-1 rounded-full">POPULER</span>
                        <i class="fa-solid fa-wifi text-skybrand-500 text-xl"></i>
                    </div>
                    <h3 class="text-2xl font-extrabold text-slate-900">250 Mbps</h3>
                    <p class="text-slate-500 text-sm mb-6">Cocok untuk 5–10 perangkat & streaming HD</p>
                    <div class="mb-6">
                        <span class="text-4xl font-extrabold text-skybrand-700">Rp 229rb</span>
                        <span class="text-slate-500 text-sm">/bulan</span>
                    </div>
                    <ul class="space-y-3 text-sm text-slate-600 mb-8 flex-1">
                        <li class="flex items-center gap-2"><i class="fa-solid fa-check text-skybrand-500"></i> Unlimited Tanpa FUP</li>
                        <li class="flex items-center gap-2"><i class="fa-solid fa-check text-skybrand-500"></i> Free Sewa Modem Router</li>
                        <li class="flex items-center gap-2"><i class="fa-solid fa-check text-skybrand-500"></i> Koneksi Fiber Optik Stabil</li>
                    </ul>
                    <div>
                        <button onclick="orderWA('FTTH 250 Mbps (Rp 229rb/bln)')" class="w-full bg-skybrand-500 hover:bg-skybrand-600 text-white py-3 rounded-xl font-semibold transition flex items-center justify-center gap-2">
                            <i class="fa-brands fa-whatsapp"></i> Pesan Sekarang
                        </button>
                    </div>
                </div>

                <!-- 300 Mbps -->
                <div class="bg-gradient-to-b from-skybrand-500 to-skybrand-600 text-white rounded-3xl p-7 shadow-xl transform lg:-translate-y-2 flex flex-col">
                    <div class="flex justify-between items-center mb-4">
                        <span class="bg-white/20 text-white font-bold text-xs px-3 py-1 rounded-full">REKOMENDASI</span>
                        <i class="fa-solid fa-bolt text-yellow-300 text-xl"></i>
                    </div>
                    <h3 class="text-2xl font-extrabold">300 Mbps</h3>
                    <p class="text-skybrand-100 text-sm mb-6">Ideal untuk keluarga & WFH lancar</p>
                    <div class="mb-6">
                        <span class="text-4xl font-extrabold">Rp 239rb</span>
                        <span class="text-skybrand-100 text-sm">/bulan</span>
                    </div>
                    <ul class="space-y-3 text-sm text-skybrand-50 mb-8 flex-1">
                        <li class="flex items-center gap-2"><i class="fa-solid fa-check text-yellow-300"></i> Unlimited Tanpa FUP</li>
                        <li class="flex items-center gap-2"><i class="fa-solid fa-check text-yellow-300"></i> Free Sewa Modem Router</li>
                        <li class="flex items-center gap-2"><i class="fa-solid fa-check text-yellow-300"></i> Cocok untuk Gaming & 4K</li>
                    </ul>
                    <div>
                        <button onclick="orderWA('FTTH 300 Mbps (Rp 239rb/bln)')" class="w-full bg-white text-skybrand-700 hover:bg-skybrand-50 py-3 rounded-xl font-bold transition flex items-center justify-center gap-2">
                            <i class="fa-brands fa-whatsapp"></i> Pesan Sekarang
                        </button>
                    </div>
                </div>

                <!-- 400 Mbps -->
                <div class="bg-skybrand-50/50 border border-skybrand-100 rounded-3xl p-7 hover:shadow-xl hover:border-skybrand-300 transition flex flex-col">
                    <div class="flex justify-between items-center mb-4">
                        <span class="bg-blue-100 text-blue-700 font-bold text-xs px-3 py-1 rounded-full">BEST VALUE</span>
                        <i class="fa-solid fa-wifi text-skybrand-500 text-xl"></i>
                    </div>
                    <h3 class="text-2xl font-extrabold text-slate-900">400 Mbps</h3>
                    <p class="text-slate-500 text-sm mb-6">Performa tinggi untuk banyak perangkat</p>
                    <div class="mb-6">
                        <span class="text-4xl font-extrabold text-skybrand-700">Rp 299rb</span>
                        <span class="text-slate-500 text-sm">/bulan</span>
                    </div>
                    <ul class="space-y-3 text-sm text-slate-600 mb-8 flex-1">
                        <li class="flex items-center gap-2"><i class="fa-solid fa-check text-skybrand-500"></i> Unlimited Tanpa FUP</li>
                        <li class="flex items-center gap-2"><i class="fa-solid fa-check text-skybrand-500"></i> Free Sewa Modem Dual Band</li>
                        <li class="flex items-center gap-2"><i class="fa-solid fa-check text-skybrand-500"></i> Prioritas Dukungan Teknis</li>
                    </ul>
                    <div>
                        <button onclick="orderWA('FTTH 400 Mbps (Rp 299rb/bln)')" class="w-full bg-skybrand-500 hover:bg-skybrand-600 text-white py-3 rounded-xl font-semibold transition flex items-center justify-center gap-2">
                            <i class="fa-brands fa-whatsapp"></i> Pesan Sekarang
                        </button>
                    </div>
                </div>

                <!-- 500 Mbps -->
                <div class="bg-skybrand-50/50 border border-skybrand-100 rounded-3xl p-7 hover:shadow-xl hover:border-skybrand-300 transition flex flex-col">
                    <div class="flex justify-between items-center mb-4">
                        <span class="bg-skybrand-100 text-skybrand-700 font-bold text-xs px-3 py-1 rounded-full">ULTRA FAST</span>
                        <i class="fa-solid fa-rocket text-skybrand-500 text-xl"></i>
                    </div>
                    <h3 class="text-2xl font-extrabold text-slate-900">500 Mbps</h3>
                    <p class="text-slate-500 text-sm mb-6">Untuk kreator konten & kantor kecil</p>
                    <div class="mb-6">
                        <span class="text-4xl font-extrabold text-skybrand-700">Rp 399rb</span>
                        <span class="text-slate-500 text-sm">/bulan</span>
                    </div>
                    <ul class="space-y-3 text-sm text-slate-600 mb-8 flex-1">
                        <li class="flex items-center gap-2"><i class="fa-solid fa-check text-skybrand-500"></i> Unlimited Tanpa FUP</li>
                        <li class="flex items-center gap-2"><i class="fa-solid fa-check text-skybrand-500"></i> Upload & Download Cepat</li>
                        <li class="flex items-center gap-2"><i class="fa-solid fa-check text-skybrand-500"></i> Koneksi Stabil 24 Jam</li>
                    </ul>
                    <div>
                        <button onclick="orderWA('FTTH 500 Mbps (Rp 399rb/bln)')" class="w-full bg-skybrand-500 hover:bg-skybrand-600 text-white py-3 rounded-xl font-semibold transition flex items-center justify-center gap-2">
                            <i class="fa-brands fa-whatsapp"></i> Pesan Sekarang
                        </button>
                    </div>
                </div>

                <!-- 1000 Mbps -->
                <div class="bg-skybrand-50/50 border border-skybrand-100 rounded-3xl p-7 hover:shadow-xl hover:border-skybrand-300 transition flex flex-col">
                    <div class="flex justify-between items-center mb-4">
                        <span class="bg-skybrand-100 text-skybrand-700 font-bold text-xs px-3 py-1 rounded-full">GIGABIT</span>
                        <i class="fa-solid fa-gauge-high text-skybrand-500 text-xl"></i>
                    </div>
                    <h3 class="text-2xl font-extrabold text-slate-900">1000 Mbps</h3>
                    <p class="text-slate-500 text-sm mb-6">Kecepatan maksimal untuk kebutuhan berat</p>
                    <div class="mb-6">
                        <span class="text-4xl font-extrabold text-skybrand-700">Rp 899rb</span>
                        <span class="text-slate-500 text-sm">/bulan</span>
                    </div>
                    <ul class="space-y-3 text-sm text-slate-600 mb-8 flex-1">
                        <li class="flex items-center gap-2"><i class="fa-solid fa-check text-skybrand-500"></i> Unlimited Tanpa FUP</li>
                        <li class="flex items-center gap-2"><i class="fa-solid fa-check text-skybrand-500"></i> Free Sewa Modem Router</li>
                        <li class="flex items-center gap-2"><i class="fa-solid fa-check text-skybrand-500"></i> Koneksi Fiber Optik Stabil</li>
                    </ul>
                    <div>
                        <button onclick="orderWA('FTTH 1000 Mbps (Rp 899rb/bln)')" class="w-full bg-skybrand-500 hover:bg-skybrand-600 text-white py-3 rounded-xl font-semibold transition flex items-center justify-center gap-2">
                            <i class="fa-brands fa-whatsapp"></i> Pesan Sekarang
                        </button>
                    </div>
                </div>

            </div>
        </div>
    </section>

    <!-- FWA Section -->
    <section id="fwa" class="py-20 bg-gradient-to-b from-skybrand-50 to-skybrand-100/50 border-t border-skybrand-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto mb-14">
                <span class="text-blue-600 font-bold text-sm uppercase tracking-widest bg-white border border-blue-200 px-4 py-1.5 rounded-full shadow-sm">Nirkabel / Wireless</span>
                <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mt-4">Paket FWA (Fixed Wireless Access)</h2>
                <p class="text-slate-600 mt-3">Lebih praktis tanpa tarik kabel! Cukup colok ke listrik (Plug & Play), langsung internetan kencang di rumah atau kos.</p>
            </div>

            <!-- Pricing Grid FWA -->
            <div class="grid md:grid-cols-3 gap-8 max-w-6xl mx-auto">
                
                <!-- FWA 100 Mbps Bulanan -->
                <div class="bg-white border border-skybrand-200 rounded-3xl p-7 hover:shadow-xl hover:border-blue-400 transition flex flex-col">
                    <div class="flex justify-between items-center mb-4">
                        <span class="bg-skybrand-100 text-skybrand-700 font-bold text-xs px-3 py-1 rounded-full">BULANAN</span>
                        <i class="fa-solid fa-tower-broadcast text-skybrand-500 text-xl"></i>
                    </div>
                    <h3 class="text-2xl font-extrabold text-slate-900">100 Mbps</h3>
                    <p class="text-slate-500 text-sm mb-6">Internet nirkabel praktis bayar bulanan</p>
                    <div class="mb-6">
                        <span class="text-4xl font-extrabold text-skybrand-700">Rp 219rb</span>
                        <span class="text-slate-500 text-sm">/bulan</span>
                    </div>
                    <ul class="space-y-3 text-sm text-slate-600 mb-8 flex-1">
                        <li class="flex items-center gap-2"><i class="fa-solid fa-check text-skybrand-500"></i> Tanpa Tarik Kabel & Bor Dinding</li>
                        <li class="flex items-center gap-2"><i class="fa-solid fa-check text-skybrand-500"></i> Modem WiFi Plug & Play</li>
                        <li class="flex items-center gap-2"><i class="fa-solid fa-check text-skybrand-500"></i> Cocok untuk Kos / Kontrakan</li>
                    </ul>
                    <div>
                        <button onclick="orderWA('FWA 100 Mbps (Rp 219rb/bln)')" class="w-full bg-skybrand-500 hover:bg-skybrand-600 text-white py-3 rounded-xl font-semibold transition flex items-center justify-center gap-2">
                            <i class="fa-brands fa-whatsapp"></i> Pesan Sekarang
                        </button>
                    </div>
                </div>

                <!-- FWA 50 Mbps Buy 3 Get 4 -->
                <div class="bg-gradient-to-b from-blue-500 to-skybrand-600 text-white rounded-3xl p-7 shadow-xl hover:shadow-2xl transform lg:-translate-y-2 transition flex flex-col">
                    <div class="flex justify-between items-center mb-4">
                        <span class="bg-white/20 text-white font-bold text-xs px-3 py-1 rounded-full">REKOMENDASI</span>
                        <i class="fa-solid fa-bolt text-yellow-300 text-xl"></i>
                    </div>
                    <h3 class="text-2xl font-extrabold">50 Mbps</h3>
                    <p class="text-skybrand-100 font-semibold text-sm mb-6">Buy 3 Get 4 (Aktif 4 Bulan)</p>
                    <div class="mb-6">
                        <span class="text-4xl font-extrabold">Rp 650rb</span>
                        <span class="text-skybrand-100 text-sm">/4 bulan</span>
                    </div>
                    <ul class="space-y-3 text-sm text-skybrand-50 mb-8 flex-1">
                        <li class="flex items-center gap-2"><i class="fa-solid fa-check text-yellow-300"></i> Bayar 3 Bulan, Gratis 1 Bulan</li>
                        <li class="flex items-center gap-2"><i class="fa-solid fa-check text-yellow-300"></i> Tanpa Tarik Kabel & Praktis</li>
                        <li class="flex items-center gap-2"><i class="fa-solid fa-check text-yellow-300"></i> Modem Mudah Dipindah-pindah</li>
                    </ul>
                    <div>
                        <button onclick="orderWA('FWA 50 Mbps Buy 3 Get 4 (Rp 650rb)')" class="w-full bg-white text-blue-700 hover:bg-skybrand-50 py-3 rounded-xl font-bold transition flex items-center justify-center gap-2">
                            <i class="fa-brands fa-whatsapp"></i> Pesan Sekarang
                        </button>
                    </div>
                </div>

                <!-- FWA 100 Mbps Buy 3 Get 4 -->
                <div class="bg-white border-2 border-blue-400 rounded-3xl p-7 shadow-lg hover:shadow-xl transition flex flex-col">
                    <div class="flex justify-between items-center mb-4">
                        <span class="bg-blue-100 text-blue-700 font-bold text-xs px-3 py-1 rounded-full">PALING HEMAT</span>
                        <i class="fa-solid fa-gift text-blue-500 text-xl"></i>
                    </div>
                    <h3 class="text-2xl font-extrabold text-slate-900">100 Mbps</h3>
                    <p class="text-blue-600 font-semibold text-sm mb-6">Buy 3 Get 4 (Aktif 4 Bulan)</p>
                    <div class="mb-6">
                        <span class="text-4xl font-extrabold text-blue-700">Rp 790rb</span>
                        <span class="text-slate-500 text-sm">/4 bulan</span>
                    </div>
                    <ul class="space-y-3 text-sm text-slate-600 mb-8 flex-1">
                        <li class="flex items-center gap-2"><i class="fa-solid fa-check text-blue-500"></i> Bayar 3 Bulan, Gratis 1 Bulan</li>
                        <li class="flex items-center gap-2"><i class="fa-solid fa-check text-blue-500"></i> Kecepatan Tinggi Tanpa Kabel</li>
                        <li class="flex items-center gap-2"><i class="fa-solid fa-check text-blue-500"></i> Aktivasi Cepat Plug & Play</li>
                    </ul>
                    <div>
                        <button onclick="orderWA('FWA 100 Mbps Buy 3 Get 4 (Rp 790rb)')" class="w-full bg-blue-600 hover:bg-blue-700 text-white py-3 rounded-xl font-bold transition flex items-center justify-center gap-2">
                            <i class="fa-brands fa-whatsapp"></i> Pesan Sekarang
                        </button>
                    </div>
                </div>

            </div>
        </div>
    </section>

    <!-- Order Form Section -->
    <section id="pesan" class="py-20 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="bg-skybrand-50 border border-skybrand-200 rounded-3xl p-8 sm:p-12 shadow-lg">
                <div class="text-center mb-8">
                    <h2 class="text-3xl font-extrabold text-slate-900">Formulir Pemesanan Cepat</h2>
                    <p class="text-slate-600 mt-2">Isi data singkat di bawah ini untuk langsung terhubung dengan Admin via WhatsApp.</p>
                </div>

                <form id="orderForm" class="space-y-5">
                    <div class="grid sm:grid-cols-2 gap-5">
                        <div>
                            <label class="block text-sm font-semibold text-slate-700 mb-2">Nama Lengkap</label>
                            <input type="text" id="nama" required placeholder="Contoh: Budi Santoso" class="w-full px-4 py-3 rounded-xl border border-skybrand-200 focus:ring-2 focus:ring-skybrand-400 focus:border-skybrand-400 outline-none bg-white">
                        </div>
                        <div>
                            <label class="block text-sm font-semibold text-slate-700 mb-2">Nomor WhatsApp</label>
                            <input type="tel" id="nowa" required placeholder="Contoh: 08123456789" class="w-full px-4 py-3 rounded-xl border border-skybrand-200 focus:ring-2 focus:ring-skybrand-400 focus:border-skybrand-400 outline-none bg-white">
                        </div>
                    </div>
                    <div>
                        <label class="block text-sm font-semibold text-slate-700 mb-2">Pilih Paket WiFi</label>
                        <select id="paket" class="w-full px-4 py-3 rounded-xl border border-skybrand-200 focus:ring-2 focus:ring-skybrand-400 focus:border-skybrand-400 outline-none bg-white">
                            <optgroup label="FTTH Fiber Optik (Bulanan)">
                                <option value="FTTH 250 Mbps - Rp 229rb/bln">FTTH 250 Mbps - Rp 229rb/bln</option>
                                <option value="FTTH 300 Mbps - Rp 239rb/bln">FTTH 300 Mbps - Rp 239rb/bln</option>
                                <option value="FTTH 400 Mbps - Rp 299rb/bln">FTTH 400 Mbps - Rp 299rb/bln</option>
                                <option value="FTTH 500 Mbps - Rp 399rb/bln">FTTH 500 Mbps - Rp 399rb/bln</option>
                                <option value="FTTH 1000 Mbps - Rp 899rb/bln">FTTH 1000 Mbps - Rp 899rb/bln</option>
                            </optgroup>
                            <optgroup label="FWA Nirkabel (Praktis)">
                                <option value="FWA 100 Mbps - Rp 219rb/bln">FWA 100 Mbps - Rp 219rb/bln</option>
                                <option value="FWA 50 Mbps Buy 3 Get 4 - Rp 650rb">FWA 50 Mbps Buy 3 Get 4 - Rp 650rb</option>
                                <option value="FWA 100 Mbps Buy 3 Get 4 - Rp 790rb">FWA 100 Mbps Buy 3 Get 4 - Rp 790rb</option>
                            </optgroup>
                        </select>
                    </div>
                    <div>
                        <label class="block text-sm font-semibold text-slate-700 mb-2">Alamat Pemasangan</label>
                        <textarea id="alamat" rows="3" required placeholder="Jalan, RT/RW, Kelurahan, Kecamatan, Kota..." class="w-full px-4 py-3 rounded-xl border border-skybrand-200 focus:ring-2 focus:ring-skybrand-400 focus:border-skybrand-400 outline-none bg-white"></textarea>
                    </div>
                    <button type="submit" class="w-full bg-green-500 hover:bg-green-600 text-white py-4 rounded-xl font-bold text-lg shadow-lg shadow-green-200 transition flex items-center justify-center gap-2">
                        <i class="fa-brands fa-whatsapp text-2xl"></i> Kirim Pesanan ke WhatsApp
                    </button>
                </form>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-skybrand-900 text-skybrand-100 py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid md:grid-cols-3 gap-8 items-center text-center md:text-left">
                <div>
                    <div class="flex items-center justify-center md:justify-start space-x-2 mb-3">
                        <div class="w-9 h-9 bg-skybrand-500 rounded-lg flex items-center justify-center text-white">
                            <i class="fa-solid fa-wifi"></i>
                        </div>
                        <span class="font-extrabold text-xl text-white">XL Home WiFi</span>
                    </div>
                    <p class="text-sm text-skybrand-300">Layanan pemasangan resmi internet Fiber Optik (FTTH) dan Nirkabel (FWA) untuk rumah dan bisnis Anda.</p>
                </div>
                <div class="flex flex-col items-center space-y-2">
                    <h4 class="font-bold text-white mb-1">Kontak Resmi</h4>
                    <a href="https://wa.me/6281952882191" target="_blank" class="hover:text-white transition flex items-center gap-2">
                        <i class="fa-brands fa-whatsapp text-green-400"></i> 0819-5288-2191
                    </a>
                    <a href="https://www.instagram.com/_rehaaaaann?gwpx=MWtqdnE4YzUxNDlmYg==" target="_blank" class="hover:text-white transition flex items-center gap-2">
                        <i class="fa-brands fa-instagram text-pink-400"></i> @_rehaaaaann
                    </a>
                </div>
                <div class="md:text-right text-sm text-skybrand-300">
                    <p>&copy; 2026 Layanan Pemesanan XL Home.</p>
                    <p class="mt-1">Semua harga dapat berubah sesuai syarat & ketentuan promo.</p>
                </div>
            </div>
        </div>
    </footer>

    <!-- Floating WhatsApp Button -->
    <a href="https://wa.me/6281952882191?text=Halo%20Admin%2C%20saya%20mau%20tanya%20promo%20WiFi%20XL%20Home." target="_blank" class="fixed bottom-6 right-6 z-50 bg-green-500 hover:bg-green-600 text-white w-14 h-14 rounded-full shadow-2xl flex items-center justify-center text-3xl transition transform hover:scale-110" title="Chat WhatsApp">
        <i class="fa-brands fa-whatsapp"></i>
    </a>

    <!-- JavaScript -->
    <script>
        // Ganti nomor WhatsApp di bawah ini dengan nomor Anda (format 62...)
        const ADMIN_WA = '6281952882191';

        // Mobile Menu Toggle
        const mobileBtn = document.getElementById('mobile-menu-btn');
        const mobileMenu = document.getElementById('mobile-menu');
        mobileBtn.addEventListener('click', () => {
            mobileMenu.classList.toggle('hidden');
        });

        // Direct Order Function
        function orderWA(paketName) {
            const text = `Halo Admin, saya ingin mendaftar pemasangan WiFi XL Home paket:\n\n*${paketName}*\n\nMohon info ketersediaan jaringan di lokasi saya.`;
            const url = `https://wa.me/${ADMIN_WA}?text=${encodeURIComponent(text)}`;
            window.open(url, '_blank');
        }

        // Order Form Submit Handler
        document.getElementById('orderForm').addEventListener('submit', function(e) {
            e.preventDefault();
            const nama = document.getElementById('nama').value.trim();
            const nowa = document.getElementById('nowa').value.trim();
            const paket = document.getElementById('paket').value;
            const alamat = document.getElementById('alamat').value.trim();

            const message = `Halo Admin XL Home, saya ingin memesan pemasangan WiFi:\n\n` +
                            `• Nama: ${nama}\n` +
                            `• No. WA: ${nowa}\n` +
                            `• Paket: *${paket}*\n` +
                            `• Alamat: ${alamat}\n\n` +
                            `Mohon dibantu untuk pengecekan area & jadwal pemasangan. Terima kasih!`;

            const url = `https://wa.me/${ADMIN_WA}?text=${encodeURIComponent(message)}`;
            window.open(url, '_blank');
        });
    </script>
</body>
</html>
