# 🌱 Sprout: The Consumer Dining App

**Sprout** is a modern Android application built for consumers who are looking to discover and enjoy plant-based dining options. Designed as the consumer-facing companion to the **VERDE B2B Dashboard**, Sprout allows users to find cafes, order plant-based meals, leave reviews, and track their positive environmental impact.

---

## 🍽️ Connection to VERDE

Sprout is part of the **Vegetarian Evolving Restaurant & Dining Ecosystem (VERDE)**. 
While Sprout serves the hungry, eco-conscious consumer, the **VERDE Dashboard** is used by restaurant owners to digitize their menus, reformulate their meat/dairy dishes into plant-based alternatives using AI, and manage live orders coming from Sprout.

**When a restaurant updates its menu or confirms a table reservation on the VERDE dashboard, it updates in real-time here on the Sprout app.**

---

## ✨ Key Features

- **🔍 Discover Cafes & Dishes**: Search the map and explore local cafes that offer plant-based and flexitarian menus.
- **🛒 Live Ordering System**: Place orders directly to the cafe's VERDE dashboard and track the order status in real-time.
- **📅 Table Reservations**: Quickly book a table at your favorite spot.
- **🌍 Impact Tracking**: Every plant-based meal ordered calculates your environmental impact (e.g., CO2 reduced, water saved, animal lives spared).
- **⭐ Dish & Cafe Reviews**: Share feedback, rate textures, and see owner replies.
- **🏆 Loyalty & Badges**: Earn points and unlock badges the more you eat sustainably.

---

## 🛠 Tech Stack

- **Platform:** Android (Kotlin)
- **UI Framework:** Jetpack Compose (Material 3)
- **Architecture:** MVVM (Model-View-ViewModel)
- **Dependency Injection:** Dagger Hilt
- **Database & Authentication:** Supabase (Ktor Engine, GoTrue, Postgrest)
- **Maps:** OSMDroid (OpenStreetMap)
- **Image Loading:** Coil

---

## 🚀 Getting Started

### Prerequisites
- Android Studio (Ladybug or newer recommended)
- Java 17

### 1. Clone the repository
```bash
git clone https://github.com/your-username/sprout.git
```

### 2. Configure Local Properties
To keep API keys secure, they are read from `local.properties`. 
Create a file named `local.properties` in the root directory and add your Supabase credentials:

```properties
SUPABASE_URL="https://your-project-url.supabase.co"
SUPABASE_ANON_KEY="your-anon-key-here"
```

### 3. Build & Run
- Open the project in Android Studio.
- Sync the Gradle files.
- Run on an emulator or physical device (API 26+).
