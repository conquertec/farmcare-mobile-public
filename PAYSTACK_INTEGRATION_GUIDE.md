# 💳 PayStack Integration Guide

This comprehensive guide covers PayStack payment integration in the FarmCare mobile application, including setup, implementation patterns, testing, and troubleshooting.

## 📋 Table of Contents

1. [Overview](#overview)
2. [Prerequisites](#prerequisites)
3. [Setup and Configuration](#setup-and-configuration)
4. [Implementation](#implementation)
5. [Testing](#testing)
6. [Security Considerations](#security-considerations)
7. [Troubleshooting](#troubleshooting)
8. [Best Practices](#best-practices)

---

## 🎯 Overview

PayStack is integrated to handle all payment processing in the FarmCare app, including:
- **Supply Orders** - Agricultural product purchases
- **Farm Services** - Professional farming services
- **Subscription Fees** - Premium feature access
- **Marketplace Transactions** - Farmer-to-buyer payments

### Payment Flow Architecture
```
Mobile App → PayStack SDK → PayStack API → Backend Verification → Order Completion
```

---

## 🔧 Prerequisites

### Required Accounts
1. **PayStack Account** 
   - Sign up at [paystack.com](https://paystack.com)
   - Complete business verification
   - Obtain API keys

2. **Mobile Development Setup**
   - Flutter SDK 3.10.0+
   - PayStack Flutter plugin
   - Backend API for transaction verification

### Required Information
- Business registration details
- Bank account for settlements
- Valid identification documents
- Business address and contact information

---

## ⚙️ Setup and Configuration

### 1. PayStack Dashboard Setup

#### Create PayStack Account
```bash
# Visit https://dashboard.paystack.co/signup
# Complete business registration
# Verify business documents
# Set up bank account for settlements
```

#### Get API Keys
```javascript
// Navigate to Settings > API Keys & Webhooks
// Copy the following keys:

// Test Keys (for development)
Public Key: pk_test_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
Secret Key: sk_test_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

// Live Keys (for production)
Public Key: pk_live_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
Secret Key: sk_live_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

#### Configure Webhooks
```javascript
// Webhook URL: https://your-backend-api.com/webhooks/paystack
// Events to subscribe to:
- charge.success
- charge.failed
- transfer.success
- transfer.failed
```

### 2. Flutter App Configuration

#### Add PayStack Dependency
```yaml
# pubspec.yaml
dependencies:
  flutter_paystack: ^1.0.7
  http: ^0.13.5
  crypto: ^3.0.2
```

#### Configure App Settings
```dart
// lib/config/app_config.dart
class AppConfig {
  // PayStack Configuration
  static const String paystackPublicKey = kDebugMode 
      ? 'pk_test_your_test_key_here'
      : 'pk_live_your_live_key_here';
  
  static String get paystackSecretKey {
    // Never expose secret key in mobile app
    // This should only be used in backend
    throw Exception('Secret key should not be used in mobile app');
  }
  
  static const String currency = 'GHS';  // Ghana Cedis
  static const String countryCode = 'GH';
}
```

#### Initialize PayStack Plugin
```dart
// lib/services/paystack_service.dart
import 'package:flutter_paystack/flutter_paystack.dart';

class PaystackService {
  static final PaystackPlugin _plugin = PaystackPlugin();
  
  static Future<void> initialize() async {
    await _plugin.initialize(publicKey: AppConfig.paystackPublicKey);
  }
}

// lib/main.dart
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  
  // Initialize PayStack
  await PaystackService.initialize();
  
  runApp(MyApp());
}
```

### 3. Android Configuration

#### Update AndroidManifest.xml
```xml
<!-- android/app/src/main/AndroidManifest.xml -->
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <application>
        <!-- PayStack Configuration -->
        <meta-data
            android:name="co.paystack.android.PublicKey"
            android:value="pk_test_your_paystack_public_key_here" />
            
        <!-- Network Security Config -->
        <meta-data 
            android:name="android.net.usesCleartextTraffic" 
            android:value="false" />
    </application>
    
    <!-- Required Permissions -->
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
</manifest>
```

### 4. iOS Configuration

#### Update Info.plist
```xml
<!-- ios/Runner/Info.plist -->
<dict>
    <!-- PayStack Configuration -->
    <key>PaystackPublicKey</key>
    <string>pk_test_your_paystack_public_key_here</string>
    
    <!-- Allow HTTP in development -->
    <key>NSAppTransportSecurity</key>
    <dict>
        <key>NSExceptionDomains</key>
        <dict>
            <key>paystack.co</key>
            <dict>
                <key>NSExceptionRequiresForwardSecrecy</key>
                <false/>
                <key>NSExceptionMinimumTLSVersion</key>
                <string>TLSv1.0</string>
                <key>NSIncludesSubdomains</key>
                <true/>
            </dict>
        </dict>
    </dict>
</dict>
```

---

## 💻 Implementation

### 1. Core PayStack Service

```dart
// lib/services/paystack_service.dart
import 'dart:convert';
import 'dart:math';
import 'package:flutter_paystack/flutter_paystack.dart';
import 'package:http/http.dart' as http;
import '../config/app_config.dart';
import '../models/payment.dart';

class PaystackService {
  static final PaystackPlugin _plugin = PaystackPlugin();
  
  /// Initialize PayStack with public key
  static Future<void> initialize() async {
    await _plugin.initialize(publicKey: AppConfig.paystackPublicKey);
  }
  
  /// Process payment for an order
  Future<PaymentResult> processPayment({
    required String email,
    required double amount,
    required String orderId,
    String? customerPhone,
    Map<String, String>? metadata,
  }) async {
    try {
      // 1. Generate unique reference
      final reference = _generateReference(orderId);
      
      // 2. Create charge object
      final charge = Charge()
        ..amount = (amount * 100).round() // Convert to kobo/pesewas
        ..currency = AppConfig.currency
        ..reference = reference
        ..email = email
        ..putCustomField('order_id', orderId)
        ..putMetaData('order_id', orderId);
      
      // Add phone number if provided
      if (customerPhone != null) {
        charge.putCustomField('phone', customerPhone);
      }
      
      // Add metadata
      if (metadata != null) {
        metadata.forEach((key, value) {
          charge.putMetaData(key, value);
        });
      }
      
      // 3. Process charge
      final CheckoutResponse response = await _plugin.checkout(
        context,
        method: CheckoutMethod.card,
        charge: charge,
      );
      
      // 4. Handle response
      if (response.status && response.reference != null) {
        // Verify payment on backend
        final verified = await _verifyPayment(response.reference!);
        
        return PaymentResult(
          success: verified,
          reference: response.reference!,
          message: verified ? 'Payment successful' : 'Payment verification failed',
        );
      } else {
        return PaymentResult(
          success: false,
          reference: reference,
          message: response.message ?? 'Payment failed',
        );
      }
    } catch (e) {
      return PaymentResult(
        success: false,
        reference: '',
        message: 'Payment error: ${e.toString()}',
      );
    }
  }
  
  /// Generate unique payment reference
  String _generateReference(String orderId) {
    final timestamp = DateTime.now().millisecondsSinceEpoch;
    final random = Random().nextInt(9999);
    return 'FC_${orderId}_${timestamp}_$random';
  }
  
  /// Verify payment with backend
  Future<bool> _verifyPayment(String reference) async {
    try {
      final response = await http.post(
        Uri.parse('${AppConfig.apiBaseUrl}/payments/verify/$reference'),
        headers: {
          'Content-Type': 'application/json',
          'Authorization': 'Bearer ${await _getAuthToken()}',
        },
      );
      
      if (response.statusCode == 200) {
        final data = json.decode(response.body);
        return data['status'] == 'success';
      }
      
      return false;
    } catch (e) {
      debugPrint('Payment verification error: $e');
      return false;
    }
  }
  
  /// Get authentication token
  Future<String> _getAuthToken() async {
    // Implementation depends on your auth service
    // Return stored JWT token
    return '';
  }
}
```

### 2. Payment Models

```dart
// lib/models/payment.dart
class PaymentResult {
  final bool success;
  final String reference;
  final String message;
  final PaymentData? data;

  PaymentResult({
    required this.success,
    required this.reference,
    required this.message,
    this.data,
  });
}

class PaymentData {
  final String id;
  final String orderId;
  final double amount;
  final String currency;
  final String status;
  final String method;
  final String? cardType;
  final String? cardLast4;
  final String? cardBank;
  final DateTime createdAt;
  final DateTime? paidAt;

  PaymentData({
    required this.id,
    required this.orderId,
    required this.amount,
    required this.currency,
    required this.status,
    required this.method,
    this.cardType,
    this.cardLast4,
    this.cardBank,
    required this.createdAt,
    this.paidAt,
  });

  factory PaymentData.fromJson(Map<String, dynamic> json) {
    return PaymentData(
      id: json['id'].toString(),
      orderId: json['order_id'].toString(),
      amount: double.parse(json['amount'].toString()),
      currency: json['currency'],
      status: json['status'],
      method: json['method'],
      cardType: json['card_type'],
      cardLast4: json['card_last4'],
      cardBank: json['card_bank'],
      createdAt: DateTime.parse(json['created_at']),
      paidAt: json['paid_at'] != null ? DateTime.parse(json['paid_at']) : null,
    );
  }
}
```

### 3. Payment UI Implementation

```dart
// lib/screens/supplies/payment_page.dart
import 'package:flutter/material.dart';
import '../../services/paystack_service.dart';
import '../../models/order.dart';
import '../../models/payment.dart';

class PaymentPage extends StatefulWidget {
  final Order order;
  
  const PaymentPage({Key? key, required this.order}) : super(key: key);

  @override
  State<PaymentPage> createState() => _PaymentPageState();
}

class _PaymentPageState extends State<PaymentPage> {
  final PaystackService _paystackService = PaystackService();
  bool _isProcessing = false;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('Payment'),
        backgroundColor: Colors.green,
      ),
      body: Padding(
        padding: EdgeInsets.all(16.0),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            _buildOrderSummary(),
            SizedBox(height: 24),
            _buildPaymentMethods(),
            Spacer(),
            _buildPayButton(),
          ],
        ),
      ),
    );
  }

  Widget _buildOrderSummary() {
    return Card(
      child: Padding(
        padding: EdgeInsets.all(16.0),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Text(
              'Order Summary',
              style: TextStyle(fontSize: 18, fontWeight: FontWeight.bold),
            ),
            SizedBox(height: 8),
            Row(
              mainAxisAlignment: MainAxisAlignment.spaceBetween,
              children: [
                Text('Order #${widget.order.orderNumber}'),
                Text('${widget.order.itemsCount} items'),
              ],
            ),
            SizedBox(height: 8),
            Row(
              mainAxisAlignment: MainAxisAlignment.spaceBetween,
              children: [
                Text(
                  'Total Amount',
                  style: TextStyle(fontSize: 16, fontWeight: FontWeight.bold),
                ),
                Text(
                  'GHS ${widget.order.totalAmount.toStringAsFixed(2)}',
                  style: TextStyle(fontSize: 16, fontWeight: FontWeight.bold),
                ),
              ],
            ),
          ],
        ),
      ),
    );
  }

  Widget _buildPaymentMethods() {
    return Card(
      child: Padding(
        padding: EdgeInsets.all(16.0),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Text(
              'Payment Method',
              style: TextStyle(fontSize: 18, fontWeight: FontWeight.bold),
            ),
            SizedBox(height: 16),
            _buildPaymentOption(
              icon: Icons.credit_card,
              title: 'Credit/Debit Card',
              subtitle: 'Pay with Visa, MasterCard, or Verve',
              selected: true,
            ),
            _buildPaymentOption(
              icon: Icons.account_balance,
              title: 'Bank Transfer',
              subtitle: 'Direct bank transfer',
              selected: false,
            ),
            _buildPaymentOption(
              icon: Icons.phone_android,
              title: 'Mobile Money',
              subtitle: 'MTN, AirtelTigo, Vodafone',
              selected: false,
            ),
          ],
        ),
      ),
    );
  }

  Widget _buildPaymentOption({
    required IconData icon,
    required String title,
    required String subtitle,
    required bool selected,
  }) {
    return Container(
      margin: EdgeInsets.only(bottom: 8),
      decoration: BoxDecoration(
        border: Border.all(
          color: selected ? Colors.green : Colors.grey.shade300,
          width: selected ? 2 : 1,
        ),
        borderRadius: BorderRadius.circular(8),
      ),
      child: ListTile(
        leading: Icon(icon, color: selected ? Colors.green : Colors.grey),
        title: Text(title),
        subtitle: Text(subtitle),
        trailing: selected ? Icon(Icons.check_circle, color: Colors.green) : null,
      ),
    );
  }

  Widget _buildPayButton() {
    return SizedBox(
      width: double.infinity,
      height: 56,
      child: ElevatedButton(
        onPressed: _isProcessing ? null : _processPayment,
        style: ElevatedButton.styleFrom(
          backgroundColor: Colors.green,
          shape: RoundedRectangleBorder(
            borderRadius: BorderRadius.circular(8),
          ),
        ),
        child: _isProcessing
            ? CircularProgressIndicator(color: Colors.white)
            : Text(
                'Pay GHS ${widget.order.totalAmount.toStringAsFixed(2)}',
                style: TextStyle(fontSize: 18, fontWeight: FontWeight.bold),
              ),
      ),
    );
  }

  Future<void> _processPayment() async {
    setState(() {
      _isProcessing = true;
    });

    try {
      // Get user email (from auth provider or user input)
      final userEmail = 'user@example.com'; // Replace with actual user email
      
      final result = await _paystackService.processPayment(
        email: userEmail,
        amount: widget.order.totalAmount,
        orderId: widget.order.id.toString(),
        metadata: {
          'customer_name': 'John Doe', // Replace with actual user name
          'order_type': 'supply_order',
        },
      );

      if (result.success) {
        _showPaymentSuccess(result);
      } else {
        _showPaymentError(result.message);
      }
    } catch (e) {
      _showPaymentError('Payment processing failed: ${e.toString()}');
    } finally {
      setState(() {
        _isProcessing = false;
      });
    }
  }

  void _showPaymentSuccess(PaymentResult result) {
    showDialog(
      context: context,
      barrierDismissible: false,
      builder: (BuildContext context) {
        return AlertDialog(
          icon: Icon(Icons.check_circle, color: Colors.green, size: 48),
          title: Text('Payment Successful'),
          content: Column(
            mainAxisSize: MainAxisSize.min,
            children: [
              Text('Your payment has been processed successfully.'),
              SizedBox(height: 8),
              Text(
                'Reference: ${result.reference}',
                style: TextStyle(fontSize: 12, color: Colors.grey),
              ),
            ],
          ),
          actions: [
            ElevatedButton(
              onPressed: () {
                Navigator.of(context).pop(); // Close dialog
                Navigator.of(context).pushReplacementNamed('/order-success');
              },
              child: Text('Continue'),
            ),
          ],
        );
      },
    );
  }

  void _showPaymentError(String message) {
    showDialog(
      context: context,
      builder: (BuildContext context) {
        return AlertDialog(
          icon: Icon(Icons.error, color: Colors.red, size: 48),
          title: Text('Payment Failed'),
          content: Text(message),
          actions: [
            TextButton(
              onPressed: () => Navigator.of(context).pop(),
              child: Text('OK'),
            ),
          ],
        );
      },
    );
  }
}
```

---

## 🧪 Testing

### 1. Test Cards for Development

```dart
// Test card numbers for PayStack testing
class TestCards {
  // Successful transactions
  static const String successfulVisa = '4084084084084081';
  static const String successfulMastercard = '5060666666666666666';
  static const String successfulVerve = '5061020000000000004';
  
