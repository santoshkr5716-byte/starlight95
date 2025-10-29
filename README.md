<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>My Smart Education Site</title>
  <style>
    /* ---------- Global Styles ---------- */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Poppins', sans-serif;
    }

    body {
      background: linear-gradient(135deg, #6a11cb 0%, #2575fc 100%);
      color: #fff;
      min-height: 100vh;
    }

    /* ---------- Navbar ---------- */
    nav {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 15px 50px;
      background: rgba(0, 0, 0, 0.3);
      backdrop-filter: blur(6px);
      position: sticky;
      top: 0;
    }

    nav .logo {
      font-size: 1.6em;
      font-weight: bold;
      letter-spacing: 1px;
    }

    nav ul {
      display: flex;
      list-style: none;
    }

    nav ul li {
      margin: 0 20px;
    }

    nav ul li a {
      color: #fff;
      text-decoration: none;
      font-weight: 500;
      transition: 0.3s;
    }

    nav ul li a:hover {
      color: #00f5d4;
      border-bottom: 2px solid #00f5d4;
      padding-bottom: 3px;
    }

    /* ---------- Sections ---------- */
    section {
      padding: 100px 10%;
      text-align: center;
    }

    section h1 {
      font-size: 2.5em;
      margin-bottom: 20px;
    }

    section p {
      font-size: 1.1em;
      line-height: 1.6;
      max-width: 700px;
      margin: 0 auto;
    }

    /* ---------- Contact Form ---------- */
    form {
      margin-top: 30px;
      display: flex;
      flex-direction: column;
      align-items: center;
    }

    input, textarea {
      width: 60%;
      padding: 10px;
      margin: 10px 0;
      border-radius: 8px;
      border: none;
      outline: none;
    }

    button {
      padding: 10px 25px;
      border: none;
      color: #000;
      font-weight: bold;
      border-radius: 6px;
      cursor: pointer;
      transition: 0.3s;
    }

    button:hover {
      background-color: #fff;
      color: #2575fc;
    }

    /* ---------- Responsive ---------- */
    @media (max-width: 768px) {
      nav {
        flex-direction: column;
      }

      nav ul {
        flex-direction: column;
      }

      nav ul li {
        margin: 10px 0;
      }

      input, textarea {
        width: 90%;
      }
    }
  </style>
</head>
<body>

  <nav>
    <div class="logo">lota farm</div>
    <ul>
      <li><a href="#home">Home</a></li>
      <li><a href="#admin">Admin Detail</a></li>
      <li><a href="#contact">Contact Us</a></li>
      <li><a href="#course">Course</a></li>
    </ul>
  </nav>

  <!-- Home Section -->
  <section id="home">
    <h1>Welcome to lota form</h1>
    <p>Education is the key to unlocking your potential. Learn, grow, and achieve your dreams with us!</p>
  </section>

  <!-- Admin Detail Section -->
  <section id="admin">
    <h1>Admin Detail</h1>
    <p><strong>Name:</strong> shubham ashok</p>
    <p><strong>Designation:</strong> Founder & Director</p>
    <p><strong>Email:</strong> lota@gmail.com</p>
  </section>

  <!-- Course Section -->
  <section id="course">
    <h1>Our Courses</h1>
    <p>We offer top-notch courses in Web Development, Data Science, AI, and more to help you succeed in your career.</p>
  </section>

  <!-- Contact Section -->
  <section id="contact">
    <h1>Contact Us</h1>
    <form>
      <input type="text" placeholder="Your Name" required />
      <input type="email" placeholder="Your Email" required />
      <textarea rows="4" placeholder="Your Message"></textarea>
      <button type="submit">Send Message</button>
    </form>
  </section>

</body>
</html>

