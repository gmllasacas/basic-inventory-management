# Inventory Management (kcrm)

![PHP](https://img.shields.io/badge/PHP-~7.4.0-777BB4?logo=php&logoColor=white)
![CodeIgniter](https://img.shields.io/badge/CodeIgniter-3.1.2-EF4223?logo=codeigniter&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-10.4.x-003545?logo=mariadb&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.x-4479A1?logo=mysql&logoColor=white)

English | [Español](README.es.md)

> **Note:** This project was created as a technical challenge for a job application.

Basic inventory system built with PHP (CodeIgniter 3) and MySQL/MariaDB, supporting:

- Product CRUD (create, list, update, and delete products with category, reference, price, weight, and stock)
- Simple product sale (registers a single-unit sale, validates available stock, decrements stock, and updates the last sale timestamp)

## Requirements

### Database

- MariaDB 10.4.x or MySQL 8.x
- A database created with `utf8mb4_general_ci` collation (default database name: `kcrm`)

### Application

- PHP 7.4.x (`~7.4.0`) with `ext-json` and `ext-mbstring` extensions enabled
- CodeIgniter 3.1.2 (included in `system/`)
- Apache with `mod_rewrite` enabled (`.htaccess` included)
- Composer

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/gmllasacas/kcrm.git
cd kcrm
```

### 2. Import the database

Create a database named `kcrm` with `utf8mb4_general_ci` collation and import the SQL script located at `scripts/kcrm.sql`.

### 3. Configure the database connection

The application defaults to the `development` environment in `index.php`. Update the database credentials in `application/config/development/database.php`:

```php
$db['default']['hostname'] = 'localhost';
$db['default']['username'] = 'your_username';
$db['default']['password'] = 'your_password';
$db['default']['database'] = 'kcrm';
```

### 4. Install dependencies

Generate the Composer autoloader (`vendor/autoload.php` is required by `application/config/development/config.php`):

```bash
composer install
```

## Usage

Open the project URL in your browser (for example, `http://localhost/kcrm/` or `https://localhost/kcrm/` depending on your local server setup). The default route loads `proceso/productos`.
