# 🚨 CRITICAL SECURITY CLEANUP REQUIRED

## ⚠️ SECURITY VULNERABILITY DETECTED

**DO NOT MAKE THIS REPOSITORY PUBLIC** until these security issues are resolved.

Real PayStack API keys (both test and live) have been found hardcoded in the codebase. This poses serious security and financial risks.

## 🔍 Files Requiring Immediate Cleanup:

### Live Keys (CRITICAL - Real Money Access)
```
android/app/src/main/AndroidManifest.xml:51
lib/services/paystack_http_service.dart:9
lib/services/paystack_fixed_service.dart:26
backend/switch_to_test_keys.py:19,24
UPDATE_SECRETS_SCRIPT.sh:25,26
PAYSTACK_LIVE_KEYS_WARNING.md:43,44
```

### Test Keys (HIGH RISK)
```
lib/config/app_config.dart:31
lib/services/paystack_http_service.dart:8
backend/.env:11,12
backend/simple_deploy.py:35,36
PAYSTACK_MIGRATION_GUIDE.md:67
```

## 🛠️ Required Actions:

### 1. IMMEDIATELY Revoke Exposed Keys
- [ ] Log into PayStack dashboard
- [ ] Revoke ALL exposed API keys (both test and live)
- [ ] Generate new API keys
- [ ] Update production systems with new keys

### 2. Clean Repository
- [ ] Replace all hardcoded keys with placeholders
- [ ] Update .gitignore to exclude sensitive files
- [ ] Remove keys from git history (git filter-branch)
- [ ] Scan entire codebase for other secrets

### 3. Implement Secure Configuration
- [ ] Use environment variables for all API keys
- [ ] Implement proper secrets management
- [ ] Add pre-commit hooks to prevent future exposure
- [ ] Create secure deployment process

## 🔧 Cleanup Script:

Run this to replace hardcoded keys with placeholders:

```bash
# Replace live PayStack keys
find . -type f \( -name "*.dart" -o -name "*.xml" -o -name "*.py" -o -name "*.sh" \) \
  -exec sed -i 's/pk_live_[a-zA-Z0-9]\{40,\}/pk_live_your_live_key_here/g' {} \;
  
find . -type f \( -name "*.dart" -o -name "*.xml" -o -name "*.py" -o -name "*.sh" \) \
  -exec sed -i 's/sk_live_[a-zA-Z0-9]\{40,\}/sk_live_your_live_key_here/g' {} \;

# Replace test PayStack keys  
find . -type f \( -name "*.dart" -o -name "*.xml" -o -name "*.py" -o -name "*.sh" \) \
  -exec sed -i 's/pk_test_[a-zA-Z0-9]\{40,\}/pk_test_your_test_key_here/g' {} \;
  
find . -type f \( -name "*.dart" -o -name "*.xml" -o -name "*.py" -o -name "*.sh" \) \
  -exec sed -i 's/sk_test_[a-zA-Z0-9]\{40,\}/sk_test_your_test_key_here/g' {} \;
```

## 🔒 Security Best Practices Going Forward:

### Environment Configuration
```dart
// GOOD: Use placeholder values
static const String paystackPublicKey = kDebugMode 
    ? 'pk_test_your_test_key_here'
    : 'pk_live_your_live_key_here';
```

### .gitignore Updates
```
# API Keys and Secrets
.env
.env.*
**/secrets/
**/*_key.dart
**/api_keys.dart

# Backend secrets
backend/.env
backend/secrets.py
```

### Pre-commit Hook
```bash
#!/bin/sh
# Check for API keys before commit
if git diff --cached --name-only | xargs grep -l "pk_live_\|sk_live_\|pk_test_\|sk_test_" | grep -v "\.md$"; then
    echo "❌ API keys detected in staged files!"
    echo "Please remove hardcoded API keys before committing."
    exit 1
fi
```

## 🚫 DO NOT PROCEED WITH PUBLIC REPOSITORY UNTIL:
- [ ] All real API keys are removed/revoked
- [ ] New secure keys are generated  
- [ ] Proper environment configuration is implemented
- [ ] Security scan shows no exposed secrets
- [ ] Team has reviewed and approved security measures

## 📞 Emergency Contacts:
- PayStack Support: support@paystack.com
- Security Team: [Your security team contact]

**This is a P0 security issue. All other work should stop until resolved.**