```
protocol NibLoadProtocol {
    
}

extension NibLoadProtocol where Self: UIView {
    static func loadNib(_ nibName :String? = nil) -> Self {
        return Bundle.main.loadNibNamed(nibName ?? "\(self)", owner: nil, options: nil)?.first as! Self
    }
}


class OurCustomView: UIView, NibloadProtocol

let v = OurCustomView.loadNib()
````