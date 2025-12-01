# 🚀 FarmCare Mobile App - Quick Start Guide

This is a public demo version of the FarmCare mobile app showcasing modern Flutter development practices.

## 📋 Prerequisites

- **Flutter SDK**: 3.10.0 or higher
- **Dart**: 3.0.0 or higher
- **Android Studio** (for Android development)
- **Xcode** (for iOS development, macOS only)
- **VS Code** (recommended) with Flutter extension

## ⚡ Quick Setup

### 1. Clone and Setup
```bash
# Clone the repository
git clone https://github.com/your-username/farmcare-mobile-public.git
cd farmcare-mobile-public

# Get dependencies
flutter pub get

# Check Flutter setup
flutter doctor
```

### 2. Configure API Endpoints
Edit `lib/config/app_config.dart`:
```dart
static String get apiBaseUrl {
  return 'https://your-api-domain.com/api';  // Replace with your API
}
```

### 3. Add API Keys

#### Google Maps (Required for location features)
- Get API key from [Google Cloud Console](https://console.cloud.google.com/)
- Update `android/app/src/main/AndroidManifest.xml`:
```xml
<meta-data
    android:name="com.google.android.geo.API_KEY"
    android:value="your_google_maps_api_key_here" />
```

#### PayStack (Required for payments)
- Get keys from [PayStack Dashboard](https://dashboard.paystack.com/)
- Update `lib/config/app_config.dart`:
```dart
static const String paystackPublicKey = 'pk_test_your_key_here';
```

### 4. Run the App
```bash
# List available devices
flutter devices

# Run on connected device/emulator
flutter run

# Run in debug mode with hot reload
flutter run --debug

# Run on specific device
flutter run -d device_id
```

## 🛠 Development Setup

### Environment Configuration
Create different configurations for development and production:

```dart
// lib/config/app_config.dart
static String get apiBaseUrl {
  if (kDebugMode) {
    // Development API
    if (Platform.isAndroid) {
      return 'http://10.0.2.2:8000/api';  // Android Emulator
    }
    return 'http://127.0.0.1:8000/api';   // iOS Simulator
  }
  
  // Production API
  return 'https://your-production-api.com/api';
}
```

### Code Generation (if needed)
```bash
# Generate model classes, mocks, etc.
flutter packages pub run build_runner build

# Watch for changes and regenerate
flutter packages pub run build_runner watch
```

## 🧪 Testing

### Unit Tests
```bash
# Run all tests
flutter test

# Run with coverage
flutter test --coverage

# Generate HTML coverage report
genhtml coverage/lcov.info -o coverage/html
open coverage/html/index.html
```

### Integration Tests
```bash
# Run integration tests
flutter test integration_test/

# Run on specific device
flutter test integration_test/ -d device_id
```

## 📱 Building for Release

### Android
```bash
# Generate keystore (first time only)
keytool -genkey -v -keystore ~/farmcare-release-key.keystore -keyalg RSA -keysize 2048 -validity 10000 -alias farmcare

# Build APK
flutter build apk --release

# Build App Bundle (recommended for Google Play)
flutter build appbundle --release
```

### iOS
```bash
# Build for iOS
flutter build ios --release

# Build IPA (requires Xcode)
flutter build ipa --release
```

## 🔧 Common Issues & Solutions

### 1. API Connection Issues
```dart
// Check if API is reachable
final isHealthy = await apiClient.healthCheck();
if (!isHealthy) {
  print('API is not reachable');
}
```

### 2. Location Permissions
Add to `android/app/src/main/AndroidManifest.xml`:
```xml
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>
```

### 3. Network Security (Android)
For HTTP APIs in production, add to `android/app/src/main/AndroidManifest.xml`:
```xml
<application android:usesCleartextTraffic="true">
```

### 4. Flutter Doctor Issues
```bash
# Accept Android licenses
flutter doctor --android-licenses

# Install missing dependencies
flutter doctor
```

## 📂 Project Structure Guide

```
lib/
├── config/           # App configuration
├── models/           # Data models
├── providers/        # State management
├── screens/          # UI screens
│   ├── farmer/       # Farmer features
│   ├── supplies/     # Marketplace
│   └── orders/       # Order management
├── services/         # API & business logic
├── widgets/          # Reusable components
└── styles/           # Themes & styling
```

## 🔍 Key Features to Explore

### 1. Authentication Flow
- Phone number registration with OTP
- JWT token management with auto-refresh
- Secure storage of credentials

### 2. State Management
- Provider pattern implementation
- Reactive UI updates
- Clean separation of business logic

### 3. API Integration
- RESTful API client with Dio
- Automatic error handling and retry
- Request/response interceptors

### 4. Payment Integration
- PayStack mobile payments
- Order creation and verification
- Payment history tracking

### 5. Maps & Location
- Google Maps integration
- Location picker for farms
- GPS and geocoding services

## 📖 Learning Resources

- [Flutter Documentation](https://docs.flutter.dev/)
- [Dart Language Tour](https://dart.dev/guides/language/language-tour)
- [Provider State Management](https://pub.dev/packages/provider)
- [Dio HTTP Client](https://pub.dev/packages/dio)
- [Google Maps Flutter](https://pub.dev/packages/google_maps_flutter)

## 🤝 Contributing

This is a demo project showcasing Flutter best practices. Key patterns demonstrated:

1. **Clean Architecture**: Separated concerns with clear layers
2. **State Management**: Provider pattern with reactive updates
3. **Error Handling**: Comprehensive error handling throughout
4. **Testing**: Unit and integration test examples
5. **Performance**: Optimized widgets and network requests

## 📞 Support

For production deployment:
- Set up proper CI/CD pipelines
- Configure crash reporting (Firebase Crashlytics)
- Add analytics tracking
- Set up push notifications
- Implement proper security measures

## 🚀 Next Steps

1. **Replace Placeholder APIs**: Update all API endpoints and keys
2. **Customize Branding**: Update colors, fonts, and app icons
3. **Add Features**: Implement additional business logic
4. **Set up Analytics**: Add user behavior tracking
5. **Deploy**: Publish to App Store and Google Play

---

**Happy Coding!** 🎉

This demo showcases professional Flutter development patterns. Use it as a foundation for your own agricultural or marketplace applications.