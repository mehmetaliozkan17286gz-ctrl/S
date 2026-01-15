<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Fitness Cloud Portal</title>
    <!-- Tailwind CSS for modern UI -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Firebase SDKs -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, collection, addDoc, onSnapshot, query, orderBy, serverTimestamp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // Global Değişkenler (Ortam tarafından sağlanır)
        const firebaseConfig = JSON.parse(__firebase_config);
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'fitness-app-123';
        
        // Firebase Başlatma
        const app = initializeApp(firebaseConfig);
        const auth = getAuth(app);
        const db = getFirestore(app);

        // State Yönetimi
        let currentUser = null;

        // Sayfa Elementleri
        const loginPage = document.getElementById('login-page');
        const dashboardPage = document.getElementById('dashboard-page');
        const adminPage = document.getElementById('admin-page');
        const logList = document.getElementById('log-list');
        const alertBox = document.getElementById('alert-box');

        // Sayfa Değiştirme Fonksiyonu
        window.showPage = (pageId) => {
            [loginPage, dashboardPage, adminPage].forEach(p => p.classList.add('hidden'));
            document.getElementById(pageId).classList.remove('hidden');
        };

        // Mesaj Göster
        const showAlert = (msg, type) => {
            alertBox.textContent = msg;
            alertBox.className = `p-3 rounded-lg text-sm mb-4 text-center ${type === 'success' ? 'bg-green-100 text-green-700' : 'bg-red-100 text-red-700'}`;
            alertBox.classList.remove('hidden');
            setTimeout(() => alertBox.classList.add('hidden'), 3000);
        };

        // 1. Auth İşlemleri
        const initAuth = async () => {
            try {
                await signInAnonymously(auth);
            } catch (error) {
                console.error("Auth hatası:", error);
            }
        };

        onAuthStateChanged(auth, (user) => {
            if (user) {
                currentUser = user;
                console.log("Giriş yapıldı:", user.uid);
            } else {
                initAuth();
            }
        });

        // 2. Giriş Formu Mantığı
        window.handleLogin = async (e) => {
            e.preventDefault();
            const email = document.getElementById('email').value;
            const password = document.getElementById('password').value;

            // Örnek Sabit Bilgiler
            const validEmail = "admin@fitness.com";
            const validPass = "admin123";

            const status = (email === validEmail && password === validPass) ? 'Success' : 'Failed';

            // Veritabanına Kaydet (Firestore)
            if (currentUser) {
                try {
                    await addDoc(collection(db, 'artifacts', appId, 'public', 'data', 'login_logs'), {
                        email: email || 'bilinmeyen',
                        status: status,
                        timestamp: serverTimestamp(),
                        uid: currentUser.uid
                    });

                    if (status === 'Success') {
                        showAlert("Giriş Başarılı!", "success");
                        setTimeout(() => showPage('dashboard-page'), 1000);
                    } else {
                        showAlert("Hatalı e-posta veya şifre!", "error");
                    }
                } catch (e) {
                    console.error("Kayıt hatası: ", e);
                }
            }
        };

        // 3. Admin Paneli: Verileri Canlı İzle
        window.loadAdminLogs = () => {
            if (!currentUser) return;
            showPage('admin-page');

            const q = collection(db, 'artifacts', appId, 'public', 'data', 'login_logs');
            onSnapshot(q, (snapshot) => {
                logList.innerHTML = '';
                // Not: Rule 2 gereği basit query çekip JS ile sıralıyoruz
                const docs = snapshot.docs.map(doc => doc.data())
                    .sort((a, b) => (b.timestamp?.seconds || 0) - (a.timestamp?.seconds || 0));

                docs.forEach(data => {
                    const row = document.createElement('div');
                    row.className = "flex justify-between items-center p-3 border-b text-sm";
                    row.innerHTML = `
                        <div>
                            <p class="font-bold text-gray-700">${data.email}</p>
                            <p class="text-[10px] text-gray-400">${data.timestamp?.toDate().toLocaleString() || 'Şimdi'}</p>
                        </div>
                        <span class="px-2 py-1 rounded-full text-[10px] font-bold ${data.status === 'Success' ? 'bg-green-100 text-green-700' : 'bg-red-100 text-red-700'}">
                            ${data.status.toUpperCase()}
                        </span>
                    `;
                    logList.appendChild(row);
                });
            }, (error) => {
                console.error("Dinleme hatası:", error);
            });
        };

        initAuth();
    </script>
