<p align="center"><a href="https://laravel.com" target="_blank"><img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="400" alt="Laravel Logo"></a></p>

<p align="center">
<a href="https://github.com/laravel/framework/actions"><img src="https://github.com/laravel/framework/workflows/tests/badge.svg" alt="Build Status"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/dt/laravel/framework" alt="Total Downloads"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/v/laravel/framework" alt="Latest Stable Version"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/l/laravel/framework" alt="License"></a>
</p>

## About Laravel

Laravel is a web application framework with expressive, elegant syntax. We believe development must be an enjoyable and creative experience to be truly fulfilling. Laravel takes the pain out of development by easing common tasks used in many web projects, such as:

- [Simple, fast routing engine](https://laravel.com/docs/routing).
- [Powerful dependency injection container](https://laravel.com/docs/container).
- Multiple back-ends for [session](https://laravel.com/docs/session) and [cache](https://laravel.com/docs/cache) storage.
- Expressive, intuitive [database ORM](https://laravel.com/docs/eloquent).
- Database agnostic [schema migrations](https://laravel.com/docs/migrations).
- [Robust background job processing](https://laravel.com/docs/queues).
- [Real-time event broadcasting](https://laravel.com/docs/broadcasting).

Laravel is accessible, powerful, and provides tools required for large, robust applications.

## Learning Laravel

Laravel has the most extensive and thorough [documentation](https://laravel.com/docs) and video tutorial library of all modern web application frameworks, making it a breeze to get started with the framework.

In addition, [Laracasts](https://laracasts.com) contains thousands of video tutorials on a range of topics including Laravel, modern PHP, unit testing, and JavaScript. Boost your skills by digging into our comprehensive video library.

You can also watch bite-sized lessons with real-world projects on [Laravel Learn](https://laravel.com/learn), where you will be guided through building a Laravel application from scratch while learning PHP fundamentals.

## Agentic Development

Laravel's predictable structure and conventions make it ideal for AI coding agents like Claude Code, Cursor, and GitHub Copilot. Install [Laravel Boost](https://laravel.com/docs/ai) to supercharge your AI workflow:

```bash
composer require laravel/boost --dev

php artisan boost:install
```

Boost provides your agent 15+ tools and skills that help agents build Laravel applications while following best practices.

## Contributing

Thank you for considering contributing to the Laravel framework! The contribution guide can be found in the [Laravel documentation](https://laravel.com/docs/contributions).

## Code of Conduct

In order to ensure that the Laravel community is welcoming to all, please review and abide by the [Code of Conduct](https://laravel.com/docs/contributions#code-of-conduct).

## Security Vulnerabilities

If you discover a security vulnerability within Laravel, please send an e-mail to Taylor Otwell via [taylor@laravel.com](mailto:taylor@laravel.com). All security vulnerabilities will be promptly addressed.

## License

The Laravel framework is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).


Perfecto Anthony 👌 ya con tu nombre y la guía que subiste, te voy a dejar el **README listo para copiar y pegar** (nivel alto, como le gusta a la profe 🔥).

Solo debes cambiar 2–3 cositas y ya lo subes a GitHub.

---

# 📄 README.md COMPLETO (USA ESTE)

````markdown
# 📌 Laboratorio #2 - Implementación de Login en Laravel

## 🧑‍💻 Información del Estudiante
- Nombre: Anthony Castillo
- Correo: castilloanthony5215@gmail.com
- Curso: Desarrollo Web VII
- Instructor: Ing. Irina Fong
- Fecha de ejecución: 15/04/2025

---

## 📖 Introducción

El presente laboratorio tuvo como objetivo implementar un sistema de autenticación (login y registro) utilizando el framework Laravel. Además, se buscó comprender la arquitectura Modelo-Vista-Controlador (MVC), la cual permite organizar el código de manera estructurada, separando responsabilidades y facilitando el mantenimiento del sistema.

Laravel es un framework moderno basado en PHP que facilita el desarrollo de aplicaciones web mediante herramientas integradas y una estructura clara.

---

## 🧩 Arquitectura MVC en Laravel

- **Modelo (Model):**
  Representa la lógica de negocio y la interacción con la base de datos. Se encuentra en la carpeta `app/Models`.

- **Vista (View):**
  Se encarga de la interfaz de usuario. Se ubica en `resources/views`.

- **Controlador (Controller):**
  Gestiona la lógica entre el modelo y la vista. Se encuentra en `app/Http/Controllers`.

- **Rutas (Routes):**
  Definen las URL del sistema y su comportamiento. Archivo: `routes/web.php`.

---

## ⚙️ Requisitos Previos

- PHP 8.0 o superior
- Composer
- Laravel
- XAMPP / Laragon
- MySQL
- Visual Studio Code
- Node.js y NPM

---

## 🛠️ Instalación y Configuración del Proyecto

```bash
composer install
cp .env.example .env
php artisan key:generate
````

### 🔧 Configuración del archivo `.env`

```env
DB_DATABASE=nombre_base_datos
DB_USERNAME=root
DB_PASSWORD=
```

---

## 🔐 Implementación del Login

Para la autenticación se utilizó:

### Laravel UI

```bash
composer require laravel/ui
php artisan ui bootstrap --auth
npm install
npm run dev
php artisan migrate
```

Este proceso generó automáticamente:

* Login
* Registro
* Recuperación de contraseña

---

## 🗄️ Base de Datos

Se utilizó MySQL como sistema gestor de base de datos.

### Comandos utilizados:

```bash
php artisan migrate
```

Las migraciones permiten crear las tablas necesarias como:

* users
* password_resets
* migrations

---

## 📸 Resultado

<img width="1284" height="602" alt="image" src="https://github.com/user-attachments/assets/faa912b8-0010-4a61-9b63-be1f1d53f71e" />


---

## ⚠️ Dificultades y Soluciones

| Problema                             | Solución                           |
| ------------------------------------ | ---------------------------------- |
| Error de conexión a la base de datos | Verifiqué credenciales en `.env`   |
| Error de APP_KEY                     | Ejecuté `php artisan key:generate` |
| Cambios no se reflejaban             | Ejecuté `php artisan config:clear` |
| Error en dependencias                | Ejecuté `composer install`         |

---

## 🧾 Backup de Base de Datos

Se realizó un respaldo de la base de datos utilizando phpMyAdmin, exportando el archivo en formato `.sql`, el cual se incluye en el repositorio.

---

## 📚 Referencias

* [https://laravel.com/docs](https://laravel.com/docs)
* [https://www.youtube.com/](https://www.youtube.com/)
* Guía del laboratorio proporcionada por la instructora

---

## 📝 Conclusión

Este laboratorio permitió comprender la estructura básica de Laravel y la implementación del sistema de autenticación. Además, se reforzó el uso del patrón MVC y la configuración de un entorno de desarrollo completo.

---

## 📌 Footer

Este laboratorio ha sido desarrollado por el estudiante de la Universidad Tecnológica de Panamá:

Nombre: Anthony Castillo
Correo: castilloanthony5215@gmail.com
Curso: Desarrollo Web VII
Instructor del Laboratorio: Irina Fong

````

---



