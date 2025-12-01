# 📋 FarmCare Mobile App - API Documentation

This document describes the REST API endpoints used by the FarmCare mobile application. The app integrates with a FastAPI backend to provide agricultural marketplace and farm management functionality.

## 🔗 Base Configuration

```dart
// Configure in lib/config/app_config.dart
static String get apiBaseUrl {
  return 'https://your-api-domain.com/api';
}
```

## 🔐 Authentication

The API uses JWT (JSON Web Token) authentication with automatic token refresh.

### Headers
```
Authorization: Bearer {access_token}
Content-Type: application/json
Accept: application/json
```

### Token Management
- **Access Token**: Short-lived token for API requests
- **Refresh Token**: Long-lived token for obtaining new access tokens
- **Auto-refresh**: Handled automatically by ApiClient on 401 responses

---

## 📱 Authentication Endpoints

### 1. Request OTP
Request an OTP for phone verification.

**POST** `/auth/request-otp`

**Request Body:**
```json
{
  "phone": "+233241234567",
  "purpose": "verification"
}
```

**Response:**
```json
{
  "status": "success",
  "message": "OTP sent successfully",
  "phone": "+233241234567"
}
```

### 2. Verify OTP
Verify the OTP code sent to user's phone.

**POST** `/auth/verify-otp`

**Request Body:**
```json
{
  "phone": "+233241234567",
  "code": "123456"
}
```

**Response:**
```json
{
  "verified": true,
  "message": "OTP verified successfully"
}
```

### 3. Register User
Register a new user account.

**POST** `/auth/register`

**Request Body:**
```json
{
  "phone": "+233241234567",
  "password": "securepassword123",
  "first_name": "John",
  "last_name": "Doe",
  "language": "en"
}
```

**Response:**
```json
{
  "id": 1,
  "phone": "+233241234567",
  "first_name": "John",
  "last_name": "Doe",
  "role": "farmer",
  "language": "en",
  "is_verified": true,
  "is_active": true,
  "created_at": "2024-01-15T10:30:00Z"
}
```

### 4. Login
Authenticate user and receive access tokens.

**POST** `/auth/login`

**Request Body:**
```json
{
  "username": "+233241234567",
  "password": "securepassword123"
}
```

**Response:**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer",
  "expires_in": 3600
}
```

### 5. Refresh Token
Get new access token using refresh token.

**POST** `/auth/refresh`

**Request Body:**
```json
{
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Response:**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer",
  "expires_in": 3600
}
```

### 6. Get Current User
Retrieve current authenticated user information.

**GET** `/auth/me`

**Headers:** `Authorization: Bearer {access_token}`

**Response:**
```json
{
  "id": 1,
  "phone": "+233241234567",
  "email": null,
  "first_name": "John",
  "last_name": "Doe",
  "role": "farmer",
  "language": "en",
  "is_verified": true,
  "is_active": true,
  "avatar_url": null,
  "created_at": "2024-01-15T10:30:00Z",
  "farmer_profile": {
    "id": 1,
    "user_id": 1,
    "farm_name": "Green Valley Farm",
    "farming_type": "crops",
    "description": "Organic vegetable farming",
    "location": "Ejisu, Ashanti Region",
    "latitude": 6.7473,
    "longitude": -1.3645,
    "rating": 4.5,
    "total_reviews": 12,
    "total_sales": 45,
    "is_verified": true,
    "created_at": "2024-01-15T10:30:00Z"
  }
}
```

---

## 🛒 Products & Supplies Endpoints

### 7. Get Supply Products
Retrieve paginated list of agricultural supply products.

**GET** `/supply-products/`

**Query Parameters:**
- `skip`: Number of records to skip (default: 0)
- `limit`: Number of records to return (default: 20)
- `category`: Filter by product category
- `search`: Search term for product name

**Example:** `GET /supply-products/?skip=0&limit=20&category=fertilizers&search=NPK`

**Response:**
```json
{
  "items": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "name": "NPK 15-15-15 Fertilizer",
      "category": "Fertilizers",
      "price": 45.50,
      "unit": "per 50kg bag",
      "image_url": "/uploads/products/fertilizer.jpg",
      "rating": 4.2,
      "review_count": 18,
      "npk_ratio": "15-15-15",
      "weight": "50kg",
      "brand": "AgroTech",
      "suitable_for": "Cereals, Legumes",
      "description": "High-quality NPK fertilizer for optimal crop growth",
      "supplier_id": "123",
      "supplier_name": "Agro Solutions Ltd"
    }
  ],
  "total": 156,
  "page": 1,
  "per_page": 20,
  "has_next": true
}
```

### 8. Get Single Product
Retrieve detailed information about a specific product.

**GET** `/supply-products/{product_id}`

**Response:**
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "name": "NPK 15-15-15 Fertilizer",
  "category": "Fertilizers",
  "price": 45.50,
  "unit": "per 50kg bag",
  "image_url": "/uploads/products/fertilizer.jpg",
  "rating": 4.2,
  "review_count": 18,
  "npk_ratio": "15-15-15",
  "weight": "50kg",
  "brand": "AgroTech",
  "suitable_for": "Cereals, Legumes",
  "description": "High-quality NPK fertilizer for optimal crop growth",
  "supplier_id": "123",
  "supplier_name": "Agro Solutions Ltd",
  "created_at": "2024-01-10T08:00:00Z",
  "updated_at": "2024-01-15T12:00:00Z"
}
```

