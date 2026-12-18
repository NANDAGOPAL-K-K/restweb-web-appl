# Ex.05 Complex Problem: Restaurant Website
## Date:8-12-26

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:
```
HOMEPAGE 

<html>
    <head>
        <title>Jananayagan Virunthagam</title>
        <link rel="stylesheet" href="homepage.css">
    </head>
    <body>
        <header>
            <h1>JANANAYAGAN VIRUNTHAGAM</h1>
            <p>Where Every Meal Feels Like A Celebration</p>
        </header>
        <nav>
            <a href="homepage.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMINISTRATION</a>
            <a href="contact.html">CONTACT</a>
        </nav>
        <div class="banner">
            <h2>WELCOME TO JANANAYAGAN VIRUNTHAGAM</h2>
            <p>Good Food, Good Mood, Good Company</p>
            <img src="hotelimg.jpg" class="banner-img">
            <a href="menu.html" class="btn">View Our Dishes</a>
        </div>
        <div class="content">
            <h2>Our Story</h2>
            <p>
                Jananayagan Virunthagam is a family restaurant near the sea
                in Neelankarai. We cook every dish fresh each day, using
                quality ingredients and a lot of care. Come with your family
                and friends, relax, and enjoy a meal you will remember.
            </p>
            <h2>What Makes Us Special</h2>
            <p>Fresh Food | Friendly Staff | Peaceful Place</p>
        </div>
        <footer>
            <p>Done By: NANDAGOPAL K K</p>
            <p>Ref No: 26017428</p>
        </footer>
    </body>
</html>

MENU 

<html>
    <head>
        <title>Our Menu</title>
        <link rel="stylesheet" href="menu.css">
    </head>
    <body>
        <header>
            <h1>OUR FOOD MENU</h1>
            <p>Taste The Best Of Jananayagan Virunthagam</p>
        </header>
        <nav>
            <a href="homepage.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMINISTRATION</a>
            <a href="contact.html">CONTACT US</a>
        </nav>
        <h2 class="heading">Freshly Made For You</h2>
        <div class="food-container">
            <div class="food">
                <img src="friedrice.jpg">
                <h3>Chicken Fried Rice</h3>
                <p>Price: ₹220</p>
            </div>
            <div class="food">
                <img src="pizza.jpg">
                <h3>Cheese Pizza</h3>
                <p>Price: ₹280</p>
            </div>
            <div class="food">
                <img src="pasta.jpg">
                <h3>Pasta</h3>
                <p>Price: ₹180</p>
            </div>
            <div class="food">
                <img src="icecream.jpg">
                <h3>Ice Cream</h3>
                <p>Price: ₹110</p>
            </div>
            <div class="food">
                <img src="donuts.jpg">
                <h3>Donuts</h3>
                <p>Price: ₹100</p>
            </div>
            <div class="food">
                <img src="milkshake.jpg">
                <h3>Milkshakes</h3>
                <p>Price: ₹150</p>
            </div>
        </div>
        <footer>
            <p>Done By: NANDAGOPAL K K</p>
            <p>Ref No: 26017428</p>
        </footer>
    </body>
</html>

ADMIN 

<html>
    <head>
        <title>Administration</title>
        <link rel="stylesheet" href="admin.css">
    </head>
    <body>
        <header>
            <h1>OUR ADMINISTRATION</h1>
            <p>The People Who Run Jananayagan Virunthagam</p>
        </header>
        <nav>
            <a href="homepage.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMINISTRATION</a>
            <a href="contact.html">CONTACT US</a>
        </nav>
        <h2 class="heading">Our Hardworking Team</h2>
        <div class="food-container">
            <div class="food">
                <img src="Thuppakki.jpg">
                <h3>Thuppakki</h3>
                <p>Restaurant Manager</p>
            </div>
            <div class="food">
                <img src="Kaththi.jpg">
                <h3>Kaththi</h3>
                <p>Assistant Manager</p>
            </div>
            <div class="food">
                <img src="Theri.jpg">
                <h3>Theri</h3>
                <p>Head Chef</p>
            </div>
            <div class="food">
                <img src="Mersal.jpg">
                <h3>Mersal</h3>
                <p>Customer Service Manager</p>
            </div>
            <div class="food">
                <img src="Bigil.jpg">
                <h3>Bigil</h3>
                <p>Accountant</p>
            </div>
            <div class="food">
                <img src="Leo.jpg">
                <h3>Leo</h3>
                <p>Receptionist</p>
            </div>
        </div>
        <footer>
            <p>Done By: NANDAGOPAL K K</p>
            <p>Ref No: 26017428</p>
        </footer>
    </body>
</html>

CONTACT 

<html>
    <head>
        <title>Contact Us</title>
        <link rel="stylesheet" href="contact.css">
    </head>
    <body>
        <header>
            <h1>CONTACT US</h1>
            <p>We Would Love To Hear From You</p>
        </header>
        <nav>
            <a href="homepage.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMINISTRATION</a>
            <a href="contact.html">CONTACT US</a>
        </nav>
        <div class="contact">
            <h2>Visit Or Call Us</h2>
            <h3>Our Address</h3>
            <p>Jananayagan Virunthagam</p>
            <p>Casuarina Drive, Neelankarai, East Coast Road (ECR), Chennai, Tamil Nadu, India.</p>
            <h3>Phone Number</h3>
            <p>+91 9444291405</p>
            <h3>Email Address</h3>
            <p>jananayaganvirunthagam@gmail.com</p>
            <h3>Opening Hours</h3>
            <p>Open All 7 Days</p>
            <p>11:00 AM - 11:00 PM</p>
        </div>
        <footer>
            <p>Done By: NANDAGOPAL K K</p>
            <p>Ref No: 26017428</p>
        </footer>
    </body>
</html>


```

## OUTPUT:

![alt text](<Screenshot (76).png>)

![alt text](<Screenshot (80).png>)

![alt text](<Screenshot (81).png>)

![alt text](<Screenshot (82).png>)


## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
