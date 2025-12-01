# 🏗️ FarmCare Mobile App - Architecture Guide

This document provides a comprehensive overview of the FarmCare mobile application architecture, design patterns, and implementation details.

## 📋 Table of Contents

1. [Overview](#overview)
2. [Architecture Pattern](#architecture-pattern)
3. [Project Structure](#project-structure)
4. [State Management](#state-management)
5. [Data Layer](#data-layer)
6. [Service Layer](#service-layer)
7. [UI Layer](#ui-layer)
8. [Navigation](#navigation)
9. [Security](#security)
10. [Performance](#performance)
11. [Testing Strategy](#testing-strategy)

---

## 🎯 Overview

FarmCare is a Flutter-based mobile application that connects farmers with agricultural suppliers and provides comprehensive farm management tools. The app follows modern architecture principles with clean separation of concerns.

### Key Features
- 🔐 **Authentication**: Phone-based registration with OTP verification
- 🛒 **Marketplace**: Browse and purchase agricultural supplies
- 📋 **Farm Logging**: Track farm activities and financial transactions
- 💳 **Payments**: Integrated PayStack payment processing
- 🗺️ **Location Services**: Google Maps integration for farm locations
- 🌦️ **Weather**: Real-time weather information

### Technology Stack
- **Framework**: Flutter 3.10.0+
- **Language**: Dart 3.0.0+
- **State Management**: Provider Pattern
- **HTTP Client**: Dio
- **Local Storage**: Shared Preferences + Flutter Secure Storage
- **Maps**: Google Maps Flutter
- **Payments**: PayStack
- **Architecture**: Clean Architecture with MVVM

---

## 🏛️ Architecture Pattern

The app follows **Clean Architecture** principles combined with **MVVM (Model-View-ViewModel)** pattern:

```
┌─────────────────────────────────────────┐
│                UI Layer                 │
│  ┌─────────────┐ ┌─────────────────────┐ │
│  │   Screens   │ │      Widgets        │ │
│  └─────────────┘ └─────────────────────┘ │
└─────────────────────────────────────────┘
                    │
┌─────────────────────────────────────────┐
│            Presentation Layer            │
│  ┌─────────────┐ ┌─────────────────────┐ │
│  │  Providers  │ │    View Models      │ │
│  └─────────────┘ └─────────────────────┘ │
└─────────────────────────────────────────┘
                    │
┌─────────────────────────────────────────┐
│             Service Layer               │
│  ┌─────────────┐ ┌─────────────────────┐ │
│  │ API Client  │ │   Business Logic    │ │
│  └─────────────┘ └─────────────────────┘ │
└─────────────────────────────────────────┘
                    │
┌─────────────────────────────────────────┐
│              Data Layer                 │
│  ┌─────────────┐ ┌─────────────────────┐ │
│  │   Models    │ │   Local Storage     │ │
│  └─────────────┘ └─────────────────────┘ │
└─────────────────────────────────────────┘
```

### Architecture Benefits
- ✅ **Separation of Concerns**: Each layer has a single responsibility
- ✅ **Testability**: Easy to unit test business logic
- ✅ **Maintainability**: Loosely coupled components
- ✅ **Scalability**: Easy to add new features
- ✅ **Reusability**: Services and models can be reused

---

## 📁 Project Structure

```
lib/
├── config/              # App configuration
│   └── app_config.dart  # Environment settings, API URLs
├── models/              # Data models
│   ├── user.dart        # User and FarmerProfile models
│   ├── product.dart     # Product and CartItem models
│   ├── order.dart       # Order-related models
│   ├── payment.dart     # Payment models
│   ├── farm_log.dart    # Farm activity models
│   └── auth_response.dart
├── providers/           # State management
│   ├── auth_provider.dart     # Authentication state
│   └── cart_provider.dart     # Shopping cart state
├── services/            # Business logic layer
│   ├── api_client.dart        # HTTP client wrapper
│   └── storage_service.dart   # Local storage abstraction
├── screens/             # UI screens
│   ├── auth/            # Authentication screens
│   ├── farmer/          # Farmer-specific features
│   ├── supplies/        # Marketplace screens
│   └── orders/          # Order management
├── widgets/             # Reusable UI components
│   ├── custom_input_field.dart
│   ├── custom_search_bar.dart
│   └── product_detail_modal.dart
└── styles/              # Theme and styling
    └── app_text_styles.dart
```

### Directory Responsibilities

#### `/config`
- App-wide configuration constants
- Environment-specific settings
- API endpoints and keys

#### `/models`
- Data transfer objects (DTOs)
- Business entities
- JSON serialization/deserialization

#### `/providers`
- State management using Provider pattern
- Business logic coordination
- UI state handling

#### `/services`
- External API communication
- Local storage operations
- Third-party service integrations

#### `/screens`
- UI screens organized by feature
- Screen-specific logic
- Navigation handling

#### `/widgets`
- Reusable UI components
- Custom widgets
- Shared UI elements

---

## 🔄 State Management

The app uses the **Provider** pattern for state management, offering a balance between simplicity and functionality.

### Provider Architecture

```dart
// 1. Define state class
class AuthProvider with ChangeNotifier {
  AuthStatus _status = AuthStatus.initial;
  User? _user;
  
  // Getters
  AuthStatus get status => _status;
  User? get user => _user;
  
  // Methods
  Future<void> login(String phone, String password) async {
    // Update state and notify listeners
    notifyListeners();
  }
}

// 2. Provide at app level
MultiProvider(
  providers: [
    ChangeNotifierProvider(create: (_) => AuthProvider()),
    ChangeNotifierProvider(create: (_) => CartProvider()),
  ],
  child: MyApp(),
)

// 3. Consume in UI
Consumer<AuthProvider>(
  builder: (context, authProvider, child) {
    return authProvider.isAuthenticated 
        ? HomeScreen() 
        : LoginScreen();
  },
)
```

### State Management Benefits
- ✅ **Reactive UI**: Automatic UI updates when state changes
- ✅ **Centralized State**: Single source of truth
- ✅ **Easy Testing**: Providers can be easily mocked
- ✅ **Performance**: Selective rebuilds with Consumer widgets

### Provider Classes

#### AuthProvider
```dart
class AuthProvider with ChangeNotifier {
  // Handles user authentication state
  // Registration flow management
  // Login/logout operations
  // Token management
}
```

#### CartProvider
```dart
class CartProvider with ChangeNotifier {
  // Shopping cart state management
  // Add/remove/update items
  // Calculate totals
  // Group items by supplier
}
```

---

## 💾 Data Layer

### Models

The app uses well-structured models with proper JSON serialization:

```dart
class User {
  final int id;
  final String phone;
  final String firstName;
  final String lastName;
  final String role;
  final FarmerProfile? farmerProfile;

  // JSON serialization
  factory User.fromJson(Map<String, dynamic> json) {
    return User(
      id: json['id'],
      phone: json['phone'],
      firstName: json['first_name'],
      lastName: json['last_name'],
      role: json['role'],
      farmerProfile: json['farmer_profile'] != null
          ? FarmerProfile.fromJson(json['farmer_profile'])
          : null,
    );
  }
}
```

### Data Flow

```
API Response → JSON → Model → Provider → UI
     ↓
Local Storage ← Model ← Provider ← User Action
```

### Model Design Principles
- ✅ **Immutable**: Models are immutable by design
- ✅ **Type Safe**: Strong typing throughout
- ✅ **Null Safe**: Proper null safety handling
- ✅ **JSON Ready**: Built-in serialization support

---

## 🌐 Service Layer

### API Client

The `ApiClient` provides a robust HTTP communication layer:

```dart
class ApiClient {
  late Dio _dio;
  final StorageService _storage = StorageService();

  ApiClient() {
    _dio = Dio(BaseOptions(
      baseUrl: AppConfig.apiBaseUrl,
      connectTimeout: AppConfig.connectTimeout,
      receiveTimeout: AppConfig.receiveTimeout,
    ));

    // Add interceptors
    _dio.interceptors.add(
      InterceptorsWrapper(
        onRequest: _addAuthToken,
        onResponse: _logResponse,
        onError: _handleError,
      ),
    );
  }
}
```

#### Key Features
- 🔐 **Automatic Authentication**: Adds JWT tokens to requests
- 🔄 **Token Refresh**: Handles expired tokens automatically
- 📝 **Request/Response Logging**: Debug-friendly logging
- ⚠️ **Error Handling**: Centralized error processing
- ⏱️ **Timeout Management**: Configurable timeouts

### Storage Service

Abstraction layer for local data persistence:

```dart
class StorageService {
  // Secure storage for sensitive data
  static const FlutterSecureStorage _secureStorage = FlutterSecureStorage();
  
  // Regular storage for app preferences
  Future<SharedPreferences> get _prefs => SharedPreferences.getInstance();

  // Token management
  Future<void> saveTokens(String accessToken, String refreshToken) async {
    await Future.wait([
      _secureStorage.write(key: 'access_token', value: accessToken),
      _secureStorage.write(key: 'refresh_token', value: refreshToken),
    ]);
  }
}
```

#### Storage Strategy
- 🔐 **Secure Storage**: JWT tokens, user credentials
- 📁 **Shared Preferences**: App settings, cache data
- 🗂️ **Data Separation**: Sensitive vs non-sensitive data

---

## 🎨 UI Layer

### Screen Structure

Each screen follows a consistent structure:

```dart
class ProductDetailPage extends StatefulWidget {
  const ProductDetailPage({Key? key}) : super(key: key);

  @override
  State<ProductDetailPage> createState() => _ProductDetailPageState();
}

class _ProductDetailPageState extends State<ProductDetailPage> {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: _buildAppBar(),
      body: _buildBody(),
      bottomNavigationBar: _buildBottomBar(),
    );
  }

  // Private methods for UI components
  Widget _buildAppBar() { /* ... */ }
  Widget _buildBody() { /* ... */ }
  Widget _buildBottomBar() { /* ... */ }
}
```

### Widget Composition

Screens are built using a composition of smaller widgets:

```dart
class SuppliesPage extends StatefulWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Column(
        children: [
          CustomSearchBar(onSearch: _handleSearch),
          _buildFilterRow(),
          Expanded(
            child: ProductGrid(products: _products),
          ),
        ],
      ),
    );
  }
}
```

### Design System

#### Colors
```dart
class AppColors {
  static const primary = Color(0xFF4CAF50);
  static const secondary = Color(0xFF8BC34A);
  static const background = Color(0xFFF5F5F5);
  static const surface = Color(0xFFFFFFFF);
}
```

#### Typography
```dart
class AppTextStyles {
  static const headline1 = TextStyle(
    fontSize: 24,
    fontWeight: FontWeight.bold,
    fontFamily: 'NeueHaasDisplay',
  );
}
```

---

## 🧭 Navigation

### Navigation Strategy

The app uses Flutter's built-in navigation with named routes:

```dart
// Route definition
Map<String, WidgetBuilder> routes = {
  '/': (context) => SplashScreen(),
  '/login': (context) => LoginPage(),
  '/home': (context) => HomeScreen(),
  '/products': (context) => SuppliesPage(),
};

// Navigation
Navigator.pushNamed(context, '/products');
Navigator.pushReplacementNamed(context, '/home');
```

### Navigation Patterns

#### Authentication Flow
```
Splash → Login → Phone Input → OTP → Profile → Password → Home
```

#### Main App Flow
```
Home → Supplies → Product Detail → Cart → Checkout → Payment → Success
```

#### Farmer Flow
```
Home → Logs → Log Type → Activity Form → Log Details
```

---

## 🔒 Security

### Security Measures

#### Token Security
- 🔐 **Secure Storage**: Tokens stored using FlutterSecureStorage
- ⏱️ **Auto Refresh**: Automatic token refresh on expiry
- 🚫 **No Hardcoding**: No sensitive data in code

#### Data Protection
- 🔒 **HTTPS Only**: All network communication encrypted
- 🛡️ **Input Validation**: Client-side and server-side validation
- 🏷️ **Data Sanitization**: User inputs properly sanitized

#### Code Security
```dart
class AppConfig {
  // ✅ Good: Placeholder values
  static const String paystackPublicKey = 'pk_test_your_key_here';
  
  // ❌ Bad: Hardcoded real keys (never do this)
  // static const String paystackPublicKey = 'pk_live_abc123...';
}
```

---

## ⚡ Performance

### Performance Optimizations

#### Image Loading
```dart
// Efficient image loading with caching
CachedNetworkImage(
  imageUrl: product.imageUrl,
  placeholder: (context, url) => CircularProgressIndicator(),
  errorWidget: (context, url, error) => Icon(Icons.error),
  memCacheHeight: 200,
  memCacheWidth: 200,
)
```

#### List Performance
```dart
// Use ListView.builder for large lists
ListView.builder(
  itemCount: products.length,
  itemBuilder: (context, index) => ProductCard(product: products[index]),
)
```

#### State Management Performance
```dart
// Use Consumer for selective rebuilds
Consumer<CartProvider>(
  builder: (context, cart, child) => Text('Items: ${cart.itemCount}'),
)

// Use Selector for specific value watching
Selector<CartProvider, double>(
  selector: (context, cart) => cart.totalAmount,
  builder: (context, total, child) => Text('Total: \$${total.toStringAsFixed(2)}'),
)
```

### Memory Management
- ♻️ **Widget Disposal**: Proper disposal of controllers and listeners
- 🗑️ **Cache Management**: Automatic cache cleanup
- 📱 **Memory Monitoring**: Efficient image and data handling

---

## 🧪 Testing Strategy

### Testing Pyramid

```
┌─────────────────────┐
│   Integration Tests │ ← Few, expensive
├─────────────────────┤
│    Widget Tests     │ ← Some, moderate
├─────────────────────┤
│     Unit Tests      │ ← Many, cheap
└─────────────────────┘
```

### Unit Tests
```dart
// Test business logic
group('AuthProvider Tests', () {
  late AuthProvider authProvider;

  setUp(() {
    authProvider = AuthProvider();
  });

  test('should set loading state during login', () async {
    // Arrange
    const phone = '+233241234567';
    const password = 'password123';

    // Act
    authProvider.login(phone, password);

    // Assert
    expect(authProvider.isLoading, true);
  });
});
```

### Widget Tests
```dart
// Test UI components
testWidgets('CustomInputField should display error message', (tester) async {
  // Arrange
  const errorMessage = 'Field is required';

  // Act
  await tester.pumpWidget(
    MaterialApp(
      home: Scaffold(
        body: CustomInputField(errorMessage: errorMessage),
      ),
    ),
  );

  // Assert
  expect(find.text(errorMessage), findsOneWidget);
});
```

### Integration Tests
```dart
// Test complete user flows
testWidgets('User can login successfully', (tester) async {
  // Test complete login flow
  app.main();
  await tester.pumpAndSettle();

  // Enter phone number
  await tester.enterText(find.byType(TextField).first, '+233241234567');
  
  // Tap login button
  await tester.tap(find.text('Continue'));
  await tester.pumpAndSettle();

  // Verify navigation to OTP screen
  expect(find.text('Enter verification code'), findsOneWidget);
});
```

---

## 🔄 Development Workflow

### Code Organization
1. **Feature-First**: Organize by features, not by file types
2. **Consistent Naming**: Use clear, descriptive names
3. **Small Functions**: Keep functions focused and small
4. **Documentation**: Document complex business logic

### Best Practices
- ✅ **Null Safety**: Leverage Dart's null safety features
- ✅ **Immutability**: Prefer immutable data structures
- ✅ **Error Handling**: Comprehensive error handling
- ✅ **Code Reviews**: Peer review for quality assurance

### Development Tools
- 📱 **Flutter Inspector**: UI debugging
- 🔍 **Dart DevTools**: Performance monitoring
- 🧪 **Test Coverage**: Maintain high test coverage
- 📊 **Analytics**: Track app performance and crashes

---

This architecture guide provides the foundation for understanding and extending the FarmCare mobile application. The clean architecture approach ensures the app remains maintainable, testable, and scalable as it grows.