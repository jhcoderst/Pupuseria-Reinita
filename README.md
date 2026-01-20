<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pupusería Reinita - Menú</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary: #e67e22;
            --secondary: #d35400;
            --dark: #2c3e50;
            --light: #f4f7f6;
            --success: #25d366;
        }

        body {
            font-family: 'Poppins', sans-serif;
            margin: 0;
            padding: 0;
            background-color: var(--light);
            color: var(--dark);
        }

        header {
            background-color: var(--primary);
            color: white;
            padding: 2rem 1rem;
            text-align: center;
            border-bottom: 5px solid var(--secondary);
        }

        .container {
            max-width: 500px;
            margin: 20px auto 40px;
            padding: 0 15px;
        }

        .section-card {
            background: white;
            border-radius: 15px;
            padding: 20px;
            margin-bottom: 20px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.05);
        }

        h2 {
            color: var(--secondary);
            font-size: 1.2rem;
            margin-top: 0;
            border-bottom: 2px solid #fcf2e9;
            padding-bottom: 10px;
        }

        .product-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 10px 0;
            border-bottom: 1px solid #f9f9f9;
        }

        .product-info label {
            display: block;
            font-weight: 600;
        }

        .product-info span {
            font-size: 0.85rem;
            color: #7f8c8d;
        }

        input[type="number"] {
            width: 55px;
            padding: 8px;
            border: 2px solid #eee;
            border-radius: 8px;
            text-align: center;
            font-weight: bold;
        }

        input[type="text"] {
            width: 100%;
            padding: 12px;
            margin-top: 8px;
            border: 2px solid #eee;
            border-radius: 8px;
            box-sizing: border-box;
            font-family: 'Poppins';
        }

        .total-box {
            background: var(--dark);
            color: white;
            padding: 20px;
            border-radius: 15px;
            text-align: center;
        }

        .total-amount {
            font-size: 2.2rem;
            font-weight: 700;
            color: var(--primary);
            display: block;
        }

        .btn-whatsapp {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            width: 100%;
            background-color: var(--success);
            color: white;
            padding: 18px;
            border: none;
            border-radius: 12px;
            font-size: 1.1rem;
            font-weight: bold;
            cursor: pointer;
            margin-top: 20px;
        }

        .footer-note {
            text-align: center;
            font-size: 0.85rem;
            color: #95a5a6;
            margin-top: 25px;
            padding-bottom: 20px;
        }
    </style>
</head>
<body>

<header>
    <h1>Pupusería Reinita</h1>
    <p>¡El sabor que manda!</p>
</header>

