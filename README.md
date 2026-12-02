# Task-5-web

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>My E-Commerce Website</title>

<style>

/* Basic Styling */

* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #f4f6f8;
    color: #222;
}

header {
    background: #123c50;
    color: white;
    text-align: center;
    padding: 20px;
}

nav {
    background: #087e8b;
    padding: 15px;
    text-align: center;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 15px;
    font-weight: bold;
}

.container {
    width: 90%;
    max-width: 1100px;
    margin: auto;
}

h2 {
    color: #087e8b;
}

.products {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
    margin: 25px 0;
}

.product {
    background: white;
    padding: 15px;
    border-radius: 10px;
    text-align: center;
    box-shadow: 0 3px 10px #ccc;
}

.product img {
    width: 100%;
    height: 150px;
    object-fit: contain;
}

button {
    background: #087e8b;
    color: white;
    border: none;
    padding: 10px 15px;
    border-radius: 5px;
    cursor: pointer;
}

button:hover {
    background: #064f58;
}

.cart {
    background: white;
    padding: 20px;
    margin: 25px 0;
    border-radius: 10px;
}

footer {
    background: #123c50;
    color: white;
    text-align: center;
    padding: 20px;
}

/* Mobile Responsiveness */

@media(max-width: 768px) {
    .products {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media(max-width: 480px) {
    .products {
        grid-template-columns: 1fr;
    }

    nav a {
        display: inline-block;
        margin: 8px;
    }
}

</style>
</head>

<body>

<header>
    <h1>My E-Commerce Store</h1>
    <p>Online Shopping Website</p>
</header>

<nav>
    <a href="#home">Home</a>
    <a href="#products">Products</a>
    <a href="#cart">Shopping Cart</a>
</nav>

<div class="container">

    <!-- Home Section -->

    <section id="home">
        <h2>Welcome to Our Store</h2>
        <p>Buy your favourite products online.</p>
    </section>

    <!-- Products Section -->

    <section id="products">

        <h2>Our Products</h2>

        <div class="products">

            <div class="product">
                <img
                src="https://placehold.co/300x200?text=Laptop"
                alt="Laptop"
                loading="lazy">

                <h3>Laptop</h3>
                <p>Price: ₹45000</p>
                <button onclick="addToCart('Laptop',45000)">
                    Add to Cart
                </button>
            </div>

            <div class="product">
                <img
                src="https://placehold.co/300x200?text=Mobile"
                alt="Mobile"
                loading="lazy">

                <h3>Mobile</h3>
                <p>Price: ₹15000</p>
                <button onclick="addToCart('Mobile',15000)">
                    Add to Cart
                </button>
            </div>

            <div class="product">
                <img
                src="https://placehold.co/300x200?text=Headphones"
                alt="Headphones"
                loading="lazy">

                <h3>Headphones</h3>
                <p>Price: ₹1200</p>
                <button onclick="addToCart('Headphones',1200)">
                    Add to Cart
                </button>
            </div>

        </div>
    </section>

    <!-- Shopping Cart -->

    <section class="cart" id="cart">

        <h2>Shopping Cart</h2>

        <ul id="cartItems"></ul>

        <h3 id="total">Total: ₹0</h3>

        <button onclick="checkout()">Checkout</button>

    </section>

</div>

<footer>
    <p>My E-Commerce Website | 2026</p>
    <p>Designed using HTML, CSS and JavaScript</p>
</footer>

<script>

// Shopping Cart

let cart = [];

function addToCart(name, price) {

    cart.push({
        name: name,
        price: price
    });

    displayCart();

}

// Display Cart Items

function displayCart() {

    let list = document.getElementById("cartItems");

    list.innerHTML = "";

    let total = 0;

    cart.forEach((item, index) => {

        total += item.price;

        let li = document.createElement("li");

        li.textContent =
            item.name + " - ₹" + item.price + " ";

        let removeButton = document.createElement("button");

        removeButton.textContent = "Remove";

        removeButton.onclick = function() {
            cart.splice(index, 1);
            displayCart();
        };

        li.appendChild(removeButton);

        list.appendChild(li);

    });

    document.getElementById("total").innerText =
        "Total: ₹" + total;

}

// Checkout Function

function checkout() {

    if (cart.length === 0) {

        alert("Your cart is empty!");

    } else {

        alert("Order placed successfully!");

        cart = [];

        displayCart();

    }

}

</script>

</body>
</html>
