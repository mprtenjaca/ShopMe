<h1 align="center">ShopMe</h1>

<p align="center">
  <b>An Android app for buying and selling second-hand things.</b><br>
  My first bigger mobile project, in Java and Firebase.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white" alt="Android 8.0 or newer">
  <img src="https://img.shields.io/badge/Java-native-ED8B00?logo=openjdk&logoColor=white" alt="Java">
  <img src="https://img.shields.io/badge/Firebase-backend-FFCA28?logo=firebase&logoColor=black" alt="Firebase">
  <img src="https://img.shields.io/badge/year-2020-lightgrey" alt="2020">
</p>

---

## Features

- **Registration and sign-in** with Firebase Authentication.
- **Post an item** with a photo, description, price, condition, category and place.
- **Browse and search** items by name, with results that update as you type.
- **Ten categories**, from cars and phones to services and gifts.
- **Google Maps** screen for the location.
- **Profile** you can edit, with a list of your own posts.

## Tech stack

| Area | Tools |
|---|---|
| App | Java, Android SDK 29 (Android 8.0 and newer), Material Components |
| Data | Firebase Realtime Database, Authentication and Storage |
| Pictures and lists | Glide, Picasso, FirebaseUI |
| Maps | Google Maps and Places |

## Getting started

1. Clone the repository and open it in Android Studio.
2. Create a project in the [Firebase console](https://console.firebase.google.com) for the package
   `com.example.bottomnav`, turn on Authentication, Realtime Database and Storage, and replace
   `app/google-services.json` with your own file.
3. Put your own Google Maps key into `google_maps_api.xml`.
4. Run the app on an emulator or a phone.

The project is from 2020 (Gradle plugin 3.5), so a new Android Studio will offer to upgrade it.

## Status

A finished learning project from 2020, no longer developed.
