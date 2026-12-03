# Profile Card App (`profile_card_app`)

## 1. Project Title
**Profile Card App — A Single-Screen Responsive Flutter Application**

---

## 2. Introduction
The **Profile Card App** is a beginner-friendly mobile and web user interface built using **Flutter** and **Dart** with **Material 3** design principles. It displays a clean, centered digital profile card for a student (**Avyay J Das — BCA Student**), including an avatar with initials and structured contact details (email, phone number, and location).

The application is designed to be simple, well-organized, and easy to understand for students learning Flutter's widget tree, layout alignment, reusable components, and responsive screen handling.

---

## 3. Objective
The main objectives of this project are:
- To understand the structure of a standard Flutter project (`lib/`, `test/`, `pubspec.yaml`).
- To design a modern, minimal **Material 3** user interface using a consistent blue-and-white color palette.
- To learn core Flutter layout widgets (`Column`, `Row`, `Container`, `Card`, `Padding`, `SizedBox`, `Center`, `ConstrainedBox`).
- To build and reuse a custom `StatelessWidget` (`ContactRow`) to avoid repeating UI code.
- To make the layout responsive and accessible across small, medium, and large mobile screens without text overflow.

---

## 4. Software and Tools Used
- **Flutter SDK:** `3.47.7` (Stable Channel)
- **Dart SDK:** `3.13.5`
- **Android Toolchain:** Android SDK `36.0.0`
- **Web Browser (Preview & Testing):** Google Chrome / Microsoft Edge
- **Testing & Analysis Tools:** `flutter analyze`, `flutter test` (`flutter_test`), `flutter_lints` (`^6.0.0`)
- **Code Editor / IDE:** VS Code / Android Studio

---

## 5. Technologies Used
- **Flutter:** Cross-platform UI toolkit used to build the application interface from a single Dart codebase.
- **Dart:** Object-oriented programming language used to write widgets, layouts, and widget tests.
- **Material 3 (`useMaterial3: true`):** Google's modern design system configured with `ColorScheme.fromSeed` using a blue seed color (`#1565C0`).

---

## 6. Flutter Widgets Used and Their Functions

### Core & Screen Structure Widgets
| Widget | File | Function in the App |
| :--- | :--- | :--- |
| **`MaterialApp`** | `lib/main.dart` | Root widget that configures the app title, Material 3 theme, and home screen (`ProfileScreen`). |
| **`Scaffold`** | `lib/screens/profile_screen.dart` | Provides the basic page structure, light background (`#F3F6FB`), `AppBar`, and body. |
| **`AppBar`** | `lib/screens/profile_screen.dart` | Displays the centered `"My Profile"` title bar at the top of the screen. |
| **`SafeArea`** | `lib/screens/profile_screen.dart` | Keeps the content away from device notches, status bars, and bottom navigation bars. |

### Layout, Styling & Responsiveness Widgets
| Widget | File | Function in the App |
| :--- | :--- | :--- |
| **`Center`** | `lib/screens/profile_screen.dart` | Centers the profile card horizontally and vertically on the screen. |
| **`SingleChildScrollView`** | `lib/screens/profile_screen.dart` | Allows vertical scrolling on very short screens or when large accessibility font sizes are enabled. |
| **`ConstrainedBox`** | `lib/screens/profile_screen.dart` | Limits the maximum width of the card to `380` logical pixels so it looks balanced on larger screens. |
| **`Card`** | `lib/screens/profile_screen.dart` | Renders the white rounded profile container with subtle elevation and a light border. |
| **`Padding`** | `lib/screens/profile_screen.dart`, `lib/widgets/contact_row.dart` | Adds inner spacing around the card content, designation badge, and contact rows. |
| **`Column`** | `lib/screens/profile_screen.dart`, `lib/widgets/contact_row.dart` | Stacks widgets vertically (avatar, name, role, divider, and contact rows; and label + value inside `ContactRow`). |
| **`Row`** | `lib/widgets/contact_row.dart` | Arranges the icon badge and contact text side by side horizontally. |
| **`Container`** | `lib/widgets/contact_row.dart` | Creates the `40×40` soft-blue rounded square background behind each contact icon. |
| **`DecoratedBox`** | `lib/screens/profile_screen.dart` | Styles the circular halo frame around the avatar and the rounded pill behind `"BCA Student"`. |
| **`SizedBox`** | `lib/screens/profile_screen.dart`, `lib/widgets/contact_row.dart` | Adds fixed vertical and horizontal gaps between widgets for clean visual spacing. |
| **`Expanded`** | `lib/widgets/contact_row.dart` | Gives the contact text column all remaining horizontal space inside the `Row` so long text wraps instead of overflowing. |

### Display & Accessibility Widgets
| Widget | File | Function in the App |
| :--- | :--- | :--- |
| **`CircleAvatar`** | `lib/screens/profile_screen.dart` | Displays the circular blue profile badge containing the initials `"AV"`. |
| **`Text`** | `lib/screens/profile_screen.dart`, `lib/widgets/contact_row.dart` | Displays the AppBar title, initials, user name, student designation, and contact details. |
| **`Icon`** | `lib/widgets/contact_row.dart` | Displays Material icons (`Icons.email_outlined`, `Icons.phone_outlined`, `Icons.location_on_outlined`). |
| **`Divider`** | `lib/screens/profile_screen.dart` | Draws a thin horizontal line separating the profile header from the contact section. |
| **`Semantics`** | `lib/widgets/contact_row.dart` | Groups each contact row's label and value for screen-reader accessibility. |

