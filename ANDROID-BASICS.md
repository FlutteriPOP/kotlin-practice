# Android Basics

Essential Android concepts you need to know for app development.

## App Components

### Activities

Activities represent a single screen with UI.

**What they do:**
- Display user interface
- Handle user interactions
- Manage screen-specific logic
- Container for UI elements

**Activity Lifecycle:**

Activities go through states:
- **onCreate:** Being created
- **onStart:** Becoming visible
- **onResume:** Ready for interaction
- **onPause:** Losing focus
- **onStop:** No longer visible
- **onDestroy:** Being destroyed

**Why it matters:**
- Save data at right time
- Release resources properly
- Handle configuration changes
- Prevent memory leaks

### Fragments

Reusable portions of UI within an activity.

**What they do:**
- Represent piece of UI
- Can be combined in one activity
- Reusable across activities
- Have own lifecycle

**When to use:**
- Tab layouts
- Navigation drawer content
- Reusable components
- Flexible UIs for different screens

### ViewModels

Store and manage UI-related data in lifecycle-conscious way.

**What they do:**
- Hold data for UI
- Survive configuration changes (like rotation)
- Separate UI logic from UI controllers
- Provide data to activities/fragments

**Benefits:**
- Data survives screen rotation
- Cleaner code organization
- Easier to test
- No data loss

---

## User Interface

### XML Layouts

Define UI structure using markup language.

**Benefits:**
- Visual preview in Android Studio
- Separate design from logic
- Easy to understand
- Support different screen sizes

**Common attributes:**
- android:id - Unique identifier
- android:layout_width - Width
- android:layout_height - Height
- android:text - Text content
- android:padding - Internal spacing
- android:margin - External spacing

### Layout Types

**LinearLayout:**
- Arranges children in row or column
- Simple and straightforward
- Can use weights for distribution

**ConstraintLayout:**
- Most powerful and flexible
- Position views relative to each other
- Flat hierarchy (better performance)
- Recommended for complex layouts

**FrameLayout:**
- Stacks views on top of each other
- Simple container
- Good for fragments

**ScrollView:**
- Makes content scrollable
- Essential for long content
- Can only have one direct child

### Common UI Components

**TextView:** Display text

**EditText:** Text input field

**Button:** Clickable element

**ImageView:** Display images

**CheckBox:** Toggle option

**RadioButton:** Single choice from group

**Switch:** Toggle between states

**ProgressBar:** Show loading state

---

## Resources

The resources folder organizes all non-code assets.

### Resource Types

**drawable:** Images, icons, graphics

**layout:** XML layout files

**values:**
- strings.xml: All text
- colors.xml: Color definitions
- dimens.xml: Size values
- styles.xml: Reusable styles

**mipmap:** App launcher icons

### Why Use Resources

**Separation:** Keep content separate from code

**Localization:** Easy to support multiple languages

**Device Variations:** Different resources for different devices

**Best Practices:**
- Never hardcode text in layouts
- Always use string resources
- Define colors in colors.xml
- Use dimension resources for sizes

---

## Gradle

Build system for Android apps.

### What Gradle Does

**Build Automation:**
- Compiles code
- Packages resources
- Creates APK/AAB files
- Runs tests

**Dependency Management:**
- Downloads external libraries
- Manages versions
- Resolves conflicts

### Gradle Files

**Project-level build.gradle:**
- Configuration for entire project
- Plugin versions
- Repository definitions

**App-level build.gradle:**
- App ID and version
- Minimum and target SDK
- Dependencies
- Build configuration

### Key Configuration

**Application ID:** Unique identifier for your app

**Version Code:** Integer version number (increments with each release)

**Version Name:** Human-readable version (e.g., "1.0.0")

**Minimum SDK:** Lowest Android version supported

**Target SDK:** Android version app is designed for

**Compile SDK:** Android version used to compile

---

## App Manifest

AndroidManifest.xml is the app's configuration file.

### What It Contains

**App Information:**
- Package name
- App icon and label
- Supported features

**Components:**
- All activities must be declared
- Services, broadcast receivers
- Content providers

**Permissions:**
- What app needs access to
- Internet, camera, location, etc.
- User must grant dangerous permissions

**Intent Filters:**
- How app responds to intents
- Which activity launches on app start
- Deep linking configuration

---

## Project Structure

Understanding where files go.

### Main Folders

**app/src/main/java:** Your Kotlin code

**app/src/main/res:** All resources

**app/src/main/AndroidManifest.xml:** App configuration

**app/build.gradle:** App-level build config

### Package Organization

Common structure:
- **ui:** Activities and Fragments
- **viewmodel:** ViewModels
- **data:** Data classes and repositories
- **util:** Utility functions
- **adapter:** RecyclerView adapters

---

## View Binding

Modern, type-safe way to access views.

### What It Is

- Replaces findViewById
- Type-safe
- Null-safe
- Recommended approach

### Benefits

- No more findViewById
- Compile-time safety
- Auto-completion
- Cleaner code

---

## Data Persistence

### SharedPreferences

Simple key-value storage for small data.

**What to store:**
- User preferences
- Settings
- Simple values
- Flags and states

**Data types supported:**
- String, Int, Boolean, Float, Long

**When to use:**
- Small amounts of data
- Simple key-value pairs
- User preferences

### Other Options

**Room Database:** For structured data, complex queries

**Files:** For documents, images

**DataStore:** Modern alternative to SharedPreferences

---

## Material Design

Google's design system for Android.

### What It Is

- Consistent look and feel
- Modern and clean
- Well-documented guidelines
- Built-in components

### Material Components

- MaterialButton
- TextInputLayout
- FloatingActionButton
- CardView
- And many more

### Benefits

- Professional appearance
- User familiarity
- Accessibility built-in
- Easy to implement

---

## Best Practices

### Layout

- Use ConstraintLayout for complex UIs
- Avoid deep nesting
- Use wrap_content and match_parent appropriately
- Provide adequate spacing

### Resources

- Always use string resources
- Define colors in colors.xml
- Use dimension resources
- Never hardcode text

### Code Organization

- Separate concerns
- Use ViewModels for data
- Keep activities/fragments focused on UI
- Extract logic to functions

### Performance

- Flat view hierarchy
- Avoid unnecessary layouts
- Use RecyclerView for lists
- Optimize images

---

## Common Patterns

### Getting User Input

1. Get reference to EditText
2. Get text with .text.toString()
3. Validate input
4. Use the data

### Handling Button Clicks

1. Get reference to button
2. Set click listener
3. Execute code when clicked
4. Update UI as needed

### Showing Messages

**Toast:** Brief popup message

**Snackbar:** Message with optional action

**AlertDialog:** Modal dialog requiring response

### Updating UI

- Change text with .text property
- Change visibility (VISIBLE, INVISIBLE, GONE)
- Enable/disable with isEnabled
- Change colors dynamically

---

## Lifecycle Best Practices

### When to Save Data

- **onPause:** User leaving app
- **onStop:** App no longer visible
- Before important changes

### When to Load Data

- **onCreate:** App starting
- **onResume:** App becoming active
- When needed for display

---

## What's Next?

Now that you understand Android basics, start the learning plan:

[7-DAY-PLAN.md](7-DAY-PLAN.md) - 7-day structured learning with daily tasks

---

[← Back to Main](README.md)
