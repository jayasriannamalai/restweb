# Ex.05 Complex Problem: Restaurant Website
## Date:01-12-2026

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
home.html
<html>
    <head>
        <title>SRI RESTAURANT</title>
        <link rel="stylesheet" href="home.css">
    </head>
    <body>
        <div class="header">
            <div class="head-child1">
                <a href="home.html">Home</a>
            </div>
            <div class="head-child2">
                <a href="menu.html">Menu</a>
            </div>
            <div class="head-child3">
                <a href="admin.html">Admin</a>
            </div>
            <div class="head-child4">
                <a href="contact.html">Contact</a>
            </div>
        </div>
        <br><br>
        <h1 class="font" color="lavender">CRISPY CAFE</h1>
        
        <center><h3>"Where There is Food There is Love"</h3>
                <h3>"Good food brings people together,and we serve it with passion
                    From the first aroma to the last bite,we promise a taste you'll remember and a table you'll
                    want to come back to."
                </h3>
        </center>
        <center><img src="web 1.avif" width="500px" height="300px"><img src="web 2.jpg" width="500px" height="300px"></center>
        <footer>
            <center> JAYASRI A &copy; (26014582)</center>
        </footer>
    </body>
</html>

home.css

.header
{
    display: flex;
    border: 2px solid rgb(244, 8, 197);
    padding: 5px;
    background: brown;
    position:fixed;
    width: 100%;
    top: 0;
    left: 0;
    justify-content: space-evenly;
    
}
a
{
    text-decoration: none;
    color: orange;
}
.card
{
    
    display: flex;
    margin: 20px;
    flex-direction: column;
    border: 2px solid rgb(255, 230, 0);
    background: lavender;  
    border-radius: 20px;
    padding: 5px;
    text-align: center;
}
footer
{
    position: fixed;
    bottom: 0;
    background: lightgreen;
    width: 100%;
    left: 0;
}
body
{
    background: linear-gradient(-35deg,rgb(64, 180, 238),lightpink,lightyellow);
                
}
.parent-card
{
    display: flex;
    justify-content: center;
}
.font
{
    font-size: 80px;
}
img
{
    margin-right: 20px;
}

menu.html

<html>
    <head>
        <title>SRI RESTAURANT</title>
        <link rel="stylesheet" href="menu.css"> 
    </head>
    <body>
        <div class="header">
            <div class="head-child1">
                <a href="home.html">Home</a>
            </div>
            <div class="head-child2">
                <a href="menu.html">Menu</a>
            </div>
            <div class="head-child3">
                <a href="admin.html">Admin</a>
            </div>
            <div class="head-child4">
                <a href="contact.html">Contact</a>
            </div>
        </div>
        <br><br>

        <h1 class="font">MENU</h1>
        <div class="parent-card">
        <div class="card">
            <div class="card-child1">
                <img src="burger.webp" width="150" height="150" >
            </div>
            <div class="card-child2">
                <h3><font color="black">SPICY BURGER</font></h3>
            </div>
            <div class="card-child3">
                <h4><font color="black">RS-250</font></h4>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="shawarma.webp" width="150" height="150">
            </div>
            <div class="card-child2">
                <h3><font color="black">JUICY SHAWARMA</font></h3>
            </div>
            <div class="card-child3">
                <h4><font color="black">RS-200</font></h4>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="pizza.jpg" width="150" height="150">
            </div>
            <div class="card-child2">
                <h3><font color="black">WHITE SAUCE PASTA</font></h3>
            </div>
            <div class="card-child3">
                <h4><font color="black">RS-250</font></h4>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="falooda.jpg" width="150" height="150">
            </div>
            <div class="card-child2">
                <h3><font color="black">FALOODA</font></h3>
            </div>
            <div class="card-child3">
                <h4><font color="black">RS-150</font></h4>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="pasta.jpg" width="150" height="150">
            </div>
            <div class="card-child2">
                <h3><font color="black">WHITE SAUCE PASTA</font></h3>
            </div>
            <div class="card-child3">
                <h4><font color="black">RS-200</font></h4>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="bread omlette.jpg" width="150" height="150">
            </div>
            <div class="card-child2">
                <h3><font color="black">BREAD OMLETTE</font></h3>
            </div>
            <div class="card-child3">
                <h4><font color="black">RS-300</font></h4>
            </div>
        </div>
        </div>
        <footer>
            <center>JAYASRI A &copy; (26014582)</center>
        </footer>
    </body>
</html>

menu.css

.header
{
    display: flex;
    border: 2px solid rgb(216, 30, 142);
    padding: 10px;
    background: brown;
    position:fixed;
    width: 100%;
    top: 0;
    left: 0;
    justify-content: space-evenly;
}
a
{
    text-decoration: none;
    color: orange;
}
.card
{
    display: flex;
    margin: 20px;
    flex-direction: column;
    border: 1px solid rgb(230, 250, 56);
    background: lavender;  
    border-radius: 20px;
    padding: 5px;
    text-align: center;
    width:220px;
}
footer
{
    position: fixed;
    bottom: 0;
    background: lightgreen;
    width: 100%;
    left: 0;
}
body
{
    background: linear-gradient(-35deg,rgb(17, 190, 229),lightpink,lightyellow);   
}
.parent-card
{
    display: flex;
    justify-content: center;
}
.font
{
    font-size: 70px;
}

admin.html

