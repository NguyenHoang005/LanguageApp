# LinguaNext — Multi-Platform Language Learning System

A full-stack, multi-platform language learning ecosystem comprising a **Flutter** mobile app for learners, a **React + TypeScript** web dashboard for administrators, and a **Java Spring Boot** backend powering RESTful APIs, real-time WebSockets, AI-assisted learning, and online payments.

---

## Project Structure

```text
LanguageApp/
├── language-learning-backend/   # Spring Boot REST API, WebSocket & Payment Services
├── frontend/                    # React + TypeScript + Vite Admin Portal
└── mobile-flutter/              # Flutter Mobile Application (Android / iOS)
```

---

## Tech Stack

### Backend (`language-learning-backend`)
* **Core:** Java 21, Spring Boot, Spring Data JPA, Hibernate
* **Security:** Spring Security, JWT (Access/Refresh Token), Google OAuth2
* **Database & Caching:** MySQL, Redis
* **Real-time & Notifications:** WebSocket, Firebase Cloud Messaging (FCM)
* **AI Integration:** Groq API, Google Gemini API
* **Payment Gateways:** VNPay (Sandbox & IPN Webhook), PayPal
* **Storage & Email:** Cloudinary (media storage), Spring Mail (SMTP)

### Admin Dashboard (`frontend`)
* **Core:** React, TypeScript, Vite
* **Authentication:** Google OAuth2 (`GOOGLE_WEB_CLIENT_ID`)
* **Communication:** REST API & WebSocket client

### Mobile Application (`mobile-flutter`)
* **Core:** Flutter, Dart
* **Features:** Deep linking (`linguanext://app`), Google Sign-In, real-time sync

---

## Key Features

* **Authentication & Authorization:** Secure user registration/login with JWT, Google OAuth2 integration, email verification, and role-based access control (User / Admin).
* **Interactive Exercises & Gamification:** Multi-step learning flows, exercise modules, user progress tracking, and gamification mechanics.
* **AI-Powered Learning Assistant:** Integrated with Groq and Gemini APIs to support intelligent language practice and automated feedback.
* **Payment & Subscription System:** End-to-end checkout flow supporting both **VNPay** (with Return URL & IPN webhook verification) and **PayPal**.
* **Push Notifications & Real-Time Updates:** Instant alerts via Firebase Cloud Messaging (FCM) and live state updates via WebSocket.
* **Admin Web Portal:** Dashboard for managing users, courses, lessons, exercises, and transaction records.

---

## My Contributions

> *Team Project — Key modules I directly designed and implemented:*
* Built authentication and authorization flows using **Spring Security**, **JWT**, and **Google OAuth2**.
* Integrated **VNPay** payment endpoints, including transaction creation, return handling, and IPN webhook verification.
* Implemented push notification services using **Firebase Cloud Messaging (FCM)**.
* Developed RESTful APIs and database entities with **Spring Data JPA** and **MySQL**, utilizing **Redis** for caching.
* *(Cập nhật hoặc bổ sung thêm các tính năng khác bạn đã làm tại đây)*

---

## Getting Started

### Prerequisites
* **Java 21+** & **Maven**
* **MySQL 8.0+** & **Redis**
* **Node.js 18+** & **npm/yarn**
* **Flutter SDK 3.x+**

---

### 1. Backend Setup (`language-learning-backend`)

1. Navigate to the backend directory:
   ```bash
   cd language-learning-backend
   ```
2. Create a `.env` file in the root of `language-learning-backend` and configure your credentials:
   ```env
   # DATABASE
   DB_HOST=localhost
   DB_NAME=language_learning
   DB_URL=jdbc:mysql://localhost:3306/language_learning
   DB_USER=root
   DB_PASS=your_mysql_password
   DB_PORT=3306

   # REDIS
   REDIS_HOST=localhost
   REDIS_PORT=6379
   REDIS_PASSWORD=

   # FRONTEND & BACKEND URLS
   FRONTEND_URL=http://localhost:5174
   BACKEND_URL=http://localhost:8080
   ANDROID_URL=linguanext://app

   # SECURITY & OAUTH2
   JWT_SECRET=your_jwt_secret_key
   GOOGLE_CLIENT_ID=your_google_client_id

   # EMAIL (SMTP)
   MAIL_USER=your_email@gmail.com
   MAIL_PASS=your_app_password

   # AI PROVIDERS
   AI_PROVIDER=groq
   GROQ_API_KEY=your_groq_api_key
   GEMINI_API_KEY=your_gemini_api_key

   # PAYPAL
   PAYPAL_CLIENT_ID=your_paypal_client_id
   PAYPAL_CLIENT_SECRET=your_paypal_client_secret

   # VNPAY (SANDBOX)
   VNPAY_PAYMENT_URL=[https://sandbox.vnpayment.vn/paymentv2/vpcpay.html](https://sandbox.vnpayment.vn/paymentv2/vpcpay.html)
   VNPAY_RETURN_URL=http://localhost:8080/api/v1/payments/vnpay/return
   VNPAY_IPN_URL=http://localhost:8080/api/v1/payments/vnpay/ipn
   VNPAY_API_URL=[https://sandbox.vnpayment.vn/merchant_webapi/api/transaction](https://sandbox.vnpayment.vn/merchant_webapi/api/transaction)
   VNPAY_VERSION=2.1.0
   VNPAY_TMN_CODE=your_vnpay_tmn_code
   VNPAY_HASH_SECRET=your_vnpay_hash_secret

   # CLOUDINARY
   CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
   CLOUDINARY_API_KEY=your_cloudinary_api_key
   CLOUDINARY_API_SECRET=your_cloudinary_api_secret

   # FIREBASE
   FIREBASE_CONFIG_PATH=firebase-service-account.json
   ```
3. Place your `firebase-service-account.json` file in the configured path (ensure it is listed in `.gitignore`).
4. Run the Spring Boot application:
   ```bash
   ./mvnw spring-boot:run
   ```

---

### 2. Admin Frontend Setup (`frontend`)

1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```
2. Create a `.env` file:
   ```env
   API_URL=http://localhost:8080
   SOCKET_URL=http://localhost:8080
   APP_NAME=Language App
   GOOGLE_WEB_CLIENT_ID=your_google_web_client_id
   ```
3. Install dependencies and start the development server:
   ```bash
   npm install
   npm run dev
   ```

---

### 3. Mobile App Setup (`mobile-flutter`)

1. Navigate to the mobile directory:
   ```bash
   cd mobile-flutter
   ```
2. Create a `.env` file in the root of `mobile-flutter`:
   ```env
   API_URL=http://localhost:8080
   SOCKET_URL=http://localhost:8080
   APP_NAME=Language App
   GOOGLE_WEB_CLIENT_ID=your_google_web_client_id
   ```
3. Install Flutter packages and run the app:
   ```bash
   flutter pub get
   flutter run
   ```
