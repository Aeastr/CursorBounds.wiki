# CursorBounds API

The `CursorBounds` class provides precise cursor positioning and smart popup placement.

## Class Overview

```swift
public class CursorBounds {
    public init()
    static let shared: CursorBounds
}
```

## Primary Methods

### cursorPosition(correctionMode:corner:)

Gets the current cursor position and bounds information.

```swift
public func cursorPosition(
    correctionMode: ScreenCorrectionMode = .adjustForYAxis,
    corner: BoundsCorner = .topLeft
) throws -> CursorPosition
```

**Parameters:**
- `correctionMode`: Coordinate system handling
  - `.adjustForYAxis` (default): Convert to top-left origin coordinates
  - `.none`: Use raw macOS bottom-left origin coordinates
- `corner`: Which corner of the cursor bounds to use for positioning
  - `.topLeft` (default), `.topRight`, `.bottomLeft`, `.bottomRight`

**Returns:** `CursorPosition` containing point, type, bounds, and screen information

**Throws:** `CursorBoundsError` if cursor position cannot be determined

### cursorPoint(correctionMode:corner:)

Convenience method that returns just the cursor point.

```swift
public func cursorPoint(
    correctionMode: ScreenCorrectionMode = .adjustForYAxis,
    corner: BoundsCorner = .topLeft
) throws -> NSPoint
```

### cursorType()

Convenience method that returns just the detection method used.

```swift
public func cursorType() throws -> CursorType
```

### smartPosition(for:preferredPosition:margin:correctionMode:corner:)

Calculates optimal popup positioning relative to the cursor.

```swift
public func smartPosition(
    for size: CGSize,
    preferredPosition: PopupPosition = .auto,
    margin: CGFloat = 12,
    correctionMode: ScreenCorrectionMode = .adjustForYAxis,
    corner: BoundsCorner = .topLeft
) throws -> NSPoint
```

**Parameters:**
- `size`: Size of the popup to position
- `preferredPosition`: Where to position relative to cursor
  - `.auto` (default): Choose best position based on available space
  - `.below`: Position below cursor
  - `.above`: Position above cursor
- `margin`: Distance between cursor and popup edge (default: 12 points)
- `correctionMode`: Screen coordinate correction mode
- `corner`: Which corner of cursor bounds to use as reference

**Returns:** Calculated origin point for the popup

## Utility Methods

### isAccessibilityEnabled()

Checks if accessibility permissions are granted.

```swift
public static func isAccessibilityEnabled() -> Bool
```

### requestAccessibilityPermissions()

Requests accessibility permissions by opening System Preferences.

```swift
public static func requestAccessibilityPermissions()
```

## Data Structures

### CursorPosition

```swift
public struct CursorPosition {
    public let point: NSPoint        // Screen coordinates of cursor
    public let type: CursorType      // Detection method used
    public let bounds: CGRect        // Bounding rectangle
    public let screen: NSScreen      // Screen containing cursor
    
    public var x: CGFloat { point.x }  // Convenience property
    public var y: CGFloat { point.y }  // Convenience property
}
```

### CursorType

```swift
public enum CursorType: String, CaseIterable {
    case textCaret = "Text Caret"           // Precise text cursor position
    case textField = "Text Field"           // Text field bounding area
    case mouseFallback = "Mouse Fallback"   // Mouse cursor position (fallback)
}
```

### ScreenCorrectionMode

```swift
public enum ScreenCorrectionMode {
    case none           // Raw macOS coordinates (bottom-left origin)
    case adjustForYAxis // Flipped coordinates (top-left origin)
}
```

### BoundsCorner

```swift
public enum BoundsCorner {
    case topLeft, topRight, bottomLeft, bottomRight
}
```

### PopupPosition

```swift
public enum PopupPosition {
    case below  // Position popup below cursor
    case above  // Position popup above cursor
    case auto   // Choose best position based on available space
}
```

## Error Handling

All methods that can fail throw `CursorBoundsError`. See [Error Handling](Error-Handling) for details.

## Usage Examples

### Basic Position Detection

```swift
let cursorBounds = CursorBounds()

do {
    let position = try cursorBounds.cursorPosition()
    print("Cursor at: \(position.point)")
    print("Detection: \(position.type.rawValue)")
    print("Bounds: \(position.bounds)")
} catch {
    print("Error: \(error)")
}
```

### Smart Popup Positioning

```swift
let popupSize = CGSize(width: 300, height: 150)

do {
    let origin = try cursorBounds.smartPosition(
        for: popupSize,
        preferredPosition: .below,
        margin: 8
    )
    
    // Position your popup at origin
    popup.setFrameOrigin(origin)
} catch {
    print("Could not position popup: \(error)")
}
```

### Coordinate System Handling

```swift
// For flipped coordinate systems (iOS-style, most UI frameworks)
let position = try cursorBounds.cursorPosition(
    correctionMode: .adjustForYAxis,
    corner: .topLeft
)

// For raw macOS coordinates
let position = try cursorBounds.cursorPosition(
    correctionMode: .none,
    corner: .bottomLeft
)
```
