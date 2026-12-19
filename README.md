# Ex.05 Complex Problem: Restaurant Website
## Date:20.11.26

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
HOME PAGE

<!DOCTYPE html>
<html>
    <head>
        <title>My web page</title>
        <link href="style1.css" rel="stylesheet">
    </head>
        <body align ="center",bgcolor = "#302016">
            
            <nav>
               <a href="home.html">HOME</a>
               <a href="menu.html">MENU</a>
               <a href="admin.html">ADMIN</a>
               <a href="contact.html">CONTACT</a>
            </nav>
            
            <h1>PANAI OLAI</h1>
        
        <div class="container">  
           <div class="content">

            <h2>The taste of Tamil tradition!</h2>

            <p>
                                       "Every bite carries a mother's love."
          Experience the warmth of traditional Tamil cooking, where every dish is prepared with authentic flavours,
                                 timeless recipes and the love of Amma's kitchen.

            </b>
            </p>

            <div class="image">
                 <img src="C:\Users\acer\Downloads\Heritage South Indian Dining Hall.png"  width="600",height="500" align="center">
            </div>
            <p>
                <b> heritage of flavours. A heart full of love.</b>
            </p>

           <p></p>
           </div>

    </div>
            
           
            <footer>
                &copy; Sangamithra.R (26001739) (All rights reserved)
            </footer>

        </body>
   
</html> 

MENU PAGE


<!DOCTYPE html>
<html>
<head>
    <title>My web page</title>
    <link href="style1.css" rel="stylesheet">
</head>

<body>

    <nav>
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </nav>

    <h1>PANAI OLAI</h1>

    <div class="card-container menu-container">

        <!-- Full Meals -->
        <div class="card">
            <img src="C:\Users\acer\Downloads\fullmeals.jpeg" alt="Full Meals">
            <h2>Full Meals</h2>
            <p>Rs.170</p>
        </div>

        
        <div class="card">
            <img src="C:\Users\acer\Downloads\mini.jpeg" alt="Mini Tiffin">
            <h2>Mini Tiffin</h2>
            <p>Rs.100</p>
        </div>

        
        <div class="card">
            <img src="C:\Users\acer\Downloads\ppaniyaram.jpeg" alt="Kuzhi Paniyaram">
            <h2>Kuzhi Paniyaram</h2>
            <p>Rs.70</p>
        </div>

        
        <div class="card">
            <img src="C:\Users\acer\Downloads\pongal.jpeg" alt="Ven Pongal">
            <h2>Ven Pongal</h2>
            <p>Rs.80</p>
        </div>

        
        <div class="card">
            <img src="C:\Users\acer\Downloads\payasam.jpeg" alt="Payasam">
            <h2>Payasam</h2>
            <p>Rs.50</p>
        </div>

        
        <div class="card">
            <img src="C:\Users\acer\Downloads\coffee.jpeg" alt="Filter Coffee">
            <h2>Filter Coffee</h2>
            <p>Rs.30</p>
        </div>

        
        <div class="card">
            <img src= "C:\Users\acer\Downloads\tea.jpeg" alt="Tea">
            <h2>Tea</h2>
            <p>Rs.15</p>
        </div>

    </div>

    <footer>
        &copy; Sangamithra.R (26001739) (All rights reserved)
    </footer>

</body>
</html>


ADMIN PAGE 
<!DOCTYPE html>
<html>
<head>
    <title>My web page</title>
    <link rel="stylesheet" href="style1.css">
</head>

<body>

    <nav>
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </nav>

    <h1>PANAI OLAI</h1>

    <h2 class="page-heading">ADMINISTRATION TEAM</h2>

    <div class="card-container admin-container">

        <!-- First person -->
        <div class="card">
            <img src="C:\Users\acer\Downloads\ceo.jpeg">

            <h3>Sangamithra</h3>
            <p>CEO</p>
        </div>

        <!-- Second person -->
        <div class="card">
            <img src="C:\Users\acer\Downloads\Harry.jpeg" >

            <h3>Harry Potter</h3>
            <p>Service Head</p>
        </div>

        <!-- Third person -->
        <div class="card">
            <img src="C:\Users\acer\Downloads\head.jpeg" >

            <h3>MS Dhoni</h3>
            <p>Manager</p>
        </div>

        <!-- Fourth person -->
        <div class="card">
            <img src="C:\Users\acer\Downloads\andrew.jpeg" >

            <h3>Andrew Garfield</h3>
            <p>Executive Chef</p>
        </div>

    </div>

    <footer>
        &copy; Sangamithra.R (26001739) (All rights reserved)
    </footer>

</body>
</html>

CONTACT PAGE 

