# Apartment Rental System Project Report

## Overview
This project is a mobile application built using the **Flutter** framework, designed to facilitate the apartment rental process. The app provides a comprehensive platform connecting tenants and landlords (Owners/Rentals), allowing for easy listing, searching, and booking of apartments.

## Project Architecture
The project relies on a clear organizational structure that separates different code layers, facilitating maintenance and future development.
- **State Management**: **GetX** is used for state management, routing, and dependency injection.
- **Directory Structure**:
    - `api`: Handles network requests.
    - `features`: Contains the main features (Tenant, Rentel).
    - `common`: Shared elements like Widgets and Controllers.
    - `util`, `helper`: Helper files and constants.

## Key Features
### 1. For Tenants
- **Search & Explore**: Browse available apartments with search and filtering capabilities.
- **Full Details**: View photos, descriptions, and the apartment's location on the map.
- **Booking**: Ability to book apartments and schedule dates.
- **Favorites**: Save favorite apartments for later reference.
- **Booking Management**: Track the status of requests and previous bookings.

### 2. For Landlords (Rental)
- **Dashboard**: Monitor listed properties.
- **Booking Management**: Accept or reject incoming booking requests.

### 3. Shared Features
- **Authentication**: Sign in/Sign up using Email or Google.
- **Chat**: Instant messaging system for direct communication between landlord and tenant.
- **Notifications**: Instant alerts for booking status and new messages (using Firebase Messaging & Local Notifications).
- **Localization**: Support for multiple languages using `intl`.
- **Maps**: Integration with Google Maps and OpenStreetMap for accurate property location.
- **Settings**: App customization (Dark/Light mode, Language, etc.).

## Technologies & Libraries Used
- **Frontend**: Flutter SDK.
- **Backend Services**:
    - **Laravel**: Robust PHP framework used for building the API and managing the database (MySQL).
    - **Google Firebase**:
        - **Authentication**: For user management (or via Laravel Sanctum).
        - **Cloud Messaging**: For notifications.
    - **Pusher**: For real-time features like Chat.
- **Maps**: `google_maps_flutter`, `flutter_map`, `geolocator`.
- **Design & Graphics**:
    - `google_fonts`: Custom fonts (Cairo).
    - `lottie`: Lightweight, high-quality animations.
    - `flutter_svg`: SVG icon support.
    - `carousel_slider`: To display apartment images in a slider.

## Security Notes & Important Settings
- **Server URL (API URL)**: The Base URL is defined in `lib/api/urlClient.dart`. The variable is `serverurl`. Currently, it points to a local address (`http://192.168.1.140:80`) and must be changed when deploying the backend to a live server.
- **API Keys**: Ensure Google Maps and Firebase keys are protected and not pushed to public repositories if unrestricted.
- **Permissions**: The app requires access permissions for Location and Gallery/Camera for uploading photos.

## Conclusion
This project represents a complete technical solution for the real estate market, leveraging the latest mobile development technologies to ensure a seamless user experience and high performance.
