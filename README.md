<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Cyber Security Portfolio</title>
  <style>
    /* Basic Reset */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background: #121212;
      color: #e0e0e0;
      line-height: 1.6;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    header {
      background: #1f1f1f;
      padding: 20px;
      text-align: center;
      border-bottom: 2px solid #00ff90;
    }

    header h1 {
      color: #00ff90;
    }

    nav {
      margin-top: 10px;
    }

    nav a {
      color: #00ff90;
      margin: 0 15px;
      text-decoration: none;
      font-weight: 600;
      transition: color 0.3s ease;
    }

    nav a:hover {
      color: #33ffaa;
    }

    main {
      flex-grow: 1;
      padding: 20px;
      max-width: 900px;
      margin: 0 auto;
    }

    section {
      margin: 40px 0;
    }

    h2 {
      color: #00ff90;
      margin-bottom: 15px;
      border-bottom: 2px solid #00ff90;
      display: inline-block;
      padding-bottom: 5px;
    }

    /* Skills */
    #skills ul {
      display: flex;
      flex-wrap: wrap;
      list-style: none;
      gap: 15px;
    }

    #skills li {
      background: #222;
      padding: 15px 20px;
      border-radius: 5px;
      flex: 1 1 120px;
      text-align: center;
      box-shadow: 0 0 5px #00ff90aa;
      font-weight: 600;
    }

    /* Projects */
    #projects .project {
      background: #222;
      padding: 20px;
      margin-bottom: 20px;
      border-radius: 8px;
      box-shadow: 0 0 10px #00ff90aa;
      cursor: pointer;
      transition: background 0.3s ease;
    }

    #projects .project:hover {
      background: #333;
    }

    #projects .project h3 {
      margin-bottom: 10px;
      color: #00ff90;
    }

    #projects .project p {
      display: none;
      margin-top: 10px;
      color: #a0ffaa;
    }

    /* Contact Form */
    form {
      background: #1f1f1f;
      padding: 20px;
      border-radius: 8px;
      box-shadow: 0 0 10px #00ff90aa;
      max-width: 500px;
    }

    form label {
      display: block;
      margin-bottom: 5px;
      font-weight: 600;
      color: #00ff90;
    }

    form input,
    form textarea {
      width: 100%;
      padding: 10px;
      margin-bottom: 15px;
      border-radius: 5px;
      border: none;
      background: #333;
      color: #e0e0e0;
      font-family: inherit;
      font-size: 1rem;
    }

    form button {
      background: #00ff90;
      border: none;
      padding: 12px 25px;
      font-weight: 700;
      color: #121212;
      cursor: pointer;
      border-radius: 5px;
      transition: background 0.3s ease;
    }

    form button:hover {
      background: #33ffaa;
    }

    footer {
      background: #1f1f1f;
      text-align: center;
      padding: 15px;
      border-top: 2px solid #00ff90;
    }
  </style>
</head>
<body>
  <header>
    <h1>Cyber Security Portfolio</h1>
    <nav>
      <a href="#about">About Me</a>
      <a href="#skills">Skills</a>
      <a href="#projects">Projects</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>
  <main>
    <section id="about">
      <h2>About Me</h2>
      <p>Passionate Cyber Security enthusiast dedicated to protecting systems and networks. Skilled in vulnerability assessment, penetration testing, and network defense. Constantly learning the latest security technologies to stay ahead of threats.</p>
    </section>

    <section id="skills">
      <h2>Skills</h2>
      <ul>
        <li>Network Security</li>
        <li>Penetration Testing</li>
        <li>Ethical Hacking</li>
        <li>Cryptography</li>
        <li>Python Scripting</li>
        <li>Wireshark & Nmap</li>
        <li>Firewall & IDS/IPS</li>
      </ul>
    </section>

    <section id="projects">
      <h2>Projects</h2>
      <div class="project" onclick="toggleDetails(this)">
        <h3>Vulnerability Scanner</h3>
        <p>An app designed to scan networks for common vulnerabilities using Python and integrate reporting features for easy mitigation.</p>
      </div>
      <div class="project" onclick="toggleDetails(this)">
        <h3>Phishing Awareness Website</h3>
        <p>A website educating users about phishing attacks using interactive examples and real-time simulations.</p>
      </div>
      <div class="project" onclick="toggleDetails(this)">
        <h3>Encrypted Chat App</h3>
        <p>A secure chat application implementing end-to-end encryption protocols to ensure private communications.</p>
      </div>
    </section>

    <section id="contact">
      <h2>Contact Me</h2>
      <form id="contactForm" onsubmit="submitForm(event)">
        <label for="name">Name</label>
        <input type="text" id="name" name="name" placeholder="Your name" required />

        <label for="email">Email</label>
        <input type="email" id="email" name="email" placeholder="you@example.com" required />

        <label for="message">Message</label>
        <textarea id="message" name="message" rows="5" placeholder="Write your message here..." required></textarea>

        <button type="submit">Send</button>
      </form>
      <p id="formMessage" style="margin-top: 10px; color: #00ff90;"></p>
    </section>
  </main>
  <footer>
    &copy; 2025 Cyber Security Portfolio
  </footer>
  <script>
    function toggleDetails(projectDiv) {
      const p = projectDiv.querySelector('p');
      if (p.style.display === 'block') {
        p.style.display = 'none';
      } else {
        p.style.display = 'block';
      }
    }

    function submitForm(event) {
      event.preventDefault();
      const formMessage = document.getElementById('formMessage');

      // Here, you can add real form submission logic like sending email or storing data
      formMessage.textContent = 'Thank you for your message! I will get back to you soon.';
      event.target.reset();
    }
  </script>
</body>
</html>
