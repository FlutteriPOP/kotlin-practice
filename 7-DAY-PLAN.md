# 7-Day Learning Plan

Complete learning plan with daily lessons and tasks. Work through one day at a time.

---

# Day 1: Kotlin Fundamentals

## What to Learn

### Variables and Data Types
- val (immutable) vs var (mutable)
- Int, Double, String, Boolean, Char
- Type inference
- Null safety basics

### Operators
- Arithmetic (+, -, *, /, %)
- Comparison (==, !=, <, >, <=, >=)
- Logical (&&, ||, !)

### String Templates
- Include variables in strings
- Use $ for variables
- Use ${} for expressions

### Conditionals
- if-else statements
- when expression
- Boolean logic

## What to Practice

1. Create variables of different types
2. Practice arithmetic operations
3. Use string templates
4. Write conditional statements
5. Use when expression for multiple conditions

## Where to Practice

- Kotlin Playground (online, no installation)
- Android Studio (create Kotlin file)
- IntelliJ IDEA Community Edition

## Daily Task: Age Category Program

**Goal:** Create a program that determines age category based on age.

**Requirements:**
- Store age in a variable
- Determine category: Child (0-12), Teenager (13-19), Adult (20-59), Senior (60+)
- Display message with age and category

**Example Output:**
```
You are 25 years old. You are an Adult.
```

**Steps:**
1. Create age variable
2. Write conditional logic (if-else or when)
3. Store category in variable
4. Display result using string template
5. Test with different ages

**Bonus Challenges:**
- Handle invalid ages (negative, over 150)
- Use when expression instead of if-else
- Add more detailed categories
- Include person's name

---

# Day 2: Functions and Collections

## What to Learn

### Functions
- Creating functions
- Parameters and return types
- Default parameters
- Named arguments
- Single-expression functions

### Lists
- Immutable (listOf) vs Mutable (mutableListOf)
- Add, remove, get items
- Check if exists
- Get size
- Iterate through

### Sets
- Unique items only
- setOf vs mutableSetOf
- Fast membership testing

### Maps
- Key-value pairs
- mapOf vs mutableMapOf
- Get value by key
- Iterate through entries

### Collection Operations
- filter: Select items
- map: Transform items
- sort: Arrange in order
- sum, count, etc.

## What to Practice

1. Create functions with parameters
2. Functions that return values
3. Work with lists (add, remove, access)
4. Use sets to remove duplicates
5. Work with maps for key-value data
6. Apply filter and map operations

## Daily Task: Shopping List Program

**Goal:** Create shopping list manager using functions and mutable list.

**Requirements:**
- Function to add item
- Function to remove item
- Function to display all items
- Function to count items
- Function to check if item exists

**Example Usage:**
```
Add "Milk"
Add "Bread"
Add "Eggs"
Display list → 1. Milk, 2. Bread, 3. Eggs
Remove "Bread"
Display list → 1. Milk, 2. Eggs
Check "Milk" → Milk is in your list
Count items → You have 2 items
```

**Steps:**
1. Create mutable list for items
2. Write addItem function
3. Write displayList function
4. Write removeItem function
5. Write countItems function
6. Write checkItem function
7. Test all functions

**Bonus Challenges:**
- Clear all items function
- Get item by position
- Sort list alphabetically
- Prevent duplicate items
- Track quantities with map

---

# Day 3: Object-Oriented Programming

## What to Learn

### Classes and Objects
- Classes as blueprints
- Objects as instances
- Properties (val/var)
- Methods (functions in classes)

### Constructors
- Primary constructor
- Init block
- Property initialization

### Data Classes
- Designed for holding data
- Auto-generated methods (toString, equals, copy)
- When to use

### Inheritance
- Classes inheriting from other classes
- Code reuse
- "Is-a" relationship
- open keyword

## What to Practice

1. Create simple classes with properties
2. Add methods to classes
3. Create multiple objects from same class
4. Use data classes
5. Create class hierarchies with inheritance

## Daily Task: Library System Design

**Goal:** Design library system with Book and Author classes.

**Requirements:**

**Author Class:**
- Properties: name, birth year, nationality
- Method: get author information

**Book Class:**
- Properties: title, author (Author object), publication year, pages
- Methods: get summary, check if long (>300 pages), calculate age

**Example:**
```
Author: J.K. Rowling (Born: 1965, British)

Book: Harry Potter and the Philosopher's Stone
Author: J.K. Rowling
Published: 1997
Pages: 309
This book is long: true
Book age: 27 years
```

**Steps:**
1. Design Author class with properties
2. Add method to get author info
3. Test Author class
4. Design Book class with properties
5. Add methods (summary, isLong, getAge)
6. Create multiple authors and books
7. Display information

