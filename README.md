# The Urban Plate

A restaurant ordering system that runs in the browser. Customers scan a QR code at their table and order, the kitchen prepares it, the waiter serves it, and the manager sees the sales.

![Start screen where customers open their table](screenshots/start.jpg)

## Technologies

- HTML, CSS and vanilla JavaScript, all in one file with no build step
- `localStorage` for data, synced between open tabs
- [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) for the table QR codes

## Features

![Menu with the order alongside](screenshots/menu.jpg)

- **Customer**: open a table, browse the menu, add special requests, track the order, pay, earn loyalty points, review dishes and play games while waiting
- **Waiter**: accept table requests, serve finished orders, answer calls and close tables
- **Kitchen**: see new orders, start preparing, mark them ready and spot orders older than 15 minutes
- **Manager**: view sales, add dishes and photos, set up offers, print table QR codes and export sales to CSV

![Kitchen screen with new and cooking orders](screenshots/kitchen.jpg)

## The process

The app follows an order from the table to the kitchen and back, with a separate screen for each role.

A QR code only holds the table number. A waiter has to accept the request before the table gets its one-time code, so nobody can order from home by scanning a photo of the code.

## Running the project

1. Clone the repository
2. Run `npx serve .` in the project folder
3. Open the address it shows, usually `http://localhost:3000`

To see the staff screens, choose **Staff** and enter a demo PIN: `1111` for waiter, `2222` for kitchen or `1234` for manager. To fill the sales page, choose **Load sample sales** as the manager.

To follow a whole order, open the customer and staff screens in two tabs of the same browser.

## Good to know

This is a demo. Payments are simulated, and data stays in one browser, so separate phones don't share orders yet.

## How it can be improved

- Add a backend so orders sync between devices
- Replace the PINs with real staff logins
- Connect a real payment provider

## License

[MIT](LICENSE)
