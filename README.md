# Hotel Management System

A **hotel management** web application written in plain PHP with MySQL. Visitors can sign up and log in, while admins manage rooms, employees, visitors, and reservations from a dedicated admin area.

## Features

### Visitors / members

- Sign up and log in (`signup.php`, `login.php`).
- Member area (`member/member.php`).

### Admin (`admin/`)

- Admin home/dashboard (`adminhome.php`).
- Manage **rooms**: add and modify rooms (`add_rooms.php`, `modify_rooms.php`).
- Manage **reservations**: add and list reservations (`add_resrvation.php`, `resrvation.php`).
- Manage **employees** and **visitors** (`add_employee.php`, `add_visitor.php`).

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Plain PHP (page-based) |
| Database | MySQL — schema in `hotel.sql`, connection in `connection.php` |
| Frontend | HTML, CSS, Bootstrap-style templates |

## Project structure

```
admin/       Admin pages: rooms, reservations, employees, visitors
member/      Member area
index.php    Landing page
login.php    Login page
signup.php   Registration page
connection.php  Database connection
hotel.sql    Database schema/dump
img/         Images and assets
```

## Getting started

### Requirements

- PHP with a web server (Apache/XAMPP/WAMP) or PHP's built-in server
- MySQL

### Installation

```bash
git clone https://github.com/mohamedelfert/HOTEL.git
cd HOTEL
```

1. Create a MySQL database and import `hotel.sql`.
2. Update the database credentials in `connection.php`.
3. Serve the project folder with your web server, or run:

```bash
php -S localhost:8000
```

Then open `http://localhost:8000` for the site and log in as an admin to manage rooms and reservations.
