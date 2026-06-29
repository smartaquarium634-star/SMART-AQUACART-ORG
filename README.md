<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SMART AQUA CART</title>
    <style>
        /* === COLOR SCHEME & VARIABLES === */
        :root {
            --pine-green: #2B5B4D;
            --pine-green-hover: #1e4036;
            --soft-lavender: #E6E6FA;
            --linen-white: #F9F6F0;
            --text-dark: #2C3E50;
            --danger: #E74C3C;
        }

        /* === RESET & BASE STYLES === */
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: var(--linen-white);
            color: var(--text-dark);
            padding-bottom: 80px; /* Space for floating buttons */
        }

        /* === HEADER === */
        header {
            background-color: var(--pine-green);
            color: var(--linen-white);
            text-align: center;
            padding: 2rem 1rem;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
        }

        header h1 {
            font-size: 2rem;
            margin-bottom: 0.5rem;
            letter-spacing: 1px;
        }

        header p.tagline {
            font-size: 1rem;
            color: var(--soft-lavender);
            margin-bottom: 1rem;
            font-weight: bold;
        }

        header .details {
            font-size: 0.85rem;
            opacity: 0.9;
            line-height: 1.5;
        }

        /* === FILTER BUTTONS === */
        .filters {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 10px;
            padding: 20px 15px;
            background-color: var(--soft-lavender);
        }

        .filter-btn {
            background-color: var(--linen-white);
            color: var(--pine-green);
            border: 2px solid var(--pine-green);
            padding: 8px 16px;
            border-radius: 20px;
            cursor: pointer;
            font-weight: bold;
            transition: all 0.3s ease;
        }

        .filter-btn.active, .filter-btn:hover {
            background-color: var(--pine-green);
            color: var(--linen-white);
        }

        /* === PRODUCT GRID === */
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }

        .product-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(160px, 1fr));
            gap: 15px;
        }

        .product-card {
            background-color: #fff;
            border-radius: 12px;
            padding: 15px;
            text-align: center;
            box-shadow: 0 2px 8px rgba(0,0,0,0.08);
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            transition: transform 0.2s ease;
        }

        .product-card:hover {
            transform: translateY(-5px);
        }

        .product-image {
            width: 100%;
            height: 150px;
            object-fit: contain;
            border-radius: 8px;
            margin-bottom: 10px;
        }

        .product-title {
            font-size: 0.95rem;
            margin-bottom: 5px;
            flex-grow: 1;
        }

        .product-price {
            font-weight: bold;
            color: var(--pine-green);
            font-size: 1.1rem;
            margin-bottom: 10px;
        }

        .add-to-cart-btn {
            background-color: var(--pine-green);
            color: var(--linen-white);
            border: none;
            padding: 10px;
            border-radius: 8px;
            cursor: pointer;
            font-weight: bold;
            width: 100%;
            transition: background 0.3s ease;
        }

        .add-to-cart-btn:hover {
            background-color: var(--pine-green-hover);
        }

        /* === FLOATING BUTTONS === */
        .floating-btn {
            position: fixed;
            bottom: 20px;
            border-radius: 50px;
            padding: 12px 20px;
            color: white;
            font-weight: bold;
            box-shadow: 0 4px 10px rgba(0,0,0,0.2);
            cursor: pointer;
            z-index: 100;
            text-decoration: none;
            display: flex;
            align-items: center;
            gap: 8px;
            border: none;
            font-size: 1rem;
        }

        .wa-btn {
            left: 20px;
            background-color: #25D366; /* WhatsApp Green */
        }

        .cart-float-btn {
            right: 20px;
            background-color: var(--pine-green);
        }

        #cart-badge {
            background-color: var(--danger);
            color: white;
            border-radius: 50%;
            padding: 2px 8px;
            font-size: 0.85rem;
        }

        /* === CART MODAL === */
        .modal-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.6);
            display: flex;
            justify-content: center;
            align-items: center;
            z-index: 1000;
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.3s ease;
        }

        .modal-overlay.active {
            opacity: 1;
            pointer-events: all;
        }

        .cart-modal {
            background-color: var(--linen-white);
            width: 90%;
            max-width: 500px;
            max-height: 90vh;
            border-radius: 15px;
            display: flex;
            flex-direction: column;
            overflow: hidden;
            transform: translateY(20px);
            transition: transform 0.3s ease;
        }

        .modal-overlay.active .cart-modal {
            transform: translateY(0);
        }

        .cart-header {
            background-color: var(--pine-green);
            color: white;
            padding: 15px 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .close-btn {
            background: none;
            border: none;
            color: white;
            font-size: 1.5rem;
            cursor: pointer;
        }

        .cart-body {
            padding: 20px;
            overflow-y: auto;
            flex-grow: 1;
        }

        .cart-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid #ccc;
            padding: 10px 0;
        }

        .cart-item-info {
            flex-grow: 1;
            padding-right: 10px;
        }

        .cart-item-title {
            font-size: 0.9rem;
            font-weight: bold;
        }

        .cart-controls {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .qty-btn {
            background-color: var(--soft-lavender);
            border: none;
            width: 25px;
            height: 25px;
            border-radius: 5px;
            cursor: pointer;
            font-weight: bold;
        }

        .remove-btn {
            background: none;
            border: none;
            color: var(--danger);
            cursor: pointer;
            font-size: 1.2rem;
        }

        .cart-footer {
            padding: 20px;
            background-color: #fff;
            border-top: 1px solid #ddd;
        }

        .grand-total {
            font-size: 1.2rem;
            font-weight: bold;
            text-align: right;
            margin-bottom: 15px;
            color: var(--pine-green);
        }

        /* === CHECKOUT FORM === */
        .checkout-form {
            display: flex;
            flex-direction: column;
            gap: 10px;
        }

        .checkout-form input, .checkout-form textarea {
            width: 100%;
            padding: 10px;
            border: 1px solid #ccc;
            border-radius: 5px;
            font-size: 1rem;
        }

        .place-order-btn {
            background-color: var(--pine-green);
            color: white;
            border: none;
            padding: 15px;
            border-radius: 8px;
            font-size: 1.1rem;
            font-weight: bold;
            cursor: pointer;
            margin-top: 10px;
        }

        .place-order-btn:disabled {
            background-color: #95a5a6;
            cursor: not-allowed;
        }

        /* === SUCCESS MESSAGE === */
        #success-message {
            display: none;
            text-align: center;
            padding: 20px;
        }
        #success-message h2 { color: var(--pine-green); margin-bottom: 10px; }
        
        /* Toast Notification */
        .toast {
            position: fixed;
            top: 20px;
            left: 50%;
            transform: translateX(-50%);
            background-color: var(--pine-green);
            color: white;
            padding: 10px 20px;
            border-radius: 30px;
            opacity: 0;
            transition: opacity 0.3s ease;
            z-index: 2000;
            pointer-events: none;
        }
        .toast.show { opacity: 1; }

        @media (min-width: 768px) {
            .product-grid { grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); }
        }
    </style>
