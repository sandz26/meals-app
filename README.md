# Flutter Meals App

A Flutter application for browsing and filtering meals/cooking recipes.

## Features

- **Categories**: Browse meals by different food categories
- **Filters**: Filter meals by dietary preferences (gluten-free, lactose-free, vegetarian, vegan)
- **Meal Details**: View detailed information about each meal
- **Favorites**: Mark and manage favorite meals
- **Modern UI**: Built with Material Design 3 and Google Fonts

## Getting Started

### Prerequisites

- Flutter SDK (3.32.8 or higher)
- Dart SDK (3.8.1 or higher)
- Android Studio / VS Code
- Android SDK (for Android builds)

### Installation

1. Clone the repository:
   ```bash
   git clone <your-repo-url>
   cd flutter_application_2
   ```

2. Install dependencies:
   ```bash
   flutter pub get
   ```

3. Run the app:
   ```bash
   flutter run
   ```

## Project Structure

```
lib/
├── data/
│   └── dummy_data.dart          # Sample meal and category data
├── models/
│   ├── category.dart            # Category model
│   └── meal.dart               # Meal model
├── screens/
│   ├── categories.dart         # Categories screen
│   ├── filters.dart           # Filters screen
│   ├── meal_details.dart      # Meal details screen
│   ├── meals.dart             # Meals list screen
│   └── tabs.dart              # Main tabs screen
├── widgets/
│   ├── category_grid_item.dart # Category grid item widget
│   ├── main_drawer.dart       # Main navigation drawer
│   ├── meal_item.dart         # Meal item widget
│   └── meal_item_trait.dart   # Meal trait widget
└── main.dart                  # App entry point
```

## Dependencies

- `flutter`: Core Flutter framework
- `google_fonts`: Custom typography
- `transparent_image`: Placeholder images
- `cupertino_icons`: iOS-style icons

## Building for Production

### Android APK
```bash
flutter build apk --release
```

### Android App Bundle
```bash
flutter build appbundle --release
```

### iOS
```bash
flutter build ios --release
```

## Development Notes

- The app uses a dark theme with Material Design 3
- Sample data is included in `dummy_data.dart`
- The app is configured for Android NDK version 26.3.11579264
- All import statements use the correct package name `flutter_application_2`

## Issues Fixed

- ✅ Package name mismatch resolved
- ✅ Deprecated API usage updated
- ✅ Import statements corrected
- ✅ Android NDK configuration fixed
- ✅ Syntax errors resolved

## TODO

- [ ] Add real data source (API/database)
- [ ] Implement state management (Provider/Riverpod)
- [ ] Add more meal categories
- [ ] Implement search functionality
- [ ] Add meal sharing features
- [ ] Implement user authentication
- [ ] Add meal ratings and reviews