---

## 🛒 Shopping Cart & Orders

### 9. Add to Cart
Add product to user's shopping cart.

**POST** `/supply-cart/add`

**Headers:** `Authorization: Bearer {access_token}`

**Request Body:**
```json
{
  "product_id": "550e8400-e29b-41d4-a716-446655440000",
  "quantity": 2
}
```

**Response:**
```json
{
  "message": "Product added to cart successfully",
  "cart_item": {
    "id": 1,
    "user_id": 1,
    "product_id": "550e8400-e29b-41d4-a716-446655440000",
    "quantity": 2,
    "added_at": "2024-01-15T14:30:00Z"
  }
}
```

### 10. Get Cart Items
Retrieve user's cart contents.

**GET** `/supply-cart/`

**Headers:** `Authorization: Bearer {access_token}`

**Response:**
```json
{
  "items": [
    {
      "id": 1,
      "product": {
        "id": "550e8400-e29b-41d4-a716-446655440000",
        "name": "NPK 15-15-15 Fertilizer",
        "price": 45.50,
        "unit": "per 50kg bag",
        "image_url": "/uploads/products/fertilizer.jpg"
      },
      "quantity": 2,
      "subtotal": 91.00
    }
  ],
  "total_amount": 91.00,
  "total_items": 1
}
```

### 11. Update Cart Item
Update quantity of item in cart.

**PATCH** `/supply-cart/{item_id}`

**Headers:** `Authorization: Bearer {access_token}`

**Request Body:**
```json
{
  "quantity": 3
}
```

**Response:**
```json
{
  "message": "Cart item updated successfully",
  "cart_item": {
    "id": 1,
    "quantity": 3,
    "subtotal": 136.50
  }
}
```

### 12. Remove from Cart
Remove item from shopping cart.

**DELETE** `/supply-cart/{item_id}`

**Headers:** `Authorization: Bearer {access_token}`

**Response:**
```json
{
  "message": "Item removed from cart successfully"
}
```

### 13. Create Supply Order
Create a new supply order from cart items.

**POST** `/supply-orders/`

**Headers:** `Authorization: Bearer {access_token}`

**Request Body:**
```json
{
  "delivery_address": "123 Farm Road, Ejisu, Ashanti Region",
  "delivery_phone": "+233241234567",
  "delivery_notes": "Please call on arrival",
  "payment_method": "paystack"
}
```

**Response:**
```json
{
  "id": 1,
  "order_number": "ORD-20240115-001",
  "status": "pending",
  "total_amount": 136.50,
  "currency": "GHS",
  "items": [
    {
      "id": 1,
      "product_id": "550e8400-e29b-41d4-a716-446655440000",
      "product_name": "NPK 15-15-15 Fertilizer",
      "quantity": 3,
      "unit_price": 45.50,
      "subtotal": 136.50
    }
  ],
  "delivery_info": {
    "address": "123 Farm Road, Ejisu, Ashanti Region",
    "phone": "+233241234567",
    "notes": "Please call on arrival"
  },
  "created_at": "2024-01-15T15:00:00Z"
}
```

---

## 💳 Payment Endpoints

### 14. Initialize Payment
Initialize payment for an order using PayStack.

**POST** `/payments/initialize`

**Headers:** `Authorization: Bearer {access_token}`

**Request Body:**
```json
{
  "order_id": 1,
  "callback_url": "https://your-app.com/payment/callback"
}
```

**Response:**
```json
{
  "authorization_url": "https://checkout.paystack.com/abc123def456",
  "access_code": "abc123def456",
  "reference": "PS_20240115_001"
}
```

### 15. Verify Payment
Verify payment status after PayStack callback.

**POST** `/payments/verify/{reference}`

**Headers:** `Authorization: Bearer {access_token}`

