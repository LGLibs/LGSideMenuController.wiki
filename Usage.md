# With UINavigationController

## As Container for `UINavigationController`

If you want for a side menu be available through the entire app, then the recommended way is to make `UINavigationController` the root view controller for `LGSideMenuController`:

```swift
let viewController = UIViewController()
let navigationController = UINavigationController(rootViewController: viewController)
let sideMenuController = LGSideMenuController(rootViewController: navigationController)
```

This way, when you open side view, the whole `UINavigationController`, including its `UINavigationBar` will be hided.

<img src="https://raw.githubusercontent.com/Friend-LGA/ReadmeFiles/1e4dab4ce36fc3362801a601b33e729a767bad37/LGSideMenuController/Wiki/Usage/AsContainerForUINavigationController.jpg" width="375"/>

## Inside `UINavigationController`

If you want for a side menu be available only on one screen, then it makes sense to push `LGSideMenuController` as one of `UINavigationController`'s child view controllers:

```swift
let viewController = UIViewController()
let sideMenuController = LGSideMenuController(rootViewController: viewController)
let navigationController = UINavigationController(rootViewController: sideMenuController)
```

<img src="https://raw.githubusercontent.com/Friend-LGA/ReadmeFiles/1e4dab4ce36fc3362801a601b33e729a767bad37/LGSideMenuController/Wiki/Usage/InsideUINavigationController.jpg" width="375"/>