<div class="container">
    <form id="orderForm">
        
        <div class="section-card">
            <h2>👤 Tu Nombre</h2>
            <input type="text" id="cliente_nombre" placeholder="Escribe tu nombre aquí" required>
        </div>

        <div class="section-card">
            <h2>🫓 Pupusas</h2>
            <div class="product-item">
                <div class="product-info"><label>Revueltas</label><span>$0.50</span></div>
                <input type="number" class="qty" id="revueltas" data-price="0.50" min="0" value="0">
            </div>
            <div class="product-item">
                <div class="product-info"><label>Frijol con Queso</label><span>$0.50</span></div>
                <input type="number" class="qty" id="frijol_queso" data-price="0.50" min="0" value="0">
            </div>
            <div class="product-item">
                <div class="product-info"><label>Solo Queso</label><span>$0.75</span></div>
                <input type="number" class="qty" id="queso" data-price="0.75" min="0" value="0">
            </div>
            <div class="product-item">
                <div class="product-info"><label>Ayote</label><span>$0.75</span></div>
                <input type="number" class="qty" id="ayote" data-price="0.75" min="0" value="0">
            </div>
            <div class="product-item">
                <div class="product-info"><label>Chicharrón con Queso</label><span>$0.75</span></div>
                <input type="number" class="qty" id="chicharron" data-price="0.75" min="0" value="0">
            </div>
        </div>

        <div class="section-card">
            <h2>☕ Bebidas Calientes</h2>
            <div class="product-item">
                <div class="product-info"><label>Café</label><span>$0.35</span></div>
                <input type="number" class="qty" id="cafe" data-price="0.35" min="0" value="0">
            </div>
            <div class="product-item">
                <div class="product-info"><label>Chocolate</label><span>$0.50</span></div>
                <input type="number" class="qty" id="chocolate" data-price="0.50" min="0" value="0">
            </div>
        </div>

        <div class="section-card">
            <h2>🥤 Bebidas Frías</h2>
            <div class="product-item">
                <div class="product-info"><label>Salvacola</label><span>$0.35</span></div>
                <input type="number" class="qty" id="salvacola" data-price="0.35" min="0" value="0">
            </div>
            <div class="product-item">
                <div class="product-info"><label>Uva</label><span>$0.35</span></div>
                <input type="number" class="qty" id="uva" data-price="0.35" min="0" value="0">
            </div>
            <div class="product-item">
                <div class="product-info"><label>Kolashampan</label><span>$0.35</span></div>
                <input type="number" class="qty" id="kolashampan" data-price="0.35" min="0" value="0">
            </div>
            <div class="product-item">
                <div class="product-info"><label>Jugo del Valle</label><span>$0.75</span></div>
                <input type="number" class="qty" id="jugo" data-price="0.75" min="0" value="0">
            </div>
            <div class="product-item">
                <div class="product-info"><label>Coca-Cola (Lata)</label><span>$0.85</span></div>
                <input type="number" class="qty" id="coca_lata" data-price="0.85" min="0" value="0">
            </div>
            <div class="product-item">
                <div class="product-info"><label>Coca-Cola (1.25 Lts)</label><span>$1.30</span></div>
                <input type="number" class="qty" id="coca_grande" data-price="1.30" min="0" value="0">
            </div>
        </div>

        <div class="total-box">
            <span>Total a Pagar:</span>
            <span class="total-amount" id="display_total">$0.00</span>
        </div>

        <button type="button" class="btn-whatsapp" onclick="sendToWhatsApp()">
            Pedir por WhatsApp 💬
        </button>
        
        <p class="footer-note">¡Gracias por preferir Pupusería Reinita!</p>
    </form>
</div>

<script>
    const inputs = document.querySelectorAll('.qty');
    const displayTotal = document.getElementById('display_total');

    function calculateTotal() {
        let total = 0;
        inputs.forEach(input => {
            const price = parseFloat(input.getAttribute('data-price'));
            total += (parseInt(input.value) || 0) * price;
        });
        displayTotal.innerText = `$${total.toFixed(2)}`;
        return total.toFixed(2);
    }

    inputs.forEach(input => {
        input.addEventListener('input', calculateTotal);
    });

    function sendToWhatsApp() {
        const phone = "50378785339"; 
        const nombre = document.getElementById('cliente_nombre').value;
        
        if(!nombre) {
            alert("Por favor, escribe tu nombre.");
            return;
        }

        let message = `*ORDEN - PUPUSERÍA REINITA*\n`;
        message += `👤 *Cliente:* ${nombre}\n`;
        message += `━━━━━━━━━━━━━━━\n\n`;

        let hasItems = false;
        const items = [
            {id: 'revueltas', name: 'Revueltas'},
            {id: 'frijol_queso', name: 'Frijol con Queso'},
            {id: 'queso', name: 'Solo Queso'},
            {id: 'ayote', name: 'Ayote'},
            {id: 'chicharron', name: 'Chicharrón con Queso'},
            {id: 'cafe', name: 'Café'},
            {id: 'chocolate', name: 'Chocolate'},
            {id: 'salvacola', name: 'Salvacola'},
            {id: 'uva', name: 'Soda de Uva'},
            {id: 'kolashampan', name: 'Kolashampan'},
            {id: 'jugo', name: 'Jugo del Valle'},
            {id: 'coca_lata', name: 'Coca-Cola Lata'},
            {id: 'coca_grande', name: 'Coca-Cola 1.25L'}
        ];

        items.forEach(item => {
            const qty = document.getElementById(item.id).value;
            if(qty > 0) {
                message += `• ${qty}x ${item.name}\n`;
                hasItems = true;
            }
        });

        if(!hasItems) {
            alert("Selecciona al menos un producto.");
            return;
        }

        message += `\n💰 *TOTAL: $${calculateTotal()}*`;
        
        const finalUrl = `https://wa.me/${phone}?text=${encodeURIComponent(message)}`;
        window.open(finalUrl, '_blank');
    }
</script>

</body>
</html>

