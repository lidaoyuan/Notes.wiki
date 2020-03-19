解决方法
```
UIView.performWithoutAnimation {
   collectionView.reloadItems(at: [indexPath])
}
```