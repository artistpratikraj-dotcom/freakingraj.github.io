# freakingraj.github.io
my-blog/
│── index.html        (Homepage + login form)
│── blog.html         (Blog posts page)
│── style.css         (Styling)
│── script.js         (Login logic + interactivity)
   
index.html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Blog</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <h1>Welcome to My Blog</h1>
    <nav>
      <a href="index.html">Logout</a>
    </nav>
  </header>

  <main>
    <article>
      <h2>First Blog Post</h2>
      <p>This is my first blog post! Excited to start this journey 🚀</p>
    </article>

    <article>
      <h2>Another Post</h2>
      <p>Here’s another blog entry. More content will come soon!</p>
    </article>
  </main>
</body>
</html>

blog.html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Blog</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <h1>Welcome to My Blog</h1>
    <nav>
      <a href="index.html">Logout</a>
    </nav>
  </header>

  <main>
    <article>
      <h2>First Blog Post</h2>
      <p>This is my first blog post! Excited to start this journey 🚀</p>
    </article>

    <article>
      <h2>Another Post</h2>
      <p>Here’s another blog entry. More content will come soon!</p>
    </article>
  </main>
</body>
</html>


style.css

body {
  font-family: Arial, sans-serif;
  margin: 0;
  background: #f9f9f9;
  color: #333;
}

header {
  background: #222;
  color: #fff;
  padding: 1rem;
  text-align: center;
}

nav a {
  color: #fff;
  margin-left: 1rem;
  text-decoration: none;
}

.login-box {
  max-width: 300px;
  margin: 50px auto;
  padding: 2rem;
  background: #fff;
  border-radius: 8px;
  box-shadow: 0 4px 6px rgba(0,0,0,0.1);
}

.login-box input {
  width: 100%;
  padding: 0.8rem;
  margin: 0.5rem 0;
  border: 1px solid #ccc;
  border-radius: 4px;
}

.login-box button {
  width: 100%;
  padding: 0.8rem;
  background: #222;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

.login-box button:hover {
  background: #444;
}

script.js

document.getElementById("loginForm").addEventListener("submit", function(e) {
  e.preventDefault();

  const username = document.getElementById("username").value;
  const password = document.getElementById("password").value;

  // Mock login system (change values as you like)
  if (username === "admin" && password === "1234") {
    window.location.href = "blog.html"; // redirect to blog page
  } else {
    document.getElementById("loginMessage").textContent = "Invalid login. Try again!";
    document.getElementById("loginMessage").style.color = "red";
  }
});
