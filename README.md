# 🌱 FarmCare Mobile App - Public Demo

A modern Flutter mobile application for an agricultural marketplace platform, showcasing clean architecture and best practices for cross-platform mobile development.

## 🌟 Features

- **Modern Flutter Framework**: Dart 3.0+, Material Design 3, adaptive UI
- **Clean Architecture**: Separated models, services, providers, and screens
- **State Management**: Provider pattern with reactive state
- **Authentication**: JWT-based auth with secure storage
- **Payment Integration**: PayStack mobile payments
- **Maps & Location**: Google Maps integration with location services
- **Real-time Data**: RESTful API integration with caching
- **Offline Support**: Local storage and data persistence
- **Testing**: Comprehensive test suite with integration tests
- **CI/CD**: GitHub Actions for automated builds

## 📱 App Architecture

```
lib/
├── config/          # App configuration and constants
├── models/          # Data models and entities
├── providers/       # State management (Provider pattern)
├── screens/         # UI screens and pages
│   ├── farmer/      # Farmer-specific screens
│   ├── supplies/    # Supply marketplace screens
│   └── orders/      # Order management screens
├── services/        # Business logic and API clients
├── widgets/         # Reusable UI components
└── styles/          # Theme and styling
```

## 🎯 Key Screens & Features

### 🔐 Authentication Flow
- **Onboarding**: Welcome screens with feature highlights
- **Registration**: Phone number verification with OTP
- **Login**: Secure authentication with biometrics support
- **Profile**: User profile management and farmer onboarding

### 👨‍🌾 Farmer Features
- **Farm Management**: Add/edit farm details and location
- **Activity Logging**: Track farming activities and expenses
- **Product Listings**: Create and manage product listings
- **Analytics**: View sales performance and insights

### 🛒 Marketplace
- **Product Catalog**: Browse fresh produce with filters
- **Shopping Cart**: Add/remove items with quantity management
- **Checkout**: Secure payment processing
- **Order Tracking**: Real-time order status updates

### 💳 Payments & Orders
- **PayStack Integration**: Secure mobile payments
- **Order History**: View past purchases and receipts
- **Payment Methods**: Multiple payment options
- **Delivery Tracking**: Real-time location updates

### 🗺️ Maps & Location
- **Farm Location**: Set and update farm coordinates
- **Delivery Mapping**: Visual delivery tracking
- **Location Services**: GPS and geocoding integration

## 🛠 Technology Stack

### Framework & Language
- **Flutter**: 3.10+ for cross-platform development
- **Dart**: 3.0+ with null safety and modern language features

### State Management
- **Provider**: Reactive state management pattern
- **ChangeNotifier**: Observable state changes

### Networking & Data
- **Dio**: HTTP client with interceptors and error handling
- **JSON Serialization**: Automated model serialization
- **Shared Preferences**: Local key-value storage
- **Flutter Secure Storage**: Encrypted credential storage

### UI & UX
- **Material Design 3**: Modern Google design system
- **Custom Widgets**: Reusable component library
- **Responsive Design**: Adaptive layouts for all screen sizes
- **SVG Support**: Vector graphics and icons

### Integrations
- **PayStack**: Mobile payment processing
- **Google Maps**: Interactive maps and location services
- **Google Places**: Address autocomplete and geocoding
- **Push Notifications**: Firebase Cloud Messaging

### Development Tools
- **Flutter Test**: Unit and widget testing
- **Integration Test**: End-to-end testing
- **Mockito**: API mocking for testing
- **Flutter Lints**: Code quality and formatting

## 📁 Project Structure Deep Dive

### Models (`lib/models/`)
```dart
// Clean data models with JSON serialization
class Product {
  final int id;
  final String name;
  final double price;
  final String description;
  
  Product.fromJson(Map<String, dynamic> json);
  Map<String, dynamic> toJson();
}
```

### Services (`lib/services/`)
```dart
// API client with authentication and error handling
class ApiClient {
  final Dio _dio;
  
  Future<Response> get(String path);
  Future<Response> post(String path, {dynamic data});
}
```

### Providers (`lib/providers/`)
```dart
// State management with Provider pattern
class AuthProvider extends ChangeNotifier {
  User? _user;
  bool get isAuthenticated => _user != null;
  
  Future<void> login(String phone, String password);
}
```

