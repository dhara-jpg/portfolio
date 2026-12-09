/* ========== BASIC RESET ========== */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth; /* smooth scrolling when you click the menu */
}

body {
  background-color: #13203b;   /* dark navy */
  color: white;
  font-family: Arial, Helvetica, sans-serif;
}

/* ========== INTRO SECTION ========== */
.intro {
  display: flex;               /* puts image and text side by side */
  align-items: center;         /* centers them vertically */
  gap: 40px;
  max-width: 1100px;
  margin: 0 auto;
  padding: 60px 20px;
}

.intro-image {
  width: 500px;
  max-width: 45%;
  height: auto;
}

.intro-text {
  font-size: 36px;
  line-height: 1.05;
  max-width: 500px;
}

.divider {
  width: 85%;
  margin: 0 auto;
  border: none;
  border-top: 1px solid white;
}

/* ========== GALLERY SECTION ========== */
.gallery {
  display: flex;
  justify-content: space-between;
  max-width: 1200px;
  margin: 0 auto;
  padding: 80px 20px;
}

/* Left menu - stays on screen while you scroll */
.gallery-menu {
  position: sticky;
  top: 100px;                  /* distance from top when it sticks */
  align-self: flex-start;      /* needed so sticky works inside flex */
  display: flex;
  flex-direction: column;
  gap: 40px;
  width: 30%;
}

.gallery-menu a {
  color: white;
  text-decoration: none;
  font-size: 28px;
}

.gallery-menu a:hover {
  opacity: 0.6;
}

/* Right images */
.gallery-images {
  width: 62%;
  display: flex;
  flex-direction: column;
  gap: 50px;
}

.gallery-item {
  position: relative;          /* lets the title sit on top of the image */
}

.gallery-item img {
  width: 100%;
  height: 700px;
  object-fit: cover;           /* crops the image neatly to fit */
  display: block;
}

.gallery-item h2 {
  position: absolute;
  bottom: 20px;
  left: 20px;
  font-size: 26px;
  color: white;
}

/* ========== FOOTER ========== */
.footer {
  padding: 60px 20px 40px;
}

.contact {
  max-width: 1100px;
  margin: 0 auto 60px;
  padding-left: 20px;
}

.contact h3 {
  font-size: 18px;
  letter-spacing: 1px;
  margin-bottom: 20px;
}

.contact p {
  font-size: 16px;
  margin-bottom: 15px;
}

.footer-line {
  border: none;
  border-top: 1px solid white;
}

.copyright {
  text-align: center;
  padding: 15px 0;
  font-size: 16px;
}

/* ========== MOBILE (screens under 800px) ========== */
@media (max-width: 800px) {
  .intro {
    flex-direction: column;
  }

  .intro-image {
    max-width: 100%;
  }

  .intro-text {
    font-size: 26px;
  }

  .gallery {
    flex-direction: column;
  }

  .gallery-menu {
    position: static;          /* no sticky on phones */
    width: 100%;
    margin-bottom: 40px;
    gap: 20px;
  }

  .gallery-images {
    width: 100%;
  }

  .gallery-item img {
    height: 450px;
  }
}

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Dhara Sharma | Portfolio</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

  <!-- ========== INTRO SECTION ========== -->
  <section class="intro">
    <img class="intro-image" src="3435 (1).png" alt="">

    <p class="intro-text">
      Hi!! my name is Dhara Sharma, im an 19 year old illustrator<br>
      and graphic Designer... well illustrator more currently as
      you can see.. anyways!! lets get into it. And this.. this is my
      portfolio!
    </p>
  </section>

  <hr class="divider">

  <!-- ========== GALLERY SECTION ========== -->
  <section class="gallery">

    
    <!-- Right side: images -->
    <div class="gallery-images">

      <div class="gallery-item" id="illustrations">
        <img src="izana.jpeg" alt=">
        <h2>ILLUSTRATIONS</h2>
      </div>

      <div class="gallery-item" id="font-making">
        <img src="5996 (1) (1).jpg" alt="">
        <h2>FONT MAKING</h2>
      </div>

      <div class="gallery-item" id="costume-design">
        <img src="costume3.jpeg" alt="">
        <h2>COSTUME DESIGN</h2>
      </div>

    </div>
  </section>

  <!-- ========== FOOTER ========== -->
  <footer class="footer">
    <div class="contact">
      <h3>CONTACT ME</h3>
      <p>@this_isnt_dhara</p>
      <p>gmail: dhara.sharma.bdes@atlasskilltech.university.in</p>
    </div>

    <hr class="footer-line">
    <p class="copyright">Copyright &copy; 2026 Dhara</p>
    <hr class="footer-line">
  </footer>

</body>
</html>