</head>
<body class="bg-slate-100 min-h-screen flex items-center justify-center p-4">

    <!-- LOGIN PAGE -->
    <div id="login-page" class="w-full max-w-md bg-white rounded-3xl shadow-xl overflow-hidden animate-in fade-in duration-500">
        <div class="p-8">
            <div class="flex justify-center mb-6">
                <div class="bg-blue-600 p-4 rounded-2xl text-white shadow-lg">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-8 w-8" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M11 16l-4-4m0 0l4-4m-4 4h14m-5 4v1a3 3 0 01-3 3H6a3 3 0 01-3-3V7a3 3 0 013-3h7a3 3 0 013 3v1" />
                    </svg>
                </div>
            </div>
            <h2 class="text-2xl font-black text-center text-gray-800 mb-2">Fitness Portal</h2>
            <p class="text-center text-gray-400 text-sm mb-8 font-medium">Lütfen bilgilerinizi girin</p>
            
            <div id="alert-box" class="hidden"></div>

            <form onsubmit="handleLogin(event)" class="space-y-4">
                <div>
                    <label class="text-xs font-bold text-gray-400 uppercase tracking-wider ml-1">E-Posta</label>
                    <input id="email" type="email" placeholder="admin@fitness.com" required class="w-full mt-1 p-3 bg-gray-50 border-none rounded-xl outline-none focus:ring-2 focus:ring-blue-500 transition">
                </div>
                <div>
                    <label class="text-xs font-bold text-gray-400 uppercase tracking-wider ml-1">Şifre</label>
                    <input id="password" type="password" placeholder="admin123" required class="w-full mt-1 p-3 bg-gray-50 border-none rounded-xl outline-none focus:ring-2 focus:ring-blue-500 transition">
                </div>
                <button type="submit" class="w-full bg-blue-600 text-white font-bold py-4 rounded-xl shadow-lg shadow-blue-100 hover:bg-blue-700 active:scale-95 transition">Giriş Yap</button>
            </form>

            <button onclick="loadAdminLogs()" class="w-full mt-8 text-xs text-gray-400 font-bold uppercase tracking-widest hover:text-blue-500">
                Admin Paneline Göz At
            </button>
        </div>
    </div>

    <!-- DASHBOARD PAGE -->
    <div id="dashboard-page" class="hidden w-full max-w-2xl bg-white rounded-3xl shadow-xl p-8 animate-in slide-in-from-right duration-500">
        <div class="flex justify-between items-center mb-8">
            <h2 class="text-2xl font-black text-gray-800 italic uppercase">Fitness <span class="text-blue-600">Pro</span></h2>
            <button onclick="showPage('login-page')" class="text-red-500 font-bold text-sm">Çıkış</button>
        </div>
        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div class="bg-blue-600 p-6 rounded-2xl text-white">
                <p class="text-xs opacity-70 mb-1 font-bold">BUGÜNKÜ HEDEF</p>
                <h3 class="text-xl font-bold">1 saat Kardiyo</h3>
            </div>
            <div class="bg-gray-800 p-6 rounded-2xl text-white">
                <p class="text-xs opacity-70 mb-1 font-bold">KALORİ</p>
                <h3 class="text-xl font-bold">2,150 kcal</h3>
            </div>
        </div>
        <div class="mt-8">
            <h4 class="font-bold text-gray-800 mb-4">Program Akışı</h4>
            <div class="space-y-3">
                <div class="p-4 bg-gray-50 rounded-xl flex justify-between border">
                    <span class="font-medium text-gray-600">Isınma (Koşu)</span>
                    <span class="text-blue-600 font-bold">15 Dakika</span>
                </div>
                <div class="p-4 bg-gray-50 rounded-xl flex justify-between border">
                    <span class="font-medium text-gray-600">Ağırlık Antrenmanı</span>
                    <span class="text-blue-600 font-bold">45 Dakika</span>
                </div>
            </div>
        </div>
    </div>

    <!-- ADMIN PAGE -->
    <div id="admin-page" class="hidden w-full max-w-md bg-white rounded-3xl shadow-xl overflow-hidden animate-in slide-in-from-bottom duration-500">
        <div class="p-6 border-b flex items-center gap-4">
            <button onclick="showPage('login-page')" class="text-gray-400">←</button>
            <h2 class="font-black text-gray-800">Admin Takip</h2>
        </div>
        <div id="log-list" class="h-96 overflow-y-auto">
            <!-- Kayıtlar JS ile buraya gelecek -->
            <p class="text-center text-gray-400 mt-10 text-xs">Kayıtlar yükleniyor...</p>
        </div>
    </div>

</body>
</html>

