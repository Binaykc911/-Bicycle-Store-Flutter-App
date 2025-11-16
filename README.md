# -Bicycle-Store-Flutter-App
The Bicycle Store Flutter app is a mobile application designed to manage bicycle inventory using a local SQLite database. It allows users to easily add new bicycles by entering details such as brand, model, category, and price through a simple form with built-in validation. 
# Bicycle Store Flutter App

A Flutter mobile application to manage a bicycle store's inventory using a local SQLite database. The app allows users to add, search, view, and delete bicycle records, with details like brand, model, category, and price. It features a clean UI with gradient backgrounds and form validation.

## Features

- Add new bicycles with brand, model, category, and price.
- Search bicycles by model name to check price and details.
- View all bicycles in the database.
- Delete bicycles with confirmation.
- Stores data persistently using SQLite.

## Environment and Requirements

- Flutter SDK (version 3.0.0 or later recommended)  
  [Flutter installation guide](https://flutter.dev/docs/get-started/install)
- Dart SDK (comes with Flutter)
- Compatible with Android and iOS devices/emulators.

## Dependencies

- `sqflite` - SQLite plugin for Flutter for local database operations.
- `path` - For constructing file paths compatible across platforms.
- `flutter` - Flutter framework for building the app UI.

Specify these in your `pubspec.yaml`:

# Bicycle Store Flutter App

A Flutter mobile application to manage a bicycle store's inventory using a local SQLite database. The app allows users to add, search, view, and delete bicycle records, with details like brand, model, category, and price. It features a clean UI with gradient backgrounds and form validation.

## Features

- Add new bicycles with brand, model, category, and price.
- Search bicycles by model name to check price and details.
- View all bicycles in the database.
- Delete bicycles with confirmation.
- Stores data persistently using SQLite.

## Environment and Requirements

- Flutter SDK (version 3.0.0 or later recommended)  
  [Flutter installation guide](https://flutter.dev/docs/get-started/install)
- Dart SDK (comes with Flutter)
- Compatible with Android and iOS devices/emulators.

## Dependencies

- `sqflite` - SQLite plugin for Flutter for local database operations.
- `path` - For constructing file paths compatible across platforms.
- `flutter` - Flutter framework for building the app UI.

Specify these in your `pubspec.yaml`:



2. **Install dependencies:**

Run:


3. **Run the app:**

Connect a device or start an emulator, then run:


## Project Structure

- `main.dart` - Main entry point and UI screens.
- `DatabaseHelper` class - Handles SQLite database connections and CRUD operations.
- `assets/bicycle_icon.png` - Optional icon asset for the app (ensure this file exists or the app shows a default icon).

## Notes

- Ensure database permissions are correctly set on Android/iOS if needed.
- The app uses local storage; it does not sync data to a remote server.
- The database file `bicycles.db` is created automatically in the device's local storage.

## License

This project is open-source and available under the MIT License. Feel free to modify and use it as per your needs.

---
For any issues or contributions, please open an issue or pull request in the repository.



