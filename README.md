# 🛒 E-Commerce Website — PHP (Project 2)

A PHP-based e-commerce web application with user authentication, product browsing, a session-based shopping cart, full product CRUD management, and a contact form. Built with PHP, MySQL, and Bootstrap 5.

> This is a revised and reorganised version of the earlier web technology assignment, with all files placed directly in the project root rather than a subdirectory.

---

## 📁 Project Structure

```
project2/
├── index.php               # Landing page (login / sign-up entry point)
├── indexpage.html          # Static HTML mockup — "ShopNow" student store concept
├── login.php               # User login with bcrypt password verification
├── signup.php              # User registration with bcrypt password hashing
├── logout.php              # Session destroy and redirect to login
├── products.php            # Product listing with CRUD controls (auth-protected)
├── shop.php                # Customer-facing product browser (auth-protected)
├── cart.php                # Session-based shopping cart
├── add_product.php         # Add a new product with image upload
├── edit_product.php        # Edit an existing product
├── delete_product.php      # Delete a product by ID
├── create_product.php      # Alternate static product creation form
├── contact.php             # Contact form page
├── submit_contact.php      # Contact form submission confirmation
├── styles.css              # CSS file (currently empty)
├── ecommcer.webp           # Background image used across all pages
├── e-commerce_db.sql       # MySQL database dump
└── assets/
    ├── download.jpg        # Sample product image
    └── download (1).jpg    # Sample product image
```

---

## ✨ Features

- **User Authentication** — Register and log in with bcrypt-hashed passwords (`PASSWORD_BCRYPT`)
- **Session Protection** — All product, shop, and cart pages redirect unauthenticated users to login
- **Product Listing** — View all products with name, description, price, and image
- **Shopping Cart** — Session-based cart; add items and view a deduplicated cart summary
- **Product Management (CRUD)** — Add, edit, and delete products with local image upload to `assets/`
- **Contact Page** — Contact form with a styled submission confirmation page
- **Responsive UI** — Bootstrap 5.3 via CDN across all pages
- **Consistent Theming** — Semi-transparent dark overlay on a shared background image (`ecommcer.webp`)

---

## 🗄️ Database Schema

Database name: `e-commerce_db`

**`users` table**

| Column   | Type         | Notes          |
|----------|--------------|----------------|
| id       | INT (PK, AI) |                |
| username | VARCHAR(50)  |                |
| email    | VARCHAR(100) | Unique         |
| password | VARCHAR(255) | bcrypt hashed  |

**`products` table**

| Column      | Type          | Notes                      |
|-------------|---------------|----------------------------|
| id          | INT (PK, AI)  |                            |
| name        | VARCHAR(100)  |                            |
| description | TEXT          |                            |
| price       | DECIMAL(10,2) |                            |
| image       | MEDIUMBLOB    | Stores image filename/data |
| created_at  | TIMESTAMP     | Auto set on insert         |

---

## 🚀 Getting Started

### Prerequisites

- [XAMPP](https://www.apachefriends.org/) or any local PHP/MySQL stack (tested on PHP 8.2 / MariaDB 10.4)
- A modern web browser

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/vighs08/project2.git
   ```

2. **Copy to your web server root**
   ```bash
   # XAMPP on Windows
   cp -r project2 C:/xampp/htdocs/project2

   # XAMPP on Linux/macOS
   cp -r project2 /opt/lampp/htdocs/project2
   ```

3. **Import the database**
   - Start Apache and MySQL in the XAMPP Control Panel
   - Open [phpMyAdmin](http://localhost/phpmyadmin)
   - Create a database named `e-commerce_db`
   - Click **Import** and upload `e-commerce_db.sql`

4. **Configure the database connection**

   Each PHP file connects with these hardcoded defaults:
   ```php
   $conn = new mysqli('localhost', 'root', '', 'e-commerce_db');
   ```
   Update host, username, and password if your MySQL setup differs.

5. **Create the assets folder** (if it doesn't exist)
   ```bash
   mkdir project2/assets
   ```

6. **Open in browser**
   ```
   http://localhost/project2/index.php
   ```

---

## 🧭 Page Flow

```
index.php  →  login.php / signup.php
                      ↓
               products.php  (product list + CRUD)
               ┌──────┤
               ↓      ↓
           shop.php  add_product.php
               ↓     edit_product.php
           cart.php  delete_product.php

index.php  →  contact.php  →  submit_contact.php
```

---

## 🛠️ Tech Stack

| Layer      | Technology                 |
|------------|----------------------------|
| Backend    | PHP 8.2                    |
| Database   | MySQL / MariaDB 10.4       |
| Frontend   | HTML5, Bootstrap 5.3 (CDN) |
| Dev Server | XAMPP (Apache + MySQL)     |

---

## ⚠️ Known Limitations

This project is built for learning purposes. The following issues should be fixed before any production use:

- **SQL Injection** — User inputs are embedded directly into SQL strings without prepared statements (e.g., `login.php`, `edit_product.php`). Use `mysqli_prepare()` with bound parameters throughout.
- **No CSRF Protection** — Forms have no cross-site request forgery tokens.
- **Hardcoded DB Credentials** — Connection details are repeated in every file; consider a shared `config.php`.
- **No Server-side Input Validation** — Form fields are not validated or sanitised on the server.
- **Session-only Cart** — Cart contents are lost when the session ends; there is no persistent cart storage.
- **Empty `styles.css`** — The stylesheet is present but contains no rules.

---

## 📄 License

No license specified. Created for educational purposes.
