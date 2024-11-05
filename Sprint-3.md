# 1. Implementation of Feedback and Feature Enhancements

In Sprint 3, the team focused on implementing all the features from Sprint 2, specifically addressing the feedback received during the oral exam regarding input validation for user registration and login functionalities. This report details the feedback provided and the subsequent improvements made to ensure a better user experience and data integrity.

## Feedback Received
During the oral exam, the primary feedback highlighted the need for improved validation on user input in the text box fields within the login, register, and profile views. The key points of feedback were:
- Implement limitations on user input to prevent invalid data entries, such as names composed entirely of spaces or other inappropriate formats.

On the written feedback received we are going to generate a cleaner wiki structure and use all the repository tools such as labels and milestones

## Features Implemented
- Register validation
- Cart local Storage
- Upload images from photos
- Use of Camera on the device
- Loading products information from Firebase
- Ending up buttons connections

To address the feedback, the team enhanced the validation logic for user inputs in the following areas:

### a. Validations
 **Email Validation**
- The team added a regex pattern to ensure the email format is valid and does not contain spaces.
- Error message: "Invalid email format. Please enter a valid email address."
   ```dart
   bool _validateEmail(String email) {
       final emailRegex = RegExp(r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$');
       if (!emailRegex.hasMatch(email) || email.contains(' ')) {
           _showErrorMessage('Invalid email format. Please enter a valid email address.');
           return false;
       }
       return true;
   }
   ```

<!-- HTML approach to resize the image -->
<img src="https://github.com/user-attachments/assets/4b09905c-6fb4-43f2-acbe-2b03c1a99208" alt="image" width="400px">


#### **Password Validation**

- The team ensured that the password meets specific criteria: minimum length, inclusion of uppercase and lowercase letters, digits, special characters, and no spaces.
- Error message: "Password must be at least 8 characters long and include uppercase, lowercase, a digit, and a special character without spaces."

   ```dart
   bool _validatePassword(String password) {
    final passwordRegex = RegExp(r'^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[!@#\$&*~]).{8,}$');
    if (!passwordRegex.hasMatch(password) || password.contains(' ')) {
        _showErrorMessage('Password must be at least 8 characters long and include uppercase, lowercase, a digit, and a special character 
   without spaces.');
        return false;
    }
    return true;
   }
   ```

<!-- HTML approach to resize the image -->
<img src="https://github.com/user-attachments/assets/55d032e4-c62f-46e3-93bd-064eb8842de2" alt="image" width="400px">
#### Name Validation

- The team implemented a regex to ensure names consist only of letters and spaces, and that they are between 2 and 50 characters long.
- Error message: "Name should only contain letters and spaces, and be between 2 and 50 characters."
   ```dart
   bool _validateName(String name) {
    final nameRegex = RegExp(r'^[a-zA-Z\s]{2,50}$');
    if (!nameRegex.hasMatch(name)) {
        _showErrorMessage('Name should only contain letters and spaces, and be between 2 and 50 characters.');
        return false;
    }
    return true;
   }
   ```

<!-- HTML approach to resize the image -->
<img src="https://github.com/user-attachments/assets/356213be-93b8-4d04-8c87-ba175eb3253d" alt="image" width="400px">

#### Address Validation

- The team ensured that addresses are between 5 and 100 characters and do not consist solely of numbers.
- Error message: "Address must be between 5 and 100 characters and not contain only numbers."

   ```dart
   bool _validateAddress(String address) {
    final addressRegex = RegExp(r'^[a-zA-Z0-9\s,.-]{5,100}$');
    if (!addressRegex.hasMatch(address) || RegExp(r'^\d+$').hasMatch(address)) {
        _showErrorMessage('Address must be between 5 and 100 characters and not contain only numbers.');
        return false;
    }
    return true;
   }
   ```

<!-- HTML approach to resize the image -->
<img src="https://github.com/user-attachments/assets/aef8c2ec-1ed9-470d-b5ee-7de35707a3d2" alt="image" width="400px">

#### Phone Number Validation

- The team ensured phone numbers are 10 digits long and do not start with zero.
- Error message: "Phone number should be 10 digits long and cannot start with 0."
   ```dart
   bool _validateAddress(String address) {
    final addressRegex = RegExp(r'^[a-zA-Z0-9\s,.-]{5,100}$');
    if (!addressRegex.hasMatch(address) || RegExp(r'^\d+$').hasMatch(address)) {
        _showErrorMessage('Address must be between 5 and 100 characters and not contain only numbers.');
        return false;
    }
    return true;
   }
   ```

<!-- HTML approach to resize the image -->
<img src="https://github.com/user-attachments/assets/9ee8b381-7477-46ed-a896-268fdb563918" alt="image" width="400px">

### b. Local storage
In the development of the EcoStyle application, Hive has been implemented as the local storage solution for managing cart items. Hive is a lightweight and efficient key-value database that enables fast data retrieval and storage, making it ideal for mobile applications. By utilizing Hive, we ensure that users can seamlessly add, remove, and view items in their cart, even when the app is closed or offline. This persistence enhances the user experience, as it allows them to return to their previous shopping sessions without losing their selections.

The integration of Hive provides several advantages, including speed and efficiency. Its asynchronous operations enable smooth interactions without blocking the UI thread, ensuring a responsive application. Additionally, the structured data model allows for easy management of cart items, including attributes such as item ID, title, price, and quantity. This structured approach not only facilitates data integrity but also streamlines the process of syncing data with the cloud when connectivity is available.

Overall, the use of Hive for local storage in the EcoStyle app enhances functionality and user satisfaction. It allows users to have full control over their cart items while providing a reliable offline experience. This implementation, combined with eventual connectivity strategies, ensures that users can access their cart consistently and conveniently, whether they are online or offline.

### c. Firebase connection to products
### c. Firebase Connection to Products

