<div align="center">

# 🍳 RecipeVault

**An iOS recipe app: discover dishes from TheMealDB, write your own recipes, and organize everything into collections you can share.**

![Swift](https://img.shields.io/badge/swift-F54A2A?style=flat&logo=swift&logoColor=white)
![SwiftUI](https://img.shields.io/badge/SwiftUI-0D96F6?style=flat&logo=swift&logoColor=white)
![iOS](https://img.shields.io/badge/iOS-000000?style=flat&logo=apple&logoColor=white)
![Firebase](https://img.shields.io/badge/firebase-a08021?style=flat&logo=firebase&logoColor=ffcd34)

</div>

> Software Engineering final project (Semester 4) at **Universitas Ciputra Surabaya** · Apr – Jun 2026 · Team of 4

## Overview

RecipeVault combines a public recipe catalog with a personal cookbook. Users browse thousands of recipes from [TheMealDB](https://www.themealdb.com/), save their own recipes with photos, and group recipes into public or private collections that other users can discover. The project was planned with a software requirements specification, UML diagrams (use case, sequence, class), and a test plan.

## Features

- **Home**: recipe of the day and a feed you can filter by category
- **Search**: search TheMealDB recipes (results are cached in memory) or browse public collections from other users
- **Recipe detail**: ingredients and step-by-step instructions in separate tabs
- **My Recipes**: create, edit, and delete your own recipes with a photo; long-press a card for quick edit or delete
- **Collections**: create public or private collections and add recipes from TheMealDB or your own
- **Favorites and profiles**: favorite recipes, edit your profile picture, and view other users' public collections
- **Authentication**: email and password sign-up and login with Firebase Auth

Photos are resized and compressed to JPEG, then stored as Base64 strings in Firestore, so the app needs no separate file storage.

## Tech Stack

| | |
| --- | --- |
| Language | Swift |
| UI | SwiftUI |
| Backend | Firebase Authentication, Cloud Firestore, App Check |
| External API | TheMealDB |
| Architecture | MVVM with services and repositories behind protocols |
| Testing | XCTest with mock repositories |

## Architecture

Views talk to ViewModels, which call Services; Services use Repositories that wrap Firebase and TheMealDB. Every service and repository has a protocol, so tests can swap in mocks.

```text
RecipeVault/
├── Views/          # Home, Search, My Recipes, Collections, and Profile tabs
├── ViewModels/     # Screen state and actions
├── Services/       # Business logic (auth, recipes, collections, profile, cache)
├── Repositories/   # Firebase Auth, Firestore, and TheMealDB access
├── Models/         # Recipe, Collection, Favorite, User, TheMealDB responses
├── Enums/          # Auth mode, tabs, visibility
└── Helper/         # Base64 image encoding
RecipeVaultTests/   # Unit tests and mock repositories
```

Firestore collections: `users`, `recipes`, `collections`, `collection_recipes`.

## Getting Started

Requires a Mac with **Xcode 26** (the deployment target is iOS 26).

```bash
git clone https://github.com/WesleyGoey/RecipeVault.git
open RecipeVault/RecipeVault.xcodeproj
```

Xcode fetches the Firebase SDK through Swift Package Manager. Select an iOS simulator and press **Run**.

The repository includes the team's `GoogleService-Info.plist`. To use your own Firebase project, replace that file, then enable **Email/Password** sign-in and **Cloud Firestore** in the Firebase console.

## Team

| Member | Contributions |
| --- | --- |
| [@WesleyGoey](https://github.com/WesleyGoey) | Recipe CRUD (service, repository, ViewModel, screens), collection CRUD, Firestore repository, mock repositories, code documentation |
| [@Sean-230](https://github.com/Sean-230) | Home, search, profile, and collection screens |
| [@nikiwoi](https://github.com/nikiwoi) | Collection screens and ViewModels |
| [@fenrir871](https://github.com/fenrir871) | Auth and profile tab, favorites |
