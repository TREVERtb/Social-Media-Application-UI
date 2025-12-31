# SocialVibe - Social Media Application UI Walkthrough

Welcome to **SocialVibe**, a premium, feature-rich social media application UI built with Next.js. This document provides a complete overview of the project's architecture, features, and design implementation.

## 🚀 1. Project Overview
SocialVibe is designed to demonstrate a modern "Glassmorphism" aesthetic with a dark-themed user interface. It focuses on a smooth user experience, responsive layouts, and interactive components.

## 🛠️ 2. Technology Stack
- **Framework**: Next.js 14+ (App Router)
- **Styling**: Vanilla CSS Modules (for maximum performance and isolation)
- **Design System**: Global CSS Variables (`globals.css`) for consistent colors, spacing, and shadows.
- **Data**: Static Mock Data (`lib/mockData.js`) simulating a real backend.

---

## ✨ 3. Core Features

### 🏠 Home Feed (`app/page.js`)
The heart of the application, featuring:
- **Quick Post Box**: A personalized area to start creating posts.
- **Stories Carousel**: A horizontal scrolling bar showing user updates with "active story" animations.
- **Smart Filters**: 
    - **All**: Shows the entire global feed.
    - **Following**: Dynamically filters posts based on the `currentUser` following list.
    - **Trending**: Highlights high-engagement posts (>2k likes).
- **Infinite Scroll Simulation**: A "Load More" system to manage content display.

### 👤 Profile Pages (`app/profile/`)
- **Main Profile**: Showcases the logged-in user's stats, bio, and post history.
- **Dynamic Profiles (`[id]/page.js`)**: Real-time routing to any user's profile from the feed or suggestions.
- **Tabs**: Smooth switching between Posts, Media (images), and Likes.

### 🧩 Components
- **PostCard**: Handles likes, bookmarks, and comments with local state.
- **Sidebar & BottomNav**: Responsive navigation that adapts from desktop sidebar to mobile bottom bar.
- **Suggestions Sidebar**: A personalized "Suggested for you" list with interactive follow toggles.

---

## 🎨 4. Design Philosophy: Glassmorphism
The app uses a consistent design language defined in `globals.css`:
- **Translucency**: `rgba(20, 20, 25, 0.7)` backgrounds with `backdrop-filter: blur(20px)`.
- **Glow Effects**: Subtle primary-colored box shadows to create depth.
- **Typography**: Uses modern sans-serif fonts with gradient headers for a premium feel.
- **Animations**: Smooth transitions for hover states, modal-like sheet interactions, and page loads.

---

## 📂 5. File Structure
```text
/app
  /profile        # User profile routes
  /messages       # Messaging UI
  /notifications  # Activity feed
  layout.js       # Root layout with sidebar/navbar
  globals.css     # Design system & tokens
/components       # Reusable UI parts (PostCard, Sidebar, etc.)
/lib              # Mock data and helper functions
/public           # Assets and images
```

---

## 🚧 6. How to Extend
1. **Real Data**: Replace `lib/mockData.js` with API calls using `fetch` or a client like `TanStack Query`.
2. **Post Creation**: Implement the logic in `app/create/page.js` to add posts to a global state manager (like Zustand or Redux).
3. **Authentication**: Wrap the `layout.js` in an Auth provider (e.g., NextAuth.js).
---

## 🗺️ 7. Application Flow Diagram

The following diagram illustrates how a user navigates through the SocialVibe ecosystem:

```mermaid
graph TD
    A[User Visits SocialVibe] --> B{Root Layout}
    B --> C[Sidebar Navigation]
    B --> D[Main Content Area]
    B --> E[Bottom Nav - Mobile]

    D --> F[Home Page - Feed]
    F --> F1[Quick Post Box]
    F --> F2[Stories Carousel]
    F --> F3[Feed Filters: All / Following / Trending]
    F --> F4[PostCard Component]

    F1 --> G[Create Post Page]
    F4 --> H[Local Interactions: Like / Comment]
    F4 --> I[Dynamic Profile /profile/id]

    C --> J[Messages Page]
    C --> K[Notifications Page]
    C --> L[User's Personal Profile]
```

## 🖼️ 8. Visual Architecture
*Architecture Infographic: `socialvibe_flow_diagram.png`*

---
*Created by Antigravity - Optimized for modern web experiences.*
