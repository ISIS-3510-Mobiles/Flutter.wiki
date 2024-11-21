

# [Repo Link](https://github.com/ReVanced)


---

**ReVanced Manager Performance Analysis Report**

---

## **1. Introduction**

This report provides a detailed analysis of ReVanced Manager's performance across 10 typical user scenarios. Each scenario has been profiled for GPU rendering, overdrawing, memory management, and threading to understand application efficiency, identify potential bottlenecks, and recommend optimizations.

---

## **2. Scenario Definitions**

The following scenarios capture common user interactions within the ReVanced Manager application, providing a basis for in-depth profiling and performance evaluation.

---

**Scenario List**

1. **App Launch and Home Screen Navigation**  
   *User opens ReVanced Manager and navigates to the home screen to view options.*

2. **Application Patching Workflow**  
   *User selects an app to patch, configures settings, and initiates the patching process.*

3. **Check for Updates**  
   *User checks for updates on installed applications and views the update status.*

4. **Browse Patch Library**  
   *User explores the patch library, viewing available patches and reading descriptions.*

5. **Apply Patch and View Logs**  
   *User applies a patch, views logs, and monitors real-time patching progress.*

6. **View Patched Applications**  
   *User navigates to the “Patched Apps” section, reviewing details of previously patched apps.*

7. **Settings Customization**  
   *User customizes settings, enabling or disabling features within the application.*

8. **Notification Handling**  
   *User receives and interacts with a notification related to patching status or updates.*

9. **Patch Removal**  
   *User selects and removes a patch from an application, restoring it to its original state.*

10. **Background Synchronization**  
   *User leaves the app open, allowing it to sync data or check for updates in the background.*

---

## **3. Profiling and Analysis**

For each scenario, profiling tools were used to evaluate the following performance metrics: GPU rendering, overdrawing, memory management, and threading.

### Scenario Analysis

#### Scenario 1: App Launch and Home Screen Navigation

In this scenario, the user opens the ReVanced Manager app and navigates to the home screen to view available options. The analysis will focus on how GPU rendering impacts the initial loading of the app and its smoothness as the home screen is displayed. Overdrawing will be examined to identify areas where the app might be unnecessarily rendering elements multiple times. Memory management will be assessed to determine if there are any leaks or inefficiencies during the app's startup, and threading will be analyzed to observe how the app handles multiple tasks during the launch process.

- **GPU Rendering Analysis:** 
<img width="1622" alt="image" src="https://github.com/user-attachments/assets/da5c5d67-9771-46d3-81d5-94259f30e8b4">

Overall GPU Activity: The analysis shows a total duration of 1 minute and 33 seconds (1.55 minutes), with significant GPU involvement, although the app’s GPU workload appears to be intermittent rather than continuous. This suggests that while the app is active, the GPU is not constantly engaged, which could imply optimization opportunities for smoother transitions or background tasks.

Strengths:

The app doesn't show excessive GPU workload, and the time spent on rendering is relatively low compared to other resource-intensive tasks.
The Sleeping state for the majority of time indicates that the GPU isn't being constantly taxed, which could be a sign of efficient use of resources.

Potential Problems:

Frequent waiting for GPU events, while not excessive, could signal that GPU tasks are being delayed, possibly due to inefficiencies in how GPU resources are allocated or managed.
The app may benefit from improved GPU resource management to minimize idle times and reduce the frequency of waiting events.

Optimization Recommendations:

Rendering Pipeline: Given that most of the GPU’s activity is spent in "waiting" states, it’s essential to examine how GPU tasks are being triggered and whether the rendering pipeline is efficient. Minimizing delays between tasks and optimizing asynchronous GPU calls could smooth out the app’s launch experience.
Micro-Optimizations: optimizing the long-running events associated with waiting for more time-sensitive tasks to process. While these delays are quite small in microseconds, they can accumulate over time, contributing to a perceived delay in responsiveness during app navigation.


- **Overdrawing:**

