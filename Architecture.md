# Architecture

This section explains the overall architecture and key components used in the Android-News-App.

---

## Architecture Pattern: MVVM (Model-View-ViewModel)

- **Model:**  
  Handles data operations such as fetching news from the API, parsing JSON, and caching if any.

- **View:**  
  The UI layer built using XML layouts and Jetpack Compose (if applicable), which observes data changes from the ViewModel.

- **ViewModel:**  
  Acts as a bridge between Model and View. It holds LiveData or StateFlow to notify the View about data changes without exposing the data source.

---

## Key Libraries and Tools

- **Retrofit:** For making HTTP requests to fetch news data.
- **Coroutine / Flow:** For asynchronous operations and managing background threads.
- **LiveData / StateFlow:** For observable data streams between ViewModel and View.
- **Android Jetpack Components:** ViewModel, Lifecycle, Navigation.
- **Material Design Components:** For UI styling and consistency.
- **Gradle:** Build automation.

---

## Package Structure (example)

