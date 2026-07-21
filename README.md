# Nexora AI

🚀 A comprehensive AI Assistant Flutter application with Material Design 3, Firebase integration, voice input/output, and image analysis capabilities.

## ✨ Features

### Core Features
- 🤖 **AI Chat** - Powered by Google Generative AI (Gemini)
- 🎤 **Voice Input & Output** - Speech-to-text and text-to-speech
- 🖼️ **Image Analysis** - Analyze images with AI
- 🔐 **Firebase Authentication** - Secure email/password and Google Sign-In
- ☁️ **Cloud Storage** - Firestore for chat history and user data
- 🎨 **Material Design 3** - Modern, beautiful UI
- 🌙 **Dark Mode** - Full dark mode support
- 👤 **User Profile** - Profile management and customization
- ⚙️ **Settings** - App preferences and configuration
- 📱 **Play Store Ready** - Production-ready configuration

## 📁 Project Structure

```
lib/
├── config/              # App configuration
│   ├── firebase_config.dart
│   ├── routes.dart
│   └── theme.dart
├── features/            # Feature modules
│   ├── auth/
│   ├── chat/
│   ├── image_analysis/
│   ├── voice/
│   ├── profile/
│   └── settings/
├── models/              # Data models
├── providers/           # State management (Riverpod/Provider)
├── services/            # Business logic
│   ├── firebase_service.dart
│   ├── ai_service.dart
│   ├── voice_service.dart
│   └── storage_service.dart
├── utils/               # Utilities and helpers
├── widgets/             # Reusable widgets
└── main.dart            # Entry point
```

## 🚀 Getting Started

### Prerequisites
- Flutter SDK 3.3.0 or higher
- Android SDK 21+
- Java Development Kit (JDK) 11+
- Firebase Project
- Google Generative AI API Key

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/bushrabatoolkharal93-wq/nexora_ai.git
cd nexora_ai
```

2. **Install dependencies**
```bash
flutter pub get
flutter pub run build_runner build
```

3. **Configure Firebase**
   - Create a Firebase project at [firebase.google.com](https://firebase.google.com)
   - Download `google-services.json` for Android
   - Download `GoogleService-Info.plist` for iOS
   - Place files in respective platform directories

4. **Configure API Keys**
   - Copy `.env.example` to `.env`
   - Add your Google Generative AI API key

5. **Run the app**
```bash
flutter run
```

## 🛠️ Building for Release

### Android
```bash
# Create keystore (first time only)
keytool -genkey -v -keystore android/app/key.jks -keyalg RSA -keysize 2048 -validity 10000 -alias nexora

# Build APK
flutter build apk --release

# Build App Bundle for Play Store
flutter build appbundle --release
```

### iOS
```bash
flutter build ios --release
```

## 📋 API Configuration

### Google Generative AI
1. Go to [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Create an API key
3. Add to `.env` file

### Firebase Services
- Enable Authentication (Email/Password, Google Sign-In)
- Enable Firestore Database
- Enable Cloud Storage
- Set security rules appropriately

## 📚 Dependencies

### Firebase
- `firebase_core` - Core Firebase functionality
- `firebase_auth` - Authentication
- `cloud_firestore` - Database
- `firebase_storage` - File storage

### AI & Voice
- `google_generative_ai` - Gemini AI
- `speech_to_text` - Voice input
- `flutter_tts` - Text-to-speech

### Image Processing
- `image_picker` - Image selection
- `image` - Image manipulation

### State Management
- `provider` - State management
- `riverpod` - Advanced state management

## 🎯 Development Workflow

### Code Generation
```bash
flutter pub run build_runner build --delete-conflicting-outputs
```

### Testing
```bash
flutter test
```

### Linting
```bash
flutter analyze
```

## 📦 Publishing to Play Store

1. **Generate signed APK/Bundle**
2. **Test on device or Firebase Test Lab**
3. **Create app listing in Play Console**
4. **Upload bundle/APK**
5. **Add screenshots and description**
6. **Submit for review**

## 🔐 Security Considerations

- Never commit `.env` files with real API keys
- Use Firebase Security Rules for database access
- Implement proper error handling
- Validate user input on client and server
- Use HTTPS for all API calls
- Implement rate limiting for API calls

## 📄 License

MIT License - See LICENSE file for details

## 👤 Author

Bushrabatoolkharal93

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📞 Support

For support, email support@nexorai.com or open an issue on GitHub.