![Captura de pantalla 2024-11-21 a la(s) 1 18 47 a  m](https://github.com/user-attachments/assets/5eb52685-5790-41fe-9ab1-fb60b6be02a8)

There doesn't seem to be overdrawing in this particular scenario.

Blue: No overdraw (ideal scenario).
 
Green: One overdraw.
 
Red: Two overdraws.
 
Pink: More than two overdraws (this indicates severe overdraw and should be avoided).

- **Memory Management:** 

<img width="1637" alt="Captura de pantalla 2024-11-21 a la(s) 1 01 31 a  m" src="https://github.com/user-attachments/assets/b765c214-a074-43b2-9bc1-eea4934583b0">

Memory Usage: At the time of the launch, the app consumes around 354.2 MB of memory, with notable memory distribution as follows:

Java: 17.5 MB
Native: 33.9 MB
Code: 38.4 MB
Others: 263.1 MB The total memory consumption appears to be significant, especially the "Others" category, which likely includes resources and temporary data being loaded during startup. To optimize, it's essential to analyze what falls under the "Others" category and determine if there are unnecessary objects being held in memory during app launch. Additionally, memory usage from the Flutter MainActivity (38.1 MB of Native memory) and Java (10.9 MB) could also be reviewed for potential optimizations.

Memory Allocation: The absence of allocated memory tracking could point to areas where memory management practices need to be reviewed. For instance, garbage collection (GC) might not be happening frequently enough or the app might be holding onto resources longer than necessary, contributing to higher memory usage during the initial launch. The GC seems to have been called twice in the time we inspected the app. 

Optimization Recommendations:
Memory Optimization: Look into the high "Others" category and the memory retention patterns. Optimizing the loading and disposal of objects, especially during startup, will help reduce the app's memory footprint. Consider using memory management libraries for potential leak detection.


- **Threading:** 

<img width="1680" alt="image" src="https://github.com/user-attachments/assets/5c81f913-2ec2-4892-a1b5-a7cd78aaa088">

During the App Launch and Home Screen Navigation scenario, the profiler provides critical insights into the app's CPU, memory, and thread usage, highlighting potential performance issues and areas for optimization.

A total of 72 threads are recorded during the launch phase, including essential threads like RenderThread, UI, and Raster. This indicates that the app is performing multiple concurrent operations, possibly for UI rendering and Dart execution. However, the presence of several threads, such as AsyncTask and DartWorker, suggests that some tasks may be running in parallel, which can help with performance but also adds complexity. Optimizing thread management and ensuring that tasks are properly distributed across threads can reduce the load on critical threads like UI and RenderThread.

Optimization Recommendations:
Thread Management: Review the threads to ensure that no thread is being blocked or overburdened. Specifically, avoid heavy computations or network requests on the main thread, which could lead to janky UI or slow app startup.


#### Scenario 2: Application Patching Workflow
- **GPU Rendering Analysis:** 
- **Overdrawing:** 
- **Memory Management:** 
- **Threading:**

#### Scenario 3: Check for Updates
- **GPU Rendering Analysis:**
- **Overdrawing:** 
- **Memory Management:** 
- **Threading:**

#### Scenario 4: Browse Patch Library

When the user browses the patch library, they explore various available patches and read their descriptions. The analysis will examine GPU rendering to assess how quickly the app renders the patch library’s UI and images. Overdrawing will be scrutinized to check if redundant renderings are causing unnecessary load on the GPU. Memory management will be reviewed to ensure that resources are properly handled while navigating through the library, without excessive memory consumption. Threading will also be analyzed to understand how the app manages multiple processes during this interaction, ensuring there are no performance bottlenecks or main thread blockages.

- **GPU Rendering Analysis:** 
<img width="1638" alt="image" src="https://github.com/user-attachments/assets/7838458a-f021-4f13-a279-e23bcede03d9">

The GPU completion data indicates that the application is performing GPU tasks related to rendering, and it is important to evaluate both the rendering time and any potential problems during this process.

Duration: The analysis shows that the total time taken for GPU tasks in this scenario is 27.08 seconds, which indicates the overall time spent on GPU operations for rendering during the Browse Patch Library interaction.

Waiting for GPU: Several events, such as "waiting for GPU", indicate that the application is waiting for the GPU to complete tasks. For example, the top event "waiting for GPU" occurred multiple times, and the longest waiting times were recorded at around 1 ms to 1.96 ms. These relatively short delays suggest that while the app may not be highly GPU-bound, there are brief periods where rendering tasks are queued for processing.

Rendering Efficiency: The fact that there are several waiting for GPU events with low CPU self-time and high wall time (e.g., waiting for GPU... Wall Duration 1.96 ms and waiting for GPU... Wall Duration 1 ms) suggests that while GPU utilization is generally low, there are moments where the rendering pipeline could benefit from optimization. If these waits are repeated often in high-demand scenarios, it could indicate that the GPU is not being efficiently utilized, possibly due to delays in resource loading or synchronization issues.


Strengths:

The app doesn't show excessive GPU workload, and the time spent on rendering is relatively low compared to other resource-intensive tasks.
The Sleeping state for the majority of time indicates that the GPU isn't being constantly taxed, which could be a sign of efficient use of resources.

Potential Problems:

Frequent waiting for GPU events, while not excessive, could signal that GPU tasks are being delayed, possibly due to inefficiencies in how GPU resources are allocated or managed.
The app may benefit from improved GPU resource management to minimize idle times and reduce the frequency of waiting events.

Optimizations:

Optimize GPU Rendering Path: Investigate how the app manages its GPU operations. Consider techniques like batching rendering tasks or reducing unnecessary frame redraws to improve the overall GPU usage.

Reduce Wait Times: Look for potential inefficiencies in the app's rendering code that could be causing GPU waits. For example, look for areas where resources like textures or assets are loaded asynchronously, which could be optimized.

Enhance Thread Management: While the thread state is mostly "Sleeping," it may be beneficial to review thread synchronization and ensure that tasks are completed in parallel, reducing unnecessary delays caused by waiting for GPU processing.


- **Overdrawing:**
<img width="1264" alt="Captura de pantalla 2024-11-21 a la(s) 1 22 17 a  m" src="https://github.com/user-attachments/assets/f576e966-ee21-45a9-863d-d325b662158d">

There doesn't seem to be overdrawing in this particular scenario.

Blue: No overdraw (ideal scenario).
 
Green: One overdraw.
 
Red: Two overdraws.
 
Pink: More than two overdraws (this indicates severe overdraw and should be avoided).

- **Memory Management:**

<img width="1595" alt="image" src="https://github.com/user-attachments/assets/41f68e68-acd9-41be-a811-1e16c5c034a7">

the current data suggests that the application’s memory management for this scenario is relatively well-handled, but further investigation is required to detect potential memory leaks and to optimize memory usage for browsing patches. Reviewing memory usage patterns regularly will help prevent issues in production.

A key indicator of memory leaks is when memory consumption keeps increasing without being released, even after performing certain actions or navigating between screens. This doesn't seem to happen

The allocated memory of 340,774 bytes is relatively high, but there is no specific reference to increasing memory consumption over time.
The total memory usage reported here is 395.8 MB, with 13.1 MB allocated to Java memory, 90.4 MB to native memory, and 253.1 MB to "Other" memory, which suggests that a significant portion of memory usage is coming from native or system resources.

In the context of Browse Patch Library, this is an important consideration because if the app consumes more memory for browsing patches (due to handling large datasets or images), it could slow down the app or cause performance bottlenecks.

Monitoring memory consumption during navigation, interaction with patches, and data loading can help identify if any specific scenarios trigger increased memory usage. For example, fetching multiple patches or displaying high-resolution images could cause temporary spikes in memory usage.

The app shows frequent GC activity with a significant drop in memory usage after each collection, it suggests that the app is doing frequent memory cleanups for the period studied, which may indicate inefficient memory handling or frequent allocations and deallocations.

Recommendations:
Track memory usage over time: Using LeakCanary or Android Profiler, track memory usage during the Browse Patch Library scenario to see if there are unexpected spikes or consistent increases that don’t decrease after actions (such as scrolling through patches or navigating).

Optimize memory usage: If memory usage is high, consider optimizing the way memory is used for displaying patches. For example, implement image caching or pagination to prevent large amounts of data from being loaded into memory all at once.

- **Threading:** 

<img width="1581" alt="image" src="https://github.com/user-attachments/assets/1c7bafb4-731f-48f7-9023-4559a8d5a747">

Based on the threading data from the Browse Patch Library scenario, the app utilizes multiple threads, with several of them dedicated to specific tasks like rendering, IO operations, and Dart work. It appears that the app is utilizing multithreading and asynchronous features to handle different operations. This approach can contribute to improved app performance by offloading heavy tasks from the main UI thread, but it’s important to carefully manage thread synchronization to avoid potential bottlenecks or crashes.

From the profiler output, we can identify several key threads:

RenderThread: This thread is responsible for rendering UI components, which is crucial for smooth animations and transitions within the app.
UI thread: Manages the main user interface and interacts with the rest of the app.
Raster thread: Handles drawing pixel data for the UI.
IO thread: Likely handles network requests or data storage operations.
DartWorker threads: These are used to run Dart asynchronous tasks. Dart workers are commonly used for managing background operations in Flutter applications, such as loading data, performing computations, or interacting with the database.

If there were any potential issues, such as locking on the main thread, they would most likely arise from:

Heavy computations in synchronous Dart code or Java/Kotlin threads that aren’t offloaded to workers.
UI updates that might happen on the main thread after heavy data processing, causing UI freezes or delays.

Multithreading and asynchronous programming significantly improve the performance of the application by ensuring that intensive tasks, like the use of DartWorker threads for asynchronous tasks allows background operations to run without interfering with the UI, improving the responsiveness of the app or RenderThread and RasterThread help offload rendering operations to dedicated threads, ensuring smoother animations and transitions.

To further optimize, it’s essential to continue monitoring thread usage and ensure that long-running tasks are appropriately offloaded to background threads.


#### Scenario 5: Apply Patch and View Logs
- **GPU Rendering Analysis:** 
- **Overdrawing:** 
- **Memory Management:** 
- **Threading:**

#### Scenario 6: View Patched Applications
- **GPU Rendering Analysis:** 
- **Overdrawing:** 
- **Memory Management:** 
- **Threading:** 

#### Scenario 7: Settings Customization

In this scenario, the user customizes settings by enabling or disabling specific features within the app. GPU rendering analysis will focus on how quickly the app responds to user interactions in the settings menu and whether any UI elements are delayed in rendering. Overdrawing will be examined to see if the settings menu is causing unnecessary redraws, which could lead to performance issues. Memory management will be evaluated to determine if the settings customization causes excessive memory use or leaks. Threading will be analyzed to observe how the app manages asynchronous tasks when updating settings and whether there are any noticeable delays or freezes due to thread management.

- **GPU Rendering Analysis:** 
- **Overdrawing:** 

https://github.com/user-attachments/assets/239ede6b-aaba-406f-b2b0-61c2e5c1414e


There doesn't seem to be overdrawing in this particular scenario.

Blue: No overdraw (ideal scenario).
 
Green: One overdraw.
 
Red: Two overdraws.
 
Pink: More than two overdraws (this indicates severe overdraw and should be avoided).

- **Memory Management:**
- **Threading:** 

#### Scenario 8: Notification Handling
- **GPU Rendering Analysis:** 
- **Overdrawing:** 
- **Memory Management:** 
- **Threading:** 

#### Scenario 9: Patch Removal
- **GPU Rendering Analysis:**
- **Overdrawing:** 
- **Memory Management:**
- **Threading:** 

#### Scenario 10: Background Synchronization
- **GPU Rendering Analysis:** 
- **Overdrawing:** 
- **Memory Management:** 
- **Threading:** 

## 4. micro-optimization


### a. Identify the micro-optimization strategies usedin the app.

### b. Per each micro-optimization found answer: 

i.What is the micro-optimization? (show snippets of code and also the location in the code) 

ii.Where is it located?

iii.Why is it considered a micro-optimization?iv.Identify the purpose of implementing it. 

### c. Likewise,  you  are  expected  to  identify  parts  of  the  code  that  can  be optimized  and  describe  what  optimization  you  would  do  and  how  that would improve performance.
