<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kuis Pengetahuan Umum Dasar</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: #f0f0f0;
            margin: 0;
            padding: 20px;
            box-sizing: border-box;
        }

        .quiz-container {
            background-color: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 0 15px rgba(0, 0, 0, 0.2);
            width: 100%;
            max-width: 600px;
            text-align: center;
        }

        h1 {
            color: #333;
            margin-bottom: 10px;
        }

        #completion-message {
            color: #28a745;
            font-size: 1.2em;
            font-weight: bold;
            margin-top: 5px;
            margin-bottom: 20px;
        }

        .question-counter-text {
            font-size: 0.9em;
            color: #666;
            margin-bottom: 20px;
        }

        #question-container {
            margin-bottom: 20px;
        }

        #question {
            font-size: 1.5em;
            font-weight: bold;
            margin-bottom: 25px;
            color: #444;
        }

        .btn-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-bottom: 20px;
        }

        .btn {
            background-color: #007bff;
            color: white;
            border: none;
            padding: 12px 15px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1em;
            transition: background-color 0.2s ease, box-shadow 0.2s ease;
            word-wrap: break-word;
            min-height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            outline: none;
            font-weight: bold;
        }

        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) { background-color: #007bff; }
        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):hover {}
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus:hover {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }

        .btn.correct { background-color: #28a745 !important; box-shadow: none; }
        .btn.correct:hover { background-color: #218838 !important; }
        .btn.correct:focus {
            background-color: #28a745 !important;
            box-shadow: 0 0 0 3px rgba(40, 167, 69, 0.6) !important;
        }

        .btn.wrong { background-color: #dc3545 !important; box-shadow: none; }
        .btn.wrong:hover { background-color: #c82333 !important; }
        .btn.wrong:focus {
            background-color: #dc3545 !important;
            box-shadow: 0 0 0 3px rgba(220, 53, 69, 0.6) !important;
        }

        .btn:disabled {
            cursor: not-allowed;
            opacity: 0.65;
        }
        /* Adjusted to not conflict with new button's disabled state if it's not a skip-btn or answer btn */
        .btn:disabled:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) {
            background-color: #6c757d !important;
            color: #ccc !important;
        }


        .controls {
            display: flex;
            justify-content: center;
            gap: 10px;
        }

        #skip-navigation-controls {
            justify-content: space-between; /* Adjusted to space-around or similar if needed for 3 buttons */
            margin-top: 40px;
            margin-bottom: 10px;
        }

        .skip-btn { /* This style is for prev-50 and next-50 */
            background-color: #28a745; /* Green */
            color: white;
            padding: 8px 12px;
            font-size: 0.9em;
            min-width: 80px; /* Ensures same width for all skip-type buttons */
        }
        .skip-btn:hover {
            background-color: #218838; /* Darker Green */
            color: white;
        }
        .skip-btn:disabled { /* Default disabled for green skip buttons */
            background-color: #a3d8b0 !important;
            color: #e9f5ec !important;
            /* cursor: not-allowed; is inherited from .btn:disabled */
            /* opacity: 0.65; is inherited from .btn:disabled */
        }

        /* New button style for "Previous Question" */
        .btn-prev-q {
            background-color: #5F9EA0; /* CadetBlue - "biru terang" */
            color: white; /* Text color */
            padding: 8px 12px; /* Same padding as skip-btn */
            font-size: 0.9em; /* Same font size as skip-btn */
            min-width: 80px; /* Same min-width as skip-btn */
        }
        .btn-prev-q:hover:not([disabled]) {
            background-color: #4682B4; /* SteelBlue - darker for hover */
            color: white;
        }
        .btn-prev-q:disabled {
            background-color: #B0C4DE !important; /* LightSteelBlue - for disabled state */
            color: #666666 !important; /* Darker text for readability on light blue */
            /* opacity will be applied by .btn:disabled */
        }


        .hide { display: none !important; }
    </style>
</head>
<body>
    <div class="quiz-container">
        <h1>Pengetahuan Umum Dasar</h1>
        <p id="completion-message" class="hide">Selamat Kuis Sudah Selesai 🎉</p>
        <div id="initial-controls" class="controls">
            <button id="start-btn" class="btn">Mulai</button>
            <button id="continue-btn" class="btn hide">Lanjutkan</button>
        </div>
        <div id="question-counter" class="question-counter-text hide">0/0</div>
        <div id="question-container" class="hide">
            <div id="question">Kata Bahasa Inggris</div>
            <div id="answer-buttons" class="btn-grid">
            </div>
            <div id="skip-navigation-controls" class="controls hide">
                <button id="prev-50-btn" class="btn skip-btn">&laquo; 50</button>
                <button id="prev-question-btn" class="btn btn-prev-q">&lt;</button> <button id="next-50-btn" class="btn skip-btn">50 &raquo;</button>
            </div>
        </div>
    </div>

    <script>
        const startButton = document.getElementById('start-btn');
        const continueButton = document.getElementById('continue-btn');
        const initialControls = document.getElementById('initial-controls');
        const completionMessageElement = document.getElementById('completion-message');
        const questionContainerElement = document.getElementById('question-container');
        const questionElement = document.getElementById('question');
        const answerButtonsElement = document.getElementById('answer-buttons');
        const questionCounterElement = document.getElementById('question-counter');

        const skipNavigationControls = document.getElementById('skip-navigation-controls');
        const prev50Button = document.getElementById('prev-50-btn');
        const prevQuestionButton = document.getElementById('prev-question-btn'); // Referensi untuk tombol baru
        const next50Button = document.getElementById('next-50-btn');
        const JUMP_AMOUNT = 50;

        let orderedQuestions, currentQuestionIndex;
        let score = 0;
        let questionTimeout;

        // Daftar kata mentah dari PDF (Inggris: Indonesia) - Total 1580 kata
        const rawVocabularyList = [


  { "en": "Apa Kepanjangan Dari CMOS (Complementary Metal-Oxide-Semiconductor)?", "id": "Komplementer Logam-Oksida-Semikonduktor." },
  { "en": "Apa Dua Jenis Transistor Dalam Inverter CMOS?", "id": "Transistor PMOS Dan NMOS." },
  { "en": "Bagaimana Cara Kerja Transistor PMOS Di CMOS?", "id": "PMOS Menarik Jaringan Ke Atas." },
  { "en": "Bagaimana Cara Kerja Transistor NMOS Di CMOS?", "id": "NMOS Menarik Jaringan Ke Bawah." },
  { "en": "Apa Fungsi Utama Dari Gerbang Inverter CMOS?", "id": "Membalik Sinyal Masukan Logika Digital." },
  { "en": "Berapa Disipasi Daya Statis Gerbang CMOS Ideal?", "id": "Disipasi Daya Statisnya Adalah Nol." },
  { "en": "Apa Penyebab Disipasi Daya Dinamis Dalam CMOS?", "id": "Pengisian Pengosongan Kapasitor Beban." },
  { "en": "Apa Keuntungan Utama Teknologi CMOS Dibanding Bipolar?", "id": "Konsumsi Daya Jauh Lebih Rendah." },
  { "en": "Apa Yang Dimaksud Margin Kebisingan Pada CMOS?", "id": "Kemampuan Rangkaian Mentolerir Kebisingan." },
  { "en": "Sebutkan Satu Kerugian Utama Dari Teknologi CMOS?", "id": "Rentan Terhadap Kerusakan Pelepasan Elektrostatis." },
  { "en": "Apa Itu Fenomena Latch-Up Dalam Perangkat CMOS?", "id": "Hubungan Singkat Antara Daya Dan Tanah." },
  { "en": "Bagaimana Cara Mencegah Latch-Up Pada Sirkuit CMOS?", "id": "Menggunakan Cincin Pelindung Dan Tata Letak." },
  { "en": "Apa Bahan Utama Yang Digunakan Untuk Gerbang Transistor?", "id": "Polisilikon Yang Sangat Didoping." },
  { "en": "Apa Fungsi Lapisan Oksida Gerbang Pada MOSFET?", "id": "Bertindak Sebagai Dielektrik Antara Gerbang." },
  { "en": "Apa Yang Terjadi Ketika Gerbang PMOS Aktif?", "id": "Membentuk Saluran Pembawa Muatan Positif." },
  { "en": "Apa Yang Terjadi Ketika Gerbang NMOS Aktif?", "id": "Membentuk Saluran Pembawa Muatan Negatif." },
  { "en": "Mengapa CMOS Dianggap Sebagai Teknologi Rendah Daya?", "id": "Hanya Menghabiskan Daya Saat Berganti Keadaan." },
  { "en": "Apa Itu Tegangan Ambang Batas Pada MOSFET?", "id": "Tegangan Minimum Untuk Menghidupkan Transistor." },
  { "en": "Bagaimana Cara Membuat Gerbang NAND Menggunakan CMOS?", "id": "Dua NMOS Seri Dua PMOS Paralel." },
  { "en": "Bagaimana Cara Membuat Gerbang NOR Menggunakan CMOS?", "id": "Dua PMOS Seri Dua NMOS Paralel." },
  { "en": "Apa Peran Substrat Dalam Transistor MOSFET CMOS?", "id": "Sebagai Terminal Keempat Untuk Mengontrol Aliran." },
  { "en": "Apa Itu Efek Tubuh Pada Perangkat MOSFET?", "id": "Perubahan Tegangan Ambang Akibat Tegangan Substrat." },
  { "en": "Apa Perbedaan Antara P-Well Dan N-Well CMOS?", "id": "Jenis Substrat Yang Digunakan Untuk Transistor." },
  { "en": "Apa Itu Proses Twin-Tub Dalam Fabrikasi CMOS?", "id": "Membuat Sumur N Dan Sumur P." },
  { "en": "Mengapa Skala Perangkat CMOS Penting Dalam Industri?", "id": "Meningkatkan Kepadatan Dan Kinerja Perangkat." },
  { "en": "Apa Konsekuensi Dari Penskalaan Ukuran Fitur CMOS?", "id": "Peningkatan Kecepatan Dan Penurunan Konsumsi Daya." },
  { "en": "Apa Itu Arus Bocor Sub-Ambang Pada CMOS?", "id": "Arus Yang Mengalir Saat Transistor Mati." },
  { "en": "Bagaimana Suhu Mempengaruhi Kinerja Perangkat CMOS?", "id": "Meningkatkan Arus Bocor Dan Menurunkan Mobilitas." },
  { "en": "Apa Fungsi Dari Dioda Penjepit Input CMOS?", "id": "Melindungi Dari Tegangan Berlebih Dan ESD." },
  { "en": "Apa Itu Gerbang Transmisi CMOS Dan Kegunaannya?", "id": "Sakelar Elektronik Yang Dikontrol Oleh Logika." },
  { "en": "Apa Keuntungan Menggunakan Gerbang Transmisi CMOS?", "id": "Degradasi Sinyal Rendah Dan Resistansi Rendah." },
  { "en": "Apa Itu Logika Pass-Transistor Dalam Desain CMOS?", "id": "Menggunakan Transistor Untuk Melewatkan Sinyal Logika." },
  { "en": "Apa Kerugian Dari Logika Pass-Transistor CMOS?", "id": "Penurunan Tegangan Ambang Dan Masalah Kebisingan." },
  { "en": "Apa Itu Fan-In Dalam Konteks Gerbang Logika?", "id": "Jumlah Input Ke Gerbang Logika." },
  { "en": "Apa Itu Fan-Out Dalam Konteks Gerbang Logika?", "id": "Jumlah Beban Gerbang Yang Digerakkan." },
  { "en": "Bagaimana Fan-Out Mempengaruhi Penundaan Propagasi Gerbang CMOS?", "id": "Meningkatkan Penundaan Karena Peningkatan Kapasitansi." },
  { "en": "Apa Itu Penundaan Propagasi Dalam Rangkaian CMOS?", "id": "Waktu Sinyal Menyebar Dari Input." },
  { "en": "Sebutkan Dua Komponen Penundaan Propagasi Gerbang CMOS?", "id": "Penundaan Intrinsik Dan Penundaan Kapasitif Beban." },
  { "en": "Apa Itu Waktu Naik Dalam Sinyal Digital?", "id": "Waktu Sinyal Naik Dari 10%." },
  { "en": "Apa Itu Waktu Turun Dalam Sinyal Digital?", "id": "Waktu Sinyal Turun Dari 90%." },
  { "en": "Apa Yang Dimaksud Dengan Sirkuit Terpadu (IC)?", "id": "Satu Set Sirkuit Elektronik Terintegrasi." },
  { "en": "Mengapa Silikon Adalah Bahan Pilihan Untuk IC?", "id": "Kelimpahan Yang Baik Dan Sifat Semikonduktor." },
  { "en": "Apa Itu Proses Doping Dalam Fabrikasi Semikonduktor?", "id": "Menambahkan Pengotor Untuk Mengubah Konduktivitas." },
  { "en": "Apa Perbedaan Antara Semikonduktor Tipe-N Dan Tipe-P?", "id": "Jenis Pembawa Muatan Mayoritas Yang Berbeda." },
  { "en": "Apa Itu Fotolitografi Dalam Proses Fabrikasi IC?", "id": "Proses Transfer Pola Ke Wafer Silikon." },
  { "en": "Apa Peran Photoresist Dalam Proses Fotolitografi?", "id": "Bahan Sensitif Cahaya Untuk Membentuk Pola." },
  { "en": "Apa Itu Proses Etsa Dalam Fabrikasi IC?", "id": "Menghilangkan Bahan Secara Selektif Dari Wafer." },
  { "en": "Apa Perbedaan Antara Etsa Kering Dan Basah?", "id": "Menggunakan Gas Plasma Atau Bahan Kimia." },
  { "en": "Apa Fungsi Proses Annealing Dalam Fabrikasi CMOS?", "id": "Memperbaiki Kerusakan Kristal Dan Mengaktifkan Dopant." },
  { "en": "Apa Itu Deposisi Uap Kimia (CVD)?", "id": "Proses Untuk Mendepositkan Lapisan Tipis." },
  { "en": "Apa Peran Lapisan Oksida Dalam Teknologi CMOS?", "id": "Sebagai Isolator Gerbang Dan Lapangan." },
  { "en": "Bagaimana Daerah Source Dan Drain Dibuat?", "id": "Melalui Proses Implantasi Ion Atau Difusi." },
  { "en": "Apa Itu Kontak Dalam Desain Tata Letak IC?", "id": "Menghubungkan Lapisan Yang Berbeda Secara Elektrik." },
  { "en": "Apa Itu Interkoneksi Dalam Sirkuit Terpadu CMOS?", "id": "Jalur Logam Yang Menghubungkan Komponen." },
  { "en": "Mengapa Tembaga Digunakan Untuk Interkoneksi Modern?", "id": "Konduktivitas Lebih Tinggi Dari Aluminium." },
  { "en": "Apa Tantangan Utama Dalam Interkoneksi IC?", "id": "Penundaan Resistif-Kapasitif Dan Elektromigrasi." },
  { "en": "Apa Itu Elektromigrasi Dan Mengapa Ini Masalah?", "id": "Pergerakan Ion Logam Menyebabkan Kegagalan." },
  { "en": "Apa Itu Aturan Desain Dalam Tata Letak IC?", "id": "Pedoman Geometris Untuk Memastikan Keandalan." },
  { "en": "Apa Itu Pemeriksaan Aturan Desain (DRC)?", "id": "Memverifikasi Tata Letak Terhadap Aturan Desain." },
  { "en": "Apa Itu Tata Letak Versus Skematik (LVS)?", "id": "Memverifikasi Tata Letak Sesuai Dengan Skematik." },
  { "en": "Apa Itu Sel Standar Dalam Desain Sirkuit Digital?", "id": "Blok Bangunan Logika Yang Telah Dirancang." },
  { "en": "Apa Keuntungan Menggunakan Metodologi Sel Standar?", "id": "Mempersingkat Waktu Desain Dan Meningkatkan Produktivitas." },
  { "en": "Apa Itu Sirkuit Logika Kombinasional Dalam CMOS?", "id": "Output Hanya Bergantung Pada Input Saat Ini." },
  { "en": "Apa Itu Sirkuit Logika Sekuensial Dalam CMOS?", "id": "Output Bergantung Input Saat Ini." },
  { "en": "Sebutkan Contoh Elemen Penyimpanan Logika Sekuensial?", "id": "Latch Dan Flip-Flop." },
  { "en": "Apa Perbedaan Antara Latch Dan Flip-Flop?", "id": "Latch Sensitif Level Flip-Flop Sensitif Tepi." },
  { "en": "Apa Itu SRAM (Static Random-Access Memory)?", "id": "Memori Yang Menyimpan Data Menggunakan Flip-Flop." },
  { "en": "Bagaimana Sel SRAM CMOS 6T Bekerja?", "id": "Menggunakan Enam Transistor Untuk Menyimpan Bit." },
  { "en": "Apa Itu DRAM (Dynamic Random-Access Memory)?", "id": "Memori Yang Menyimpan Data Dalam Kapasitor." },
  { "en": "Mengapa DRAM Membutuhkan Penyegaran Periodik?", "id": "Kapasitor Kehilangan Muatannya Seiring Waktu." },
  { "en": "Apa Keuntungan DRAM Dibandingkan Dengan SRAM?", "id": "Kepadatan Lebih Tinggi Dan Biaya Per." },
  { "en": "Apa Itu ROM (Read-Only Memory) Dalam Konteks CMOS?", "id": "Memori Non-Volatil Yang Diprogram Saat Manufaktur." },
  { "en": "Apa Perbedaan Antara Mask ROM Dan PROM?", "id": "Mask ROM Diprogram Produsen PROM Pengguna." },
  { "en": "Apa Itu EEPROM (Electrically Erasable Programmable ROM)?", "id": "Memori Non-Volatil Yang Dapat Dihapus." },
  { "en": "Bagaimana Cara Kerja Memori Flash Berbasis CMOS?", "id": "Menjebak Muatan Pada Gerbang Mengambang." },
  { "en": "Apa Itu Logika TTL (Transistor-Transistor Logic)?", "id": "Keluarga Logika Bipolar Yang Populer." },
  { "en": "Bagaimana Level Tegangan Logika CMOS Dibandingkan TTL?", "id": "CMOS Memiliki Rentang Tegangan Yang Lebih." },
  { "en": "Apa Yang Dibutuhkan Untuk Antarmuka CMOS Ke TTL?", "id": "Penerjemah Tingkat Tegangan Atau Buffer." },
  { "en": "Apa Itu PLD (Programmable Logic Device)?", "id": "IC Yang Dapat Dikonfigurasi Oleh Pengguna." },
  { "en": "Sebutkan Dua Jenis Utama Perangkat Logika Terprogram?", "id": "CPLD Dan FPGA." },
  { "en": "Apa Kepanjangan FPGA (Field-Programmable Gate Array)?", "id": "Gerbang Array Yang Dapat Diprogram." },
  { "en": "Apa Komponen Dasar Dari Sebuah FPGA?", "id": "Blok Logika Terkonfigurasi Dan Interkoneksi." },
  { "en": "Apa Itu Tabel Pencarian (LUT) Dalam FPGA?", "id": "Elemen Memori Kecil Untuk Menerapkan Fungsi." },
  { "en": "Apa Itu Verilog Dan VHDL Dalam Desain Digital?", "id": "Bahasa Deskripsi Perangkat Keras." },
  { "en": "Apa Tujuan Penggunaan HDL Dalam Desain CMOS?", "id": "Mendeskripsikan Dan Mensimulasikan Perilaku Sirkuit." },
  { "en": "Apa Itu Sintesis Logika Dalam Alur Desain IC?", "id": "Menerjemahkan Deskripsi HDL Menjadi Daftar Gerbang." },
  { "en": "Apa Itu Tempat Dan Rute Dalam Desain Fisik?", "id": "Menempatkan Sel Dan Merutekan Interkoneksi." },
  { "en": "Apa Itu Analisis Waktu Statis (STA)?", "id": "Menganalisis Waktu Sirkuit Tanpa Simulasi." },
  { "en": "Mengapa STA Penting Dalam Desain CMOS Modern?", "id": "Memverifikasi Kinerja Waktu Sirkuit Kompleks." },
  { "en": "Apa Itu Osilator Cincin CMOS Dan Apa Kegunaannya?", "id": "Mengukur Kinerja Gerbang Dan Penundaan Propagasi." },
  { "en": "Bagaimana Sebuah Osilator Cincin CMOS Dibangun?", "id": "Menghubungkan Jumlah Ganjil Inverter Berantai." },
  { "en": "Apa Itu Pengganda Jam Dalam Sirkuit Digital?", "id": "Sirkuit Yang Menghasilkan Sinyal Jam." },
  { "en": "Apa Itu PLL (Phase-Locked Loop) Dalam CMOS?", "id": "Digunakan Untuk Sintesis Frekuensi Dan Sinkronisasi." },
  { "en": "Apa Peran Kapasitor Bypass Pada Papan Sirkuit?", "id": "Menyaring Kebisingan Dari Jalur Catu Daya." },
  { "en": "Apa Itu Ground Bounce Dalam Sirkuit Digital CMOS?", "id": "Fluktuasi Tegangan Referensi Tanah." },
  { "en": "Bagaimana Ground Bounce Dapat Dikurangi Dalam Desain?", "id": "Menggunakan Bidang Tanah Dan Pin Daya." },
  { "en": "Apa Itu Sirkuit Pemicu Schmitt CMOS?", "id": "Inverter Dengan Histeresis Untuk Kekebalan Kebisingan." },
  { "en": "Apa Keuntungan Menggunakan Pemicu Schmitt?", "id": "Mencegah Osilasi Dari Input Yang Lambat." },
  { "en": "Apa Itu Buffer Tri-State Dalam Logika CMOS?", "id": "Gerbang Dengan Tiga Keadaan Output." },
  { "en": "Apa Tiga Keadaan Output Dari Buffer Tri-State?", "id": "Tinggi Rendah Dan Impedansi Tinggi." },
  { "en": "Kapan Kondisi Impedansi Tinggi Berguna Dalam Sistem?", "id": "Ketika Beberapa Perangkat Berbagi Bus." },
  { "en": "Apa Itu Arus Sirkuit Pendek Pada Inverter CMOS?", "id": "Arus Saat PMOS NMOS Konduksi Bersamaan." },
  { "en": "Bagaimana Cara Mengurangi Arus Sirkuit Pendek CMOS?", "id": "Mempercepat Waktu Naik Turun Sinyal." },
  { "en": "Apa Itu Efek Saturasi Kecepatan Pada MOSFET?", "id": "Kecepatan Pembawa Muatan Mencapai Batas Maksimum." },
  { "en": "Apa Akibat Dari Efek Saturasi Kecepatan?", "id": "Mengurangi Arus Drain Dan Kinerja Transistor." },
  { "en": "Apa Itu DIBL (Drain-Induced Barrier Lowering)?", "id": "Penurunan Ambang Akibat Tegangan Drain." },
  { "en": "Apa Konsekuensi Utama Dari Efek DIBL?", "id": "Peningkatan Arus Bocor Sub-Ambang Signifikan." },
  { "en": "Apa Itu Diagram Tongkat Dalam Desain Tata Letak?", "id": "Representasi Topologi Sirkuit Secara Simbolis." },
  { "en": "Warna Apa Yang Mewakili Polisilikon Di Diagram Tongkat?", "id": "Warna Merah Secara Konvensional Digunakan." },
  { "en": "Warna Apa Yang Mewakili Difusi Tipe-N?", "id": "Warna Hijau Secara Konvensional Digunakan." },
  { "en": "Apa Itu Jalur Euler Dalam Tata Letak CMOS?", "id": "Metode Mengoptimalkan Tata Letak Gerbang Kompleks." },
  { "en": "Apa Keuntungan Menggunakan Jalur Euler?", "id": "Meminimalkan Area Dan Kapasitansi Parasit." },
  { "en": "Apa Itu Hot Carrier Injection (HCI)?", "id": "Elektron Energi Tinggi Merusak Oksida Gerbang." },
  { "en": "Apa Dampak Jangka Panjang Dari Efek HCI?", "id": "Degradasi Kinerja Dan Kegagalan Perangkat." },
  { "en": "Apa Itu Gerbang CMOS Logika Dinamis?", "id": "Menggunakan Sinyal Jam Untuk Mengevaluasi Logika." },
  { "en": "Apa Dua Fase Operasi Logika Dinamis?", "id": "Fase Pra-Pengisian Dan Fase Evaluasi." },
  { "en": "Apa Keuntungan Utama Dari Logika CMOS Dinamis?", "id": "Lebih Cepat Dan Area Lebih Kecil." },
  { "en": "Apa Kerugian Dari Logika CMOS Dinamis?", "id": "Rentan Terhadap Kebisingan Dan Kebocoran Muatan." },
  { "en": "Apa Itu Logika Domino Dalam Desain CMOS?", "id": "Rangkaian Logika Dinamis Yang Dikaskadekan." },
  { "en": "Mengapa Inverter Ditambahkan Pada Output Logika Domino?", "id": "Untuk Mencegah Masalah Kaskade Non-Monotonik." },
  { "en": "Apa Itu Clock Skew Dalam Sistem Digital?", "id": "Perbedaan Waktu Tiba Sinyal Jam." },
  { "en": "Apa Masalah Yang Disebabkan Oleh Clock Skew?", "id": "Dapat Menyebabkan Kegagalan Waktu Dan Latch-Up." },
  { "en": "Apa Itu Clock Jitter Dalam Sistem Digital?", "id": "Variasi Periodisitas Sinyal Jam." },
  { "en": "Apa Peran Jaringan Distribusi Jam?", "id": "Mendistribusikan Sinyal Jam Dengan Skew Minimal." },
  { "en": "Sebutkan Contoh Topologi Jaringan Jam?", "id": "Pohon H Dan Jaringan Tulang Belakang." },
  { "en": "Apa Itu Teknik Clock Gating?", "id": "Mematikan Jam Ke Blok Tidak Aktif." },
  { "en": "Apa Tujuan Utama Dari Teknik Clock Gating?", "id": "Mengurangi Konsumsi Daya Dinamis Sirkuit." },
  { "en": "Apa Itu Teknik Power Gating?", "id": "Mematikan Catu Daya Ke Blok Sirkuit." },
  { "en": "Bagaimana Power Gating Menghemat Daya?", "id": "Mengurangi Konsumsi Daya Bocor Secara Drastis." },
  { "en": "Apa Itu Skala Tegangan Dinamis (DVS)?", "id": "Menyesuaikan Tegangan Catu Daya Sesuai Beban." },
  { "en": "Apa Peran Sirkuit IO (Input/Output) Pad?", "id": "Antarmuka Antara Chip Dan Dunia Luar." },
  { "en": "Sebutkan Fungsi Utama Dari IO Pad?", "id": "Perlindungan ESD Dan Penyesuaian Level Tegangan." },
  { "en": "Apa Itu Efek Antena Dalam Fabrikasi IC?", "id": "Pengumpulan Muatan Pada Logam Selama Pemrosesan." },
  { "en": "Bagaimana Cara Mengatasi Efek Antena?", "id": "Menambahkan Dioda Jumper Atau Memecah Logam." },
  { "en": "Apa Itu Variasi Proses Dalam Manufaktur CMOS?", "id": "Perbedaan Karakteristik Antar Chip Dan Wafer." },
  { "en": "Sebutkan Contoh Parameter Yang Bervariasi?", "id": "Panjang Saluran Tegangan Ambang Ketebalan Oksida." },
  { "en": "Apa Itu Model Sudut Proses (Process Corners)?", "id": "Model Yang Mewakili Variasi Manufaktur Ekstrem." },
  { "en": "Apa Tiga Jenis Kapasitansi Utama Pada MOSFET?", "id": "Gerbang-Source Gerbang-Drain Dan Gerbang-Badan." },
  { "en": "Apa Itu Kapasitansi Miller Pada Transistor CMOS?", "id": "Kapasitansi Efektif Antara Input Dan Output." },
  { "en": "Bagaimana Kapasitansi Miller Mempengaruhi Kinerja Rangkaian?", "id": "Meningkatkan Penundaan Dan Mengurangi Lebar Pita." },
  { "en": "Apa Itu Latch SR Berbasis Gerbang NOR?", "id": "Sirkuit Bistabil Dasar Dengan Input Set." },
  { "en": "Apa Kondisi Terlarang Pada Latch SR?", "id": "Ketika Kedua Input Set Dan Reset." },
  { "en": "Apa Itu Flip-Flop Tipe-D Yang Sensitif Tepi?", "id": "Menyimpan Nilai Input D Saat Tepi." },
  { "en": "Apa Itu Waktu Pengaturan (Setup Time)?", "id": "Waktu Input Stabil Sebelum Tepi Jam." },
  { "en": "Apa Itu Waktu Penahanan (Hold Time)?", "id": "Waktu Input Stabil Setelah Tepi Jam." },
  { "en": "Apa Yang Terjadi Jika Waktu Pengaturan Dilanggar?", "id": "Dapat Menyebabkan Keadaan Metastabil Pada Flip-Flop." },
  { "en": "Apa Itu Keadaan Metastabil Dalam Sirkuit Digital?", "id": "Keadaan Tidak Stabil Antara Logika 0." },
  { "en": "Apa Itu Konsep Usaha Logis (Logical Effort)?", "id": "Metode Untuk Mengoptimalkan Penundaan Rantai Logika." },
  { "en": "Bagaimana Usaha Logis Membantu Dalam Penentuan Ukuran Transistor?", "id": "Menyeimbangkan Penundaan Antar Tahapan Secara Efisien." },
  { "en": "Transistor Apa Yang Biasanya Lebih Lebar Pada Inverter?", "id": "Transistor PMOS Untuk Menyamakan Waktu Naik." },
  { "en": "Mengapa PMOS Membutuhkan Lebar Lebih Besar Dari NMOS?", "id": "Mobilitas Pembawa Muatan Lubang Lebih Rendah." },
  { "en": "Apa Itu Teknologi Silikon Di Atas Isolator (SOI)?", "id": "Lapisan Tipis Silikon Di Atas Isolator." },
  { "en": "Apa Keuntungan Utama Dari Teknologi SOI CMOS?", "id": "Mengurangi Kapasitansi Parasit Dan Arus Bocor." },
  { "en": "Apa Itu Transistor FinFET?", "id": "Transistor Gerbang Tiga Dimensi Non-Planar." },
  { "en": "Mengapa FinFET Dikembangkan Untuk Node Teknologi Lanjut?", "id": "Mengatasi Masalah Efek Saluran Pendek." },
  { "en": "Apa Itu Gerbang Logika CMOS Sakelar Lulus (Passgate)?", "id": "Transistor NMOS Atau PMOS Tunggal." },
  { "en": "Apa Kekurangan Menggunakan NMOS Passgate Tunggal?", "id": "Tidak Dapat Melewatkan Sinyal Tinggi Penuh." },
  { "en": "Apa Kekurangan Menggunakan PMOS Passgate Tunggal?", "id": "Tidak Dapat Melewatkan Sinyal Rendah Penuh." },
  { "en": "Apa Itu Logika Kaskade Saklar Tegangan CMOS (CVSCL)?", "id": "Keluarga Logika Diferensial Dengan Beban Tarik." },
  { "en": "Apa Keuntungan Dari Desain Logika CVSCL?", "id": "Kebisingan Rendah Dan Kinerja Kecepatan Tinggi." },
  { "en": "Apa Itu Sirkuit Bootstrap Dalam Desain CMOS?", "id": "Sirkuit Yang Meningkatkan Tegangan Di Atas." },
  { "en": "Apa Aplikasi Umum Dari Sirkuit Bootstrap?", "id": "Driver Gerbang Dan Sirkuit Output." },
  { "en": "Apa Itu Resistansi Lembar (Sheet Resistance)?", "id": "Ukuran Resistivitas Lapisan Konduktif Tipis." },
  { "en": "Bagaimana Resistansi Lembar Dinyatakan Dalam Satuan?", "id": "Ohm Per Kotak (Ohms Per Square)." },
  { "en": "Apa Itu Model Level Satu Untuk MOSFET?", "id": "Model Orde Pertama Yang Sederhana." },
  { "en": "Apa Tiga Daerah Operasi Dalam Model MOSFET?", "id": "Cut-Off Triode Dan Saturasi." },
  { "en": "Apa Itu Modulasi Panjang Saluran Pada MOSFET?", "id": "Variasi Panjang Saluran Efektif." },
  { "en": "Bagaimana Modulasi Panjang Saluran Mempengaruhi Arus Drain?", "id": "Menyebabkan Peningkatan Arus Dalam Mode Saturasi." },
  { "en": "Apa Itu Penjaga Sumur (Well Guard Ring)?", "id": "Struktur Untuk Mencegah Suntikan Pembawa Minoritas." },
  { "en": "Apa Fungsi Utama Penjaga Sumur Dalam CMOS?", "id": "Membantu Mencegah Terjadinya Latch-Up." },
  { "en": "Apa Itu Penjaga Substrat (Substrate Guard Ring)?", "id": "Cincin Kontak Substrat Di Sekitar Transistor." },
  { "en": "Apa Tujuan Dari Penjaga Substrat?", "id": "Mengisolasi Sirkuit Analog Dari Kebisingan Digital." },
  { "en": "Apa Itu Desain Rasio Dalam Logika CMOS?", "id": "Ukuran Transistor Pull-Up Dan Pull-Down Disesuaikan." },
  { "en": "Berikan Contoh Sirkuit Logika Rasio?", "id": "Inverter NMOS Dengan Beban Depletion." },
  { "en": "Apa Itu Logika Tanpa Rasio (Ratioless Logic)?", "id": "Output Mencapai Level Daya Penuh." },
  { "en": "Apakah CMOS Konvensional Merupakan Logika Rasio?", "id": "Tidak CMOS Adalah Logika Tanpa Rasio." },
  { "en": "Apa Itu Umpan Balik Miller Dalam Amplifier?", "id": "Umpan Balik Melalui Kapasitansi Gerbang-Drain." },
  { "en": "Apa Itu Sel Memori TCAM (Ternary CAM)?", "id": "Memori Yang Dapat Dicari Berdasarkan Isinya." },
  { "en": "Apa Tiga Status Penyimpanan Dalam Sel TCAM?", "id": "Nol Satu Dan Jangan Peduli." },
  { "en": "Apa Itu Desain Untuk Testabilitas (DFT)?", "id": "Teknik Untuk Membuat Sirkuit Mudah Diuji." },
  { "en": "Mengapa DFT Penting Dalam Produksi IC?", "id": "Mengurangi Biaya Pengujian Dan Meningkatkan Kualitas." },
  { "en": "Apa Itu Rantai Pemindaian Dalam Konteks DFT?", "id": "Menghubungkan Flip-Flop Menjadi Rantai Geser." },
  { "en": "Bagaimana Rantai Pemindaian Membantu Dalam Pengujian?", "id": "Memungkinkan Observasi Dan Kontrol Keadaan Internal." },
  { "en": "Apa Itu BIST (Built-In Self-Test)?", "id": "Sirkuit Yang Mampu Menguji Dirinya Sendiri." },
  { "en": "Apa Keuntungan Menggunakan Sirkuit BIST?", "id": "Mengurangi Ketergantungan Pada Peralatan Uji Eksternal." },
  { "en": "Apa Itu Model Kesalahan Stuck-At Dalam Pengujian?", "id": "Mengasumsikan Node Sirkuit Terjebak." },
  { "en": "Apa Itu ATPG (Automatic Test Pattern Generation)?", "id": "Algoritma Untuk Membuat Vektor Uji." },
  { "en": "Apa Itu Cakupan Kesalahan (Fault Coverage)?", "id": "Persentase Kesalahan Yang Dapat Dideteksi." },
  { "en": "Apa Itu Pengerasan Radiasi Dalam Desain CMOS?", "id": "Membuat Sirkuit Tahan Terhadap Efek Radiasi." },
  { "en": "Di Mana Desain CMOS Yang Dikeraskan Radiasi Digunakan?", "id": "Aplikasi Luar Angkasa Dan Nuklir." },
  { "en": "Apa Itu Efek Peristiwa Tunggal (SEE)?", "id": "Kesalahan Yang Disebabkan Oleh Partikel Energi." },
  { "en": "Apa Itu Desain Dengan Hasil (Design For Yield)?", "id": "Mengoptimalkan Desain Untuk Memaksimalkan Hasil Produksi." },
  { "en": "Apa Itu Kopling Kapasitif Dalam Tata Letak IC?", "id": "Interferensi Antara Jejak Sinyal Yang Berdekatan." },
  { "en": "Bagaimana Kopling Kapasitif Mempengaruhi Integritas Sinyal?", "id": "Dapat Menyebabkan Crosstalk Antar Sinyal." },
  { "en": "Apa Itu Perisai Sinyal Dalam Tata Letak?", "id": "Menempatkan Jejak Tanah Di Antara Sinyal." },
  { "en": "Apa Tujuan Dari Perisai Sinyal?", "id": "Mengurangi Crosstalk Dan Meningkatkan Integritas Sinyal." },
  { "en": "Apa Itu Arus Gelap Dalam Sensor Gambar CMOS?", "id": "Arus Bocor Yang Dihasilkan Tanpa Cahaya." },
  { "en": "Apa Itu Dielektrik High-K Dalam Teknologi CMOS?", "id": "Bahan Dengan Konstanta Dielektrik Yang Tinggi." },
  { "en": "Mengapa Dielektrik High-K Digunakan Pada Gerbang Transistor?", "id": "Untuk Mengurangi Arus Bocor Gerbang." },
  { "en": "Apa Itu Dielektrik Low-K Dalam Interkoneksi?", "id": "Isolator Untuk Mengurangi Kapasitansi Parasit." },
  { "en": "Apa Manfaat Utama Menggunakan Dielektrik Low-K?", "id": "Mengurangi Penundaan RC Dan Konsumsi Daya." },
  { "en": "Apa Itu Teknologi Silikon Tegang (Strained Silicon)?", "id": "Meregangkan Kisi Silikon Menaikkan Mobilitas." },
  { "en": "Bagaimana Silikon Tegang Meningkatkan Kinerja Transistor?", "id": "Pembawa Muatan Bergerak Dengan Lebih Cepat." },
  { "en": "Apa Itu CMP (Chemical-Mechanical Planarization)?", "id": "Proses Untuk Meratakan Permukaan Wafer Silikon." },
  { "en": "Mengapa Planarisasi Penting Dalam Fabrikasi IC?", "id": "Memastikan Fokus Untuk Proses Litografi Berikutnya." },
  { "en": "Apa Itu Mismatch Dalam Sirkuit Analog CMOS?", "id": "Variasi Karakteristik Antara Komponen Identik." },
  { "en": "Sebutkan Dua Penyebab Utama Mismatch Transistor?", "id": "Variasi Proses Manufaktur Dan Efek Geometris." },
  { "en": "Apa Itu Cermin Arus (Current Mirror) CMOS?", "id": "Sirkuit Untuk Menyalin Arus Referensi." },
  { "en": "Apa Keterbatasan Cermin Arus Sederhana?", "id": "Ketidakcocokan Arus Akibat Modulasi Panjang Saluran." },
  { "en": "Bagaimana Cermin Arus Cascode Meningkatkan Kinerja?", "id": "Meningkatkan Resistansi Output Dan Akurasi." },
  { "en": "Apa Itu Penguat Diferensial Dalam Desain CMOS?", "id": "Menguatkan Perbedaan Antara Dua Sinyal Input." },
  { "en": "Apa Itu CMRR (Common-Mode Rejection Ratio)?", "id": "Kemampuan Menolak Sinyal Yang Sama." },
  { "en": "Mengapa CMRR Tinggi Diinginkan Dalam Penguat Diferensial?", "id": "Untuk Kekebalan Terhadap Kebisingan Mode Umum." },
  { "en": "Apa Itu Tegangan Offset Input Pada OP-AMP?", "id": "Tegangan Diferensial Untuk Output Nol." },
  { "en": "Apa Itu Tahap Penguatan Dalam OP-AMP CMOS?", "id": "Memberikan Penguatan Tegangan Yang Paling Besar." },
  { "en": "Apa Fungsi Tahap Output Pada OP-AMP?", "id": "Memberikan Kemampuan Mendorong Beban Yang Cukup." },
  { "en": "Apa Itu Margin Fasa Dalam Sistem Umpan Balik?", "id": "Ukuran Stabilitas Sistem Loop Tertutup." },
  { "en": "Berapa Margin Fasa Yang Dianggap Stabil?", "id": "Biasanya Di Atas 45 Hingga 60." },
  { "en": "Apa Itu Sirkuit Switched-Capacitor Dalam CMOS?", "id": "Menggunakan Kapasitor Dan Sakelar Untuk Meniru." },
  { "en": "Apa Keuntungan Sirkuit Switched-Capacitor?", "id": "Implementasi Resistor Presisi Tinggi Yang Mudah." },
  { "en": "Apa Fungsi ADC (Analog-To-Digital Converter)?", "id": "Mengubah Sinyal Analog Menjadi Data Digital." },
  { "en": "Sebutkan Satu Jenis Arsitektur ADC CMOS?", "id": "Flash SAR Atau Sigma-Delta ADC." },
  { "en": "Apa Fungsi DAC (Digital-To-Analog Converter)?", "id": "Mengubah Data Digital Menjadi Sinyal Analog." },
  { "en": "Apa Itu Yield Dalam Manufaktur Semikonduktor?", "id": "Persentase Chip Yang Berfungsi Dengan Baik." },
  { "en": "Apa Itu Kurva Bak Mandi (Bathtub Curve)?", "id": "Menggambarkan Tingkat Kegagalan Produk Seiring Waktu." },
  { "en": "Apa Tiga Fase Dalam Kurva Bak Mandi?", "id": "Kematian Dini Kehidupan Normal Dan Usang." },
  { "en": "Apa Itu Pengemasan IC Dan Fungsinya?", "id": "Melindungi Chip Dan Menyediakan Koneksi Listrik." },
  { "en": "Bagaimana Kemasan IC Mempengaruhi Kinerja Termal?", "id": "Membantu Menghilangkan Panas Yang Dihasilkan Chip." },
  { "en": "Apa Itu Induktansi Ikatan Kawat (Wire Bond)?", "id": "Induktansi Parasit Dari Kawat Penghubung." },
  { "en": "Apa Itu Kebisingan Termal Dalam Transistor MOSFET?", "id": "Kebisingan Akibat Agitasi Termal Pembawa Muatan." },
  { "en": "Apa Itu Kebisingan Flicker Atau 1/F?", "id": "Kebisingan Frekuensi Rendah Akibat Perangkap Muatan." },
  { "en": "Kapan Kebisingan Flicker Menjadi Dominan Pada MOSFET?", "id": "Pada Frekuensi Operasi Yang Sangat Rendah." },
  { "en": "Apa Itu Logika Verifikasi Formal?", "id": "Membuktikan Kebenaran Desain Secara Matematis." },
  { "en": "Apa Perbedaan Verifikasi Formal Dan Simulasi?", "id": "Verifikasi Membuktikan Simulasi Hanya Menguji Kasus." },
  { "en": "Apa Itu Gerbang Terowongan Kuantum Pada CMOS?", "id": "Arus Bocor Yang Menembus Oksida Gerbang." },
  { "en": "Kapan Efek Terowongan Kuantum Menjadi Signifikan?", "id": "Ketika Lapisan Oksida Gerbang Sangat Tipis." },
  { "en": "Apa Itu Self-Heating Effect Pada Perangkat CMOS?", "id": "Peningkatan Suhu Perangkat Akibat Disipasi Daya." },
  { "en": "Apa Itu Salisida (Self-Aligned Silicide)?", "id": "Proses Untuk Mengurangi Resistansi Gerbang." },
  { "en": "Apa Manfaat Dari Proses Salisida?", "id": "Meningkatkan Kecepatan Transistor Dan Kinerja Sirkuit." },
  { "en": "Apa Itu Isolasi Parit Dangkal (Shallow Trench Isolation)?", "id": "Metode Untuk Mengisolasi Transistor Secara Elektrik." },
  { "en": "Apa Keuntungan STI Dibandingkan LOCOS?", "id": "Skalabilitas Yang Lebih Baik Untuk Teknologi Maju." },
  { "en": "Apa Itu Doping Retrograde Pada Saluran MOSFET?", "id": "Profil Doping Lebih Tinggi Di Bagian Bawah." },
  { "en": "Apa Tujuan Dari Doping Retrograde?", "id": "Mengurangi Efek Saluran Pendek Dan Latch-Up." },
  { "en": "Apa Itu Bias Maju Badan (Forward Body Biasing)?", "id": "Menerapkan Tegangan Maju Ke Sambungan Badan." },
  { "en": "Apa Efek Dari Bias Maju Badan?", "id": "Menurunkan Tegangan Ambang Dan Meningkatkan Kecepatan." },
  { "en": "Apa Itu GIDL (Gate-Induced Drain Leakage)?", "id": "Kebocoran Yang Terjadi Di Bawah Gerbang." },
  { "en": "Apa Itu Slew Rate Pada OP-AMP?", "id": "Tingkat Perubahan Tegangan Output Maksimum." },
  { "en": "Apa Yang Membatasi Slew Rate OP-AMP CMOS?", "id": "Arus Bias Dan Kapasitansi Kompensasi." },
  { "en": "Apa Itu Produk Gain-Bandwidth (GBP)?", "id": "Produk Penguatan Loop Terbuka Dan Bandwidth." },
  { "en": "Apa Itu Kompensasi Frekuensi Dalam OP-AMP?", "id": "Teknik Untuk Memastikan Stabilitas OP-AMP." },
  { "en": "Apa Itu Metode Kompensasi Miller?", "id": "Menggunakan Kapasitor Untuk Memisahkan Kutub Frekuensi." },
  { "en": "Apa Itu Resolusi Dari Sebuah ADC?", "id": "Jumlah Bit Yang Digunakan Untuk Representasi." },
  { "en": "Apa Itu Tingkat Pengambilan Sampel (Sample Rate)?", "id": "Seberapa Sering Sinyal Analog Diukur." },
  { "en": "Apa Itu Teorema Nyquist Dalam Pengambilan Sampel?", "id": "Tingkat Sampel Harus Dua Kali Bandwidth." },
  { "en": "Apa Itu Aliasing Dalam Konversi Sinyal?", "id": "Kesalahan Akibat Tingkat Pengambilan Sampel Rendah." },
  { "en": "Apa Itu DNL (Differential Non-Linearity) Pada DAC?", "id": "Ukuran Deviasi Ukuran Langkah Analog." },
  { "en": "Apa Itu INL (Integral Non-Linearity) Pada DAC?", "id": "Ukuran Deviasi Dari Fungsi Transfer Ideal." },
  { "en": "Apa Itu Sirkuit Pompa Muatan (Charge Pump)?", "id": "Sirkuit Yang Menghasilkan Tegangan Lebih Tinggi." },
  { "en": "Di Mana Pompa Muatan Digunakan Dalam IC?", "id": "Memori Flash Dan EEPROM Untuk Pemrograman." },
  { "en": "Apa Itu Spasi Antar Logam (Metal Pitch)?", "id": "Jarak Dari Pusat Satu Jejak Logam." },
  { "en": "Apa Itu Aturan Kepadatan Logam (Metal Density)?", "id": "Persentase Area Yang Harus Ditutupi Logam." },
  { "en": "Mengapa Aturan Kepadatan Logam Diperlukan?", "id": "Untuk Memastikan Keberhasilan Proses CMP." },
  { "en": "Apa Itu Pengisian Dummy (Dummy Fill)?", "id": "Menambahkan Pola Logam Untuk Memenuhi Aturan." },
  { "en": "Apa Itu NBTI (Negative-Bias Temperature Instability)?", "id": "Degradasi Transistor PMOS Di Bawah Tegangan." },
  { "en": "Apa Itu PBTI (Positive-Bias Temperature Instability)?", "id": "Degradasi Transistor NMOS Di Bawah Tegangan." },
  { "en": "Apa Itu Waktu-Ke-Kegagalan (Time-To-Failure)?", "id": "Waktu Yang Diharapkan Hingga Perangkat Gagal." },
  { "en": "Apa Itu Uji Bakar (Burn-In Test)?", "id": "Mengoperasikan Chip Pada Suhu Tinggi." },
  { "en": "Apa Tujuan Dari Uji Bakar?", "id": "Menyingkirkan Kegagalan Awal Atau Kematian Dini." },
  { "en": "Apa Itu Gerbang Dioda Dalam Perlindungan ESD?", "id": "Menggunakan Dioda Untuk Mengalihkan Arus ESD." },
  { "en": "Apa Itu Penjepit ESD Yang Digerakkan GGCMOS?", "id": "Penjepit Berbasis Transistor Untuk Perlindungan ESD." },
  { "en": "Apa Itu Desain Sinkron Dan Asinkron?", "id": "Sinkron Menggunakan Jam Global Asinkron Tidak." },
  { "en": "Apa Tantangan Dalam Desain Asinkron?", "id": "Kompleksitas Verifikasi Dan Waktu Yang Sulit." },
  { "en": "Apa Itu Arbitrase Dalam Sirkuit Digital?", "id": "Menentukan Urutan Ketika Ada Permintaan Simultan." },
  { "en": "Apa Itu Sirkuit Power-On Reset (POR)?", "id": "Menghasilkan Sinyal Reset Saat Daya Dihidupkan." },
  { "en": "Mengapa Sirkuit POR Penting Dalam Sistem Digital?", "id": "Memastikan Sistem Memulai Dalam Keadaan Dikenal." },
  { "en": "Apa Itu Detektor Brown-Out?", "id": "Memantau Tegangan Catu Daya Dan Mereset." },
  { "en": "Apa Itu Analisis Kekuatan Jaringan Daya?", "id": "Menganalisis Penurunan IR Dan Elektromigrasi." },
  { "en": "Apa Itu Penurunan IR (IR Drop)?", "id": "Penurunan Tegangan Akibat Resistansi Jaringan." },
  { "en": "Apa Akibat Dari Penurunan IR Yang Berlebihan?", "id": "Dapat Menyebabkan Kegagalan Waktu Dan Fungsional." },
  { "en": "Apa Itu Kapasitor Dekopling (Decap)?", "id": "Kapasitor Untuk Menstabilkan Tegangan Catu Daya." },
  { "en": "Di Mana Kapasitor Dekopling Ditempatkan?", "id": "Sedekat Mungkin Dengan Komponen Aktif." },
  { "en": "Apa Itu Resonansi Paket Dalam Sistem IC?", "id": "Interaksi Antara Induktansi Kemasan Dan Kapasitansi." },
  { "en": "Apa Itu Model Perangkat Keras SPICE?", "id": "Model Matematika Yang Menggambarkan Perilaku Transistor." },
  { "en": "Sebutkan Contoh Model SPICE Untuk MOSFET?", "id": "Level 1 BSIM3 Atau BSIM4." },
  { "en": "Apa Itu Simulasi Monte Carlo Dalam Desain IC?", "id": "Analisis Statistik Untuk Memprediksi Dampak Variasi." },
  { "en": "Apa Itu Desain Kustom Penuh (Full-Custom Design)?", "id": "Setiap Transistor Dirancang Dan Ditempatkan Manual." },
  { "en": "Apa Keuntungan Dari Desain Kustom Penuh?", "id": "Kinerja Dan Kepadatan Tertinggi Yang Mungkin." },
  { "en": "Apa Itu Sel Memori OTP (One-Time Programmable)?", "id": "Sel Yang Hanya Dapat Diprogram Satu Kali." },
  { "en": "Bagaimana Sel OTP Biasanya Diprogram?", "id": "Dengan Membakar Sekering Atau Merusak Antifuse." },
  { "en": "Apa Itu Fisika Kegagalan (Physics Of Failure)?", "id": "Studi Tentang Proses Yang Menyebabkan Kegagalan." },
  { "en": "Apa Itu Tegangan Tembus Oksida Gerbang?", "id": "Tegangan Di Mana Oksida Gerbang Rusak." },
  { "en": "Apa Itu Antifuse Dalam Teknologi CMOS?", "id": "Elemen Yang Awalnya Terbuka Menjadi Konduktif." },
  { "en": "Di Mana Antifuse Digunakan?", "id": "Dalam FPGA Dan Memori Sekali Program." },
  { "en": "Apa Fungsi Penguat Indra (Sense Amplifier) Di Memori?", "id": "Mendeteksi Perbedaan Tegangan Kecil Bitline." },
  { "en": "Mengapa Memori DRAM Sangat Membutuhkan Penguat Indra?", "id": "Karena Sinyal Yang Disimpan Sangat Lemah." },
  { "en": "Apa Itu Dekoder Baris (Row Decoder) Dalam RAM?", "id": "Memilih Baris Sel Memori Yang Aktif." },
  { "en": "Apa Itu Dekoder Kolom (Column Decoder) Dalam RAM?", "id": "Memilih Kolom Bitline Untuk Dibaca Tulis." },
  { "en": "Apa Itu Logika NORA (No Race) CMOS?", "id": "Jenis Logika Dinamis Untuk Menghindari Race." },
  { "en": "Apa Itu Crosstalk Dalam Konteks Interkoneksi IC?", "id": "Kebisingan Yang Diinduksi Antara Jalur Sinyal." },
  { "en": "Apa Dua Jenis Efek Utama Dari Crosstalk?", "id": "Glitch Kebisingan Dan Peningkatan Penundaan Sinyal." },
  { "en": "Apa Standar Logika LVCMOS (Low-Voltage CMOS)?", "id": "Standar I/O CMOS Bertegangan Rendah." },
  { "en": "Apa Fungsi PFD (Phase Frequency Detector) Di PLL?", "id": "Membandingkan Fasa Antara Dua Sinyal Masukan." },
  { "en": "Apa Itu VCO (Voltage-Controlled Oscillator) Dalam PLL?", "id": "Osilator Yang Frekuensinya Dikendalikan Tegangan." },
  { "en": "Apa Perbedaan Utama PLL Dan DLL?", "id": "PLL Mengalikan Frekuensi DLL Menunda Fasa." },
  { "en": "Apa Itu DLL (Delay-Locked Loop)?", "id": "Sirkuit Yang Menyelaraskan Sinyal Dengan Referensi." },
  { "en": "Apa Itu Kemasan Flip-Chip Untuk IC?", "id": "Metode Menghubungkan Chip Langsung Ke Substrat." },
  { "en": "Apa Keuntungan Utama Dari Teknologi Flip-Chip?", "id": "Parasit Lebih Rendah Dan Kepadatan Interkoneksi." },
  { "en": "Apa Itu BGA (Ball Grid Array)?", "id": "Jenis Kemasan Dengan Bola Solder." },
  { "en": "Apa Itu Tahanan Termal (Thermal Resistance)?", "id": "Ukuran Seberapa Baik Panas Dihilangkan." },
  { "en": "Apa Fungsi Pendingin (Heat Sink) Pada IC?", "id": "Menyerap Dan Menghilangkan Panas Dari Chip." },
  { "en": "Apa Itu SoC (System-On-Chip)?", "id": "Mengintegrasikan Semua Komponen Sistem." },
  { "en": "Apa Perbedaan Antara ASIC Dan FPGA?", "id": "ASIC Tetap FPGA Dapat Diprogram Ulang." },
  { "en": "Apa Itu Jaringan Distribusi Daya (PDN)?", "id": "Jaringan Yang Menyalurkan Daya Dan Ground." },
  { "en": "Apa Itu Pemicu Latchup Dari Sisi I/O?", "id": "Tegangan Berlebih Pada Pin Input Memicu." },
  { "en": "Apa Itu Kesalahan Lunak (Soft Error) Di Memori?", "id": "Kesalahan Bit Tunggal Akibat Partikel Radiasi." },
  { "en": "Bagaimana Kesalahan Lunak Berbeda Dari Kesalahan Keras?", "id": "Kesalahan Lunak Tidak Merusak Sirkuit Secara." },
  { "en": "Apa Itu Tata Letak Centroid Umum?", "id": "Teknik Untuk Mengurangi Mismatch Akibat Gradien." },
  { "en": "Kapan Tata Letak Centroid Umum Digunakan?", "id": "Dalam Desain Sirkuit Analog Presisi Tinggi." },
  { "en": "Apa Itu Tata Letak Antar Jari (Interdigitation)?", "id": "Menempatkan Komponen Secara Bergantian." },
  { "en": "Apa Itu Ingot Silikon Dalam Manufaktur Wafer?", "id": "Batang Silinder Tunggal Kristal Silikon." },
  { "en": "Apa Orientasi Kristal Yang Umum Untuk Wafer?", "id": "Orientasi Kristal 100 Untuk Perangkat MOS." },
  { "en": "Apa Itu Model Pi Untuk Interkoneksi?", "id": "Model Rangkaian Terdistribusi Dengan Kapasitor." },
  { "en": "Apa Itu Refleksi Sinyal Pada Jalur Transmisi?", "id": "Sinyal Memantul Kembali Akibat Ketidakcocokan." },
  { "en": "Apa Kondisi Untuk Menghindari Refleksi Sinyal?", "id": "Impedansi Sumber Beban Dan Jalur Cocok." },
  { "en": "Apa Standar Sinyal SSTL (Stub Series Terminated Logic)?", "id": "Standar I/O Yang Umum Digunakan." },
  { "en": "Apa Itu Filter Loop Dalam Sirkuit PLL?", "id": "Menghaluskan Output PFD Dan Menstabilkan Loop." },
  { "en": "Apa Itu Rentang Kunci (Lock Range) PLL?", "id": "Rentang Frekuensi Di Mana PLL Tetap." },
  { "en": "Apa Itu Rentang Tangkap (Capture Range) PLL?", "id": "Rentang Frekuensi Di Mana PLL Dapat." },
  { "en": "Apa Itu Underfill Dalam Pemasangan Flip-Chip?", "id": "Epoksi Untuk Memperkuat Sambungan Dan Termal." },
  { "en": "Apa Itu Koefisien Ekspansi Termal (CTE)?", "id": "Ukuran Perubahan Ukuran Bahan Dengan Suhu." },
  { "en": "Mengapa Ketidakcocokan CTE Menjadi Masalah Dalam Pengemasan?", "id": "Menyebabkan Stres Mekanis Dan Kegagalan." },
  { "en": "Apa Itu Pengujian Wafer Atau Sortir Wafer?", "id": "Pengujian Chip Saat Masih Di Wafer." },
  { "en": "Apa Itu ECC (Error Correction Code) Dalam Memori?", "id": "Kode Untuk Mendeteksi Dan Memperbaiki Kesalahan." },
  { "en": "Bagaimana Cara Kerja Kode Hamming Sederhana?", "id": "Menambahkan Bit Paritas Untuk Mendeteksi Kesalahan." },
  { "en": "Apa Itu Logika Zipper CMOS?", "id": "Jenis Logika Dinamis Yang Mengurangi Kebocoran." },
  { "en": "Apa Itu Jalur Kritis Dalam Sirkuit Digital?", "id": "Jalur Dengan Penundaan Terbesar." },
  { "en": "Bagaimana Analisis Jalur Kritis Digunakan Dalam Desain?", "id": "Menentukan Frekuensi Operasi Maksimum Sirkuit." },
  { "en": "Apa Itu Penyangga Jam (Clock Buffer)?", "id": "Memperkuat Sinyal Jam Untuk Mendorong Beban." },
  { "en": "Apa Itu Resonansi Diri Paket (Self-Resonance)?", "id": "Frekuensi Di Mana Paket Beresonansi." },
  { "en": "Apa Itu Skin Effect Dalam Konduktor?", "id": "Arus Mengalir Di Permukaan Pada Frekuensi." },
  { "en": "Kapan Skin Effect Menjadi Penting Dalam IC?", "id": "Pada Frekuensi Sangat Tinggi." },
  { "en": "Apa Itu Perangkat CMOS Tegangan Tinggi?", "id": "Transistor Yang Dirancang Untuk Tegangan Tinggi." },
  { "en": "Apa Itu LDMOS (Laterally Diffused Metal Oxide Semiconductor)?", "id": "Jenis MOSFET Daya Tegangan Tinggi." },
  { "en": "Apa Itu Pemodelan Perilaku Dalam Desain IC?", "id": "Mendeskripsikan Fungsi Sirkuit Tanpa Detail Gerbang." },
  { "en": "Apa Itu Sintesis Tingkat Tinggi (High-Level Synthesis)?", "id": "Membuat RTL Dari Deskripsi Perilaku." },
  { "en": "Apa Itu Verifikasi Akselerasi Perangkat Keras?", "id": "Menggunakan Perangkat Keras Khusus Untuk Mempercepat." },
  { "en": "Apa Itu Emulasi Dalam Verifikasi IC?", "id": "Memetakan Desain Ke FPGA Untuk Pengujian." },
  { "en": "Apa Itu Analisis Sinyal Campuran (Mixed-Signal)?", "id": "Simulasi Sirkuit Dengan Komponen Analog Digital." },
  { "en": "Apa Itu CAD (Computer-Aided Design) Dalam Industri IC?", "id": "Perangkat Lunak Untuk Mendesain Sirkuit Terpadu." },
  { "en": "Apa Itu TCL (Tool Command Language)?", "id": "Bahasa Skrip Yang Umum Dalam Alat." },
  { "en": "Apa Itu IP (Intellectual Property) Core?", "id": "Blok Desain Yang Dapat Digunakan Kembali." },
  { "en": "Apa Perbedaan Antara Hard IP Dan Soft IP?", "id": "Hard IP Adalah Tata Letak Fisik." },
  { "en": "Apa Itu GDSII?", "id": "Format File Standar Untuk Data Tata." },
  { "en": "Apa Itu OASIS?", "id": "Format Data Tata Letak Modern." },
  { "en": "Apa Itu Sel Pengisi (Filler Cell)?", "id": "Sel Untuk Mengisi Celah Di Baris." },
  { "en": "Apa Fungsi Sel Pengisi?", "id": "Memastikan Kontinuitas Sumur Dan Koneksi Daya." },
  { "en": "Apa Itu Sel Dekopling Batas (Boundary Decap Cell)?", "id": "Sel Kapasitor Di Batas Blok." },
  { "en": "Apa Itu Kawat Antena?", "id": "Logam Yang Terhubung Ke Gerbang." },
  { "en": "Apa Itu Rasio Antena?", "id": "Rasio Area Logam Terhadap Area Gerbang." },
  { "en": "Apa Itu Dioda Antena?", "id": "Dioda Yang Ditempatkan Di Dekat Gerbang." },
  { "en": "Apa Itu Analisis Penurunan Daya (Power Droop)?", "id": "Penurunan Tegangan Catu Daya Akibat Arus." },
  { "en": "Apa Itu Pengoptimalan Sadar Daya (Power-Aware Optimization)?", "id": "Optimasi Desain Untuk Mengurangi Konsumsi Daya." },
  { "en": "Apa Itu UPF (Unified Power Format)?", "id": "Standar Untuk Menentukan Niat Desain." },
  { "en": "Apa Itu Perpustakaan Liberty (.Lib)?", "id": "Format File Untuk Data Waktu Sel." },
  { "en": "Apa Itu LEF (Library Exchange Format)?", "id": "Format Untuk Informasi Tata Letak Abstrak." },
  { "en": "Apa Itu DEF (Design Exchange Format)?", "id": "Format Untuk Menentukan Penempatan Dan Perutean." },
  { "en": "Apa Itu Parasitic Extraction?", "id": "Menghitung Resistansi Dan Kapasitansi Parasit." },
  { "en": "Apa Itu SPEF (Standard Parasitic Exchange Format)?", "id": "Format File Standar Untuk Parasit." },
  { "en": "Apa Itu Anotasi Balik (Back-Annotation)?", "id": "Memperbarui Simulasi Dengan Data Tata Letak." },
  { "en": "Apa Itu Pergeseran Level (Level Shifter)?", "id": "Mengubah Sinyal Dari Satu Domain Tegangan." },
  { "en": "Kapan Pergeseran Level Diperlukan Dalam Desain?", "id": "Ketika Blok Dengan Catu Daya Berbeda." },
  { "en": "Apa Itu Sel Isolasi (Isolation Cell)?", "id": "Mengontrol Sinyal Antara Domain Daya." },
  { "en": "Apa Itu Saklar Daya (Power Switch)?", "id": "Transistor Header Atau Footer Untuk Power." },
  { "en": "Apa Itu Arus Masuk (Inrush Current)?", "id": "Arus Puncak Saat Blok Dinyalakan." },
  { "en": "Apa Itu Pustaka Karakterisasi Sel Standar?", "id": "Proses Menghasilkan Data Waktu Dan Daya." },
  { "en": "Apa Itu Kebisingan Substrat?", "id": "Kebisingan Listrik Yang Menyebar Melalui Substrat." },
  { "en": "Bagaimana Cara Mengurangi Kebisingan Substrat?", "id": "Menggunakan Cincin Pelindung Dan Kontak Substrat." },
  { "en": "Apa Itu Sensor Suhu On-Chip?", "id": "Sirkuit Untuk Memantau Suhu Die." },
  { "en": "Apa Itu Penuaan Sirkuit (Circuit Aging)?", "id": "Degradasi Kinerja Sirkuit Seiring Waktu." },
  { "en": "Apa Mekanisme Fisik Utama Penuaan CMOS?", "id": "NBTI PBTI Dan Hot Carrier Injection." },
  { "en": "Apa Itu Desain Sadar Variabilitas (Variability-Aware Design)?", "id": "Desain Yang Memperhitungkan Variasi Proses." },
  { "en": "Apa Itu Skala Statistik?", "id": "Penskalaan Perangkat Ke Dimensi Sangat Kecil." },
  { "en": "Apa Itu Variabilitas Acak Dopant (Random Dopant Fluctuation)?", "id": "Variasi Jumlah Atom Dopant Diskrit." },
  { "en": "Apa Itu Variasi Ketebalan Oksida (Oxide Thickness Variation)?", "id": "Variasi Ketebalan Dielektrik Gerbang." },
  { "en": "Apa Itu Variasi Geometri Gerbang (Gate Geometry Variation)?", "id": "Variasi Panjang Dan Lebar Gerbang." },
  { "en": "Apa Itu Tegangan Operasi Adaptif (Adaptive Voltage Scaling)?", "id": "Menyesuaikan Tegangan Berdasarkan Kinerja Chip." },
  { "en": "Apa Itu Pemantau Kinerja On-Chip?", "id": "Sirkuit Untuk Mengukur Kecepatan Sirkuit." },
  { "en": "Apa Itu Tahanan Kontak?", "id": "Resistansi Antara Logam Dan Silikon." },
  { "en": "Apa Itu Referensi Celah Pita (Bandgap Reference)?", "id": "Sirkuit Penghasil Tegangan Stabil Terhadap Suhu." },
  { "en": "Apa Fungsi Sirkuit Komparator Dalam Elektronik?", "id": "Membandingkan Dua Tegangan Dan Memberi Output." },
  { "en": "Apa Itu Sirkuit Sample-And-Hold (S&H)?", "id": "Mengambil Sampel Tegangan Analog Dan Menahannya." },
  { "en": "Apa Itu Epitaksi Dalam Fabrikasi Semikonduktor?", "id": "Proses Penumbuhan Lapisan Kristal Tunggal Tipis." },
  { "en": "Apa Itu Dosis Dalam Proses Implantasi Ion?", "id": "Jumlah Total Ion Yang Ditanamkan." },
  { "en": "Apa Itu Energi Dalam Proses Implantasi Ion?", "id": "Mengontrol Seberapa Dalam Ion Ditanamkan." },
  { "en": "Apa Itu TDDB (Time-Dependent Dielectric Breakdown)?", "id": "Kegagalan Oksida Gerbang Seiring Waktu." },
  { "en": "Apa Penyebab Utama Elektromigrasi (EM) Di Interkoneksi?", "id": "Pergerakan Ion Logam Akibat Aliran Elektron." },
  { "en": "Apa Itu Kepadatan Cacat (Defect Density)?", "id": "Jumlah Cacat Manufaktur Per Satuan Area." },
  { "en": "Apa Itu Penjumlah Ripple-Carry?", "id": "Penjumlah Biner Di Mana Carry Beriak." },
  { "en": "Apa Kelemahan Utama Penjumlah Ripple-Carry?", "id": "Penundaan Propagasi Yang Lambat Untuk Bit." },
  { "en": "Apa Itu Penjumlah Carry-Lookahead?", "id": "Penjumlah Yang Menghitung Carry Secara Paralel." },
  { "en": "Apa Keuntungan Dari Penjumlah Carry-Lookahead?", "id": "Jauh Lebih Cepat Daripada Penjumlah Ripple-Carry." },
  { "en": "Apa Itu Pengganda Array Dalam Desain Digital?", "id": "Struktur Reguluer Untuk Mengalikan Dua Bilangan." },
  { "en": "Apa Itu Barrel Shifter?", "id": "Sirkuit Untuk Menggeser Data Beberapa Bit." },
  { "en": "Apa Itu Pemeriksaan Aturan Kelistrikan (ERC)?", "id": "Memverifikasi Koneksi Listrik Dasar Yang Benar." },
  { "en": "Sebutkan Contoh Pelanggaran ERC?", "id": "Input Mengambang Atau Output Yang Terhubung." },
  { "en": "Apa Itu Diagram Mata (Eye Diagram)?", "id": "Alat Untuk Menganalisis Kualitas Sinyal Digital." },
  { "en": "Apa Yang Diindikasikan Oleh Mata Yang Terbuka?", "id": "Sinyal Dengan Kebisingan Dan Jitter Rendah." },
  { "en": "Apa Itu Jitter Deterministik?", "id": "Jitter Yang Berkorelasi Dengan Pola Data." },
  { "en": "Apa Itu Jitter Acak?", "id": "Jitter Yang Tidak Dapat Diprediksi Akibat Kebisingan." },
  { "en": "Apa Itu Desain Domain Tegangan Ganda?", "id": "Menggunakan Beberapa Tegangan Suplai Pada Chip." },
  { "en": "Mengapa Menggunakan Domain Tegangan Ganda?", "id": "Untuk Mengoptimalkan Daya Dan Kinerja." },
  { "en": "Apa Itu Bias Substrat Adaptif (Adaptive Body Biasing)?", "id": "Menyesuaikan Tegangan Substrat Secara Dinamis." },
  { "en": "Apa Itu Algoritma Maret Untuk Pengujian Memori?", "id": "Pola Tulis Baca Untuk Mendeteksi Kesalahan." },
  { "en": "Apa Itu SCR (Silicon-Controlled Rectifier)?", "id": "Struktur PNPN Parasit Dalam CMOS Bulk." },
  { "en": "Bagaimana SCR Berhubungan Dengan Latch-Up?", "id": "Aktivasi SCR Menyebabkan Kondisi Latch-Up." },
  { "en": "Apa Itu FeRAM (Ferroelectric RAM)?", "id": "RAM Non-Volatil Menggunakan Bahan Feroelektrik." },
  { "en": "Apa Itu MRAM (Magnetoresistive RAM)?", "id": "RAM Non-Volatil Menggunakan Efek Magnetik." },
  { "en": "Apa Itu Faktor Kualitas (Q) Induktor?", "id": "Ukuran Efisiensi Induktor Pada Frekuensi." },
  { "en": "Apa Tantangan Mendesain Induktor Di Chip CMOS?", "id": "Resistansi Substrat Rendah Dan Parasit." },
  { "en": "Apa Itu Amplifier Kebisingan Rendah (LNA)?", "id": "Tahap Penguatan Pertama Di Penerima RF." },
  { "en": "Apa Fungsi Utama LNA Dalam Sirkuit RF?", "id": "Menguatkan Sinyal Lemah Tanpa Menambah Kebisingan." },
  { "en": "Apa Itu Mixer Dalam Sirkuit RF CMOS?", "id": "Sirkuit Untuk Mengubah Frekuensi Sinyal." },
  { "en": "Apa Itu Annealing Termal Cepat (RTA)?", "id": "Pemanasan Cepat Untuk Mengaktifkan Dopant." },
  { "en": "Apa Itu Wafer Datar (Wafer Flat)?", "id": "Tepi Datar Untuk Menandai Orientasi Kristal." },
  { "en": "Apa Itu Model Yield Poisson?", "id": "Model Sederhana Yang Menghubungkan Yield." },
  { "en": "Apa Itu Resistivitas Substrat?", "id": "Ukuran Seberapa Kuat Substrat Menentang Arus." },
  { "en": "Bagaimana Resistivitas Substrat Mempengaruhi Sirkuit RF?", "id": "Resistivitas Rendah Menyebabkan Kerugian Energi." },
  { "en": "Apa Itu Pengambilan Sampel Sinyal Kuadrat?", "id": "Mengambil Sampel Sinyal Pada Fase." },
  { "en": "Apa Itu Sirkuit Penjumlahan Biner Penuh (Full Adder)?", "id": "Menjumlahkan Tiga Bit Dan Menghasilkan Jumlah." },
  { "en": "Apa Itu Sirkuit Penjumlahan Setengah (Half Adder)?", "id": "Menjumlahkan Dua Bit Dan Menghasilkan Jumlah." },
  { "en": "Apa Itu Carry-Save Adder?", "id": "Jenis Penjumlah Yang Menunda Propagasi Carry." },
  { "en": "Apa Itu Unit Logika Aritmatika (ALU)?", "id": "Sirkuit Digital Yang Melakukan Operasi Aritmatika." },
  { "en": "Apa Itu Kode Gray?", "id": "Pengkodean Di Mana Nilai Berurutan Berbeda." },
  { "en": "Mengapa Kode Gray Berguna Dalam Sistem Digital?", "id": "Menghindari Status Transisi Palsu." },
  { "en": "Apa Itu One-Hot Encoding?", "id": "Representasi Di Mana Hanya Satu Bit." },
  { "en": "Apa Itu Detektor Tepi (Edge Detector)?", "id": "Sirkuit Yang Menghasilkan Pulsa." },
  { "en": "Apa Itu Sinkronisasi?", "id": "Proses Menyelaraskan Sinyal Dengan Domain Jam." },
  { "en": "Apa Masalah Sinkronisasi Dua Flip-Flop?", "id": "Mengurangi Probabilitas Metastabilitas." },
  { "en": "Apa Itu Register Geser (Shift Register)?", "id": "Menyimpan Dan Menggeser Data Secara Berurutan." },
  { "en": "Apa Itu FIFO (First-In, First-Out)?", "id": "Jenis Buffer Memori Untuk Sinkronisasi Data." },
  { "en": "Apa Itu Validasi Pasca-Silikon?", "id": "Pengujian Dan Debugging Chip Setelah Manufaktur." },
  { "en": "Apa Itu Analisis Statistik SPICE?", "id": "Simulasi Yang Memperhitungkan Variasi Proses Lokal." },
  { "en": "Apa Itu Perataan Keausan (Wear Leveling) Di Memori?", "id": "Mendistribusikan Tulis Baca Secara Merata." },
  { "en": "Di Mana Teknik Perataan Keausan Digunakan?", "id": "Memori Flash Untuk Memperpanjang Umur." },
  { "en": "Apa Itu Efek Kedekatan (Proximity Effect) Dalam Litografi?", "id": "Distorsi Pola Akibat Fitur Terdekat." },
  { "en": "Apa Itu Koreksi Kedekatan Optik (OPC)?", "id": "Memodifikasi Masker Untuk Mengkompensasi Distorsi." },
  { "en": "Apa Itu Metrologi Wafer?", "id": "Ilmu Pengukuran Dimensi Kritis Pada Wafer." },
  { "en": "Apa Itu Epitaksi Fase Uap Organologam (MOVPE)?", "id": "Teknik Pertumbuhan Kristal Untuk Semikonduktor Majemuk." },
  { "en": "Apa Itu Epitaksi Berkas Molekul (MBE)?", "id": "Deposisi Atom-Per-Lapis Dalam Vakum Ultra-Tinggi." },
  { "en": "Apa Itu Analisis Mode Kegagalan Dan Efek (FMEA)?", "id": "Metodologi Untuk Menganalisis Potensi Kegagalan Sistem." },
  { "en": "Apa Itu Perangkat Keras Yang Dapat Dikonfigurasi Ulang?", "id": "Perangkat Keras Yang Fungsinya Dapat Diubah." },
  { "en": "Apa Itu Komputasi Perkiraan (Approximate Computing)?", "id": "Teknik Yang Mengorbankan Akurasi Untuk Efisiensi." },
  { "en": "Kapan Komputasi Perkiraan Dapat Diterima?", "id": "Dalam Aplikasi Yang Toleran Terhadap Kesalahan." },
  { "en": "Apa Itu Sirkuit Sub-Ambang (Sub-Threshold Circuit)?", "id": "Sirkuit Yang Beroperasi Di Bawah Tegangan." },
  { "en": "Apa Keuntungan Utama Sirkuit Sub-Ambang?", "id": "Konsumsi Daya Yang Sangat Rendah." },
  { "en": "Apa Kerugian Sirkuit Sub-Ambang?", "id": "Kinerja Sangat Lambat Dan Sensitif Variasi." },
  { "en": "Apa Itu Desain Tahan Variasi?", "id": "Teknik Untuk Membuat Sirkuit Andal." },
  { "en": "Apa Itu Buffer Sisipan (Buffer Insertion)?", "id": "Menambahkan Buffer Untuk Mengurangi Penundaan Interkoneksi." },
  { "en": "Apa Itu Ukuran Gerbang (Gate Sizing)?", "id": "Mengoptimalkan Ukuran Transistor Untuk Waktu." },
  { "en": "Apa Itu Penggerak Arus (Current Drive)?", "id": "Kemampuan Output Gerbang Untuk Sumber Arus." },
  { "en": "Apa Itu Tegangan Saturasi Drain-Source (Vdsat)?", "id": "Tegangan Drain Yang Menandai Awal Saturasi." },
  { "en": "Bagaimana Vdsat Berubah Dengan Penskalaan?", "id": "Cenderung Menurun Seiring Penskalaan Ukuran." },
  { "en": "Apa Itu Konstanta Waktu Rangkaian (Time Constant)?", "id": "Ukuran Seberapa Cepat Rangkaian Merespons." },
  { "en": "Apa Konstanta Waktu Untuk Rangkaian RC?", "id": "Produk Dari Resistansi Dan Kapasitansi." },
  { "en": "Apa Itu Model Penundaan Elmore?", "id": "Perkiraan Orde Pertama Untuk Penundaan RC." },
  { "en": "Apa Itu Titik Trip Inverter?", "id": "Tegangan Input Dimana Output Sama." },
  { "en": "Apa Itu Karakteristik Transfer Tegangan (VTC)?", "id": "Plot Tegangan Output Versus Tegangan Input." },
  { "en": "Apa Kemiringan VTC Di Daerah Transisi?", "id": "Mewakili Penguatan Tegangan Sinyal Kecil." },
  { "en": "Apa Itu Perangkat Unipolar?", "id": "Perangkat Yang Menggunakan Satu Jenis Pembawa." },
  { "en": "Apakah MOSFET Termasuk Perangkat Unipolar?", "id": "Ya Hanya Menggunakan Elektron Atau Lubang." },
  { "en": "Apa Itu Perangkat Bipolar?", "id": "Perangkat Yang Menggunakan Elektron Dan Lubang." },
  { "en": "Apa Itu Arus Termionik?", "id": "Emisi Pembawa Muatan Melewati Penghalang Energi." },
  { "en": "Apa Itu Resistansi Spreading?", "id": "Resistansi Akibat Arus Menyebar." },
  { "en": "Apa Itu Efek Kirk?", "id": "Perluasan Daerah Basis Pada Arus Tinggi." },
  { "en": "Apa Itu Tegangan Early?", "id": "Parameter Yang Memodelkan Modulasi Panjang Basis." },
  { "en": "Apa Itu Sirkuit Referensi Arus?", "id": "Sirkuit Yang Menghasilkan Arus Stabil." },
  { "en": "Apa Itu Transkonduktansi (Gm) Dari MOSFET?", "id": "Perubahan Arus Drain Terhadap Tegangan Gerbang." },
  { "en": "Apa Itu Konduktansi Output (Gds) Dari MOSFET?", "id": "Perubahan Arus Drain Terhadap Tegangan Drain." },
  { "en": "Apa Itu Penguatan Intrinsik MOSFET?", "id": "Penguatan Tegangan Maksimum Gm Dibagi Gds." },
  { "en": "Apa Itu Kapasitansi Difusi?", "id": "Kapasitansi Yang Terkait Dengan Muatan Minoritas." },
  { "en": "Apa Itu Kapasitansi Depleksi?", "id": "Kapasitansi Persimpangan PN Yang Dibias Mundur." },
  { "en": "Apa Itu Frekuensi Transisi (Ft) MOSFET?", "id": "Frekuensi Di Mana Penguatan Arus." },
  { "en": "Apa Itu Reticle Atau Photomask Dalam Litografi?", "id": "Pola Master Sirkuit Untuk Pencetakan Wafer." },
  { "en": "Apa Itu Stepper Dalam Proses Fotolitografi?", "id": "Mesin Yang Memproyeksikan Pola Reticle Berulang." },
  { "en": "Apa Itu Masker Pergeseran Fasa (Phase-Shift Mask)?", "id": "Masker Yang Meningkatkan Resolusi Cetak Litografi." },
  { "en": "Apa Itu Reactive Ion Etching (RIE)?", "id": "Jenis Etsa Kering Dengan Arah Anisotropik." },
  { "en": "Apa Perbedaan Utama RIE Dan Plasma Etching?", "id": "RIE Lebih Anisotropik Daripada Plasma Etching." },
  { "en": "Apa Itu Sel Multi-Level (MLC) Di Memori Flash?", "id": "Menyimpan Lebih Dari Satu Bit Per Sel." },
  { "en": "Apa Itu Content-Addressable Memory (CAM)?", "id": "Memori Yang Dicari Berdasarkan Konten Datanya." },
  { "en": "Apa Itu Unit Multiply-Accumulate (MAC)?", "id": "Blok Digital Umum Dalam Pemrosesan Sinyal." },
  { "en": "Apa Itu Domain Jam (Clock Domain)?", "id": "Bagian Sirkuit Yang Digerakkan Oleh Jam." },
  { "en": "Apa Itu Sinkronisasi Lintas Domain Jam (CDC)?", "id": "Melewatkan Sinyal Antara Domain Jam Berbeda." },
  { "en": "Apa Itu Paket QFP (Quad Flat Package)?", "id": "Paket IC Dengan Kaki Di Empat Sisi." },
  { "en": "Apa Itu Paket DIP (Dual In-Line Package)?", "id": "Paket IC Dengan Dua Baris Pin Paralel." },
  { "en": "Apa Itu Proses Gettering Dalam Fabrikasi Wafer?", "id": "Menghilangkan Kontaminasi Logam Yang Tidak Diinginkan." },
  { "en": "Apa Perbedaan Doping Difusi Dan Implantasi?", "id": "Implantasi Lebih Terkontrol Daripada Difusi." },
  { "en": "Apa Itu Desain Untuk Manufaktur (DFM)?", "id": "Aturan Desain Untuk Meningkatkan Yield Manufaktur." },
  { "en": "Mengapa Via Redundan Digunakan Dalam Aturan DFM?", "id": "Meningkatkan Keandalan Koneksi Antar Lapisan." },
  { "en": "Apa Tujuan Dari Pelebaran Kabel (Wire Spreading)?", "id": "Mengurangi Kopling Kapasitif Dan Meningkatkan Yield." },
  { "en": "Apa Peran Cincin Pelindung (Guard Ring) Analog?", "id": "Mengisolasi Sirkuit Sensitif Dari Kebisingan Substrat." },
  { "en": "Apa Itu Kapasitansi Dekopling On-Chip?", "id": "Kapasitor Terintegrasi Untuk Menstabilkan Catu Daya." },
  { "en": "Apa Trade-Off Utama Logika Statis Vs Dinamis?", "id": "Kecepatan Dan Area Versus Kompleksitas Desain." },
  { "en": "Apa Perbedaan Breakdown Avalanche Dan Zener?", "id": "Mekanisme Fisik Yang Mendasari Breakdown Berbeda." },
  { "en": "Apa Itu Model Tubuh Manusia (HBM) Untuk ESD?", "id": "Model Standar Untuk Menguji Ketahanan ESD." },
  { "en": "Apa Itu Model Mesin (MM) Untuk ESD?", "id": "Model ESD Lain Dengan Arus Lebih Tinggi." },
  { "en": "Apa Itu Fotonik Silikon (Silicon Photonics)?", "id": "Menggunakan Silikon Untuk Memanipulasi Cahaya." },
  { "en": "Apa Itu Through-Silicon Via (TSV)?", "id": "Koneksi Vertikal Yang Melewati Wafer Silikon." },
  { "en": "Apa Kegunaan Utama Dari TSV?", "id": "Memungkinkan Penumpukan Chip Tiga Dimensi." },
  { "en": "Apa Itu MEMS (Microelectromechanical Systems)?", "id": "Perangkat Mekanis Dan Listrik Miniatur." },
  { "en": "Bagaimana MEMS Dapat Diintegrasikan Dengan CMOS?", "id": "Menggabungkan Sensor Aktor Dengan Sirkuit Kontrol." },
  { "en": "Apa Itu Resolusi Dalam Fotolitografi?", "id": "Ukuran Fitur Terkecil Yang Dapat Dicetak." },
  { "en": "Apa Itu Kedalaman Fokus (Depth Of Focus)?", "id": "Rentang Jarak Di Mana Gambar Tetap Fokus." },
  { "en": "Apa Itu Photoresist Positif Dan Negatif?", "id": "Area Yang Terkena Cahaya Dihilangkan Atau." },
  { "en": "Apa Itu Etsa Anisotropik?", "id": "Etsa Yang Terjadi Dalam Arah Tertentu." },
  { "en": "Apa Itu Etsa Isotropik?", "id": "Etsa Yang Terjadi Sama Di Semua Arah." },
  { "en": "Apa Itu Selektivitas Dalam Proses Etsa?", "id": "Rasio Laju Etsa Antara Bahan Berbeda." },
  { "en": "Apa Itu Sel Single-Level (SLC) Flash?", "id": "Sel Memori Yang Menyimpan Satu Bit." },
  { "en": "Apa Keuntungan SLC Dibandingkan MLC?", "id": "Kecepatan Lebih Tinggi Dan Daya Tahan." },
  { "en": "Apa Itu Binary CAM (BCAM)?", "id": "CAM Yang Menyimpan Dan Mencari Data Biner." },
  { "en": "Apa Itu Ternary CAM (TCAM)?", "id": "CAM Yang Juga Menggunakan Status 'Jangan Peduli'." },
  { "en": "Apa Itu Pipeline Dalam Desain Prosesor?", "id": "Teknik Untuk Tumpang Tindih Eksekusi Instruksi." },
  { "en": "Apa Itu Bahaya Data (Data Hazard) Dalam Pipeline?", "id": "Ketika Instruksi Bergantung Pada Hasil Sebelumnya." },
  { "en": "Apa Itu Bahaya Kontrol (Control Hazard) Dalam Pipeline?", "id": "Ketika Instruksi Cabang Mengganggu Aliran." },
  { "en": "Apa Itu Penyangga Pohon Jam (Clock Tree Buffer)?", "id": "Buffer Yang Digunakan Dalam Jaringan Distribusi." },
  { "en": "Apa Itu Penyeimbangan Beban Jam (Clock Load Balancing)?", "id": "Memastikan Semua Cabang Pohon Jam." },
  { "en": "Apa Itu Efek Miller Pada Kapasitansi?", "id": "Amplifikasi Kapasitansi Umpan Balik." },
  { "en": "Apa Itu Difusi Dalam Fabrikasi Semikonduktor?", "id": "Pergerakan Dopant Pada Suhu Tinggi." },
  { "en": "Apa Itu Sumber Dopan Padat?", "id": "Sumber Untuk Proses Difusi." },
  { "en": "Apa Itu Analisis Sinar-X (X-Ray Analysis)?", "id": "Digunakan Untuk Memeriksa Struktur Kristal." },
  { "en": "Apa Itu Uji Keping (Die Sort Test)?", "id": "Pengujian Fungsional Chip Di Tingkat Wafer." },
  { "en": "Apa Itu Tegangan Tembus (Breakdown Voltage)?", "id": "Tegangan Di Mana Perangkat Berhenti Mengisolasi." },
  { "en": "Apa Itu Arus Pukulan (Punchthrough Current)?", "id": "Arus Bocor Akibat Daerah Deplesi Bertemu." },
  { "en": "Apa Itu Model EKV Untuk MOSFET?", "id": "Model Transistor Berbasis Inversi Muatan." },
  { "en": "Apa Keuntungan Model EKV?", "id": "Akurat Dari Daerah Sub-Ambang Hingga Saturasi." },
  { "en": "Apa Itu Kebisingan Tembakan (Shot Noise)?", "id": "Kebisingan Akibat Sifat Diskrit Muatan." },
  { "en": "Apa Itu Suhu Kebisingan (Noise Temperature)?", "id": "Ukuran Kebisingan Yang Dihasilkan Komponen." },
  { "en": "Apa Itu Angka Kebisingan (Noise Figure)?", "id": "Ukuran Degradasi SNR Oleh Komponen." },
  { "en": "Apa Itu Tahanan Dinamis Negatif?", "id": "Daerah Di Mana Arus Menurun." },
  { "en": "Sebutkan Perangkat Dengan Tahanan Negatif?", "id": "Dioda Terowongan Adalah Salah Satu Contohnya." },
  { "en": "Apa Itu Sirkuit Terintegrasi Gelombang Mikro (MMIC)?", "id": "IC Yang Beroperasi Pada Frekuensi Gelombang." },
  { "en": "Apa Itu Parameter-S (Scattering Parameters)?", "id": "Parameter Untuk Mengkarakterisasi Jaringan RF." },
  { "en": "Apa Itu Impedansi Karakteristik?", "id": "Impedansi Jalur Transmisi Tak Terhingga." },
  { "en": "Apa Itu Smith Chart?", "id": "Alat Grafis Untuk Analisis Sirkuit RF." },
  { "en": "Apa Itu Sirkuit Penyesuaian Impedansi?", "id": "Memastikan Transfer Daya Maksimum." },
  { "en": "Apa Itu Balun?", "id": "Komponen Yang Mengubah Sinyal Seimbang." },
  { "en": "Apa Itu Osilator Yang Dikendalikan Kristal (XO)?", "id": "Osilator Dengan Referensi Frekuensi Kristal." },
  { "en": "Mengapa Kristal Kuarsa Digunakan Dalam Osilator?", "id": "Stabilitas Frekuensi Yang Sangat Tinggi." },
  { "en": "Apa Itu Efek Piezoelektrik?", "id": "Kopling Antara Sifat Mekanis Dan Listrik." },
  { "en": "Apa Itu Memristor?", "id": "Elemen Sirkuit Pasif Dengan Memori." },
  { "en": "Apa Itu Teknologi CMOS Pencitraan?", "id": "Menggunakan Proses CMOS Untuk Membuat Sensor." },
  { "en": "Apa Itu Piksel Aktif (Active Pixel Sensor)?", "id": "Sensor Gambar Dengan Amplifier Di Setiap." },
  { "en": "Apa Keuntungan Sensor CMOS Dibandingkan CCD?", "id": "Integrasi Lebih Mudah Dan Konsumsi Daya." },
  { "en": "Apa Itu Rasio Signal-To-Noise (SNR)?", "id": "Rasio Kekuatan Sinyal Terhadap Kekuatan Kebisingan." },
  { "en": "Apa Itu Rentang Dinamis (Dynamic Range)?", "id": "Rasio Sinyal Terbesar Dan Terkecil." },
  { "en": "Apa Itu Doping In-Situ?", "id": "Doping Yang Terjadi Selama Proses Deposisi." },
  { "en": "Apa Itu Pembersihan RCA?", "id": "Prosedur Standar Pembersihan Wafer." },
  { "en": "Apa Itu Litografi Sinar-X?", "id": "Teknik Litografi Resolusi Tinggi." },
  { "en": "Apa Itu Litografi Sinar-Elektron (E-Beam)?", "id": "Menggunakan Sinar Elektron Untuk Menulis Pola." },
  { "en": "Apa Kerugian Utama Dari Litografi E-Beam?", "id": "Throughput Yang Sangat Lambat." },
  { "en": "Apa Itu Efek Memori Seluler (Cellular Memory Effect)?", "id": "Perubahan Karakteristik Sel Memori." },
  { "en": "Apa Itu Pemulihan Stres Dinamis (Dynamic Stress Recovery)?", "id": "Pemulihan Perangkat Dari Degradasi." },
  { "en": "Apa Itu Titik Leleh Silikon?", "id": "Sekitar 1414 Derajat Celcius." },
  { "en": "Apa Itu Celah Pita (Band Gap) Silikon?", "id": "Sekitar 1.12 Elektron Volt." },
  { "en": "Apa Itu Konsentrasi Intrinsik (Ni)?", "id": "Konsentrasi Pembawa Muatan Dalam Semikonduktor Murni." },
  { "en": "Bagaimana Suhu Mempengaruhi Konsentrasi Intrinsik?", "id": "Ni Meningkat Secara Eksponensial Dengan Suhu." },
  { "en": "Apa Itu Hukum Aksi Massa?", "id": "Produk Konsentrasi Elektron Dan Lubang." },
  { "en": "Apa Itu Tingkat Fermi?", "id": "Tingkat Energi Dengan Probabilitas Okupansi 50%." },
  { "en": "Apa Itu Arus Difusi?", "id": "Aliran Pembawa Muatan Akibat Gradien Konsentrasi." },
  { "en": "Apa Itu Arus Drift?", "id": "Aliran Pembawa Muatan Akibat Medan Listrik." },
  { "en": "Apa Itu Persamaan Kontinuitas?", "id": "Menjelaskan Bagaimana Konsentrasi Pembawa Berubah." },
  { "en": "Apa Itu Panjang Difusi?", "id": "Jarak Rata-Rata Pembawa Berdifusi." },
  { "en": "Apa Itu Waktu Hidup Pembawa Minoritas?", "id": "Waktu Rata-Rata Sebelum Pembawa Minoritas." },
  { "en": "Apa Itu Pusat Rekombinasi?", "id": "Cacat Kristal Yang Memfasilitasi Rekombinasi." },
  { "en": "Apa Itu Sambungan P-N?", "id": "Antarmuka Antara Semikonduktor Tipe-P Dan Tipe-N." },
  { "en": "Apa Itu Daerah Deplesi?", "id": "Daerah Dekat Sambungan Yang Kehabisan." },
  { "en": "Apa Itu Potensial Bawaan (Built-In Potential)?", "id": "Perbedaan Potensial Di Daerah Deplesi." },
  { "en": "Apa Itu Kontak Ohmik?", "id": "Sambungan Logam-Semikonduktor Dengan Resistansi Rendah." },
  { "en": "Apa Itu Sel Gilbert (Gilbert Cell Mixer)?", "id": "Sirkuit Mixer Pengali Empat Kuadran Seimbang." },
  { "en": "Apa Itu Rentang Penyetelan (Tuning Range) VCO?", "id": "Rentang Frekuensi Operasi Yang Dapat Dicapai." },
  { "en": "Apa Itu Kebisingan Fasa (Phase Noise) Dalam Osilator?", "id": "Fluktuasi Acak Fasa Sinyal Osilator." },
  { "en": "Apa Itu Pengganda Pohon Wallace (Wallace Tree Multiplier)?", "id": "Metode Cepat Untuk Penjumlahan Produk Parsial." },
  { "en": "Apa Perbedaan Mesin Moore Dan Mealy?", "id": "Output Moore Tergantung Keadaan Mealy Keadaan." },
  { "en": "Apa Itu Deposisi Uap Fisik (PVD)?", "id": "Metode Deposisi Lapisan Tipis Secara Fisik." },
  { "en": "Apa Itu Deposisi Lapisan Atom (ALD)?", "id": "Deposisi Bahan Lapis Demi Lapis Atom." },
  { "en": "Apa Itu SEM (Scanning Electron Microscope)?", "id": "Mikroskop Untuk Pencitraan Permukaan Resolusi Tinggi." },
  { "en": "Apa Itu FIB (Focused Ion Beam)?", "id": "Digunakan Untuk Mengiris Dan Memodifikasi Sirkuit." },
  { "en": "Apa Itu Register Penahan Keadaan (State Retention Register)?", "id": "Flip-Flop Yang Menyimpan Data Saat Mati." },
  { "en": "Apa Itu Skala Frekuensi Dinamis (DFS)?", "id": "Menyesuaikan Frekuensi Jam Sesuai Beban Kerja." },
  { "en": "Apa Itu Perutean Saluran (Channel Routing)?", "id": "Area Persegi Panjang Untuk Merutekan Kabel." },
  { "en": "Apa Itu Perutean Di Atas Sel (OTC)?", "id": "Merutekan Kabel Di Atas Sel Standar." },
  { "en": "Apa Itu Kebisingan Peralihan Simultan (SSN)?", "id": "Kebisingan Akibat Banyak Output Beralih Bersamaan." },
  { "en": "Apa Itu JTAG (Joint Test Action Group)?", "id": "Standar Industri Untuk Verifikasi Dan Pengujian." },
  { "en": "Apa Itu Pemindaian Batas (Boundary Scan)?", "id": "Teknik Pengujian Interkoneksi Antar Chip." },
  { "en": "Apa Itu Transportasi Balistik?", "id": "Pembawa Bergerak Tanpa Hamburan." },
  { "en": "Apa Itu Arsitektur Bus AMBA?", "id": "Standar Bus On-Chip Untuk Desain SOC." },
  { "en": "Apa Itu Modulator Optik Silikon?", "id": "Perangkat Yang Memodulasi Sinar Cahaya." },
  { "en": "Apa Itu Detektor Foto Germanium-On-Silicon?", "id": "Mendeteksi Cahaya Dan Mengubahnya Menjadi Sinyal." },
  { "en": "Apa Itu Pelarian Termal (Thermal Runaway)?", "id": "Siklus Umpan Balik Positif Peningkatan Suhu." },
  { "en": "Apa Itu Model Transistor BSIM?", "id": "Model Standar Industri Untuk Simulasi MOSFET." },
  { "en": "Apa Itu Efek Kedekatan Sumur (WPE)?", "id": "Perubahan Karakteristik Akibat Kedekatan Tepi Sumur." },
  { "en": "Apa Itu Efek Panjang Difusi (LOD)?", "id": "Efek Stres Mekanis Dari Isolasi Parit." },
  { "en": "Apa Itu Titik Akhir (Endpoint) Dalam Analisis Waktu?", "id": "Pin Input Dari Elemen Sekuensial." },
  { "en": "Apa Itu Titik Awal (Startpoint) Dalam Analisis Waktu?", "id": "Pin Output Dari Elemen Sekuensial." },
  { "en": "Apa Itu WNS (Worst Negative Slack)?", "id": "Pelanggaran Waktu Paling Kritis Dalam Desain." },
  { "en": "Apa Itu THS (Total Hold Slack)?", "id": "Jumlah Total Pelanggaran Waktu Penahanan." },
  { "en": "Apa Itu OCV (On-Chip Variation)?", "id": "Model Variasi Proses Dan Tegangan Lokal." },
  { "en": "Apa Itu Analisis CRPR (Clock Reconvergence Pessimism Removal)?", "id": "Menghilangkan Pesimisme Dalam Analisis Waktu." },
  { "en": "Apa Itu Desain Multi-Mode Multi-Sudut (MMMC)?", "id": "Menganalisis Desain Di Berbagai Kondisi Operasi." },
  { "en": "Apa Itu Pin Antena?", "id": "Gerbang Transistor Yang Rentan Efek Antena." },
  { "en": "Apa Itu Pengoptimalan Ulang Logis (Logical Re-Optimization)?", "id": "Mengubah Struktur Logika Untuk Memperbaiki Waktu." },
  { "en": "Apa Itu Keseimbangan Clock-Gating?", "id": "Mengoptimalkan Sirkuit Abilitasi Jam Untuk Daya." },
  { "en": "Apa Itu Vth Rendah Sedang Dan Tinggi?", "id": "Transistor Dengan Tegangan Ambang Yang Berbeda." },
  { "en": "Mengapa Menggunakan Sel Multi-Vth Dalam Desain?", "id": "Mengoptimalkan Trade-Off Antara Kebocoran Dan Kecepatan." },
  { "en": "Apa Itu Sel Tidur (Sleep Transistor)?", "id": "Transistor Header Atau Footer Untuk Power Gating." },
  { "en": "Apa Itu Arus Rush-Through?", "id": "Arus Puncak Saat Menghidupkan Blok." },
  { "en": "Apa Itu Perpustakaan Sel Fisik Saja?", "id": "Sel Tanpa Fungsi Logika." },
  { "en": "Apa Itu Sel Tie-High/Tie-Low?", "id": "Menyediakan Koneksi Logika 1 Atau 0." },
  { "en": "Apa Itu Sel Endcap Atau Batas?", "id": "Mengakhiri Baris Sel Standar Dengan Benar." },
  { "en": "Apa Itu Penempatan Berbasis Kepadatan?", "id": "Algoritma Penempatan Untuk Mengurangi Kemacetan." },
  { "en": "Apa Itu Peta Kemacetan Perutean (Routing Congestion Map)?", "id": "Representasi Visual Area Sulit Dirutekan." },
  { "en": "Apa Itu Perutean Global?", "id": "Tahap Awal Yang Merencanakan Jalur Kabel." },
  { "en": "Apa Itu Perutean Detail?", "id": "Tahap Akhir Yang Menetapkan Geometri Kabel." },
  { "en": "Apa Itu Via?", "id": "Koneksi Listrik Antara Lapisan Logam Berbeda." },
  { "en": "Apa Itu Aturan Jarak Spasi Minimum?", "id": "Jarak Terkecil Yang Diizinkan Antara Bentuk." },
  { "en": "Apa Itu Aturan Lebar Minimum?", "id": "Lebar Terkecil Yang Diizinkan Untuk Bentuk." },
  { "en": "Apa Itu Aturan Area Minimum?", "id": "Area Terkecil Yang Diizinkan Untuk Bentuk." },
  { "en": "Apa Itu Perataan Kepadatan Kimia-Mekanis (CMP-Aware Fill)?", "id": "Menambahkan Logam Dummy Untuk Meningkatkan Planaritas." },
  { "en": "Apa Itu Perbaikan Pasca-Rute (Post-Route Optimization)?", "id": "Optimasi Waktu Setelah Perutean Detail." },
  { "en": "Apa Itu Pengisian Via?", "id": "Menambahkan Via Redundan Setelah Perutean." },
  { "en": "Apa Itu Pelindung Jam (Clock Shielding)?", "id": "Melindungi Sinyal Jam Dari Kebisingan Crosstalk." },
  { "en": "Apa Itu Net Non-Default Rule (NDR)?", "id": "Net Dengan Aturan Jarak Spasi." },
  { "en": "Apa Itu Perbaikan DRC Incremental?", "id": "Memperbaiki Pelanggaran DRC Kecil Tanpa Perutean." },
  { "en": "Apa Itu Verifikasi Hierarkis?", "id": "Memverifikasi Desain Secara Blok Demi Blok." },
  { "en": "Apa Itu Verifikasi Datar (Flat Verification)?", "id": "Memverifikasi Seluruh Chip Sekaligus." },
  { "en": "Apa Itu Rekayasa Perubahan Urutan (ECO)?", "id": "Menerapkan Perubahan Fungsional Kecil." },
  { "en": "Apa Itu Patch Logam Saja?", "id": "ECO Yang Hanya Memodifikasi Lapisan Logam." },
  { "en": "Apa Itu Penutupan Waktu (Timing Closure)?", "id": "Proses Memenuhi Semua Kendala Waktu Desain." },
  { "en": "Apa Itu Penutupan Daya (Power Closure)?", "id": "Proses Memenuhi Semua Target Konsumsi Daya." },
  { "en": "Apa Itu Penutupan Integritas Sinyal (Signal Integrity Closure)?", "id": "Memastikan Sinyal Tidak Terdegradasi." },
  { "en": "Apa Itu Chip ID?", "id": "Sirkuit Yang Memberikan Pengenal Unik." },
  { "en": "Apa Itu Sekering Elektronik (E-Fuse)?", "id": "Sekering Sekali Program Untuk Konfigurasi Chip." },
  { "en": "Apa Itu Arsitektur Scan Kompresi?", "id": "Mengurangi Data Uji Dan Waktu Uji." },
  { "en": "Apa Itu Cakupan Toggle?", "id": "Ukuran Berapa Banyak Node Yang Beralih." },
  { "en": "Apa Itu Simulasi Gerbang Logika (Gate-Level Simulation)?", "id": "Simulasi Desain Menggunakan Deskripsi Gerbang." },
  { "en": "Apa Itu Simulasi Dengan Anotasi Penundaan?", "id": "Simulasi Gerbang Yang Mencakup Penundaan Nyata." },
  { "en": "Apa Itu Ko-Simulasi Perangkat Keras-Perangkat Lunak?", "id": "Mensimulasikan Perangkat Keras Dan Perangkat Lunak." },
  { "en": "Apa Itu Analisis Titik Akhir Statis (SEP)?", "id": "Analisis Statistik Untuk Variasi Lokal." },
  { "en": "Apa Itu Ketidakpastian Jam?", "id": "Margin Untuk Memodelkan Jitter Dan Skew." },
  { "en": "Apa Itu Penundaan On-Chip?", "id": "Penundaan Rangkaian Dalam Kondisi Manufaktur." },
  { "en": "Apa Itu Latensi Jam?", "id": "Penundaan Dari Sumber Jam Ke Register." },
  { "en": "Apa Itu Pelanggaran Max Transition?", "id": "Ketika Transisi Sinyal Terlalu Lambat." },
  { "en": "Apa Itu Pelanggaran Max Capacitance?", "id": "Ketika Beban Kapasitif Melebihi Batas." },
  { "en": "Apa Itu Sirkuit Penjaga Waktu (Watchdog Timer)?", "id": "Mereset Sistem Jika Terjadi Kesalahan." },
  { "en": "Apa Itu Efek Pengisian Muatan (Charge Sharing)?", "id": "Redistribusi Muatan Dalam Logika Dinamis." },
  { "en": "Apa Itu Penjaga Kaki (Keeper Circuit)?", "id": "Sirkuit Lemah Untuk Mempertahankan Keadaan." },
  { "en": "Apa Itu Sirkuit Domino Tanpa Kaki (Footless Domino)?", "id": "Logika Domino Yang Dievaluasi Selama Pra-Pengisian." },
  { "en": "Apa Itu Logika Adiabatik?", "id": "Teknik Pengisian Ulang Daya Untuk Mengurangi." },
  { "en": "Apa Itu Penyearah Jembatan?", "id": "Mengubah Arus Bolak-Balik Menjadi Searah." },
  { "en": "Apa Itu Regulator LDO (Low-Dropout)?", "id": "Regulator Tegangan Yang Beroperasi Efisien." },
  { "en": "Apa Itu PSRR (Power Supply Rejection Ratio)?", "id": "Kemampuan Sirkuit Menolak Kebisingan Catu Daya." },
  { "en": "Apa Itu CMR (Common-Mode Range)?", "id": "Rentang Tegangan Input Mode Umum." },
  { "en": "Apa Itu Sumber Arus Widlar?", "id": "Cermin Arus Yang Dimodifikasi Untuk Arus." },
  { "en": "Apa Itu Tahap Keluaran Kelas A?", "id": "Amplifier Di Mana Transistor Selalu Aktif." },
  { "en": "Apa Itu Tahap Keluaran Kelas B?", "id": "Setiap Transistor Aktif Selama Setengah Siklus." },
  { "en": "Apa Itu Distorsi Crossover?", "id": "Distorsi Yang Terjadi Dalam Amplifier Kelas B." },
  { "en": "Apa Itu Tahap Keluaran Kelas AB?", "id": "Kompromi Antara Kelas A Dan Kelas B." },
  { "en": "Apa Itu Sirkuit Wilson Current Mirror?", "id": "Cermin Arus Tiga Transistor Yang Ditingkatkan." },
  { "en": "Apa Itu Osilator Relaksasi?", "id": "Osilator Berdasarkan Pengisian Pengosongan Kapasitor." },
  { "en": "Apa Itu Sirkuit Peak Detector?", "id": "Menemukan Dan Menahan Nilai Puncak Sinyal." },
  { "en": "Apa Itu Filter Anti-Aliasing?", "id": "Filter Low-Pass Sebelum Proses Sampling ADC." },
  { "en": "Apa Itu Filter Rekonstruksi?", "id": "Filter Low-Pass Setelah Proses Konversi DAC." },
  { "en": "Siapa Yang Mengajukan Hukum Moore Tentang Kepadatan Transistor?", "id": "Gordon Moore Salah Satu Pendiri Intel." },
  { "en": "Apa Isi Dari Penskalaan Dennard (Dennard Scaling)?", "id": "Menjelaskan Penskalaan Daya Seiring Ukuran Transistor." },
  { "en": "Apa Itu Efek Stres STI (Shallow Trench Isolation)?", "id": "Stres Mekanis Yang Mempengaruhi Kinerja Transistor." },
  { "en": "Apa Itu Johnson Counter?", "id": "Jenis Register Geser Dengan Umpan Balik Terbalik." },
  { "en": "Apa Itu LFSR (Linear Feedback Shift Register)?", "id": "Register Geser Penghasil Urutan Angka Semu-Acak." },
  { "en": "Apa Itu Stabilisasi Chopper (Chopper Stabilization)?", "id": "Teknik Mengurangi Offset Dan Kebisingan Amplifier." },
  { "en": "Apa Itu CDS (Correlated Double Sampling)?", "id": "Teknik Mengurangi Kebisingan Dalam Sensor Gambar." },
  { "en": "Apa Keuntungan Gerbang Logam Dibanding Gerbang Poli?", "id": "Mengurangi Deplesi Gerbang Dan Resistansi Rendah." },
  { "en": "Apa Itu PCM (Phase-Change Memory)?", "id": "Memori Non-Volatil Berbasis Perubahan Fasa Material." },
  { "en": "Apa Itu Proses Sputtering Dalam Deposisi?", "id": "Mendepositkan Material Dengan Menembakkan Ion Argon." },
  { "en": "Apa Itu Proses Angkat (Lift-Off Process)?", "id": "Teknik Untuk Membuat Pola Lapisan Tipis." },
  { "en": "Apa Itu ACPI (Advanced Configuration And Power Interface)?", "id": "Standar Untuk Manajemen Daya Sistem Operasi." },
  { "en": "Apa Itu BIST Logika (Logic BIST)?", "id": "Uji Mandiri Terpasang Untuk Blok Logika." },
  { "en": "Apa Itu BIST Memori (Memory BIST)?", "id": "Uji Mandiri Terpasang Untuk Larik Memori." },
  { "en": "Apa Itu Plot Shmoo?", "id": "Plot Grafis Jendela Operasi Perangkat." },
  { "en": "Apa Itu ISI (Intersymbol Interference)?", "id": "Distorsi Sinyal Akibat Simbol Berdekatan." },
  { "en": "Apa Itu Proses Gate-First?", "id": "Proses Di Mana Gerbang Dibuat Dahulu." },
  { "en": "Apa Itu Proses Gate-Last?", "id": "Gerbang Fungsional Dibuat Setelah Proses Suhu." },
  { "en": "Apa Itu SiP (System In Package)?", "id": "Beberapa Chip Terintegrasi Dalam Satu Paket." },
  { "en": "Apa Keuntungan SiP Dibandingkan SoC?", "id": "Fleksibilitas Mengintegrasikan Teknologi Proses Berbeda." },
  { "en": "Apa Itu Efek Awan Elektron (Electron Cloud Effect)?", "id": "Fenomena Yang Mempengaruhi Akselerator Partikel." },
  { "en": "Apa Itu Silisida Titanium (TiSi2)?", "id": "Bahan Yang Digunakan Untuk Mengurangi Resistansi Kontak." },
  { "en": "Apa Itu Silisida Kobalt (CoSi2)?", "id": "Bahan Silisida Lain Dengan Sifat Berbeda." },
  { "en": "Apa Itu Pertumbuhan Dendrit?", "id": "Pertumbuhan Logam Mirip Pakis Penyebab Hubungan." },
  { "en": "Apa Itu Kelelahan Ikatan Kawat (Wire Bond Fatigue)?", "id": "Kegagalan Ikatan Kawat Akibat Siklus Termal." },
  { "en": "Apa Itu Tegangan Datar (Flat-Band Voltage)?", "id": "Tegangan Gerbang Untuk Pita Energi Datar." },
  { "en": "Apa Itu Muatan Oksida Tetap (Fixed Oxide Charge)?", "id": "Muatan Positif Di Antarmuka Silikon-Dioksida." },
  { "en": "Apa Itu Perangkap Antarmuka (Interface Traps)?", "id": "Cacat Di Antarmuka Yang Menjebak Muatan." },
  { "en": "Apa Itu Muatan Terperangkap Oksida (Oxide Trapped Charge)?", "id": "Muatan Yang Terjebak Di Dalam Oksida." },
  { "en": "Apa Itu Muatan Ionik Bergerak (Mobile Ionic Charge)?", "id": "Kontaminasi Ionik Seperti Natrium Dalam Oksida." },
  { "en": "Apa Itu Pengukuran Kapasitansi-Tegangan (C-V)?", "id": "Teknik Karakterisasi Untuk Perangkat MOS." },
  { "en": "Apa Itu Efek Terowongan Fowler-Nordheim?", "id": "Mekanisme Injeksi Pembawa Melalui Penghalang." },
  { "en": "Apa Itu Efek Terowongan Langsung?", "id": "Mekanisme Kebocoran Dominan Di Oksida Tipis." },
  { "en": "Apa Itu Resistansi Kontak?", "id": "Resistansi Di Antarmuka Antara Dua Bahan." },
  { "en": "Apa Itu Metode Transfer Length (TLM)?", "id": "Metode Untuk Mengukur Resistivitas Kontak." },
  { "en": "Apa Itu Hamburan Fonon?", "id": "Hamburan Pembawa Muatan Oleh Getaran Kisi." },
  { "en": "Apa Itu Hamburan Pengotor Terionisasi?", "id": "Hamburan Pembawa Muatan Oleh Ion Dopant." },
  { "en": "Apa Itu Aturan Matthiessen?", "id": "Menyatakan Laju Hamburan Total Adalah Jumlahnya." },
  { "en": "Apa Itu Hukum Wiedemann-Franz?", "id": "Menghubungkan Konduktivitas Listrik Dan Termal Logam." },
  { "en": "Apa Itu Sirkuit Terintegrasi Fotonik (PIC)?", "id": "Chip Yang Memproses Sinyal Menggunakan Foton." },
  { "en": "Apa Itu Saklar Mikro-Opto-Elektro-Mekanis (MOEMS)?", "id": "MEMS Yang Berinteraksi Dengan Cahaya." },
  { "en": "Apa Itu Resonator Cincin Mikro?", "id": "Struktur Gelombang Optik Untuk Pemfilteran Cahaya." },
  { "en": "Apa Itu Kisi Bragg?", "id": "Struktur Periodik Yang Memantulkan Panjang Gelombang." },
  { "en": "Apa Itu Komputasi Neuromorfik?", "id": "Desain Sirkuit Yang Terinspirasi Oleh Otak." },
  { "en": "Apa Itu Jaringan Saraf Spiking (SNN)?", "id": "Model Jaringan Saraf Generasi Ketiga." },
  { "en": "Apa Itu Perangkat Fotonik Kuantum?", "id": "Perangkat Yang Memanfaatkan Keadaan Kuantum Cahaya." },
  { "en": "Apa Itu Qubit Spin Silikon?", "id": "Bit Kuantum Berbasis Spin Elektron." },
  { "en": "Apa Itu Teknologi Proses BCD (Bipolar-CMOS-DMOS)?", "id": "Mengintegrasikan Tiga Jenis Perangkat." },
  { "en": "Di Mana Teknologi BCD Biasanya Digunakan?", "id": "Dalam IC Manajemen Daya Dan Otomotif." },
  { "en": "Apa Itu Sel Memori Thyristor-RAM (T-RAM)?", "id": "Jenis Memori Volatil Dengan Kepadatan Tinggi." },
  { "en": "Apa Itu Zero-Capacitor RAM (Z-RAM)?", "id": "Memori Berbasis Efek Badan Mengambang SOI." },
  { "en": "Apa Itu Model Penundaan Kawat N-Pole?", "id": "Model Yang Lebih Akurat Untuk Penundaan." },
  { "en": "Apa Itu Penundaan Crosstalk Tipe A B C?", "id": "Klasifikasi Efek Penundaan Akibat Crosstalk." },
  { "en": "Apa Itu Analisis Kekebalan Kebisingan Statis (SNM)?", "id": "Ukuran Ketahanan Sirkuit Terhadap Kebisingan." },
  { "en": "Apa Itu Efek Stack Pada Arus Bocor?", "id": "Mengurangi Kebocoran Dengan Menumpuk Transistor." },
  { "en": "Apa Itu Pin Clamp Dioda?", "id": "Dioda Yang Melindungi Pin Dari Tegangan." },
  { "en": "Apa Itu Power-Down Sequence?", "id": "Urutan Yang Benar Untuk Mematikan." },
  { "en": "Apa Itu Power-Up Sequence?", "id": "Urutan Yang Benar Untuk Menghidupkan." },
  { "en": "Apa Itu Penyangga Dengan Histeresis (Schmitt Trigger)?", "id": "Memiliki Ambang Batas Berbeda." },
  { "en": "Apa Itu Osilator Terkendali Digital (DCO)?", "id": "Osilator Yang Frekuensinya Diatur Secara Digital." },
  { "en": "Apa Itu Pengonversi Waktu-Ke-Digital (TDC)?", "id": "Mengukur Interval Waktu Dan Menghasilkan Kode." },
  { "en": "Apa Itu Sinyal Diferensial Arus-Mode (CML)?", "id": "Logika Kecepatan Tinggi Dengan Ayunan Tegangan." },
  { "en": "Apa Itu Penggerak Pre-Emphasis?", "id": "Meningkatkan Komponen Frekuensi Tinggi Sinyal." },
  { "en": "Apa Itu Ekualisasi Umpan Balik Keputusan (DFE)?", "id": "Teknik Penerima Untuk Mengurangi ISI." },
  { "en": "Apa Itu Linearitas Penguat Daya?", "id": "Kemampuan Untuk Menguatkan Sinyal Tanpa Distorsi." },
  { "en": "Apa Itu Titik Kompresi 1-DB?", "id": "Titik Di Mana Penguatan Turun 1." },
  { "en": "Apa Itu Titik Intersep Orde Ketiga (IIP3)?", "id": "Ukuran Teoretis Linearitas Penguat." },
  { "en": "Apa Itu Distorsi Intermodulasi?", "id": "Produk Frekuensi Yang Tidak Diinginkan." },
  { "en": "Apa Itu Kebisingan Popcorn Atau Burst?", "id": "Transisi Acak Tiba-Tiba Antara Level Tegangan." },
  { "en": "Apa Itu Kalibrasi Latar Belakang?", "id": "Kalibrasi Yang Terjadi Selama Operasi Normal." },
  { "en": "Apa Itu Kalibrasi Latar Depan?", "id": "Kalibrasi Yang Membutuhkan Penghentian Operasi Normal." },
  { "en": "Apa Itu Kesalahan Penguatan (Gain Error) ADC?", "id": "Deviasi Kemiringan Kurva Transfer." },
  { "en": "Apa Itu Kesalahan Offset (Offset Error) ADC?", "id": "Deviasi Titik Nol Kurva Transfer." },
  { "en": "Apa Itu SFDR (Spurious-Free Dynamic Range)?", "id": "Rentang Antara Sinyal Dan Komponen Palsu." },
  { "en": "Apa Itu THD (Total Harmonic Distortion)?", "id": "Ukuran Distorsi Harmonik Dalam Sinyal." },
  { "en": "Apa Itu SINAD (Signal-To-Noise And Distortion Ratio)?", "id": "Rasio Daya Sinyal Terhadap Semua Kebisingan." },
  { "en": "Apa Itu ENOB (Effective Number Of Bits)?", "id": "Ukuran Kinerja Dinamis ADC." },
  { "en": "Apa Itu Regulator Switching (Buck-Boost Converter)?", "id": "Pengonversi DC-DC Yang Menaikkan Menurunkan Tegangan." },
  { "en": "Apa Itu Sirkuit Bandgap Brokaw?", "id": "Implementasi Populer Dari Referensi Celah Pita." },
  { "en": "Apa Itu Amplifier Operasional Terlipat Cascode?", "id": "Arsitektur OP-AMP Dengan Rentang Output Luas." },
  { "en": "Apa Itu Amplifier Operasional Teleskopik?", "id": "Arsitektur OP-AMP Kecepatan Tinggi Penguatan Tinggi." },
  { "en": "Apa Itu Umpan Balik Mode-Umum (CMDFB)?", "id": "Sirkuit Untuk Menetapkan Titik Operasi." },
  { "en": "Apa Itu Pengganda Gilbert?", "id": "Dasar Dari Sebagian Besar Mixer RF." },
  { "en": "Apa Itu Amplifier Terdistribusi?", "id": "Teknik Untuk Mencapai Bandwidth Ultra-Lebar." },
  { "en": "Apa Itu Perangkat Efek Hall?", "id": "Sensor Yang Mendeteksi Medan Magnet." },
  { "en": "Apa Itu Sensor Piezoresistif?", "id": "Sensor Yang Resistansinya Berubah Dengan Regangan." },
  { "en": "Apa Itu Pemodelan Perangkat Kompak?", "id": "Membuat Model SPICE Untuk Transistor." },
  { "en": "Apa Itu Penuaan Sadar-Sirkuit (Circuit-Aware Aging)?", "id": "Memodelkan Penuaan Berdasarkan Aktivitas Sirkuit." },
  { "en": "Apa Itu Verifikasi Sadar-Daya (Power-Aware Verification)?", "id": "Memverifikasi Fungsi Dalam Konteks Daya." },
  { "en": "Apa Itu Analisis Monte Carlo Transien?", "id": "Menganalisis Variasi Kinerja Waktu Sirkuit." },
  { "en": "Apa Itu Desain Berpusat Pada Yield?", "id": "Mengoptimalkan Desain Untuk Yield Maksimum." },
  { "en": "Apa Itu Ekstraksi Tata Letak Sadar-Perangkat?", "id": "Ekstraksi Yang Memperhitungkan Efek Tata Letak." },
  { "en": "Apa Itu Sistem Operasi Real-Time (RTOS)?", "id": "Sistem Operasi Untuk Aplikasi Waktu Nyata." },
  { "en": "Apa Itu Antarmuka Fisik (PHY)?", "id": "Lapisan Fisik Dari Protokol Komunikasi." },
  { "en": "Apa Itu SerDes (Serializer/Deserializer)?", "id": "Mengonversi Data Paralel Ke Serial." },



        ];

        let questions = [];

        rawVocabularyList.sort((a, b) => {
            const enA = a.en.toLowerCase();
            const enB = b.en.toLowerCase();
            if (enA < enB) return -1;
            if (enA > enB) return 1;
            return 0;
        });

        function generateQuestions() {
            const allIndonesianTranslations = rawVocabularyList.map(item => item.id);
            questions = [];
            rawVocabularyList.forEach(vocabItem => {
                const correctAnswer = vocabItem.id;
                const distractors = [];
                let attempts = 0;
                while (distractors.length < 3 && attempts < allIndonesianTranslations.length * 2) {
                    const randomIndex = Math.floor(Math.random() * allIndonesianTranslations.length);
                    const potentialDistractor = allIndonesianTranslations[randomIndex];
                    if (potentialDistractor !== correctAnswer && !distractors.includes(potentialDistractor)) {
                        distractors.push(potentialDistractor);
                    }
                    attempts++;
                }
                while (distractors.length < 3) {
                    const fallbackOptions = ["opsi lain A", "opsi lain B", "opsi lain C", "opsi lain D", "opsi lain E", "opsi lain F"];
                    let fallbackIndex = 0;
                    let safetyNet = 0;
                    while(distractors.length < 3 && safetyNet < fallbackOptions.length * 3) {
                        const fbOption = fallbackOptions[fallbackIndex % fallbackOptions.length] + `_${distractors.length}${Math.floor(Math.random()*100)}`;
                        if (fbOption !== correctAnswer && !distractors.includes(fbOption)) {
                             distractors.push(fbOption);
                        }
                        fallbackIndex++;
                        safetyNet++;
                    }
                     if(distractors.length < 3) {
                        for(let i=0; i < (3-distractors.length); i++){
                            distractors.push("pilihan default " + (i+1+distractors.length) + Math.random().toString(36).substring(7));
                        }
                     }
                }
                const answerOptions = [
                    { text: correctAnswer, correct: true },
                    { text: distractors[0], correct: false },
                    { text: distractors[1], correct: false },
                    { text: distractors[2], correct: false }
                ];
                questions.push({
                    question: vocabItem.en,
                    answers: answerOptions
                });
            });
        }

        generateQuestions();

        function saveProgress() {
            if (!questionContainerElement.classList.contains('hide') && orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                 const progress = {
                    currentQuestionIndex: currentQuestionIndex,
                    score: score,
                    orderedQuestions: orderedQuestions
                };
                localStorage.setItem('quizProgress', JSON.stringify(progress));
            }
        }

        function loadProgress() {
            const savedProgress = localStorage.getItem('quizProgress');
            if (savedProgress) {
                try {
                    const progressData = JSON.parse(savedProgress);
                    if (progressData && typeof progressData.currentQuestionIndex === 'number' &&
                        typeof progressData.score === 'number' && Array.isArray(progressData.orderedQuestions) &&
                        progressData.orderedQuestions.length > 0 &&
                        progressData.currentQuestionIndex < progressData.orderedQuestions.length &&
                        progressData.orderedQuestions.length === questions.length) { // Validasi tambahan: jumlah soal harus sama
                        return progressData;
                    } else {
                        clearProgress();
                        return null;
                    }
                } catch (e) {
                    console.error("Error parsing saved progress:", e);
                    clearProgress();
                    return null;
                }
            }
            return null;
        }

        function clearProgress() {
            localStorage.removeItem('quizProgress');
        }

        prev50Button.addEventListener('click', () => navigateQuestions(-JUMP_AMOUNT));
        prevQuestionButton.addEventListener('click', () => navigateQuestions(-1)); // Event listener untuk tombol baru
        next50Button.addEventListener('click', () => navigateQuestions(JUMP_AMOUNT));

        function navigateQuestions(amount) {
            clearTimeout(questionTimeout);
            if (!orderedQuestions || orderedQuestions.length === 0) return;

            let newIndex = currentQuestionIndex + amount;
            if (newIndex < 0) newIndex = 0;
            else if (newIndex >= orderedQuestions.length) newIndex = orderedQuestions.length - 1;

            if (newIndex !== currentQuestionIndex) {
                currentQuestionIndex = newIndex;
                setNextQuestion();
            } else {
                updateSkipButtonStates();
            }
        }

        function updateSkipButtonStates() {
            if (!orderedQuestions || orderedQuestions.length === 0 || questionContainerElement.classList.contains('hide')) {
                skipNavigationControls.classList.add('hide');
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Nonaktifkan tombol baru
                if(next50Button) next50Button.disabled = true;
                return;
            }
            skipNavigationControls.classList.remove('hide');
            const isFirstQuestion = currentQuestionIndex === 0;
            const isLastQuestion = currentQuestionIndex === (orderedQuestions.length - 1);

            if(prev50Button) prev50Button.disabled = isFirstQuestion;
            if(prevQuestionButton) prevQuestionButton.disabled = isFirstQuestion; // Atur status disabled tombol baru
            if(next50Button) next50Button.disabled = isLastQuestion;

            if (orderedQuestions.length <= 1) {
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Atur status disabled tombol baru
                if(next50Button) next50Button.disabled = true;
            }
        }


        window.addEventListener('load', () => {
            const savedData = loadProgress();
            startButton.innerText = 'Mulai';
            completionMessageElement.classList.add('hide');
            if (savedData) {
                continueButton.classList.remove('hide');
            } else {
                continueButton.classList.add('hide');
            }
            if (questionContainerElement.classList.contains('hide')) {
                initialControls.classList.remove('hide');
                skipNavigationControls.classList.add('hide');
            } else {
                 initialControls.classList.add('hide');
                 // Mungkin juga perlu updateSkipButtonStates() di sini jika kuis dilanjutkan
                 // dan langsung menampilkan soal.
            }
        });

        startButton.addEventListener('click', () => startGame(false));
        continueButton.addEventListener('click', () => startGame(true));

        function startGame(isContinuing = false) {
            clearTimeout(questionTimeout);
            completionMessageElement.classList.add('hide');
            if (!isContinuing) {
                startButton.innerText = 'Mulai';
            }
            initialControls.classList.add('hide');
            questionContainerElement.classList.remove('hide');
            questionCounterElement.classList.remove('hide');

            const savedData = loadProgress();
            if (isContinuing && savedData && savedData.orderedQuestions && savedData.orderedQuestions.length === questions.length) {
                orderedQuestions = savedData.orderedQuestions;
                currentQuestionIndex = savedData.currentQuestionIndex;
                score = savedData.score;
            } else {
                clearProgress();
                orderedQuestions = [...questions];
                currentQuestionIndex = 0;
                score = 0;
            }

            if (!orderedQuestions || orderedQuestions.length === 0) {
                showResults();
                completionMessageElement.innerText = "Tidak ada soal untuk ditampilkan.";
                completionMessageElement.style.color = "#dc3545";
                completionMessageElement.classList.remove('hide');
                startButton.innerText = 'Mulai';
                return;
            }
            setNextQuestion();
        }

        function setNextQuestion() {
            resetState();
            if (orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                questionCounterElement.innerText = `${currentQuestionIndex + 1} / ${orderedQuestions.length}`;
                showQuestion(orderedQuestions[currentQuestionIndex]);
                saveProgress();
                if (document.activeElement && typeof document.activeElement.blur === 'function') {
                    document.activeElement.blur();
                }
            } else {
                showResults();
            }
            updateSkipButtonStates(); // Panggil di sini untuk memastikan state tombol selalu update
        }

        function showQuestion(questionData) {
            questionElement.innerText = questionData.question;
            answerButtonsElement.innerHTML = '';
            const shuffledAnswers = [...questionData.answers].sort(() => Math.random() - 0.5);
            shuffledAnswers.forEach(answer => {
                const button = document.createElement('button');
                button.innerText = answer.text;
                button.classList.add('btn');
                if (answer.correct) {
                    button.dataset.correct = answer.correct;
                }
                button.addEventListener('click', selectAnswer);
                answerButtonsElement.appendChild(button);
            });
        }

        function resetState() {
            clearTimeout(questionTimeout);
            while (answerButtonsElement.firstChild) {
                answerButtonsElement.removeChild(answerButtonsElement.firstChild);
            }
        }

        function selectAnswer(e) {
            const selectedButton = e.target;
            const correct = selectedButton.dataset.correct === 'true';
            if (correct) { score++; }
            Array.from(answerButtonsElement.children).forEach(button => {
                setStatusClass(button, button.dataset.correct === 'true');
                button.disabled = true;
            });
            saveProgress();
            questionTimeout = setTimeout(() => {
                if (orderedQuestions && currentQuestionIndex < orderedQuestions.length -1) {
                    currentQuestionIndex++;
                    setNextQuestion();
                } else if (orderedQuestions && currentQuestionIndex === orderedQuestions.length -1) {
                    showResults();
                }
            }, 7000);
        }

        function setStatusClass(element, correct) {
            clearStatusClass(element);
            if (correct) { element.classList.add('correct'); }
            else { element.classList.add('wrong'); }
        }

        function clearStatusClass(element) {
            element.classList.remove('correct');
            element.classList.remove('wrong');
        }

        function showResults() {
            clearTimeout(questionTimeout);
            questionContainerElement.classList.add('hide');
            questionCounterElement.classList.add('hide');
            skipNavigationControls.classList.add('hide');
            clearProgress();
            completionMessageElement.innerText = "Selamat Kuis Sudah Selesai 🎉";
            completionMessageElement.style.color = "#28a745";
            completionMessageElement.classList.remove('hide');
            startButton.innerText = 'Ulangi Kuis';
            initialControls.classList.remove('hide');
            continueButton.classList.add('hide');
        }
    </script>
</body>
</html>