- **Firebase Integration for Item Loading**
  - Implemented a method to retrieve item data from Firebase Firestore, making it available in the `ListItemsView`.
  - Each item is structured with essential details such as title, price, image, latitude, longitude, description, and category.

   ```dart
   class _ListItemsViewState extends State<ListItemsView> {
       List<Map<String, dynamic>> originalItems = [];
       List<Map<String, dynamic>> items = [];
       bool isLoading = true; // Loading state management

       @override
       void initState() {
           super.initState();
           _loadItemsFromFirebase(); // Load items from Firebase
       }

       Future<void> _loadItemsFromFirebase() async {
           try {
               final querySnapshot = await FirebaseFirestore.instance.collection('items').get();
               List<Map<String, dynamic>> loadedItems = querySnapshot.docs.map((doc) {
                   return {
                       "title": doc['title'], ...
                   };
               }).toList();

               setState(() {
                   originalItems = loadedItems;
                   items = List.from(originalItems); // Copy of original items
                   isLoading = false; // Loading complete
               });
           } catch (e) {
               print('Error loading items from Firebase: $e');
               setState(() {
                   isLoading = false; // End loading state on error
               });
           }
       }
   }
```

## 2. Eventual Connectivity Solutions

### Implementation in the Login and Register View

The app is designed to manage situations where network connectivity is intermittent or unavailable. This approach aims to ensure a smooth user experience by providing clear feedback during network disruptions. Below are the eventual connectivity scenarios identified and how the app handles them:

1. **No Internet Connection:**
   - If the app detects that there is no network connection, it immediately displays a message indicating that the network is unreachable. This prevents the app from attempting a server request when connectivity is unavailable.
   
2. **Network Timeout:**
   - If the server does not respond within a set timeframe, the app will display an error message stating, "Network error (such as timeout, interrupted connection, or unreachable host) has occurred." This timeout mechanism avoids prolonged waiting times for users and informs them of the issue clearly.

3. **Interrupted Connection:**
   - In cases where the network connection is interrupted (e.g., switching from Wi-Fi to mobile data or sudden signal loss), the app catches the interruption and provides an error message. This message lets users know that connectivity was lost and prompts them to retry the action.

4. **Unreachable Host:**
   - If the app cannot connect to the authentication server (e.g., due to server downtime or incorrect server configuration), users receive the message, "Network error (such as timeout, interrupted connection, or unreachable host) has occurred." This helps users understand the nature of the problem and encourages them to try again later.

https://github.com/user-attachments/assets/db5c2e3f-1eba-4301-b7ee-f5aa4d7099a7


### Implementation in the Update Info View

With recent updates to the `UpdateInfoView`, a connectivity check has been added to improve error management during network disruptions. Before attempting to update user information, the app now verifies internet connectivity, helping prevent data loss and ensuring a smoother user experience.

#### Key Functionalities:
- **Connectivity Check Before Update**:
  - The app uses the `connectivity_plus` package to monitor the user’s internet status.
  - If there is no internet connection, an error message is displayed, and the update process is halted.
  
- **Error Handling and Feedback**:
  - If connectivity is lost during an update, a message informs the user of the issue, providing clear guidance to check the connection or retry.

#### Code Snippet:

```dart
// Method to check connectivity before update
Future<bool> _checkConnectivity() async {
  var connectivityResult = await Connectivity().checkConnectivity();
  if (connectivityResult == ConnectivityResult.none) {
    _showErrorMessage('No internet connection. Please check your network and try again.');
    return false;
  }
  return true;
}

// Method to update user info with connectivity check
Future<void> _updateUserInfo() async {
  if (!await _checkConnectivity()) return;

  // Proceed with update if connected...
}

```

https://github.com/user-attachments/assets/dc2bbdb6-9ed7-4842-b026-f1e84aef1b0e

### Implementation in the Change Password View

The `ChangePasswordView` has been designed to enhance user experience during network connectivity issues. This implementation includes a connectivity check to prevent errors when users attempt to change their passwords without internet access. The app provides feedback through informative messages to guide users throughout the process.

#### Key Functionalities:
- **Connectivity Check Before Password Change**:
  - The app uses the `connectivity_plus` package to monitor the user’s internet status before proceeding with the password change operation.
  - If there is no internet connection, an error message is displayed, preventing any attempts to change the password.

- **Error Handling and Feedback**:
  - If the connection is lost during the password change process, the app provides a relevant error message, ensuring users understand the reason for the failure.
  - Users receive feedback if the new password and confirmation do not match or if the new password does not meet the defined security criteria.

#### Code Snippet:

```dart
// Method to check internet connection
Future<bool> _checkInternetConnection() async {
  var connectivityResult = await Connectivity().checkConnectivity();
  if (connectivityResult == ConnectivityResult.none) {
    _showErrorMessage('No internet connection. Please try again later.');
    return false;
  }
  return true;
}
```


https://github.com/user-attachments/assets/5941c11d-6ff1-433d-aaa3-0d83a46b3554

Note: the app only lets the user update the password after reconnecting if the original login was done very recently. Otherwise it will ask the user to log in again. This is done to add a protection layer but also find a compromise between usability and safety.  

### Implementation of Eventual Connectivity in List of Items Screen

With the recent updates, an "Eventual Connectivity" feature has been integrated into the `ListItemsView` to handle intermittent internet connections and improve user experience. This feature periodically checks for connectivity and informs the user when there is no internet access, allowing the app to reload data once the connection is restored.

#### Key Functionalities:
- **Periodic Connectivity Check**:
  - The app uses the `connectivity_plus` package to periodically verify the user's internet status every 10 seconds.
  - When the connection is restored, a message is displayed, and the product data reloads automatically.

- **Error Handling and User Feedback**:
  - If there is no internet connection, a warning message is shown informing the user that products will load once connectivity is available.
  - Upon reconnection, a confirmation message indicates the restoration of the internet connection and initiates data reloading.

#### Code Snippet:

