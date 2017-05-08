
Create a new file `HelloWorldVC.swift`
```swift
import Komponents

class HelloWorldVC: UIViewController, StatelessComponent {
    
    override func loadView() {
        loadComponent()
    }
    
    func render() -> Node {
        return
            View(style: { $0.backgroundColor = .white }, [
                Label("Hello World", style: { $0.centerInContainer() })
            ])
    }
}
```