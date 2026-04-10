<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>LUXE MODA - Thời Trang Công Sở Cao Cấp</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700&family=Montserrat:wght@300;400;500;600&display=swap" rel="stylesheet">
    <script src="https://unpkg.com/lucide@latest"></script>
    <style>
        body {
            font-family: 'Montserrat', sans-serif;
            scroll-behavior: smooth;
        }
        h1, h2, h3, .serif {
            font-family: 'Playfair Display', serif;
        }
        .product-card:hover .product-action {
            opacity: 1;
            transform: translateY(0);
        }
        .nav-link {
            position: relative;
        }
        .nav-link::after {
            content: '';
            position: absolute;
            width: 0;
            height: 1px;
            bottom: -2px;
            left: 0;
            background-color: #1a1a1a;
            transition: width 0.3s ease;
        }
        .nav-link:hover::after {
            width: 100%;
        }
    </style>
</head>
<body class="bg-[#FCFAFA] text-neutral-800">

    <!-- Header & Navigation -->
    <header class="fixed w-full top-0 z-50 bg-white/90 backdrop-blur-md border-b border-neutral-100">
        <div class="container mx-auto px-6 h-20 flex items-center justify-between">
            <div class="flex items-center space-x-8">
                <nav class="hidden md:flex space-x-6 text-sm font-medium uppercase tracking-widest">
                    <a href="#" class="nav-link">Bộ Sưu Tập</a>
                    <a href="#" class="nav-link">Sản Phẩm</a>
                    <a href="#" class="nav-link">Về Chúng Tôi</a>
                </nav>
            </div>
            
            <div class="text-3xl font-bold tracking-tighter serif">LUXE MODA</div>

            <div class="flex items-center space-x-5">
                <button class="hover:text-amber-700 transition"><i data-lucide="search" class="w-5 h-5"></i></button>
                <button class="hover:text-amber-700 transition"><i data-lucide="user" class="w-5 h-5"></i></button>
                <button class="relative hover:text-amber-700 transition" onclick="toggleCart()">
                    <i data-lucide="shopping-bag" class="w-5 h-5"></i>
                    <span id="cart-count" class="absolute -top-2 -right-2 bg-amber-700 text-white text-[10px] w-4 h-4 rounded-full flex items-center justify-center">0</span>
                </button>
                <button class="md:hidden"><i data-lucide="menu" class="w-6 h-6"></i></button>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="relative h-screen flex items-center pt-20">
        <div class="absolute inset-0 z-0">
            <img src="https://images.unsplash.com/photo-1483985988355-763728e1935b?auto=format&fit=crop&q=80&w=2070" alt="Hero Fashion" class="w-full h-full object-cover">
            <div class="absolute inset-0 bg-black/10"></div>
        </div>
        <div class="container mx-auto px-6 relative z-10">
            <div class="max-w-xl text-white">
                <span class="uppercase tracking-[0.3em] text-sm mb-4 block">Bộ sưu tập Xuân Hè 2024</span>
                <h1 class="text-6xl md:text-8xl mb-8 leading-tight">Định nghĩa sự <br><span class="italic">Thanh Lịch</span></h1>
                <p class="text-lg mb-10 font-light opacity-90">Thiết kế tinh tế dành riêng cho phụ nữ hiện đại, tự tin và đầy phong cách.</p>
                <a href="#shop" class="inline-block px-10 py-4 bg-white text-black text-sm uppercase tracking-widest hover:bg-black hover:text-white transition duration-500">Khám Phá Ngay</a>
            </div>
        </div>
    </section>

    <!-- Categories -->
    <section class="py-24 bg-white">
        <div class="container mx-auto px-6">
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <div class="relative overflow-hidden group h-[500px] cursor-pointer">
                    <img src="https://images.unsplash.com/photo-1548142813-c348350df52b?auto=format&fit=crop&q=80&w=689" alt="Blazers" class="w-full h-full object-cover transition duration-700 group-hover:scale-105">
                    <div class="absolute inset-0 bg-black/20 flex flex-col justify-end p-8 text-white">
                        <h3 class="text-3xl mb-2">Blazers & Suits</h3>
                        <p class="text-sm uppercase tracking-widest opacity-0 group-hover:opacity-100 transition duration-500">Xem thêm</p>
                    </div>
                </div>
                <div class="relative overflow-hidden group h-[500px] cursor-pointer">
                    <img src="https://images.unsplash.com/photo-15391091323cf4-951530a503c1?auto=format&fit=crop&q=80&w=687" alt="Dresses" class="w-full h-full object-cover transition duration-700 group-hover:scale-105">
                    <div class="absolute inset-0 bg-black/20 flex flex-col justify-end p-8 text-white">
                        <h3 class="text-3xl mb-2">Đầm Công Sở</h3>
                        <p class="text-sm uppercase tracking-widest opacity-0 group-hover:opacity-100 transition duration-500">Xem thêm</p>
                    </div>
                </div>
                <div class="relative overflow-hidden group h-[500px] cursor-pointer">
                    <img src="https://images.unsplash.com/photo-1434389677669-e08b4cac3105?auto=format&fit=crop&q=80&w=705" alt="Accessories" class="w-full h-full object-cover transition duration-700 group-hover:scale-105">
                    <div class="absolute inset-0 bg-black/20 flex flex-col justify-end p-8 text-white">
                        <h3 class="text-3xl mb-2">Phụ Kiện</h3>
                        <p class="text-sm uppercase tracking-widest opacity-0 group-hover:opacity-100 transition duration-500">Xem thêm</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Product Grid -->
    <section id="shop" class="py-20">
        <div class="container mx-auto px-6">
            <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 space-y-4">
                <div>
                    <h2 class="text-4xl mb-4">Mẫu Thiết Kế Mới</h2>
                    <p class="text-neutral-500 max-w-md">Lựa chọn những trang phục phù hợp nhất cho độ tuổi từ 25-45, mang lại sự sang trọng và thoải mái.</p>
                </div>
                <div class="flex space-x-8 text-sm uppercase tracking-widest font-medium">
                    <button class="border-b border-black pb-1">Tất cả</button>
                    <button class="text-neutral-400 hover:text-black transition pb-1">Sơ mi</button>
                    <button class="text-neutral-400 hover:text-black transition pb-1">Chân váy</button>
                    <button class="text-neutral-400 hover:text-black transition pb-1">Quần tây</button>
                </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-x-6 gap-y-12" id="product-container">
                <!-- Products will be injected here -->
            </div>
        </div>
    </section>

    <!-- Brand Philosophy -->
    <section class="py-24 bg-[#F4F1EE]">
        <div class="container mx-auto px-6 flex flex-col md:flex-row items-center gap-16">
            <div class="md:w-1/2">
                <img src="https://images.unsplash.com/photo-1490481651871-ab68de25d43d?auto=format&fit=crop&q=80&w=1470" alt="Brand Story" class="w-full rounded-sm shadow-xl">
            </div>
            <div class="md:w-1/2 space-y-8">
                <h2 class="text-5xl leading-tight">Vẻ Đẹp Đến Từ Sự <br>Chỉnh Chu</h2>
                <p class="text-lg leading-relaxed text-neutral-600 font-light">
                    Chúng tôi tin rằng mỗi bộ trang phục công sở không chỉ là quần áo, mà là tuyên ngôn về sự tự tin và vị thế của người phụ nữ. Với chất liệu lụa cao cấp, linen thoáng mát và kỹ thuật may đo tỉ mỉ, LUXE MODA đồng hành cùng bạn từ bàn làm việc đến những buổi tiệc tối sang trọng.
                </p>
                <div class="pt-4">
                    <a href="#" class="text-sm uppercase tracking-[0.2em] font-bold border-b-2 border-amber-800 pb-2 hover:text-amber-800 transition">Tìm hiểu về chúng tôi</a>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-white border-t border-neutral-100 pt-20 pb-10">
        <div class="container mx-auto px-6">
            <div class="grid grid-cols-1 md:grid-cols-4 gap-12 mb-20">
                <div class="space-y-6">
                    <div class="text-2xl font-bold serif">LUXE MODA</div>
                    <p class="text-sm text-neutral-500 leading-relaxed">Thời trang công sở cao cấp dành cho phụ nữ hiện đại. Tinh tế - Sang trọng - Đẳng cấp.</p>
                    <div class="flex space-x-4">
                        <a href="#" class="p-2 bg-neutral-100 rounded-full hover:bg-neutral-200 transition"><i data-lucide="facebook" class="w-4 h-4"></i></a>
                        <a href="#" class="p-2 bg-neutral-100 rounded-full hover:bg-neutral-200 transition"><i data-lucide="instagram" class="w-4 h-4"></i></a>
                        <a href="#" class="p-2 bg-neutral-100 rounded-full hover:bg-neutral-200 transition"><i data-lucide="twitter" class="w-4 h-4"></i></a>
                    </div>
                </div>
                <div>
                    <h4 class="font-bold mb-6 uppercase text-xs tracking-widest">Sản Phẩm</h4>
                    <ul class="space-y-4 text-sm text-neutral-500">
                        <li><a href="#" class="hover:text-black">Hàng Mới Về</a></li>
                        <li><a href="#" class="hover:text-black">Best Sellers</a></li>
                        <li><a href="#" class="hover:text-black">Áo Sơ Mi</a></li>
                        <li><a href="#" class="hover:text-black">Quần & Chân Váy</a></li>
                    </ul>
                </div>
                <div>
                    <h4 class="font-bold mb-6 uppercase text-xs tracking-widest">Hỗ Trợ</h4>
                    <ul class="space-y-4 text-sm text-neutral-500">
                        <li><a href="#" class="hover:text-black">Hướng Dẫn Chọn Size</a></li>
                        <li><a href="#" class="hover:text-black">Chính Sách Đổi Trả</a></li>
                        <li><a href="#" class="hover:text-black">Theo Dõi Đơn Hàng</a></li>
                        <li><a href="#" class="hover:text-black">Liên Hệ</a></li>
                    </ul>
                </div>
                <div>
                    <h4 class="font-bold mb-6 uppercase text-xs tracking-widest">Bản Tin</h4>
                    <p class="text-sm text-neutral-500 mb-4">Nhận ngay ưu đãi 10% cho đơn hàng đầu tiên.</p>
                    <div class="flex">
                        <input type="email" placeholder="Email của bạn" class="bg-neutral-100 border-none px-4 py-3 text-sm w-full focus:ring-1 focus:ring-black">
                        <button class="bg-black text-white px-6 py-3 text-xs uppercase tracking-widest">Gửi</button>
                    </div>
                </div>
            </div>
            <div class="text-center pt-10 border-t border-neutral-50 text-[10px] text-neutral-400 uppercase tracking-widest">
                © 2024 Luxe Moda International. All Rights Reserved.
            </div>
        </div>
    </footer>

    <!-- Shopping Cart Sidebar (Hidden) -->
    <div id="cart-sidebar" class="fixed inset-y-0 right-0 w-full md:w-96 bg-white z-[60] shadow-2xl transform translate-x-full transition-transform duration-500 ease-in-out">
        <div class="flex flex-col h-full">
            <div class="p-6 border-b flex items-center justify-between">
                <h2 class="text-xl serif uppercase tracking-widest">Giỏ hàng của bạn</h2>
                <button onclick="toggleCart()"><i data-lucide="x" class="w-6 h-6"></i></button>
            </div>
            <div id="cart-items" class="flex-grow overflow-y-auto p-6 space-y-6">
                <!-- Cart items inject here -->
                <p id="empty-cart-msg" class="text-neutral-400 text-center mt-20 font-light">Giỏ hàng hiện đang trống.</p>
            </div>
            <div class="p-6 border-t bg-neutral-50">
                <div class="flex justify-between mb-4">
                    <span class="text-sm uppercase tracking-widest font-medium">Tổng cộng</span>
                    <span id="cart-total" class="font-bold">0đ</span>
                </div>
                <button class="w-full bg-black text-white py-4 text-sm uppercase tracking-widest hover:bg-neutral-800 transition">Thanh Toán Ngay</button>
            </div>
        </div>
    </div>
    <div id="cart-overlay" class="fixed inset-0 bg-black/30 z-[55] hidden opacity-0 transition-opacity" onclick="toggleCart()"></div>

    <script>
        // Initialize Icons
        lucide.createIcons();

        // Product Data
        const products = [
            {
                id: 1,
                name: "Áo Blazer Linen Signature",
                price: 1850000,
                category: "Blazer",
                img: "https://images.unsplash.com/photo-1591047139829-d91aecb6caea?auto=format&fit=crop&q=80&w=736"
            },
            {
                id: 2,
                name: "Đầm Lụa Midi Ivory",
                price: 2450000,
                category: "Dresses",
                img: "https://images.unsplash.com/photo-1515372039744-b8f02a3ae446?auto=format&fit=crop&q=80&w=687"
            },
            {
                id: 3,
                name: "Sơ Mi Poplin Cổ Điển",
                price: 890000,
                category: "Shirts",
                img: "https://images.unsplash.com/photo-1598033129183-c4f50c7176c8?auto=format&fit=crop&q=80&w=764"
            },
            {
                id: 4,
                name: "Quần Tây Wide-Leg Tailored",
                price: 1250000,
                category: "Pants",
                img: "https://images.unsplash.com/photo-1594633312681-425c7b97ccd1?auto=format&fit=crop&q=80&w=687"
            },
            {
                id: 5,
                name: "Chân Váy Bút Chì Wool-blend",
                price: 1100000,
                category: "Skirts",
                img: "https://images.unsplash.com/photo-1583337130417-3346a1be7dee?auto=format&fit=crop&q=80&w=764"
            },
            {
                id: 6,
                name: "Áo Cardigan Cashmere Mềm",
                price: 2100000,
                category: "Knitwear",
                img: "https://images.unsplash.com/photo-1434389677669-e08b4cac3105?auto=format&fit=crop&q=80&w=705"
            },
            {
                id: 7,
                name: "Túi Xách Da Minimalist",
                price: 3200000,
                category: "Accessories",
                img: "https://images.unsplash.com/photo-1584917765829-a83c7da21502?auto=format&fit=crop&q=80&w=764"
            },
            {
                id: 8,
                name: "Giày Cao Gót Stiletto 7cm",
                price: 1650000,
                category: "Shoes",
                img: "https://images.unsplash.com/photo-1543163521-1bf539c55dd2?auto=format&fit=crop&q=80&w=880"
            }
        ];

        let cart = [];

        // Render Products
        function renderProducts() {
            const container = document.getElementById('product-container');
            container.innerHTML = products.map(p => `
                <div class="product-card group cursor-pointer">
                    <div class="relative aspect-[3/4] overflow-hidden bg-neutral-100 mb-6">
                        <img src="${p.img}" alt="${p.name}" class="w-full h-full object-cover transition duration-700 group-hover:scale-105">
                        <div class="product-action absolute bottom-0 left-0 w-full p-4 opacity-0 transform translate-y-4 transition duration-300">
                            <button onclick="addToCart(${p.id})" class="w-full bg-white text-black py-3 text-xs uppercase tracking-widest hover:bg-black hover:text-white transition">Thêm Vào Giỏ</button>
                        </div>
                    </div>
                    <div class="space-y-1">
                        <p class="text-[10px] uppercase tracking-[0.2em] text-neutral-400 font-bold">${p.category}</p>
                        <h3 class="text-sm font-medium hover:text-amber-800 transition">${p.name}</h3>
                        <p class="text-sm text-neutral-600">${p.price.toLocaleString('vi-VN')}đ</p>
                    </div>
                </div>
            `).join('');
        }

        // Cart Functions
        function toggleCart() {
            const sidebar = document.getElementById('cart-sidebar');
            const overlay = document.getElementById('cart-overlay');
            const isOpen = sidebar.classList.contains('translate-x-0');

            if (isOpen) {
                sidebar.classList.add('translate-x-full');
                sidebar.classList.remove('translate-x-0');
                overlay.classList.add('hidden');
                overlay.classList.remove('block');
            } else {
                sidebar.classList.remove('translate-x-full');
                sidebar.classList.add('translate-x-0');
                overlay.classList.remove('hidden');
                overlay.classList.add('block');
                overlay.style.opacity = "1";
            }
        }

        function addToCart(id) {
            const product = products.find(p => p.id === id);
            cart.push(product);
            updateCartUI();
            
            // Notification or visual feedback
            const btn = event.target;
            const originalText = btn.innerText;
            btn.innerText = "ĐÃ THÊM";
            btn.style.backgroundColor = "#1a1a1a";
            btn.style.color = "white";
            setTimeout(() => {
                btn.innerText = originalText;
                btn.style.backgroundColor = "white";
                btn.style.color = "black";
            }, 1500);
        }

        function removeFromCart(index) {
            cart.splice(index, 1);
            updateCartUI();
        }

        function updateCartUI() {
            const cartItems = document.getElementById('cart-items');
            const cartCount = document.getElementById('cart-count');
            const cartTotal = document.getElementById('cart-total');
            const emptyMsg = document.getElementById('empty-cart-msg');

            cartCount.innerText = cart.length;
            
            if (cart.length === 0) {
                cartItems.innerHTML = '<p id="empty-cart-msg" class="text-neutral-400 text-center mt-20 font-light">Giỏ hàng hiện đang trống.</p>';
                cartTotal.innerText = '0đ';
            } else {
                let total = 0;
                cartItems.innerHTML = cart.map((item, index) => {
                    total += item.price;
                    return `
                        <div class="flex items-center space-x-4">
                            <img src="${item.img}" class="w-16 h-20 object-cover bg-neutral-100">
                            <div class="flex-grow">
                                <h4 class="text-sm font-medium">${item.name}</h4>
                                <p class="text-xs text-neutral-500">${item.price.toLocaleString('vi-VN')}đ</p>
                            </div>
                            <button onclick="removeFromCart(${index})" class="text-neutral-300 hover:text-red-500 transition">
                                <i data-lucide="trash-2" class="w-4 h-4"></i>
                            </button>
                        </div>
                    `;
                }).join('');
                cartTotal.innerText = total.toLocaleString('vi-VN') + 'đ';
                lucide.createIcons();
            }
        }

        // Init
        window.onload = () => {
            renderProducts();
        };
    </script>
</body>
</html>
