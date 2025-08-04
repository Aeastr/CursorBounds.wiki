# Browser Detection

CursorBounds can detect when the user is in a browser and extract website information including URLs, domains, and page titles.

## Browser Struct

```swift
public struct Browser: Hashable {
    public let bundleID: String
    public let name: String
    public let isEnabled: Bool
    
    public init(bundleID: String, name: String, isEnabled: Bool = true)
}
```

## Built-in Browsers

CursorBounds includes support for 18 common browsers:

```swift
// Major browsers
.safari       // com.apple.Safari
.chrome       // com.google.Chrome
.firefox      // org.mozilla.firefox
.edge         // com.microsoft.edgemac
.arc          // company.thebrowser.Browser

// Privacy-focused browsers
.brave        // com.brave.Browser
.tor          // com.torproject.tor
.duckduckgo   // com.duckduckgo.macos.browser
.librewolf    // io.gitlab.librewolf-community

// Alternative browsers
.opera        // com.operasoftware.Opera
.vivaldi      // com.vivaldi.Vivaldi
.orion        // com.kagi.kagimacOS
.waterfox     // net.waterfox.waterfox
.chromium     // org.chromium.Chromium
.yandex       // ru.yandex.desktop.yandex-browser
.helium       // net.imput.helium
.dia          // org.gnome.Dia
.zen          // app.zen-browser.zen
```

## Configuration

### Default Configuration

By default, CursorContext detects all known browsers:

```swift
let context = CursorContext() // Uses Browser.default (all browsers)
// or
let context = CursorContext(browsers: Browser.default)
```

### Custom Browser Set

Detect only specific browsers:

```swift
let context = CursorContext(browsers: [.safari, .chrome, .firefox])

// Or modify the shared instance
CursorContext.shared.browsers = [.safari, .chrome]
```

### Adding Custom Browsers

Add browsers not included in the built-in list:

```swift
let customBrowser = Browser(
    bundleID: "com.example.mybrowser", 
    name: "My Browser"
)

// Add to existing set
CursorContext.shared.browsers.insert(customBrowser)

// Or use convenience method
let browsers = Browser.defaultWith(customBrowser)
CursorContext.shared.browsers = browsers
```

### Extending Default Set

Add custom browsers while keeping all defaults:

```swift
// Single browser
let browsers = Browser.defaultWith(customBrowser)

// Multiple browsers
let browsers = Browser.defaultWith([browser1, browser2, browser3])
```

## Browser Control

### Enabling/Disabling Browsers

```swift
// Disable a browser temporarily
let disabledChrome = Browser.chrome.disabled()
CursorContext.shared.browsers.remove(.chrome)
CursorContext.shared.browsers.insert(disabledChrome)

// Enable/disable with methods
let toggledBrowser = Browser.safari.toggled()
let enabledBrowser = Browser.firefox.enabled()
let disabledBrowser = Browser.edge.enabled(false)
```

### Runtime Browser Management

```swift
// Check if a browser is in the set
let hasSafari = CursorContext.shared.browsers.contains(.safari)

// Remove a browser
CursorContext.shared.browsers.remove(.chrome)

// Add a browser back
CursorContext.shared.browsers.insert(.chrome)

// Filter enabled browsers only
let enabledBrowsers = CursorContext.shared.browsers.filter { $0.isEnabled }
```

## URL Extraction

CursorBounds extracts URLs from browsers using accessibility API traversal:

### What Gets Detected

- **Address bar URLs** - Primary method for most browsers
- **Page titles** - From window titles
- **Search fields** - Detects when user is in search boxes
- **Domains** - Extracted from URLs automatically

### Browser-Specific Notes

Different browsers expose URL information differently:

- **Safari**: Address bar accessible via accessibility API
- **Chrome**: URL typically in address bar element
- **Firefox**: Similar to Chrome, address bar detection
- **Arc**: Uses standard accessibility patterns
- **Privacy browsers**: May have limited URL exposure

## Usage Examples

### Basic Browser Detection

```swift
do {
    let windowInfo = try CursorContext.shared.windowInfo()
    
    if case .website(let websiteInfo) = windowInfo.content {
        print("Browser detected!")
        print("URL: \(websiteInfo.url ?? "Not available")")
        print("Domain: \(websiteInfo.domain ?? "Not available")")
        print("Title: \(websiteInfo.pageTitle ?? "Not available")")
        
        if websiteInfo.isSearchField {
            print("User is typing in a search field")
        }
    }
} catch {
    print("Error: \(error)")
}
```

### Specific Browser Configuration

```swift
// Only detect major browsers
CursorContext.shared.browsers = [.safari, .chrome, .firefox, .edge]

// Privacy-focused setup
CursorContext.shared.browsers = [.safari, .brave, .tor, .duckduckgo]

// Development setup with Chromium variants
CursorContext.shared.browsers = [.chrome, .chromium, .brave, .edge]
```

### Custom Browser Integration

```swift
// Add a custom browser
let myBrowser = Browser(
    bundleID: "com.company.browser",
    name: "Company Browser"
)

// Keep all defaults plus custom
CursorContext.shared.browsers = Browser.defaultWith(myBrowser)

// Or create a custom set
let customSet: Set<Browser> = [.safari, .chrome, myBrowser]
let context = CursorContext(browsers: customSet)
```

### Domain Extraction

```swift
if case .website(let websiteInfo) = windowInfo.content {
    // Use provided domain
    let domain = websiteInfo.domain
    
    // Or extract from URL
    let extractedDomain = websiteInfo.extractedDomain
    
    // Prefer extracted domain if available
    let finalDomain = extractedDomain ?? domain ?? "Unknown"
    print("Domain: \(finalDomain)")
}
```

## Troubleshooting

### URL Not Detected

1. **Check browser support**: Ensure the browser is in your detection set
2. **Verify accessibility**: Some browsers may not expose URL via accessibility API, open an issue if you think it should be supported!
3. **Check permissions**: Accessibility permissions are required
4. **Browser state**: URL detection works best when address bar is accessible

### Custom Browser Not Working

1. **Verify bundle ID**: Use Activity Monitor or `lsappinfo` to find correct bundle ID
2. **Check accessibility support**: Not all browsers expose URL information, again open an issue if you think it should be supported!
3. **Test with built-in browsers**: Ensure basic detection works first

### Performance Considerations

- URL extraction involves accessibility hierarchy traversal
- May take a few milliseconds for complex browser UIs
- Consider caching results if calling frequently
- Monitor performance with many custom browsers

## Finding Bundle IDs

To add support for new browsers, you need their bundle identifier:

```bash
# Using lsappinfo (when browser is running)
lsappinfo list | grep -i "browser name"

# Using mdls on application bundle
mdls -name kMDItemCFBundleIdentifier /Applications/Browser.app
```

Or programmatically:

```swift
// Get bundle ID of running application
if let runningApp = NSWorkspace.shared.runningApplications.first(where: { 
    $0.localizedName?.contains("Browser Name") == true 
}) {
    print("Bundle ID: \(runningApp.bundleIdentifier ?? "Unknown")")
}
```
