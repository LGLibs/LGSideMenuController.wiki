If you have scroll view, or any interactable elements inside sideMenuController, they will work until you swipe outside of `swipeGestureArea` for sideMenuController.
If you need more place to interact with your view then you can decrease `leftViewSwipeGestureRange, rightViewSwipeGestureRange` or disable it.

```swift
sideMenuController.swipeGestureArea = .borders // Default

sideMenuController.leftViewSwipeGestureRange = LGSideMenuSwipeGestureRangeMake(0.0, 22.0)
sideMenuController.rightViewSwipeGestureRange = LGSideMenuSwipeGestureRangeMake(22.0, 0.0)

// OR disable gestures completely

sideMenuController.leftViewSwipeGestureEnabled = false
sideMenuController.rightViewSwipeGestureEnabled = false
```