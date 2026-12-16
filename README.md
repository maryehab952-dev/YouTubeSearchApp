# YouTube Video Search App

An Android application built with Java in Android Studio that searches YouTube videos using the YouTube Data API v3 and displays results in a RecyclerView with thumbnails loaded via Glide.

## Features
- Search YouTube videos by keyword using an EditText and search button or keyboard action.
- Fetch video results from YouTube Data API v3 off the main thread.
- Display video title, description, publish time, channel title, and thumbnail in a RecyclerView.
- Show and hide a ProgressBar during loading.
- Handle empty input, network failures, no results, and API key errors.

## Setup Steps
1. Clone or download the repository.
2. Open the project in Android Studio.
3. Let Gradle sync finish, then run the app on an emulator or physical Android device with internet access.