**Bonus Challenges:**
- Convert to data classes
- Add more methods
- Create Library class to manage books
- Add book categories
- Use inheritance for specialized book types

---

# Day 4: Android Studio and First App

## What to Learn

### Android Studio Interface
- Project panel
- Editor
- Layout editor
- Logcat
- Device manager

### Project Structure
- app/src/main/java: Kotlin code
- app/src/main/res: Resources
- AndroidManifest.xml: Configuration
- build.gradle: Build config

### Activity Lifecycle
- onCreate, onStart, onResume
- onPause, onStop, onDestroy
- Why it matters

### XML Layouts
- Define UI structure
- Common attributes
- Preview in Android Studio

### Basic UI Components
- TextView: Display text
- Button: Clickable element
- EditText: Text input

### Connecting UI to Code
- findViewById or view binding
- Setting click listeners
- Updating UI

## What to Practice

1. Explore Android Studio
2. Modify Hello World app
3. Add buttons to layout
4. Handle button clicks
5. Update UI programmatically

## Daily Task: Modified Hello World App

**Goal:** Create interactive app with button that changes text.

**Requirements:**
- TextView displaying your name
- Button with appropriate text
- When clicked, TextView changes to greeting
- Clean layout
- Proper IDs for all views

**Example:**
```
Initial: "Your Name"
After click: "Hello, Your Name! Welcome to Android!"
```

**Steps:**
1. Create new project (Empty Activity)
2. Open activity_main.xml
3. Modify TextView to show your name
4. Add Button below TextView
5. Give both views IDs
6. In MainActivity.kt, set up click listener
7. Change TextView text when button clicked
8. Run and test

**Bonus Challenges:**
- Toggle between two messages
- Count button clicks
- Add multiple buttons with different actions
- Show toast messages
- Improve styling

---

# Day 5: Layouts and UI Design

## What to Learn

### Layout Types
- LinearLayout: Row or column
- ConstraintLayout: Flexible positioning
- FrameLayout: Stacking
- ScrollView: Scrollable content

### ConstraintLayout
- Constraints to parent and other views
- Chains for linked views
- Bias for positioning
- Most powerful layout

### UI Components
- TextView, EditText, Button
- ImageView, CheckBox, RadioButton
- Switch, ProgressBar

### Resources
- strings.xml: All text
- colors.xml: Color definitions
- dimens.xml: Size values
- drawable: Images and graphics

### Best Practices
- Use ConstraintLayout
- Avoid deep nesting
- Use wrap_content and match_parent
- Provide adequate spacing
- Extract all strings to resources

### Material Design
- Google's design system
- Material components
- Professional appearance

## What to Practice

1. Create layouts with LinearLayout
2. Build layouts with ConstraintLayout
3. Design forms with multiple inputs
4. Extract strings to resources
5. Experiment with different components

## Daily Task: Profile Screen Design

**Goal:** Design profile screen with image, name, bio, and button.

**Requirements:**
- Profile ImageView at top
- Name TextView (larger text)
- Title/Role TextView (smaller text)
- Bio TextView (multiple lines)
- Contact Button
- Proper spacing throughout
- All text in string resources
- Clean, professional layout

**Example Content:**
```
Name: John Doe
Title: Android Developer
Bio: Passionate about creating beautiful mobile applications.
Button: Contact Me
```

**Steps:**
1. Choose layout type (ConstraintLayout recommended)
2. Add ImageView for profile picture
3. Add TextViews for name, title, bio
4. Add Button
5. Set appropriate sizes and spacing
6. Extract all text to strings.xml
7. Test on different screen sizes

**Bonus Challenges:**
- Add more information (email, phone)
- Use CardView for better appearance
- Add icons
- Create landscape layout variant
- Make button functional
- Use Material Design components

---

# Day 6: User Interaction and Logic

## What to Learn

### Handling Input
- Getting text from EditText
- Converting to String
- Parsing to numbers
- Input validation

### Click Listeners
- setOnClickListener
- Lambda expressions
- Multiple buttons

### Showing Messages
- Toast: Brief popup
- Snackbar: Message with action
- AlertDialog: Modal dialog

### View Binding
- Type-safe view access
- Replaces findViewById
- Null-safe
- Recommended approach

### Updating UI
- Changing text
- Changing visibility (VISIBLE, INVISIBLE, GONE)
- Enabling/disabling views
- Changing colors

### Input Validation
- Check for empty fields
- Verify format
- Provide feedback
- Prevent invalid submissions

## What to Practice

1. Get input from EditText
2. Validate user input
3. Show toast messages
4. Handle button clicks
5. Update UI dynamically
6. Use view binding