</head>
<body>

    <header>
        <h1>SMART AQUA CART</h1>
        <p class="tagline">PREMIUM QUALITY FISHES AND THEIR ACCESSORIES</p>
        <div class="details">
            <p>📍 KARAD, DIST- SATARA, MAHARASHTRA</p>
            <p>📞 7350039389 | ✉️ smartaquariumkarad634@gmail.com</p>
        </div>
    </header>

    <div class="filters" id="filter-container">
        </div>

    <div class="container">
        <div class="product-grid" id="product-grid">
            </div>
    </div>

    <a href="#" id="wa-link" class="floating-btn wa-btn" target="_blank" rel="noopener noreferrer">
        💬 WhatsApp
    </a>
    <button class="floating-btn cart-float-btn" onclick="toggleCart()">
        🛒 Cart <span id="cart-badge">0</span>
    </button>

    <div class="modal-overlay" id="cart-modal">
        <div class="cart-modal">
            <div class="cart-header">
                <h2>Your Order</h2>
                <button class="close-btn" onclick="toggleCart()">✖</button>
            </div>
            
            <div class="cart-body" id="cart-items-container">
                </div>

            <div class="cart-footer">
                <div class="grand-total">Total: ₹<span id="grand-total-amount">0</span></div>
                
                <form id="checkout-form" class="checkout-form">
                    <input type="text" id="cust-name" name="Name" placeholder="Full Name" required>
                    <input type="tel" id="cust-phone" name="Phone" placeholder="Phone Number" required>
                    <textarea id="cust-address" name="Address" rows="2" placeholder="Delivery Address" required></textarea>
                    <textarea id="cust-notes" name="Instructions" rows="1" placeholder="Special Instructions (Optional)"></textarea>
                    
                    <input type="hidden" name="Order_Summary" id="order-summary-hidden">
                    
                    <button type="submit" class="place-order-btn" id="submit-btn">Place Order</button>
                </form>

                <div id="success-message">
                    <h2>🎉 Order Placed!</h2>
                    <p>We will review your order and contact you shortly.</p>
                    <a href="#" id="wa-success-link" class="place-order-btn" style="display:inline-block; text-decoration:none; margin-top:15px; text-align:center;">
                        Confirm on WhatsApp
                    </a>
                </div>
            </div>
        </div>
    </div>

    <div class="toast" id="toast">Added to Cart</div>

    <script>
        /* === BUSINESS CONFIGURATION === */
        const CONFIG = {
            shopPhone: "917350039389", // Include country code (91 for India)
            formspreeId: "YOUR_FORM_ID_HERE" // <-- REPLACE THIS WITH YOUR FORMSPREE ID
        };

        // Set WhatsApp links dynamically
        document.getElementById('wa-link').href = `https://wa.me/${CONFIG.shopPhone}`;
        document.getElementById('wa-success-link').href = `https://wa.me/${CONFIG.shopPhone}?text=Hello!%20I%20just%20placed%20an%20order%20on%20your%20website.`;

        /* === PRODUCT DATA === */
        const products = [
            { id: 1, name: "Bluepet Aquarium Powerfilter 6000F", price: 320, category: "Filters", img: "https://i.ibb.co/4ZxR9JpS/1782745859148.webp" },
            { id: 2, name: "Bluepet Aquarium Powerfilter 1000F", price: 350, category: "Filters", img: "https://i.ibb.co/Z6D6DWRM/product-jpeg.jpg" },
            { id: 3, name: "Premium sponge filter XF-380", price: 250, category: "Filters", img: "https://i.ibb.co/Jjdm4N7b/g-Iz-Ozi-HU.webp" },
            { id: 4, name: "Premium Sponge Filter XF-280", price: 200, category: "Filters", img: "https://i.ibb.co/dJHDzpLN/71p4-Sso-Vvj-L.jpg" },
            { id: 5, name: "Aquarium Airpump For fishes", price: 200, category: "Filters", img: "https://i.ibb.co/rRgyjSwj/portable-aquarium-air-pump.jpg" },
            { id: 6, name: "6 in 1 Biological Sponge", price: 280, category: "Filters", img: "https://i.ibb.co/tPM0vQdL/1683465900149-SKU-0046-0.webp" },
            { id: 7, name: "Best Quality Siphon Pipe", price: 180, category: "Filters", img: "https://i.ibb.co/DHPpFDLN/51j0-X8-B5-KQL.jpg" },
            { id: 8, name: "Premium Colour Enhancing Royal arowana Food (100gm)", price: 250, category: "Fish Food", img: "https://i.ibb.co/HTmSKwCB/71c-OFRBmi-PL.jpg" },
            { id: 9, name: "Taiyo Turtle Food 250gm", price: 250, category: "Turtle Food", img: "https://i.ibb.co/ccnMLzTW/51yv-UMAh-P6-L-AC-UF1000-1000-QL80.jpg" },
            { id: 10, name: "Tokyo Gold turtle food 500gm", price: 350, category: "Turtle Food", img: "https://i.ibb.co/5Xc9t7DZ/7183b1-K6ah-L.jpg" },
            { id: 11, name: "Taiyo Pink Fish Food 1kg", price: 550, category: "Fish Food", img: "https://i.ibb.co/gbCY2zb9/61-Sf-T-xt-Uo-L.jpg" },
            { id: 12, name: "Taiyo Pink Fish Food 500gm", price: 350, category: "Fish Food", img: "https://i.ibb.co/ymJx94d5/Taiyo-Pink.png" },
            { id: 13, name: "Opalfin Premium Quality Ultrafine Fish food (100gm)", price: 120, category: "Fish Food", img: "https://i.ibb.co/M53dPDy9/IMG-20260629-214330.jpg" },
            { id: 14, name: "Opalfin Nutrimax Fish Food", price: 100, category: "Fish Food", img: "https://i.ibb.co/6Rbdg0JV/IMG-20260629-202101.jpg" },
            { id: 15, name: "Opalfin Xtrabite Fish Food Pellets 100gm", price: 120, category: "Fish Food", img: "https://i.ibb.co/M53dPDy9/IMG-20260629-214330.jpg" },
            { id: 16, name: "Opalfin Guppy Plus", price: 150, category: "Fish Food", img: "https://i.ibb.co/LDTmp86h/IMG-20260629-202123.jpg" },
            { id: 17, name: "Optimum Premium Fish Food 100gm", price: 80, category: "Fish Food", img: "https://i.ibb.co/HDtWZtK8/Untitleddesign-64-fb49fadc-f93d-47f9-ae9c-ccdd929f4e3c.png" }
        ];

        /* === STATE & INITIALIZATION === */
        let cart = JSON.parse(localStorage.getItem('smartAquaCart')) || [];
        let currentFilter = 'All';

        function init() {
            renderFilters();
            renderProducts();
            updateCartBadge();
        }

        /* === UI RENDERING === */
        function renderFilters() {
            const container = document.getElementById('filter-container');
            const categories = ['All', ...new Set(products.map(p => p.category))];
            
            container.innerHTML = categories.map(cat => `
                <button class="filter-btn ${currentFilter === cat ? 'active' : ''}" 
                        onclick="setFilter('${cat}')">
                    ${cat}
                </button>
            `).join('');
        }

        function setFilter(category) {
            currentFilter = category;
            renderFilters();
            renderProducts();
        }

        function renderProducts() {
            const grid = document.getElementById('product-grid');
            const filteredProducts = currentFilter === 'All' 
                ? products 
                : products.filter(p => p.category === currentFilter);

            grid.innerHTML = filteredProducts.map(p => `
                <div class="product-card">
                    <img src="${p.img}" alt="${p.name}" class="product-image" loading="lazy">
                    <h3 class="product-title">${p.name}</h3>
                    <div class="product-price">₹${p.price}</div>
                    <button class="add-to-cart-btn" onclick="addToCart(${p.id})">Add to Cart</button>
                </div>
            `).join('');
        }

        /* === CART LOGIC === */
        function addToCart(id) {
            const product = products.find(p => p.id === id);
            const existingItem = cart.find(item => item.id === id);

            if (existingItem) {
                existingItem.qty += 1;
            } else {
                cart.push({ ...product, qty: 1 });
            }

            saveCart();
            showToast();
        }

        function updateCartBadge() {
            const totalItems = cart.reduce((sum, item) => sum + item.qty, 0);
            document.getElementById('cart-badge').textContent = totalItems;
        }

        function saveCart() {
            localStorage.setItem('smartAquaCart', JSON.stringify(cart));
            updateCartBadge();
            renderCartItems();
        }

        function changeQty(id, delta) {
            const item = cart.find(i => i.id === id);
            if (item) {
                item.qty += delta;
                if (item.qty <= 0) {
                    cart = cart.filter(i => i.id !== id);
                }
                saveCart();
            }
        }

        function removeItem(id) {
            cart = cart.filter(i => i.id !== id);
            saveCart();
        }

        function toggleCart() {
            const modal = document.getElementById('cart-modal');
            modal.classList.toggle('active');
            if (modal.classList.contains('active')) {
                renderCartItems();
                document.getElementById('checkout-form').style.display = 'flex';
                document.getElementById('success-message').style.display = 'none';
            }
        }

        function renderCartItems() {
            const container = document.getElementById('cart-items-container');
            const submitBtn = document.getElementById('submit-btn');
            let grandTotal = 0;

            if (cart.length === 0) {
                container.innerHTML = '<p style="text-align:center; color:#7f8c8d;">Your cart is empty.</p>';
                submitBtn.disabled = true;
            } else {
                submitBtn.disabled = false;
                container.innerHTML = cart.map(item => {
                    const subtotal = item.price * item.qty;
                    grandTotal += subtotal;
                    return `
                        <div class="cart-item">
                            <div class="cart-item-info">
                                <div class="cart-item-title">${item.name}</div>
                                <div style="color:var(--pine-green); font-size:0.9rem;">₹${item.price} x ${item.qty} = ₹${subtotal}</div>
                            </div>
                            <div class="cart-controls">
                                <button class="qty-btn" onclick="changeQty(${item.id}, -1)">-</button>
                                <span>${item.qty}</span>
                                <button class="qty-btn" onclick="changeQty(${item.id}, 1)">+</button>
                                <button class="remove-btn" onclick="removeItem(${item.id})">🗑️</button>
                            </div>
                        </div>
                    `;
                }).join('');
            }

            document.getElementById('grand-total-amount').textContent = grandTotal;
        }

        function showToast() {
            const toast = document.getElementById('toast');
            toast.classList.add('show');
            setTimeout(() => toast.classList.remove('show'), 2000);
        }

        /* === FORM SUBMISSION LOGIC === */
        document.getElementById('checkout-form').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const submitBtn = document.getElementById('submit-btn');
            submitBtn.textContent = "Sending Order...";
            submitBtn.disabled = true;

            // 1. Compile the readable order summary
            let orderSummary = "=== NEW ORDER ===\n\n";
            let grandTotal = 0;
            
            cart.forEach(item => {
                const subtotal = item.price * item.qty;
                grandTotal += subtotal;
                orderSummary += `• ${item.name}\n  Qty: ${item.qty} | Price: ₹${item.price} | Subtotal: ₹${subtotal}\n\n`;
            });
            orderSummary += `GRAND TOTAL: ₹${grandTotal}\n`;
            
            document.getElementById('order-summary-hidden').value = orderSummary;

            // 2. Submit to Formspree via AJAX (so the page doesn't reload/redirect)
            const formData = new FormData(this);
            
            fetch(`https://formspree.io/f/${CONFIG.formspreeId}`, {
                method: 'POST',
                body: formData,
                headers: {
                    'Accept': 'application/json'
                }
            })
            .then(response => {
                if (response.ok) {
                    // Success: Clear cart and show message
                    cart = [];
                    saveCart();
                    this.reset();
                    this.style.display = 'none';
                    document.getElementById('cart-items-container').innerHTML = '';
                    document.getElementById('grand-total-amount').textContent = '0';
                    document.getElementById('success-message').style.display = 'block';
                } else {
                    alert("Oops! There was a problem submitting your order. Did you replace YOUR_FORM_ID_HERE in the code?");
                }
            })
            .catch(error => {
                alert("Oops! Network error. Please try again.");
            })
            .finally(() => {
                submitBtn.textContent = "Place Order";
                submitBtn.disabled = false;
            });
        });

        // Initialize App
        init();

    </script>
</body>
</html>
