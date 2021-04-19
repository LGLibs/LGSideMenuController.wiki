# With UINavigationController

## As Container for `UINavigationController`

If you want for a side menu be available through the entire app, then the recommended way is to make `UINavigationController` the root view controller for `LGSideMenuController`:

```swift
let navigationController = UINavigationController(rootViewController: UIViewController())
let sideMenuController = LGSideMenuController(rootViewController: navigationController)
```

This way, when you open side view, the whole `UINavigationController`, including its `UINavigationBar` will be hidden.

<img src="https://raw.githubusercontent.com/Friend-LGA/ReadmeFiles/1e4dab4ce36fc3362801a601b33e729a767bad37/LGSideMenuController/Wiki/Usage/AsContainerForUINavigationController.jpg" width="375"/>

## Inside `UINavigationController`

If you want for a side menu be available only on one screen, then it makes sense to push `LGSideMenuController` as one of `UINavigationController`'s child view controllers:

```swift
let sideMenuController = LGSideMenuController(rootViewController: UIViewController())
let navigationController = UINavigationController(rootViewController: sideMenuController)
```

This way, when you open side view, only root view of `UINavigationController` will be changed, which means `UINavigationBar` will stay on the same place.

<img src="https://raw.githubusercontent.com/Friend-LGA/ReadmeFiles/1e4dab4ce36fc3362801a601b33e729a767bad37/LGSideMenuController/Wiki/Usage/InsideUINavigationController.jpg" width="375"/>

# With `UITabBarController`

Logic is the same as with `UINavigationController`.

## As Container for `UITabBarController`

If you want for a side menu be available through the entire app, then the recommended way is to make `UITabBarController` the root view controller for `LGSideMenuController`:

```swift
let tabBarController = UITabBarController()
tabBarController.setViewControllers([UIViewController(), UIViewController()], animated: false])
let sideMenuController = LGSideMenuController(rootViewController: tabBarController)
```

This way, when you open side view, the whole `UITabBarController`, including its `UITabBar` will be hidden. And for each tab side view will be the same view.

<img src="https://raw.githubusercontent.com/Friend-LGA/ReadmeFiles/1e4dab4ce36fc3362801a601b33e729a767bad37/LGSideMenuController/Wiki/Usage/AsContainerForUITabBarController.jpg" width="375"/>

## Inside `UITabBarController`

If you want for a side menu be available only on one tab, or you want to have different side views for each tab, then it makes sense to set `LGSideMenuController` as one of `UITabBarController`'s child view controllers:

```swift
let sideMenuController1 = LGSideMenuController(rootViewController: UIViewController())
let sideMenuController2 = LGSideMenuController(rootViewController: UIViewController())
let tabBarController = UITabBarController()
tabBarController.setViewControllers([sideMenuController1, sideMenuController2], animated: false])
```

This way, when you open side view, only opened tab of `UITabBarController` will be changed, which means `UITabBar` will stay on the same place. And for each tab side view will be a different view.

<img src="https://raw.githubusercontent.com/Friend-LGA/ReadmeFiles/1e4dab4ce36fc3362801a601b33e729a767bad37/LGSideMenuController/Wiki/Usage/InsideUITabBarController.jpg" width="375"/>