<html>
    <head>
        <title>SRI RESTAURANT</title>
        <link rel="stylesheet" href="admin.css">

    </head>
    <body>
        <div class="header">
            <div class="head-child1">
                <a href="home.html">Home</a>
            </div>
            <div class="head-child2">
                <a href="menu.html">Menu</a>
            </div>
            <div class="head-child3">
                <a href="admin.html">Admin</a>
            </div>
            <div class="head-child4">
                <a href="contact.html">Contact</a>
            </div>
        </div>
        <br><br>

        <h1 class="font">ADMINISTRATION TEAM</h1>
        <div class="parent-card">
        <div class="card">
            <div class="card-child1">
                <img src="jayasri.jpeg" width="150" height="150" >
            </div>
            <div class="card-child2">
                <h3><font color="black">JAYASRI A</font></h3>
            </div>
            <div class="card-child3">
                <h4><font color="black">FOUNDER</font></h4>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="bharath 1.jpeg" width="150" height="150">
            </div>
            <div class="card-child2">
                <h3><font color="black">BHARATH</font></h3>
            </div>
            <div class="card-child3">
                <h4><font color="black">MARKETING MANAGER</font></h4>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="dhanush.jpg" width="150" height="150">
            </div>
            <div class="card-child2">
                <h3><font color="black">DHANUSH</font></h3>
            </div>
            <div class="card-child3">
                <h4><font color="black">MASTER CHEF</font></h4>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="ramya.jpeg" width="150" height="150">
            </div>
            <div class="card-child2">
                <h3><font color="black">RAMYA</font></h3>
            </div>
            <div class="card-child3">
                <h4><font color="black">ADMIN EXECUTIVE</font></h4>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="sivakarthikeyan.jpg" width="150" height="150">
            </div>
            <div class="card-child2">
                <h3><font color="black">SIVAKARTHIKEYAN</font></h3>
            </div>
            <div class="card-child3">
                <h4><font color="black">CAPTAIN</font></h4>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="samantha.jpg" width="150" height="150">
            </div>
            <div class="card-child2">
                <h3><font color="black">SAMANTHA</font></h3>
            </div>
            <div class="card-child3">
                <h4><font color="black">INVENTORY MANAGER</font></h4>
            </div>
        </div>
        </div>
        <footer>
            <center>JAYASRI A &copy; (26014582)</center>
        </footer>
    </body>
</html>

admin.css

.header
{
    display: flex;
    border: 2px solid rgb(246, 30, 206);
    padding: 10px;
    background: brown;
    position:fixed;
    width: 100%;
    top: 0;
    left: 0;
    justify-content: space-evenly;
}
a
{
    text-decoration: none;
    color: orange;
}
.card
{
    margin:20px;
    display: flex;
    flex-direction: column;
    border: 1px solid rgb(215, 240, 23);
    background: lavender;  
    border-radius: 15px;
    padding: 5px;
    text-align: center;
    width:220px;
}
footer
{
    position: fixed;
    bottom: 0;
    background: lightgreen ;
    width: 100%;
    left: 0;
}
body
{
    background: linear-gradient(-35deg,rgb(29, 195, 246),lightpink,lightyellow);       
}
.parent-card
{
    display: flex;
    justify-content: center;
}
.font
{
    font-size: 70px;
}

contact.html

<html>
    <head>
        <title>SRI RESTAURANT</title>
        <link rel="stylesheet" href="contact.css">
        
    </head>
    <body>
        <div class="header">
            <div class="head-child1">
                <a href="home.html">Home</a>
            </div>
            <div class="head-child2">
                <a href="menu.html">Menu</a>
            </div>
            <div class="head-child3">
                <a href="admin.html">Admin</a>
            </div>
            <div class="head-child4">
                <a href="contact.html">Contact</a>
            </div>
        </div>
        <br><br>
        <center>
        <h1>CONTACT</h1>
        <h2>Venue:</h2>
        <h3>58 sarojini street</h3>
        <h3>Kancheepuram District</h3>
        <h3>Chennai,India.</h3>

        <h1>Phone NO:</h1>
        <h3>+91 1020304050</h3>
        
        <h1>Email Id:</h1>
        <h3>jassri888@gmail.com</h3>
        </center>
        <footer>
           <center>JAYASRI A &copy; (26014582)</center>
        </footer>
    </body>
</html>

contact.css

.header
{
    display: flex;
    border: 2px solid rgb(247, 33, 240);
    padding: 10px;
    background: brown;
    position:fixed;
    width: 100%;
    top: 0;
    left: 0;
    justify-content: space-evenly;
}
a
{
    text-decoration: none;
    color: orange;
}
.card
{
    margin:20px;
    display: flex;
    flex-direction: column;
    border: 1px solid rgb(243, 250, 41);
    background: lavender;  
    border-radius: 20px;
    padding: 5px;
    text-align: center;
}
footer
{
    position: fixed;
    bottom: 0;
    background: lightgreen;
    width: 100%;
    left: 0;
}
body
{
    background: linear-gradient(-35deg,rgb(34, 240, 255),lightpink,lightyellow);             
}
.parent-card
{
    display: flex;
    justify-content: center;
}
.font
{
    font-size: 70px;
}

```
## OUTPUT:
![alt text](<Screenshot (73).png>)
![alt text](<Screenshot (74).png>)
![alt text](<Screenshot (75).png>)
![alt text](<Screenshot (76).png>)

## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
