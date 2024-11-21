

# [Repo Link](https://github.com/ReVanced)


---

**ReVanced Manager Performance Analysis Report**

---

**1. Introduction**

This report provides a detailed analysis of ReVanced Manager's performance across 10 typical user scenarios. Each scenario has been profiled for GPU rendering, overdrawing, memory management, and threading to understand application efficiency, identify potential bottlenecks, and recommend optimizations.

---

**2. Scenario Definitions**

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

**3. Profiling and Analysis**

For each scenario, profiling tools were used to evaluate the following performance metrics: GPU rendering, overdrawing, memory management, and threading.

### Scenario Analysis

#### Scenario 1: App Launch and Home Screen Navigation

In this scenario, the user opens the ReVanced Manager app and navigates to the home screen to view available options. The analysis will focus on how GPU rendering impacts the initial loading of the app and its smoothness as the home screen is displayed. Overdrawing will be examined to identify areas where the app might be unnecessarily rendering elements multiple times. Memory management will be assessed to determine if there are any leaks or inefficiencies during the app's startup, and threading will be analyzed to observe how the app handles multiple tasks during the launch process.

- **GPU Rendering Analysis:** 
<img width="1622" alt="image" src="https://github.com/user-attachments/assets/da5c5d67-9771-46d3-81d5-94259f30e8b4">

Overall GPU Activity: The analysis shows a total duration of 1 minute and 33 seconds (1.55 minutes), with significant GPU involvement, although the app’s GPU workload appears to be intermittent rather than continuous. This suggests that while the app is active, the GPU is not constantly engaged, which could imply optimization opportunities for smoother transitions or background tasks.


Optimization Recommendations:

Rendering Pipeline: Given that most of the GPU’s activity is spent in "waiting" states, it’s essential to examine how GPU tasks are being triggered and whether the rendering pipeline is efficient. Minimizing delays between tasks and optimizing asynchronous GPU calls could smooth out the app’s launch experience.
Micro-Optimizations: Consider optimizing the long-running events associated with waiting for more time-sensitive tasks to process. While these delays are quite small in microseconds, they can accumulate over time, contributing to a perceived delay in responsiveness during app navigation.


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

Memory Allocation: The absence of allocated memory tracking could point to areas where memory management practices need to be reviewed. For instance, garbage collection (GC) might not be happening frequently enough or the app might be holding onto resources longer than necessary, contributing to higher memory usage during the initial launch.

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
- **Overdrawing:**
<img width="1264" alt="Captura de pantalla 2024-11-21 a la(s) 1 22 17 a  m" src="https://github.com/user-attachments/assets/f576e966-ee21-45a9-863d-d325b662158d">

There doesn't seem to be overdrawing in this particular scenario.

Blue: No overdraw (ideal scenario).
 
Green: One overdraw.
 
Red: Two overdraws.
 
Pink: More than two overdraws (this indicates severe overdraw and should be avoided).

- **Memory Management:**
- **Threading:** 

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

