# JubiLux

An event website in PHP and MySQL. Hosts publish events, and attendees find them and sign up.

## What it does

- Separate accounts for hosts and attendees.
- Hosts add events with a picture.
- Attendees browse, search and register for events.
- Each user has a profile page.

## Stack

PHP, MySQL, and plain HTML, CSS and JavaScript.

## Run it

You need PHP and MySQL, for example through XAMPP.

1. Put the project in your web server's folder (`htdocs` in XAMPP).
2. Create a database called `server` and import `db/server.sql`.
3. Open `http://localhost/JubiLux/`.

The code connects to MySQL on `localhost` as `root`. If yours is different, change it in `db_connection.php` and in the pages that open their own connection.

## Status

A learning project, not ready for public use. `profile.php` sends signed-out visitors to `login.php`, which doesn't exist; the sign-in page is `signin.php`.