**Response:**
```json
{
  "id": 1,
  "order_id": 1,
  "reference": "PS_20240115_001",
  "amount": 136.50,
  "currency": "GHS",
  "status": "success",
  "method": "card",
  "channel": "card",
  "card_type": "visa",
  "card_last4": "1234",
  "card_bank": "Access Bank",
  "created_at": "2024-01-15T15:00:00Z",
  "paid_at": "2024-01-15T15:05:00Z"
}
```

---

## 📋 Farm Logs & Activities

### 16. Create Farm Log
Create a new farm activity log entry.

**POST** `/logs/farm-activities`

**Headers:** `Authorization: Bearer {access_token}`

**Request Body:**
```json
{
  "log_type": "farm_activity",
  "activity_type": "crop",
  "activity_name": "Planted",
  "crop_or_animal": "Maize",
  "quantity": "2 hectares",
  "inputs": "Seeds, NPK fertilizer",
  "laborers": 3,
  "notes": "Planted improved maize variety",
  "latitude": 6.7473,
  "longitude": -1.3645,
  "location_name": "North Field",
  "activity_date": "2024-01-15T08:00:00Z"
}
```

**Response:**
```json
{
  "id": "1",
  "farmer_id": "1",
  "log_type": "farm_activity",
  "activity_type": "crop",
  "activity_name": "Planted",
  "crop_or_animal": "Maize",
  "quantity": "2 hectares",
  "inputs": "Seeds, NPK fertilizer",
  "laborers": 3,
  "notes": "Planted improved maize variety",
  "latitude": 6.7473,
  "longitude": -1.3645,
  "location_name": "North Field",
  "photos": null,
  "created_at": "2024-01-15T14:30:00Z",
  "activity_date": "2024-01-15T08:00:00Z"
}
```

### 17. Create Financial Log
Create a financial transaction log entry.

**POST** `/logs/financial-activities`

**Headers:** `Authorization: Bearer {access_token}`

**Request Body:**
```json
{
  "log_type": "financial_activity",
  "transaction_type": "money_in",
  "category": "Farm produce sales",
  "amount": 1500.00,
  "currency": "GHS",
  "notes": "Sold 20 bags of maize to local market",
  "transaction_date": "2024-01-15T10:00:00Z"
}
```

**Response:**
```json
{
  "id": "1",
  "farmer_id": "1",
  "log_type": "financial_activity",
  "transaction_type": "money_in",
  "category": "Farm produce sales",
  "amount": 1500.00,
  "currency": "GHS",
  "notes": "Sold 20 bags of maize to local market",
  "created_at": "2024-01-15T14:30:00Z",
  "transaction_date": "2024-01-15T10:00:00Z"
}
```

### 18. Get Farm Logs
Retrieve paginated list of farmer's activity logs.

**GET** `/logs/`

**Headers:** `Authorization: Bearer {access_token}`

**Query Parameters:**
- `skip`: Number of records to skip (default: 0)
- `limit`: Number of records to return (default: 20)
- `log_type`: Filter by log type ("farm_activity" or "financial_activity")
- `activity_type`: Filter by activity type ("crop" or "livestock")

**Example:** `GET /logs/?skip=0&limit=10&log_type=farm_activity`

**Response:**
```json
{
  "items": [
    {
      "id": "1",
      "farmer_id": "1",
      "log_type": "farm_activity",
      "activity_type": "crop",
      "activity_name": "Planted",
      "crop_or_animal": "Maize",
      "quantity": "2 hectares",
      "inputs": "Seeds, NPK fertilizer",
      "laborers": 3,
      "notes": "Planted improved maize variety",
      "location_name": "North Field",
      "created_at": "2024-01-15T14:30:00Z",
      "activity_date": "2024-01-15T08:00:00Z"
    }
  ],
  "total": 25,
  "page": 1,
  "per_page": 10
}
```

---

## 📦 Order Management

### 19. Get User Orders
Retrieve paginated list of user's orders.

**GET** `/orders/`

**Headers:** `Authorization: Bearer {access_token}`

**Query Parameters:**
- `skip`: Number of records to skip (default: 0)
- `limit`: Number of records to return (default: 20)
- `status`: Filter by order status

**Response:**
```json
{
  "items": [
    {
      "id": 1,
      "order_number": "ORD-20240115-001",
      "status": "delivered",
      "total_amount": 136.50,
      "currency": "GHS",
      "items_count": 1,
      "delivery_address": "123 Farm Road, Ejisu",
      "created_at": "2024-01-15T15:00:00Z",
      "delivered_at": "2024-01-16T10:30:00Z"
    }
  ],
  "total": 8,
  "page": 1,
  "per_page": 20
}
```

### 20. Get Order Details
Retrieve detailed information about a specific order.

**GET** `/orders/{order_id}`

**Headers:** `Authorization: Bearer {access_token}`

