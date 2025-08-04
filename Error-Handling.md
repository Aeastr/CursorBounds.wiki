# Error Handling

CursorBounds uses Swift's native error handling with the `CursorBoundsError` enum.

## CursorBoundsError

```swift
public enum CursorBoundsError: Error, LocalizedError {
    case accessibilityPermissionDenied
    case noFocusedElement
    case cursorPositionUnavailable
    case screenNotFound
}
```

## Error Types

### accessibilityPermissionDenied

Thrown when accessibility permissions are not granted.

**When it occurs:**
- User has not granted accessibility permissions
- Permissions were revoked after being granted

**How to handle:**
```swift
do {
    let position = try cursorBounds.cursorPosition()
} catch CursorBoundsError.accessibilityPermissionDenied {
    // Check and request permissions
    if !CursorBounds.isAccessibilityEnabled() {
        CursorBounds.requestAccessibilityPermissions()
    }
}
```

### noFocusedElement

Thrown when no UI element is currently focused.

**When it occurs:**
- No application window is focused
- No text field or interactive element is active
- System is in a state where focus cannot be determined

**How to handle:**
```swift
do {
    let position = try cursorBounds.cursorPosition()
} catch CursorBoundsError.noFocusedElement {
    print("No focused element - cursor detection may fall back to mouse position")
    // This is often not a critical error - the system will use mouse fallback
}
```

### cursorPositionUnavailable

Thrown when cursor position cannot be determined through any method.

**When it occurs:**
- Accessibility API fails to provide position data
- All fallback methods (text caret, text field, mouse) fail
- System accessibility services are not responding

**How to handle:**
```swift
do {
    let position = try cursorBounds.cursorPosition()
} catch CursorBoundsError.cursorPositionUnavailable {
    print("Could not determine cursor position")
    // Consider using a default position or disabling cursor-dependent features
}
```

### screenNotFound

Thrown when the cursor position is outside all available screen bounds.

**When it occurs:**
- Cursor coordinates are outside all connected displays
- Screen configuration changed during operation
- Invalid coordinate data from accessibility API

**How to handle:**
```swift
do {
    let position = try cursorBounds.cursorPosition()
} catch CursorBoundsError.screenNotFound {
    print("Cursor is outside screen bounds")
    // Consider using primary screen or refreshing screen configuration
}
```

## Error Recovery Patterns

### Basic Error Handling

```swift
func getCursorPosition() -> CursorPosition? {
    do {
        return try CursorBounds().cursorPosition()
    } catch CursorBoundsError.accessibilityPermissionDenied {
        print("Accessibility permissions required")
        CursorBounds.requestAccessibilityPermissions()
        return nil
    } catch CursorBoundsError.noFocusedElement {
        print("No focused element - using fallback")
        return nil
    } catch CursorBoundsError.cursorPositionUnavailable {
        print("Cursor position unavailable")
        return nil
    } catch CursorBoundsError.screenNotFound {
        print("Cursor outside screen bounds")
        return nil
    } catch {
        print("Unexpected error: \(error)")
        return nil
    }
}
```

### Permission Check Pattern

```swift
func ensureAccessibilityPermissions() -> Bool {
    guard CursorBounds.isAccessibilityEnabled() else {
        print("Requesting accessibility permissions...")
        CursorBounds.requestAccessibilityPermissions()
        return false
    }
    return true
}

func safeGetCursorPosition() -> CursorPosition? {
    guard ensureAccessibilityPermissions() else {
        return nil
    }
    
    do {
        return try CursorBounds().cursorPosition()
    } catch {
        print("Error getting cursor position: \(error.localizedDescription)")
        return nil
    }
}
```

### Monitoring Error Handling

```swift
let monitor = CursorMonitor()

monitor.onError = { error in
    switch error {
    case .accessibilityPermissionDenied:
        print("Lost accessibility permissions - stopping monitor")
        monitor.stopMonitoring()
        
    case .noFocusedElement:
        // This is common and usually not critical
        break
        
    case .cursorPositionUnavailable:
        print("Cursor position unavailable - temporary issue")
        
    case .screenNotFound:
        print("Screen configuration may have changed")
    }
}
```

### Retry Pattern

```swift
func getCursorPositionWithRetry(maxAttempts: Int = 3) -> CursorPosition? {
    for attempt in 1...maxAttempts {
        do {
            return try CursorBounds().cursorPosition()
        } catch CursorBoundsError.accessibilityPermissionDenied {
            // Don't retry permission errors
            print("Accessibility permissions required")
            return nil
        } catch {
            print("Attempt \(attempt) failed: \(error)")
            if attempt < maxAttempts {
                Thread.sleep(forTimeInterval: 0.1) // Brief delay
            }
        }
    }
    return nil
}
```

## Localized Error Messages

All `CursorBoundsError` cases provide localized error descriptions and recovery suggestions:

```swift
do {
    let position = try cursorBounds.cursorPosition()
} catch let error as CursorBoundsError {
    print("Error: \(error.localizedDescription)")
    if let suggestion = error.recoverySuggestion {
        print("Suggestion: \(suggestion)")
    }
}
```

## Best Practices

1. **Always check permissions first** using `CursorBounds.isAccessibilityEnabled()`
2. **Handle permission errors gracefully** by guiding users to grant access
3. **Don't treat `noFocusedElement` as critical** - it's often expected behavior
4. **Use monitoring error callbacks** to handle ongoing issues
5. **Implement retry logic** for transient errors
6. **Provide fallback behavior** when cursor detection fails
