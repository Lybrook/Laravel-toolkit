# QuickstartLybrook (Laravel)

A comprehensive demonstration project showcasing how to run a simple "Hello from Lybrook!" endpoint using Laravel, including setup, routing, and execution via `php artisan`.

## 📋 Description

This project illustrates the basics of Laravel routing by exposing a `/hello` endpoint that returns a greeting. It demonstrates how Laravel's routing works and how to quickly set up and run a Laravel application.

## 🚀 Features

- **Simple Route Example**: `/hello` endpoint returns "Hello from Lybrook!"
- **Laravel Routing**: Demonstrates route definition in `routes/web.php`
- **Inertia Integration**: Shows usage of Inertia for SPA rendering (see `/` and `/dashboard` routes)
- **Authentication Middleware**: Example of protected routes

## 🛠️ Technologies Used

- **PHP 8.0+**
- **Laravel**: PHP web application framework
- **Inertia.js**: SPA bridge for Laravel

## 📦 Installation

### Prerequisites

- PHP 8.0 or higher
- Composer

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd hello
   ```

2. **Install dependencies**
   ```bash
   composer install
   ```

3. **Set up environment variables**
   Copy `.env.example` to `.env` and configure your database and other settings:
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

4. **Run migrations (if needed)**
   ```bash
   php artisan migrate
   ```

## 📁 Project Structure

```
hello/
├── routes/
│   └── web.php         # Route definitions (see /hello route)
├── app/                # Controllers, Models, Middleware
├── public/             # Entry point (index.php)
├── resources/          # Views, JS, CSS
├── artisan             # CLI tool
├── composer.json       # PHP dependencies
└── ...
```

## 🎯 Usage

### Running the Laravel Server

Start the development server:
```bash
php artisan serve
```

Visit [http://localhost:8000/hello](http://localhost:8000/hello) in your browser. You should see:
```
Hello from Lybrook!
```

### How Laravel Routing Works

Routes are defined in `routes/web.php`. For example:
```php
Route::get('/hello', function () {
    return 'Hello from Lybrook!';
});
```
This registers a GET endpoint at `/hello` that returns a plain string. You can add more routes or controllers as needed.

### Other Example Routes
- `/` renders the SPA welcome page via Inertia
- `/dashboard` is protected by `auth` and `verified` middleware

## ⚙️ Configuration Options

- Edit `.env` for environment settings
- Customize routes in `routes/web.php`
- Add controllers in `app/Http/Controllers/`

## 🔧 Troubleshooting

### Common Issues

#### "Class 'Inertia\Inertia' not found"
**Solution**: Install Inertia via Composer and configure as per [Inertia docs](https://inertiajs.com/server-side-setup).

#### "404 Not Found"
**Solution**: Ensure the route exists in `routes/web.php` and the server is running.

#### "Database connection error"
**Solution**: Check your `.env` database settings and run migrations.

## 🤝 Contributing

We welcome contributions! Fork, branch, commit, and open a PR.

### Guidelines
- Follow PSR-12 style
- Add docblocks
- Update README.md for new features
- Test your changes

## 📝 License

This project is licensed under the MIT License.

## 🙏 Acknowledgments

- [Laravel](https://laravel.com/) for the framework
- [Inertia.js](https://inertiajs.com/) for SPA support
- The open-source community

## 📞 Support

- Check Laravel docs: https://laravel.com/docs
- Search issues or open a new one

---

**Happy coding!** 🎉