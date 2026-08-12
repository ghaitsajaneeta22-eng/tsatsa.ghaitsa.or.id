<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Market Day Rona Arunika - Cloud Edition</title>

    <!-- FIREBASE SDK -->
    <script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-app-compat.js"></script>
    <script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-database-compat.js"></script>
    <script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-storage-compat.js"></script>

    <style>
        :root {
            --primary: #ff7675;
            --primary-dark: #d63031;
            --secondary: #fab1a0;
            --bg: #fff9f9;
            --success: #00b894;
            --danger: #d63031;
        }

        * { box-sizing: border-box; font-family: 'Segoe UI', sans-serif; }
        body { margin: 0; background: var(--bg); color: #2d3436; }
        .container { max-width: 600px; margin: auto; background: white; min-height: 100vh; padding: 20px; box-shadow: 0 0 10px rgba(0,0,0,0.05); }
        .header { text-align: center; border-bottom: 2px dashed var(--secondary); padding-bottom: 15px; position: relative; margin-bottom: 20px; }
        h1, h2, h3, h4 { color: var(--primary-dark); margin-top: 0; }
        .card { background: white; border: 1px solid #eee; padding: 15px; border-radius: 12px; margin-bottom: 15px; box-shadow: 0 4px 15px rgba(0,0,0,.05); }
        input, button, select { width: 100%; padding: 10px; margin: 6px 0; border-radius: 12px; border: 1px solid #ddd; font-size: 14px; }
        button { background: var(--primary); color: white; border: none; font-weight: bold; cursor: pointer; }
        button:hover { background: var(--primary-dark); }
        .hidden { display: none !important; }
        .btn-logout { position: absolute; right: 0; top: 0; width: auto; padding: 8px 15px; background: #eee; color: #333; }
        .btn-success { background: var(--success); }
        .btn-danger { background: var(--danger); }
        .btn-info { background: #0984e3; }
        .profile-section { text-align: center; margin-bottom: 20px; }
        .profile-pic { width: 100px; height: 100px; border-radius: 50%; object-fit: cover; border: 3px solid var(--primary); margin-bottom: 10px; }
        .menu-row { display: flex; justify-content: space-between; align-items: center; padding: 10px 0; border-bottom: 1px solid #eee; }
        .counter-control { display: flex; align-items: center; gap: 8px; }
        .btn-qty { width: 35px; height: 35px; border-radius: 50%; padding: 0; }
        .tabs { display: flex; gap: 8px; margin-bottom: 15px; }
        .tab-btn { background: #eee; color: #555; }
        .tab-btn.active { background: var(--primary); color: white; }
        .stats-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 15px; }
        .stat-box { background: var(--secondary); padding: 15px; border-radius: 12px; text-align: center; font-weight: bold; color: var(--primary-dark); }
        .stat-box span { display: block; font-size: 22px; }
        .finished-banner { background: var(--success); color: white; padding: 15px; border-radius: 12px; text-align: center; font-weight: bold; margin-bottom: 15px; }
    </style>
</head>
<body>

<div class="container">
    <div class="header">
        <h2>Market Day Rona Arunika</h2>
        <button id="btnLogout" class="btn-logout hidden" onclick="logout()">Logout</button>
    </div>

    <!-- LOGIN SECTION -->
    <div id="loginSection">
        <div class="card">
            <h3>Login Website</h3>
            <p style="font-size:14px">
                Username:<br>
                <b>falim</b> (kasir) | <b>tsatsa</b> (dapur) | <b>enya</b> (pickup)<br>
                <b>bendahara</b> | <b>admin</b>
            </p>
            <input id="usernameInput" type="text" placeholder="Masukkan Username">
            <button onclick="login()">Masuk</button>
            <p id="loginError" class="hidden" style="color:red">Username tidak ditemukan!</p>
        </div>

        <div class="card">
            <h4>💾 Simpan Aplikasi</h4>
            <button onclick="downloadAppFile()" class="btn-info">📥 Download File HTML</button>
        </div>
    </div>

    <!-- APP SECTION -->
    <div id="appSection" class="hidden">
        <div id="marketFinishedBanner" class="finished-banner hidden">🎉 MARKET DAY TELAH SELESAI 🎉</div>

        <div class="profile-section">
            <img id="userPhoto" src="https://via.placeholder.com/100" class="profile-pic"><br>
            <h3 id="userGreeting" style="margin: 5px 0;">Halo</h3>
            <label style="cursor:pointer; color:var(--primary-dark); font-size:13px;">
                📷 Ganti Foto Profil
                <input type="file" id="uploadPhotoInput" accept="image/*" onchange="uploadProfilePhoto(this)" style="display:none;">
            </label>
        </div>

        <!-- ================= KASIR ================= -->
        <div id="role-kasir" class="hidden">
            <div class="card">
                <h4>📝 Buat Pesanan Baru</h4>
                <input type="text" id="namaPemesan" placeholder="Nama Pemesan">
                <div id="kasirMenuList"></div>
                <h3 style="text-align:right">Total: Rp <span id="displayTotal">0</span></h3>
                <button onclick="buatPesanan()">Simpan Pesanan</button>
            </div>
            <h4>Riwayat Pesanan Terakhir</h4>
            <div id="listPesananKasir"></div>
        </div>

        <!-- ================= DAPUR ================= -->
        <div id="role-dapur" class="hidden">
            <div class="stat-box">
                Pesanan Belum Siap
                <span id="displayPendingCount">0</span>
            </div>
            <h4>Daftar Menu Dibuat</h4>
            <div id="listPesananDapur"></div>
        </div>

        <!-- ================= PICKUP ================= -->
        <div id="role-pickup" class="hidden">
            <div class="card">
                <p style="text-align:center; margin:0;">Klik selesai jika makanan sudah diambil.</p>
            </div>
            <div id="listPesananPickup"></div>
        </div>

        <!-- ================= BENDAHARA ================= -->
        <div id="role-bendahara" class="hidden">
            <div class="tabs">
                <button id="btnTabDash" class="tab-btn active" onclick="switchBendaharaTab('dashboard')">📊 Keuangan</button>
                <button id="btnTabBahan" class="tab-btn" onclick="switchBendaharaTab('bahan')">🛒 Bahan</button>
                <button id="btnTabPengeluaran" class="tab-btn" onclick="switchBendaharaTab('pengeluaran')">💸 Pengeluaran</button>
            </div>

            <!-- DASHBOARD KEUANGAN -->
            <div id="benDashboard">
                <div class="card">
                    <h4>💼 Laporan Keuangan</h4>
                    <table width="100%" style="border-collapse: collapse; font-size:14px;">
                        <tr><td>Modal Awal (18 Santri)</td><td align="right">Rp <span id="benModal">1.440.000</span></td></tr>
                        <tr><td>Total Pengeluaran</td><td align="right" style="color:var(--danger);">- Rp <span id="benPengeluaran">0</span></td></tr>
                        <tr><td>Omset Penjualan</td><td align="right" style="color:var(--success);">+ Rp <span id="benOmset">0</span></td></tr>
                        <tr style="border-top:1px solid #ddd; font-weight:bold;"><td>Total Kas Hari Ini</td><td align="right">Rp <span id="benKas">0</span></td></tr>
                        <tr style="font-weight:bold; color:var(--primary-dark);"><td>Laba Bersih</td><td align="right">Rp <span id="benLaba">0</span></td></tr>
                    </table>
                </div>
                <div class="card">
                    <h4>🤝 Bagi Hasil Per Santri</h4>
                    <h2 style="text-align:center; color:var(--success); margin:10px 0;">Rp <span id="benBagiHasil">0</span></h2>
                </div>
            </div>

            <!-- BAHAN TAB -->
            <div id="benBahanTab" class="hidden">
                <div class="card">
                    <h4>🛒 Catatan Bahan</h4>
                    <p style="font-size: 13px; color: #666;">Daftar bahan baku siap pakai.</p>
                </div>
            </div>

            <!-- PENGELUARAN TAB -->
            <div id="benPengeluaranTab" class="hidden">
                <div class="card">
                    <h4>➕ Tambah Pengeluaran</h4>
                    <input type="text" id="namaPengeluaran" placeholder="Nama Barang">
                    <input type="number" id="hargaPengeluaran" placeholder="Harga (Rp)">
                    <button onclick="tambahPengeluaran()">Simpan Pengeluaran</button>
                </div>
                <div id="listPengeluaran"></div>
            </div>
        </div>

        <!-- ================= ADMIN ================= -->
        <div id="role-admin" class="hidden">
            <div class="stats-grid">
                <div class="stat-box">Total Transaksi<span id="statTotalOrder">0</span></div>
                <div class="stat-box">Status Acara<span id="statStatusAcara" style="font-size:16px;">BERJALAN</span></div>
            </div>
            <div class="card">
                <h4>Data Stok Menu</h4>
                <div id="adminStokList"></div>
            </div>
            <button class="btn-success" onclick="toggleMarketStatus()">Buka / Tutup Acara</button>
        </div>
    </div>
</div>

<script>
    // ================= FIREBASE ARUNIKA =================
    const firebaseConfig = {
        apiKey: "AIzaSyCadKlfQPH5-4tBbffephNsRJdmDgmr-Gc",
        authDomain: "arunika-67cd4.firebaseapp.com",
        databaseURL: "https://arunika-67cd4-default-rtdb.firebaseio.com/",
        projectId: "arunika-67cd4",
        storageBucket: "arunika-67cd4.firebasestorage.app",
        messagingSenderId: "33243775347",
        appId: "1:33243775347:web:c239eba52643178a36c506",
        measurementId: "G-8LY5BXCF3B"
    };

    firebase.initializeApp(firebaseConfig);
    const db = firebase.database();
    const storage = firebase.storage();

    // ================= DATA STATE =================
    let state = {
        users: {
            kasir: { username: "falim", name: "Falim", photo: "" },
            dapur: { username: "tsatsa", name: "Tsatsa", photo: "" },
            pickup: { username: "enya", name: "Enya", photo: "" },
            bendahara: { username: "bendahara", name: "Bendahara", photo: "" },
            admin: { username: "admin", name: "Admin", photo: "" }
        },
        menus: [
            { id: "m1", name: "Es Pisang Ijo", price: 20000, stock: 50 },
            { id: "m2", name: "Kue Cubit", price: 10000, stock: 100 },
            { id: "m3", name: "Kue Pancong", price: 10000, stock: 100 }
        ],
        orders: [],
        expenses: [],
        isFinished: false
    };

    let currentUserRole = "";
    let currentCart = {};

    // ================= DATABASE CLOUD SYNC =================
    db.ref("marketDayState").on("value", snap => {
        if (snap.exists()) {
            state = snap.val();
            if (!state.orders) state.orders = [];
            if (!state.expenses) state.expenses = [];
        } else {
            db.ref("marketDayState").set(state);
        }

        if (currentUserRole) {
            renderDashboard();
            updateProfileUI();
        }
    });

    function saveCloud() {
        db.ref("marketDayState").set(state);
    }

    // ================= LOGIN & LOGOUT =================
    function login() {
        let username = document.getElementById("usernameInput").value.toLowerCase().trim();
        for (let role in state.users) {
            if (state.users[role].username === username) {
                currentUserRole = role;
                localStorage.setItem("marketDayRole", role);
                bukaDashboardAktif();
                return;
            }
        }
        document.getElementById("loginError").classList.remove("hidden");
    }

    window.onload = function() {
        let save = localStorage.getItem("marketDayRole");
        if (save) {
            currentUserRole = save;
            bukaDashboardAktif();
        }
    };

    function bukaDashboardAktif() {
        document.getElementById("loginSection").classList.add("hidden");
        document.getElementById("appSection").classList.remove("hidden");
        document.getElementById("btnLogout").classList.remove("hidden");
        renderDashboard();
        updateProfileUI();
    }

    function logout() {
        localStorage.removeItem("marketDayRole");
        location.reload();
    }

    // ================= PROFILE =================
    function updateProfileUI() {
        let user = state.users[currentUserRole];
        if (user) {
            document.getElementById("userGreeting").innerText = "Halo, " + user.name + " (" + currentUserRole.toUpperCase() + ")";
            if (user.photo) {
                document.getElementById("userPhoto").src = user.photo;
            }
        }
    }

    function uploadProfilePhoto(input) {
        let file = input.files[0];
        if (!file) return;

        let upload = storage.ref("profiles/" + Date.now() + "_" + file.name).put(file);
        upload.on("state_changed", 
            null, 
            err => alert(err.message), 
            () => {
                upload.snapshot.ref.getDownloadURL().then(url => {
                    state.users[currentUserRole].photo = url;
                    saveCloud();
                    alert("Foto berhasil disimpan ke Cloud!");
                });
            }
        );
    }

    // ================= RENDER DASHBOARD =================
    function renderDashboard() {
        ["kasir", "dapur", "pickup", "bendahara", "admin"].forEach(r => {
            let el = document.getElementById("role-" + r);
            if (el) el.classList.add("hidden");
        });

        let aktif = document.getElementById("role-" + currentUserRole);
        if (aktif) aktif.classList.remove("hidden");

        if (state.isFinished) {
            document.getElementById("marketFinishedBanner").classList.remove("hidden");
        } else {
            document.getElementById("marketFinishedBanner").classList.add("hidden");
        }

        if (currentUserRole === "kasir") renderKasir();
        if (currentUserRole === "dapur") renderDapur();
        if (currentUserRole === "pickup") renderPickup();
        if (currentUserRole === "bendahara") renderBendahara();
        if (currentUserRole === "admin") renderAdmin();
    }

    // ================= KASIR =================
    function renderKasir() {
        let list = document.getElementById("kasirMenuList");
        list.innerHTML = "";

        state.menus.forEach(menu => {
            if (!currentCart[menu.id]) currentCart[menu.id] = 0;
            list.innerHTML += `
                <div class="menu-row">
                    <div>
                        <b>${menu.name}</b><br>
                        <small>Rp ${menu.price.toLocaleString()} | Stok: ${menu.stock}</small>
                    </div>
                    <div class="counter-control">
                        <button class="btn-qty" onclick="ubahJumlah('${menu.id}', -1)">-</button>
                        <span>${currentCart[menu.id]}</span>
                        <button class="btn-qty" onclick="ubahJumlah('${menu.id}', 1)">+</button>
                    </div>
                </div>`;
        });
        hitungTotal();
        renderRiwayatKasir();
    }

    function ubahJumlah(id, n) {
        currentCart[id] = (currentCart[id] || 0) + n;
        if (currentCart[id] < 0) currentCart[id] = 0;
        renderKasir();
    }

    function hitungTotal() {
        let total = 0;
        state.menus.forEach(m => {
            total += m.price * (currentCart[m.id] || 0);
        });
        document.getElementById("displayTotal").innerText = total.toLocaleString();
        return total;
    }

    function buatPesanan() {
        let nama = document.getElementById("namaPemesan").value.trim();
        let total = hitungTotal();

        if (!nama || total === 0) {
            alert("Isi nama dan pilih menu terlebih dahulu!");
            return;
        }

        let items = [];
        state.menus.forEach(m => {
            let qty = currentCart[m.id];
            if (qty > 0) {
                m.stock -= qty;
                items.push({ name: m.name, qty: qty });
            }
        });

        if (!state.orders) state.orders = [];
        state.orders.push({
            id: Date.now(),
            nama: nama,
            items: items,
            total: total,
            status: "pending"
        });

        saveCloud();
        document.getElementById("namaPemesan").value = "";
        currentCart = {};
        alert("Pesanan berhasil disimpan!");
        renderKasir();
    }

    function renderRiwayatKasir() {
        let list = document.getElementById("listPesananKasir");
        list.innerHTML = "";
        (state.orders || []).slice().reverse().slice(0, 5).forEach(o => {
            list.innerHTML += `<div class="card"><b>${o.nama}</b> - Rp ${o.total.toLocaleString()} (${o.status})</div>`;
        });
    }

    // ================= DAPUR =================
    function renderDapur() {
        let list = document.getElementById("listPesananDapur");
        list.innerHTML = "";

        let pending = (state.orders || []).filter(o => o.status === "pending");
        document.getElementById("displayPendingCount").innerText = pending.length;

        pending.forEach(o => {
            list.innerHTML += `
                <div class="card">
                    <b>Pemesan: ${o.nama}</b><br>
                    ${o.items.map(i => "• " + i.name + " (" + i.qty + ")").join("<br>")}
                </div>`;
        });
    }

    // ================= PICKUP =================
    function renderPickup() {
        let list = document.getElementById("listPesananPickup");
        list.innerHTML = "";

        (state.orders || []).filter(o => o.status === "pending").forEach(o => {
            list.innerHTML += `
                <div class="card">
                    <h3>${o.nama}</h3>
                    <button class="btn-success" onclick="selesaiPesanan(${o.id})">Selesai / Sudah Diambil</button>
                </div>`;
        });
    }

    function selesaiPesanan(id) {
        let order = state.orders.find(o => o.id === id);
        if (order) {
            order.status = "selesai";
            saveCloud();
        }
    }

    // ================= BENDAHARA =================
    function renderBendahara() {
        let omset = 0;
        let keluar = 0;

        (state.orders || []).forEach(o => omset += o.total);
        (state.expenses || []).forEach(e => keluar += e.harga);

        let kas = omset - keluar;

        document.getElementById("benOmset").innerText = omset.toLocaleString();
        document.getElementById("benPengeluaran").innerText = keluar.toLocaleString();
        document.getElementById("benKas").innerText = kas.toLocaleString();
        document.getElementById("benLaba").innerText = kas.toLocaleString();
        document.getElementById("benBagiHasil").innerText = Math.floor(kas / 18).toLocaleString();

        renderPengeluaranList();
    }

    function switchBendaharaTab(tab) {
        document.getElementById("benDashboard").classList.add("hidden");
        document.getElementById("benBahanTab").classList.add("hidden");
        document.getElementById("benPengeluaranTab").classList.add("hidden");

        document.getElementById("btnTabDash").classList.remove("active");
        document.getElementById("btnTabBahan").classList.remove("active");
        document.getElementById("btnTabPengeluaran").classList.remove("active");

        if (tab === "dashboard") {
            document.getElementById("benDashboard").classList.remove("hidden");
            document.getElementById("btnTabDash").classList.add("active");
        } else if (tab === "bahan") {
            document.getElementById("benBahanTab").classList.remove("hidden");
            document.getElementById("btnTabBahan").classList.add("active");
        } else if (tab === "pengeluaran") {
            document.getElementById("benPengeluaranTab").classList.remove("hidden");
            document.getElementById("btnTabPengeluaran").classList.add("active");
        }
    }

    function tambahPengeluaran() {
        let nama = document.getElementById("namaPengeluaran").value.trim();
        let harga = Number(document.getElementById("hargaPengeluaran").value);

        if (!nama || harga <= 0) {
            alert("Isi nama barang dan nominal dengan benar!");
            return;
        }

        if (!state.expenses) state.expenses = [];
        state.expenses.push({ nama: nama, harga: harga });
        saveCloud();

        document.getElementById("namaPengeluaran").value = "";
        document.getElementById("hargaPengeluaran").value = "";
        renderBendahara();
    }

    function renderPengeluaranList() {
        let list = document.getElementById("listPengeluaran");
        list.innerHTML = "";
        (state.expenses || []).forEach(e => {
            list.innerHTML += `<div class="card"><b>${e.nama}</b>: Rp ${e.harga.toLocaleString()}</div>`;
        });
    }

    // ================= ADMIN =================
    function renderAdmin() {
        document.getElementById("statTotalOrder").innerText = (state.orders || []).length;
        document.getElementById("statStatusAcara").innerText = state.isFinished ? "SELESAI" : "BERJALAN";

        let adminStokList = document.getElementById("adminStokList");
        adminStokList.innerHTML = "";
        state.menus.forEach(m => {
            adminStokList.innerHTML += `<div style="display:flex; justify-style:space-between; margin-bottom:5px;"><span>${m.name}</span>: <b>${m.stock} Porsi</b></div>`;
        });
    }

    function toggleMarketStatus() {
        state.isFinished = !state.isFinished;
        saveCloud();
        renderAdmin();
    }

    // ================= DOWNLOAD FILE =================
    function downloadAppFile() {
        let file = new Blob([document.documentElement.outerHTML], { type: "text/html" });
        let a = document.createElement("a");
        a.href = URL.createObjectURL(file);
        a.download = "Market-Day-Rona-Arunika.html";
        a.click();
    }
</script>
</body>
</html>

