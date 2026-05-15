# Student Assistant Application System

A complete Flutter mobile and web application built for university IT departments to streamline the application, management, and tracking of Student Assistant positions. 

Built with **Flutter**, **Provider**, and **Supabase**, this project follows a strict **MVVM (Model-View-ViewModel)** architecture for maximum scalability, testability, and clean separation of concerns.

## Features

### Student Portal
- **Role-Based Authentication**: Secure login system that verifies student credentials.
- **Application Dashboard**: View real-time statuses (Pending, Approved, Rejected) of all submitted applications.
- **Dynamic Application Form**: Select academic level, year of study, target modules, and upload supporting documents (CV/Transcripts).
- **Edit & Delete**: Modify pending applications or safely withdraw them.

### Admin Portal
- **Global Dashboard**: View every application submitted across the university.
- **Live Filtering & Search**: Instantly filter applications by status, student name, or ID using reactive Provider state.
- **One-Click Approvals**: Approve or reject applications directly from the dashboard.
- **Student Insights**: View full student details and attached documents for informed decision-making.

## Tech Stack
- **Frontend**: Flutter & Dart (Material 3 UI, Responsive Layouts)
- **State Management**: Provider (ChangeNotifier)
- **Backend & Database**: Supabase (PostgreSQL)
- **Authentication**: Supabase Auth
- **Storage**: Supabase Storage (for document uploads)

## Project Setup Guide

### Prerequisites
1. Install [Flutter SDK](https://docs.flutter.dev/get-started/install).
2. Install an IDE like VS Code or Android Studio.
3. Create a free account on [Supabase](https://supabase.com).

### 1. Database Setup
1. Create a new Supabase project.
2. In the SQL Editor, create the following tables:
   - `users` (id, email, role, first_name, last_name)
   - `applications` (id, student_id, year_of_study, academic_level, status, document_url)
   - `modules` (id, module_code, module_name)
   - `application_modules` (application_id, module_id)
3. Set up Row-Level Security (RLS) policies so students can only view their own data, while admins can view all.

### 2. Run the Application
1. Clone this repository.
2. Open the terminal in the project root (`TPG316C_2026PROJECT`).
3. Run `flutter pub get` to install dependencies.
4. Open `lib/main.dart` and insert your Supabase URL and Anon Key:
   ```dart
   await Supabase.initialize(
     url: 'YOUR_SUPABASE_PROJECT_URL',
     anonKey: 'YOUR_SUPABASE_ANON_KEY',
   );
   ```
5. Run the app: `flutter run`

## Architecture Highlights
- **Responsive Layout**: Reusable wrapper components ensure the app looks professional on mobile, tablet, and web browsers.
- **Centralized Routing**: Clean, string-based route constants with active Route Guards preventing unauthorized access.
- **Reusable UI**: Extracted `StatusChip` and generic Action Dialogs reduce boilerplate and guarantee consistency.
