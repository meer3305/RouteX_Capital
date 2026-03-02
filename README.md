# RouteX Capital

A comprehensive cross border financial intelligence platform that combines risk assessment, news analysis, and smart money routing to help users make informed decisions about international transactions.

## 🌟 Overview

RouteX Capital is a full-stack application designed to provide insights into cross-border financial transactions. It leverages machine learning, AI-powered news analysis, and real-time currency exchange rates to offer:

- **Tax Evasion Risk Assessment**: ML-based prediction of tax evasion risk indices for cross-border transactions
- **Financial News Intelligence**: Real-time financial news aggregation with AI-powered risk analysis
- **Smart Money Routing**: Optimal route calculation for international money transfers with fee optimization

## 🏗️ Project Structure

```
RouteX Capital/
├── backend/           # Python backend services
│   ├── news_api/     # Financial news aggregation and AI analysis
│   ├── Risk asses/   # Tax evasion risk assessment ML model
│   └── smart_money/  # Money transfer route optimization
└── frontend/         # Flutter cross-platform mobile app
```

## 🚀 Features

### Backend Services

#### 1. Risk Assessment API
- Predicts tax evasion risk index using machine learning
- Analyzes multiple factors including:
  - Origin and destination countries
  - Intermediate nodes (tax havens)
  - Transaction types and currencies
  - Tax treaty applicability
- Trained model: `best_tax_evasion_model.pkl`

#### 2. News API
- Fetches real-time financial news from NewsData.io
- AI-powered analysis using Google Gemini 2.5 Flash
- Filters news by country, category, and keywords
- Provides risk intelligence summaries

#### 3. Smart Money API
- Calculates optimal routes for cross-border money transfers
- Real-time exchange rates from Wise API
- Fee structure analysis across different routes
- Identifies potential routing through intermediate nodes
- Tax haven detection and surcharge calculation

### Frontend Application

- **Cross-platform**: Built with Flutter for iOS, Android, Web, Windows, macOS, and Linux
- **Interactive Maps**: Visualize transaction routes using `flutter_map`
- **Supabase Integration**: Cloud backend for data persistence
- **File Management**: CSV import/export capabilities
- **WebView Support**: In-app financial content viewing

## 🛠️ Technologies

### Backend
- **Framework**: FastAPI, Streamlit
- **AI/ML**: 
  - Google Gemini 2.5 Flash (AI analysis)
  - scikit-learn (ML models)
  - joblib (model serialization)
  - pandas, numpy (data processing)
- **APIs**:
  - Wise API (currency exchange rates)
  - NewsData.io (financial news)
  - ExchangeRate API (FX rates)

### Frontend
- **Framework**: Flutter 3.6+
- **Key Dependencies**:
  - `flutter_map`: Interactive maps
  - `http`: API communication
  - `supabase_flutter`: Backend integration
  - `file_picker`, `csv`: File handling
  - `webview_flutter`: In-app web content
  - `permission_handler`: Device permissions

## 📋 Prerequisites

### Backend
- Python 3.8+
- pip (Python package manager)

### Frontend
- Flutter SDK 3.6+
- Dart SDK
- Platform-specific tools:
  - Android Studio (for Android)
  - Xcode (for iOS/macOS)
  - Visual Studio (for Windows)

## ⚙️ Installation

### Backend Setup

1. Navigate to the backend directory:
```bash
cd backend
```

2. Install Python dependencies:
```bash
pip install -r requirements.txt
```

3. Set up environment variables (create `.env` file):
```env
NEWSDATA_API_KEY=your_newsdata_api_key
GEMINI_API_KEY=your_gemini_api_key
WISE_API_KEY=your_wise_api_key
EXCHANGE_RATE_API_KEY=your_exchange_rate_api_key
```

4. Run individual services:

**Risk Assessment API:**
```bash
cd "Risk asses"
python final.py
```

**News API:**
```bash
cd news_api
python app.py
```

**Smart Money API:**
```bash
cd smart_money
python main.py
```

### Frontend Setup

1. Navigate to the frontend directory:
```bash
cd frontend
```

2. Install Flutter dependencies:
```bash
flutter pub get
```

3. Run the application:
```bash
# For development
flutter run

# For specific platform
flutter run -d windows
flutter run -d android
flutter run -d ios
```

4. Build for production:
```bash
# Android
flutter build apk

# iOS
flutter build ios

# Web
flutter build web

# Windows
flutter build windows
```

## 🔑 API Keys Required

To run this project, you'll need to obtain API keys from:

1. **Google AI Studio**: For Gemini API access
   - Visit: https://aistudio.google.com/
   
2. **NewsData.io**: For financial news aggregation
   - Visit: https://newsdata.io/
   
3. **Wise**: For currency exchange rates
   - Visit: https://wise.com/gb/business/api
   
4. **ExchangeRate API**: For additional FX rate data
   - Visit: https://www.exchangerate-api.com/

5. **Supabase**: For backend services (frontend)
   - Visit: https://supabase.com/

## 📊 Supported Countries

### Origin Countries
USA, Germany, UK, France, Japan, Canada, Netherlands, Switzerland

### Destination Countries
India, Brazil, China, USA, Mexico, South Africa, UK

### Intermediate Nodes (Tax Havens)
Netherlands, Singapore, Luxembourg, Hong Kong, Ireland, Cayman Islands, Mauritius

## 🔧 Configuration

### Backend Configuration
- Modify country lists and fee structures in respective service files
- Update ML model path in `Risk asses/final.py`
- Configure CORS settings in FastAPI applications

### Frontend Configuration
- Update API endpoints in configuration files
- Configure Supabase credentials
- Modify map settings in map-related widgets

## 🧪 Testing

### Frontend Tests
```bash
cd frontend
flutter test
```

## 📱 Platform Support

The frontend application supports:
- ✅ Android
- ✅ iOS
- ✅ Web
- ✅ Windows
- ✅ macOS
- ✅ Linux

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is part of the Datanyx 2025 competition.

## 🙏 Acknowledgments

- NewsData.io for financial news API
- Google AI for Gemini API
- Wise for currency exchange rate data
- Flutter team for the excellent framework
- scikit-learn for ML capabilities

## 📞 Support

For issues and questions, please open an issue on the GitHub repository.

---

**Note**: This is a competition project for Datanyx 2025. API keys shown in code are for demonstration purposes and should be replaced with your own keys for production use.
