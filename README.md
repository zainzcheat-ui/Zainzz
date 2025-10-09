<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>REZZ XITERZ WEBSITE</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            text-transform: uppercase;
        }

        body {
            font-family: 'Poppins', 'Arial', sans-serif;
            background: linear-gradient(135deg, #0a0a0a 0%, #1a1a2e 50%, #16213e 100%);
            color: #ffffff;
            min-height: 100vh;
            overflow-x: hidden;
            position: relative;
        }

        /* Network particles background */
        #canvas {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 1;
            pointer-events: none;
        }

        /* Main container */
        .container {
            position: relative;
            z-index: 10;
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }

        /* Header */
        .header {
            text-align: center;
            margin-bottom: 50px;
            padding: 40px 20px;
            background: linear-gradient(135deg, rgba(139, 92, 246, 0.1), rgba(168, 85, 247, 0.1));
            border-radius: 20px;
            backdrop-filter: blur(10px);
            border: 2px solid rgba(139, 92, 246, 0.3);
            box-shadow: 0 20px 40px rgba(139, 92, 246, 0.3);
            animation: glow 2s ease-in-out infinite alternate;
            position: relative;
            overflow: hidden;
        }

        .header::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: linear-gradient(45deg, transparent, rgba(255, 255, 255, 0.05), transparent);
            transform: rotate(45deg);
            animation: shine 5s infinite linear;
            z-index: -1;
        }

        @keyframes shine {
            0% { transform: translateX(-100%) rotate(45deg); }
            100% { transform: translateX(100%) rotate(45deg); }
        }

        @keyframes glow {
            from { box-shadow: 0 20px 40px rgba(139, 92, 246, 0.3); }
            to { box-shadow: 0 20px 60px rgba(139, 92, 246, 0.6); }
        }

        .logo-container {
            display: flex;
            justify-content: center;
            margin-bottom: 20px;
        }

        .logo {
            height: 150px; /* Diperbesar dari 120px */
            width: auto;
            border-radius: 50%;
            box-shadow: 0 0 30px rgba(139, 92, 246, 0.7);
            animation: pulse 2s infinite ease-in-out;
            border: 3px solid #8b5cf6;
        }

        .logo-small {
            height: 120px; /* Diperbesar dari 80px */
            width: auto;
            border-radius: 50%;
            box-shadow: 0 0 20px rgba(139, 92, 246, 0.7);
            border: 2px solid #8b5cf6;
            margin-bottom: 20px; /* Ditambah untuk memberi lebih banyak ruang */
        }

        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.05); }
        }

        .title {
            font-size: 3.5rem;
            font-weight: bold;
            background: linear-gradient(45deg, #8b5cf6, #a855f7, #c084fc, #e879f9, #ffffff);
            background-size: 400% 400%;
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            animation: gradient 3s ease infinite;
            text-shadow: 0 0 30px rgba(139, 92, 246, 0.7);
            margin-bottom: 10px;
            letter-spacing: 3px;
        }

        .subtitle {
            font-size: 1.2rem;
            color: #c084fc;
            margin-bottom: 20px;
            text-shadow: 0 0 10px rgba(139, 92, 246, 0.5);
        }

        @keyframes gradient {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }

        /* Navigation buttons */
        .nav-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
            margin-bottom: 50px;
        }

        .nav-btn {
            padding: 20px 30px;
            background: linear-gradient(135deg, rgba(139, 92, 246, 0.2), rgba(168, 85, 247, 0.2));
            border: 2px solid rgba(139, 92, 246, 0.5);
            border-radius: 15px;
            color: #ffffff;
            text-decoration: none;
            font-size: 1.2rem;
            font-weight: bold;
            text-align: center;
            transition: all 0.3s ease;
            backdrop-filter: blur(10px);
            position: relative;
            overflow: hidden;
            letter-spacing: 1px;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
        }

        .nav-btn::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.2), transparent);
            transition: left 0.5s;
        }

        .nav-btn:hover::before {
            left: 100%;
        }

        .nav-btn:hover {
            transform: translateY(-5px) scale(1.05);
            background: linear-gradient(135deg, rgba(139, 92, 246, 0.4), rgba(168, 85, 247, 0.4));
            box-shadow: 0 15px 35px rgba(139, 92, 246, 0.4);
            border-color: #8b5cf6;
        }

        /* Page content */
        .page {
            display: none;
            animation: fadeIn 0.5s ease-in-out;
        }

        .page.active {
            display: block;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Channel grid */
        .channel-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            margin-top: 30px;
        }

        .channel-btn {
            padding: 15px 20px;
            background: linear-gradient(135deg, rgba(139, 92, 246, 0.15), rgba(168, 85, 247, 0.15));
            border: 2px solid rgba(139, 92, 246, 0.4);
            border-radius: 12px;
            color: #ffffff;
            text-decoration: none;
            font-size: 1.1rem;
            font-weight: bold;
            text-align: center;
            transition: all 0.3s ease;
            backdrop-filter: blur(5px);
            position: relative;
            overflow: hidden;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2);
        }

        .channel-btn:hover {
            transform: translateY(-3px);
            background: linear-gradient(135deg, rgba(139, 92, 246, 0.3), rgba(168, 85, 247, 0.3));
            box-shadow: 0 10px 25px rgba(139, 92, 246, 0.3);
        }

        /* Text content */
        .text-content {
            background: linear-gradient(135deg, rgba(139, 92, 246, 0.1), rgba(168, 85, 247, 0.1));
            border-radius: 15px;
            padding: 30px;
            margin: 30px 0;
            border: 2px solid rgba(139, 92, 246, 0.3);
            backdrop-filter: blur(10px);
            line-height: 1.6;
            font-size: 1.1rem;
            letter-spacing: 0.5px;
            position: relative;
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.2);
        }

        .text-content::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 3px;
            background: linear-gradient(90deg, #8b5cf6, #a855f7, #c084fc);
            border-radius: 3px;
        }

        /* Price list */
        .price-list {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 20px;
            margin: 30px 0;
        }

        .price-item {
            background: linear-gradient(135deg, rgba(139, 92, 246, 0.2), rgba(168, 85, 247, 0.2));
            border: 2px solid rgba(139, 92, 246, 0.4);
            border-radius: 15px;
            padding: 25px;
            text-align: center;
            transition: all 0.3s ease;
            backdrop-filter: blur(10px);
            position: relative;
            overflow: hidden;
            box-shadow: 0 8px 15px rgba(0, 0, 0, 0.2);
        }

        .price-item::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 3px;
            background: linear-gradient(90deg, #8b5cf6, #a855f7, #c084fc);
        }

        .price-item:hover {
            transform: translateY(-5px) scale(1.02);
            background: linear-gradient(135deg, rgba(139, 92, 246, 0.3), rgba(168, 85, 247, 0.3));
            box-shadow: 0 15px 35px rgba(139, 92, 246, 0.4);
        }

        .price-name {
            font-size: 1.3rem;
            font-weight: bold;
            margin-bottom: 10px;
            color: #c084fc;
        }

        .price-amount {
            font-size: 1.5rem;
            font-weight: bold;
            color: #ffffff;
            background: linear-gradient(45deg, #8b5cf6, #a855f7);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        /* WhatsApp button */
        .wa-btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            padding: 15px 30px;
            background: linear-gradient(135deg, #25d366, #128c7e);
            border: none;
            border-radius: 50px;
            color: #ffffff;
            text-decoration: none;
            font-size: 1.2rem;
            font-weight: bold;
            margin: 20px auto;
            transition: all 0.3s ease;
            box-shadow: 0 10px 25px rgba(37, 211, 102, 0.3);
            text-align: center;
            letter-spacing: 1px;
        }

        .wa-btn:hover {
            transform: translateY(-3px) scale(1.05);
            box-shadow: 0 15px 35px rgba(37, 211, 102, 0.5);
            background: linear-gradient(135deg, #128c7e, #075e54);
        }

        /* Back button */
        .back-btn {
            position: fixed;
            top: 20px;
            left: 20px;
            padding: 10px 20px;
            background: linear-gradient(135deg, rgba(139, 92, 246, 0.3), rgba(168, 85, 247, 0.3));
            border: 2px solid rgba(139, 92, 246, 0.5);
            border-radius: 25px;
            color: #ffffff;
            text-decoration: none;
            font-weight: bold;
            transition: all 0.3s ease;
            backdrop-filter: blur(10px);
            z-index: 1000;
            display: flex;
            align-items: center;
            gap: 8px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
        }

        .back-btn:hover {
            transform: scale(1.1);
            background: linear-gradient(135deg, rgba(139, 92, 246, 0.5), rgba(168, 85, 247, 0.5));
            box-shadow: 0 10px 25px rgba(139, 92, 246, 0.4);
        }

        /* Footer */
        .footer {
            text-align: center;
            margin-top: 50px;
            padding: 20px;
            color: #c084fc;
            font-size: 0.9rem;
            border-top: 1px solid rgba(139, 92, 246, 0.3);
        }

        /* Responsive */
        @media (max-width: 768px) {
            .title {
                font-size: 2.5rem;
            }
            
            .logo {
                height: 120px; /* Diperkecil sedikit untuk mobile */
            }
            
            .logo-small {
                height: 100px; /* Diperkecil sedikit untuk mobile */
            }
            
            .nav-grid {
                grid-template-columns: 1fr;
            }
            
            .channel-grid {
                grid-template-columns: 1fr;
            }
            
            .price-list {
                grid-template-columns: 1fr;
            }
            
            .back-btn {
                top: 10px;
                left: 10px;
                padding: 8px 15px;
                font-size: 0.9rem;
            }
        }
    </style>
</head>
<body>
    <!-- Network particles canvas -->
    <canvas id="canvas"></canvas>

    <!-- Back button -->
    <a href="#" class="back-btn" id="backBtn" style="display: none;" onclick="showHome()">
        <i class="fas fa-arrow-left"></i> KEMBALI
    </a>

    <div class="container">
        <!-- Home page -->
        <div id="home" class="page active">
            <div class="header">
                <div class="logo-container">
                    <img src="https://i.postimg.cc/nr4bkjdz/file-00000000225861f6ba05455107829e39.png" alt="ZAINZZ XITERZ Logo" class="logo">
                </div>
                <h1 class="title">ZAINZZ XITERZ</h1>
                <p class="subtitle">ALL MEDIA SOSIAL ZAINZZ</p>
            </div>

            <div class="nav-grid">
                <a href="#" class="nav-btn" onclick="showChannels()">
                    <i class="fab fa-whatsapp"></i> ALL SALURAN ZAINZZ TULALIT
                </a>
                <a href="#" class="nav-btn" onclick="showVipFree()">
                    <i class="fas fa-crown"></i> CARA DAPETIN FILE VIP FREE
                </a>
                <a href="#" class="nav-btn" onclick="showBuyFiles()">
                    <i class="fas fa-shopping-cart"></i> BUY FILES FF NO ROT
                </a>
                <a href="#" class="nav-btn" onclick="showCaraPasang()">
                    <i class="fas fa-wrench"></i> CARA PASANG FILES FF
                </a>
                <a href="#" class="nav-btn" onclick="showCaraHapus()">
                    <i class="fas fa-trash-alt"></i> CARA HAPUS FILES FF
                </a>
                <a href="https://www.tiktok.com/@zainzz444nowak?_t=ZS-90P7O4e8coX&_r=1"
                class="nav-btn" target="_blank">
                    <i class="fab fa-tiktok"></i> TIKTOK ZAINZZ XITERZ
                </a>
                <a href="" class="nav-btn" target="_blank">
                    <i class="fab fa-youtube"></i> YOUTUBE ZAINZZ XITERZ
                </a>
                <a href="https://www.mediafire.com/file/cteopx3vnte7ssd/PANEL_DARK_AURA_LEAKED_BY_ZAINZZ.apk/file" class="nav-btn" target="_blank">
                    <i class="fas fa-download"></i> APK ZAINZZ XITERZ
                </a>
            </div>
        </div>

        <!-- Channels page -->
        <div id="channels" class="page">
            <div class="header">
                <div class="logo-container">
                    <img src="https://i.postimg.cc/nr4bkjdz/file-00000000225861f6ba05455107829e39.png" alt="ZAINZZ XITERZ Logo" class="logo-small">
                </div>
                <h1 class="title">ZAINZZ XITERZ</h1>
                <p class="subtitle">JOIN SALURAN AGAR DAPETIN UPDATE FILE FREE</p>
            </div>

            <div class="channel-grid">
                <a href="https://whatsapp.com/channel/0029Vb9xsrL2v1IzlP4N8B1d" class="channel-btn" target="_blank">
                    <i class="fab fa-whatsapp"></i> SALURAN ZAINZZ XITERZ 1
                </a>
                <a href="https://whatsapp.com/channel/0029Vb9xsrL2v1IzlP4N8B1d" class="channel-btn" target="_blank">
                    <i class="fab fa-whatsapp"></i> SALURAN ZAINZ XITERZ 2
                </a>
                <a href="https://whatsapp.com/channel/0029Vb9xsrL2v1IzlP4N8B1d" class="channel-btn" target="_blank">
                    <i class="fab fa-whatsapp"></i> SALURAN REZZ XITERZ 3
                </a>
                <a href="https://whatsapp.com/channel/0029Vb9xsrL2v1IzlP4N8B1d" class="channel-btn" target="_blank">
                    <i class="fab fa-whatsapp"></i> SALURAN ZAINZZ XITERZ 4
                </a>
                    <i class="fab fa-whatsapp"></i> SALURAN ZAINZZ XITERZ 5
                </a>
                <a href="https://whatsapp.com/channel/0029Vb9xsrL2v1IzlP4N8B1d" class="channel-btn" target="_blank">
                    <i class="fab fa-whatsapp"></i> SALURAN ZAINZZ XITERZ 6
                </a>
                <a href="https://whatsapp.com/channel/0029Vb9xsrL2v1IzlP4N8B1d" class="channel-btn" target="_blank">
                    <i class="fab fa-whatsapp"></i> SALURAN ZAINZ
                   XITERZ 7
                </a>
                <a href="https://whatsapp.com/channel/0029Vb9xsrL2v1IzlP4N8B1d" class="channel-btn" target="_blank">
                    <i class="fab fa-whatsapp"></i> SALURAN ZAINZ XITERZ 8
                </a>
                <a href="https://whatsapp.com/channel/0029Vb9xsrL2v1IzlP4N8B1d" class="channel-btn" target="_blank">
                    <i class="fab fa-whatsapp"></i> SALURAN ZAINZ XITERZ 9
                </a>
                <a href="https://whatsapp.com/channel/0029Vb9xsrL2v1IzlP4N8B1d" class="channel-btn" target="_blank">
                    <i class="fab fa-whatsapp"></i> SALURAN ZAINZ XITERZ 10
                </a>
                <a href="https://whatsapp.com/channel/0029Vb9xsrL2v1IzlP4N8B1d" class="channel-btn" target="_blank">
                    <i class="fab fa-whatsapp"></i> SALURAN ZAINZ XITERZ 11
                </a>
                <a href="https://whatsapp.com/channel/0029VbAzsrd3QxRtD5F7wZ2p" class="channel-btn" target="_blank">
                    <i class="fab fa-whatsapp"></i> SALURAN REZZ XITERZ 12
                </a>
                <a href= class="channel-btn" target="_blank">
                    <i class="fab fa-whatsapp"></i> SALURAN ZAINZZ XITERZ 13
                </a>
            </div>
        </div>

        <!-- VIP Free page -->
        <div id="vipfree" class="page">
            <div class="header">
                <div class="logo-container">
                    <img src="https://i.postimg.cc/nr4bkjdz/file-00000000225861f6ba05455107829e39.png" alt="ZAINZZ Logo" class="logo-small">
                </div>
                <h1 class="title">ZAINZZ XITERZ</h1>
                <p class="subtitle">IKUTI LANGKAH LANGKAH BERIKUT UNTUK MENDAPATKAN FILE VIP SECARA FREE/LEGAL</p>
            </div>

            <div class="text-content">
                <p><strong>CARANYA GIMANA TUH BANG?</strong> CARANYA GAMPANG BANGET!</p>
                <ol>
                    <li>KALIAN WAJIB PUNYA APK TIKTOK (KALO GAK PUNYA BISA INSTAL DULU)</li>
                    <li>BUKA TIKTOK DAN BUAT/BUKA AKUN</li>
                    <li>DI PENCARIAN, KETIK: "AIMLOCK NEW UP 2025" ATAU "AIMLOCK BRUTAL FREE 2025"</li>
                    <li>CARI VIDEO TENTANG FILE (MISAL: KE BADAN HS/AIMLOCK, DLL)</li>
                    <li>PILIH VIDEO YANG BARU DIUPLOAD (BEBERAPA JAM YANG LALU)</li>
                    <li>BUKA KOMENTARNYA DAN BALAS KOMENTAR DENGAN MENYEBUT SALURAN REZZ XITERZ</li>
                    <li>BALESIN + KOMEN DI VIDEO TERSEBUT SAMPAI 65X</li>
                    <li>SETELAH SELESAI, SCREENSHOOT BUKTINYA DAN HUBUNGI ADMIN</li>
                </ol>
                <p><strong>CATATAN:</strong> WAJIB VIDEO BARU UPLOAD BERJAM-JAM YANG LALU, JANGAN VIDEO ORANG LUAR HARUS TIKTOK INDONESIA.</p>
            </div>

            <div style="text-align: center;">
                <a href="https://wa.me/6289677490983" class="wa-btn" target="_blank">
                    <i class="fab fa-whatsapp"></i> HUBUNGI 
