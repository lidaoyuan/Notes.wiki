```
/// 缩放大小限制
var totalScale: CGFloat = 1
```
```
 func addGestureRecognizerToView() {
        let pinch = UIPinchGestureRecognizer(target: self, action: #selector(pinchView(_:)))
        pinch.delegate = self
        imageView.addGestureRecognizer(pinch)
        
        let pan = UIPanGestureRecognizer(target: self, action: #selector(panView(_:)))
        pan.delegate = self
        imageView.addGestureRecognizer(pan)
        
        let loadPich = UIPinchGestureRecognizer(target: self, action: #selector(pinchView(_:)))
        loadPich.delegate = self
        loadingLabel.addGestureRecognizer(loadPich)
        
        let loadPan = UIPanGestureRecognizer(target: self, action: #selector(panView(_:)))
        loadPan.delegate = self
        loadingLabel.addGestureRecognizer(loadPan)
    }
    
    @objc func pinchView(_ pinch: UIPinchGestureRecognizer) {
        let view = pinch.view
        let scale = pinch.scale
        if scale < 1 {
            if totalScale <= 1 { return }
        }
        if scale > 1 {
            if totalScale > 5 { return }
        }
        
        if pinch.state == .began || pinch.state == .changed {
            view!.transform = view!.transform.scaledBy(x: pinch.scale, y: pinch.scale)
            pinch.scale = 1
            totalScale *= scale
        }
    }
    
    @objc func panView(_ pan: UIPanGestureRecognizer) {
        let view = pan.view
        if pan.state == .began || pan.state == .changed {
            let translation = pan.translation(in: view?.superview)
            view!.center = CGPoint(x: view!.center.x + translation.x, y: view!.center.y + translation.y)
            pan.setTranslation(.zero, in: view!.superview)
        }
    }
```