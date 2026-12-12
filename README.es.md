# Inventario (kcrm)

![PHP](https://img.shields.io/badge/PHP-~7.4.0-777BB4?logo=php&logoColor=white)
![CodeIgniter](https://img.shields.io/badge/CodeIgniter-3.1.2-EF4223?logo=codeigniter&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-10.4.x-003545?logo=mariadb&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.x-4479A1?logo=mysql&logoColor=white)

[English](README.md) | Español

> **Nota:** Este proyecto fue desarrollado como un reto técnico para una postulación laboral.

Inventario básico con PHP (CodeIgniter 3) y MySQL/MariaDB, con las acciones de:

- CRUD de productos (crear, listar, actualizar y eliminar productos con categoría, referencia, precio, peso y stock)
- Venta simple de un producto (registra la venta de una unidad, valida el stock disponible, descuenta el stock y actualiza la fecha de última venta)


## Requisitos

### Base de datos

- MariaDB 10.4.x o MySQL 8.x
- Base de datos creada con collation `utf8mb4_general_ci` (nombre por defecto: `kcrm`)

### Aplicación

- PHP 7.4.x (`~7.4.0`) con las extensiones `ext-json` y `ext-mbstring` habilitadas
- CodeIgniter 3.1.2 (incluido en `system/`)
- Apache con `mod_rewrite` habilitado (`.htaccess` incluido)
- Composer

## Instalación

### 1. Clonar el repositorio

```bash
git clone https://github.com/gmllasacas/kcrm.git
cd kcrm
```

### 2. Importar la base de datos

Cree una base de datos llamada `kcrm` con collation `utf8mb4_general_ci` e importe el script ubicado en `scripts/kcrm.sql`.

### 3. Configurar la conexión a la base de datos

La aplicación usa el entorno `development` por defecto en `index.php`. Modifique las credenciales de conexión en `application/config/development/database.php`:

```php
$db['default']['hostname'] = 'localhost';
$db['default']['username'] = 'su_usuario';
$db['default']['password'] = 'su_contraseña';
$db['default']['database'] = 'kcrm';
```

### 4. Instalar dependencias

Genere el autoloader de Composer (`vendor/autoload.php` es requerido por `application/config/development/config.php`):

```bash
composer install
```

## Uso

Ingrese a la URL del proyecto en su navegador (por ejemplo, `http://localhost/kcrm/` o `https://localhost/kcrm/` según la configuración de su servidor local). La ruta por defecto carga `proceso/productos`.
