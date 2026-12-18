Ex.05 Complex Problem: Restaurant Website

AIM:

To develop a static Restaurant website to display the food items and services provided by them.

DESIGN STEPS:

Step 1:
Requirement collection.

Step 2:
Creating the layout using HTML and CSS.

Step 3:
Updating the sample content.

Step 4:
Choose the appropriate style and color scheme.

Step 5:
Validate the layout in various browsers.

Step 6:
Validate the HTML code.

Step 7:
Publish the website in Localhost.

PROGRAM:

<!DOCTYPE html>
<html>
<head>
    <title>The Flavor Hub</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background: #fffaf3;
        }

        header {
            background: #17120e;
            color: white;
            padding: 20px 6%;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        header h1 {
            color: orange;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 12px;
        }

        .hero {
            background: linear-gradient(90deg, #24150b, #70401c);
            color: white;
            padding: 90px 7%;
        }

        .hero h2 {
            font-size: 45px;
            margin-bottom: 15px;
        }

        .hero p {
            font-size: 18px;
            margin-bottom: 25px;
        }

        .btn {
            background: #ff8500;
            color: white;
            padding: 13px 25px;
            text-decoration: none;
            border-radius: 6px;
        }

        .menu {
            padding: 45px 5%;
            text-align: center;
        }

        .menu h2, .services h2 {
            font-size: 32px;
            margin-bottom: 25px;
            color: #292019;
        }

        .food-container {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 22px;
        }

        .food {
            background: white;
            width: 210px;
            padding: 25px;
            border-radius: 10px;
            box-shadow: 0 3px 12px #ccc;
        }

        .emoji {
            font-size: 55px;
        }

        .food h3 {
            margin: 12px;
            color: #d66b00;
        }

        .food p {
            margin: 8px;
        }

        .services {
            background: #fff0d9;
            padding: 45px;
            text-align: center;
        }

        .services p {
            font-size: 17px;
            margin: 12px;
        }

        footer {
            background: #17120e;
            color: white;
            text-align: center;
            padding: 22px;
        }
    </style>
</head>

<body>

<header>
    <h1>The Flavor Hub</h1>

    <nav>
        <a href="#home">Home</a>
        <a href="#menu">Menu</a>
        <a href="#services">Services</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<section class="hero" id="home">
    <h2>Welcome to The Flavor Hub</h2>

    <p>Delicious Food. Unforgettable Experience.</p>

    <p>
        Enjoy delicious food prepared with
        fresh ingredients and love.
    </p>

    <a href="#menu" class="btn">Explore Menu</a>
</section>

<section class="menu" id="menu">

    <h2>Our Special Menu</h2>

    <div class="food-container">

        <div class="food">
            <div class="emoji">🍕</div>
            <h3>Pizza</h3>
            <p>Cheesy and delicious pizza</p>
            <p>₹199</p>
        </div>

        <div class="food">
            <div class="emoji">🍔</div>
            <h3>Burger</h3>
            <p>Fresh and crispy burger</p>
            <p>₹149</p>
        </div>

        <div class="food">
            <div class="emoji">🍝</div>
            <h3>Pasta</h3>
            <p>Creamy Italian pasta</p>
            <p>₹179</p>
        </div>

        <div class="food">
            <div class="emoji">🍛</div>
            <h3>Biryani</h3>
            <p>Traditional special biryani</p>
            <p>₹220</p>
        </div>

        <div class="food">
            <div class="emoji">🍰</div>
            <h3>Dessert</h3>
            <p>Sweet chocolate cake</p>
            <p>₹99</p>
        </div>

    </div>
</section>

<section class="services" id="services">

    <h2>Our Services</h2>

    <p>🍽️ Dine-In Restaurant Service</p>
    <p>🛵 Fast Home Delivery</p>
    <p>📦 Online Food Ordering</p>
    <p>🎉 Party and Event Catering</p>

</section>

<footer id="contact">
    <h3>The Flavor Hub</h3>
    <p>Contact: 9876543210</p>
    <p>Thank you for visiting our restaurant!</p>
    <p>© 2026 The Flavor Hub</p>
</footer>

</body>
</html>

OUTPUT:
<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/2d580025-afb4-4c5e-a214-d1b3269b3465" />

RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