```dart
import 'package:connectivity_plus/connectivity_plus.dart';

class _ListItemsViewState extends State<ListItemsView> {
  Timer? connectionTimer;
  bool loaded = false;

  @override
  void initState() {
    super.initState();
    _loadItemsFromFirebase();
    _startConnectivityCheck(); // Starts the connectivity check
  }

  @override
  void dispose() {
    connectionTimer?.cancel();
    super.dispose();
  }

  // Initializes the periodic connectivity check
  void _startConnectivityCheck() {
    connectionTimer = Timer.periodic(Duration(seconds: 10), (timer) async {
      final connectivityResult = await Connectivity().checkConnectivity();
      if (connectivityResult != ConnectivityResult.none) {
        if (!loaded) {
          _loadItemsFromFirebase();
          ScaffoldMessenger.of(context).showSnackBar(
            SnackBar(
              content: Text(
                'Internet connection restored. Loading products...',
                style: TextStyle(color: Colors.white),
              ),
              backgroundColor: Colors.green,
            ),
          );
        }
      }
    });
  }

  Future<void> _loadItemsFromFirebase() async {
    final connectivityResult = await Connectivity().checkConnectivity();
    if (connectivityResult == ConnectivityResult.none) {
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(
          content: Text(
            'No internet connection. Products will load once the connection is restored.',
            style: TextStyle(color: Colors.white),
          ),
          backgroundColor: Colors.red,
        ),
      );
      return;
    }
    // Fetch data from Firebase if connected...
  }
}
```

### Implementation in the Cart Screen

In the Cart Screen, the implementation of eventual connectivity solutions is crucial for maintaining a seamless shopping experience. Users often interact with their cart while making purchasing decisions, so ensuring that they are aware of any connectivity issues is paramount. The following key functionalities have been integrated to enhance the user experience in this area:

#### Key Functionalities:
- **Real-Time Connectivity Monitoring**:
  - Similar to other views, the app employs the `connectivity_plus` package to continuously monitor the internet connection status. This allows for real-time feedback if the user's connection changes while they are interacting with their cart.
  
- **Error Handling for Cart Actions**:
  - If the user attempts to perform actions such as adding, removing, or checking out items while offline, a clear error message is displayed. For example, if the user tries to check out without an internet connection, they receive a message like, "Unable to proceed with checkout. Please check your internet connection."
  
- **Retry Mechanism**:
  - Users are presented with an option to retry the action once they regain connectivity. This feature encourages users to stay engaged and attempt their actions again without manually navigating through the app.

- **Graceful Degradation**:
  - When the connection is lost, the app allows users to continue using the cart functionalities that do not require immediate network access. For instance, users can still view their cart items, but they will be informed that actions requiring network access are temporarily unavailable.

#### Code Snippet:

```dart
// Method to check connectivity in Cart Screen
Future<void> _handleCartAction(Function cartAction) async {
  if (await _checkConnectivity()) {
    cartAction();
  } else {
    _showErrorMessage('No internet connection. Please check your network and try again.');
  }
}

// Example of checking out with connectivity check
void _checkout() async {
  await _handleCartAction(() {
    // Proceed with checkout logic
  });
}
```

### Implementation in the Checkout View

The Checkout View is critical for finalizing user purchases, making it essential to manage connectivity effectively during this process. Given that payment processing requires a stable internet connection, the following functionalities have been implemented to address potential connectivity issues:

#### Key Functionalities:
- **Pre-Checkout Connectivity Check**: Before initiating the checkout process, the app checks for internet connectivity. If there is no connection, the user is informed that they need to reconnect to complete their purchase. This prevents unnecessary attempts to process a transaction that would ultimately fail.

- **Feedback for Interrupted Transactions**: If the internet connection is lost during the checkout process, an error message is displayed to the user, clearly indicating the disruption and suggesting they try again once the connection is restored. This keeps users informed about the status of their transaction and reduces frustration.

- **Confirmation of Successful Transactions**: Upon successful checkout, users receive a confirmation message along with details of their order. In the event of a connection failure during this confirmation step, users can retry and access their order summary once online.

### Implementation in the Sustainability View

The Sustainability View aims to educate users about eco-friendly practices and the environmental impact of their purchases. Maintaining connectivity in this view is crucial for providing up-to-date information and resources.

#### Key Functionalities:
- **Dynamic Content Loading**: The app checks for connectivity before loading dynamic content, such as sustainability articles or product impacts. If the user is offline, the app can either load cached data or display a message indicating that they are offline and should reconnect to access full content.

- **Error Handling for Resource Access**: If the user attempts to access external resources or articles while offline, an error message will inform them of the connectivity issue. This ensures that users are aware of the limitations while navigating the Sustainability View.

- **Cached Resources for Offline Access**: The app retains key sustainability resources in local storage (using Hive) to allow users to access important information even when offline. This feature promotes continuous learning and engagement with sustainability topics.




# 3. 3 Business Questions

## Question: "How important is it for users to customize the profile?"

Type: Type 2 (Direct User Experience Improvement)

Context: Customizing a profile with personal touches, such as a profile photo, is vital for fostering a more engaging, personalized experience. Profile customization can significantly impact how users perceive their own identity within the app and increase feelings of connection and trust among users, particularly in a community-based marketplace. This feature is especially relevant in EcoStyle, where fostering trust is important for transactions and user interactions.

Implementation: Currently, users can upload a profile photo by selecting an image from either their camera or gallery, providing flexibility in customization. This feature aligns with EcoStyle’s goal to create a connected, sustainable community where personalization promotes user satisfaction and retention.

The Analysis:

Image Upload Tracking: The _changeProfileImage method allows users to upload a profile image, updating the imgUrl in Firestore. This URL acts as a marker for which users have customized their profiles. By analyzing interaction metrics for users who upload images, it’s possible to determine if customization correlates with higher app engagement.

Interaction Monitoring: Firebase Firestore stores the imgUrl and other profile data, allowing for queries to examine engagement metrics (like app visit frequency) for users with and without profile photos. 

UI Engagement Options: Offering both camera and gallery upload options caters to diverse user preferences and encourages higher adoption of profile customization. 

