

<!DOCTYPE html>
<html>
<head>
<style>
  
* {
box-sizing: border-box;
}


body {
margin: 0;
background: rgb(16, 24, 39);
color: rgb(255, 255, 255);
font-family: Arial;
text-align: center;
}

header {
background: rgb(23, 43, 69);
padding: 5%;
}

header h1 {
color: rgb(0, 255, 204);
font-size: 250%;
}


.tutorial {
background: rgb(28, 46, 69);
width: 85%;
margin: 5% auto;
padding: 5%;
border-radius: 3%;
}

.tutorial h2 
color: rgb(0, 255, 204);
}

.tutorial h3 {
color: rgb(255, 204, 0);
}

.tutorial p {
color: rgb(220, 220, 220);
line-height: 1.5;
}

.start {
display: inline-block;
background: rgb(0, 255, 204);
color: rgb(0, 0, 0);
padding: 3%;
margin-top: 5%;
text-decoration: none;
border-radius: 5%;
font-weight: bold;
}



input {
width: 90%;
padding: 4%;
margin: 3%;
border: none;
border-radius: 5%;
}

button {
width: 90%;
padding: 4%;
margin-top: 4%;
background: rgb(0, 255, 204);
color: rgb(0, 0, 0);
border: none;
border-radius: 5%;
font-weight: bold;

}


</style>
<title>Gaming Login</title>
<link rel="stylesheet" href="style.css">
</head>

<body>
    
<header>
<h1>GAMING ZONE</h1>
<p>Welcome to the Ultimate Gaming Website!</p>
</header>
<hr>

<section class="tutorial">
<h2>HOW TO PLAY</h2>

<h3>Step 1: Create Your Account</h3>
<p>Enter your username and password.</p>

<h3>Step 2: Read the Instructions</h3>
<p>Learn the basic rules before entering.</p>

<h3>Step 3: Login</h3>
<p>Scroll down and click the LOGIN button.</p>

<h3>Step 4: Enjoy Gaming!</h3>
<p>Get ready and have fun playing!</p>
<hr>
<h2> GAME RULES</h2>
<p>1. Use your own username.</p>
<p>2. Keep your password private.</p>
<p>3. Follow the game instructions.</p>
<p>4. Have fun and play responsibly.</p>

<a href="#login" class="start">START LOGIN</a>
</section>


<section class="login" id="login">
<hr>
<h2>PLAYER LOGIN</h2>

<form>
<input type="text"
placeholder="Enter Username" required>

<input type="password"
placeholder="Enter Password" required>

<button type="submit">LOGIN</button>
</form>

<p>Welcome, Player!</p>

</section>

<footer>
<p>2026 GAMING ZONE</p>
</footer>

</body>
</html>
