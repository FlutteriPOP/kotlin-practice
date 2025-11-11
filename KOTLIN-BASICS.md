# Kotlin Basics

Essential Kotlin concepts you need to know for Android development.

## Variables

Variables store data. Think of them as labeled boxes.

### Two Types

**val (Immutable)** - Cannot change after set
- Use by default
- Safer
- Prevents bugs

**var (Mutable)** - Can change anytime
- Use only when needed
- More flexible
- Less safe

### Data Types

**Numbers:**
- Int: Whole numbers (1, 42, -10)
- Double: Decimals (3.14, -0.5)
- Long: Very large numbers

**Text:**
- String: Text of any length ("Hello")
- Char: Single character ('A')

**Boolean:**
- true or false
- Used for conditions

### Type Inference

Kotlin figures out types automatically. You don't always need to specify.

### Null Safety

Variables cannot be null by default. This prevents crashes. Must explicitly allow null if needed.

---

## Functions

Functions are reusable blocks of code that perform tasks.

### Why Use Functions?

- Avoid repeating code
- Organize logically
- Easier to test
- More readable

### Components

- **Name:** What it does
- **Parameters:** Inputs it receives
- **Return type:** What it gives back
- **Body:** The code that runs

### Features

**Default Parameters:** Parameters can have default values

**Named Arguments:** Call using parameter names for clarity

**Single-Expression:** Short functions in one line

---

## Collections

Groups of related items stored together.

### Lists

Ordered collections where items have positions.

**Immutable:** Cannot add/remove (listOf)
**Mutable:** Can modify (mutableListOf)

**Common operations:**
- Add items
- Remove items
- Get by index
- Check if exists
- Get size
- Iterate through

### Sets

Collections of unique items, no duplicates.

**When to use:**
- Need unique values
- Order doesn't matter
- Fast membership testing

### Maps

Key-value pairs, like a dictionary.

**When to use:**
- Associate related data
- Store settings
- Cache data
- Count occurrences

### Collection Operations

**Filter:** Select items matching condition
**Map:** Transform each item
**Sort:** Arrange in order
**Aggregate:** Combine into single result (sum, count, etc.)

---

## Classes and Objects

Classes are blueprints. Objects are instances created from blueprints.

### Analogy

- Class = Cookie cutter
- Object = Cookie
- Same shape, different cookies

### Components

**Properties:** Characteristics/data
- val: Immutable
- var: Mutable

**Methods:** Functions that belong to class
- Define behavior
- Access properties

**Constructor:** Creates objects
- Initializes properties
- Can have parameters

### Data Classes

Special classes for holding data.

**Auto-generates:**
- toString: String representation
- equals: Compare objects
- copy: Create modified copies

**When to use:**
- Simple data containers
- Models
- No complex behavior

### Inheritance

Classes can inherit from other classes.

**Benefits:**
- Code reuse
- Share functionality
- Specialize behavior

**When to use:**
- "Is-a" relationship
- Common functionality
- Specialization needed

---

## Coroutines

Handle asynchronous programming - doing multiple things without blocking.

### Why They Matter

**Problem:**
- Network requests take time
- Database queries take time
- Waiting freezes the app
- Bad user experience

**Solution:**
- Work in background
- App stays responsive
- User can interact
- No freezing

### When to Use

- Network operations (API calls)
- Database operations
- File operations
- Long computations
- Any time-consuming task

### Key Concepts

**Suspend Functions:** Can pause and resume without blocking

**Coroutine Scope:** Defines lifetime, prevents leaks

**Dispatchers:** Determine which thread runs the code
- Main: UI thread
- IO: Background (network/database)
- Default: CPU-intensive work

### Benefits

- Easier to read (looks like regular code)
- Lightweight (thousands can run)
- Built-in cancellation
- Standard error handling

---

## Control Flow

### Conditionals

**if-else:** Execute based on conditions
- Can have multiple branches
- Can return values

**when:** Powerful alternative to switch
- Match multiple conditions
- Match ranges and types
- Can return values
- More flexible

### Loops

**for:** Iterate through collections or ranges

**while:** Repeat while condition is true

**do-while:** Execute at least once, then check condition

### Ranges

Represent sequence of values. Useful for loops.

---

## String Templates

Include variables and expressions in strings.

**Basic:** Use dollar sign before variable name

**Expression:** Use dollar sign and curly braces for expressions

**Benefits:**
- More readable than concatenation
- Less error-prone
- Cleaner code

---

## Extension Functions

Add new functions to existing classes without modifying them.

**Why useful:**
- Add functionality to classes you don't own
- More readable code
- Better organization
- Very common in Kotlin

---

## Lambda Expressions

Anonymous functions that can be passed as arguments.

**Common uses:**
- Collection operations (filter, map)
- Event handlers
- Callbacks
- Asynchronous operations

**Benefits:**
- Concise syntax
- Functional programming
- More expressive code

---

## Null Safety Details

### Nullable Types

Mark with question mark to allow null.

### Safe Handling

**Safe call operator:** Safely access nullable values, returns null if null

**Elvis operator:** Provide default value if null

**Not-null assertion:** Force unwrap (use carefully, can crash)

---

## Best Practices

### Use val by Default

Only use var when you need to change the value.

### Meaningful Names

- Classes: Nouns (Person, Car)
- Functions: Verbs (calculate, display)
- Variables: Descriptive

### Keep Functions Small

Each function should do one thing well.

### Use Data Classes

For simple data containers, use data classes.

### Embrace Null Safety

Use non-nullable types by default.

### Use Collection Functions

filter, map, etc. instead of manual loops.

---

## Practice Tips

**Type Everything:** Don't copy-paste, type it yourself

**Experiment:** Change values, see what happens

**Use Kotlin Playground:** Online tool for quick experiments

**Read Documentation:** Official Kotlin docs are excellent

**Build Small Programs:** Apply what you learn immediately

---

## What's Next?

Now that you understand Kotlin basics, learn about Android:

[ANDROID-BASICS.md](ANDROID-BASICS.md) - Android app structure

Then start the learning plan:

[7-DAY-PLAN.md](7-DAY-PLAN.md) - 7-day structured learning

---

[← Back to Main](README.md)
