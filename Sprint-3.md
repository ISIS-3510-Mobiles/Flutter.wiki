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

# 3. 3 Business Questions

- Question: "How important is it for users to add a profile photo?"

Type: Type 2 (Descriptive Analysis)
Context: Understanding the importance of profile customization, such as adding a profile photo, can help enhance user engagement and personalization features. This knowledge allows us to prioritize features that contribute to user satisfaction and retention.

- Question: "How important is it for users to add a profile photo?"

Type: 
Context: 


- Question: "How important is it for users to add a profile photo?"

Type: 
Context: 


# 4. Multi-threading

# 5. Local Storage

# 6. Implemented EC

# 7. Caching strategy

# 8. How we shared our implementation

# 9. Deliverable

## a. List of features (including sprint 2 features)

## b. BQS for this sprint with pipeline

## c. Eventual Connectivity

## d. Local storage

## e. Multi-threading

## f. Caching
