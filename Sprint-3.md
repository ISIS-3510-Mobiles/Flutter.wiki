# 1. Implementation of Feedback and Feature Enhancements

In Sprint 3, the team focused on implementing all the features from Sprint 2, specifically addressing the feedback received during the oral exam regarding input validation for user registration and login functionalities. This report details the feedback provided and the subsequent improvements made to ensure a better user experience and data integrity.

## Feedback Received
During the oral exam, the primary feedback highlighted the need for improved validation on user input in the text box fields within the login, register, and profile views. The key points of feedback were:
- Implement limitations on user input to prevent invalid data entries, such as names composed entirely of spaces or other inappropriate formats.

## Features Implemented
To address the feedback, the team enhanced the validation logic for user inputs in the following areas:

1. **Email Validation**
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


2. **Password Validation**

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

Name Validation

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

Address Validation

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

Phone Number Validation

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

# 2. Eventual Connectivity Solutions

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



- Question: " "

Type: 
Context: 


- Question: " "

Type: 
Context: 


# 4. Multi-threading

# 5. Local Storage

# 6. Implemented EC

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

* Investigating the significance of profile customization, such as the ability to add a profile photo, and its impact on user engagement and satisfaction.

* Users can upload profile photos via camera or gallery, with metrics being tracked to assess the effectiveness of this feature. Also, this is another use of a sensor on the phone. 

* Multi-threading ...

* Local storage...

* Caching Strategy such as, specific caching mechanisms that are utilized in the Login and the Profile views for managing user sessions and data securely and defectively.


## b. BQS for this sprint with pipeline

- Question: "How important is it for users to customize the profile?"

Type: Type 2 (Direct User Experience Improvement):

<img width="608" alt="image" src="https://github.com/user-attachments/assets/7a2bdb59-2e2a-4386-af3f-0b2e311cbba4">

Users can update their profile images by invoking the _changeProfileImage method, which allows users to select an image from either the camera or gallery and subsequently uploads it to Firebase Storage. The profile image's URL is then updated in Firestore, and the user is notified of the successful upload through a Snackbar message. Additionally, the app tracks the number of times a user updates their profile picture to enhance engagement analytics. 


## c. Eventual Connectivity

* Login and Register View
The Login and Register views of the app are designed to handle various scenarios of intermittent network connectivity. When the app detects no internet connection, it promptly displays a message indicating the network is unreachable, thereby preventing unnecessary server requests. In the event of a network timeout, users receive a clear error message regarding the failure, which minimizes frustration associated with waiting. If the connection is interrupted during a session—such as when switching from Wi-Fi to mobile data—the app informs users of the disconnection and prompts them to retry their action. Additionally, should the app fail to reach the authentication server due to downtime or misconfiguration, users are again notified with an error message.

* Update Info View
The Update Info view incorporates a connectivity check to enhance error management during network disruptions. Before attempting to update user information, the app verifies the internet connection using the connectivity_plus package. If the connectivity check reveals no internet access, an error message is displayed, and the update process is halted, preventing potential data loss. Should connectivity be lost during an update, users receive feedback to inform them of the issue and guidance to check their connection or retry. 

* Change Password View
The Change Password view also emphasizes user experience by integrating connectivity checks to prevent issues during password changes. Similar to the Update Info view, it utilizes the connectivity_plus package to ensure the user is connected to the internet before proceeding. If no connection is detected, an informative error message halts the password change attempt. Furthermore, if the connection drops during the process, the app provides feedback, clarifying the nature of the failure. Additional safeguards are in place to ensure the user's new password meets security requirements and matches confirmation inputs. Importantly, if the original login was recent, the app allows users to retry the password change upon reconnection; otherwise, it prompts a re-login for added security, balancing usability with safety.

## d. Local storage

## e. Multi-threading

## f. Caching

In the LoginView, caching is implemented using the Flutter Secure Storage package, ensuring that sensitive user data such as email addresses and passwords are stored securely. Upon a successful login, the app saves the user's email and password, allowing for quick retrieval when the LoginView is initialized. The _loadEmail function checks for any previously cached email and pre-fills the email field, enhancing user convenience. Furthermore, if the user opts for biometric authentication, the app uses the cached credentials for automatic login. The caching mechanism also includes error handling for cases where cached data is unavailable, providing a user-friendly message if they need to log in manually. 

In the ProfileView, caching is managed through the SharedPreferences library, which enables persistent storage of user data across app sessions. During the initialization of the ProfileView, user data such as name, phone number, address, and profile image URL are retrieved from SharedPreferences. If any data is missing, the app falls back on fetching user information from Firestore. Once data is retrieved, it is stored in SharedPreferences for future access, ensuring quick retrieval without requiring additional network requests. When users update their profile information, the new data is immediately saved to SharedPreferences, allowing offline access and improving app responsiveness. This caching strategy minimizes database reads, reduces data usage, and enhances the overall user experience by providing immediate access to profile information, even without an internet connection.
