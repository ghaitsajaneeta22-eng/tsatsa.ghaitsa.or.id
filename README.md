# tsatsa.ghaitsa.or.id
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Market Day Rona Arunika - Cloud Web Edition</title>
    
    <!-- Firebase SDK CDN (App, Database, & Storage) -->
    <script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-app-compat.js"></script>
    <script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-database-compat.js"></script>
    <script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-storage-compat.js"></script>

    <style>
        :root {
            --primary: #ff7675;
            --primary-dark: #d63031;
            --secondary: #fab1a0;
            --bg-color: #fff9f9;
            --surface: #ffffff;
            --text-main: #2d3436;
            --text-light: #636e72;
            --success: #00b894;
            --danger: #d63031;
            --radius: 12px;
            --shadow: 0 4px 15px rgba(0,0,0,0.05);
        }

        * { box-sizing: border-box; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }
        body { background-color: var(--bg-color); color: var(--text-main); margin: 0; padding: 0; }
        .container { max-width: 600px; margin: 0 auto; background: var(--surface); min-height: 100vh; box-shadow: var(--shadow); padding: 20px; }
        .header { text-align: center; border-bottom: 2px dashed var(--secondary); padding-bottom: 20px; margin-bottom: 20px; position: relative; }
        h1, h2, h3, h4 { color: var(--primary-dark); margin-top: 0; }
        .profile-section { display: flex; flex-direction: column; align-items: center; margin-bottom: 20px; }
        .profile-pic { width: 100px; height: 100px; border-radius: 50%; object-fit: cover; border: 3px solid var(--primary); background-color: #eee; margin-bottom: 10px; }
        .file-input-container { display: flex; flex-direction: column; align-items: center; margin-bottom: 15px; font-size: 13px; }
        input[type="text"], input[type="number"], input[type="file"], select, button { width: 100%; padding: 10px; margin: 6px 0; border: 1px solid #ddd; border-radius: var(--radius); font-size: 14px; transition: 0.3s; }
        input:focus { border-color: var(--primary); outline: none; box-shadow: 0 0 0 3px rgba(255, 118, 117, 0.2); }
        button { background-color: var(--primary); color: white; font-weight: bold; cursor: pointer; border: none; }
        button:hover { background-color: var(--primary-dark); }
        button:disabled { background-color: #ccc; cursor: not-allowed; }
        .btn-outline { background-color: transparent; color: var(--primary-dark); border: 1px solid var(--primary-dark); }
        .btn-logout { background-color: #eee; color: #333; width: auto; padding: 8px 15px; font-size: 14px; position: absolute; top: 0; right: 0; }
        .btn-success { background-color: var(--success); }
        .btn-danger { background-color: var(--danger); }
        .btn-info { background-color: #0984e3; color: white; }
        .card { background: var(--surface); border: 1px solid #eee; padding: 15px; border-radius: var(--radius); margin-bottom: 15px; box-shadow: var(--shadow); }
        .menu-row { display: flex; justify-content: space-between; align-items: center; padding: 10px 0; border-bottom: 1px solid #eee; }
        .counter-control { display: flex; align-items: center; gap: 10px; }
        .btn-qty { width: 35px; height: 35px; border-radius: 50%; padding: 0; font-size: 18px; line-height: 1; }
        .order-item { background: var(--bg-color); padding: 12px; border-radius: var(--radius); margin-bottom: 10px; border-left: 4px solid var(--primary); display: flex; justify-content: space-between; align-items: center; }
        .tabs { display: flex; gap: 10px; margin-bottom: 15px; overflow-x: auto; }
        .tab-btn { flex: 1; background: #eee; color: #555; white-space: nowrap; font-size: 13px; }
        .tab-btn.active { background: var(--primary); color: white; }
        .table-container { width: 100%; overflow-x: auto; }
        table.data-table { width: 100%; border-collapse: collapse; font-size: 13px; margin-top: 5px; }
        table.data-table th, table.data-table td { border: 1px solid #eee; padding: 8px; text-align: left; }
        table.data-table th { background: #f8f9fa; color: var(--primary-dark); }
        .hidden { display: none !important; }
        .stats-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 20px; }
        .stat-box { background: var(--secondary); color: var(--primary-dark); padding: 15px; border-radius: var(--radius); text-align: center; font-weight: bold; }
        .stat-box span { display: block; font-size: 22px; margin-top: 5px; }
        .finished-banner { background-color: var(--success); color: white; padding: 15px; text-align: center; border-radius: var(--radius); margin-bottom: 20px; font-weight: bold; }
    </style>
</head>
<body>

<div class="container">
    <div class="header">
        <h2 id="appTitle">Market Day Rona Arunika</h2>
        <button id="btnLogout" class="btn-logout hidden" onclick="logout()">Logout</button>
    </div>

    <!-- LOGIN SECTION -->
    <div id="loginSection">
        <div class="card" style="text-align: center;">
            <h3>Silakan Login Website</h3>
            <p style="font-size:14px; color:var(--text-light);">Username: falim (kasir), tsatsa (dapur), enya (pickup), bendahara, admin.</p>
            <input type="text" id="usernameInput" placeholder="Masukkan Username..." autocomplete="off">
            <button onclick="login()">Masuk</button>
            <p id="loginError" style="color:red; margin-top:10px;" class="hidden">Username tidak ditemukan!</p>
        </div>

        <div class="card" style="text-align: center; background: #f8f9fa;">
            <h4 style="margin-bottom: 5px;">💾 Simpan Aplikasi</h4>
            <button onclick="downloadAppFile()" class="btn-info">📥 Download File Aplikasi (.html)</button>
        </div>
    </div>

    <!-- MAIN APP SECTION -->
    <div id="appSection" class="hidden">
        <div id="marketFinishedBanner" class="finished-banner hidden">🎉 MARKET DAY TELAH SELESAI 🎉</div>

        <!-- PROFILE WIDGET & CLOUD STORAGE UPLOAD -->
        <div class="profile-section">
            <img id="userPhoto" src="https://via.placeholder.com/100" class="profile-pic" alt="Foto Profil">
            <h3 id="userGreeting" style="margin: 5px 0;">Halo, Nama</h3>
            
            <div class="file-input-container">
                <label for="uploadPhotoInput" style="color: var(--primary-dark); font-weight: bold; cursor: pointer;">📷 Ganti Foto Profil (Simpan ke Cloud)</label>
                <input type="file" id="uploadPhotoInput" accept="image/*" onchange="uploadProfilePhoto(this)" style="margin-top: 5px;">
            </div>
        </div>

        <!-- KASIR -->
        <div id="role-kasir" class="hidden">
            <div class="card">
                <h4>📝 Buat Pesanan Baru</h4>
                <input type="text" id="namaPemesan" placeholder="Nama Pemesan">
                <div id="kasirMenuList"></div>
                <h3 style="text-align: right; margin-top: 15px;">Total: Rp <span id="displayTotal">0</span></h3>
                <button onclick="buatPesanan()">Simpan Pesanan</button>
            </div>
            <h4>Riwayat Pesanan Terakhir</h4>
            <div id="listPesananKasir"></div>
        </div>

        <!-- DAPUR -->
        <div id="role-dapur" class="hidden">
            <div class="stat-box" style="margin-bottom: 20px;">
                Pesanan Belum Siap: <span id="displayPendingCount">0</span>
            </div>
            <h4>Daftar Menu yang Harus Dibuat:</h4>
            <div id="listPesananDapur"></div>
        </div>

        <!-- PICKUP -->
        <div id="role-pickup" class="hidden">
            <div class="card" style="border-color: var(--success); background: #f0fff4;">
                <p style="margin:0; text-align:center; color: var(--success);"><b>Klik "Selesai" jika makanan sudah diambil.</b></p>
            </div>
            <div id="listPesananPickup"></div>
        </div>

        <!-- BENDAHARA -->
        <div id="role-bendahara" class="hidden">
            <div class="tabs">
                <button class="tab-btn active" onclick="switchBendaharaTab('dashboard')" id="btnTabBenDash">📊 Keuangan</button>
                <button class="tab-btn" onclick="switchBendaharaTab('bahan')" id="btnTabBenBahan">🛒 List Bahan</button>
                <button class="tab-btn" onclick="switchBendaharaTab('pengeluaran')" id="btnTabBenPengeluaran">💸 Riwayat Biaya</button>
            </div>

            <div id="benDashboard">
                <div class="card">
                    <h4 style="margin-bottom:10px;">💼 Laporan Laba Rugi</h4>
                    <table style="width:100%; border-collapse: collapse; font-size: 15px;">
                        <tr><td>Modal Awal (<span id="benTeksModal">18</span> Santri)</td><td style="text-align:right;">Rp <span id="benModal">0</span></td></tr>
                        <tr><td>Total Pengeluaran Real</td><td style="text-align:right; color: var(--danger);">- Rp <span id="benPengeluaran">0</span></td></tr>
                        <tr><td>Omset Penjualan</td><td style="text-align:right; color: var(--success);">+ Rp <span id="benOmset">0</span></td></tr>
                        <tr style="border-top: 2px solid #ddd; font-weight: bold;"><td>Total Kas</td><td style="text-align:right;">Rp <span id="benKas">0</span></td></tr>
                        <tr style="font-weight: bold; color: var(--primary-dark);"><td>Laba Bersih</td><td style="text-align:right;">Rp <span id="benLaba">0</span></td></tr>
                    </table>
                </div>
                <div class="card">
                    <h4>🤝 Bagi Hasil Santri</h4>
                    <h2 style="color: var(--success); text-align: center; margin: 15px 0;">Rp <span id="benBagiHasil">0</span> <span style="font-size:14px; color:#555;">/ Orang</span></h2>
                </div>
            </div>

            <div id="benBahanTab" class="hidden">
                <div class="card">
                    <h4>📋 Ceklis Bahan & Harga</h4>
                    <div class="table-container">
                        <table class="data-table">
                            <thead><tr><th>Menu / Bahan</th><th>Kebutuhan</th><th>Harga Asli</th><th>Status</th></tr></thead>
                            <tbody id="benTableBahanBody"></tbody>
                        </table>
                    </div>
                    <button onclick="simpanPerubahanBahan()" class="btn-success" style="margin-top:15px;">💾 Simpan Bahan</button>
                </div>
            </div>

            <div id="benPengeluaranTab" class="hidden">
                <div class="card">
                    <h4>➕ Tambah Pengeluaran</h4>
                    <input type="text" id="namaPengeluaran" placeholder="Nama Barang">
                    <input type="number" id="hargaPengeluaran" placeholder="Harga (Rp)">
                    <button onclick="tambahPengeluaran()" class="btn-outline">Simpan Pengeluaran</button>
                </div>
                <div id="listPengeluaran"></div>
            </div>
        </div>

        <!-- ADMIN -->
        <div id="role-admin" class="hidden">
            <div class="card" style="background: #f8f9fa;">
                <h4>💾 Backup & Simpan Aplikasi</h4>
                <button onclick="downloadAppFile()" class="btn-info">📥 Download File Aplikasi (.html)</button>
            </div>

            <div class="stats-grid">
                <div class="stat-box">Total Transaksi<span id="statTotalOrder">0</span></div>
                <div class="stat-box">Status Acara<span id="statStatusAcara" style="font-size:18px;">Berjalan</span></div>
            </div>
            <div class="card">
                <h4>Data Stok Menu</h4>
                <div id="adminStokList"></div>
            </div>
            <button id="btnSelesaiMarket" class="btn-success" onclick="toggleMarketStatus()">Tutup Acara</button>
        </div>
    </div>
</div>

<script>
    // ⚠️ GANTI DENGAN KONFIGURASI FIREBASE ANDA ⚠️
    const firebaseConfig = {
        apiKey: "MASUKKAN_API_KEY_ANDA",
        authDomain: "PROJECT_ID.firebaseapp.com",
        databaseURL: "https://PROJECT_ID-default-rtdb.firebaseio.com/",
        projectId: "PROJECT_ID",
        storageBucket: "PROJECT_ID.appspot.com",
        messagingSenderId: "SENDER_ID",
        appId: "APP_ID"
    };

    firebase.initializeApp(firebaseConfig);
    const db = firebase.database();
    const storage = firebase.storage();

    const DEFAULT_MASTER_BAHAN = [
        { menu: "Es Pisang Ijo", nama: "Tepung beras", qty: "1 Kg", est: 30000, asli: 30000, beli: true },
        { menu: "Kue Cubit", nama: "Terigu", qty: "1,5 Kg", est: 30000, asli: 30000, beli: true },
        { menu: "Kue Pancong", nama: "Tepung beras", qty: "1 kg", est: 30000, asli: 30000, beli: true }
    ];

    let state = {
        eventInfo: { name: "Market Day Rona Arunika", modalPerSantri: 80000, santri: 18 },
        users: {
            kasir: { username: "falim", name: "Falim", photo: "" },
            dapur: { username: "tsatsa", name: "Tsatsa", photo: "" },
            pickup: { username: "enya", name: "Enya", photo: "" },
            bendahara: { username: "bendahara", name: "Bendahara", photo: "" },
            admin: { username: "admin", name: "Admin", photo: "" }
        },
        menus: [
            { id: "m1", name: "Es Pisang Ijo", price: 20000, hpp: 13850, stock: 50 },
            { id: "m2", name: "Kue Cubit", price: 10000, hpp: 2830, stock: 100 },
            { id: "m3", name: "Kue Pancong", price: 10000, hpp: 1805, stock: 100 }
        ],
        orders: [],
        expenses: [],
        bahanList: DEFAULT_MASTER_BAHAN,
        isFinished: false
    };

    let currentUserRole = localStorage.getItem('marketDayActiveRole') || '';
    let currentCart = {};

    db.ref('marketDayState').on('value', (snapshot) => {
        const cloudData = snapshot.val();
        if (cloudData) {
            state = cloudData;
            if (!state.orders) state.orders = [];
            if (!state.expenses) state.expenses = [];
            if (!state.bahanList) state.bahanList = DEFAULT_MASTER_BAHAN;
        } else {
            db.ref('marketDayState').set(state);
        }
        if (currentUserRole) {
            updateProfileUI();
            renderDashboard();
        }
    });

    function saveToCloud() {
        db.ref('marketDayState').set(state);
    }

    function formatRp(angka) {
        return angka.toString().replace(/\B(?=(\d{3})+(?!\d))/g, ".");
    }

    window.addEventListener('DOMContentLoaded', () => {
        if (currentUserRole) bukaDashboardAktif();
    });

    function login() {
        const inputUser = document.getElementById('usernameInput').value.toLowerCase().trim();
        let foundRole = '';
        for (const role in state.users) {
            if (state.users[role].username.toLowerCase() === inputUser) {
                foundRole = role;
                break;
            }
        }
        if (foundRole) {
            currentUserRole = foundRole;
            localStorage.setItem('marketDayActiveRole', currentUserRole);
            bukaDashboardAktif();
        } else {
            document.getElementById('loginError').classList.remove('hidden');
        }
    }

    function bukaDashboardAktif() {
        document.getElementById('loginSection').classList.add('hidden');
        document.getElementById('appSection').classList.remove('hidden');
        document.getElementById('btnLogout').classList.remove('hidden');
        updateProfileUI();
        renderDashboard();
    }

    function logout() {
        currentUserRole = '';
        localStorage.removeItem('marketDayActiveRole');
        document.getElementById('loginSection').classList.remove('hidden');
        document.getElementById('appSection').classList.add('hidden');
        document.getElementById('btnLogout').classList.add('hidden');
    }

    function updateProfileUI() {
        const user = state.users[currentUserRole];
        if(user) {
            document.getElementById('userGreeting').innerText = `Tugas: ${user.name} (${currentUserRole.toUpperCase()})`;
            const photoEl = document.getElementById('userPhoto');
            if (user.photo) {
                photoEl.src = user.photo;
            } else {
                photoEl.src = "https://via.placeholder.com/100";
            }
        }
    }

    function uploadProfilePhoto(input) {
        const file = input.files[0];
        if (!file) return;

        const storageRef = storage.ref(`profiles/${currentUserRole}_${Date.now()}_${file.name}`);
        const uploadTask = storageRef.put(file);

        uploadTask.on('state_changed', 
            (snapshot) => {}, 
            (error) => {
                alert("Gagal mengunggah foto: " + error.message);
            }, 
            () => {
                uploadTask.snapshot.ref.getDownloadURL().then((downloadURL) => {
                    state.users[currentUserRole].photo = downloadURL;
                    saveToCloud();
                    alert("Foto profil berhasil disimpan ke Cloud!");
                });
            }
        );
    }

    function renderDashboard() {
        ['kasir', 'dapur', 'pickup', 'bendahara', 'admin'].forEach(r => {
            const el = document.getElementById(`role-${r}`);
            if (el) el.classList.add('hidden');
        });
        const activeEl = document.getElementById(`role-${currentUserRole}`);
        if (activeEl) activeEl.classList.remove('hidden');

        if (currentUserRole === 'kasir') renderKasir();
        if (currentUserRole === 'dapur') renderDapur();
        if (currentUserRole === 'pickup') renderPickup();
        if (currentUserRole === 'bendahara') renderBendahara();
        if (currentUserRole === 'admin') renderAdmin();
    }

    function renderKasir() {
        state.menus.forEach(m => { if(!currentCart[m.id]) currentCart[m.id] = 0; });
        const list = document.getElementById('kasirMenuList');
        list.innerHTML = '';
        state.menus.forEach(menu => {
            list.innerHTML += `
                <div class="menu-row">
                    <div><strong>${menu.name}</strong><br><small>Rp ${formatRp(menu.price)} | Sisa: ${menu.stock}</small></div>
                    <div class="counter-control">
                        <button type="button" class="btn-qty" onclick="updateCart('${menu.id}', -1)">-</button>
                        <strong style="width:20px; text-align:center;">${currentCart[menu.id] || 0}</strong>
                        <button type="button" class="btn-qty" onclick="updateCart('${menu.id}', 1)">+</button>
                    </div>
                </div>`;
        });
        hitungTotalKasir();
        renderRiwayatKasir();
    }

    function updateCart(menuId, change) {
        let qty = (currentCart[menuId] || 0) + change;
        if (qty < 0) qty = 0;
        currentCart[menuId] = qty;
        renderKasir();
    }

    function hitungTotalKasir() {
        let total = 0;
        state.menus.forEach(m => { total += (currentCart[m.id] || 0) * m.price; });
        document.getElementById('displayTotal').innerText = formatRp(total);
        return total;
    }

    function buatPesanan() {
        const nama = document.getElementById('namaPemesan').value.trim();
        const total = hitungTotalKasir();
        if (!nama || total === 0) { alert('Isi nama pemesan dan pilih menu!'); return; }

        let orderItems = [];
        state.menus.forEach(menu => {
            let qty = currentCart[menu.id] || 0;
            if (qty > 0) {
                menu.stock -= qty;
                orderItems.push({ menuId: menu.id, name: menu.name, qty: qty, price: menu.price });
            }
        });

        if(!state.orders) state.orders = [];
        state.orders.push({
            id: Date.now(), nama: nama, items: orderItems,
            total: total, status: 'pending', time: new Date().toLocaleTimeString()
        });

        saveToCloud();
        document.getElementById('namaPemesan').value = '';
        currentCart = {};
        renderKasir();
        alert('Pesanan berhasil dibuat!');
    }

    function renderRiwayatKasir() {
        const list = document.getElementById('listPesananKasir');
        list.innerHTML = '';
        if(!state.orders) return;
        [...state.orders].reverse().slice(0, 5).forEach(o => {
            list.innerHTML += `<div class="order-item"><div><strong>${o.nama}</strong> - Rp ${formatRp(o.total)}<br><small>${o.time}</small></div></div>`;
        });
    }

    function renderDapur() {
        const pending = (state.orders || []).filter(o => o.status === 'pending');
        document.getElementById('displayPendingCount').innerText = pending.length;
        const list = document.getElementById('listPesananDapur');
        list.innerHTML = '';
        pending.forEach(o => {
            const itemsStr = o.items.map(i => `${i.name} (${i.qty})`).join(', ');
            list.innerHTML += `<div class="card"><strong>${o.nama}</strong><br><small>${itemsStr}</small></div>`;
        });
    }

    function renderPickup() {
        const pending = (state.orders || []).filter(o => o.status === 'pending');
        const list = document.getElementById('listPesananPickup');
        list.innerHTML = '';
        pending.forEach(o => {
            list.innerHTML += `<div class="card"><h3>${o.nama}</h3><button class="btn-success" onclick="selesaikanPesanan(${o.id})">Selesai / Diambil</button></div>`;
        });
    }

    function selesaikanPesanan(id) {
        const order = state.orders.find(o => o.id === id);
        if (order) { 
            order.status = 'selesai'; 
            saveToCloud(); 
        }
    }

    function switchBendaharaTab(tab) {
        document.getElementById('benDashboard').classList.add('hidden');
        document.getElementById('benBahanTab').classList.add('hidden');
        document.getElementById('benPengeluaranTab').classList.add('hidden');
        
        const targetId = tab === 'dashboard' ? 'benDashboard' : (tab === 'bahan' ? 'benBahanTab' : 'benPengeluaranTab');
        document.getElementById(targetId).classList.remove('hidden');
        
        if(tab === 'dashboard') renderBendaharaDashboard();
        if(tab === 'bahan') renderBendaharaBahan();
        if(tab === 'pengeluaran') renderBendaharaPengeluaran();
    }

    function renderBendahara() { switchBendaharaTab('dashboard'); }
    
    function renderBendaharaDashboard() {
        const totalModal = state.eventInfo.modalPerSantri * state.eventInfo.santri;
        let omset = 0;
        let totalPengeluaran = 0;
        
        (state.orders || []).forEach(o => { omset += o.total; });
        (state.expenses || []).forEach(e => { totalPengeluaran += e.harga; });
        
        document.getElementById('benModal').innerText = formatRp(totalModal);
        document.getElementById('benPengeluaran').innerText = formatRp(totalPengeluaran);
        document.getElementById('benOmset').innerText = formatRp(omset);
        document.getElementById('benKas').innerText = formatRp(totalModal + omset - totalPengeluaran);
        document.getElementById('benBagiHasil').innerText = formatRp(Math.floor((totalModal + omset - totalPengeluaran) / state.eventInfo.santri));
    }

    function renderBendaharaBahan() {
        const tbody = document.getElementById('benTableBahanBody');
        tbody.innerHTML = '';
        (state.bahanList || []).forEach((b, i) => {
            tbody.innerHTML += `<tr><td>${b.menu} - ${b.nama}</td><td>${b.qty}</td><td>Rp ${formatRp(b.asli)}</td><td>✔️</td></tr>`;
        });
    }

    function renderBendaharaPengeluaran() {
        const list = document.getElementById('listPengeluaran');
        list.innerHTML = '';
        (state.expenses || []).forEach(e => {
            list.innerHTML += `<div class="card"><strong>${e.nama}</strong>: Rp ${formatRp(e.harga)}</div>`;
        });
    }

    function tambahPengeluaran() {
        const nama = document.getElementById('namaPengeluaran').value.trim();
        const harga = parseInt(document.getElementById('hargaPengeluaran').value) || 0;
        if(!nama || harga <= 0) { alert('Isi data pengeluaran dengan benar!'); return; }
        
        if(!state.expenses) state.expenses = [];
        state.expenses.push({ nama, harga });
        saveToCloud();
        document.getElementById('namaPengeluaran').value = '';
        document.getElementById('hargaPengeluaran').value = '';
        renderBendaharaPengeluaran();
    }

    function simpanPerubahanBahan() { saveToCloud(); alert('Data bahan disimpan!'); }

    function renderAdmin() {
        document.getElementById('statTotalOrder').innerText = (state.orders || []).length;
        document.getElementById('statStatusAcara').innerText = state.isFinished ? 'SELESAI' : 'BERJALAN';
        
        const stokList = document.getElementById('adminStokList');
        stokList.innerHTML = '';
        state.menus.forEach(m => {
            stokList.innerHTML += `<div style="display:flex; justify-content:space-between; border-bottom:1px solid #eee; padding:5px 0;"><span>${m.name}</span><span>Sisa: <b>${m.stock}</b></span></div>`;
        });
    }

    function toggleMarketStatus() {
        state.isFinished = !state.isFinished;
        saveToCloud();
        renderAdmin();
    }

    function downloadAppFile() {
        const htmlContent = document.documentElement.outerHTML;
        const blob = new Blob([htmlContent], { type: 'text/html;charset=utf-8' });
        const url = URL.createObjectURL(blob);
        
        const a = document.createElement('a');
        a.href = url;
        a.download = 'market-day-cloud.html';
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        URL.revokeObjectURL(url);
        
        alert("File aplikasi berhasil diunduh!");
    }
</script>
</body>
</html>


// Import the functions you need from the SDKs you need
import { initializeApp } from "firebase/app";
import { getAnalytics } from "firebase/analytics";
// TODO: Add SDKs for Firebase products that you want to use
// https://firebase.google.com/docs/web/setup#available-libraries

// Your web app's Firebase configuration
// For Firebase JS SDK v7.20.0 and later, measurementId is optional
const firebaseConfig = {
  apiKey: "AIzaSyADDGvsM__m3Q53F_ksQYdPVFu62sNqOTQ",
  authDomain: "test-f38ce.firebaseapp.com",
  projectId: "test-f38ce",
  storageBucket: "test-f38ce.firebasestorage.app",
  messagingSenderId: "981333686908",
  appId: "1:981333686908:web:13466dd25ebdec8116e7f9",
  measurementId: "G-WQNY9XN6GB"
};

// Initialize Firebase
const app = initializeApp(firebaseConfig);
const analytics = getAnalytics(app);

Market Day Web

const firebaseConfig = {
  apiKey: "xxxx",
  authDomain: "xxxx.firebaseapp.com",
  projectId: "xxxx",
  storageBucket: "xxxx",
  messagingSenderId: "xxxx",
  appId: "xxxx"
};

<script type="module">
import { initializeApp } from 
"https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";

import { getFirestore } from 
"https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore.js";


const firebaseConfig = {
  apiKey: "API_KEY_ANDA",
  authDomain: "PROJECT.firebaseapp.com",
  projectId: "PROJECT_ID"
};


const app = initializeApp(firebaseConfig);

const db = getFirestore(app);

console.log("Firebase aktif");
</script>

import { collection, addDoc } from 
"https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore.js";


await addDoc(collection(db, "pesanan"), {
  nama: "Ahmad",
  menu: "Kue Cubit",
  jumlah: 2,
  total: 20000
});

import { collection, getDocs } from 
"https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore.js";


const querySnapshot = await getDocs(collection(db,"pesanan"));

querySnapshot.forEach((doc)=>{
    console.log(doc.data());
});

import { onSnapshot, collection } from 
"https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore.js";


onSnapshot(collection(db,"pesanan"),(snapshot)=>{

 snapshot.forEach((doc)=>{
   console.log(doc.data());
 });

});

gambar_es_pisang_ijo.jpg
          ↓
Firebase Storage
          ↓
URL gambar
          ↓
Ditampilkan di website