By combining this data, the feature's importance in fostering user engagement and satisfaction can be assessed, providing valuable insights into how profile customization influences user retention and experience in the app.


https://github.com/user-attachments/assets/1c8f87e0-67a8-4622-b56f-e21812945c5a



## Question: "How frequently do users engage with the sustainability tracking feature, and what patterns can be observed in terms of user interaction over time?"

**Type**: Type 2 (Direct User Experience Improvement)

**Context**: Understanding how frequently users interact with the sustainability tracking feature is crucial for enhancing user engagement and reinforcing EcoStyle’s mission. By tracking user interaction patterns, we can identify peak usage times, user preferences, and areas for improvement. This analysis helps ensure that the sustainability tracking feature remains accessible and relevant, ultimately encouraging users to integrate sustainable practices into their lives.

**Implementation**: The sustainability tracking feature allows users to log their eco-friendly actions, such as recycling, using public transport, or purchasing sustainable products. Data is stored in Firebase Firestore, enabling real-time tracking and retrieval of user interactions. The feature is designed to provide users with a visual representation of their sustainability efforts, including progress bars and impact metrics.

**The Analysis**:

- **Engagement Metrics**: By monitoring the frequency of user interactions with the sustainability tracking feature, we can calculate metrics such as daily, weekly, and monthly usage rates. This data provides insights into how often users log their activities and can highlight trends in user engagement over time.

- **Patterns Over Time**: Analyzing the logged data can reveal patterns, such as seasonal spikes in activity or increased engagement after specific app updates or campaigns. Identifying these patterns helps tailor promotional efforts and content to keep users motivated and engaged.

- **User Feedback and Interaction Quality**: Collecting qualitative feedback from users about their experience with the sustainability tracking feature can highlight usability issues or desired enhancements. Integrating user suggestions can improve the interface, making it easier for users to track their actions and understand their impact.

- **Motivational Triggers**: Understanding what prompts users to engage with the feature—such as reminders, social sharing options, or gamification elements—can inform future enhancements. Analyzing whether users engage more after receiving notifications or seeing their peers' activities can lead to improved strategies for fostering community and connection.

By leveraging this analysis, we can assess the sustainability tracking feature's effectiveness in driving user engagement and align it with EcoStyle’s mission, ultimately fostering a deeper connection with users and enhancing their overall experience.


## Question: "Which product listing categories (e.g., vintage, branded, casual wear) receive the least traffic and conversions?"

**Type**: Type 3 (Business Strategy and Optimization)

**Context**: This question is designed to analyze the performance of various product categories, helping to identify underperforming areas within the app. Understanding which categories receive the least traffic and conversions enables the app team to make informed decisions regarding these categories. Based on the insights, they could decide to remove or merge categories, adjust promotion strategies, or redesign category presentations to increase their appeal and drive user engagement.

**Implementation**: Product views are tracked in Firebase Firestore, with each product interaction tagged by its category. This allows for real-time tracking of user interactions by category, as well as analysis over time to observe trends in both traffic and conversions across different types of listings.

**The Analysis**:

- **Traffic and Conversion Metrics**: By monitoring user interactions and conversion rates within each category, the app can calculate daily, weekly, and monthly engagement for each listing type. This data will indicate which categories attract the most or least attention and lead to conversions.

- **Category Optimization**: Low-performing categories can be assessed for improvement opportunities. This may include optimizing their visual appeal, updating descriptions, or adjusting the way categories are presented. For instance, if "vintage" receives little traffic, the team might experiment with featured placements or new visual styles to increase its visibility.

- **Promotion and Marketing Adjustments**: Insights into category performance enable targeted promotional efforts. Categories with low engagement may benefit from in-app promotions or targeted notifications to increase visibility and encourage exploration. Analyzing traffic sources, such as organic search or promoted content, also helps fine-tune marketing strategies.

- **User Preferences and Seasonal Trends**: Observing changes in category performance over time reveals seasonal trends or shifts in user preferences. For example, "casual wear" may see a spike in interest during certain months, indicating opportunities for seasonal promotions.

By conducting this analysis, the app team can optimize category presentation and engagement strategies, aligning product listings with user interests and driving higher engagement across all categories.


# 4. Multi-threading

# Multi-threading with Isolate in List of Items Screen

## Objectives
- **Performance Optimization**: Improve the responsiveness of the app by offloading intensive calculations to a separate thread.
- **Efficient Data Processing**: Handle repetitive calculations on large data sets, specifically for identifying eco-sustainable products.
- **Enhanced User Experience**: Ensure smooth navigation and reduce lag in the UI by running heavy calculations in parallel.

## Technology Stack
The following technologies were chosen for implementing multi-threading:
- **Flutter Framework**: The main framework for building the application.
- **Dart Isolates**: Dart’s isolate system, which enables multi-threading, was chosen to manage intensive data processing tasks off the main UI thread.

## Implementation

### Step 1: Defining the Task for Multi-threading
The main task involves calculating sustainability metrics for products in the EcoStyle app, where specific attributes such as carbon footprint, waste diverted, and water usage are analyzed to recommend the most sustainable item to the user. This process is computationally intensive, especially with larger data sets, so it was essential to use multi-threading to improve app performance.

### Step 2: Setting Up the Isolate
- **Dependencies**: Added required packages and ensured Flutter was properly set up for isolate usage.
- **Isolate Function**: Created a dedicated function, `_calculateSustainabilityInIsolate`, that processes data in an isolate. This function filters products by a common word in titles, calculates sustainability metrics, and identifies the product with the highest sustainability value.

