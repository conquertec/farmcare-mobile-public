# 🛠️ FarmCare Mobile App - Development Guide

This guide provides comprehensive instructions for developers working on the FarmCare mobile application.

## 📋 Table of Contents

1. [Prerequisites](#prerequisites)
2. [Environment Setup](#environment-setup)
3. [Project Configuration](#project-configuration)
4. [Development Workflow](#development-workflow)
5. [Code Standards](#code-standards)
6. [Testing](#testing)
7. [Debugging](#debugging)
8. [Performance](#performance)
9. [Deployment](#deployment)

---

## 🔧 Prerequisites

### Required Software
- **Flutter SDK**: 3.10.0 or higher
- **Dart SDK**: 3.0.0 or higher
- **Android Studio**: Latest version
- **Xcode**: 14.0+ (macOS only, for iOS development)
- **VS Code**: Recommended with Flutter extension

### Development Tools
```bash
# Install Flutter
# Download from https://flutter.dev/docs/get-started/install

# Verify installation
flutter doctor

# Install VS Code extensions
# - Flutter
# - Dart
# - Flutter Widget Snippets
# - Flutter Tree
```

### Required API Keys
1. **Google Maps API Key**
   - Enable: Places API, Maps SDK for Android/iOS
   - Obtain from: [Google Cloud Console](https://console.cloud.google.com/)

2. **PayStack Keys**
   - Public key for client-side integration
   - Obtain from: [PayStack Dashboard](https://dashboard.paystack.co/)

---

## ⚙️ Environment Setup

### 1. Clone and Install
```bash
# Clone the repository
git clone https://github.com/your-username/farmcare-mobile-public.git
cd farmcare-mobile-public

# Install dependencies
flutter pub get

# Run code generation (if needed)
flutter packages pub run build_runner build
```

### 2. Configure Development Environment
```bash
# Check Flutter installation
flutter doctor -v

# List available devices
flutter devices

# Run on specific device
flutter run -d <device-id>
```

### 3. IDE Setup

#### VS Code Configuration (.vscode/settings.json)
```json
{
  "dart.flutterSdkPath": "/path/to/flutter",
  "dart.lineLength": 100,
  "editor.rulers": [100],
  "editor.formatOnSave": true,
  "dart.previewFlutterUiGuides": true,
  "dart.previewFlutterUiGuidesCustomTracking": true
}
```

#### VS Code Launch Configuration (.vscode/launch.json)
```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "FarmCare (Development)",
      "request": "launch",
      "type": "dart",
      "program": "lib/main.dart",
      "args": ["--flavor", "development"]
    },
    {
      "name": "FarmCare (Production)",
      "request": "launch",
      "type": "dart",
      "program": "lib/main.dart",
      "args": ["--flavor", "production"]
    }
  ]
}
```

---

## 🔧 Project Configuration

### 1. API Configuration
Update `lib/config/app_config.dart`:

```dart
class AppConfig {
  static String get apiBaseUrl {
    // Replace with your API endpoint
    return 'https://your-api-domain.com/api';
    
    // For local development:
    // if (Platform.isAndroid) {
    //   return 'http://10.0.2.2:8000/api';  // Android Emulator
    // } else {
    //   return 'http://127.0.0.1:8000/api';  // iOS Simulator
    // }
  }
  
  // Add your actual keys here
  static const String paystackPublicKey = 'pk_test_your_key_here';
  static const String googleMapsApiKey = 'your_google_maps_key_here';
}
```

### 2. Android Configuration
Update `android/app/src/main/AndroidManifest.xml`:

```xml
<!-- Add your Google Maps API key -->
<meta-data
    android:name="com.google.android.geo.API_KEY"
    android:value="your_google_maps_api_key_here" />

<!-- Add your PayStack public key -->
<meta-data
    android:name="co.paystack.android.PublicKey"
    android:value="pk_test_your_paystack_public_key_here" />
```

### 3. iOS Configuration
Update `ios/Runner/Info.plist`:

```xml
<!-- Add your Google Maps API key -->
<key>GoogleMapsAPIKey</key>
<string>your_google_maps_api_key_here</string>

<!-- Add location permissions -->
<key>NSLocationWhenInUseUsageDescription</key>
<string>This app needs location access to help you find your farm location.</string>
```

---

## 🔄 Development Workflow

### 1. Branch Management
```bash
# Create feature branch
git checkout -b feature/your-feature-name

# Work on your feature
# Make commits with descriptive messages

# Push to remote
git push origin feature/your-feature-name

# Create pull request
```

### 2. Code Generation
```bash
# Generate code for models with json_serializable
flutter packages pub run build_runner build

# Watch for changes and auto-generate
flutter packages pub run build_runner watch

# Clean generated files
flutter packages pub run build_runner clean
```

### 3. Running the App
```bash
# Run in debug mode
flutter run

# Run in release mode
flutter run --release

# Run with specific flavor
flutter run --flavor development

# Hot reload (during development)
# Press 'r' in terminal or save file in IDE
```

### 4. Building the App
```bash
# Build APK (Android)
flutter build apk --release

# Build App Bundle (Android - recommended for Play Store)
flutter build appbundle --release

# Build iOS (requires macOS)
flutter build ios --release
```

---

## 📝 Code Standards

### 1. Naming Conventions
```dart
// Files and directories: snake_case
auth_provider.dart
custom_input_field.dart

// Classes: PascalCase
class AuthProvider { }
class CustomInputField { }

// Variables and functions: camelCase
String userName;
void validateInput() { }

// Constants: UPPER_SNAKE_CASE
static const String API_BASE_URL = 'https://api.example.com';
```

### 2. File Organization
```
lib/
├── config/           # App configuration
├── models/          # Data models
├── providers/       # State management
├── services/        # Business logic
├── screens/         # UI screens
│   ├── auth/        # Group related screens
│   ├── farmer/
│   └── supplies/
├── widgets/         # Reusable components
└── styles/          # Themes and styling
```

### 3. Code Structure
```dart
// 1. Imports (grouped and sorted)
import 'dart:io';
import 'dart:async';

import 'package:flutter/material.dart';
import 'package:provider/provider.dart';

import '../models/user.dart';
import '../services/auth_service.dart';

// 2. Class definition
class AuthProvider with ChangeNotifier {
  // 3. Private fields
  AuthStatus _status = AuthStatus.initial;
  User? _user;

  // 4. Public getters
  AuthStatus get status => _status;
  User? get user => _user;

  // 5. Public methods
  Future<void> login(String phone, String password) async {
    // Implementation
  }

  // 6. Private methods
  void _updateStatus(AuthStatus status) {
    _status = status;
    notifyListeners();
  }
}
```

### 4. Documentation Standards
```dart
/// Service for managing user authentication
/// 
/// Handles user login, registration, and token management.
/// Integrates with the backend API for authentication operations.
class AuthService {
  /// Authenticate user with phone and password
  /// 
  /// Returns [AuthResponse] on success
  /// Throws [AuthException] if authentication fails
  /// 
  /// Example:
  /// ```dart
  /// final response = await authService.login('+233241234567', 'password');
  /// ```
  Future<AuthResponse> login(String phone, String password) async {
    // Implementation
  }
}
```

---

## 🧪 Testing

### 1. Unit Tests
```dart
// test/providers/auth_provider_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:mockito/mockito.dart';

import 'package:farmcare/providers/auth_provider.dart';

void main() {
  group('AuthProvider', () {
    late AuthProvider authProvider;

    setUp(() {
      authProvider = AuthProvider();
    });

    test('should start with initial status', () {
      expect(authProvider.status, AuthStatus.initial);
    });

    test('should set loading during login', () async {
      // Test implementation
    });
  });
}
```

### 2. Widget Tests
```dart
// test/widgets/custom_input_field_test.dart
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';

import 'package:farmcare/widgets/custom_input_field.dart';

void main() {
  testWidgets('CustomInputField displays error message', (tester) async {
    const errorMessage = 'Field is required';

    await tester.pumpWidget(
      MaterialApp(
        home: Scaffold(
          body: CustomInputField(
            errorMessage: errorMessage,
          ),
        ),
      ),
    );

    expect(find.text(errorMessage), findsOneWidget);
  });
}
```

### 3. Integration Tests
```dart
// integration_test/login_flow_test.dart
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:integration_test/integration_test.dart';

import 'package:farmcare/main.dart' as app;

void main() {
  IntegrationTestWidgetsFlutterBinding.ensureInitialized();

  group('Login Flow', () {
    testWidgets('user can login successfully', (tester) async {
      app.main();
      await tester.pumpAndSettle();

      // Test login flow
      await tester.enterText(find.byType(TextField), '+233241234567');
      await tester.tap(find.text('Continue'));
      await tester.pumpAndSettle();

      expect(find.text('Enter verification code'), findsOneWidget);
    });
  });
}
```

### 4. Running Tests
```bash
# Run all tests
flutter test

# Run specific test file
flutter test test/providers/auth_provider_test.dart

# Run tests with coverage
flutter test --coverage

# Run integration tests
flutter drive --driver=test_driver/integration_test.dart --target=integration_test/login_flow_test.dart
```

---

## 🐛 Debugging

### 1. Flutter Inspector
```bash
# Enable Flutter Inspector in VS Code
# View > Command Palette > Flutter: Open Flutter Inspector
```

### 2. Debug Console
```dart
// Use debugPrint for debugging
debugPrint('API Response: ${response.data}');

// Use assert for development-time checks
assert(user != null, 'User cannot be null');

// Use developer.log for detailed logging
import 'dart:developer' as developer;

developer.log('User login attempt', name: 'auth.login', error: error);
```

### 3. Network Debugging
```dart
// Enable HTTP logging in ApiClient
_dio.interceptors.add(LogInterceptor(
  requestBody: kDebugMode,
  responseBody: kDebugMode,
  logPrint: (obj) => debugPrint(obj.toString()),
));
```

### 4. Performance Profiling
```bash
# Run app in profile mode
flutter run --profile

# Use Flutter DevTools
flutter pub global activate devtools
flutter pub global run devtools
```

---

## ⚡ Performance

### 1. Build Optimization
```dart
// Use const constructors
const CustomButton(
  text: 'Submit',
  onPressed: _handleSubmit,
)

// Optimize list rendering
ListView.builder(
  itemCount: items.length,
  itemBuilder: (context, index) => ItemWidget(item: items[index]),
)

// Use SelectiveBuilder for state management
Selector<CartProvider, int>(
  selector: (context, cart) => cart.itemCount,
  builder: (context, count, child) => Text('Items: $count'),
)
```

### 2. Image Optimization
```dart
// Use CachedNetworkImage
CachedNetworkImage(
  imageUrl: product.imageUrl,
  placeholder: (context, url) => CircularProgressIndicator(),
  errorWidget: (context, url, error) => Icon(Icons.error),
  memCacheHeight: 200,
  memCacheWidth: 200,
)
```

### 3. Memory Management
```dart
// Dispose controllers properly
@override
void dispose() {
  _textController.dispose();
  _animationController.dispose();
  super.dispose();
}

// Remove listeners
@override
void dispose() {
  _scrollController.removeListener(_onScroll);
  super.dispose();
}
```

---

## 🚀 Deployment

### 1. Android Deployment
```bash
# Build release APK
flutter build apk --release

# Build App Bundle (recommended)
flutter build appbundle --release

# Sign APK (if not using Android Studio)
jarsigner -verbose -sigalg SHA256withRSA -digestalg SHA-256 -keystore release-key.keystore app-release-unsigned.apk alias_name
```

### 2. iOS Deployment
```bash
# Build iOS release
flutter build ios --release

# Archive in Xcode
# Product > Archive > Distribute App
```

### 3. Version Management
```yaml
# pubspec.yaml
version: 1.0.0+1  # version+build_number

# Update for each release
version: 1.0.1+2
version: 1.1.0+3
```

### 4. Release Checklist
- [ ] Update version number
- [ ] Test on multiple devices
- [ ] Verify API endpoints are production-ready
- [ ] Check all API keys are configured
- [ ] Run integration tests
- [ ] Update app store metadata
- [ ] Generate release notes

---

This development guide should help you get started with the FarmCare mobile app development. For specific issues, consult the API documentation and architecture guide.