Auk uses Auto Layout to position the scroll view content. Here is how to animate the scroll view during orientation change.

### iOS 8+

```Swift
override func viewWillTransitionToSize(size: CGSize,
  withTransitionCoordinator coordinator: UIViewControllerTransitionCoordinator) {

  super.viewWillTransitionToSize(size, withTransitionCoordinator: coordinator)

  let pageIndex = scrollView.auk.currentPageIndex
  let newScrollViewWidth = size.width // Assuming scroll view occupies 100% of the screen width

  coordinator.animateAlongsideTransition({ [weak self] _ in
    self?.scrollView.auk.scrollTo(pageIndex, pageWidth: newScrollViewWidth, animated: false)
  }, completion: nil)
}
```

### iOS 7 and older

```Swift
override func willRotateToInterfaceOrientation(toInterfaceOrientation: UIInterfaceOrientation,
  duration: NSTimeInterval) {

  super.willRotateToInterfaceOrientation(toInterfaceOrientation, duration: duration)

  // Assuming scroll view occupies 100% of the screen width
  var screenWidth = UIScreen.mainScreen().bounds.height
  if UIInterfaceOrientationIsPortrait(toInterfaceOrientation) {
    screenWidth = UIScreen.mainScreen().bounds.width
  }

  let pageIndex = scrollView.auk.currentPageIndex
  scrollView.auk.scrollTo(pageIndex, pageWidth: screenWidth, animated: false)
}
```