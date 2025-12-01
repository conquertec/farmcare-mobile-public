# 🌦️ Weather API Integration Guide

This comprehensive guide covers weather API integration in the FarmCare mobile application for providing farmers with essential weather information.

## 📋 Table of Contents

1. [Overview](#overview)
2. [Prerequisites](#prerequisites)
3. [Setup and Configuration](#setup-and-configuration)
4. [Implementation](#implementation)
5. [Features](#features)
6. [Testing](#testing)
7. [Troubleshooting](#troubleshooting)
8. [Best Practices](#best-practices)

---

## 🎯 Overview

Weather integration provides critical farming information:
- **Current Conditions** - Real-time temperature, humidity, wind
- **Weather Forecasts** - 7-day weather predictions
- **Agricultural Alerts** - Frost warnings, rain alerts
- **Farming Guidance** - Best planting/harvesting conditions
- **Location-based Data** - Farm-specific weather information

### Weather Architecture
```
Mobile App → Weather Service → External APIs → Local Storage → UI Display
```

---

## 🔧 Prerequisites

### Recommended Weather APIs
1. **OpenWeatherMap** (Recommended)
   - Free tier: 1000 calls/day
   - Agricultural weather data
   - Historical data available

2. **WeatherAPI.com**
   - Free tier: 1 million calls/month
   - Comprehensive forecast data
   - Air quality information

3. **AccuWeather**
   - Free tier: 50 calls/day
   - High accuracy forecasts
   - Severe weather alerts

### Required Setup
- API key from chosen weather service
- Location services configured
- HTTP client for API calls

---

## ⚙️ Setup and Configuration

### 1. OpenWeatherMap Setup

#### Create Account and Get API Key
```bash
# 1. Visit https://openweathermap.org/api
# 2. Sign up for free account
# 3. Subscribe to "Current Weather Data" (free)
# 4. Get API key from dashboard
# 5. API Key format: abc123def456ghi789jkl012mno345pq
```

#### Configure App Settings
```dart
// lib/config/app_config.dart
class AppConfig {
  // Weather API Configuration
  static const String weatherApiKey = kDebugMode 
      ? 'your_development_weather_api_key_here'
      : 'your_production_weather_api_key_here';
  
  static const String weatherBaseUrl = 'https://api.openweathermap.org/data/2.5';
  
  // Weather settings
  static const String temperatureUnit = 'metric';  // metric, imperial, kelvin
  static const String language = 'en';
  
  // Cache settings
  static const int weatherCacheMinutes = 30;  // Cache weather for 30 minutes
  static const int forecastCacheHours = 6;    // Cache forecast for 6 hours
}
```

### 2. Add Dependencies

```yaml
# pubspec.yaml
dependencies:
  http: ^0.13.5
  shared_preferences: ^2.2.2
  geolocator: ^10.1.0
  intl: ^0.18.1
```

---

## 💻 Implementation

### 1. Weather Models

```dart
// lib/models/weather.dart
class WeatherData {
  final String location;
  final double latitude;
  final double longitude;
  final CurrentWeather current;
  final List<ForecastDay> forecast;
  final DateTime lastUpdated;

  WeatherData({
    required this.location,
    required this.latitude,
    required this.longitude,
    required this.current,
    required this.forecast,
    required this.lastUpdated,
  });

  factory WeatherData.fromOpenWeatherJson(Map<String, dynamic> json) {
    return WeatherData(
      location: json['name'] ?? 'Unknown',
      latitude: json['coord']['lat'].toDouble(),
      longitude: json['coord']['lon'].toDouble(),
      current: CurrentWeather.fromOpenWeatherJson(json),
      forecast: [], // Populated separately from forecast API
      lastUpdated: DateTime.now(),
    );
  }
}

class CurrentWeather {
  final double temperature;
  final double feelsLike;
  final int humidity;
  final double windSpeed;
  final String windDirection;
  final double visibility;
  final int uvIndex;
  final String condition;
  final String description;
  final String icon;
  final int pressure;
  final DateTime sunrise;
  final DateTime sunset;

  CurrentWeather({
    required this.temperature,
    required this.feelsLike,
    required this.humidity,
    required this.windSpeed,
    required this.windDirection,
    required this.visibility,
    required this.uvIndex,
    required this.condition,
    required this.description,
    required this.icon,
    required this.pressure,
    required this.sunrise,
    required this.sunset,
  });

  factory CurrentWeather.fromOpenWeatherJson(Map<String, dynamic> json) {
    return CurrentWeather(
      temperature: json['main']['temp'].toDouble(),
      feelsLike: json['main']['feels_like'].toDouble(),
      humidity: json['main']['humidity'],
      windSpeed: json['wind']['speed'].toDouble(),
      windDirection: _getWindDirection(json['wind']['deg'].toDouble()),
      visibility: (json['visibility'] ?? 10000).toDouble() / 1000, // Convert to km
      uvIndex: 0, // Requires separate UV API call
      condition: json['weather'][0]['main'],
      description: json['weather'][0]['description'],
      icon: json['weather'][0]['icon'],
      pressure: json['main']['pressure'],
      sunrise: DateTime.fromMillisecondsSinceEpoch(json['sys']['sunrise'] * 1000),
      sunset: DateTime.fromMillisecondsSinceEpoch(json['sys']['sunset'] * 1000),
    );
  }

  static String _getWindDirection(double degrees) {
    const directions = ['N', 'NNE', 'NE', 'ENE', 'E', 'ESE', 'SE', 'SSE',
                       'S', 'SSW', 'SW', 'WSW', 'W', 'WNW', 'NW', 'NNW'];
    int index = ((degrees + 11.25) / 22.5).floor() % 16;
    return directions[index];
  }

  String get iconUrl => 'https://openweathermap.org/img/wn/$icon@2x.png';
}

class ForecastDay {
  final DateTime date;
  final double maxTemp;
  final double minTemp;
  final String condition;
  final String description;
  final String icon;
  final int precipitationChance;
  final double? rainfall;
  final int humidity;
  final double windSpeed;

  ForecastDay({
    required this.date,
    required this.maxTemp,
    required this.minTemp,
    required this.condition,
    required this.description,
    required this.icon,
    required this.precipitationChance,
    this.rainfall,
    required this.humidity,
    required this.windSpeed,
  });

  factory ForecastDay.fromOpenWeatherJson(Map<String, dynamic> json) {
    return ForecastDay(
      date: DateTime.fromMillisecondsSinceEpoch(json['dt'] * 1000),
      maxTemp: json['main']['temp_max'].toDouble(),
      minTemp: json['main']['temp_min'].toDouble(),
      condition: json['weather'][0]['main'],
      description: json['weather'][0]['description'],
      icon: json['weather'][0]['icon'],
      precipitationChance: ((json['pop'] ?? 0) * 100).round(),
      rainfall: json['rain']?['3h']?.toDouble(),
      humidity: json['main']['humidity'],
      windSpeed: json['wind']['speed'].toDouble(),
    );
  }

  String get iconUrl => 'https://openweathermap.org/img/wn/$icon@2x.png';
}
```

### 2. Weather Service

```dart
// lib/services/weather_service.dart
import 'dart:convert';
import 'package:http/http.dart' as http;
import 'package:shared_preferences/shared_preferences.dart';
import '../config/app_config.dart';
import '../models/weather.dart';

class WeatherService {
  static const String _baseUrl = AppConfig.weatherBaseUrl;
  static const String _apiKey = AppConfig.weatherApiKey;
  
  /// Get current weather for coordinates
  Future<WeatherData?> getCurrentWeather(double latitude, double longitude) async {
    try {
      // Check cache first
      final cached = await _getCachedWeather(latitude, longitude);
      if (cached != null) {
        return cached;
      }

      // Fetch current weather
      final currentUrl = '$_baseUrl/weather?lat=$latitude&lon=$longitude'
          '&appid=$_apiKey&units=${AppConfig.temperatureUnit}&lang=${AppConfig.language}';

      final currentResponse = await http.get(Uri.parse(currentUrl));
      
      if (currentResponse.statusCode == 200) {
        final currentData = json.decode(currentResponse.body);
        
        // Fetch forecast
        final forecastUrl = '$_baseUrl/forecast?lat=$latitude&lon=$longitude'
            '&appid=$_apiKey&units=${AppConfig.temperatureUnit}&lang=${AppConfig.language}';
            
        final forecastResponse = await http.get(Uri.parse(forecastUrl));
        
        List<ForecastDay> forecast = [];
        if (forecastResponse.statusCode == 200) {
          final forecastData = json.decode(forecastResponse.body);
          forecast = _processForecastData(forecastData);
        }

        final weather = WeatherData(
          location: currentData['name'] ?? 'Unknown',
          latitude: latitude,
          longitude: longitude,
          current: CurrentWeather.fromOpenWeatherJson(currentData),
          forecast: forecast,
          lastUpdated: DateTime.now(),
        );

        // Cache the result
        await _cacheWeather(weather);
        
        return weather;
      } else {
        debugPrint('Weather API error: ${currentResponse.statusCode}');
        return null;
      }
    } catch (e) {
      debugPrint('Weather service error: $e');
      return null;
    }
  }

  /// Process forecast data to get daily forecasts
  List<ForecastDay> _processForecastData(Map<String, dynamic> data) {
    final List<dynamic> list = data['list'];
    final Map<String, List<Map<String, dynamic>>> dailyData = {};

    // Group forecast data by date
    for (var item in list) {
      final date = DateTime.fromMillisecondsSinceEpoch(item['dt'] * 1000);
      final dateKey = '${date.year}-${date.month.toString().padLeft(2, '0')}-${date.day.toString().padLeft(2, '0')}';
      
      if (!dailyData.containsKey(dateKey)) {
        dailyData[dateKey] = [];
      }
      dailyData[dateKey]!.add(item);
    }

    // Create daily forecasts
    final forecasts = <ForecastDay>[];
    for (var entry in dailyData.entries) {
      if (forecasts.length >= 7) break; // Limit to 7 days
      
      final dayData = entry.value;
      if (dayData.isNotEmpty) {
        // Find max and min temperatures for the day
        double maxTemp = dayData.map((d) => d['main']['temp_max'].toDouble()).reduce((a, b) => a > b ? a : b);
        double minTemp = dayData.map((d) => d['main']['temp_min'].toDouble()).reduce((a, b) => a < b ? a : b);
        
        // Use midday data for other values (12:00 if available, otherwise first item)
        final representativeData = dayData.firstWhere(
          (d) => DateTime.fromMillisecondsSinceEpoch(d['dt'] * 1000).hour == 12,
          orElse: () => dayData.first,
        );
        
        forecasts.add(ForecastDay(
          date: DateTime.fromMillisecondsSinceEpoch(representativeData['dt'] * 1000),
          maxTemp: maxTemp,
          minTemp: minTemp,
          condition: representativeData['weather'][0]['main'],
          description: representativeData['weather'][0]['description'],
          icon: representativeData['weather'][0]['icon'],
          precipitationChance: ((representativeData['pop'] ?? 0) * 100).round(),
          rainfall: representativeData['rain']?['3h']?.toDouble(),
          humidity: representativeData['main']['humidity'],
          windSpeed: representativeData['wind']['speed'].toDouble(),
        ));
      }
    }

    return forecasts;
  }

  /// Get farming advice based on weather conditions
  List<String> getFarmingAdvice(WeatherData weather) {
    final advice = <String>[];
    final current = weather.current;

    // Temperature advice
    if (current.temperature > 35) {
      advice.add('🔥 Very hot day - ensure livestock have shade and water');
      advice.add('💧 Increase irrigation for crops');
    } else if (current.temperature < 10) {
      advice.add('❄️ Cold weather - protect sensitive crops from frost');
      advice.add('🌡️ Consider greenhouse protection');
    }

    // Humidity advice
    if (current.humidity > 80) {
      advice.add('💨 High humidity - watch for fungal diseases');
      advice.add('🍃 Ensure good air circulation');
    } else if (current.humidity < 30) {
      advice.add('🏜️ Low humidity - increase watering frequency');
    }

    // Wind advice
    if (current.windSpeed > 10) {
      advice.add('💨 Strong winds - secure loose structures');
      advice.add('🌾 Harvest ready crops before wind damage');
    }

    // Rain forecast advice
    final rainToday = weather.forecast.isNotEmpty ? weather.forecast.first.precipitationChance : 0;
    if (rainToday > 70) {
      advice.add('🌧️ Rain expected - postpone spraying activities');
      advice.add('☔ Prepare drainage systems');
    } else if (rainToday < 20 && current.humidity < 50) {
      advice.add('☀️ Dry conditions - good for harvesting');
      advice.add('💦 Consider irrigation planning');
    }

    // UV advice
    if (current.uvIndex > 7) {
      advice.add('☀️ High UV - protect workers and livestock');
    }

    return advice;
  }

  /// Cache weather data
  Future<void> _cacheWeather(WeatherData weather) async {
    try {
      final prefs = await SharedPreferences.getInstance();
      final key = 'weather_${weather.latitude}_${weather.longitude}';
      final data = {
        'data': weather.toJson(),
        'timestamp': weather.lastUpdated.millisecondsSinceEpoch,
      };
      await prefs.setString(key, json.encode(data));
    } catch (e) {
      debugPrint('Error caching weather: $e');
    }
  }

  /// Get cached weather data
  Future<WeatherData?> _getCachedWeather(double latitude, double longitude) async {
    try {
      final prefs = await SharedPreferences.getInstance();
      final key = 'weather_${latitude}_$longitude';
      final cached = prefs.getString(key);
      
      if (cached != null) {
        final data = json.decode(cached);
        final timestamp = DateTime.fromMillisecondsSinceEpoch(data['timestamp']);
        
        // Check if cache is still valid
        if (DateTime.now().difference(timestamp).inMinutes < AppConfig.weatherCacheMinutes) {
          return WeatherData.fromJson(data['data']);
        }
      }
      
      return null;
    } catch (e) {
      debugPrint('Error reading cached weather: $e');
      return null;
    }
  }
}
```

### 3. Weather Widget

```dart
// lib/widgets/weather_widget.dart
import 'package:flutter/material.dart';
import 'package:intl/intl.dart';
import '../models/weather.dart';
import '../services/weather_service.dart';
import '../services/location_service.dart';

class WeatherWidget extends StatefulWidget {
  final double? latitude;
  final double? longitude;
  final bool showForecast;
  final bool showAdvice;

  const WeatherWidget({
    Key? key,
    this.latitude,
    this.longitude,
    this.showForecast = true,
    this.showAdvice = true,
  }) : super(key: key);

  @override
  State<WeatherWidget> createState() => _WeatherWidgetState();
}

class _WeatherWidgetState extends State<WeatherWidget> {
  final WeatherService _weatherService = WeatherService();
  final LocationService _locationService = LocationService();
  
  WeatherData? _weather;
  bool _isLoading = true;
  String? _error;

  @override
  void initState() {
    super.initState();
    _loadWeather();
  }

  @override
  Widget build(BuildContext context) {
    if (_isLoading) {
      return _buildLoadingWidget();
    }

    if (_error != null) {
      return _buildErrorWidget();
    }

    if (_weather == null) {
      return _buildNoDataWidget();
    }

    return Column(
      children: [
        _buildCurrentWeather(),
        if (widget.showForecast) ...[
          SizedBox(height: 16),
          _buildForecast(),
        ],
        if (widget.showAdvice) ...[
          SizedBox(height: 16),
          _buildFarmingAdvice(),
        ],
      ],
    );
  }

  Widget _buildCurrentWeather() {
    final current = _weather!.current;
    
    return Card(
      child: Padding(
        padding: EdgeInsets.all(16),
        child: Column(
          children: [
            Row(
              children: [
                Icon(Icons.location_on, color: Colors.green, size: 16),
                SizedBox(width: 4),
                Text(
                  _weather!.location,
                  style: TextStyle(fontSize: 16, fontWeight: FontWeight.bold),
                ),
                Spacer(),
                Text(
                  DateFormat('HH:mm').format(DateTime.now()),
                  style: TextStyle(color: Colors.grey),
                ),
              ],
            ),
            SizedBox(height: 16),
            Row(
              children: [
                // Weather icon and temperature
                Expanded(
                  child: Column(
                    children: [
                      Image.network(
                        current.iconUrl,
                        width: 80,
                        height: 80,
                        errorBuilder: (context, error, stackTrace) => 
                            Icon(Icons.wb_sunny, size: 80, color: Colors.orange),
                      ),
                      Text(
                        '${current.temperature.round()}°C',
                        style: TextStyle(fontSize: 32, fontWeight: FontWeight.bold),
                      ),
                      Text(
                        current.description,
                        style: TextStyle(color: Colors.grey),
                      ),
                    ],
                  ),
                ),
                // Weather details
                Expanded(
                  child: Column(
                    crossAxisAlignment: CrossAxisAlignment.start,
                    children: [
                      _buildWeatherDetail('Feels like', '${current.feelsLike.round()}°C'),
                      _buildWeatherDetail('Humidity', '${current.humidity}%'),
                      _buildWeatherDetail('Wind', '${current.windSpeed.toStringAsFixed(1)} m/s ${current.windDirection}'),
                      _buildWeatherDetail('Pressure', '${current.pressure} hPa'),
                      _buildWeatherDetail('Visibility', '${current.visibility.toStringAsFixed(1)} km'),
                    ],
                  ),
                ),
              ],
            ),
          ],
        ),
      ),
    );
  }

  Widget _buildWeatherDetail(String label, String value) {
    return Padding(
      padding: EdgeInsets.symmetric(vertical: 2),
      child: Row(
        mainAxisAlignment: MainAxisAlignment.spaceBetween,
        children: [
          Text(label, style: TextStyle(fontSize: 12, color: Colors.grey)),
          Text(value, style: TextStyle(fontSize: 12, fontWeight: FontWeight.w500)),
        ],
      ),
    );
  }

  Widget _buildForecast() {
    if (_weather!.forecast.isEmpty) {
      return SizedBox.shrink();
    }

    return Card(
      child: Padding(
        padding: EdgeInsets.all(16),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Text(
              '7-Day Forecast',
              style: TextStyle(fontSize: 16, fontWeight: FontWeight.bold),
            ),
            SizedBox(height: 12),
            SingleChildScrollView(
              scrollDirection: Axis.horizontal,
              child: Row(
                children: _weather!.forecast.map((day) => _buildForecastDay(day)).toList(),
              ),
            ),
          ],
        ),
      ),
    );
  }

  Widget _buildForecastDay(ForecastDay day) {
    return Container(
      width: 80,
      margin: EdgeInsets.only(right: 12),
      child: Column(
        children: [
          Text(
            DateFormat('E').format(day.date),
            style: TextStyle(fontSize: 12, fontWeight: FontWeight.bold),
          ),
          SizedBox(height: 4),
          Image.network(
            day.iconUrl,
            width: 40,
            height: 40,
            errorBuilder: (context, error, stackTrace) => 
                Icon(Icons.wb_sunny, size: 40, color: Colors.orange),
          ),
          SizedBox(height: 4),
          Text('${day.maxTemp.round()}°', style: TextStyle(fontWeight: FontWeight.bold)),
          Text('${day.minTemp.round()}°', style: TextStyle(color: Colors.grey, fontSize: 12)),
          if (day.precipitationChance > 0) ...[
            SizedBox(height: 2),
            Text('${day.precipitationChance}%', style: TextStyle(fontSize: 10, color: Colors.blue)),
          ],
        ],
      ),
    );
  }

  Widget _buildFarmingAdvice() {
    final advice = _weatherService.getFarmingAdvice(_weather!);
    
    if (advice.isEmpty) {
      return SizedBox.shrink();
    }

    return Card(
      child: Padding(
        padding: EdgeInsets.all(16),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Row(
              children: [
                Icon(Icons.lightbulb_outline, color: Colors.green),
                SizedBox(width: 8),
                Text(
                  'Farming Advice',
                  style: TextStyle(fontSize: 16, fontWeight: FontWeight.bold),
                ),
              ],
            ),
            SizedBox(height: 12),
            ...advice.map((tip) => Padding(
              padding: EdgeInsets.only(bottom: 8),
              child: Row(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  Text('• ', style: TextStyle(color: Colors.green, fontWeight: FontWeight.bold)),
                  Expanded(child: Text(tip, style: TextStyle(fontSize: 14))),
                ],
              ),
            )),
          ],
        ),
      ),
    );
  }

  Widget _buildLoadingWidget() {
    return Card(
      child: Padding(
        padding: EdgeInsets.all(32),
        child: Column(
          children: [
            CircularProgressIndicator(color: Colors.green),
            SizedBox(height: 16),
            Text('Loading weather data...'),
          ],
        ),
      ),
    );
  }

  Widget _buildErrorWidget() {
    return Card(
      child: Padding(
        padding: EdgeInsets.all(16),
        child: Column(
          children: [
            Icon(Icons.error_outline, color: Colors.red, size: 48),
            SizedBox(height: 16),
            Text('Weather data unavailable'),
            Text(_error!, style: TextStyle(color: Colors.grey)),
            SizedBox(height: 16),
            ElevatedButton(
              onPressed: _loadWeather,
              child: Text('Retry'),
            ),
          ],
        ),
      ),
    );
  }

  Widget _buildNoDataWidget() {
    return Card(
      child: Padding(
        padding: EdgeInsets.all(16),
        child: Column(
          children: [
            Icon(Icons.cloud_off, color: Colors.grey, size: 48),
            SizedBox(height: 16),
            Text('No weather data available'),
            ElevatedButton(
              onPressed: _loadWeather,
              child: Text('Retry'),
            ),
          ],
        ),
      ),
    );
  }

  Future<void> _loadWeather() async {
    setState(() {
      _isLoading = true;
      _error = null;
    });

    try {
      double? lat = widget.latitude;
      double? lng = widget.longitude;

      // Get current location if coordinates not provided
      if (lat == null || lng == null) {
        final position = await _locationService.getCurrentLocation();
        if (position != null) {
          lat = position.latitude;
          lng = position.longitude;
        } else {
          throw Exception('Unable to get location');
        }
      }

      final weather = await _weatherService.getCurrentWeather(lat!, lng!);
      
      setState(() {
        _weather = weather;
        _isLoading = false;
      });
    } catch (e) {
      setState(() {
        _error = e.toString();
        _isLoading = false;
      });
    }
  }
}
```

---

This Weather API integration guide provides comprehensive weather functionality for the FarmCare application, including current conditions, forecasts, and farming-specific advice based on weather data.