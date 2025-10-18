# Lesson 5: Forms, Validation & Keyboard in Jetpack Compose

## 📚 Learning Objectives

In this lesson, you will learn how to:
- Create interactive forms using TextField components
- Implement real-time validation for user input
- Customize keyboard types and actions using KeyboardOptions
- Display error messages and validation feedback
- Manage focus between input fields
- Handle password visibility toggle
- Apply input filters and constraints

## 🎯 What You'll Build

A complete **Registration Form** with:
- Full Name input
- Email Address input
- Phone Number input
- Password input with visibility toggle
- Confirm Password input
- Real-time validation
- Success dialog on valid submission

## 📸 Screenshots

<p align="center">
  <img src="screenshot/Screenshot_20251018_225829_AndroidKotlinLesson5.jpg" width="300" alt="Registration Form"/>
  <img src="screenshot/Screenshot_20251018_225835_AndroidKotlinLesson5.jpg" width="300" alt="Form with Validation"/>
</p>

## 🔑 Key Concepts

### 1. TextField Components

```kotlin
OutlinedTextField(
    value = name,
    onValueChange = { name = it },
    label = { Text("Full Name") },
    leadingIcon = { Icon(Icons.Default.Person, contentDescription = "Name") },
    modifier = Modifier.fillMaxWidth()
)
```

**Properties:**
- `value`: Current text value
- `onValueChange`: Callback when text changes
- `label`: Floating label text
- `leadingIcon`: Icon at the start
- `trailingIcon`: Icon at the end
- `isError`: Shows error state
- `supportingText`: Helper or error text below field

### 2. Real-Time Validation

```kotlin
fun validateEmail(email: String): String? {
    return when {
        email.isEmpty() -> "Email is required"
        !email.matches(Regex("^[A-Za-z0-9+_.-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,}$")) -> 
            "Invalid email format"
        else -> null
    }
}
```

**Validation Techniques:**
- Return `null` for valid input
- Return error message string for invalid input
- Validate on every text change
- Use regex patterns for complex validation

### 3. KeyboardOptions

```kotlin
keyboardOptions = KeyboardOptions(
    keyboardType = KeyboardType.Email,
    imeAction = ImeAction.Next,
    capitalization = KeyboardCapitalization.Words
)
```

**KeyboardType Options:**
- `Text`: Standard keyboard
- `Email`: Email-optimized keyboard
- `Phone`: Numeric keypad for phone numbers
- `Password`: Password input with obscured text
- `Number`: Numeric keyboard
- `Uri`: URL input

**ImeAction Options:**
- `Next`: Move to next field
- `Done`: Close keyboard
- `Search`: Search action
- `Send`: Send action
- `Go`: Go action

### 4. KeyboardActions

```kotlin
keyboardActions = KeyboardActions(
    onNext = { focusManager.moveFocus(FocusDirection.Down) },
    onDone = { focusManager.clearFocus() }
)
```

**Focus Management:**
- Use `LocalFocusManager` to control focus
- `moveFocus(FocusDirection.Down)`: Move to next field
- `moveFocus(FocusDirection.Up)`: Move to previous field
- `clearFocus()`: Close keyboard

### 5. Password Visibility Toggle

```kotlin
var passwordVisible by remember { mutableStateOf(false) }

OutlinedTextField(
    value = password,
    onValueChange = { password = it },
    visualTransformation = if (passwordVisible) 
        VisualTransformation.None 
    else 
        PasswordVisualTransformation(),
    trailingIcon = {
        IconButton(onClick = { passwordVisible = !passwordVisible }) {
            Icon(
                imageVector = if (passwordVisible) 
                    Icons.Default.Visibility 
                else 
                    Icons.Default.VisibilityOff,
                contentDescription = "Toggle password visibility"
            )
        }
    }
)
```

### 6. Error Display

```kotlin
OutlinedTextField(
    // ... other properties
    isError = emailError != null,
    supportingText = {
        if (emailError != null) {
            Text(
                text = emailError!!,
                color = MaterialTheme.colorScheme.error
            )
        }
    }
)
```

