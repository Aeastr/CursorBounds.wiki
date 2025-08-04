# CursorContext API

The `CursorContext` class provides contextual information about the focused application and browser content.

## Class Overview

```swift
public class CursorContext {
    public static let shared: CursorContext
    public var browsers: Set<Browser>
    
    public init(browsers: Set<Browser> = Browser.default)
}
```

## Properties

### browsers

Set of browsers to detect when gathering context information.

```swift
public var browsers: Set<Browser>
```

Default includes all known browsers. Can be customized to detect only specific browsers or add custom browsers.

## Methods

### windowInfo()

Gets comprehensive window and context information for the currently focused application.

```swift
public func windowInfo() throws -> WindowInfo
```

**Returns:** `WindowInfo` containing app details and content context

**Throws:** `CursorBoundsError` if window information cannot be determined

### contentContext()

Gets just the content context for the currently focused application.

```swift
public func contentContext() throws -> ContentContext?
```

**Returns:** `ContentContext` if available (e.g., website info for browsers), or `nil`

**Throws:** `CursorBoundsError` if window information cannot be determined

## Data Structures

### WindowInfo

Contains comprehensive information about the focused window and application.

```swift
public struct WindowInfo {
    public let appName: String?           // Application name
    public let bundleIdentifier: String?  // Bundle ID (e.g., "com.apple.Safari")
    public let processID: pid_t?          // Process ID
    public let windowTitle: String?       // Window title
    public let elementRole: String?       // UI element role (e.g., "AXTextField")
    public let content: ContentContext?   // Specific context (e.g., website info)
}
```

### ContentContext

Represents different types of window contexts.

```swift
public enum ContentContext {
    case website(WebsiteInfo)  // Browser with website information
}
```

### WebsiteInfo

Contains website-specific information extracted from browsers.

```swift
public struct WebsiteInfo {
    public let url: String?           // Current URL
    public let pageTitle: String?     // Page title (from window title)
    public let domain: String?        // Extracted domain
    public let isSearchField: Bool    // Whether focused element is a search field
    
    // Computed property
    public var extractedDomain: String? // Domain extracted from URL
}
```

## Usage Examples

### Basic Window Information

```swift
do {
    let windowInfo = try CursorContext.shared.windowInfo()
    
    print("App: \(windowInfo.appName ?? "Unknown")")
    print("Bundle ID: \(windowInfo.bundleIdentifier ?? "Unknown")")
    print("Window: \(windowInfo.windowTitle ?? "No title")")
    print("Element: \(windowInfo.elementRole ?? "Unknown")")
    
} catch {
    print("Error getting window info: \(error)")
}
```

### Browser Context Detection

```swift
do {
    let windowInfo = try CursorContext.shared.windowInfo()
    
    if case .website(let websiteInfo) = windowInfo.content {
        print("Current URL: \(websiteInfo.url ?? "No URL")")
        print("Domain: \(websiteInfo.domain ?? "No domain")")
        print("Page title: \(websiteInfo.pageTitle ?? "No title")")
        
        if websiteInfo.isSearchField {
            print("User is in a search field")
        }
    } else {
        print("Not in a browser or no website context available")
    }
    
} catch {
    print("Error: \(error)")
}
```

### Custom Browser Configuration

```swift
// Create context with only specific browsers
let context = CursorContext(browsers: [.safari, .chrome, .firefox])

// Or modify the shared instance
CursorContext.shared.browsers = [.safari, .chrome]
```

For complete browser configuration options, see [Browser Detection](Browser-Detection).

### Content-Only Detection

```swift
do {
    if let content = try CursorContext.shared.contentContext() {
        switch content {
        case .website(let websiteInfo):
            print("Website: \(websiteInfo.url ?? "Unknown URL")")
        }
    } else {
        print("No specific content context available")
    }
} catch {
    print("Error: \(error)")
}
```

### Process ID Usage

```swift
do {
    let windowInfo = try CursorContext.shared.windowInfo()
    
    if let pid = windowInfo.processID {
        print("App process ID: \(pid)")
        
        // Can be used with NSRunningApplication
        if let runningApp = NSRunningApplication(processIdentifier: pid) {
            print("App icon: \(runningApp.icon)")
            print("Launch date: \(runningApp.launchDate)")
        }
    }
} catch {
    print("Error: \(error)")
}
```



## Error Handling

All methods throw `CursorBoundsError`. Common errors:
- `accessibilityPermissionDenied`: Accessibility permissions not granted
- `noFocusedElement`: No application or window is currently focused

See [Error Handling](Error-Handling) for comprehensive error management patterns.

## Performance Notes

- Window information gathering is lightweight and suitable for real-time use
- Browser URL extraction uses accessibility hierarchy traversal (may take a few milliseconds)
- Results are not cached - call when needed or implement your own caching if required, open to feedback
