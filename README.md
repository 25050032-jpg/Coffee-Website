# Coffee-Website

BrewHaven is a coffee shop web project combining a front-end landing page with PHP and MySQL user registration and sign-in[cite: 7, 8, 10].

## What It Does
- Displays a landing page (`index.html`) with a hero section, product cards, and footer links, plus smooth scrolling and card hover interactions in `script.js`[cite: 8, 13].
- Handles account registration and login in `login-register.php` using `password_hash`, `password_verify`, `mysqli` prepared statements, and session state[cite: 10].
- Styles the main site in `style.css` and a split-screen login/registration view in `login.css` with form switching in `login-script.js`[cite: 9, 11, 14].
- Note: Several links (`Order Online`, `Locations`, `Visit Our Cafe`) and the contact form section in `index.html` are not yet wired up[cite: 8].

## Tech Stack
- HTML5, CSS3, JavaScript[cite: 8, 13, 14]
- PHP (`mysqli`, sessions, `password_hash` / `password_verify`)[cite: 7, 10]
- MySQL (`user_db` database, `users` table)[cite: 7, 10]

## Running Locally
1. Install a local PHP and MySQL stack (such as XAMPP) and place the project folder inside your web root (for example, `htdocs/Coffee-Website`).
2. Start Apache and MySQL, then create the `user_db` database and a `users` table with `name`, `email`, and `password` columns[cite: 7, 10].
3. Check `config.php` (`localhost`, `root`, empty password, `user_db`) matches your local MySQL setup[cite: 7].
4. Open `http://localhost/Coffee-Website/index.html` (or `login.php`) in your browser[cite: 8, 10].
