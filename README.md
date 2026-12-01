# PS Cafe Payment System (OdePlay)

A PHP + MySQL prototype for paying for seats in a PlayStation cafe online.

## Overview
The aim, as described in the original project notes (Turkish), was to move cafe payments online so that customers cannot leave without paying, leave debts behind, or require extra staff to collect money. Members log in, pick seats from a seating map, pay from a prepaid balance and receive a one-hour session timer.

![PSCafeEntegrasyonSistemi](https://i.hizliresim.com/s9run4k.jpg)
![PSCafeEntegrasyonSistemi](https://i.hizliresim.com/cx3ykbk.jpg)
![PSCafeEntegrasyonSistemi](https://i.hizliresim.com/2g1q27i.jpg)
![PSCafeEntegrasyonSistemi](https://i.hizliresim.com/ns9e628.jpg)
![PSCafeEntegrasyonSistemi](https://i.hizliresim.com/dipd9jy.jpg)

## Features
- Member registration, login and logout (`uyeler` table)
- Seating map built from the `koltuklar` table (VIP and normal seats, free/occupied colors)
- Seat selection, total calculation and payment from the member's balance
- Balance top-up form
- Shows the session start and end time after payment

## Tech stack
PHP (mysqli, sessions), MySQL, HTML/CSS, JavaScript, Bootstrap.

## Getting started
1. Install a local PHP + MySQL stack (for example XAMPP) and put the project in the web root.
2. Create a database named `odeplay` and import `odeplay.sql`. It contains the schema, 21 seats and one placeholder demo account.
3. Adjust the MySQL connection in `parts/config.php` if your local credentials differ.
4. Open `index.php` through the local web server.

## Project structure
- `index.php` - entry point that includes the parts below
- `parts/` - header, login, register, seat map, payment, balance top-up, logout
- `assets/` - CSS, JavaScript and fonts
- `odeplay.sql` - database dump

## Notes
This is an early project from 2022 kept for reference. The payment flow is a simulation using an internal balance (no real payment provider), and the code does not use prepared statements or password hashing, so it is not suitable for production.
