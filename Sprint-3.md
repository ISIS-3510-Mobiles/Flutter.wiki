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

- Question: "How important is it for users to customize the profile?"

Type: Type 2 (Direct User Experience Improvement):

Context: Understanding the significance of profile customization—such as adding a profile photo—enables us to assess its impact on user engagement, satisfaction, and the perceived value of personalization within the app. Adding a profile photo allows users to express themselves and can lead to a more personalized user experience. Researching this feature helps prioritize elements that enhance user engagement and satisfaction, which are essential for fostering long-term retention and user loyalty.

Implementation: Users can currently upload a profile photo using either their camera or gallery, giving them flexibility and control over their profile appearance. This functionality promotes a more interactive and personalized experience, aligning with the app’s goals of fostering connection and trust within the user community.

Answering the Question: The importance of this feature can be assessed by analyzing how many users add profile photos and whether users with profile photos show higher engagement metrics—such as more frequent app visits or interactions with others. This information would suggest that visual personalization features, like profile photos, have a positive influence on user satisfaction and retention. Additionally, by providing options to upload a photo from the camera or gallery, we meet users' preferences for customization, making it easier and more appealing for them to engage deeply with the app.

This answers the question of how important it is for users to add a profile photo by making it possible to measure the engagement associated with users who upload a profile photo versus those who don’t. Here’s how:

Image Upload Tracking: The _changeProfileImage method allows users to upload a profile photo, and updates the image URL in Firestore. This addition helps track whether or not a user has added a photo, enabling comparison of engagement data.

Stateful Updates and Visual Feedback: The app provides immediate visual feedback when a photo is added or changed, making the experience smoother and encouraging more users to personalize their profile. Tracking _isUploading enables the UI to display the status of image uploads, which helps evaluate user interaction rates with the profile photo feature.

Interaction Monitoring: Firebase Firestore stores the imgUrl and other profile data, so queries can be written later to analyze how many users have uploaded profile photos. By examining whether users with profile photos have higher interaction frequencies (e.g., app visits, updates to other profile details), the importance of the profile photo feature can be quantitatively assessed.

UI Engagement: The code supports engagement by offering users options to upload images from the camera or gallery, providing flexibility that encourages users to complete this step. Observing how many users take advantage of this feature can reveal the feature's significance in user retention and satisfaction.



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

## b. BQS for this sprint with pipeline

- Question: "How important is it for users to customize the profile?"

Type: Type 2 (Direct User Experience Improvement):

<img width="573" alt="image" src="https://github.com/user-attachments/assets/4484e7bb-de18-477d-bb26-00154bda1fd4">

The pipeline begins with User Interaction, where users are prompted to upload a profile photo, either from their camera or their device's gallery. This feature empowers users to personalize their profiles, enhancing their connection and engagement with the app. Once a photo is uploaded, the Image Upload Tracking component records this event through the _changeProfileImage method, which updates the photo's URL in Firestore. This mechanism not only tracks the upload but also establishes a foundation for measuring user engagement and satisfaction.

Following the upload, Stateful Updates and Visual Feedback ensure that users receive immediate confirmation of their action. This feedback is crucial for creating a seamless user experience, encouraging users to continue personalizing their profiles. Subsequently, Interaction Monitoring takes place, in the Firebase Firestore where the uploaded profile photo's URL and other relevant profile data is stored. This allows the application to perform queries that analyze user interactions. The UI Engagement stage evaluates how many users engage with the photo upload feature, offering options to upload images easily. Finally, the Engagement Analysis phase compares engagement metrics between users who have uploaded a profile photo and those who haven't, leading to a detailed evaluation of the Importance of Customization. This analysis helps to understand the correlation between profile personalization and user satisfaction, engagement, and retention in the app.

## c. Eventual Connectivity

## d. Local storage

## e. Multi-threading

## f. Caching
