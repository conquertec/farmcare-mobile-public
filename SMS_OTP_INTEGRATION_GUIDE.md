# 📱 SMS/OTP Integration Guide

This comprehensive guide covers SMS and OTP (One-Time Password) integration in the FarmCare mobile application for secure phone-based authentication.

## 📋 Table of Contents

1. [Overview](#overview)
2. [Prerequisites](#prerequisites)
3. [Setup and Configuration](#setup-and-configuration)
4. [Implementation](#implementation)
5. [Security Considerations](#security-considerations)
6. [Testing](#testing)
7. [Troubleshooting](#troubleshooting)
8. [Best Practices](#best-practices)

---

## 🎯 Overview

SMS/OTP integration provides secure authentication for FarmCare:
- **Phone Verification** - Verify user phone numbers during registration
- **Two-Factor Authentication** - Additional security layer
- **Password Reset** - Secure password recovery
- **Transaction Confirmation** - Verify important actions
- **Regional Support** - Works across Ghana and West Africa

### SMS/OTP Architecture
```
Mobile App → Backend API → SMS Provider → User's Phone → Verification Code Entry
```

---

## 🔧 Prerequisites

### Recommended SMS Providers for Ghana

1. **Arkesel** (Recommended for Ghana)
   - Local Ghanaian provider
   - Good delivery rates
   - Competitive pricing
   - Easy API integration

2. **Africa's Talking**
   - Pan-African coverage
   - Reliable delivery
   - Developer-friendly API
   - Good documentation

3. **Twilio**
   - Global coverage
   - Premium service
   - Higher costs
   - Excellent reliability

### Required Setup
- SMS provider account and API credentials
- Backend API for OTP generation and verification
- Phone number validation
- Rate limiting and security measures

---

## ⚙️ Setup and Configuration

### 1. Arkesel Setup (Recommended for Ghana)

#### Create Account and Get Credentials
```bash
# 1. Visit https://developers.arkesel.com
# 2. Create developer account
# 3. Get API key from dashboard
# 4. Note your sender ID (e.g., "FarmCare")
# 5. Add funding to your account for SMS credits
```

#### Configure App Settings
```dart
// lib/config/app_config.dart
class AppConfig {
  // SMS Configuration
  static const String smsProvider = 'arkesel';  // arkesel, africas_talking, twilio
  
  // Arkesel Configuration
  static const String arkeselApiKey = kDebugMode 
      ? 'your_arkesel_test_api_key_here'
      : 'your_arkesel_live_api_key_here';
  
  static const String arkeselSenderId = 'FarmCare';
  static const String arkeselBaseUrl = 'https://sms.arkesel.com/api/v2/sms';
  
  // OTP Configuration
  static const int otpLength = 6;
  static const int otpExpiryMinutes = 5;
  static const int maxOtpAttempts = 3;
  static const int resendCooldownSeconds = 60;
  
  // Phone number configuration
  static const String defaultCountryCode = '+233';  // Ghana
  static const List<String> supportedCountries = ['+233', '+234', '+254'];  // Ghana, Nigeria, Kenya
}
```

### 2. Backend API Configuration

#### OTP Generation Endpoint
```python
# Backend API endpoint example (Python/FastAPI)
from fastapi import APIRouter, HTTPException, Depends
import random
import redis
import requests
from datetime import datetime, timedelta

router = APIRouter()
redis_client = redis.Redis(host='localhost', port=6379, db=0)

@router.post("/auth/request-otp")
async def request_otp(phone: str, purpose: str = "verification"):
    # Validate phone number
    if not is_valid_phone(phone):
        raise HTTPException(status_code=400, detail="Invalid phone number")
    
    # Check rate limiting
    if is_rate_limited(phone):
        raise HTTPException(status_code=429, detail="Too many requests")
    
    # Generate OTP
    otp = generate_otp()
    
    # Store OTP in Redis with expiry
    redis_key = f"otp:{phone}:{purpose}"
    redis_client.setex(redis_key, 300, otp)  # 5 minutes expiry
    
    # Send SMS via Arkesel
    success = await send_sms_arkesel(phone, f"Your FarmCare verification code is: {otp}")
    
    if success:
        # Log attempt
        log_otp_attempt(phone, purpose)
        return {"status": "success", "message": "OTP sent successfully"}
    else:
        raise HTTPException(status_code=500, detail="Failed to send OTP")

def generate_otp(length: int = 6) -> str:
    return ''.join([str(random.randint(0, 9)) for _ in range(length)])

async def send_sms_arkesel(phone: str, message: str) -> bool:
    url = "https://sms.arkesel.com/api/v2/sms"
    headers = {
        "api-key": ARKESEL_API_KEY,
        "Content-Type": "application/json"
    }
    data = {
        "sender": "FarmCare",
        "message": message,
        "recipients": [phone]
    }
    
    try:
        response = requests.post(url, json=data, headers=headers)
        return response.status_code == 200
    except:
        return False
```

---

## 💻 Implementation

### 1. OTP Models

```dart
// lib/models/otp.dart
class OtpRequest {
  final String phone;
  final String purpose;
  final DateTime requestTime;

  OtpRequest({
    required this.phone,
    required this.purpose,
    required this.requestTime,
  });

  Map<String, dynamic> toJson() {
    return {
      'phone': phone,
      'purpose': purpose,
    };
  }
}

class OtpVerification {
  final String phone;
  final String code;
  final String purpose;

  OtpVerification({
    required this.phone,
    required this.code,
    required this.purpose,
  });

  Map<String, dynamic> toJson() {
    return {
      'phone': phone,
      'code': code,
      'purpose': purpose,
    };
  }
}

class OtpResponse {
  final bool success;
  final String message;
  final String? phone;
  final DateTime? nextAllowedRequest;

  OtpResponse({
    required this.success,
    required this.message,
    this.phone,
    this.nextAllowedRequest,
  });

  factory OtpResponse.fromJson(Map<String, dynamic> json) {
    return OtpResponse(
      success: json['status'] == 'success',
      message: json['message'],
      phone: json['phone'],
      nextAllowedRequest: json['next_allowed_request'] != null
          ? DateTime.parse(json['next_allowed_request'])
          : null,
    );
  }
}
```

### 2. Phone Number Validation

```dart
// lib/utils/phone_validator.dart
class PhoneValidator {
  static const Map<String, RegExp> countryPatterns = {
    '+233': RegExp(r'^\+233[0-9]{9}$'),  // Ghana: +233XXXXXXXXX
    '+234': RegExp(r'^\+234[0-9]{10}$'), // Nigeria: +234XXXXXXXXXX
    '+254': RegExp(r'^\+254[0-9]{9}$'),  // Kenya: +254XXXXXXXXX
  };

  /// Validate phone number format
  static bool isValidPhone(String phone) {
    if (phone.isEmpty) return false;

    // Check against supported country patterns
    for (var entry in countryPatterns.entries) {
      if (phone.startsWith(entry.key)) {
        return entry.value.hasMatch(phone);
      }
    }

    return false;
  }

  /// Format phone number to international format
  static String formatPhone(String phone, {String defaultCountryCode = '+233'}) {
    // Remove all non-digit characters
    String digitsOnly = phone.replaceAll(RegExp(r'[^\d]'), '');

    // Handle different input formats
    if (digitsOnly.startsWith('233')) {
      return '+$digitsOnly';
    } else if (digitsOnly.startsWith('0')) {
      return '$defaultCountryCode${digitsOnly.substring(1)}';
    } else if (digitsOnly.length == 9) {
      return '$defaultCountryCode$digitsOnly';
    }

    return phone; // Return as-is if can't format
  }

  /// Get country code from phone number
  static String? getCountryCode(String phone) {
    for (var countryCode in countryPatterns.keys) {
      if (phone.startsWith(countryCode)) {
        return countryCode;
      }
    }
    return null;
  }

  /// Get display format for phone number
  static String getDisplayFormat(String phone) {
    if (phone.startsWith('+233')) {
      // Ghana: +233 24 123 4567
      final digits = phone.substring(4);
      if (digits.length >= 9) {
        return '+233 ${digits.substring(0, 2)} ${digits.substring(2, 5)} ${digits.substring(5)}';
      }
    }
    
    return phone; // Return as-is if can't format
  }
}
```

### 3. OTP Service

```dart
// lib/services/otp_service.dart
import 'dart:convert';
import 'dart:async';
import 'package:http/http.dart' as http;
import 'package:shared_preferences/shared_preferences.dart';
import '../config/app_config.dart';
import '../models/otp.dart';
import '../utils/phone_validator.dart';
import '../services/api_client.dart';

class OtpService {
  final ApiClient _apiClient = ApiClient();
  Timer? _resendTimer;
  int _resendCountdown = 0;

  /// Request OTP for phone verification
  Future<OtpResponse> requestOtp(String phone, {String purpose = 'verification'}) async {
    try {
      // Validate phone number
      if (!PhoneValidator.isValidPhone(phone)) {
        return OtpResponse(
          success: false,
          message: 'Invalid phone number format',
        );
      }

      // Check if user can request OTP (rate limiting)
      if (await _isRateLimited(phone)) {
        final nextAllowed = await _getNextAllowedRequest(phone);
        return OtpResponse(
          success: false,
          message: 'Please wait before requesting another OTP',
          nextAllowedRequest: nextAllowed,
        );
      }

      final request = OtpRequest(
        phone: phone,
        purpose: purpose,
        requestTime: DateTime.now(),
      );

      final response = await _apiClient.post('/auth/request-otp', data: request.toJson());

      if (response.statusCode == 200) {
        // Store request timestamp for rate limiting
        await _storeOtpRequestTime(phone);
        _startResendTimer();

        final otpResponse = OtpResponse.fromJson(response.data);
        return otpResponse;
      } else {
        return OtpResponse(
          success: false,
          message: response.data['message'] ?? 'Failed to send OTP',
        );
      }
    } catch (e) {
      return OtpResponse(
        success: false,
        message: 'Network error: ${e.toString()}',
      );
    }
  }

  /// Verify OTP code
  Future<OtpResponse> verifyOtp(String phone, String code, {String purpose = 'verification'}) async {
    try {
      if (code.length != AppConfig.otpLength) {
        return OtpResponse(
          success: false,
          message: 'Invalid OTP code length',
        );
      }

      final verification = OtpVerification(
        phone: phone,
        code: code,
        purpose: purpose,
      );

      final response = await _apiClient.post('/auth/verify-otp', data: verification.toJson());

      final otpResponse = OtpResponse.fromJson(response.data);
      
      if (otpResponse.success) {
        // Clear rate limiting data on successful verification
        await _clearRateLimitData(phone);
      }

      return otpResponse;
    } catch (e) {
      return OtpResponse(
        success: false,
        message: 'Verification failed: ${e.toString()}',
      );
    }
  }

  /// Check if user can request OTP (rate limiting)
  Future<bool> _isRateLimited(String phone) async {
    try {
      final prefs = await SharedPreferences.getInstance();
      final key = 'otp_last_request_$phone';
      final lastRequestTime = prefs.getInt(key);

      if (lastRequestTime != null) {
        final lastRequest = DateTime.fromMillisecondsSinceEpoch(lastRequestTime);
        final now = DateTime.now();
        final difference = now.difference(lastRequest).inSeconds;

        return difference < AppConfig.resendCooldownSeconds;
      }

      return false;
    } catch (e) {
      return false;
    }
  }

  /// Get next allowed request time
  Future<DateTime?> _getNextAllowedRequest(String phone) async {
    try {
      final prefs = await SharedPreferences.getInstance();
      final key = 'otp_last_request_$phone';
      final lastRequestTime = prefs.getInt(key);

      if (lastRequestTime != null) {
        final lastRequest = DateTime.fromMillisecondsSinceEpoch(lastRequestTime);
        return lastRequest.add(Duration(seconds: AppConfig.resendCooldownSeconds));
      }

      return null;
    } catch (e) {
      return null;
    }
  }

  /// Store OTP request timestamp
  Future<void> _storeOtpRequestTime(String phone) async {
    try {
      final prefs = await SharedPreferences.getInstance();
      final key = 'otp_last_request_$phone';
      await prefs.setInt(key, DateTime.now().millisecondsSinceEpoch);
    } catch (e) {
      debugPrint('Error storing OTP request time: $e');
    }
  }

  /// Clear rate limiting data
  Future<void> _clearRateLimitData(String phone) async {
    try {
      final prefs = await SharedPreferences.getInstance();
      final key = 'otp_last_request_$phone';
      await prefs.remove(key);
    } catch (e) {
      debugPrint('Error clearing rate limit data: $e');
    }
  }

  /// Start resend countdown timer
  void _startResendTimer() {
    _resendCountdown = AppConfig.resendCooldownSeconds;
    _resendTimer?.cancel();
    
    _resendTimer = Timer.periodic(Duration(seconds: 1), (timer) {
      _resendCountdown--;
      if (_resendCountdown <= 0) {
        timer.cancel();
      }
    });
  }

  /// Get resend countdown seconds
  int get resendCountdown => _resendCountdown;

  /// Check if resend is available
  bool get canResend => _resendCountdown <= 0;

  /// Dispose timers
  void dispose() {
    _resendTimer?.cancel();
  }
}
```

### 4. Phone Input Widget

```dart
// lib/widgets/phone_input_widget.dart
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';
import '../config/app_config.dart';
import '../utils/phone_validator.dart';

class PhoneInputWidget extends StatefulWidget {
  final Function(String) onPhoneChanged;
  final String? initialValue;
  final String? errorText;
  final bool enabled;

  const PhoneInputWidget({
    Key? key,
    required this.onPhoneChanged,
    this.initialValue,
    this.errorText,
    this.enabled = true,
  }) : super(key: key);

  @override
  State<PhoneInputWidget> createState() => _PhoneInputWidgetState();
}

class _PhoneInputWidgetState extends State<PhoneInputWidget> {
  late TextEditingController _controller;
  String _selectedCountryCode = AppConfig.defaultCountryCode;
  
  @override
  void initState() {
    super.initState();
    _controller = TextEditingController();
    
    if (widget.initialValue != null) {
      final countryCode = PhoneValidator.getCountryCode(widget.initialValue!);
      if (countryCode != null) {
        _selectedCountryCode = countryCode;
        _controller.text = widget.initialValue!.replaceFirst(countryCode, '');
      }
    }
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      crossAxisAlignment: CrossAxisAlignment.start,
      children: [
        Row(
          children: [
            // Country code dropdown
            Container(
              padding: EdgeInsets.symmetric(horizontal: 12, vertical: 4),
              decoration: BoxDecoration(
                border: Border.all(color: Colors.grey.shade300),
                borderRadius: BorderRadius.circular(8),
              ),
              child: DropdownButtonHideUnderline(
                child: DropdownButton<String>(
                  value: _selectedCountryCode,
                  items: AppConfig.supportedCountries.map((country) {
                    return DropdownMenuItem(
                      value: country,
                      child: Text(country, style: TextStyle(fontWeight: FontWeight.w500)),
                    );
                  }).toList(),
                  onChanged: widget.enabled ? (value) {
                    if (value != null) {
                      setState(() {
                        _selectedCountryCode = value;
                      });
                      _updatePhoneNumber();
                    }
                  } : null,
                ),
              ),
            ),
            SizedBox(width: 12),
            // Phone number input
            Expanded(
              child: TextFormField(
                controller: _controller,
                enabled: widget.enabled,
                keyboardType: TextInputType.phone,
                inputFormatters: [
                  FilteringTextInputFormatter.digitsOnly,
                  LengthLimitingTextInputFormatter(10),
                ],
                decoration: InputDecoration(
                  labelText: 'Phone Number',
                  hintText: _getPlaceholder(),
                  prefixIcon: Icon(Icons.phone, color: Colors.green),
                  border: OutlineInputBorder(
                    borderRadius: BorderRadius.circular(8),
                  ),
                  focusedBorder: OutlineInputBorder(
                    borderSide: BorderSide(color: Colors.green, width: 2),
                    borderRadius: BorderRadius.circular(8),
                  ),
                  errorText: widget.errorText,
                ),
                onChanged: (value) => _updatePhoneNumber(),
              ),
            ),
          ],
        ),
        SizedBox(height: 8),
        Text(
          _getFormattedPhone(),
          style: TextStyle(
            fontSize: 12,
            color: Colors.grey.shade600,
            fontStyle: FontStyle.italic,
          ),
        ),
      ],
    );
  }

  String _getPlaceholder() {
    switch (_selectedCountryCode) {
      case '+233':
        return '241234567';
      case '+234':
        return '8012345678';
      case '+254':
        return '712345678';
      default:
        return 'Phone number';
    }
  }

  String _getFormattedPhone() {
    final phone = _selectedCountryCode + _controller.text;
    return PhoneValidator.getDisplayFormat(phone);
  }

  void _updatePhoneNumber() {
    final fullPhone = _selectedCountryCode + _controller.text;
    widget.onPhoneChanged(fullPhone);
  }

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }
}
```

### 5. OTP Verification Widget

```dart
// lib/widgets/otp_verification_widget.dart
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';
import '../config/app_config.dart';
import '../services/otp_service.dart';

class OtpVerificationWidget extends StatefulWidget {
  final String phone;
  final Function(bool) onVerificationComplete;
  final String purpose;

  const OtpVerificationWidget({
    Key? key,
    required this.phone,
    required this.onVerificationComplete,
    this.purpose = 'verification',
  }) : super(key: key);

  @override
  State<OtpVerificationWidget> createState() => _OtpVerificationWidgetState();
}

class _OtpVerificationWidgetState extends State<OtpVerificationWidget> {
  final List<TextEditingController> _controllers = [];
  final List<FocusNode> _focusNodes = [];
  final OtpService _otpService = OtpService();
  
  bool _isVerifying = false;
  String? _errorMessage;

  @override
  void initState() {
    super.initState();
    
    for (int i = 0; i < AppConfig.otpLength; i++) {
      _controllers.add(TextEditingController());
      _focusNodes.add(FocusNode());
    }
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Text(
          'Enter verification code sent to',
          style: TextStyle(fontSize: 16),
        ),
        SizedBox(height: 8),
        Text(
          widget.phone,
          style: TextStyle(fontSize: 18, fontWeight: FontWeight.bold),
        ),
        SizedBox(height: 24),
        
        // OTP Input Fields
        Row(
          mainAxisAlignment: MainAxisAlignment.spaceEvenly,
          children: List.generate(AppConfig.otpLength, (index) => _buildOtpField(index)),
        ),
        
        if (_errorMessage != null) ...[
          SizedBox(height: 16),
          Text(
            _errorMessage!,
            style: TextStyle(color: Colors.red),
            textAlign: TextAlign.center,
          ),
        ],
        
        SizedBox(height: 24),
        
        // Verify Button
        SizedBox(
          width: double.infinity,
          height: 50,
          child: ElevatedButton(
            onPressed: _isVerifying ? null : _verifyOtp,
            style: ElevatedButton.styleFrom(
              backgroundColor: Colors.green,
              shape: RoundedRectangleBorder(
                borderRadius: BorderRadius.circular(8),
              ),
            ),
            child: _isVerifying
                ? CircularProgressIndicator(color: Colors.white)
                : Text(
                    'Verify',
                    style: TextStyle(fontSize: 18, fontWeight: FontWeight.bold),
                  ),
          ),
        ),
        
        SizedBox(height: 16),
        
        // Resend OTP
        _buildResendSection(),
      ],
    );
  }

  Widget _buildOtpField(int index) {
    return Container(
      width: 50,
      child: TextFormField(
        controller: _controllers[index],
        focusNode: _focusNodes[index],
        textAlign: TextAlign.center,
        keyboardType: TextInputType.number,
        maxLength: 1,
        inputFormatters: [FilteringTextInputFormatter.digitsOnly],
        decoration: InputDecoration(
          counterText: '',
          border: OutlineInputBorder(
            borderRadius: BorderRadius.circular(8),
          ),
          focusedBorder: OutlineInputBorder(
            borderSide: BorderSide(color: Colors.green, width: 2),
            borderRadius: BorderRadius.circular(8),
          ),
        ),
        onChanged: (value) => _onDigitChanged(index, value),
        onTap: () => _controllers[index].selectAll(),
      ),
    );
  }

  Widget _buildResendSection() {
    return Row(
      mainAxisAlignment: MainAxisAlignment.center,
      children: [
        Text("Didn't receive code? "),
        if (_otpService.canResend)
          GestureDetector(
            onTap: _resendOtp,
            child: Text(
              'Resend',
              style: TextStyle(
                color: Colors.green,
                fontWeight: FontWeight.bold,
                decoration: TextDecoration.underline,
              ),
            ),
          )
        else
          Text(
            'Resend in ${_otpService.resendCountdown}s',
            style: TextStyle(color: Colors.grey),
          ),
      ],
    );
  }

  void _onDigitChanged(int index, String value) {
    if (value.isNotEmpty) {
      // Move to next field
      if (index < AppConfig.otpLength - 1) {
        FocusScope.of(context).requestFocus(_focusNodes[index + 1]);
      } else {
        // Last digit entered, try to verify
        FocusScope.of(context).unfocus();
        _verifyOtp();
      }
    } else {
      // Move to previous field
      if (index > 0) {
        FocusScope.of(context).requestFocus(_focusNodes[index - 1]);
      }
    }
    
    // Clear error when user starts typing
    if (_errorMessage != null) {
      setState(() {
        _errorMessage = null;
      });
    }
  }

  Future<void> _verifyOtp() async {
    final code = _controllers.map((c) => c.text).join();
    
    if (code.length != AppConfig.otpLength) {
      setState(() {
        _errorMessage = 'Please enter complete verification code';
      });
      return;
    }

    setState(() {
      _isVerifying = true;
      _errorMessage = null;
    });

    try {
      final result = await _otpService.verifyOtp(widget.phone, code, purpose: widget.purpose);
      
      setState(() {
        _isVerifying = false;
      });

      if (result.success) {
        widget.onVerificationComplete(true);
      } else {
        setState(() {
          _errorMessage = result.message;
        });
        _clearFields();
      }
    } catch (e) {
      setState(() {
        _isVerifying = false;
        _errorMessage = 'Verification failed. Please try again.';
      });
      _clearFields();
    }
  }

  Future<void> _resendOtp() async {
    try {
      final result = await _otpService.requestOtp(widget.phone, purpose: widget.purpose);
      
      if (result.success) {
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(
            content: Text('Verification code sent'),
            backgroundColor: Colors.green,
          ),
        );
        _clearFields();
      } else {
        setState(() {
          _errorMessage = result.message;
        });
      }
    } catch (e) {
      setState(() {
        _errorMessage = 'Failed to resend code. Please try again.';
      });
    }
  }

  void _clearFields() {
    for (var controller in _controllers) {
      controller.clear();
    }
    FocusScope.of(context).requestFocus(_focusNodes[0]);
  }

  @override
  void dispose() {
    for (var controller in _controllers) {
      controller.dispose();
    }
    for (var node in _focusNodes) {
      node.dispose();
    }
    _otpService.dispose();
    super.dispose();
  }
}
```

---

This SMS/OTP integration guide provides complete phone verification functionality for the FarmCare application, with support for multiple SMS providers and robust security measures.