<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Future Gaming</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

body{
background:#050816;
color:white;
overflow-x:hidden;
}

header{
height:100vh;
display:flex;
justify-content:center;
align-items:center;
flex-direction:column;
text-align:center;
background:linear-gradient(135deg,#000428,#004e92);
}

h1{
font-size:70px;
text-shadow:0 0 20px cyan;
}

p{
font-size:22px;
margin-top:15px;
color:#ddd;
}

button{
margin-top:30px;
padding:15px 40px;
font-size:20px;
border:none;
border-radius:50px;
background:cyan;
color:black;
cursor:pointer;
transition:.3s;
}

button:hover{
background:#00ff99;
transform:scale(1.1);
}

.games{
padding:80px 20px;
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:20px;
}

.card{
background:#111;
padding:20px;
border-radius:20px;
box-shadow:0 0 20px cyan;
transition:.3s;
}

.card:hover{
transform:translateY(-10px);
}

.card img{
width:100%;
border-radius:15px;
}

.card h2{
margin:15px 0;
}

footer{
padding:30px;
text-align:center;
background:#111;
}
</style>

</head>

<body>

<header>
<h1>FUTURE GAMING</h1>
<p>Explore Racing • Fighting • Open World • FPS • Adventure Games</p>
<button>Explore Now</button>
</header>

<section class="games">

<div class="card">
<img src="https://picsum.photos/400/250?random=1">
<h2>Racing Games</h2>
<p>High speed car racing collection.</p>
</div>

<div class="card">
<img src="https://picsum.photos/400/250?random=2">
<h2>Fighting Games</h2>
<p>Action packed fighting experience.</p>
</div>

<div class="card">
<img src="https://picsum.photos/400/250?random=3">
<h2>Open World</h2>
<p>Explore huge open worlds.</p>
</div>

<div class="card">
<img src="https://picsum.photos/400/250?random=4">
<h2>FPS Games</h2>
<p>Modern shooting games.</p>
</div>

</section>

<footer>
© 2026 Future Gaming
</footer>

</body>
</html>
<header>
<nav class="navbar">
<div class="logo">FUTURE GAMING</div>

<ul class="menu">
<li><a href="#">Home</a></li>
<li><a href="#">Games</a></li>
<li><a href="#">Videos</a></li>
<li><a href="#">Gallery</a></li>
<li><a href="#">3D</a></li>
<li><a href="#">Contact</a></li>
</ul>
</nav>

<section class="hero">

<h1>WELCOME TO THE FUTURE</h1>

<p>
Discover the world of Racing, Fighting,
Open World, FPS and Next Generation Gaming.
</p>

<a href="#" class="btn">
EXPLORE NOW
</a>

</section>

</header>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial;
}

body{

background:#050816;

color:white;

overflow-x:hidden;

}

