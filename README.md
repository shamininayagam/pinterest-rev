# 📌 Pinterest Flutter

A native, responsive cross-platform Pinterest rebuild built with Flutter, featuring a masonry waterfall feed, live image discovery, board collections, and local persistence.

---

## 📌 Overview

- **What is this project?**  
  `pinterest_flutter` is a native, cross-platform Flutter rebuild of Pinterest's core mobile and web experience.
- **How was it reverse-engineered?**  
  The core product behavior, masonry layout mechanics, and UI flows were analyzed using **[REA (Reverse Engineer Anything)](https://github.com/morluto/rea)** (`morluto/rea`) to first reconstruct a working web prototype (`pinterest-app`), which was then translated into a modular, feature-first Flutter architecture.
- **What problem does it solve?**  
  It demonstrates how to build a layout-shift-free masonry media feed, optimistic UI interactions (likes, saves, comments), and dual local + live web image discovery in a single cross-platform codebase.
- **Why did you build it?**  
  Built as a reverse-engineering and hands-on learning project to explore Flutter's `StatefulShellRoute` navigation, Riverpod state management, aspect-ratio-reserved image grids, and adaptive light/dark theming.

---

## ✨ Features

- **Masonry Waterfall Feed (`HomeView`)**: Responsive multi-column grid (`MasonryGridView.count`) with aspect-ratio reservation, dominant-color placeholders, category pill filtering, pull-to-refresh, and optimistic like/save actions.
- **Visual Discovery & Live Search (`SearchView`)**: Dual search pipeline combining instant local pin matching with live external image search, persistent search history chips, and an "Ideas for you" category grid.
- **Pin Details & Engagement (`PinDetailView`)**: Hero image transitions, pinch-to-zoom (`InteractiveViewer`), creator follow toggle, live comments section, "More like this" recommendations, and a modal **Save to Board** sheet.
- **Boards & Collections (`BoardsView` / `BoardDetailView`)**: Signature 3-image collage board cards, secret board privacy toggle, and full edit/delete management.
- **Create Pin Studio (`CreatePinView`)**: Media selection from photo library, camera (`image_picker`), image URL, or curated samples, with automatic aspect-ratio calculation and local publishing.
- **Profile Hub (`ProfileView`)**: User header with stats and a pinned segmented `TabBar` for **Created**, **Saved**, and **Boards**.

---

## 🛠️ Tech Stack

- **Language:** Dart (`^3.13.4`)
- **Framework:** Flutter (`stable` channel via FVM, built on Flutter 3.47.5)
- **Local Persistence:** `shared_preferences` (`^2.2.3`)
- **Reverse-Engineering Tooling:** [REA (`morluto/rea`)](https://github.com/morluto/rea)
- **Tools & Libraries:**
  - `flutter_riverpod` (`^2.5.1`) — State management
  - `go_router` (`^14.2.0`) — Declarative & shell navigation
  - `flutter_staggered_grid_view` (`^0.7.0`) — Masonry waterfall grid
  - `cached_network_image` (`^3.3.1`) — Network image caching
  - `image_picker` (`^1.1.2`) — Gallery & camera media selection
  - `http` (`^1.2.1`) — External API requests
  - `uuid` (`^4.4.0`) — Unique ID generation for new pins and comments
  - `flutter_lints` (`^6.0.0`) — Static lint rules

---

## 🏗️ Project Structure

```text
pinterest_flutter/
├── .fvmrc
├── pubspec.yaml
├── README.md
└── lib/
    ├── app.dart                             # MaterialApp.router with light & dark themes
    ├── main.dart                            # App entry point & Riverpod ProviderScope
    ├── core/
    │   └── services/
    │       ├── api_service.dart             # Openverse & Wikipedia image search client
    │       └── storage_service.dart         # SharedPreferences wrapper
    ├── data/
    │   ├── board_repository.dart            # Board loading & persistence
    │   ├── pin_repository.dart              # Pin, likes & saves persistence
    │   └── seed_data.dart                   # Initial seed pins, boards & categories
    ├── model/
    │   ├── author_model.dart
    │   ├── board_model.dart
    │   ├── comment_model.dart
    │   └── pin_model.dart
    ├── ui/
    │   ├── ui.dart                          # AppTheme (light & dark) + exports
    │   ├── tokens/
    │   │   ├── colors.dart                  # Brand #E60023 & surface/text tokens
    │   │   ├── spacing.dart                 # Spacing & border radius tokens
    │   │   └── typography.dart              # TextStyle tokens
    │   └── widgets/
    │       └── app_image.dart               # Unified network & local file image widget
    ├── view_model/
    │   ├── boards_view_model.dart
    │   ├── feed_view_model.dart
    │   └── search_view_model.dart
    └── views/
        ├── boards/                          # BoardsView, BoardDetailView, BoardCard, EditBoardDialog
        ├── create_pin/                      # CreatePinView
        ├── home/                            # HomeView, CategoryBar, PinCard
        ├── navigation/                      # app_router.dart, ScaffoldWithNavBar
        ├── pin_detail/                      # PinDetailView, CommentsSection, SaveToBoardSheet
        ├── profile/                         # ProfileView
        └── search/                          # SearchView
```

---

## ⚙️ Installation & Setup

### Prerequisites
- [Flutter SDK](https://docs.flutter.dev/get-started/install) (Dart `^3.13.4` / Flutter `stable`)
- [FVM](https://fvm.app/) (optional; `.fvmrc` is pinned to `stable`)
- Chrome, Xcode (macOS/iOS), or Android Studio (Android) depending on target platform

### Clone the Repository
```bash
git clone https://github.com/shamininayagam/pinterest-rev.git
cd pinterest_flutter
```

### Install Dependencies
```bash
flutter pub get
# Or with FVM:
fvm flutter pub get
```

### Run the Project
```bash
# Chrome (Web)
flutter run -d chrome

# macOS Desktop
flutter run -d macos

# iOS Simulator
open -a Simulator && flutter run -d ios

# Android Emulator / Device
flutter run -d android
```

---

## 💻 Usage

1. **Browse & Filter:** Scroll the Home waterfall feed and tap category pills (`Architecture`, `Interior`, `Tech`, `Coffee`, etc.) to filter pins.
2. **Save & Like:** Tap the **Save** pill or heart icon on any pin card; changes persist locally via `SharedPreferences`.
3. **Inspect & Comment:** Tap any pin to open `PinDetailView`, pinch to zoom, post comments, or choose a board via **Save to Board**.
4. **Search Live:** Open the **Search** tab to filter local pins and fetch live images from external APIs, or tap recent search chips.
5. **Create Pins:** Use the **+** tab to pick an image from your gallery, camera, URL, or sample set, assign a board/category, and publish to the feed.
6. **Manage Boards & Profile:** Open the **Profile** tab to switch between **Created**, **Saved**, and **Boards**, or tap a board to edit/delete it.

---

## 🔌 External APIs Consumed

This is a client-side application (no custom backend server). Live image search in `lib/core/services/api_service.dart` queries:

| Provider | Method | Endpoint | Purpose |
| :--- | :--- | :--- | :--- |
| **Openverse** (Primary) | `GET` | `https://api.openverse.org/v1/images/?q=<query>&page_size=24` | Live Creative Commons image search |
| **Wikipedia** (Fallback) | `GET` | `https://en.wikipedia.org/w/api.php?action=query&generator=search&gsrsearch=<query>...` | Fallback media search when Openverse fails or returns empty |

---

## 🧪 Testing & Verification

Static analysis was run across `lib/` using Flutter's built-in analyzer (`flutter_lints`):

```bash
flutter analyze lib/
# Output: No issues found!
```

> **Note:** Automated unit and widget tests have not been implemented yet. Once added under `test/`, they can be run with:
> ```bash
> flutter test
> ```

---

## 📚 What I Learned

- **Reverse-Engineering to Clean-Room Implementation:** Using [REA (`morluto/rea`)](https://github.com/morluto/rea) to analyze product behavior and translate a web prototype (`pinterest-app`) into an idiomatic Flutter app.
- **Preventing Layout Shift in Masonry Grids:** Reserving exact aspect ratios (`height / width`) with dominant-color placeholders prevents cards from jumping while network images load.
- **Unified Media Rendering (`AppImage`):** Created a single widget to seamlessly handle both remote URLs (`CachedNetworkImage`) and local device paths (`Image.file`) from `image_picker`.
- **Resilient Live Search:** Implementing a primary API (Openverse) with an automatic fallback (Wikipedia) keeps search functional even when one upstream service fails or rate-limits.
- **Nested Shell Navigation:** Using GoRouter's `StatefulShellRoute.indexedStack` preserves scroll and tab state across bottom navigation tabs while pushing `/pin/:id` and `/board/:id` full-screen over the root navigator.

---

## 🔮 Future Improvements

- Add unit tests for `FeedNotifier`, `BoardsNotifier`, `SearchViewModel`, and widget tests for key screens.
- Connect a real backend (e.g., Firebase or Supabase) for multi-device sync, user authentication, and shared boards.
- Support drag-and-drop pin reordering within boards and deep-link sharing.