## Daily Task: Simple Calculator App

**Goal:** Build calculator that performs basic arithmetic operations.

**Requirements:**
- Two EditText fields for numbers
- Four buttons: Add, Subtract, Multiply, Divide
- TextView to display result
- Input validation (check for empty fields)
- Handle division by zero
- Clear functionality

**Example:**
```
Input: 10, 5
Click Add → Result: 15
Click Divide → Result: 2
```

**Steps:**
1. Design layout with two EditTexts
2. Add four operation buttons
3. Add result TextView
4. Set up view binding
5. Create click listeners for each button
6. Get input values and validate
7. Perform calculation
8. Display result
9. Handle errors (empty fields, division by zero)
10. Test all operations

**Bonus Challenges:**
- Add more operations (modulus, power)
- Keep calculation history
- Better UI with Material Design
- Handle decimal numbers
- Scientific calculator features
- Keyboard handling

---

# Day 7: Data Persistence and Review

## What to Learn

### Why Data Persistence
- Apps close and restart
- Data lost by default
- Need to save important data
- Better user experience

### SharedPreferences
- Key-value storage
- Simple and lightweight
- Perfect for small data
- Built into Android

**What to store:**
- User preferences
- Settings
- Simple values
- App state

**Data types:**
- String, Int, Boolean, Float, Long

### Saving Data
- Get SharedPreferences instance
- Get editor
- Put values with keys
- Apply or commit changes

### Loading Data
- Get SharedPreferences instance
- Get values with keys
- Provide default values
- Handle missing data

### Lifecycle Integration
- Save in onPause/onStop
- Load in onCreate
- Persist through configuration changes

### Other Options
- Room: Database for structured data
- Files: For documents, images
- DataStore: Modern alternative

## What to Practice

1. Save simple values
2. Retrieve saved values
3. Create settings screen
4. Integrate with lifecycle
5. Review all week's concepts

## Daily Task: Settings Screen with Persistence

**Goal:** Create settings screen that saves user preferences.

**Requirements:**
- EditText for name
- EditText for favorite color
- Save button
- Display saved preferences
- Data persists after app restart
- Handle first launch (no saved data)
- Optional: Clear button

**Example:**
```
First launch: Empty fields
User enters: Name = "John", Color = "Blue"
Click Save
Display: "Hello John! Your favorite color is Blue."
Close and reopen app
Display still shows: "Hello John! Your favorite color is Blue."
```

**Steps:**
1. Design layout with input fields
2. Add save button and display area
3. Define preference keys as constants
4. Create save function using SharedPreferences
5. Create load function
6. Set up save button click listener
7. Load data in onCreate
8. Test by closing and reopening app
9. Verify data persists

**Bonus Challenges:**
- Add more preferences
- Validate input
- Show saved color visually
- Create separate settings activity
- Edit mode vs display mode
- Support multiple profiles

---

# Week Review

## What You've Learned

### Day 1: Kotlin Fundamentals
- Variables (val/var)
- Data types
- Operators
- Conditionals (if/when)
- String templates

### Day 2: Functions and Collections
- Creating functions
- Parameters and returns
- Lists, sets, maps
- Collection operations

### Day 3: Object-Oriented Programming
- Classes and objects
- Properties and methods
- Constructors
- Data classes
- Inheritance

### Day 4: Android Studio and First App
- Android Studio navigation
- Project structure
- Activity lifecycle
- XML layouts
- Button clicks

### Day 5: Layouts and UI Design
- Layout types
- ConstraintLayout
- UI components
- Resources
- Material Design

### Day 6: User Interaction
- User input
- Input validation
- Toast messages
- View binding
- Dynamic UI updates

### Day 7: Data Persistence
- SharedPreferences
- Saving data
- Loading data
- Lifecycle integration

## Skills Acquired

You can now:
- Write Kotlin code
- Create Android apps
- Design user interfaces
- Handle user interaction
- Save and load data
- Debug issues
- Use Android Studio effectively

## What's Next?

### Build Projects
See [PROJECTS.md](PROJECTS.md) for three complete project ideas:
- Counter app
- To-do list app
- Weather app

### Continue Learning
See [RESOURCES.md](RESOURCES.md) for:
- Learning tips
- Best practices
- Free resources
- Community links
- Advanced topics

### Keep Practicing
- Code every day
- Build your own ideas
- Join communities
- Share your work
- Help others
- Never stop learning

## Congratulations!

You've completed the 7-day learning plan! You now have a solid foundation in Kotlin and Android development. Keep building, keep learning, and most importantly - have fun!

---

[← Back to Main](README.md) | [Next: Projects →](PROJECTS.md)
