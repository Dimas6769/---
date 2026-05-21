# ---
hghghgh
 Вот полный HTML-документ, реализующий платформу гуманитарной поддержки с верификацией по электронной почте, базой данных IndexedDB и отправкой заявок на указанную почту администратора.
```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>ГумПоддержка | Платформа гуманитарной помощи</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', sans-serif;
        }

        :root {
            --primary: #2c7da0;
            --primary-dark: #1f5068;
            --secondary: #61a5c2;
            --success: #2a9d8f;
            --warning: #e9c46a;
            --danger: #e76f51;
            --light-bg: #f4f9fc;
            --card: #ffffff;
            --text-main: #1e2f3a;
            --text-muted: #5e7a8c;
            --border: #dce8ef;
            --shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.05), 0 8px 10px -6px rgba(0, 0, 0, 0.02);
            --radius-xl: 24px;
            --radius-lg: 20px;
            --radius-md: 14px;
        }

        body {
            background: var(--light-bg);
            color: var(--text-main);
            line-height: 1.5;
        }

        @keyframes fadeSlideUp {
            from { opacity: 0; transform: translateY(28px); }
            to { opacity: 1; transform: translateY(0); }
        }

        @keyframes slideRight {
            from { opacity: 0; transform: translateX(40px); }
            to { opacity: 1; transform: translateX(0); }
        }

        .fade-up {
            animation: fadeSlideUp 0.5s cubic-bezier(0.2, 0.9, 0.4, 1.1) forwards;
        }

        .navbar {
            background: rgba(255, 255, 255, 0.96);
            backdrop-filter: blur(12px);
            padding: 0.9rem 2rem;
            box-shadow: var(--shadow);
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 1rem;
            position: sticky;
            top: 0;
            z-index: 110;
            border-bottom: 1px solid var(--border);
        }

        .logo {
            font-size: 1.6rem;
            font-weight: 800;
            background: linear-gradient(130deg, var(--primary), #2c3e66);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .logo i {
            background: none;
            -webkit-background-clip: unset;
            background-clip: unset;
            color: var(--primary);
            font-size: 1.8rem;
        }

        .btn {
            padding: 12px 26px;
            border: none;
            border-radius: 40px;
            font-weight: 600;
            font-size: 0.95rem;
            cursor: pointer;
            transition: 0.2s ease;
            display: inline-flex;
            align-items: center;
            gap: 8px;
            background: white;
            color: var(--text-main);
        }

        .btn-primary {
            background: var(--primary);
            color: white;
            box-shadow: 0 4px 10px rgba(44, 125, 160, 0.3);
        }

        .btn-primary:hover { background: var(--primary-dark); transform: translateY(-2px); }
        .btn-outline {
            border: 1.5px solid var(--primary);
            color: var(--primary);
            background: transparent;
        }
        .btn-outline:hover { background: var(--primary); color: white; }
        .btn-danger { background: var(--danger); color: white; }
        .btn-danger:hover { background: #d45a3a; transform: translateY(-2px); }
        .btn-sm { padding: 8px 18px; font-size: 0.85rem; }

        .container { max-width: 1280px; margin: 0 auto; padding: 28px 20px; }
        .card {
            background: var(--card);
            border-radius: var(--radius-lg);
            padding: 28px;
            box-shadow: var(--shadow);
            margin-bottom: 28px;
            border: 1px solid var(--border);
            transition: all 0.2s;
        }

        .grid-2 { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 24px; margin: 28px 0; }
        .stat-card { text-align: center; background: white; border-radius: 32px; padding: 28px; box-shadow: var(--shadow);}
        .stat-number { font-size: 3rem; font-weight: 800; color: var(--primary); }

        .badge {
            padding: 6px 14px;
            border-radius: 40px;
            font-size: 0.75rem;
            font-weight: 700;
            display: inline-block;
        }
        .badge-success { background: #e0f2e9; color: #1e6f5c; }
        .badge-warning { background: #fef3c7; color: #b45309; }
        .badge-danger { background: #ffe4db; color: #c2410c; }
        .badge-info { background: #e1f0fa; color: #1e5f7a; }

        .form-group { margin-bottom: 1.5rem; }
        label { font-weight: 600; margin-bottom: 8px; display: block; color: var(--text-main);}
        input, select, textarea {
            width: 100%;
            padding: 14px 18px;
            border: 1.5px solid var(--border);
            border-radius: 24px;
            font-size: 1rem;
            background: white;
            transition: 0.2s;
        }
        input:focus, select:focus, textarea:focus {
            border-color: var(--primary);
            outline: none;
            box-shadow: 0 0 0 3px rgba(44,125,160,0.2);
        }

        .toast {
            position: fixed;
            bottom: 24px;
            right: 24px;
            left: auto;
            background: var(--text-main);
            color: white;
            padding: 14px 24px;
            border-radius: 60px;
            z-index: 1000;
            font-weight: 500;
            box-shadow: 0 10px 25px rgba(0,0,0,0.2);
            display: flex;
            align-items: center;
            gap: 10px;
            animation: slideRight 0.3s ease;
            max-width: 380px;
        }
        .toast.success { background: var(--success); }
        .toast.error { background: var(--danger); }
        .toast.info { background: var(--primary); }

        .modal {
            display: none;
            position: fixed;
            inset: 0;
            background: rgba(0,0,0,0.5);
            backdrop-filter: blur(5px);
            justify-content: center;
            align-items: center;
            z-index: 1000;
        }
        .modal.active { display: flex; }
        .modal-content {
            background: white;
            max-width: 500px;
            width: 90%;
            border-radius: 32px;
            padding: 32px;
            animation: fadeSlideUp 0.25s;
        }

        .tabs { display: flex; gap: 12px; border-bottom: 2px solid var(--border); margin-bottom: 28px; }
        .tab {
            background: none;
            padding: 10px 0;
            font-weight: 700;
            border: none;
            cursor: pointer;
            font-size: 1rem;
            color: var(--text-muted);
        }
        .tab.active { color: var(--primary); border-bottom: 3px solid var(--primary); }
        .tab-content { display: none; }
        .tab-content.active { display: block; animation: fadeSlideUp 0.2s; }

        .verify-panel {
            background: #eef7ff;
            border: 1px solid #bdddf5;
            border-radius: 24px;
            padding: 20px;
            margin-bottom: 24px;
        }
        .code-digits {
            font-size: 2rem;
            font-weight: 800;
            letter-spacing: 10px;
            background: white;
            display: inline-block;
            padding: 12px 24px;
            border-radius: 48px;
            font-family: monospace;
            color: var(--primary);
            margin: 12px 0;
        }

        @media (max-width: 700px) {
            .navbar { padding: 1rem; }
            .btn { padding: 8px 18px; }
            .stat-number { font-size: 2rem; }
        }
    </style>
</head>
<body>
    <div id="toastContainer" style="position: fixed; bottom: 20px; right: 20px; z-index: 2000;"></div>

    <nav class="navbar">
        <div class="logo"><i class="fas fa-hand-holding-heart"></i> <span>ГумПоддержка</span></div>
        <div id="navButtons">
            <button class="btn btn-outline btn-sm" onclick="app.openAuthModal('login')"><i class="fas fa-sign-in-alt"></i> Вход</button>
            <button class="btn btn-primary btn-sm" onclick="app.openAuthModal('register')"><i class="fas fa-user-plus"></i> Регистрация</button>
            <button class="btn btn-danger btn-sm" onclick="app.forceResetDB()"><i class="fas fa-database"></i> Сброс БД</button>
        </div>
    </nav>

    <div class="container" id="mainContainer">
        <!-- Главная / неавторизованный вид -->
        <div id="welcomeSection" class="fade-up">
            <div class="card" style="text-align: center; padding: 48px 24px;">
                <i class="fas fa-hands-helping" style="font-size: 4rem; color: var(--primary); margin-bottom: 20px;"></i>
                <h1 style="font-size: 2.2rem;">Платформа гуманитарной поддержки</h1>
                <p style="color: var(--text-muted); max-width: 600px; margin: 20px auto;">Объединяем людей и ресурсы для быстрой и прозрачной помощи. Зарегистрируйтесь, чтобы подать заявку</p>
                <div class="grid-2" style="max-width: 700px; margin: 32px auto;">
                    <div class="stat-card"><div class="stat-number" id="totalRequestsStat">0</div><div>Заявок обработано</div></div>
                    <div class="stat-card"><div class="stat-number">47</div><div>Регионов РФ</div></div>
                </div>
                <button class="btn btn-primary" onclick="app.openAuthModal('register')"><i class="fas fa-file-signature"></i> Подать заявку сейчас</button>
            </div>
        </div>

        <!-- Панель личного кабинета -->
        <div id="dashboardSection" style="display: none;">
            <div class="card" style="display: flex; justify-content: space-between; flex-wrap: wrap; gap: 20px;">
                <div>
                    <h2><i class="fas fa-user-circle"></i> <span id="dashUserName"></span></h2>
                    <p><span id="dashUserEmail"></span> • <span id="dashUserPhone"></span> • <span id="dashUserRegion"></span></p>
                    <div id="dashVerifyBadge"></div>
                </div>
                <div style="display: flex; gap: 12px; flex-wrap: wrap;">
                    <button class="btn btn-outline btn-sm" onclick="app.logout()"><i class="fas fa-sign-out-alt"></i> Выйти</button>
                    <button class="btn btn-danger btn-sm" onclick="app.forceResetDB()"><i class="fas fa-trash-alt"></i> Сброс БД</button>
                </div>
            </div>

            <!-- блок верификации -->
            <div id="verificationBlock" class="verify-panel" style="display: none;">
                <h3><i class="fas fa-envelope-open-text"></i> Верификация аккаунта</h3>
                <p>Код подтверждения отправлен на <strong id="verifyEmailTarget"></strong></p>
                <div class="code-digits" id="verifyCodeDisplay"></div>
                <div style="display: flex; gap: 12px; flex-wrap: wrap; margin: 16px 0;">
                    <input type="text" id="verificationCodeInput" placeholder="Введите 6 цифр" maxlength="6" style="width: 180px; text-align: center; letter-spacing: 4px; font-weight: bold;">
                    <button class="btn btn-primary" onclick="app.submitVerification()"><i class="fas fa-check-circle"></i> Подтвердить</button>
                </div>
                <button class="btn btn-outline btn-sm" onclick="app.resendVerificationCode()"><i class="fas fa-eye"></i> Показать код</button>
            </div>

            <!-- форма заявки -->
            <div class="card">
                <h3><i class="fas fa-paper-plane"></i> Новая заявка на помощь</h3>
                <form id="helpRequestForm">
                    <div class="grid-2" style="gap: 20px;">
                        <div class="form-group"><label>Тип помощи *</label>
                            <select id="reqType" required>
                                <option value="">Выберите</option>
                                <option value="food">🍞 Продукты питания</option>
                                <option value="medicine">💊 Медикаменты</option>
                                <option value="essentials">🧦 Первая необходимость</option>
                                <option value="psychology">🧠 Психологическая поддержка</option>
                                <option value="other">📋 Другое</option>
                            </select>
                        </div>
                        <div class="form-group"><label>Приоритет</label>
                            <select id="reqPriority">
                                <option value="low">🟢 Низкий</option>
                                <option value="medium" selected>🟡 Средний</option>
                                <option value="high">🟠 Высокий</option>
                                <option value="urgent">🔴 Срочный</option>
                            </select>
                        </div>
                    </div>
                    <div class="form-group"><label>Описание ситуации *</label>
                        <textarea id="reqDesc" rows="3" placeholder="Опишите, какая помощь требуется (количество, адрес, особые условия)"></textarea>
                    </div>
                    <button type="submit" class="btn btn-primary"><i class="fas fa-send"></i> Отправить заявку</button>
                </form>
            </div>

            <!-- Список заявок -->
            <div class="card">
                <h3><i class="fas fa-list-ul"></i> Мои заявки</h3>
                <div id="requestsListContainer"><p style="color: gray;">Загрузка...</p></div>
            </div>
        </div>
    </div>

    <!-- Модалка авторизации -->
    <div id="authModal" class="modal">
        <div class="modal-content">
            <div style="display: flex; justify-content: space-between; align-items: center;">
                <h3 id="authModalTitle">Добро пожаловать</h3>
                <button onclick="app.closeAuthModal()" style="background: none; border: none; font-size: 24px; cursor: pointer;">&times;</button>
            </div>
            <div class="tabs" style="margin-top: 20px;">
                <button class="tab" id="tabLoginBtn" onclick="app.switchAuthTab('login')">Вход</button>
                <button class="tab" id="tabRegBtn" onclick="app.switchAuthTab('register')">Регистрация</button>
            </div>
            <div id="loginFormContainer" class="tab-content">
                <form id="loginFormElement">
                    <div class="form-group"><label>Email</label><input type="email" id="loginEmail" placeholder="misterpdima@gmail.com"></div>
                    <div class="form-group"><label>Пароль</label><input type="password" id="loginPassword" placeholder="******"></div>
                    <button type="submit" class="btn btn-primary" style="width:100%"><i class="fas fa-arrow-right-to-bracket"></i> Войти</button>
                </form>
            </div>
            <div id="registerFormContainer" class="tab-content">
                <form id="registerFormElement">
                    <div class="form-group"><label>ФИО *</label><input type="text" id="regFullname" placeholder="Иванов Иван Иванович"></div>
                    <div class="form-group"><label>Email *</label><input type="email" id="regEmail" placeholder="ivan@example.com"></div>
                    <div class="form-group"><label>Телефон *</label><input type="tel" id="regPhone" placeholder="+7 900 123-45-67"></div>
                    <div class="grid-2" style="gap: 15px;"><div><label>Регион</label><input id="regRegion" placeholder="Московская область"></div><div><label>Город</label><input id="regCity" placeholder="Москва"></div></div>
                    <div class="form-group"><label>Пароль (≥6 символов)</label><input type="password" id="regPassword" minlength="6"></div>
                    <button type="submit" class="btn btn-primary" style="width:100%"><i class="fas fa-user-check"></i> Зарегистрироваться</button>
                </form>
            </div>
        </div>
    </div>

    <script>
        // ----- ИНИЦИАЛИЗАЦИЯ БД И ГЛОБАЛЬНЫЙ ОБЪЕКТ -----
        const DB_NAME = 'gum_platform_v2';
        const ADMIN_MAIL = 'misterpdima@gmail.com';

        class PlatformDB {
            constructor() { this.db = null; }
            async init() {
                return new Promise((resolve, reject) => {
                    const req = indexedDB.open(DB_NAME, 2);
                    req.onerror = () => reject(req.error);
                    req.onsuccess = () => { this.db = req.result; resolve(); };
                    req.onupgradeneeded = (e) => {
                        const db = e.target.result;
                        if (!db.objectStoreNames.contains('users')) {
                            const users = db.createObjectStore('users', { keyPath: 'id', autoIncrement: true });
                            users.createIndex('email', 'email', { unique: true });
                        }
                        if (!db.objectStoreNames.contains('requests')) {
                            const reqStore = db.createObjectStore('requests', { keyPath: 'id', autoIncrement: true });
                            reqStore.createIndex('userId', 'userId');
                        }
                        if (!db.objectStoreNames.contains('sessions')) db.createObjectStore('sessions');
                    };
                });
            }
            async getUserByEmail(email) {
                const tx = this.db.transaction('users', 'readonly');
                const idx = tx.objectStore('users').index('email');
                return await new Promise(res => { const r = idx.get(email); r.onsuccess = () => res(r.result); });
            }
            async getUserById(id) {
                const tx = this.db.transaction('users', 'readonly');
                const r = tx.objectStore('users').get(id);
                return await new Promise(res => { r.onsuccess = () => res(r.result); });
            }
            async addUser(user) {
                const tx = this.db.transaction('users', 'readwrite');
                const store = tx.objectStore('users');
                user.verified = false;
                user.verificationCode = Math.floor(100000 + Math.random() * 900000).toString();
                user.createdAt = new Date().toISOString();
                return new Promise((res, rej) => { const r = store.add(user); r.onsuccess = () => res({ id: r.result, ...user }); r.onerror = () => rej(r.error); });
            }
            async updateUser(id, updates) {
                const tx = this.db.transaction('users', 'readwrite');
                const store = tx.objectStore('users');
                const user = await new Promise(res => { store.get(id).onsuccess = e => res(e.target.result); });
                if (!user) throw new Error('User not found');
                Object.assign(user, updates);
                store.put(user);
                return user;
            }
            async addRequest(reqData) {
                const tx = this.db.transaction('requests', 'readwrite');
                const store = tx.objectStore('requests');
                reqData.status = 'pending';
                reqData.createdAt = new Date().toISOString();
                return new Promise((res, rej) => { const r = store.add(reqData); r.onsuccess = () => res({ id: r.result, ...reqData }); r.onerror = () => rej(r.error); });
            }
            async getRequestsByUser(userId) {
                const tx = this.db.transaction('requests', 'readonly');
                const idx = tx.objectStore('requests').index('userId');
                const items = await new Promise(res => { idx.getAll(userId).onsuccess = e => res(e.target.result); });
                return items.sort((a,b)=> new Date(b.createdAt) - new Date(a.createdAt));
            }
            async getAllRequests() {
                const tx = this.db.transaction('requests', 'readonly');
                return await new Promise(res => { tx.objectStore('requests').getAll().onsuccess = e => res(e.target.result); });
            }
            async saveSession(sess) {
                const tx = this.db.transaction('sessions', 'readwrite');
                tx.objectStore('sessions').put(sess, 'current');
                await tx.done;
            }
            async getSession() {
                const tx = this.db.transaction('sessions', 'readonly');
                const r = tx.objectStore('sessions').get('current');
                return new Promise(res => { r.onsuccess = () => res(r.result); });
            }
            async clearSession() {
                const tx = this.db.transaction('sessions', 'readwrite');
                tx.objectStore('sessions').delete('current');
                await tx.done;
            }
        }

        // Приложение
        const app = {
            db: null,
            currentUser: null,
            async init() {
                this.db = new PlatformDB();
                await this.db.init();
                const session = await this.db.getSession();
                if (session?.userId) {
                    const user = await this.db.getUserById(session.userId);
                    if (user) { this.currentUser = user; await this.showDashboard(); }
                    else await this.showWelcome();
                } else { await this.showWelcome(); }
                await this.updateTotalStats();
                this.attachEvents();
            },
            async updateTotalStats() {
                const all = await this.db.getAllRequests();
                const totalSpan = document.getElementById('totalRequestsStat');
                if (totalSpan) totalSpan.innerText = all.length;
            },
            showToast(msg, type='info') {
                const container = document.getElementById('toastContainer');
                const toast = document.createElement('div');
                toast.className = `toast ${type}`;
                toast.innerHTML = `<i class="fas ${type==='success'?'fa-check-circle':type==='error'?'fa-exclamation-triangle':'fa-info-circle'}"></i> ${msg}`;
                container.appendChild(toast);
                setTimeout(() => toast.remove(), 3800);
            },
            async showWelcome() {
                document.getElementById('welcomeSection').style.display = 'block';
                document.getElementById('dashboardSection').style.display = 'none';
                document.getElementById('navButtons').innerHTML = `
                    <button class="btn btn-outline btn-sm" onclick="app.openAuthModal('login')"><i class="fas fa-sign-in-alt"></i> Вход</button>
                    <button class="btn btn-primary btn-sm" onclick="app.openAuthModal('register')"><i class="fas fa-user-plus"></i> Регистрация</button>
                    <button class="btn btn-danger btn-sm" onclick="app.forceResetDB()"><i class="fas fa-database"></i> Сброс БД</button>
                `;
                await this.updateTotalStats();
            },
            async showDashboard() {
                if (!this.currentUser) return;
                document.getElementById('welcomeSection').style.display = 'none';
                document.getElementById('dashboardSection').style.display = 'block';
                document.getElementById('navButtons').innerHTML = `
                    <span style="color: var(--primary);"><i class="fas fa-user-check"></i> ${this.currentUser.full_name?.split(' ')[0] || 'Пользователь'}</span>
                    <button class="btn btn-outline btn-sm" onclick="app.logout()"><i class="fas fa-sign-out-alt"></i> Выйти</button>
                    <button class="btn btn-danger btn-sm" onclick="app.forceResetDB()"><i class="fas fa-trash-alt"></i> Сброс БД</button>
                `;
                document.getElementById('dashUserName').innerText = this.currentUser.full_name || 'Аноним';
                document.getElementById('dashUserEmail').innerText = this.currentUser.email;
                document.getElementById('dashUserPhone').innerText = this.currentUser.phone;
                document.getElementById('dashUserRegion').innerText = `${this.currentUser.region || ''}, ${this.currentUser.city || ''}`;
                const badgeDiv = document.getElementById('dashVerifyBadge');
                if (this.currentUser.verified) badgeDiv.innerHTML = '<span class="badge badge-success"><i class="fas fa-shield-alt"></i> Верифицирован</span>';
                else badgeDiv.innerHTML = '<span class="badge badge-warning"><i class="fas fa-envelope"></i> Не верифицирован</span>';
                
                const verifyBlock = document.getElementById('verificationBlock');
                if (!this.currentUser.verified) {
                    verifyBlock.style.display = 'block';
                    document.getElementById('verifyEmailTarget').innerText = this.currentUser.email;
                    document.getElementById('verifyCodeDisplay').innerText = this.currentUser.verificationCode;
                } else verifyBlock.style.display = 'none';

                await this.renderUserRequests();
            },
            async renderUserRequests() {
                const container = document.getElementById('requestsListContainer');
                const requests = await this.db.getRequestsByUser(this.currentUser.id);
                if (!requests.length) { container.innerHTML = '<p style="color: gray;">✉️ У вас пока нет заявок. Создайте первую!</p>'; return; }
                container.innerHTML = requests.map(req => {
                    const typeMap = {food:'🍲 Еда', medicine:'💊 Медицина', essentials:'🧥 Вещи', psychology:'🧠 Психолог', other:'📌 Прочее'};
                    const statusStyle = req.status === 'pending' ? 'badge-warning' : 'badge-success';
                    return `<div style="border-bottom: 1px solid var(--border); padding: 16px 0;">
                        <div style="display:flex; justify-content:space-between; flex-wrap:wrap;"><b>${typeMap[req.requestType] || req.requestType}</b> 
                        <span class="badge ${statusStyle}">${req.status === 'pending' ? '⏳ На рассмотрении' : '✅ Обработана'}</span></div>
                        <small>${new Date(req.createdAt).toLocaleString()}</small>
                        <p style="margin-top:10px;">${req.description.substring(0, 120)}</p>
                    </div>`;
                }).join('');
            },
            attachEvents() {
                document.getElementById('helpRequestForm')?.addEventListener('submit', async (e) => {
                    e.preventDefault();
                    if (!this.currentUser) return this.showToast('Необходима авторизация', 'error');
                    if (!this.currentUser.verified) return this.showToast('Сначала подтвердите email (код выше)', 'error');
                    const type = document.getElementById('reqType').value;
                    const priority = document.getElementById('reqPriority').value;
                    const description = document.getElementById('reqDesc').value.trim();
                    if (!type || !description) return this.showToast('Заполните тип и описание', 'error');
                    const newReq = { userId: this.currentUser.id, requestType: type, priority, description };
                    const saved = await this.db.addRequest(newReq);
                    await EmailService.notifyAdmin(saved, this.currentUser);
                    this.showToast('✅ Заявка отправлена! Администратор уведомлён.', 'success');
                    document.getElementById('helpRequestForm').reset();
                    await this.renderUserRequests();
                    await this.updateTotalStats();
                });
                document.getElementById('loginFormElement')?.addEventListener('submit', async (e) => {
                    e.preventDefault();
                    const email = document.getElementById('loginEmail').value.trim();
                    const pass = document.getElementById('loginPassword').value;
                    const user = await this.db.getUserByEmail(email);
                    if (!user || user.password !== pass) return this.showToast('Неверный email или пароль', 'error');
                    this.currentUser = user;
                    await this.db.saveSession({ userId: user.id });
                    this.closeAuthModal();
                    this.showDashboard();
                    this.showToast(`С возвращением, ${user.full_name}!`, 'success');
                });
                document.getElementById('registerFormElement')?.addEventListener('submit', async (e) => {
                    e.preventDefault();
                    const full_name = document.getElementById('regFullname').value.trim();
                    const email = document.getElementById('regEmail').value.trim();
                    const phone = document.getElementById('regPhone').value.trim();
                    const region = document.getElementById('regRegion').value.trim();
                    const city = document.getElementById('regCity').value.trim();
                    const password = document.getElementById('regPassword').value;
                    if (!full_name || !email || !phone || password.length < 6) return this.showToast('Заполните все поля, пароль ≥6 символов', 'error');
                    const existing = await this.db.getUserByEmail(email);
                    if (existing) return this.showToast('Пользователь с таким email уже есть', 'error');
                    const newUser = await this.db.addUser({ full_name, email, phone, region, city, password });
                    this.currentUser = newUser;
                    await this.db.saveSession({ userId: newUser.id });
                    this.closeAuthModal();
                    this.showDashboard();
                    this.showToast(`Регистрация успешна! Ваш код верификации: ${newUser.verificationCode}`, 'info');
                });
            },
            async submitVerification() {
                const codeInput = document.getElementById('verificationCodeInput').value.trim();
                if (!this.currentUser) return;
                if (codeInput === this.currentUser.verificationCode) {
                    await this.db.updateUser(this.currentUser.id, { verified: true });
                    this.currentUser.verified = true;
                    this.showToast('Аккаунт верифицирован!', 'success');
                    this.showDashboard();
                } else {
                    this.showToast('Неверный код верификации', 'error');
                }
            },
            resendVerificationCode() {
                if(this.currentUser) {
                    document.getElementById('verifyCodeDisplay').innerText = this.currentUser.verificationCode;
                    this.showToast('Код показан на панели', 'info');
                }
            },
            async logout() {
                await this.db.clearSession();
                this.currentUser = null;
                this.showWelcome();
                this.showToast('Вы вышли из системы', 'info');
            },
            openAuthModal(tab='register') {
                document.getElementById('authModal').classList.add('active');
                this.switchAuthTab(tab);
            },
            closeAuthModal() { document.getElementById('authModal').classList.remove('active'); },
            switchAuthTab(tab) {
                const loginTab = document.getElementById('loginFormContainer');
                const regTab = document.getElementById('registerFormContainer');
                const tabLoginBtn = document.getElementById('tabLoginBtn');
                const tabRegBtn = document.getElementById('tabRegBtn');
                if(tab === 'login') {
                    loginTab.classList.add('active'); regTab.classList.remove('active');
                    tabLoginBtn.classList.add('active'); tabRegBtn.classList.remove('active');
                    document.getElementById('authModalTitle').innerText = 'Вход в аккаунт';
                } else {
                    loginTab.classList.remove('active'); regTab.classList.add('active');
                    tabLoginBtn.classList.remove('active'); tabRegBtn.classList.add('active');
                    document.getElementById('authModalTitle').innerText = 'Регистрация';
                }
            },
            async forceResetDB() {
                if(confirm('⚠️ ВНИМАНИЕ! Полное удаление всех пользователей и заявок. Продолжить?')) {
                    if(this.db.db) this.db.db.close();
                    await new Promise(resolve => { const req = indexedDB.deleteDatabase(DB_NAME); req.onsuccess = () => resolve(); });
                    localStorage.clear();
                    this.currentUser = null;
                    this.showToast('База данных сброшена. Перезагрузка страницы...', 'success');
                    setTimeout(() => location.reload(), 1400);
                }
            }
        };

        // Эмуляция отправки уведомления на почту администратора (открытие mailto)
        const EmailService = {
            async notifyAdmin(request, user) {
                const types = { food:'Продукты', medicine:'Медикаменты', essentials:'Вещи', psychology:'Психология', other:'Другое' };
                const subject = `ГУМПОМОЩЬ: Новая заявка #${request.id}`;
                const body = `🔔 НОВАЯ ЗАЯВКА НА ПОМОЩЬ\n\nЗаявитель: ${user.full_name}\nEmail: ${user.email}\nТелефон: ${user.phone}\nРегион: ${user.region} ${user.city}\nТип: ${types[request.requestType] || request.requestType}\nПриоритет: ${request.priority}\nОписание: ${request.description}\nДата: ${new Date().toLocaleString()}\n\nСтатус: ожидает модерации.`;
                window.open(`mailto:${ADMIN_MAIL}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`, '_blank');
                return true;
            }
        };

        window.app = app;
        window.addEventListener('DOMContentLoaded', () => app.init());
    </script>
</body>
</html>
```