header{

height:100vh;

background:linear-gradient(135deg,#000428,#004e92);

display:flex;

flex-direction:column;

}

.navbar{

display:flex;

justify-content:space-between;

align-items:center;

padding:20px 80px;

}

.logo{

font-size:35px;

font-weight:bold;

color:cyan;

text-shadow:0 0 20px cyan;

}

.menu{

display:flex;

gap:30px;

list-style:none;

}

.menu a{

text-decoration:none;

color:white;

font-size:18px;

transition:.3s;

}

.menu a:hover{

color:cyan;

}

.hero{

flex:1;

display:flex;

justify-content:center;

align-items:center;

flex-direction:column;

text-align:center;

}

.hero h1{

font-size:70px;

text-shadow:0 0 30px cyan;

}

.hero p{

font-size:22px;

margin:20px;

max-width:700px;

}

.btn{

padding:15px 40px;

background:cyan;

color:black;

text-decoration:none;

border-radius:50px;

font-size:20px;

transition:.4s;

}

.btn:hover{

background:#00ff99;

transform:scale(1.1);

}
<section class="games">

<h2 class="title">Featured Games</h2>

<div class="game-box">

<div class="card">
<img src="https://picsum.photos/400/250?random=11">
<h3>Racing Games</h3>
<p>Speed, drifting and realistic driving experience.</p>
<button>Explore</button>
</div>

<div class="card">
<img src="https://picsum.photos/400/250?random=12">
<h3>Fighting Games</h3>
<p>Battle with powerful fighters and champions.</p>
<button>Explore</button>
</div>

<div class="card">
<img src="https://picsum.photos/400/250?random=13">
<h3>Open World</h3>
<p>Explore huge maps and complete exciting missions.</p>
<button>Explore</button>
</div>

<div class="card">
<img src="https://picsum.photos/400/250?random=14">
<h3>FPS Games</h3>
<p>Modern shooting games with action gameplay.</p>
<button>Explore</button>
</div>

<div class="card">
<img src="https://picsum.photos/400/250?random=15">
<h3>Adventure Games</h3>
<p>Discover amazing worlds and hidden stories.</p>
<button>Explore</button>
</div>

<div class="card">
<img src="https://picsum.photos/400/250?random=16">
<h3>Horror Games</h3>
<p>Dark environments and thrilling challenges.</p>
<button>Explore</button>
</div>

</div>

</section>
.games{

padding:80px;

background:#08111f;

}

.title{

text-align:center;

font-size:50px;

color:cyan;

margin-bottom:40px;

text-shadow:0 0 20px cyan;

}

.game-box{

display:grid;

grid-template-columns:repeat(auto-fit,minmax(300px,1fr));

gap:30px;

}

.card{

background:#111827;

border-radius:20px;

overflow:hidden;

box-shadow:0 0 20px cyan;

transition:.4s;

}

.card:hover{

transform:translateY(-10px);

box-shadow:0 0 40px cyan;

}

.card img{

width:100%;

height:220px;

object-fit:cover;

}

.card h3{

padding:15px;

font-size:28px;

}

.card p{

padding:0 15px 20px;

color:#ddd;

}

.card button{

margin:20px;

padding:12px 30px;

border:none;

background:cyan;

border-radius:30px;

cursor:pointer;

font-size:18px;

font-weight:bold;

}

.card button:hover{

background:#00ff99;

}
<section class="gallery">

<h2 class="title">Gaming Gallery</h2>

<div class="gallery-box">

<div class="item">
<img src="https://picsum.photos/500/300?random=21">
<div class="overlay">
<h3>Night Racing</h3>
</div>
</div>

<div class="item">
<img src="https://picsum.photos/500/300?random=22">
<div class="overlay">
<h3>Battle Arena</h3>
</div>
</div>

<div class="item">
<img src="https://picsum.photos/500/300?random=23">
<div class="overlay">
<h3>Open World</h3>
</div>
</div>

<div class="item">
<img src="https://picsum.photos/500/300?random=24">
<div class="overlay">
<h3>Cyber City</h3>
</div>
</div>

<div class="item">
<img src="https://picsum.photos/500/300?random=25">
<div class="overlay">
<h3>FPS Action</h3>
</div>
</div>

<div class="item">
<img src="https://picsum.photos/500/300?random=26">
<div class="overlay">
<h3>Adventure</h3>
</div>
</div>

</div>

</section>
.gallery{

padding:80px;

background:#030712;

}

.gallery-box{

display:grid;

grid-template-columns:repeat(auto-fit,minmax(320px,1fr));

gap:25px;

}

.item{

position:relative;

overflow:hidden;

border-radius:20px;

box-shadow:0 0 20px cyan;

}

.item img{

width:100%;

display:block;

transition:.5s;

}

.overlay{

position:absolute;

left:0;

right:0;

bottom:0;

padding:20px;

background:rgba(0,0,0,.6);

color:white;

}

.item:hover img{

transform:scale(1.1);

}
<section class="videos">

<h2 class="title">Gaming Videos</h2>

<div class="video-grid">

<div class="video-card">
<iframe width="100%" height="250"
src="https://www.youtube.com/embed/dQw4w9WgXcQ"
title="Gaming Video"
frameborder="0"
allowfullscreen>
</iframe>

<h3>Racing Gameplay</h3>

<p>Watch exciting racing gameplay.</p>

</div>

<div class="video-card">

<iframe width="100%" height="250"
src="https://www.youtube.com/embed/aqz-KE-bpKQ"
title="Gaming Video"
frameborder="0"
allowfullscreen>
</iframe>

<h3>Fighting Gameplay</h3>

<p>Epic battles and action gameplay.</p>

</div>

<div class="video-card">

<iframe width="100%" height="250"
src="https://www.youtube.com/embed/jNQXAC9IVRw"
title="Gaming Video"
frameborder="0"
allowfullscreen>
</iframe>

<h3>Adventure Gameplay</h3>

<p>Explore beautiful game worlds.</p>

</div>

</div>

</section>

<section class="counter">

<div class="box">

<h1>500+</h1>

<p>Games</p>

</div>

<div class="box">

<h1>250+</h1>

<p>Videos</p>

</div>

<div class="box">

<h1>100+</h1>

<p>Reviews</p>

</div>

<div class="box">

<h1>24/7</h1>

<p>Updates</p>

</div>

</section>
.videos{

padding:80px;

background:#06121d;

}

.video-grid{

display:grid;

grid-template-columns:repeat(auto-fit,minmax(350px,1fr));

gap:30px;

}

.video-card{

background:#111827;

padding:20px;

border-radius:20px;

box-shadow:0 0 20px cyan;

transition:.4s;

}

.video-card:hover{

transform:translateY(-10px);

}

.video-card h3{

margin-top:15px;

font-size:28px;

}

.video-card p{

color:#ccc;

margin-top:10px;

}

.counter{

padding:80px;

display:grid;

grid-template-columns:repeat(auto-fit,minmax(220px,1fr));

gap:25px;

background:#020617;

}

.box{

background:#111827;

padding:40px;

border-radius:20px;

text-align:center;

box-shadow:0 0 20px cyan;

}

.box h1{

font-size:60px;

color:cyan;

}

.box p{

font-size:22px;

margin-top:10px;

}


