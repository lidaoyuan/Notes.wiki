```
func taskStatusAttributedString(attributeStr: NSMutableAttributedString, status: String) -> NSMutableAttributedString {
        let str = attributeStr.string
        if let range = str.range(of: status) {
            attributeStr.addAttributes([NSAttributedString.Key.foregroundColor: UIColor.red, NSAttributedString.Key.underlineStyle:NSUnderlineStyle.single.rawValue
                ], range: NSRange(range, in: str))
        }
        return attributeStr
    }
```
```
attributeStr = taskStatusAttributedString(attributeStr: attributeStr, status: "■タスクを完了しました。")
```