  // Failed transactions
  static const String insufficientFunds = '4084084084084085';
  static const String invalidCard = '4084084084084083';
  
  // Test CVV and expiry
  static const String testCvv = '408';
  static const String testExpiry = '12/25';
  
  // Test PIN (for Verve cards)
  static const String testPin = '1111';
}
```

### 2. Unit Tests for PayStack Service

```dart
// test/services/paystack_service_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:mockito/mockito.dart';
import '../lib/services/paystack_service.dart';

void main() {
  group('PaystackService', () {
    late PaystackService service;

    setUp(() {
      service = PaystackService();
    });

    test('should generate unique payment reference', () {
      final ref1 = service.generateReference('123');
      final ref2 = service.generateReference('123');
      
      expect(ref1, isNot(equals(ref2)));
      expect(ref1, startsWith('FC_123_'));
    });

    test('should handle successful payment', () async {
      // Mock successful payment test
      // Implementation depends on your mocking strategy
    });

    test('should handle failed payment', () async {
      // Mock failed payment test
    });
  });
}
```

### 3. Widget Tests for Payment UI

```dart
// test/screens/payment_page_test.dart
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';
import '../lib/screens/supplies/payment_page.dart';
import '../lib/models/order.dart';

void main() {
  testWidgets('PaymentPage displays order summary', (tester) async {
    final order = Order(
      id: 1,
      orderNumber: 'ORD-123',
      totalAmount: 150.50,
      itemsCount: 3,
    );

    await tester.pumpWidget(
      MaterialApp(
        home: PaymentPage(order: order),
      ),
    );

    expect(find.text('Order #ORD-123'), findsOneWidget);
    expect(find.text('GHS 150.50'), findsOneWidget);
    expect(find.text('3 items'), findsOneWidget);
  });
}
```

---

## 🔒 Security Considerations

### 1. Key Management
```dart
// ✅ Good: Use environment-based keys
static const String paystackPublicKey = kDebugMode 
    ? 'pk_test_xxxxxx'  // Test key for development
    : 'pk_live_xxxxxx'; // Live key for production

