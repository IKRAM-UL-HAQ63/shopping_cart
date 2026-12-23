# Shopping Cart App

A Flutter fruit shopping cart application with a product list, cart screen, quantity controls, and local persistence.

## Screenshots

| Product List | Product Added |
| --- | --- |
| ![Product List](screenshots/product-list.png) | ![Product Added](screenshots/product-added.png) |

## Features

- Fruit product list with images, units, and prices
- Add products to cart with success and already-added messages
- Cart badge counter using Provider state management
- Shopping cart screen with quantity increase/decrease and delete item
- Subtotal, 5% discount, and total calculation
- Cart items stored locally with SQLite using `sqflite`
- Cart counter and total price persisted with `shared_preferences`

## Tech Stack

- Flutter and Dart
- Provider for state management
- sqflite and path_provider for local database storage
- shared_preferences for persisted cart counter and total
- badges for the cart counter badge

## Project Structure

```
lib/
├── main.dart
├── product_list.dart
├── cart_screen.dart
├── cart_provider.dart
├── cart_model.dart
└── db_helper.dart
```

## Getting Started

```
git clone https://github.com/IKRAM-UL-HAQ63/shopping_cart.git
cd shopping_cart
flutter pub get
flutter run
```

Internet connection is required for product images.

## Author

**IKRAM UL HAQ**

- GitHub: https://github.com/IKRAM-UL-HAQ63
- LinkedIn: https://www.linkedin.com/in/ikram-ul-haq3/