```dart
static Future<Map<String, dynamic>> _calculateSustainabilityInIsolate(List<Map<String, dynamic>> products, String commonWord) async {
    double biggestValue = 0;
    double sumOfAll = 0;
    Map<String, dynamic> itemToRecommend = {
        "title": "Sporty Jacket",
        "price": 120000,
        "image": "https://example.com/sporty_jacket.png",
        "latitude": 4.6351,
        "longitude": -74.0703,
        "description": "Sporty Jacket size L. I bought it for a trip but never ended up using it.",
        "category": "Jacket",
        "carbonFootprint": 2.25,
        "wasteDiverted": 1.5,
        "waterUsage": 3000,
        'sustainabilityPercentage': 10
    };

    itemToRecommend = await Isolate.run(() {
        // Filter and calculate sustainability in isolate context
        List<Map<String, dynamic>> filteredProducts = products.where((item) => item['title'].contains(commonWord)).toList();
        for (var product in filteredProducts) {
            double productValue = (product['carbonFootprint'] * 100) + (product['wasteDiverted'] * 20) + product['waterUsage'];
            sumOfAll += productValue;
            if (productValue / sumOfAll > biggestValue) {
                biggestValue = productValue;
                itemToRecommend = product;
            }
        }
        return itemToRecommend;
    });
}
```

### Step 3: Integrating Multi-threading with the Main Thread
In the main method `_calculateSustainabilityPercentage`, the function `_calculateSustainabilityInIsolate` is called asynchronously, allowing the app’s UI to remain responsive. The isolate processes the data and returns the recommended item, which is then passed to the view.

```dart
Future<void> _calculateSustainabilityPercentage() async {
   List<Map<String, dynamic>> dataToProcess = items;
   List<String> titleItems = [];

   for (Map<String, dynamic> item in recentlyViewedItems) {
       titleItems.add(item['title']);
   }

   String commonWord = _findCommonWord(titleItems);
   itemRecommended = await _calculateSustainabilityInIsolate(dataToProcess, commonWord);
}

### Step 4: Updating the View
The result from `_calculateSustainabilityInIsolate` is passed to the `sustainable_recommendation_view.dart`, allowing users to explore the recommended sustainable product. This integration provides an interactive experience with eco-friendly product suggestions, maintaining smooth navigation without delays in the UI.

### Step 5: Testing
Comprehensive testing was conducted to validate the following aspects:
- **Functionality**: Verified that isolates accurately identify and return the most sustainable product.
- **UI Responsiveness**: Ensured that the app remains responsive even during computationally heavy operations.
- **Data Accuracy**: Confirmed that isolate-based calculations yield accurate results when compared to single-threaded processing.

## Results
The implementation of isolates for multi-threading has significantly enhanced the app's performance, particularly in handling repetitive and intensive calculations. This results in a smoother and more responsive user interface, elevating the user experience when browsing sustainable product recommendations.

## Conclusion
Using Dart isolates for multi-threading has successfully optimized performance by offloading data processing from the main UI thread. This approach has strengthened the app’s robustness and user-friendliness, aligning with EcoStyle’s goal of offering seamless, eco-conscious solutions.

## Future Work
- **Parallel Processing**: Further optimize performance by distributing tasks across multiple isolates.
- **Expanded Calculations**: Include additional data points in sustainability calculations to provide even more detailed recommendations.

# 5. Local Storage


## Objectives

- **Offline Access**: Enable users to view and manage their cart items without an internet connection.
- **Data Persistence**: Ensure that cart items remain available across app restarts and user sessions.
- **Performance Improvement**: Reduce the need for frequent network requests, improving app responsiveness and performance.

## Technology Stack

The following technologies were chosen for implementing the local storage solution:

- **Flutter Framework**: The primary framework for building the application.
- **Hive**: A lightweight and fast key-value database for Flutter, chosen for its performance and ease of use.

## Implementation

### Step 1: Setting Up Hive

1. **Dependencies**: Added Hive as a dependency in the `pubspec.yaml` file:

   ```yaml
   dependencies:
     hive: ^2.1.0
     hive_flutter: ^2.1.0
   ```

2. **Initialization**: Initialized Hive in the main function of the app:

   ```dart
   void main() async {
     WidgetsFlutterBinding.ensureInitialized();
     await Hive.initFlutter();
     runApp(MyApp());
   }
   ```

### Step 2: Creating Models

Developed a `CartItem` model to represent the items stored in the cart. This model includes fields like `id`, `title`, `price`, and `quantity`.

```dart
import 'package:hive/hive.dart';

part 'cart_item.g.dart';

@HiveType(typeId: 0)
class CartItem {
  @HiveField(0)
  final String id;

  @HiveField(1)
  final String title;

  @HiveField(2)
  final double price;

  @HiveField(3)
  final int quantity;

  CartItem({
    required this.id,
    required this.title,
    required this.price,
    required this.quantity,
  });
}
```

### Step 3: Implementing Local Storage Logic

Created a `CartService` class responsible for managing the cart's local storage. This class includes methods for adding, removing, and retrieving cart items.

```dart
class CartService {
  final Box<CartItem> _cartBox;

  CartService() : _cartBox = Hive.box<CartItem>('cart');

  void addItem(CartItem item) {
    _cartBox.put(item.id, item);
  }

  void removeItem(String id) {
    _cartBox.delete(id);
  }

