my-free-website/
├── index.html
├── style.css
└── script.js
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Professional Free Website</title>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.2/css/all.min.css"/>
  <link rel="stylesheet" href="style.css">
</head>
<body>

  <header>
    <h1>স্বাগতম আমার প্রফেশনাল ওয়েবসাইটে!</h1>
    <p>ফ্রি, সুন্দর এবং আকর্ষণীয় ডিজাইন</p>
  </header>

  <nav>
    <a href="#">Home</a>
    <a href="#">About</a>
    <a href="#">Services</a>
    <a href="#">Contact</a>
  </nav>

  <div class="slider">
    <div class="slides">
      <img src="https://picsum.photos/900/400?img=10" alt="Slide 1">
      <img src="https://picsum.photos/900/400?img=20" alt="Slide 2">
      <img src="https://picsum.photos/900/400?img=30" alt="Slide 3">
    </div>
  </div>

  <div class="content">
    <h2>আমাদের সম্পর্কে</h2>
    <p>আমরা ফ্রি এবং প্রফেশনাল ওয়েবসাইট ডিজাইন করি। তুমি চাইলে এই ওয়েবসাইট GitHub Pages, Netlify বা Vercel-এ হোস্ট করতে পারো।</p>
    <button onclick="alert('ধন্যবাদ! আপনি আমাদের বাটনে ক্লিক করেছেন।')">ক্লিক করো</button>
  </div>

  <div class="contact-form">
    <h3>যোগাযোগ করুন</h3>
    <input type="text" placeholder="আপনার নাম" required>
    <input type="email" placeholder="আপনার ইমেইল" required>
    <textarea placeholder="আপনার বার্তা" rows="5" required></textarea>
    <button onclick="alert('আপনার বার্তা পাঠানো হয়েছে!')">পাঠাও</button>
  </div>

  <footer>
    <p>© 2025 Professional Free Website. সব অধিকার সংরক্ষিত।</p>
    <div class="social-icons">
      <a href="#"><i class="fab fa-facebook-f"></i></a>
      <a href="#"><i class="fab fa-twitter"></i></a>
      <a href="#"><i class="fab fa-instagram"></i></a>
      <a href="#"><i class="fab fa-linkedin-in"></i></a>
    </div>
  </footer>

  <script src="script.js"></script>

</body>
</html>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: 'Arial', sans-serif;
}

body {
  background: #f5f7fa;
  color: #333;
}

header {
  background: linear-gradient(135deg, #007BFF, #00CFFF);
  color: white;
  padding: 40px 20px;
  text-align: center;
}

header h1 {
  font-size: 2.5em;
}

header p {
  font-size: 1.2em;
}

nav {
  display: flex;
  justify-content: center;
  background: #0056b3;
  flex-wrap: wrap;
}

nav a {
  color: white;
  text-decoration: none;
  padding: 15px 25px;
  display: inline-block;
  transition: 0.3s;
}

nav a:hover {
  background: #003f7f;
}

.slider {
  position: relative;
  max-width: 900px;
  margin: 30px auto;
  overflow: hidden;
  border-radius: 15px;
  box-shadow: 0 5px 15px rgba(0,0,0,0.2);
}

.slides {
  display: flex;
  transition: transform 0.5s ease-in-out;
}

.slides img {
  width: 100%;
  border-radius: 15px;
}

.content {
  text-align: center;
  margin: 40px 20px;
}

.content h2 {
  font-size: 2em;
  margin-bottom: 15px;
  color: #007BFF;
}

.content p {
  font-size: 1.1em;
  line-height: 1.6;
}

button {
  padding: 12px 25px;
  margin-top: 15px;
  background: #007BFF;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-size: 1em;
  transition: 0.3s;
}

button:hover {
  background: #0056b3;
}

.contact-form {
  max-width: 600px;
  margin: 50px auto;
  background: white;
  padding: 30px;
  border-radius: 15px;
  box-shadow: 0 5px 15px rgba(0,0,0,0.1);
}

.contact-form h3 {
  margin-bottom: 20px;
  color: #007BFF;
}

.contact-form input,
.contact-form textarea {
  width: 100%;
  padding: 12px;
  margin-bottom: 15px;
  border: 1px solid #ccc;
  border-radius: 8px;
  font-size: 1em;
}

.contact-form button {
  width: 100%;
}

footer {
  background: #333;
  color: white;
  text-align: center;
  padding: 30px 20px;
  margin-top: 20px;
}

.social-icons a {
  color: white;
  margin: 0 10px;
  font-size: 1.5em;
  transition: 0.3s;
}

.social-icons a:hover {
  color: #00CFFF;
}// Simple slider
const slides = document.querySelector('.slides');
const images = document.querySelectorAll('.slides img');
let index = 0;

function showNextSlide() {
  index++;
  if(index >= images.length) index = 0;
  slides.style.transform = 'translateX(' + (-index * 100) + '%)';
}

setInterval(showNextSlide, 3000);