**Response:**
```json
{
  "id": 1,
  "order_number": "ORD-20240115-001",
  "status": "delivered",
  "total_amount": 136.50,
  "currency": "GHS",
  "items": [
    {
      "id": 1,
      "product_id": "550e8400-e29b-41d4-a716-446655440000",
      "product_name": "NPK 15-15-15 Fertilizer",
      "product_image": "/uploads/products/fertilizer.jpg",
      "quantity": 3,
      "unit_price": 45.50,
      "subtotal": 136.50,
      "unit": "per 50kg bag"
    }
  ],
  "delivery_info": {
    "address": "123 Farm Road, Ejisu, Ashanti Region",
    "phone": "+233241234567",
    "notes": "Please call on arrival",
    "estimated_delivery": "2024-01-16T10:00:00Z",
    "tracking_number": "TRK123456789"
  },
  "payment_info": {
    "method": "paystack",
    "reference": "PS_20240115_001",
    "status": "success",
    "paid_at": "2024-01-15T15:05:00Z"
  },
  "created_at": "2024-01-15T15:00:00Z",
  "delivered_at": "2024-01-16T10:30:00Z"
}
```

---

## 🌦️ Weather Integration

### 21. Get Weather Data
Retrieve current weather information for farmer's location.

**GET** `/weather/current`

**Headers:** `Authorization: Bearer {access_token}`

**Query Parameters:**
- `latitude`: Location latitude (required)
- `longitude`: Location longitude (required)

**Example:** `GET /weather/current?latitude=6.7473&longitude=-1.3645`

**Response:**
```json
{
  "location": {
    "city": "Ejisu",
    "region": "Ashanti",
    "country": "Ghana",
    "latitude": 6.7473,
    "longitude": -1.3645
  },
  "current": {
    "temperature": 28.5,
    "feels_like": 31.2,
    "humidity": 75,
    "wind_speed": 8.3,
    "wind_direction": "SW",
    "visibility": 10.0,
    "uv_index": 6,
    "condition": "Partly Cloudy",
    "icon": "partly-cloudy-day"
  },
  "forecast": [
    {
      "date": "2024-01-16",
      "max_temp": 32.0,
      "min_temp": 22.0,
      "condition": "Sunny",
      "precipitation_chance": 10,
      "icon": "sunny"
    }
  ],
  "last_updated": "2024-01-15T15:30:00Z"
}
```

---

## ⚠️ Error Responses

All endpoints may return these common error responses:

### Authentication Errors
```json
{
  "detail": "Could not validate credentials",
  "status_code": 401
}
```

### Validation Errors
```json
{
  "detail": [
    {
      "loc": ["body", "phone"],
      "msg": "Invalid phone number format",
      "type": "value_error"
    }
  ],
  "status_code": 422
}
```

### Not Found Errors
```json
{
  "detail": "Resource not found",
  "status_code": 404
}
```

### Server Errors
```json
{
  "detail": "Internal server error",
  "status_code": 500
}
```

---

## 📱 Client Implementation

### ApiClient Usage Example
```dart
// Initialize API client
final apiClient = ApiClient();

// Make authenticated request
try {
  final response = await apiClient.get('/supply-products/', queryParameters: {
    'limit': 20,
    'category': 'fertilizers'
  });
  
  final products = (response.data['items'] as List)
      .map((item) => Product.fromJson(item))
      .toList();
      
} catch (DioException e) {
  // Handle API errors
  if (e.response?.statusCode == 401) {
    // Handle unauthorized - redirect to login
  } else {
    // Handle other errors
    print('API Error: ${e.message}');
  }
}
```

### Automatic Token Refresh
The ApiClient automatically handles token refresh on 401 responses:

1. Intercepts 401 Unauthorized responses
2. Attempts to refresh token using stored refresh token
3. Retries original request with new access token
4. If refresh fails, clears tokens and redirects to login

### Error Handling Pattern
```dart
try {
  final result = await apiCall();
  return result;
} catch (DioException e) {
  if (e.response?.statusCode == 422) {
    // Validation errors
    final errors = e.response?.data['detail'];
    throw ValidationException(errors);
  } else if (e.response?.statusCode == 404) {
    throw NotFoundException('Resource not found');
  } else {
    throw ApiException('API request failed');
  }
}
```

---

## 🔒 Security Considerations

1. **Token Storage**: Tokens are stored securely using FlutterSecureStorage
2. **HTTPS Only**: All API communication uses HTTPS
3. **Token Expiry**: Access tokens have short expiry times (1 hour)
4. **Rate Limiting**: API implements rate limiting per user
5. **Input Validation**: All inputs are validated on both client and server
6. **Error Masking**: Internal errors are masked in production