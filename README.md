# LUXE
LUXE — Redefining Modern Luxury  Step into the world of LUXE, where timeless sophistication meets contemporary fashion.Whether you’re elevating your wardrobe or seeking inspiration, LUXE is your destination for effortless glamour and modern prestige.  LUXE — Because luxury isn’t a label, it’s a lifestyle.
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>LUXE - Fashion Store</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
        }
        .product-img {
            transition: transform 0.3s ease;
        }
        .product-card:hover .product-img {
            transform: scale(1.05);
        }
        .cart-overlay {
            animation: fadeIn 0.3s ease;
        }
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }
        .cart-panel {
            animation: slideIn 0.3s ease;
        }
        @keyframes slideIn {
            from { transform: translateX(100%); }
            to { transform: translateX(0); }
        }
    </style>
</head>
<body class="bg-gray-50">
    <!-- Header -->
    <header class="bg-white shadow-sm sticky top-0 z-50">
        <div class="max-w-7xl mx-auto px-4 py-4 flex items-center justify-between">
            <h1 class="text-3xl font-bold cursor-pointer" onclick="showStore()">LUXE</h1>
            <button onclick="toggleCart()" class="relative p-2 hover:bg-gray-100 rounded-full transition">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z" />
                </svg>
                <span id="cart-badge" class="absolute -top-1 -right-1 bg-black text-white text-xs w-5 h-5 rounded-full flex items-center justify-center hidden">0</span>
            </button>
        </div>
    </header>

    <!-- Main Store -->
    <div id="store-view" class="max-w-7xl mx-auto px-4 py-8">
        <div class="mb-8">
            <h2 class="text-4xl font-bold mb-2">New Arrivals</h2>
            <p class="text-gray-600">Discover the latest trends in fashion</p>
        </div>

        <div id="products-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6"></div>
    </div>

    <!-- Shopping Cart Overlay -->
    <div id="cart-overlay" class="fixed inset-0 bg-black bg-opacity-50 z-50 hidden cart-overlay" onclick="closeCart()">
        <div class="flex justify-end h-full">
            <div class="bg-white w-full max-w-md h-full overflow-y-auto cart-panel" onclick="event.stopPropagation()">
                <div class="p-6">
                    <div class="flex items-center justify-between mb-6">
                        <h2 class="text-2xl font-bold">Shopping Cart</h2>
                        <button onclick="closeCart()" class="p-2 hover:bg-gray-100 rounded-full transition">
                            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
                            </svg>
                        </button>
                    </div>

                    <div id="cart-items"></div>

                    <div id="cart-summary" class="hidden">
                        <div class="border-t pt-4 space-y-2 mb-6">
                            <div class="flex justify-between text-lg">
                                <span>Subtotal</span>
                                <span class="font-semibold" id="cart-subtotal">$0.00</span>
                            </div>
                            <div class="flex justify-between text-sm text-gray-600">
                                <span>Shipping</span>
                                <span class="text-green-600 font-semibold">FREE</span>
                            </div>
                            <div class="flex justify-between text-2xl font-bold border-t pt-2">
                                <span>Total</span>
                                <span id="cart-total">$0.00</span>
                            </div>
                        </div>

                        <button onclick="showCheckout()" class="w-full bg-black text-white py-4 rounded-lg font-bold text-lg hover:bg-gray-800 transition">
                            Proceed to Checkout
                        </button>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Checkout View -->
    <div id="checkout-view" class="hidden min-h-screen bg-gray-50 py-8 px-4">
        <div class="max-w-4xl mx-auto">
            <button onclick="backToCart()" class="mb-6 text-gray-600 hover:text-gray-800 flex items-center gap-2">
                ← Back to Cart
            </button>
            
            <div class="grid md:grid-cols-2 gap-8">
                <div class="bg-white rounded-xl shadow-lg p-6">
                    <h2 class="text-2xl font-bold mb-6">Checkout</h2>
                    
                    <div class="space-y-4">
                        <div>
                            <label class="block text-sm font-semibold text-gray-700 mb-2">Full Name</label>
                            <input type="text" id="input-name" class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-black focus:border-transparent">
                        </div>
                        
                        <div>
                            <label class="block text-sm font-semibold text-gray-700 mb-2">Email</label>
                            <input type="email" id="input-email" class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-black focus:border-transparent">
                        </div>
                        
                        <div>
                            <label class="block text-sm font-semibold text-gray-700 mb-2">Address</label>
                            <input type="text" id="input-address" class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-black focus:border-transparent">
                        </div>
                        
                        <div class="grid grid-cols-2 gap-4">
                            <div>
                                <label class="block text-sm font-semibold text-gray-700 mb-2">City</label>
                                <input type="text" id="input-city" class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-black focus:border-transparent">
                            </div>
                            <div>
                                <label class="block text-sm font-semibold text-gray-700 mb-2">ZIP Code</label>
                                <input type="text" id="input-zip" class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-black focus:border-transparent">
                            </div>
                        </div>
                        
                        <div class="border-t pt-6 mt-6">
                            <h3 class="font-bold text-lg mb-4 flex items-center gap-2">
                                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 10h18M7 15h1m4 0h1m-7 4h12a3 3 0 003-3V8a3 3 0 00-3-3H6a3 3 0 00-3 3v8a3 3 0 003 3z" />
                                </svg>
                                Payment Information
                            </h3>
                            
                            <div>
                                <label class="block text-sm font-semibold text-gray-700 mb-2">Card Number</label>
                                <input type="text" id="input-card" placeholder="1234 5678 9012 3456" maxlength="19" class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-black focus:border-transparent">
                            </div>
                            
                            <div class="grid grid-cols-2 gap-4 mt-4">
                                <div>
                                    <label class="block text-sm font-semibold text-gray-700 mb-2">Expiry</label>
                                    <input type="text" id="input-expiry" placeholder="MM/YY" maxlength="5" class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-black focus:border-transparent">
                                </div>
                                <div>
                                    <label class="block text-sm font-semibold text-gray-700 mb-2">CVV</label>
                                    <input type="text" id="input-cvv" placeholder="123" maxlength="3" class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-black focus:border-transparent">
                                </div>
                            </div>
                        </div>
                        
                        <button onclick="completePurchase()" class="w-full bg-black text-white py-4 rounded-lg font-bold text-lg hover:bg-gray-800 transition mt-6">
                            Complete Purchase - <span id="checkout-total">$0.00</span>
                        </button>
                        
                        <div class="flex items-center justify-center gap-4 text-sm text-gray-500 mt-4">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z" />
                            </svg>
                            <span>Secure SSL encrypted payment</span>
                        </div>
                    </div>
                </div>
                
                <div>
                    <div class="bg-white rounded-xl shadow-lg p-6 sticky top-8">
                        <h3 class="font-bold text-lg mb-4">Order Summary</h3>
                        
                        <div id="checkout-items" class="space-y-3 mb-6"></div>
                        
                        <div class="border-t pt-4 space-y-2">
                            <div class="flex justify-between text-sm">
                                <span>Subtotal</span>
                                <span id="checkout-subtotal">$0.00</span>
                            </div>
                            <div class="flex justify-between text-sm">
                                <span>Shipping</span>
                                <span class="text-green-600">FREE</span>
                            </div>
                            <div class="flex justify-between font-bold text-lg border-t pt-2">
                                <span>Total</span>
                                <span id="checkout-total-2">$0.00</span>
                            </div>
                        </div>
                        
                        <div class="mt-6 bg-gray-50 rounded-lg p-4 text-sm text-gray-600 flex items-start gap-3">
                            <svg class="w-5 h-5 flex-shrink-0 mt-0.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path d="M9 17a2 2 0 11-4 0 2 2 0 014 0zM19 17a2 2 0 11-4 0 2 2 0 014 0z" />
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 16V6a1 1 0 00-1-1H4a1 1 0 00-1 1v10a1 1 0 001 1h1m8-1a1 1 0 01-1 1H9m4-1V8a1 1 0 011-1h2.586a1 1 0 01.707.293l3.414 3.414a1 1 0 01.293.707V16a1 1 0 01-1 1h-1m-6-1a1 1 0 001 1h1M5 17a2 2 0 104 0m-4 0a2 2 0 114 0m6 0a2 2 0 104 0m-4 0a2 2 0 114 0" />
                            </svg>
                            <span>Free standard shipping on all orders. Delivery in 2-3 business days.</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Success View -->
    <div id="success-view" class="hidden min-h-screen bg-gradient-to-br from-green-50 to-emerald-100 flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl shadow-2xl p-8 max-w-md w-full text-center">
            <div class="w-20 h-20 bg-green-500 rounded-full flex items-center justify-center mx-auto mb-6">
                <svg class="w-10 h-10 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="3" d="M5 13l4 4L19 7" />
                </svg>
            </div>
            <h2 class="text-3xl font-bold text-gray-800 mb-4">Order Confirmed!</h2>
            <p class="text-gray-600 mb-6">Thank you for your purchase. Your order will be shipped within 2-3 business days.</p>
            <button onclick="continueShopping()" class="bg-black text-white px-8 py-3 rounded-full font-semibold hover:bg-gray-800 transition">
                Continue Shopping
            </button>
        </div>
    </div>

    <script>
        const products = [
            { id: 1, name: 'Classic White Tee', price: 29.99, image: 'https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?w=400&h=500&fit=crop', category: 'Tops' },
            { id: 2, name: 'Denim Jacket', price: 89.99, image: 'https://images.unsplash.com/photo-1551028719-00167b16eac5?w=400&h=500&fit=crop', category: 'Outerwear' },
            { id: 3, name: 'Summer Dress', price: 69.99, image: 'https://images.unsplash.com/photo-1595777457583-95e059d581b8?w=400&h=500&fit=crop', category: 'Dresses' },
            { id: 4, name: 'Black Skinny Jeans', price: 59.99, image: 'https://images.unsplash.com/photo-1542272604-787c3835535d?w=400&h=500&fit=crop', category: 'Bottoms' },
            { id: 5, name: 'Leather Boots', price: 129.99, image: 'https://images.unsplash.com/photo-1543163521-1bf539c55dd2?w=400&h=500&fit=crop', category: 'Shoes' },
            { id: 6, name: 'Wool Coat', price: 149.99, image: 'https://images.unsplash.com/photo-1539533018447-63fcce2678e3?w=400&h=500&fit=crop', category: 'Outerwear' },
            { id: 7, name: 'Silk Blouse', price: 79.99, image: 'https://images.unsplash.com/photo-1551488831-00ddcb6c6bd3?w=400&h=500&fit=crop', category: 'Tops' },
            { id: 8, name: 'Sneakers', price: 99.99, image: 'https://images.unsplash.com/photo-1560769629-975ec94e6a86?w=400&h=500&fit=crop', category: 'Shoes' },
        ];

        let cart = [];

        function renderProducts() {
            const grid = document.getElementById('products-grid');
            grid.innerHTML = products.map(product => `
                <div class="bg-white rounded-xl overflow-hidden shadow-lg hover:shadow-xl transition product-card">
                    <div class="relative overflow-hidden">
                        <img src="${product.image}" alt="${product.name}" class="w-full h-80 object-cover product-img">
                        <span class="absolute top-3 right-3 bg-white px-3 py-1 rounded-full text-xs font-semibold">
                            ${product.category}
                        </span>
                    </div>
                    <div class="p-4">
                        <h3 class="font-bold text-lg mb-2">${product.name}</h3>
                        <div class="flex items-center justify-between">
                            <span class="text-2xl font-bold">$${product.price.toFixed(2)}</span>
                            <button onclick="addToCart(${product.id})" class="bg-black text-white px-4 py-2 rounded-full hover:bg-gray-800 transition text-sm font-semibold">
                                Add to Cart
                            </button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function addToCart(productId) {
            const product = products.find(p => p.id === productId);
            const existing = cart.find(item => item.id === productId);
            
            if (existing) {
                existing.quantity++;
            } else {
                cart.push({ ...product, quantity: 1 });
            }
            
            updateCart();
        }

        function updateQuantity(productId, delta) {
            const item = cart.find(item => item.id === productId);
            if (item) {
                item.quantity += delta;
                if (item.quantity <= 0) {
                    cart = cart.filter(i => i.id !== productId);
                }
            }
            updateCart();
        }

        function removeFromCart(productId) {
            cart = cart.filter(item => item.id !== productId);
            updateCart();
        }

        function updateCart() {
            const badge = document.getElementById('cart-badge');
            const itemCount = cart.reduce((sum, item) => sum + item.quantity, 0);
            
            if (itemCount > 0) {
                badge.classList.remove('hidden');
                badge.textContent = itemCount;
            } else {
                badge.classList.add('hidden');
            }
            
            renderCart();
        }

        function renderCart() {
            const cartItems = document.getElementById('cart-items');
            const cartSummary = document.getElementById('cart-summary');
            
            if (cart.length === 0) {
                cartItems.innerHTML = `
                    <div class="text-center py-12">
                        <svg class="w-16 h-16 mx-auto text-gray-300 mb-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z" />
                        </svg>
                        <p class="text-gray-500">Your cart is empty</p>
                    </div>
                `;
                cartSummary.classList.add('hidden');
            } else {
                const total = cart.reduce((sum, item) => sum + item.price * item.quantity, 0);
                
                cartItems.innerHTML = `
                    <div class="space-y-4 mb-6">
                        ${cart.map(item => `
                            <div class="flex gap-4 bg-gray-50 p-4 rounded-lg">
                                <img src="${item.image}" alt="${item.name}" class="w-20 h-20 object-cover rounded">
                                <div class="flex-1">
                                    <h3 class="font-semibold mb-1">${item.name}</h3>
                                    <p class="text-gray-600 font-bold">$${item.price.toFixed(2)}</p>
                                    <div class="flex items-center gap-2 mt-2">
                                        <button onclick="updateQuantity(${item.id}, -1)" class="w-6 h-6 rounded-full bg-gray-200 hover:bg-gray-300 flex items-center justify-center">
                                            <svg class="w-3 h-3" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20 12H4" />
                                            </svg>
                                        </button>
                                        <span class="w-8 text-center font-semibold">${item.quantity}</span>
                                        <button onclick="updateQuantity(${item.id}, 1)" class="w-6 h-6 rounded-full bg-gray-200 hover:bg-gray-300 flex items-center justify-center">
                                            <svg class="w-3 h-3" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4" />
                                            </svg>
                                        </button>
                                        <button onclick="removeFromCart(${item.id})" class="ml-auto text-red-500 hover:text-red-700 text-sm">
                                            Remove
                                        </button>
                                    </div>
                                </div>
                            </div>
                        `).join('')}
                    </div>
                `;
                
                document.getElementById('cart-subtotal').textContent = `$${total.toFixed(2)}`;
                document.getElementById('cart-total').textContent = `$${total.toFixed(2)}`;
                cartSummary.classList.remove('hidden');
            }
        }

        function toggleCart() {
            const overlay = document.getElementById('cart-overlay');
            overlay.classList.toggle('hidden');
        }

        function closeCart() {
            document.getElementById('cart-overlay').classList.add('hidden');
        }

        function showCheckout() {
            if (cart.length === 0) return;
            
            closeCart();
            document.getElementById('store-view').classList.add('hidden');
            document.getElementById('checkout-view').classList.remove('hidden');
            
            const total = cart.reduce((sum, item) => sum + item.price * item.quantity, 0);
            
            document.getElementById('checkout-items').innerHTML = cart.map(item => `
                <div class="flex gap-3">
                    <img src="${item.image}" alt="${item.name}" class="w-16 h-16 object-cover rounded">
                    <div class="flex-1">
                        <p class="font-semibold text-sm">${item.name}</p>
                        <p class="text-gray-500 text-sm">Qty: ${item.quantity}</p>
                    </div>
                    <p class="font-semibold">$${(item.price * item.quantity).toFixed(2)}</p>
                </div>
            `).join('');
            
            document.getElementById('checkout-subtotal').textContent = `$${total.toFixed(2)}`;
            document.getElementById('checkout-total').textContent = `$${total.toFixed(2)}`;
            document.getElementById('checkout-total-2').textContent = `$${total.toFixed(2)}`;
        }

        function backToCart() {
            document.getElementById('checkout-view').classList.add('hidden');
            document.getElementById('store-view').classList.remove('hidden');
            toggleCart();
        }

        function completePurchase() {
            document.getElementById('checkout-view').classList.add('hidden');
            document.getElementById('success-view').classList.remove('hidden');
            cart = [];
            updateCart();
        }

        function continueShopping() {
            document.getElementById('success-view').classList.add('hidden');
            document.getElementById('store-view').classList.remove('hidden');
        }

        function showStore() {
            document.getElementById('checkout-view').classList.add('hidden');
            document.getElementById('success-view').classList.add('hidden');
            document.getElementById('store-view').classList.remove('hidden');
            closeCart();
        }

        // Auto-format card inputs
        document.addEventListener('DOMContentLoaded', function() {
            renderProducts();
            
            const cardInput = document.getElementById('input-card');
            const expiryInput = document.getElementById('input-expiry');
            const cvvInput = document.getElementById('input-cvv');
            
            cardInput.addEventListener('input', function(e) {
                let value = e.target.value.replace(/\s/g, '').replace(/(\d{4})/g, '$1 ').trim();
                e.target.value = value;
            });
            
            expiryInput.addEventListener('input', function(e) {
                let value = e.target.value.replace(/\D/g, '');
                if (value.length >= 2) {
                    value = value.slice(0, 2) + '/' + value.slice(2, 4);
                }
                e.target.value = value;
            });
            
            cvvInput.addEventListener('input', function(e) {
                e.target.value = e.target.value.replace(/\D/g, '');
            });
        });
    </script>
</body>
</html>