  List<CartItem> getCartItems() {
    return _cartBox.values.toList();
  }
}
```

### Step 4: Integrating with UI

Updated the checkout screen and cart view to utilize the `CartService` for displaying cart items. This integration allows users to interact with their cart data seamlessly.

- **Adding Items**: When users add items to the cart, the `addItem` method of `CartService` is called.
- **Displaying Cart**: The app retrieves the cart items using `getCartItems` to display them in the UI.

### Step 5: Testing

Conducted thorough testing of the local storage solution to ensure:

- Data persistence: Cart items remain available after app restarts.
- Functionality: All cart operations (add, remove, view) perform correctly.
- Performance: The app maintains responsiveness when accessing cart data.

## Results

The implementation of the local storage solution using Hive has successfully met the project's objectives. Users can now add items to their cart, which persist across app sessions, enhancing the overall user experience. The app's performance has improved due to reduced reliance on network calls.

## Conclusion

The development of the local storage solution for the cart in the EcoStyle application demonstrates the effectiveness of using Hive for data persistence in Flutter apps. The successful implementation has contributed to a more robust and user-friendly experience, fulfilling the initial project requirements.

## Future Work

- **Cloud Sync**: Explore options for synchronizing local cart data with a backend server to enable cross-device access.
- **Enhanced User Features**: Implement features like saving favorite items and viewing purchase history.

# 6. Implemented EC

Each feature has EC implemented, for further information check each feature

# 7. Caching strategy

## Caching in LoginView

In the LoginView class, caching is primarily managed through the use of the Flutter Secure Storage package. This mechanism provides a secure way to store sensitive user data, such as email addresses and passwords. Here's how caching is implemented in various parts of the code:

1. Storing User Credentials

https://github.com/user-attachments/assets/07c25c3e-4444-493e-b663-774843f3570a

When a user logs in successfully, their email and password are securely stored for future use. The following lines handle this caching:

```dart
// Store user email and password securely
await secureStorage.write(key: 'userEmail', value: email);
if (password != null) {
  await secureStorage.write(key: 'userPassword', value: password!); // Save the password securely
}
```

2. Retrieving Cached Data

When the LoginView initializes, the app attempts to load any previously cached email address. This is done in the initState method through the _loadEmail function:

```dart
  Future<void> _loadEmail() async {
    final cachedEmail = await secureStorage.read(key: 'userEmail');
    if (cachedEmail != null) {
      _emailController.text = cachedEmail; // Set the retrieved email value
    }
  }
```

3. Biometric Authentication and Caching

If the user opts for biometric authentication, the application retrieves the cached email and password to log in automatically:

```dart
final cachedEmail = await secureStorage.read(key: 'userEmail');
final cachedPassword = await secureStorage.read(key: 'userPassword'); // Retrieve the password
  }
