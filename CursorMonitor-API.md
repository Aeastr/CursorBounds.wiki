# CursorMonitor API

The `CursorMonitor` class provides continuous monitoring of cursor position with configurable polling and change detection.

## Class Overview

```swift
public class CursorMonitor {
    public init()
}
```

## Configuration Properties

### pollingInterval

How frequently to check cursor position (in seconds).

```swift
public var pollingInterval: TimeInterval = 0.1  // Default: 100ms
```

### changeThreshold

Minimum distance cursor must move to trigger an update (in pixels).

```swift
public var changeThreshold: CGFloat = 2.0  // Default: 2 pixels
```

Note: Type changes will always trigger updates regardless of this threshold.

### correctionMode

Screen correction mode to use for cursor position.

```swift
public var correctionMode: ScreenCorrectionMode = .adjustForYAxis
```

### corner

Which corner of the cursor bounds to use for positioning.

```swift
public var corner: BoundsCorner = .topLeft
```

## Callback Properties

### onPositionChanged

Called when cursor position or type changes.

```swift
public var onPositionChanged: ((CursorPosition) -> Void)?
```

### onError

Called when an error occurs during monitoring.

```swift
public var onError: ((CursorBoundsError) -> Void)?
```

### onMonitoringStarted

Called when monitoring starts.

```swift
public var onMonitoringStarted: (() -> Void)?
```

### onMonitoringStopped

Called when monitoring stops.

```swift
public var onMonitoringStopped: (() -> Void)?
```

## State Properties

### isMonitoring

Whether the monitor is currently active.

```swift
public private(set) var isMonitoring: Bool
```

### currentPosition

The last known cursor position.

```swift
public var currentPosition: CursorPosition?
```

## Control Methods

### startMonitoring()

Starts continuous monitoring of cursor position.

```swift
public func startMonitoring()
```

Monitoring runs on a background queue to avoid blocking the main thread. Callbacks are executed on the main queue.

### stopMonitoring()

Stops cursor monitoring.

```swift
public func stopMonitoring()
```

### checkNow()

Manually triggers a cursor position check.

```swift
@discardableResult
public func checkNow() -> CursorPosition?
```

Returns the current cursor position, if available.

## Convenience Factory Methods

### highResponsiveness()

Creates a monitor with high responsiveness settings.

```swift
static func highResponsiveness() -> CursorMonitor
```

Configuration:
- `pollingInterval`: 0.05 seconds (50ms)
- `changeThreshold`: 1.0 pixel

### balanced()

Creates a monitor with balanced performance settings.

```swift
static func balanced() -> CursorMonitor
```

Configuration:
- `pollingInterval`: 0.1 seconds (100ms)
- `changeThreshold`: 2.0 pixels

### powerEfficient()

Creates a monitor with power-efficient settings.

```swift
static func powerEfficient() -> CursorMonitor
```

Configuration:
- `pollingInterval`: 0.25 seconds (250ms)
- `changeThreshold`: 5.0 pixels

## Usage Examples

### Basic Monitoring

```swift
let monitor = CursorMonitor()

monitor.onPositionChanged = { position in
    print("Cursor moved to: \(position.point)")
    print("Detection method: \(position.type.rawValue)")
}

monitor.onError = { error in
    print("Monitoring error: \(error)")
}

monitor.startMonitoring()

// Later...
monitor.stopMonitoring()
```

### High-Performance Monitoring

```swift
let monitor = CursorMonitor.highResponsiveness()

monitor.onPositionChanged = { position in
    // Update UI with high precision
    updateCursorIndicator(at: position.point)
}

monitor.startMonitoring()
```

### Custom Configuration

```swift
let monitor = CursorMonitor()
monitor.pollingInterval = 0.05  // 50ms for real-time feel
monitor.changeThreshold = 1.0   // 1 pixel sensitivity
monitor.correctionMode = .none  // Raw macOS coordinates

monitor.onPositionChanged = { position in
    // Handle position changes
}

monitor.startMonitoring()
```

### Lifecycle Management

```swift
class MyViewController: NSViewController {
    private let monitor = CursorMonitor()
    
    override func viewDidAppear() {
        super.viewDidAppear()
        
        monitor.onPositionChanged = { [weak self] position in
            self?.handleCursorMove(position)
        }
        
        monitor.startMonitoring()
    }
    
    override func viewDidDisappear() {
        super.viewDidDisappear()
        monitor.stopMonitoring()
    }
    
    deinit {
        monitor.stopMonitoring()
    }
}
```

## Performance Considerations

- **Polling Interval**: Lower values provide more responsive updates but use more CPU
- **Change Threshold**: Higher values reduce callback frequency for small movements
- **Background Queue**: Monitoring runs on a background queue to avoid blocking the main thread
- **Automatic Cleanup**: The monitor automatically stops when deallocated

## Update Triggers

The monitor triggers `onPositionChanged` when:
1. Cursor position changes beyond the `changeThreshold`, OR
2. Cursor type changes (regardless of position)

This ensures you're notified of meaningful changes while filtering out noise from minor movements.
