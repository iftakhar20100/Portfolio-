# Portfolio-
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>My Portfolio</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, sans-serif;
    }
    body {
      background: #f4f4f4;
      color: #333;
      line-height: 1.6;
    }
    header {
      background: #222;
      color: #fff;
      padding: 20px 0;
      text-align: center;
    }
    header h1 {
      font-size: 2.5rem;
    }
    header p {
      font-size: 1.2rem;
      color: #aaa;
    }
    nav {
      display: flex;
      justify-content: center;
      background: #444;
    }
    nav a {
      color: #fff;
      padding: 15px;
      text-decoration: none;
      transition: background 0.3s;
    }
    nav a:hover {
      background: #666;
    }
    section {
      max-width: 1000px;
      margin: 20px auto;
      padding: 20px;
      background: #fff;
      border-radius: 8px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    }
    section h2 {
      margin-bottom: 15px;
      color: #222;
    }
    .skills span {
      display: inline-block;
      margin: 5px;
      padding: 8px 12px;
      background: #eee;
      border-radius: 5px;
    }
    footer {
      text-align: center;
      padding: 20px;
      background: #222;
      color: #fff;
      margin-top: 20px;
    }
  </style>
</head>
<body>
  <header>
    <h1>Your Name</h1>
    <p>Job Title (e.g., Web Developer | Designer)</p>
  </header>
  
  <nav>
    <a href="#about">About</a>
    <a href="#skills">Skills</a>
    <a href="#projects">Projects</a>
    <a href="#contact">Contact</a>
  </nav>

  <section id="about">
    <h2>About Me</h2>
    <p>This is a short introduction about yourself. Write about your passion, career goals, or what makes you unique.</p>
  </section>

  <section id="skills">
    <h2>Skills</h2>
    <div class="skills">
      <span>HTML</span>
      <span>CSS</span>
      <span>JavaScript</span>
      <span>Logo Design</span>
      <span>Photo Editing</span>
    </div>
  </section>

  <section id="projects">
    <h2>Projects</h2>
    <p>Showcase some of your work here. Add project titles, descriptions, and links.</p>
  </section>

  <section id="contact">
    <h2>Contact</h2>
    <p>Email: yourname@example.com</p>
    <p>LinkedIn: linkedin.com/in/yourprofile</p>
    <p>GitHub: github.com/yourprofile</p>
  </section>

  <footer>
    <p>© 2025 Iftakhar ali. All Rights Reserved.</p>
  </footer>
</body>
</html>