### Screens (`lib/screens/`)
```dart
// Clean UI with separation of concerns
class ProductListScreen extends StatefulWidget {
  @override
  Widget build(BuildContext context) {
    return Consumer<ProductProvider>(
      builder: (context, provider, child) {
        return ListView.builder(/* ... */);
      },
    );
  }
}
```

## 🚀 Getting Started

### Prerequisites
- Flutter SDK 3.10.0+
- Dart 3.0+
- Android Studio / Xcode for device testing
- API keys for integrations (see Configuration)

### Installation

```bash
# Clone the repository
git clone https://github.com/your-username/farmcare-mobile-public.git
cd farmcare-mobile-public

# Install dependencies
flutter pub get

# Generate code (if needed)
flutter packages pub run build_runner build

# Run the app
flutter run
```

### Configuration

Update the configuration files with your API keys:

```dart
// lib/config/app_config.dart
class AppConfig {
  static const String apiBaseUrl = 'https://your-api.com/api';
  static const String paystackPublicKey = 'pk_test_your_key';
  // Add your other configuration
}
```

## 🧪 Testing

```bash
# Run unit tests
flutter test

# Run integration tests
flutter test integration_test/

# Run with coverage
flutter test --coverage
genhtml coverage/lcov.info -o coverage/html
```

## 📱 Building

### Android
```bash
# Debug build
flutter build apk --debug

# Release build
flutter build apk --release
flutter build appbundle --release
```

### iOS
```bash
# Debug build
flutter build ios --debug

# Release build
flutter build ios --release
```

## 🔑 Key Features Demonstrated

### 1. **Clean Architecture**
- Separation of concerns with distinct layers
- Dependency injection and service patterns
- Testable and maintainable code structure

### 2. **Modern Flutter Patterns**
```dart
// Async/await with proper error handling
Future<List<Product>> getProducts() async {
  try {
    final response = await apiClient.get('/products');
    return response.data.map((json) => Product.fromJson(json)).toList();
  } catch (e) {
    throw ProductException('Failed to load products: $e');
  }
}
```

### 3. **Responsive UI Design**
```dart
// Adaptive layouts for different screen sizes
Widget build(BuildContext context) {
  return LayoutBuilder(
    builder: (context, constraints) {
      if (constraints.maxWidth > 600) {
        return TabletLayout();
      }
      return MobileLayout();
    },
  );
}
```

### 4. **State Management**
```dart
// Provider pattern with reactive updates
class CartProvider extends ChangeNotifier {
  List<CartItem> _items = [];
  
  void addItem(Product product) {
    _items.add(CartItem(product: product));
    notifyListeners(); // Triggers UI rebuild
  }
}
```

### 5. **Secure Data Handling**
```dart
// Encrypted storage for sensitive data
final storage = FlutterSecureStorage();
await storage.write(key: 'access_token', value: token);
```

## 📊 Performance Optimizations

- **Lazy Loading**: Paginated data loading
- **Image Caching**: Network image optimization
- **State Persistence**: Maintain app state across sessions
- **Memory Management**: Proper disposal of resources
- **Network Optimization**: Request caching and retry logic

## 🔒 Security Features

- **Token Management**: Automatic token refresh
- **Secure Storage**: Encrypted credential storage
- **Input Validation**: Client-side data validation
- **Network Security**: Certificate pinning and HTTPS
- **Biometric Authentication**: Touch/Face ID support

## 📈 Analytics & Monitoring

- **Crash Reporting**: Firebase Crashlytics
- **Performance Monitoring**: App performance tracking
- **User Analytics**: Feature usage tracking
- **Error Logging**: Comprehensive error reporting

## 📄 License

This is a demonstration project showcasing modern Flutter development practices.

---

**Note**: This is a public demo version with sensitive data removed. The actual implementation includes production-grade security, analytics, and additional features.

## 🤝 Contributing

This project demonstrates Flutter best practices. Feel free to use it as a reference for your own Flutter applications.

## 📞 Support

This demo showcases mobile development best practices. For production deployment considerations:
- Set up proper API endpoints
- Configure push notifications
- Implement analytics tracking
- Add crash reporting
- Set up CI/CD pipelines