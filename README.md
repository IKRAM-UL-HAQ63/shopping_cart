# Shopping Cart App

A Flutter shopping cart UI project displaying a product list with prices, product images, and a cart badge in the app bar.

## Overview

This project practices building e-commerce style interfaces in Flutter. The home screen shows a scrollable list of products with images, names, and prices, along with “Add to Cart” buttons and a cart icon with a badge counter. A `Cart` model class is included for representing cart items.

## Features

- **Product list UI** — scrollable list of products with network images, names, and formatted prices
- **Cart badge** — app bar cart icon with a badge counter using the `badges` package
- **Add to Cart button UI** on each product card
- **Cart model** — `Cart` class with product id, name, initial price, product price, quantity, unit tag, and image, including a `toMap()` method for database storage

## Current Status

This is a work-in-progress UI project. The product list interface and cart model are implemented; wiring the “Add to Cart” buttons to update the cart, the cart screen, and local database persistence (the empty `db_helper.dart`, with `sqflite`, `provider`, and `shared_preferences` already declared in `pubspec.yaml`) are planned next steps.

## Tech Stack

- **Framework:** Flutter
- **Language:** Dart
- **UI:** Material Design, `badges` package
- **Declared for planned cart features:** `provider` (state management), `sqflite` + `path_provider` (local database), `shared_preferences` (local storage)

## Project Structure

```
lib/
├── main.dart
├── product_list.dart
├── cart_model.dart
└── db_helper.dart
```

## Getting Started

```bash
git clone https://github.com/IKRAM-UL-HAQ63/shopping_cart.git
cd shopping_cart
flutter pub get
flutter run
```

## Author

**IKRAM UL HAQ**

- GitHub: [IKRAM-UL-HAQ63](https://github.com/IKRAM-UL-HAQ63)
- LinkedIn: [IKRAM UL HAQ](https://www.linkedin.com/in/ikram-ul-haq3/)
