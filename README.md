<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My Personal Website</title>

<style>
/* ===== BASIC RESET ===== */
*{
  margin:0;
  padding:0;
  box-sizing:border-box;
  font-family:Arial, Helvetica, sans-serif;
}

/* ===== BODY ===== */
body{
  background:#f4f4f4;
  color:#333;
}

/* ===== HEADER ===== */
header{
  background:#111;
  color:white;
  padding:20px;
  text-align:center;
}

header h1{
  font-size:28px;
}

header p{
  font-size:14px;
  margin-top:5px;
}

/* ===== NAV ===== */
nav{
  background:#222;
  padding:10px;
  text-align:center;
}

nav a{
  color:white;
  text-decoration:none;
  margin:0 10px;
  font-size:14px;
}

nav a:hover{
  color:orange;
}

/* ===== MAIN SECTION ===== */
.container{
  max-width:1000px;
  margin:auto;
  padding:20px;
}

/* ===== PROFILE ===== */
.profile{
  display:flex;
  flex-wrap:wrap;
  align-items:center;
  background:white;
  padding:20px;
  border-radius:5px;
}

.profile img{
  width:200px;
  border-radius:10px;
}

.profile div{
  margin-left:20px;
}

.profile h2{
  margin-bottom:10px;
}

/* ===== SECTION ===== */
section{
  margin-top:30px;
  background:white;
  padding:20px;
  border-radius:5px;
}

section h2{
  margin-bottom:10px;
  color:#222;
}

/* ===== SKILLS ===== */
.skills span{
  display:inline-block;
  background:#ddd;
  padding:8px 12px;
  margin:5px;
  border-radius:20px;
  font-size:13px;
}

/* ===== SERVICES ===== */
.services{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
  gap:15px;
}

.service-box{
  background:#f9f9f9;
  padding:15px;
  border-radius:5px;
  text-align:center;
}

/* ===== CONTACT ===== */
.contact input,
.contact textarea{
  width:100%;
  padding:10px;
  margin-top:10px;
  border:1px solid #ccc;
}

.contact button{
  margin-top:10px;
  padding:10px 20px;
  background:black;
  color:white;
  border:none;
}

/* ===== FOOTER ===== */
footer{
  background:#111;
  color:white;
  text-align:center;
  padding:15px;
  margin-top:30px;
}
</style>
</head>

<body>

<header>
  <h1>My Personal Website</h1>
  <p>HTML + CSS Website</p>
</header>

<nav>
  <a href="#">Home</a>
  <a href="#">About</a>
  <a href="#">Skills</a>
  <a href="#">Services</a>
  <a href="#">Contact</a>
</nav>

<div class="container">

  <!-- PROFILE -->
  <div class="profile">
    <img src="photo.jpg" alt="My Photo">
    <div>
      <h2>Hello, I am Mohit</h2>
      <p>
        I am learning web development using mobile phone.
        This website is created using HTML and CSS only.
      </p>
    </div>
  </div>

  <!-- ABOUT -->
  <section>
    <h2>About Me</h2>
    <p>
      I am a beginner web developer.  
      I want to become a professional website designer and earn money online.
      I am learning step by step using mobile.
    </p>
  </section>

  <!-- SKILLS -->
  <section>
    <h2>My Skills</h2>
    <div class="skills">
      <span>HTML</span>
      <span>CSS</span>
      <span>Mobile Editing</span>
      <span>AI Tools</span>
      <span>Content Creation</span>
    </div>
  </section>

  <!-- SERVICES -->
  <section>
    <h2>My Services</h2>
    <div class="services">
      <div class="service-box">
        <h3>Website Design</h3>
        <p>Simple personal websites</p>
      </div>
      <div class="service-box">
        <h3>Landing Page</h3>
        <p>Business landing page</p>
      </div>
      <div class="service-box">
        <h3>Portfolio</h3>
        <p>Student & personal portfolio</p>
      </div>
    </div>
  </section>

  <!-- CONTACT -->
  <section class="contact">
    <h2>Contact Me</h2>
    <input type="text" placeholder="Your Name">
    <input type="email" placeholder="Your Email">
    <textarea rows="4" placeholder="Your Message"></textarea>
    <button>Send Message</button>
  </section>

</div>

<footer>
  <p>© 2025 My Website | Made with HTML & CSS</p>
</footer>

</body>
</html>
