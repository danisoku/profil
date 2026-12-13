<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Toko Nusantara - Belanja Mudah</title>
  <style>
    * { box-sizing: border-box; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; margin: 0; padding: 0; }
    body { background-color: #f4f6f8; color: #333; }
    header { background-color: #00aa5b; color: white; padding: 15px 5%; display: flex; justify-content: space-between; align-items: center; position: sticky; top: 0; z-index: 100; }
    header h1 { font-size: 1.5rem; }
    .cart-btn { background: white; color: #00aa5b; border: none; padding: 8px 16px; border-radius: 20px; font-weight: bold; cursor: pointer; }
    .container { max-width: 1100px; margin: 30px auto; padding: 0 20px; }
    .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 20px; }
    .card { background: white; border-radius: 10px; overflow: hidden; box-shadow: 0 2px 8px rgba(0,0,0,0.08); display: flex; flex-direction: column; }
    .card img { width: 100%; height: 200px; object-fit: cover; background: #eee; }
    .card-body { padding: 15px; flex-grow: 1; display: flex; flex-direction: column; justify-content: space-between; }
    .card-title { font-size: 1.1rem; margin-bottom: 8px; }
    .card-price { color: #00aa5b; font-weight: bold; font-size: 1.15rem; margin-bottom: 12px; }
    .btn-add { background: #00aa5b; color: white; border: none; padding: 10px; border-radius: 6px; cursor: pointer; font-weight: bold; width: 100%; }
    .btn-add:hover { background: #008f4c; }
    
    /* Modal Keranjang */
    .modal { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.5); justify-content: center; align-items: center; z-index: 200; }
    .modal-content { background: white; padding: 25px; border-radius: 10px; width: 90%; max-width: 450px; }
    .modal-header { display: flex; justify-content: space-between; align-items: center; border-bottom: 1px solid #eee; padding-bottom: 10px; margin-bottom: 15px; }
    .close-btn { background: none; border: none; font-size: 1.5rem; cursor: pointer; }
    .cart-item { display: flex; justify-content: space-between; margin-bottom: 10px; font-size: 0.95rem; }
    .total { border-top: 2px solid #eee; padding-top: 10px; margin-top: 10px; font-weight: bold; display: flex; justify-content: space-between; }
    .btn-checkout { background: #25D366; color: white; border: none; padding: 12px; width: 100%; border-radius: 6px; font-weight: bold; margin-top: 15px; cursor: pointer; font-size: 1rem; }
  </style>
</head>
<body>

  <header>
    <h1>Toko Nusantara</h1>
    <button class="cart-btn" onclick="toggleCart()">🛒 Keranjang (<span id="cart-count">0</span>)</button>
  </header>

  <div class="container">
    <h2 style="margin-bottom: 20px;">Produk Pilihan</h2>
    <div class="grid" id="product-list"></div>
  </div>

  <!-- Modal Keranjang -->
  <div class="modal" id="cart-modal">
    <div class="modal-content">
      <div class="modal-header">
        <h3>Keranjang Belanja</h3>
        <button class="close-btn" onclick="toggleCart()">&times;</button>
      </div>
      <div id="cart-items"></div>
      <div class="total">
        <span>Total:</span>
        <span id="cart-total">Rp 0</span>
      </div>
      <button class="btn-checkout" onclick="checkoutWA()">Pesan via WhatsApp</button>
    </div>
  </div>

  <script>
    // 1. Data Produk (Bisa kamu ubah sesuai produkmu)
    const products = [
      { id: 1, name: "Kaos Polos Katun Combed", price: 75000, img: "https://unsplash.com" },
      { id: 2, name: "Sepatu Sneakers Kasual", price: 250000, img: "https://unsplash.com" },
      { id: 3, name: "Tas Ransel Laptop", price: 185000, img: "https://unsplash.com" },
      { id: 4, name: "Jam Tangan Minimalis", price: 150000, img: "https://unsplash.com" }
    ];

    let cart = [];

    // Format Rupiah
    const formatRupiah = (number) => {
      return new Intl.NumberFormat('id-ID', { style: 'currency', currency: 'IDR', minimumFractionDigits: 0 }).format(number);
    };

    // Tampilkan Produk ke Layar
    const productList = document.getElementById('product-list');
    products.forEach(p => {
      productList.innerHTML += `
        <div class="card">
          <img src="${p.img}" alt="${p.name}">
          <div class="card-body">
            <div>
              <h3 class="card-title">${p.name}</h3>
              <p class="card-price">${formatRupiah(p.price)}</p>
            </div>
            <button class="btn-add" onclick="addToCart(${p.id})">+ Tambah ke Keranjang</button>
          </div>
        </div>
      `;
    });

    // Tambah ke Keranjang
    function addToCart(id) {
      const product = products.find(p => p.id === id);
      const existing = cart.find(item => item.id === id);
      if (existing) {
        existing.qty++;
      } else {
        cart.push({ ...product, qty: 1 });
      }
      updateCartUI();
    }

    // Update Tampilan Keranjang
    function updateCartUI() {
      const count = cart.reduce((sum, item) => sum + item.qty, 0);
      document.getElementById('cart-count').innerText = count;

      const cartItems = document.getElementById('cart-items');
      cartItems.innerHTML = '';
      let total = 0;

      if (cart.length === 0) {
        cartItems.innerHTML = '<p style="color:#888; text-align:center;">Keranjang masih kosong.</p>';
      } else {
        cart.forEach(item => {
          const subtotal = item.price * item.qty;
          total += subtotal;
          cartItems.innerHTML += `
            <div class="cart-item">
              <span>${item.name} (x${item.qty})</span>
              <span>${formatRupiah(subtotal)}</span>
            </div>
          `;
        });
      }
      document.getElementById('cart-total').innerText = formatRupiah(total);
    }

    // Buka/Tutup Modal
    function toggleCart() {
      const modal = document.getElementById('cart-modal');
      modal.style.display = modal.style.display === 'flex' ? 'none' : 'flex';
    }

    // Kirim Pesanan ke WhatsApp
    function checkoutWA() {
      if (cart.length === 0) return alert("Keranjang masih kosong!");
      
      // Ganti nomor WA di bawah ini (awali dengan 62)
      const phone = "6281234567890"; 
      let message = "Halo, saya ingin memesan:\n\n";
      let total = 0;

      cart.forEach(item => {
        const subtotal = item.price * item.qty;
        total += subtotal;
        message += `- ${item.name} (${item.qty}x) = ${formatRupiah(subtotal)}\n`;
      });

      message += `\n*Total: ${formatRupiah(total)}*`;
      const url = `https://wa.me{phone}?text=${encodeURIComponent(message)}`;
      window.open(url, '_blank');
    }

    updateCartUI();
  </script>
</body>
</html>

