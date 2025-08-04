# Quick Start Guide

## Installation

You can add CursorBounds to your project using the Swift Package Manager:

**Option 1: Add via Xcode UI**

1. In Xcode, open your project.
2. Go to **File > Add Packages...**
3. Enter the URL:  
   ```
   https://github.com/Aeastr/CursorBounds.git
   ```
4. Select the version you want and click **Add Package**.

**Option 2: Add via Package.swift**

Add the following to your dependencies array:
```swift
.package(url: "https://github.com/Aeastr/CursorBounds.git", from: "1.0.0")
```
And add `"CursorBounds"` to your target dependencies.
```swift
.target(
    name: "YourTarget",
    dependencies: [
        "CursorBounds"
    ]
)
```

## Basic Usage

### 1. Get Cursor Position

```swift
import CursorBounds

let cursorBounds = CursorBounds()

do {
    let position = try cursorBounds.cursorPosition()
    print("Cursor is at: \(position.point)")
    print("Detection method: \(position.type)")
} catch {
    print("Failed to get cursor position: \(error)")
}
```

### 2. Get App Context

```swift
import CursorBounds

do {
    let windowInfo = try CursorContext.shared.windowInfo()
    print("Current app: \(windowInfo.appName ?? "Unknown")")
    print("Bundle ID: \(windowInfo.bundleIdentifier ?? "Unknown")")
    
    // Check if it's a browser with website info
    if case .website(let websiteInfo) = windowInfo.content {
        print("URL: \(websiteInfo.url ?? "No URL")")
        print("Domain: \(websiteInfo.domain ?? "No domain")")
    }
} catch {
    print("Failed to get window info: \(error)")
}
```

### 3. Smart Popup Positioning

```swift
import CursorBounds

let cursorBounds = CursorBounds()
let popupSize = CGSize(width: 200, height: 100)

do {
    let origin = try cursorBounds.smartPosition(
        for: popupSize,
        preferredPosition: .auto,
        margin: 12
    )
    
    // Use origin to position your popup
    print("Position popup at: \(origin)")
} catch {
    print("Failed to calculate position: \(error)")
}
```

### 4. Monitor Cursor Changes

```swift
import CursorBounds

let monitor = CursorMonitor()
monitor.pollingInterval = 0.1  // Check every 100ms
monitor.changeThreshold = 2.0  // 2 pixel minimum change

monitor.onPositionChanged = { position in
    print("Cursor moved to: \(position.point)")
}

monitor.onError = { error in
    print("Monitor error: \(error)")
}

monitor.startMonitoring()
// Call monitor.stopMonitoring() when done
```

## Requirements

### Accessibility Permissions

Accessibility permissions are required:

```swift
// Check if permissions are granted
if CursorBounds.isAccessibilityEnabled() {
    // Ready to use CursorBounds
} else {
    // Request permissions
    CursorBounds.requestAccessibilityPermissions()
}
```

### App Sandbox

- **✅ For your own app:** Sandbox can remain enabled
- **❌ For external apps:** Sandbox must be disabled

## Next Steps

- **[CursorBounds API](CursorBounds-API)** - Complete positioning API
- **[CursorContext API](CursorContext-API)** - App and browser context
- **[Browser Detection](Browser-Detection)** - Configure browser recognition
- **[Common Use Cases](Common-Use-Cases)** - Real-world examples