### 7. Input Filtering

```kotlin
OutlinedTextField(
    value = phone,
    onValueChange = {
        // Only allow digits and max 10 characters
        if (it.length <= 10) {
            phone = it.filter { char -> char.isDigit() }
        }
    }
)
```

## 🛠️ Validation Functions Explained

### Name Validation
- Minimum 2 characters
- Only letters and spaces allowed
- Uses regex pattern: `^[a-zA-Z\\s]+$`

### Email Validation
- Standard email format
- Uses regex pattern: `^[A-Za-z0-9+_.-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,}$`

### Phone Validation
- Exactly 10 digits required
- Auto-filters non-numeric characters

### Password Validation
- Minimum 8 characters
- At least 1 uppercase letter
- At least 1 digit

### Confirm Password Validation
- Must match the password field
- Validates on both password and confirm password changes

## 📝 Code Structure

```
MainActivity.kt
├── MainActivity (Activity)
├── RegistrationForm (Composable)
│   ├── State Management (remember)
│   ├── Form Fields (OutlinedTextField)
│   ├── Buttons (Register & Clear)
│   └── Success Dialog (AlertDialog)
└── Validation Functions
    ├── validateName()
    ├── validateEmail()
    ├── validatePhone()
    ├── validatePassword()
    └── validateConfirmPassword()
```

## 🚀 How to Run

1. Open the project in Android Studio
2. Sync Gradle dependencies (the project uses Material Icons Extended)
3. Run the app on an emulator or physical device
4. Try filling out the form and see validation in action!

## 🎓 Learning Exercises

### Beginner
1. Add a new field for "Age" with numeric validation (18-100)
2. Change the color scheme of error messages
3. Add a character counter to the name field

### Intermediate
1. Add a checkbox for "Terms and Conditions" with validation
2. Implement a custom date picker field for birthdate
3. Add a dropdown field for country selection
4. Create a "strength meter" for the password field

### Advanced
1. Implement debounced validation (validate after user stops typing)
2. Add async validation (e.g., check if email already exists)
3. Create a multi-step form with navigation
4. Implement form state persistence across configuration changes
5. Add accessibility features (content descriptions, semantic properties)

## 📖 Additional Resources

- [TextField Documentation](https://developer.android.com/jetpack/compose/text/user-input)
- [KeyboardOptions API](https://developer.android.com/reference/kotlin/androidx/compose/foundation/text/KeyboardOptions)
- [Form Validation Best Practices](https://developer.android.com/topic/architecture/ui-layer/events)
- [Material Design Text Fields](https://m3.material.io/components/text-fields/overview)

## 🔧 Dependencies Used

```kotlin
implementation("androidx.compose.material3:material3")
implementation("androidx.compose.material:material-icons-extended:1.7.5")
```

## 💡 Tips & Best Practices

1. **Validate Early**: Show errors as users type for immediate feedback
2. **Clear Error Messages**: Be specific about what's wrong
3. **Keyboard Context**: Use appropriate keyboard types for each field
4. **Focus Flow**: Guide users through the form with proper IME actions
5. **Password Security**: Always use PasswordVisualTransformation by default
6. **Accessibility**: Provide clear content descriptions for screen readers
7. **State Management**: Use remember for UI state, ViewModel for business logic
8. **Input Filtering**: Prevent invalid input before it's entered

## 🐛 Common Issues & Solutions

### Issue: Validation error not showing
**Solution**: Ensure `isError` is set to true and `supportingText` is provided

### Issue: Keyboard not showing correct type
**Solution**: Check `KeyboardOptions.keyboardType` is set correctly

### Issue: Focus not moving to next field
**Solution**: Verify `KeyboardActions` and `ImeAction` are properly configured

### Issue: Icons not found (Visibility/VisibilityOff)
**Solution**: Add Material Icons Extended dependency to build.gradle.kts


**Happy Coding! 🚀**

Made with ❤️ for Android Kotlin Learners

