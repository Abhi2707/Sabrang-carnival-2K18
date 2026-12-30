# Sabrang 2018 Website

Website for Sabrang 2018, the techno-management-cultural fest at JK Lakshmipat University.

## Features

- Event listings and schedule
- Registration for solo and team events, with accommodation requests
- Contact and inquiry pages
- Password-protected pages for viewing registrations

## Tech stack

HTML, CSS, JavaScript, PHP, MySQL and PHPMailer

## Getting started

To view the static pages, open `index.html` in a browser.

Registration and the other PHP pages need more setup:

1. Install [XAMPP](https://www.apachefriends.org/) or another PHP and MySQL server.
2. Copy this folder into the web root.
3. Create a MySQL database. `register.php` writes to the `register`, `register_team` and `accommodation` tables. The repository has no SQL file, so use the queries in the code to create them.
4. Replace the database settings in the PHP files with your own.

## Project structure

| Path | Contents |
|---|---|
| `index.html`, `events.html`, `contact.html` | Main pages |
| `register.html`, `register.php` | Registration form and handler |
| `schedule.php` | Schedule |
| `xssr-sql-view/` | Pages for viewing registrations |
| `Rules and regulations/` | Rules for each event |
| `phpmailer/` | Email library |

## Status

This site was built for the 2018 event and is kept as an archive.