### Custom Reusable Widget
- **`ContactRow` (`lib/widgets/contact_row.dart`):** A custom `StatelessWidget` that accepts `icon`, `label`, and `value` parameters so Email, Phone, and Location rows share the exact same layout and styling.

---

## 7. Project Development Steps
1. **Project Initialization:** Created a standard Flutter project named `profile_card_app` using `flutter create profile_card_app`.
2. **Theme & Entry Setup (`lib/main.dart`):** Configured `MaterialApp` with `useMaterial3: true`, disabled the debug banner, set a blue seed color (`#1565C0`), and pointed `home` to `ProfileScreen`.
3. **Reusable Component (`lib/widgets/contact_row.dart`):** Built the `ContactRow` `StatelessWidget` using `Semantics`, `Padding`, `Row`, `Container`, `Icon`, `SizedBox`, `Expanded`, `Column`, and `Text`.
4. **Profile Screen UI (`lib/screens/profile_screen.dart`):** Implemented `ProfileScreen` with an `AppBar` titled `"My Profile"`, a centered `Card` inside `ConstrainedBox` and `SingleChildScrollView`, the `"AV"` `CircleAvatar`, `"Avyay J Das"` heading, `"BCA Student"` pill badge, `Divider`, and three `ContactRow` items.
5. **Visual Polish & Accessibility:** Added high-contrast text colors, consistent spacing, rounded corners, subtle card elevation, `softWrap: true` for long text, and `const` constructors throughout.
6. **Code Inspection & Testing:** Verified the project with `flutter analyze`, `flutter build web`, and automated widget tests in `test/widget_test.dart` across small, medium, and large screen sizes.

---

## 8. Application Features
- **Material 3 AppBar:** Clean blue top bar displaying `"My Profile"`.
- **Centered Profile Card:** White rounded card with subtle shadow and border over a light `#F3F6FB` background.
- **Circular Initials Avatar:** Blue `CircleAvatar` with a soft blue outer halo displaying `"AV"`.
- **Student Identity Header:** Bold display name (`Avyay J Das`) paired with a styled designation pill (`BCA Student`).
- **Reusable Contact Rows:** Separate, vertically aligned rows for:
  - **Email:** `avyay.j.das@example.com` (with email icon)
  - **Phone:** `+91 98765 43210` (with phone icon)
  - **Location:** `Kochi, Kerala, India` (with location icon)
- **Responsive & Accessible Layout:** Adapts cleanly to small Android phones (`320×568`, `360×640`), medium phones (`390×844`, `412×915`), large phones (`480×960`, `600×1024`), landscape screens, and `1.5x` accessibility font scaling without layout overflow.

---

## 9. Screenshots
*(Replace the placeholders below with actual screenshots captured from your Android emulator, physical device, or Chrome browser.)*

### 9.1 Small Android Mobile View (`320×568` / `360×640`)
> `[Insert Screenshot Here: Profile Card App on a Small Android Phone]`

### 9.2 Medium / Standard Mobile View (`390×844` / `412×915`)
> `[Insert Screenshot Here: Centered Profile Card on a Medium Mobile Screen]`

### 9.3 Large Mobile / Web Browser View (`480×960` / Chrome)
> `[Insert Screenshot Here: Profile Card App Showing Max-Width Centering on a Larger Screen]`

---

## 10. Testing and Results
Static code analysis, web compilation, and automated widget tests were executed on the final codebase:

| Check / Test Case | Command Used | Result |
| :--- | :--- | :--- |
| **Static Code Analysis** | `flutter analyze` | **Passed** — `No issues found!` |
| **Web Build Check** | `flutter build web` | **Passed** — `Built build\web` with zero compile errors |
| **Small Android Mobile Screens (`320×568`, `360×640`)** | `flutter test` | **Passed** — No horizontal overflow; all details visible and aligned |
| **Medium Mobile Screens (`390×844`, `412×915`)** | `flutter test` | **Passed** — Card centered horizontally and vertically |
| **Large Mobile Screens (`480×960`, `600×1024`)** | `flutter test` | **Passed** — Card capped at `380px` width and centered |
| **Accessibility Text Scaling (`320×568` at `1.5x`)** | `flutter test` | **Passed** — Zero overflow; scrollable access to all rows |
| **Landscape (`568×320`) & Ultra-Narrow (`260×568`)** | `flutter test` | **Passed** — Zero exceptions; smooth vertical scrolling |

**Summary:** All **5 automated widget test groups** passed (`+5: All tests passed!`) and `flutter analyze` reported zero warnings or errors.

---

## 11. Conclusion
The **Profile Card App** successfully meets all beginner project requirements using clean, readable, and well-structured Flutter and Dart code. By separating the screen layout (`ProfileScreen`) from the reusable row component (`ContactRow`), applying Material 3 styling, and verifying responsiveness across multiple mobile screen dimensions, the project demonstrates foundational Flutter UI development skills in a practical single-screen application.
