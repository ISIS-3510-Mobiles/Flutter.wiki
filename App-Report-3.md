# Team 24 - Dart

## Highlights
### 1. Repo Link
https://github.com/ReVanced

### 2. EC

### 3.  Caching Strategie

### 4. Memory Management Strategies

For the **ReVanced Manager** app, memory management is essential to ensure optimal performance, given the app's complexity in handling patches, background tasks, and user interactions. Here's an evaluation of the memory management strategies used:

#### a. Memory Mechanisms Used by the App

**ReVanced Manager** uses the following memory management strategies:

1. **State Management with Stacked Architecture**:
   - The app uses the **Stacked** package for managing state. It separates logic from UI components, ensuring that state changes do not cause unnecessary rebuilds, thus optimizing memory usage.

2. **Dart Garbage Collection**:
   - Dart uses automatic garbage collection to manage memory. The app relies on Dart’s built-in garbage collector to release memory when objects are no longer referenced, which helps maintain low memory usage.

3. **Caching Mechanisms**:
   - The app uses caching strategies via the **`flutter_cache_manager`** and **`dio_cache_interceptor`** libraries. These are used to store network responses temporarily, reducing memory overhead by avoiding repeated network calls.

#### b. Code Snippets and Explanation

1. **State Management (Stacked)**:
   - In the `PatchesSelectorView` [code](https://github.com/ReVanced/revanced-manager/blob/main/lib/ui/views/patches_selector/patches_selector_view.dart), the app uses the `ViewModelBuilder` from the Stacked package to manage the state of the view. It efficiently updates the UI only when necessary.
   ```dart
   return ViewModelBuilder<PatchesSelectorViewModel>.reactive(
     onViewModelReady: (model) => model.initialize(),
     viewModelBuilder: () => PatchesSelectorViewModel(),
     builder: (context, model, child) => Scaffold(
       // UI components here
     ),
   );
   ```
   - **Functionality**: The `ViewModel` isolates the state logic from the view, ensuring efficient memory use by updating only when needed.

2. **Caching (flutter_cache_manager and dio_cache_interceptor)**:
   - The app uses caching for network requests. Here’s a sample configuration using the `dio_cache_interceptor`:
   ```dart
   final dio = Dio();
   dio.interceptors.add(DioCacheInterceptor(
     options: CacheOptions(
       store: MemCacheStore(), // Memory cache store
       policy: CachePolicy.request, // Cache the responses
     ),
   ));
   ```
   - **Functionality**: This mechanism is associated with storing API responses temporarily to avoid repeated network calls, saving memory and processing power.

3. **Garbage Collection (Dart’s GC)**:
   - The app leverages Dart’s automatic garbage collection, but it’s not explicitly coded. The GC ensures that objects no longer in use (like temporary variables or detached widgets) are cleaned up automatically.
   - **Functionality**: This is inherently tied to all aspects of the app, such as managing UI components (widgets) and data objects, ensuring memory is freed when they’re no longer needed.

#### c. Functionality Associated with Each Mechanism

- **State Management (Stacked)**: Manages UI updates and logic separation, ensuring efficient use of memory while interacting with the UI.
- **Caching**: Improves performance and reduces memory consumption by caching frequently used data like network responses.
- **Garbage Collection**: Provides overall memory management by clearing unused objects in the background, which is essential for the app’s smooth performance.

#### d. Persisted Data Analysis

1. **Persistent vs. Transient Data**:
   - **Persistent Data**: User settings, patch selections, and configuration preferences should be stored persistently using local storage (e.g., `shared_preferences` or a database) to maintain data across sessions.
   - **Transient Data**: API responses or UI state information that only needs to exist during the app’s active session can be stored in memory (RAM) temporarily.

2. **Private vs. Public Space**:
   - **Private Space**: Sensitive data (like user settings or cached API responses) should be stored in the app’s private space to ensure it remains secure and inaccessible to other apps.
   - **Public Space**: If the app stores less sensitive, large data files (e.g., downloaded patch files), it could use a public directory, making it accessible for other tools or file management apps.

By using these memory management strategies, **ReVanced Manager** ensures it remains efficient and responsive while keeping memory usage low and maintaining user data security.

### 5. Threading/concurrency Strategies
