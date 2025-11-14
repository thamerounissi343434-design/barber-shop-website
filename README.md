# barber-shop-website
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BARBER SHOP - متجر أدوات الحلاقة</title>
    <style>
        :root {
            --primary-dark: #0a0a0a;
            --secondary-dark: #1a1a1a;
            --accent-blue: #0066cc;
            --accent-yellow: #ffcc00;
            --text-light: #f0f0f0;
            --text-gray: #a0a0a0;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: var(--primary-dark);
            color: var(--text-light);
            line-height: 1.6;
        }
        
        header {
            background: linear-gradient(to right, var(--primary-dark), var(--secondary-dark));
            padding: 1rem 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            box-shadow: 0 4px 12px rgba(0, 102, 204, 0.2);
            position: sticky;
            top: 0;
            z-index: 100;
        }
        
        .logo {
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .logo-icon {
            width: 40px;
            height: 40px;
            background: var(--accent-blue);
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-weight: bold;
        }
        
        .logo-text {
            font-size: 1.5rem;
            font-weight: bold;
            background: linear-gradient(to right, var(--accent-blue), #4da6ff);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        
        nav ul {
            display: flex;
            list-style: none;
            gap: 1.5rem;
        }
        
        nav a {
            color: var(--text-light);
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s;
        }
        
        nav a:hover {
            color: var(--accent-blue);
        }
        
        .hero {
            background: linear-gradient(rgba(0, 0, 0, 0.7), rgba(0, 0, 0, 0.7)), url('https://images.unsplash.com/photo-1585747860715-2ba37e788b70?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2074&q=80');
            background-size: cover;
            background-position: center;
            height: 60vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 0 2rem;
        }
        
        .hero h1 {
            font-size: 3rem;
            margin-bottom: 1rem;
            background: linear-gradient(to right, var(--text-light), var(--accent-blue));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        
        .hero p {
            font-size: 1.2rem;
            max-width: 600px;
            color: var(--text-gray);
        }
        
        .products-section {
            padding: 4rem 2rem;
        }
        
        .section-title {
            text-align: center;
            margin-bottom: 3rem;
            font-size: 2rem;
            position: relative;
        }
        
        .section-title::after {
            content: '';
            position: absolute;
            bottom: -10px;
            left: 50%;
            transform: translateX(-50%);
            width: 80px;
            height: 3px;
            background: var(--accent-blue);
        }
        
        .products-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 2rem;
        }
        
        .product-card {
            background-color: var(--secondary-dark);
            border-radius: 12px;
            overflow: hidden;
            transition: transform 0.3s, box-shadow 0.3s;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.3);
        }
        
        .product-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 12px 20px rgba(0, 102, 204, 0.3);
        }
        
        .product-image {
            width: 100%;
            height: 200px;
            object-fit: cover;
        }
        
        .product-info {
            padding: 1.5rem;
        }
        
        .product-title {
            font-size: 1.2rem;
            margin-bottom: 0.5rem;
        }
        
        .product-description {
            color: var(--text-gray);
            font-size: 0.9rem;
            margin-bottom: 1rem;
        }
        
        .product-price {
            font-weight: bold;
            font-size: 1.2rem;
            color: var(--accent-blue);
            margin-bottom: 1rem;
        }
        
        .buy-btn {
            background-color: var(--accent-yellow);
            color: var(--primary-dark);
            border: none;
            padding: 0.8rem 1.5rem;
            border-radius: 6px;
            font-weight: bold;
            cursor: pointer;
            width: 100%;
            transition: background-color 0.3s;
        }
        
        .buy-btn:hover {
            background-color: #e6b800;
        }
        
        .orders-section {
            padding: 4rem 2rem;
            background-color: var(--secondary-dark);
            margin: 2rem 0;
            border-radius: 12px;
        }
        
        .orders-container {
            max-height: 500px;
            overflow-y: auto;
            margin-top: 2rem;
            border: 1px solid #333;
            border-radius: 8px;
            padding: 1rem;
        }
        
        .order-item {
            background-color: var(--primary-dark);
            padding: 1rem;
            margin-bottom: 1rem;
            border-radius: 8px;
            border-right: 4px solid var(--accent-blue);
        }
        
        .order-header {
            display: flex;
            justify-content: space-between;
            margin-bottom: 0.5rem;
        }
        
        .order-product {
            font-weight: bold;
            color: var(--accent-blue);
        }
        
        .order-time {
            color: var(--text-gray);
            font-size: 0.9rem;
        }
        
        .order-details {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 0.5rem;
            margin-top: 0.5rem;
        }
        
        .order-detail {
            font-size: 0.9rem;
        }
        
        .order-detail span {
            color: var(--text-gray);
        }
        
        .no-orders {
            text-align: center;
            color: var(--text-gray);
            padding: 2rem;
        }
        
        .password-modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.8);
            z-index: 1000;
            justify-content: center;
            align-items: center;
        }
        
        .password-content {
            background-color: var(--secondary-dark);
            border-radius: 12px;
            width: 90%;
            max-width: 400px;
            padding: 2rem;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
            text-align: center;
        }
        
        .password-form {
            margin-top: 1.5rem;
        }
        
        .password-input {
            width: 100%;
            padding: 0.8rem;
            border-radius: 6px;
            border: 1px solid #333;
            background-color: var(--primary-dark);
            color: var(--text-light);
            margin-bottom: 1rem;
            text-align: center;
            font-size: 1.1rem;
        }
        
        .password-btn {
            background-color: var(--accent-blue);
            color: white;
            border: none;
            padding: 0.8rem 1.5rem;
            border-radius: 6px;
            font-weight: bold;
            cursor: pointer;
            width: 100%;
            transition: background-color 0.3s;
        }
        
        .password-btn:hover {
            background-color: #0052a3;
        }
        
        .password-error {
            color: #ff4444;
            margin-top: 1rem;
            display: none;
        }
        
        .access-denied {
            text-align: center;
            padding: 2rem;
            color: var(--text-gray);
        }
        
        .login-btn {
            background-color: var(--accent-blue);
            color: white;
            border: none;
            padding: 0.8rem 1.5rem;
            border-radius: 6px;
            font-weight: bold;
            cursor: pointer;
            margin: 1rem auto;
            display: block;
            transition: background-color 0.3s;
        }
        
        .login-btn:hover {
            background-color: #0052a3;
        }
        
        .purchase-modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.8);
            z-index: 1000;
            justify-content: center;
            align-items: center;
        }
        
        .modal-content {
            background-color: var(--secondary-dark);
            border-radius: 12px;
            width: 90%;
            max-width: 500px;
            padding: 2rem;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
        }
        
        .modal-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 1.5rem;
        }
        
        .modal-title {
            font-size: 1.5rem;
        }
        
        .close-btn {
            background: none;
            border: none;
            color: var(--text-light);
            font-size: 1.5rem;
            cursor: pointer;
        }
        
        .form-group {
            margin-bottom: 1.2rem;
        }
        
        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            color: var(--text-gray);
        }
        
        .form-group input {
            width: 100%;
            padding: 0.8rem;
            border-radius: 6px;
            border: 1px solid #333;
            background-color: var(--primary-dark);
            color: var(--text-light);
        }
        
        .submit-btn {
            background-color: var(--accent-blue);
            color: white;
            border: none;
            padding: 0.8rem 1.5rem;
            border-radius: 6px;
            font-weight: bold;
            cursor: pointer;
            width: 100%;
            transition: background-color 0.3s;
        }
        
        .submit-btn:hover {
            background-color: #0052a3;
        }
        
        footer {
            background-color: var(--secondary-dark);
            padding: 3rem 2rem;
            text-align: center;
            margin-top: 4rem;
        }
        
        .footer-content {
            max-width: 1200px;
            margin: 0 auto;
        }
        
        .footer-logo {
            font-size: 1.8rem;
            font-weight: bold;
            margin-bottom: 1.5rem;
            background: linear-gradient(to right, var(--accent-blue), #4da6ff);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        
        .footer-links {
            display: flex;
            justify-content: center;
            gap: 2rem;
            margin-bottom: 2rem;
            flex-wrap: wrap;
        }
        
        .footer-links a {
            color: var(--text-gray);
            text-decoration: none;
            transition: color 0.3s;
        }
        
        .footer-links a:hover {
            color: var(--accent-blue);
        }
        
        .copyright {
            color: var(--text-gray);
            font-size: 0.9rem;
        }
        
        @media (max-width: 768px) {
            header {
                flex-direction: column;
                gap: 1rem;
            }
            
            nav ul {
                gap: 1rem;
            }
            
            .hero h1 {
                font-size: 2.2rem;
            }
            
            .products-grid {
                grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            }
            
            .order-details {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <header>
        <div class="logo">
            <div class="logo-icon">B</div>
            <div class="logo-text">BARBER SHOP</div>
        </div>
        <nav>
            <ul>
                <li><a href="#">الرئيسية</a></li>
                <li><a href="#products">المنتجات</a></li>
                <li><a href="#orders">الطلبات</a></li>
                <li><a href="#">اتصل بنا</a></li>
            </ul>
        </nav>
    </header>

    <section class="hero">
        <h1>أحدث منتجات آلة الحلاقة وبسعر جيد</h1>
        <p>اكتشف مجموعة واسعة من منتجات الحلاقة عالية الجودة والأدوات الاحترافية للحلاقين</p>
    </section>

    <section class="products-section" id="products">
        <h2 class="section-title">منتجاتنا المميزة</h2>
        <div class="products-grid">
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1600334089641-b1e0beb47b26?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80" alt="ماكينة حلاقة كهربائية" class="product-image">
                <div class="product-info">
                    <h3 class="product-title">ماكينة حلاقة كهربائية متطورة</h3>
                    <p class="product-description">ماكينة حلاقة لاسلكية بشفرات حادة وتقنية قص متقدمة لنتيجة مثالية.</p>
                    <div class="product-price">$89.99</div>
                    <button class="buy-btn" data-product="ماكينة حلاقة كهربائية متطورة">شراء</button>
                </div>
            </div>
            
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1621605815976-9f2c43bc9076?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80" alt="مقص حلاقة احترافي" class="product-image">
                <div class="product-info">
                    <h3 class="product-title">مقص حلاقة احترافي</h3>
                    <p class="product-description">مقص حلاقة فولاذي مقاوم للصدأ مع مقابض مريحة للاستخدام الطويل.</p>
                    <div class="product-price">$45.99</div>
                    <button class="buy-btn" data-product="مقص حلاقة احترافي">شراء</button>
                </div>
            </div>
            
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1594736797933-d0d69bc69c56?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80" alt="ماكينة حلاقة اللحية" class="product-image">
                <div class="product-info">
                    <h3 class="product-title">ماكينة تشذيب اللحية</h3>
                    <p class="product-description">ماكينة متعددة الاستخدامات لتشذيب وتنسيق اللحية بدقة عالية.</p>
                    <div class="product-price">$59.99</div>
                    <button class="buy-btn" data-product="ماكينة تشذيب اللحية">شراء</button>
                </div>
            </div>
            
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1595877244574-e90ce41ce089?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80" alt="مجموعة حلاقة كاملة" class="product-image">
                <div class="product-info">
                    <h3 class="product-title">مجموعة حلاقة كاملة</h3>
                    <p class="product-description">مجموعة متكاملة تحتوي على كل ما تحتاجه للحلاقة المنزلية المحترفة.</p>
                    <div class="product-price">$129.99</div>
                    <button class="buy-btn" data-product="مجموعة حلاقة كاملة">شراء</button>
                </div>
            </div>
        </div>
    </section>

    <section class="orders-section" id="orders">
        <h2 class="section-title">طلبات الزبائن</h2>
        
        <div id="loginInterface">
            <div class="access-denied">
                <p>هذا القسم محمي بكلمة سر. يرجى الدخول للمشاهدة.</p>
                <button class="login-btn" id="showPasswordModal">الدخول إلى الطلبات</button>
            </div>
        </div>
        
        <div id="ordersInterface" style="display: none;">
            <p style="text-align: center; color: var(--text-gray); margin-bottom: 1rem;">
                مرحباً! هنا يمكنك رؤية جميع طلبات الشراء التي يتم إرسالها من قبل الزبائن
            </p>
            <div class="orders-container" id="ordersContainer">
                <div class="no-orders" id="noOrders">لا توجد طلبات حتى الآن</div>
            </div>
            <button class="login-btn" id="logoutBtn" style="background-color: #ff4444; margin-top: 1rem;">تسجيل الخروج</button>
        </div>
    </section>

    <div class="password-modal" id="passwordModal">
        <div class="password-content">
            <h3 class="modal-title">الدخول إلى نظام الطلبات</h3>
            <p style="color: var(--text-gray); margin: 1rem 0;">أدخل كلمة السر للوصول إلى طلبات الزبائن</p>
            
            <form class="password-form" id="passwordForm">
                <input type="password" class="password-input" id="passwordInput" placeholder="أدخل كلمة السر" required>
                <button type="submit" class="password-btn">دخول</button>
                <div class="password-error" id="passwordError">
                    كلمة السر غير صحيحة! حاول مرة أخرى.
                </div>
            </form>
        </div>
    </div>

    <div class="purchase-modal" id="purchaseModal">
        <div class="modal-content">
            <div class="modal-header">
                <h3 class="modal-title">إتمام عملية الشراء</h3>
                <button class="close-btn" id="closeModal">&times;</button>
            </div>
            <form id="purchaseForm">
                <div class="form-group">
                    <label for="productName">المنتج المطلوب</label>
                    <input type="text" id="productName" readonly>
                </div>
                <div class="form-group">
                    <label for="state">الولاية</label>
                    <input type="text" id="state" required>
                </div>
                <div class="form-group">
                    <label for="firstName">الاسم</label>
                    <input type="text" id="firstName" required>
                </div>
                <div class="form-group">
                    <label for="lastName">اللقب</label>
                    <input type="text" id="lastName" required>
                </div>
                <div class="form-group">
                    <label for="phone">رقم الهاتف</label>
                    <input type="tel" id="phone" required>
                </div>
                <div class="form-group">
                    <label for="email">البريد الإلكتروني</label>
                    <input type="email" id="email" required>
                </div>
                <button type="submit" class="submit-btn">إرسال الطلب</button>
            </form>
        </div>
    </div>

    <footer>
        <div class="footer-content">
            <div class="footer-logo">BARBER SHOP</div>
            <div class="footer-links">
                <a href="#">الرئيسية</a>
                <a href="#products">المنتجات</a>
                <a href="#orders">الطلبات</a>
                <a href="#">اتصل بنا</a>
                <a href="#">الشروط والأحكام</a>
                <a href="#">سياسة الخصوصية</a>
            </div>
            <div class="copyright">
                &copy; 2023 BARBER SHOP. جميع الحقوق محفوظة.
            </div>
        </div>
    </footer>

    <script>
        const DEFAULT_PASSWORD = "1234";
        let orders = JSON.parse(localStorage.getItem('barberShopOrders')) || [];
        let isLoggedIn = localStorage.getItem('barberShopLoggedIn') === 'true';
        let currentPassword = localStorage.getItem('barberShopPassword') || DEFAULT_PASSWORD;
        
        const buyButtons = document.querySelectorAll('.buy-btn');
        const purchaseModal = document.getElementById('purchaseModal');
        const closeModal = document.getElementById('closeModal');
        const purchaseForm = document.getElementById('purchaseForm');
        const productNameInput = document.getElementById('productName');
        const ordersContainer = document.getElementById('ordersContainer');
        const noOrders = document.getElementById('noOrders');
        const passwordModal = document.getElementById('passwordModal');
        const passwordForm = document.getElementById('passwordForm');
        const passwordInput = document.getElementById('passwordInput');
        const passwordError = document.getElementById('passwordError');
        const showPasswordModal = document.getElementById('showPasswordModal');
        const loginInterface = document.getElementById('loginInterface');
        const ordersInterface = document.getElementById('ordersInterface');
        const logoutBtn = document.getElementById('logoutBtn');
        
        function initializeLoginState() {
            if (isLoggedIn) {
                showOrdersInterface();
            } else {
                showLoginInterface();
            }
        }
        
        function showLoginInterface() {
            loginInterface.style.display = 'block';
            ordersInterface.style.display = 'none';
            isLoggedIn = false;
            localStorage.setItem('barberShopLoggedIn', 'false');
        }
        
        function showOrdersInterface() {
            loginInterface.style.display = 'none';
            ordersInterface.style.display = 'block';
            isLoggedIn = true;
            localStorage.setItem('barberShopLoggedIn', 'true');
            updateOrdersDisplay();
        }
        
        function updateOrdersDisplay() {
            if (!isLoggedIn) return;
            
            if (orders.length === 0) {
                noOrders.style.display = 'block';
                ordersContainer.innerHTML = '<div class="no-orders" id="noOrders">لا توجد طلبات حتى الآن</div>';
                return;
            }
            
            noOrders.style.display = 'none';
            ordersContainer.innerHTML = '';
            
            orders.slice().reverse().forEach((order, index) => {
                const orderElement = document.createElement('div');
                orderElement.className = 'order-item';
                orderElement.innerHTML = `
                    <div class="order-header">
                        <div class="order-product">${order.productName}</div>
                        <div class="order-time">${order.timestamp}</div>
                    </div>
                    <div class="order-details">
                        <div class="order-detail"><span>الاسم:</span> ${order.firstName} ${order.lastName}</div>
                        <div class="order-detail"><span>الهاتف:</span> ${order.phone}</div>
                        <div class="order-detail"><span>البريد:</span> ${order.email}</div>
                        <div class="order-detail"><span>الولاية:</span> ${order.state}</div>
                    </div>
                `;
                ordersContainer.appendChild(orderElement);
            });
        }
        
        function saveOrder(orderData) {
            orders.push(orderData);
            localStorage.setItem('barberShopOrders', JSON.stringify(orders));
            if (isLoggedIn) {
                updateOrdersDisplay();
            }
        }
        
        showPasswordModal.addEventListener('click', function() {
            passwordModal.style.display = 'flex';
            passwordInput.value = '';
            passwordError.style.display = 'none';
        });
        
        passwordForm.addEventListener('submit', function(e) {
            e.preventDefault();
            const enteredPassword = passwordInput.value;
            
            if (enteredPassword === currentPassword) {
                passwordModal.style.display = 'none';
                showOrdersInterface();
            } else {
                passwordError.style.display = 'block';
                passwordInput.value = '';
                passwordInput.focus();
            }
        });
        
        logoutBtn.addEventListener('click', function() {
            showLoginInterface();
        });
        
        buyButtons.forEach(button => {
            button.addEventListener('click', function() {
                const productName = this.getAttribute('data-product');
                productNameInput.value = productName;
                purchaseModal.style.display = 'flex';
            });
        });
        
        closeModal.addEventListener('click', function() {
            purchaseModal.style.display = 'none';
        });
        
        window.addEventListener('click', function(event) {
            if (event.target === purchaseModal) {
                purchaseModal.style.display = 'none';
            }
            if (event.target === passwordModal) {
                passwordModal.style.display = 'none';
            }
        });
        
        purchaseForm.addEventListener('submit', function(e) {
            e.preventDefault();
            
            const formData = {
                state: document.getElementById('state').value,
                firstName: document.getElementById('firstName').value,
                lastName: document.getElementById('lastName').value,
                phone: document.getElementById('phone').value,
                email: document.getElementById('email').value,
                productName: document.getElementById('productName').value,
                timestamp: new Date().toLocaleString('ar-EG')
            };
            
            saveOrder(formData);
            
            alert(`شكراً لك ${formData.firstName} ${formData.lastName}!
تم استلام طلبك لشراء ${formData.productName} بنجاح.
سيتم التواصل معك على الرقم ${formData.phone} قريباً.`);
            
            purchaseModal.style.display = 'none';
            purchaseForm.reset();
        });
        
        document.addEventListener('DOMContentLoaded', function() {
            initializeLoginState();
            updateOrdersDisplay();
        });
        
        function changePassword() {
            const newPassword = prompt('أدخل كلمة السر الجديدة:');
            if (newPassword && newPassword.length >= 4) {
                currentPassword = newPassword;
                localStorage.setItem('barberShopPassword', newPassword);
                alert('تم تغيير كلمة السر بنجاح!');
            } else if (newPassword) {
                alert('كلمة السر يجب أن تكون 4 أحرف على الأقل!');
            }
        }
        
        function clearAllOrders() {
            if (confirm('هل تريد حذف جميع الطلبات؟')) {
                orders = [];
                localStorage.setItem('barberShopOrders', JSON.stringify(orders));
                if (isLoggedIn) {
                    updateOrdersDisplay();
                }
                alert('تم حذف جميع الطلبات بنجاح!');
            }
        }
        
        function createAdminButtons() {
            const adminBtn = document.createElement('button');
            adminBtn.textContent = 'تغيير كلمة السر';
            adminBtn.style.position = 'fixed';
            adminBtn.style.bottom = '70px';
            adminBtn.style.left = '20px';
            adminBtn.style.zIndex = '1000';
            adminBtn.style.padding = '10px 15px';
            adminBtn.style.background = '#0066cc';
            adminBtn.style.color = 'white';
            adminBtn.style.border = 'none';
            adminBtn.style.borderRadius = '5px';
            adminBtn.style.cursor = 'pointer';
            adminBtn.style.fontSize = '14px';
            adminBtn.style.display = 'none';
            adminBtn.id = 'adminBtn';
            
            adminBtn.addEventListener('click', changePassword);
            document.body.appendChild(adminBtn);
            
            const clearBtn = document.createElement('button');
            clearBtn.textContent = 'حذف جميع الطلبات';
            clearBtn.style.position = 'fixed';
            clearBtn.style.bottom = '20px';
            clearBtn.style.left = '20px';
            clearBtn.style.zIndex = '1000';
            clearBtn.style.padding = '10px 15px';
            clearBtn.style.background = '#ff4444';
            clearBtn.style.color = 'white';
            clearBtn.style.border = 'none';
            clearBtn.style.borderRadius = '5px';
            clearBtn.style.cursor = 'pointer';
            clearBtn.style.fontSize = '14px';
            clearBtn.style.display = 'none';
            clearBtn.id = 'clearBtn';
            
            clearBtn.addEventListener('click', clearAllOrders);
            document.body.appendChild(clearBtn);
        }
        
        document.addEventListener('keydown', function(e) {
            if (e.ctrlKey && e.altKey && e.key === 'm') {
                const adminBtn = document.getElementById('adminBtn');
                const clearBtn = document.getElementById('clearBtn');
                
                if (adminBtn.style.display === 'none') {
                    adminBtn.style.display = 'block';
                    clearBtn.style.display = 'block';
                    alert('تم تفعيل وضع الإدارة');
                } else {
                    adminBtn.style.display = 'none';
                    clearBtn.style.display = 'none';
                    alert('تم إخفاء وضع الإدارة');
                }
            }
        });
        
        createAdminButtons();
    </script>
</body>
</html>
