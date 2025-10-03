# portofolio2[index.html](https://github.com/user-attachments/files/22676466/index.html)
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My portofolio</title>
  <style>
    * {margin:0;padding:0;box-sizing:border-box;font-family:"Poppins",sans-serif;}
    body{background:#0f172a;color:#f1f5f9;line-height:1.6;}
    a{text-decoration:none;color:inherit;}

    /* NAVBAR */
    nav{display:flex;justify-content:space-between;align-items:center;
      padding:1.2rem 5%;background:rgba(15,23,42,.9);position:sticky;top:0;z-index:1000;}
    nav h1{font-size:1.5rem;color:#38bdf8;}
    nav ul{display:flex;list-style:none;gap:1.5rem;}
    nav ul li a{font-weight:500;transition:.3s;}
    nav ul li a:hover{color:#38bdf8;}

    /* HERO */
    .hero{display:flex;flex-direction:column;align-items:center;justify-content:center;
      min-height:90vh;text-align:center;padding:2rem;}
    .hero img{width:160px;height:160px;border-radius:50%;border:3px solid #38bdf8;margin-bottom:1.5rem;}
    .hero h2{font-size:2rem;margin-bottom:.5rem;}
    .hero p{font-size:1.1rem;color:#94a3b8;}
    .hero .btn{margin-top:1.5rem;padding:.8rem 1.5rem;background:#38bdf8;color:#0f172a;
      border:none;border-radius:8px;font-weight:bold;cursor:pointer;transition:.3s;}
    .hero .btn:hover{background:#0ea5e9;}

    section{padding:4rem 10%;}
    section h2{text-align:center;margin-bottom:2rem;color:#38bdf8;font-size:2rem;}

    /* ABOUT */
    .about p{max-width:700px;margin:auto;text-align:center;color:#cbd5e1;}

    /* SKILLS */
    .skills .skill{margin-bottom:1.2rem;}
    .skills p{margin-bottom:.3rem;font-weight:500;}
    .bar{width:100%;height:10px;background:#1e293b;border-radius:5px;overflow:hidden;}
    .progress{height:100%;background:#38bdf8;width:0;transition:2s;}

    /* SERVICES */
    .services{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:1.5rem;}
    .service{background:#1e293b;padding:1.5rem;border-radius:12px;text-align:center;transition:.3s;}
    .service:hover{transform:translateY(-5px);box-shadow:0 8px 16px rgba(0,0,0,.3);}
    .service h3{color:#38bdf8;margin-bottom:.5rem;}

    /* PORTFOLIO */
    .projects{display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:1.5rem;}
    .card{background:#1e293b;padding:1.5rem;border-radius:12px;transition:.3s;}
    .card:hover{transform:translateY(-5px);box-shadow:0 8px 16px rgba(0,0,0,.3);}
    .card h3{margin-bottom:.5rem;color:#38bdf8;}
    .card p{color:#94a3b8;}

    /* TESTIMONIAL */
    .testimonials{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:1.5rem;}
    .testimonial{background:#1e293b;padding:1.5rem;border-radius:12px;}
    .testimonial p{font-style:italic;margin-bottom:.8rem;}
    .testimonial h4{color:#38bdf8;}

    /* CONTACT */
    .contact form{max-width:600px;margin:auto;display:flex;flex-direction:column;gap:1rem;}
    .contact input,.contact textarea{padding:.8rem;border-radius:8px;border:none;outline:none;
      background:#1e293b;color:#f1f5f9;}
    .contact button{padding:.8rem;border:none;border-radius:8px;background:#38bdf8;color:#0f172a;
      font-weight:bold;cursor:pointer;transition:.3s;}
    .contact button:hover{background:#0ea5e9;}

    /* FOOTER */
    footer{text-align:center;padding:1.5rem;background:#1e293b;margin-top:2rem;color:#94a3b8;}
  </style>
</head>
<body>
  <!-- NAVBAR -->
  <nav>
    <h1>MyPortofolio</h1>
    <ul>
      <li><a href="#about">About</a></li>
      <li><a href="#skills">Skills</a></li>
      <li><a href="#services">Services</a></li>
      <li><a href="#portfolio">Portfolio</a></li>
      <li><a href="#testimonials">Testimonials</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
  </nav>

  <!-- HERO -->
  <section class="hero">
    <img src="c:\Users\mukri\OneDrive\Pictures\New folder\IMG_20250220_201654_288.jpg" alt="Foto Profil">
    <h2>Hi, Saya Akbarrudin</h2>
    <p>Frontend Developer | UI/UX Enthusiast</p>
    <button class="btn">Download CV</button>
  </section>

  <!-- ABOUT -->
  <section id="about" class="about">
    <h2>About Me</h2>
    <p>Saya pengembang web fokus pada desain modern, interaktif, dan responsif. 
       Saya suka membuat website yang tidak hanya indah dilihat tetapi juga mudah digunakan.</p>
  </section>

  <!-- SKILLS -->
  <section id="skills" class="skills">
    <h2>Skills</h2>
    <div class="skill">
      <p>HTML & CSS</p>
      <div class="bar"><div class="progress" style="width:90%"></div></div>
    </div>
    <div class="skill">
      <p>JavaScript</p>
      <div class="bar"><div class="progress" style="width:80%"></div></div>
    </div>
    <div class="skill">
      <p>React</p>
      <div class="bar"><div class="progress" style="width:75%"></div></div>
    </div>
    <div class="skill">
      <p>UI/UX Design</p>
      <div class="bar"><div class="progress" style="width:70%"></div></div>
    </div>
  </section>

  <!-- SERVICES -->
  <section id="services">
    <h2>Services</h2>
    <div class="services">
      <div class="service">
        <h3>Web Development</h3>
        <p>Membangun website modern, cepat, dan responsif.</p>
      </div>
      <div class="service">
        <h3>UI/UX Design</h3>
        <p>Membuat desain interface menarik dan mudah digunakan.</p>
      </div>
      <div class="service">
        <h3>SEO Optimization</h3>
        <p>Meningkatkan performa dan visibilitas website di mesin pencari.</p>
      </div>
    </div>
  </section>

  <!-- PORTFOLIO -->
  <section id="portfolio" class="portfolio">
    <h2>Portfolio</h2>
    <div class="projects">
      <div class="card"><h3>Project 1</h3><p>Website e-commerce modern dengan UI minimalis.</p></div>
      <div class="card"><h3>Project 2</h3><p>Landing page startup dengan animasi interaktif.</p></div>
      <div class="card"><h3>Project 3</h3><p>Aplikasi dashboard dengan chart interaktif.</p></div>
      <div class="card"><h3>Project 4</h3><p>Blog pribadi dengan dark mode.</p></div>
    </div>
  </section>

  <!-- TESTIMONIALS -->
  <section id="testimonials">
    <h2>Testimonials</h2>
    <div class="testimonials">
      <div class="testimonial">
        <p>"Kerja Akbar sangat profesional dan cepat, hasilnya memuaskan!"</p>
        <h4>- Client A</h4>
      </div>
      <div class="testimonial">
        <p>"Website startup kami jadi lebih menarik dan modern."</p>
        <h4>- Client B</h4>
      </div>
      <div class="testimonial">
        <p>"Sangat komunikatif dan paham kebutuhan kami."</p>
        <h4>- Client C</h4>
      </div>
    </div>
  </section>

  <!-- CONTACT -->
  <section id="contact" class="contact">
    <h2>Kontak</h2>
    <form>
      <input type="text" placeholder="Nama" required>
      <input type="email" placeholder="Email" required>
      <textarea rows="5" placeholder="Pesan" required></textarea>
      <button type="submit">Kirim Pesan</button>
    </form>
  </section>

  <!-- FOOTER -->
  <footer>
    <p>© 2025 Akbarudin | All Rights Reserved</p>
  </footer>

  <script>
    // Animasi hero text
    const text = document.querySelector(".hero p");
    const messages = ["Frontend Developer | UI/UX Enthusiast","Web Designer | Creative Thinker","Tech Explorer"];
    let i=0;
    setInterval(()=>{text.textContent=messages[i];i=(i+1)%messages.length;},3000);

    // Progress bar animasi
    window.addEventListener("scroll",()=>{
      document.querySelectorAll(".progress").forEach(el=>{
        let value=el.style.width;
        el.style.width=value; // trigger
      });
    });
  </script>
</body>
</html>