// ❌ Bad: Hardcoded live keys
static const String paystackPublicKey = 'pk_live_real_key'; // Never do this
```

### 2. Payment Verification
```dart
// Always verify payments on backend
Future<bool> verifyPayment(String reference) async {
  // Make API call to your backend
  // Backend calls PayStack's verification endpoint
  // Never trust client-side verification alone
  return await ApiClient.verifyPayment(reference);
}
```

### 3. Error Handling
```dart
// Don't expose sensitive error details to users
try {
  final result = await processPayment();
} catch (e) {
  // Log detailed error for debugging
  debugPrint('Payment error: $e');
  
  // Show user-friendly message
  showError('Payment processing failed. Please try again.');
}
```

### 4. Data Protection
```dart
// Clear sensitive data after use
void clearPaymentData() {
  _cardNumber = null;
  _cvv = null;
  _pin = null;
  // Clear form fields
}

@override
void dispose() {
  clearPaymentData();
  super.dispose();
}
```

---

## 🔧 Troubleshooting

### Common Issues and Solutions

#### 1. "Public Key not set" Error
```dart
// Problem: PayStack not properly initialized
// Solution: Ensure initialize() is called before use

await PaystackService.initialize();
await _plugin.checkout(context, charge: charge);
```

#### 2. Payment Verification Fails
```dart
// Problem: Network issues or invalid reference
// Solution: Implement retry logic

