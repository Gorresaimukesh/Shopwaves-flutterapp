# 🛍️ ShopWave — Flutter Ecommerce App

A modern, fully-featured Flutter ecommerce application with clean UI, state management, and complete shopping flow.

![Flutter](https://img.shields.io/badge/Flutter-3.x-blue?logo=flutter)
![Dart](https://img.shields.io/badge/Dart-3.x-blue?logo=dart)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📱 Screens & Features

| Screen | Features |
|--------|---------|
| 🏠 Home | Banner carousel, categories, featured/new/sale sections |
| 🔍 Search | Real-time search, category filter, sort options |
| 🛒 Cart | Add/remove/quantity control, order summary, swipe-to-delete |
| ❤️ Wishlist | Save products, add all to cart, swipe-to-remove |
| 📦 Product Detail | Image gallery, size/color picker, quantity, related products |
| 💳 Checkout | 3-step: Address → Payment → Review |
| ✅ Order Success | Animated success screen with order tracking steps |
| 👤 Profile | User info, account settings, orders |

---

## 🏗️ Project Structure

```
lib/
├── main.dart                    # App entry point
├── models/
│   ├── product.dart             # Product model
│   ├── cart_item.dart           # Cart item model
│   ├── order.dart               # Order model
│   └── user.dart                # User model
├── providers/
│   ├── product_provider.dart    # Product state + filtering/sorting
│   ├── cart_provider.dart       # Cart state management
│   └── wishlist_provider.dart   # Wishlist state management
├── screens/
│   ├── main_shell.dart          # Bottom nav shell
│   ├── home_screen.dart         # Home with banners & sections
│   ├── search_screen.dart       # Search + filter + sort
│   ├── product_detail_screen.dart
│   ├── cart_screen.dart
│   ├── wishlist_screen.dart
│   ├── checkout_screen.dart
│   ├── order_success_screen.dart
│   └── profile_screen.dart
├── widgets/
│   ├── product_card.dart        # Reusable product card
│   ├── section_header.dart      # Section title widget
│   └── custom_button.dart       # Primary/outlined button
└── utils/
    ├── app_theme.dart           # Theme, colors, styles
    └── helpers.dart             # Price formatting, date utils
```

---

## 📦 Dependencies

```yaml
provider: ^6.1.1          # State management
cached_network_image: ^3.3.1  # Image caching
shimmer: ^3.0.0           # Loading shimmer effect
smooth_page_indicator: ^1.1.0 # Banner dots
flutter_rating_bar: ^4.0.1    # Star ratings
badges: ^3.1.2            # Cart/wishlist count badges
shared_preferences: ^2.2.2    # Local storage
intl: ^0.19.0             # Currency formatting
uuid: ^4.2.2              # Unique IDs
```

---

## 🚀 Getting Started

### Prerequisites
- Flutter SDK 3.x
- Dart SDK 3.x
- Android Studio / VS Code
- Android Emulator or iOS Simulator

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/shopwave.git

# 2. Navigate to project
cd shopwave

# 3. Get dependencies
flutter pub get

# 4. Run the app
flutter run
```

### Build APK
```bash
flutter build apk --release
```

### Build iOS
```bash
flutter build ios --release
```

---

## 🎨 Design System

| Token | Value |
|-------|-------|
| Primary | `#1A1A2E` |
| Accent | `#E94560` |
| Background | `#F8F9FA` |
| Surface | `#FFFFFF` |
| Success | `#10B981` |
| Warning | `#F59E0B` |

---

## 🗺️ Roadmap

- [ ] Firebase Authentication (Login/Signup)
- [ ] Firestore product database
- [ ] Payment gateway integration (Razorpay/Stripe)
- [ ] Push notifications
- [ ] Order history & tracking
- [ ] Product reviews & ratings
- [ ] Dark mode
- [ ] Coupon/promo code support
- [ ] Admin panel

---

## 👨‍💻 Author

**Gorre Sai Mukesh**
- LinkedIn: [linkedin.com/in/your-profile](https://linkedin.com)
- GitHub: [github.com/your-username](https://github.com)
- Email: saisai50148@gmail.com

---

## 📄 License

This project is licensed under the MIT License.
