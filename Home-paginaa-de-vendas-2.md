Welcome to the pagina-de-vendas wiki!
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Página de Vendas</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f4f4f4;
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        header {
            width: 100%;
            background-color: #333;
            color: white;
            padding: 20px 0;
            text-align: center;
        }

        .container {
            width: 80%;
            max-width: 1200px;
            display: flex;
            flex-direction: row;
            margin-top: 20px;
            justify-content: space-between;
            gap: 20px;
        }

        .product-info {
            width: 50%;
            text-align: center;
        }

        .product-info img {
            width: 100%;
            max-width: 400px;
        }

        .product-info h2 {
            font-size: 2rem;
            margin: 20px 0;
        }

        .product-info p {
            font-size: 1.2rem;
            color: #555;
            margin: 10px 0;
        }

        .product-info .price {
            font-size: 1.5rem;
            color: #E91E63;
            margin: 20px 0;
        }

        .product-info button {
            padding: 10px 20px;
            background-color: #E91E63;
            border: none;
            color: white;
            font-size: 1rem;
            cursor: pointer;
            border-radius: 5px;
        }

        .product-info button:hover {
            background-color: #C2185B;
        }

        footer {
            margin-top: 30px;
            background-color: #333;
            color: white;
            text-align: center;
            padding: 10px 0;
            width: 100%;
        }
    </style>
</head>
<body>

    <header>
        <h1>Página de Vendas - Produto X</h1>
    </header>

    <div class="container">
        <div class="product-info">
            <img src="https://via.placeholder.com/400x300" alt="Imagem do Produto">
            <h2>Produto X</h2>
            <p>Descrição do Produto X. Este é um exemplo de descrição onde você pode explicar as vantagens do seu produto.</p>
            <p class="price">R$ 199,99</p>
            <button onclick="comprarProduto()">Comprar Agora</button>
        </div>
    </div>

    <footer>
        <p>Entre em contato conosco: contato@exemplo.com</p>
    </footer>

    <script>
        function comprarProduto() {
            alert("Produto adicionado ao carrinho! Em breve você será redirecionado para o checkout.");
        }
    </script>

</body>
</html>
__elaine