Future<bool> verifyPaymentWithRetry(String reference, {int maxRetries = 3}) async {
  for (int i = 0; i < maxRetries; i++) {
    try {
      return await _verifyPayment(reference);
    } catch (e) {
      if (i == maxRetries - 1) rethrow;
      await Future.delayed(Duration(seconds: 2 * (i + 1)));
    }
  }
  return false;
}
```

#### 3. "Transaction not found" Error
```dart
// Problem: Reference mismatch between frontend and backend
// Solution: Use consistent reference generation

String generateReference(String orderId) {
  final timestamp = DateTime.now().millisecondsSinceEpoch;
  return 'FC_${orderId}_$timestamp';
}
```

#### 4. iOS Build Issues
```bash
# Problem: iOS build fails with PayStack
# Solution: Clean and rebuild

flutter clean
cd ios && pod install
cd ..
flutter build ios
```

#### 5. Android ProGuard Issues
```bash
# Add to android/app/proguard-rules.pro
-keep class co.paystack.android.** { *; }
-dontwarn co.paystack.android.**
```

### Debug Logging
```dart
// Enable detailed logging for debugging
class PaystackService {
  static const bool _debugMode = kDebugMode;
  
  void _log(String message) {
    if (_debugMode) {
      debugPrint('[PayStack] $message');
    }
  }
  
