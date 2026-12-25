# Friendz Chat Forum

A simple PHP and MySQL chat forum.

## Features

- Registration with profile picture
- Login and group chat
- Search for users

## Built with

- PHP
- MySQL (MySQLi)

## Getting started

1. Install [XAMPP](https://www.apachefriends.org/) or another PHP and MySQL server.
2. Clone the repository into your web root (`htdocs` in XAMPP):

   ```bash
   git clone https://github.com/code-preacher/chat.git
   ```
3. Create a MySQL database named `chat` and import `friendz.sql` (for example in phpMyAdmin).
4. Set your database host, user and password in `connect.php`.
5. Start Apache and MySQL, then open `http://localhost/chat/`.

## Database tables

`login`, `reg`, `chat`
