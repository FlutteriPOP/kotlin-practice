# Setup Guide

Complete guide to installing and configuring your Android development environment.

## What You Need

### System Requirements
- **Windows 10/11, macOS 10.14+, or Linux**
- **8GB RAM minimum** (16GB recommended)
- **10GB free disk space**
- **Internet connection** for downloads

### What You'll Install
- **Android Studio** - The official IDE (includes everything)
- **Android SDK** - Tools and libraries (comes with Android Studio)
- **Emulator or Device** - To run your apps

---

## Step 1: Download Android Studio

1. Visit the official Android Developers website
2. Go to Android Studio download page
3. Click download for your operating system
4. Accept terms and conditions
5. Wait for download (~1GB)

---

## Step 2: Install Android Studio

### On Windows:
1. Run the installer
2. Follow setup wizard
3. Choose "Standard" installation
4. Select installation location
5. Wait for completion

### On macOS:
1. Open the DMG file
2. Drag Android Studio to Applications
3. Launch from Applications
4. Allow in System Preferences if prompted

### On Linux:
1. Extract the archive
2. Navigate to android-studio/bin
3. Run studio.sh
4. Follow setup wizard

---

## Step 3: First Launch Setup

When you first open Android Studio:

1. **Welcome Screen** → Click "Next"

2. **Install Type** → Choose "Standard"

3. **UI Theme** → Pick light or dark (your preference)

4. **Verify Settings** → Review what will download (3-5GB)

5. **Download Components** → Click "Finish"
   - This takes 30-60 minutes
   - Be patient, one-time setup

6. **Completion** → You'll see the welcome screen

---

## Step 4: Set Up Testing Device

Choose one option:

### Option A: Android Emulator (Virtual Device)

**Pros:** Free, test multiple devices, no phone needed
**Cons:** Slower, uses more RAM

**Setup:**
1. From welcome screen → "More Actions" → "Virtual Device Manager"
2. Click "Create Virtual Device"
3. Choose device (Pixel 5 recommended)
4. Click "Next"
5. Select system image (latest recommended)
6. Download if needed (1-2GB)
7. Click "Next" → "Finish"

**Test it:**
1. Click play button next to your device
2. Wait for boot (few minutes first time)
3. Should see Android home screen

### Option B: Real Android Device

**Pros:** Faster, real-world testing
**Cons:** Need physical device and cable

**Setup on Phone:**
1. Open Settings
2. Go to "About phone"
3. Tap "Build number" 7 times
4. Message: "You are now a developer!"
5. Back to Settings → "Developer options"
6. Enable "USB debugging"
7. Connect to computer with USB

**In Android Studio:**
1. Device should appear in device dropdown
2. If not, check USB connection and drivers

---

## Step 5: Create Test Project

Verify everything works:

1. Click "New Project"
2. Select "Empty Activity"
3. Click "Next"
4. Name: "TestApp"
5. Language: **Kotlin**
6. Minimum SDK: **API 24**
7. Click "Finish"
8. Wait for Gradle build (few minutes)
9. Click green play button
10. Select your device
11. Wait for app to launch

**Success:** You see "Hello World!" on screen!

---

## Troubleshooting

### Android Studio Won't Start
- Check RAM and disk space
- Run as administrator (Windows)
- Restart computer

### Emulator Won't Start
- Enable virtualization in BIOS
- Disable Hyper-V (Windows)
- Create new virtual device
- Allocate more RAM

### Device Not Detected
- Try different USB cable
- Re-enable USB debugging
- Install device drivers (Windows)
- Try different USB port

### Gradle Build Fails
- Check internet connection
- Wait and retry
- File → Invalidate Caches → Restart

### Slow Performance
- Close other applications
- Increase RAM in settings
- Use real device instead
- Disable unnecessary plugins

---

## Optimize Performance

### Increase Memory

1. File → Settings (Preferences on Mac)
2. Appearance & Behavior → System Settings → Memory Settings
3. IDE heap: 2048 MB or more
4. Gradle daemon: 2048 MB or more
5. Apply and restart

### Enable Auto-Import

1. Settings → Editor → General → Auto Import
2. Enable "Add unambiguous imports on the fly"
3. Enable "Optimize imports on the fly"

---

## Useful Shortcuts

Learn these early:
- **Search everywhere:** Double Shift
- **Find action:** Cmd/Ctrl + Shift + A
- **Run app:** Shift + F10 (Win/Linux) or Ctrl + R (Mac)
- **Build project:** Cmd/Ctrl + F9
- **Format code:** Cmd/Ctrl + Alt + L

---

## What's Next?

Setup complete! Now learn the basics:
- [KOTLIN-BASICS.md](KOTLIN-BASICS.md) - Programming fundamentals
- [ANDROID-BASICS.md](ANDROID-BASICS.md) - Android app structure
- [7-DAY-PLAN.md](7-DAY-PLAN.md) - Start learning!

---

[← Back to Main](README.md)