  Future<PaymentResult> processPayment(...) async {
    _log('Starting payment process for amount: $amount');
    
    try {
      // Payment logic
      _log('Payment successful: $reference');
    } catch (e) {
      _log('Payment failed: $e');
    }
  }
}
```

---

## 🎯 Best Practices

### 1. User Experience
- ✅ Show loading indicators during payment processing
- ✅ Provide clear error messages
- ✅ Allow users to retry failed payments
- ✅ Display payment confirmation with reference numbers

### 2. Error Handling
- ✅ Implement comprehensive try-catch blocks
- ✅ Provide fallback payment methods
- ✅ Log errors for debugging
- ✅ Show user-friendly error messages

### 3. Testing
- ✅ Test with various card types
- ✅ Test failure scenarios
- ✅ Test network interruptions
- ✅ Test on multiple devices

### 4. Performance
- ✅ Cache PayStack initialization
- ✅ Minimize API calls
- ✅ Implement timeout handling
- ✅ Optimize payment flow

### 5. Security
- ✅ Never store card details locally
- ✅ Always verify payments server-side
- ✅ Use HTTPS for all communications
- ✅ Implement proper session management

---

This PayStack integration guide provides everything needed to implement secure, reliable payment processing in the FarmCare mobile application. The implementation follows PayStack best practices and Flutter development standards.