<!DOCTYPE html>
<html>
    <head>
        <title>My web page</title>
        <link href="style1.css" rel="stylesheet">
    </head>
        <body align ="center">
            
            <nav>
               <a href="home.html">HOME</a>
               <a href="menu.html">MENU</a>
               <a href="admin.html">ADMIN</a>
               <a href="contact.html">CONTACT</a>
            </nav>
            
            <h1>PANAI OLAI</h1>
        
        <div class="container">
            <div class="content">
                <p>
                  <b>CONTACT</b>
                </p>
                
                <p><b>Visit us :</b>
                    <br>
                   Panai Olai<br>
                   No.11,Gandhi Street,<br>
                   Kanchipuram,<br>
                   India.
                </p>
                
                <p>
                    <b>Phone:</b><br>
                       +91 9123456780
                </p>
                <p>
                    <b>Email ID:</b><br>
                       PanaiOlai07@gmail.com
                </p>

           </div>

    </div>
            
           
            <footer text-allign = "center">
                &copy;Sangamithra.R (26001739) (All rights reserved)
            </footer>

        </body>
   
</html>   

CSS PROGRAM



* {
    box-sizing: border-box;
}

body {
    margin: 0;
    padding: 0;
    font-family: Georgia, serif;
    color: black;

    background-image: url("bgimg.jpeg");
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
    background-attachment: fixed;
}

/* NAVIGATION */

nav {
    background-color: white;
    padding: 15px;
    text-align: center;

    position: fixed;
    top: 20px;
    right: 20px;
    width: 40%;

    border: 2px solid black;
    z-index: 1000;
}

nav a {
    color: black;
    margin: 15px;
    font-size: 18px;
    text-decoration: none;
    font-family: Georgia, serif;
}

/* MAIN HEADING */

h1 {
    color: darkgreen;
    text-align: center;
    font-size: 45px;
    margin-top: 110px;
    font-family: Georgia, serif;
}

/* ADMIN HEADING */

.page-heading {
    color: darkgreen;
    text-align: left;
    font-size: 32px;
    margin: 35px 25px;
}

/* CARD CONTAINER */

.card-container {
    display: grid;
    gap: 20px;
    padding: 20px 25px;
    margin-bottom: 50px;
}

/* ADMIN - FOUR PHOTOS IN ONE ROW */

.admin-container {
    grid-template-columns: repeat(4, minmax(0, 1fr));
}

/* MENU - SEVEN PHOTOS IN ONE ROW */

.menu-container {
    display: grid;
    grid-template-columns: repeat(7, minmax(0, 1fr));
    gap: 12px;
    width: 100%;
    padding: 20px;
    align-items: start;
}

/* INDIVIDUAL CARDS */

.card {
    background-color: beige;
    padding: 15px;
    border-radius: 12px;
    text-align: center;

    display: flex;
    flex-direction: column;
    align-items: center;
}

/* ADMIN IMAGES */

.admin-container .card img {
    width: 190px;
    max-width: 100%;
    height: 190px;
    object-fit: cover;
    border-radius: 50%;
}

/* MENU IMAGES */

.menu-container .card img {
    width: 100%;
    height: 140px;
    object-fit: cover;
    border-radius: 10px;
}

/* ADMIN NAMES */

.card h3 {
    color: darkgreen;
    font-size: 22px;
    margin: 15px 0 5px;
    font-family: Georgia, serif;
}

/* MENU FOOD NAMES */

.menu-container .card h2 {
    color: darkgreen;
    font-size: 17px;
    text-align: center;
    margin: 12px 0 5px;
    font-family: Georgia, serif;
}

/* TEXT AND PRICES */

.card p {
    color: black;
    font-size: 17px;
    margin: 5px 0;
    font-family: Georgia, serif;
}

/* MENU PRICES */

.menu-container .card p {
    font-size: 15px;
    color: black;
}

/* FOOTER */

footer {
    background-color: grey;
    color: black;
    text-align: center;
    padding: 12px;
    margin-top: 30px;
    width: 100%;
}

/* RESPONSIVE DESIGN */

@media (max-width: 1100px) {

    .menu-container {
        grid-template-columns: repeat(4, 1fr);
    }

    .admin-container {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media (max-width: 600px) {

    nav {
        width: 95%;
        right: 2.5%;
    }

    nav a {
        margin: 5px;
        font-size: 13px;
    }

    .menu-container {
        grid-template-columns: repeat(2, 1fr);
    }

    .admin-container {
        grid-template-columns: repeat(2, 1fr);
    }
}
```


## OUTPUT:
HOME PAGE :
<img width="1920" height="1080" alt="Screenshot (71)" src="https://github.com/user-attachments/assets/c286756b-3cfd-475f-9488-9a715c72fb81" />

MENU PAGE :
<img width="1920" height="1080" alt="Screenshot (72)" src="https://github.com/user-attachments/assets/ee6c7d48-7953-4300-8e60-9f437f1357a3" />

ADMIN PAGE:
<img width="1920" height="1080" alt="Screenshot (73)" src="https://github.com/user-attachments/assets/17e512ef-9b71-49c1-8559-57d711c66aaf" />

CONTACT PAGE:

<img width="1920" height="1080" alt="Screenshot (74)" src="https://github.com/user-attachments/assets/0dd67704-ef6e-4934-bbb7-469ae7eb50d8" />


## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
