```
let specialString = ["■タスクを追加しました。", "■タスクを更新しました。"]
    lazy var specialRange = [NSRange]()
```
```
@objc func taskTap(_ tapGesture: UITapGestureRecognizer) {
        guard let attributedText = detailLabel.attributedText else { return }
        
        let position = tapGesture.location(in: detailLabel)
        let framesetter = CTFramesetterCreateWithAttributedString(attributedText)
        let path = UIBezierPath(rect: CGRect(x: detailLabel.frame.origin.x, y: detailLabel.frame.origin.y, width: detailLabel.frame.width, height: detailLabel.frame.height))
        let ctFrame = CTFramesetterCreateFrame(framesetter, CFRange(location: 0, length: 0), path.cgPath, nil)
        let lines = CTFrameGetLines(ctFrame)
        let lineCount = CFArrayGetCount(lines)
    
        for str in specialString {
            let range = (attributedText.string as NSString).range(of: str)
            specialRange.append(range)
            
        }
        
        let height = detailLabel.frame.height
        let lineHeight = height / CGFloat(lineCount)
        let lineIndex = Int(position.y / lineHeight)
        let clickPoint = CGPoint(x: position.x, y: lineHeight - position.y)
        if lineIndex < lineCount {
            let clickLine = unsafeBitCast(CFArrayGetValueAtIndex(lines, lineIndex), to: CTLine.self)
            let startIndex = CTLineGetStringIndexForPosition(clickLine, clickPoint)
            for range in specialRange {
                if startIndex >= range.location && startIndex <= range.location + range.length {
                    let string = attributedText.string
                    let str = (string as NSString).substring(with: range)
                    print(str)

                }

            }

        }
    }
```