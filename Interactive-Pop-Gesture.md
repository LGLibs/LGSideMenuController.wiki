Back gesture for UINavigationController has greater priority then swipe gesture for LGSideMenuController.
But if you want different behaviour, you can disable `interactivePopGestureRecognizer`

```swift
navigationController.interactivePopGestureRecognizer.isEnabled = false
```