```

4. Error Handling for Missing Cached Data

In cases where the cached data is not available (e.g., if the user has never logged in before), the application handles this gracefully by showing an error message:

```dart
if (cachedEmail != null && cachedPassword != null) {
  // Proceed with login
} else {
  _showError(context, 'No cached data found. Please log in with email and password first.');
}
```

The caching mechanism in the LoginView leverages Flutter Secure Storage to securely store and retrieve sensitive user credentials. This functionality enhances user convenience by allowing automatic filling of the email field and seamless biometric logins while ensuring that sensitive data is handled securely.


## Caching in Profile View

In the ProfileView, caching is managed using the SharedPreferences library, which allows the app to store data persistently across app launches. Here's a breakdown of how caching is implemented in this class:

1. Loading Cached User Data:

In the initState method, _loadUserData is called to initialize the user profile data when the ProfileView is created.

The method retrieves data from SharedPreferences, attempting to load the user's name, phone number, address, and profile image URL. This is done with the following lines:

```dart
final prefs = await SharedPreferences.getInstance();
_name = prefs.getString('name') ?? '';
_phone = prefs.getString('phone') ?? '';
_address = prefs.getString('address') ?? '';
_profileImageUrl = prefs.getString('imgUrl');
```

2. Fallback to Firestore:

If any of the retrieved data (name, phone, address) is empty, the method _fetchUserData is called to fetch the user’s information from Firestore. This serves as a fallback mechanism in case the cached data is not available.

3. Updating Cache:

Once the user data is fetched from Firestore, it is also stored in SharedPreferences for future access. This is accomplished with:

```dart
await prefs.setString('name', _name);
await prefs.setString('phone', _phone);
await prefs.setString('address', _address);
if (_profileImageUrl != null) {
  await prefs.setString('imgUrl', _profileImageUrl!);
}
```

4. Profile Image Update:

When the user updates their profile image, the new URL is uploaded to Firebase Storage, and upon successful upload, the URL is also saved to SharedPreferences:

```dart
final prefs = await SharedPreferences.getInstance();
await prefs.setString('imgUrl', downloadUrl);
```

5. Profile Updates:

When the user updates their name, phone, or address, the updated values are stored in SharedPreferences immediately after updating Firestore:

```dart
await prefs.setString('name', _name);
await prefs.setString('phone', _phone);
await prefs.setString('address', _address);
```

By caching user data locally, the app can quickly retrieve user profile information without having to make network requests every time the profile view is loaded, improving the responsiveness of the app. Also, cached data allows users to access their profile information even if they have no internet connection, which is important for enhancing user experience. Finally, it minimizes the number of calls to Firestore, thereby reducing data usage and potentially lowering costs associated with database reads.


# 8. How we shared our implementation

As Team 24 - Dart, we collaboratively implemented various critical features, each member focusing on specific components to enhance the overall functionality of our project. Juan Pablo worked on implementing local storage, ensuring data persistence and accessibility even in offline scenarios. Juan David focused on multithreading, optimizing the app’s performance by allowing simultaneous operations, which improved responsiveness and user experience. David Arturo handled cache implementation, enabling quicker data retrieval and reducing load times. Together, we tackled eventual connectivity scenarios, preparing the app for intermittent network access, and also addressed the issues highlighted in the previous Viva Voce review, ensuring a robust and reliable implementation.

For our project delivery, we utilized GitHub's collaborative tools extensively to streamline our development process. We used pull requests to review and merge each member’s code contributions, ensuring that all changes were peer-reviewed and aligned with our project’s standards. This approach helped us maintain clean, consistent code and catch potential issues early. Additionally, we relied on GitHub Issues to document bugs, feature requests, and improvements, creating a transparent log of tasks that needed attention. To keep our project organized and on track, we set up milestones that aligned with our deadlines, helping us prioritize tasks and monitor our progress over time. Together, these tools facilitated a smooth, coordinated workflow and helped us deliver a cohesive and well-structured implementation.

# 9. Deliverable

## a. List of features (including sprint 2 features)

### Sprint 2 Features:

* Use of at least one sensor in the phone: The app utilizes biometric sensors for secure password changes and login processes, allowing users to authenticate their identity seamlessly through fingerprint or face recognition.

* Functionality that answers Type 2 questions: The Cart-Checkout functionality analyzes user interaction data to streamline the purchasing process, reducing abandonment rates by optimizing checkout times based on telemetry data.

* Context-aware functionality: The app enhances the shopping experience by utilizing the user's location to display nearby products, sorting them by proximity and relevance based on the user's recent browsing history.

* Smart feature: The app recommends similar products based on the currently viewed item in the detail view, focusing on cost-effective options by scanning available products for related keywords.

* User authentication: Firebase Authentication is implemented for secure user management, facilitating sign-up, login, and session handling while protecting sensitive data.

* Functionality that uses external services: The Sustainability view connects users to external resources that provide educational content on environmental impacts, accessed via links to Firebase Cloud Storage or external APIs.

### Sprint 3 Features:

* Implementation of Feedback and Feature Enhancements, such as user input validation enhancements.

* Eventual Connectivity Solutions such as, handle scenarios for no internet connection, network timeout, interrupted connections, and unreachable hosts with appropriate error messages. Added connectivity check before updating user information to prevent errors during network disruptions. Connectivity checks implemented to ensure password changes only occur with a stable internet connection, with appropriate user feedback.

* Users can upload profile photos via camera or gallery, with metrics being tracked to assess the effectiveness of this feature. Also, this is another use of a sensor on the phone. 

* Multi-threading, offloaded intensive calculations to Dart Isolates, improving app responsiveness and enabling seamless eco-friendly recommendations without UI lag.

* Local storage for the cart feature, so that it can use EC strategies to maintain functionality while the app is offline

* Caching Strategy such as, specific caching mechanisms that are utilized in the Login and the Profile views for managing user sessions and data securely and effectively.


## b. BQS for this sprint with pipeline

- Question: "How important is it for users to customize the profile?"

Type: Type 2 (Direct User Experience Improvement):

<img width="608" alt="image" src="https://github.com/user-attachments/assets/7a2bdb59-2e2a-4386-af3f-0b2e311cbba4">

Users can update their profile images by invoking the _changeProfileImage method, which allows users to select an image from either the camera or gallery and subsequently uploads it to Firebase Storage. The profile image's URL is then updated in Firestore, and the user is notified of the successful upload through a Snackbar message. Additionally, the app tracks the number of times a user updates their profile picture to enhance engagement analytics. 

## Question: "How frequently do users engage with the sustainability tracking feature, and what patterns can be observed in terms of user interaction over time?"

**Type**: Type 2 (Direct User Experience Improvement)

**Context**: Understanding how frequently users interact with the sustainability tracking feature is crucial for enhancing user engagement and reinforcing EcoStyle’s mission. By tracking user interaction patterns, we can identify peak usage times, user preferences, and areas for improvement. This analysis helps ensure that the sustainability tracking feature remains accessible and relevant, ultimately encouraging users to integrate sustainable practices into their lives.

To define a data analysis pipeline for understanding user engagement with the sustainability tracking feature in EcoStyle, we can outline the following key steps. This pipeline encompasses data collection, processing, analysis, and reporting, ensuring a comprehensive approach to deriving insights from user interactions.

### Data Analysis Pipeline for User Engagement with Sustainability Tracking

1. **Data Collection**
   - **User Interaction Logging**: Implement logging of user interactions with the sustainability tracking feature. This includes timestamps for each action taken (e.g., logging an eco-friendly activity, accessing the feature, etc.), as well as the type of activity logged (e.g., recycling, using public transport).
   - **Profile Data**: Collect relevant user profile data, such as user ID, profile customization (e.g., profile photo), and user preferences.
   - **External Data Sources**: Gather contextual data, such as seasonal trends or environmental campaigns that may influence user engagement.

2. **Data Storage**
   - **Database Setup**: Store the collected data in a structured format in a database (e.g., Firebase Firestore). Create collections for user interactions, user profiles, and contextual data.
   - **Data Organization**: Ensure that data is organized by user ID and date to facilitate easy querying and retrieval for analysis.

3. **Data Processing**
   - **Data Cleaning**: Remove duplicates, handle missing values, and ensure consistency in data formats. Validate that all logged interactions align with the intended activity types.
   - **Data Transformation**: Aggregate user interactions over specified time frames (daily, weekly, monthly) to create summary metrics. This may include counts of actions taken, unique users, and session lengths.

4. **Data Analysis**
   - **Descriptive Analytics**: Calculate key metrics such as:
     - Daily, weekly, and monthly engagement rates.
     - Average number of interactions per user.
     - Trends in user engagement over time (e.g., identifying peak usage times).
   - **Segmentation Analysis**: Analyze engagement patterns based on user demographics or profile customization (e.g., users with profile photos vs. those without).
   - **Behavioral Analysis**: Investigate correlations between specific actions (e.g., receiving notifications, peer sharing) and spikes in engagement. Use A/B testing to assess the impact of any new features or enhancements.

5. **Visualization**
   - **Dashboard Creation**: Develop dashboards to visualize key metrics and trends over time. Use charts and graphs to make insights accessible and easily interpretable for stakeholders.
   - **User Engagement Reports**: Create visual reports that highlight engagement patterns, user segments, and any correlations identified during the analysis.

6. **Reporting and Feedback Loop**
   - **Present Findings**: Share insights with relevant stakeholders (e.g., product team, marketing team) to inform decision-making and feature enhancements.
   - **Iterative Improvement**: Gather feedback on the findings and incorporate user suggestions for feature enhancements, ensuring the sustainability tracking feature remains relevant and engaging.
   - **Monitor Changes**: Continuously track the impact of implemented changes on user engagement to evaluate the effectiveness of new strategies.

By following this pipeline, EcoStyle can effectively analyze user engagement with the sustainability tracking feature, identify areas for improvement, and enhance the overall user experience.

## c. Eventual Connectivity

* Login and Register View
The Login and Register views of the app are designed to handle various scenarios of intermittent network connectivity. When the app detects no internet connection, it promptly displays a message indicating the network is unreachable, thereby preventing unnecessary server requests. In the event of a network timeout, users receive a clear error message regarding the failure, which minimizes frustration associated with waiting. If the connection is interrupted during a session—such as when switching from Wi-Fi to mobile data—the app informs users of the disconnection and prompts them to retry their action. Additionally, should the app fail to reach the authentication server due to downtime or misconfiguration, users are again notified with an error message.

* Update Info View
The Update Info view incorporates a connectivity check to enhance error management during network disruptions. Before attempting to update user information, the app verifies the internet connection using the connectivity_plus package. If the connectivity check reveals no internet access, an error message is displayed, and the update process is halted, preventing potential data loss. Should connectivity be lost during an update, users receive feedback to inform them of the issue and guidance to check their connection or retry. 

* Change Password View
The Change Password view also emphasizes user experience by integrating connectivity checks to prevent issues during password changes. Similar to the Update Info view, it utilizes the connectivity_plus package to ensure the user is connected to the internet before proceeding. If no connection is detected, an informative error message halts the password change attempt. Furthermore, if the connection drops during the process, the app provides feedback, clarifying the nature of the failure. Additional safeguards are in place to ensure the user's new password meets security requirements and matches confirmation inputs. Importantly, if the original login was recent, the app allows users to retry the password change upon reconnection; otherwise, it prompts a re-login for added security, balancing usability with safety.

* ListItems View 
The ListItems View integrates periodic connectivity checks to handle intermittent network issues and ensure smooth data loading. If internet access is restored during a session, it automatically reloads product data from Firebase, accompanied by a user notification. This ensures a seamless experience by minimizing disruptions and allowing users to continue browsing eco-friendly items without manual intervention.

* Cart View
The Cart View incorporates several strategies to manage network connectivity issues effectively. Users are alerted when there is no internet connection, preventing the cart from attempting to communicate with the server. In case of a network timeout during checkout, an informative error message is displayed, minimizing user frustration. If the connection is interrupted while processing the cart, the app will notify users about the disconnection, urging them to retry their actions. Additionally, if the app cannot reach the server for processing the cart checkout due to server downtime, a clear error message is provided to help users understand the issue.

* Checkout View
In the Checkout View, a proactive approach to connectivity checks ensures a smooth user experience during the payment process. Before submitting the order, the app uses the `connectivity_plus` package to verify the user’s internet status. If no connection is detected, an error message is shown, halting the checkout process and allowing users to address their connectivity issues. If the connection is lost during checkout, the app provides immediate feedback and guidance to inform users of the problem. This enhances user trust in the application, especially during critical transactions.

* Sustainability View
The Sustainability View aims to maintain user engagement by providing feedback during network disruptions. Connectivity checks are employed before attempting to retrieve sustainability metrics or track user progress. If there is no internet connection, users receive a message indicating the unavailability of sustainability features. Should the connection be interrupted while accessing sustainability data, the app alerts users, prompting them to retry. In cases where the server is unreachable, users are informed of the issue, maintaining transparency about the app’s functionality. By incorporating these connectivity solutions, the Sustainability View helps foster a deeper connection between users and the app’s sustainability mission.

## d. Local storage

Local storage plays a critical role in enhancing user experience within the EcoStyle app by providing a seamless and efficient way to manage user data. Utilizing Hive as the local storage solution, the app allows users to store their cart items and other relevant data on their devices, ensuring that information persists even during periods of network unavailability. This approach not only speeds up data retrieval but also minimizes latency, enabling quick access to cart contents and enhancing overall responsiveness. By storing data locally, users can enjoy uninterrupted access to their selected items, improving satisfaction and usability, particularly in a marketplace that emphasizes community engagement and sustainable practices.

Moreover, the implementation of local storage addresses potential connectivity issues, ensuring that users can continue interacting with the app without disruptions. The system periodically syncs local data with the cloud, allowing for a smooth transition between offline and online modes. This synchronization process safeguards against data loss and enhances the app's reliability. By combining local storage with effective caching and multi-threading strategies, EcoStyle creates a robust framework that not only enhances performance but also fosters user confidence in the platform's ability to manage their data efficiently.

## e. Multi-threading

Multi-threading is pivotal in improving EcoStyle’s performance and user experience by efficiently handling intensive computations on product sustainability. Utilizing Dart’s Isolate system, the app processes large datasets in the background, offloading complex calculations from the main UI thread. This approach ensures that users experience smooth, lag-free navigation even when analyzing eco-friendly recommendations. By distributing heavy processing tasks across threads, multi-threading enhances responsiveness, supporting EcoStyle’s commitment to seamless interactions in a sustainability-focused marketplace.

In addition to performance improvements, the multi-threading setup helps scale the app for future features, such as more advanced sustainability metrics. As EcoStyle expands, multi-threading will play an essential role in maintaining optimal performance, empowering users to make informed, eco-conscious decisions efficiently.

## f. Caching

In the LoginView, caching is implemented using the Flutter Secure Storage package, ensuring that sensitive user data such as email addresses and passwords are stored securely. Upon a successful login, the app saves the user's email and password, allowing for quick retrieval when the LoginView is initialized. The _loadEmail function checks for any previously cached email and pre-fills the email field, enhancing user convenience. Furthermore, if the user opts for biometric authentication, the app uses the cached credentials for automatic login. The caching mechanism also includes error handling for cases where cached data is unavailable, providing a user-friendly message if they need to log in manually. 

In the ProfileView, caching is managed through the SharedPreferences library, which enables persistent storage of user data across app sessions. During the initialization of the ProfileView, user data such as name, phone number, address, and profile image URL are retrieved from SharedPreferences. If any data is missing, the app falls back on fetching user information from Firestore. Once data is retrieved, it is stored in SharedPreferences for future access, ensuring quick retrieval without requiring additional network requests. When users update their profile information, the new data is immediately saved to SharedPreferences, allowing offline access and improving app responsiveness. This caching strategy minimizes database reads, reduces data usage, and enhances the overall user experience by providing immediate access to profile information, even without an internet connection.
