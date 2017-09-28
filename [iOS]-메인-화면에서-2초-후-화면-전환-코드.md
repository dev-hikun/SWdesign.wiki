``` swift
import UIKit

class ViewController: UIViewController {
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        initialize()
    }
    
    func initialize() {
        showImageView()
        converseDisplay()
    }
    
    func showImageView() {
        let screenSize = UIScreen.main.bounds
        let logoImage = UIImage(named: "logo")
        let logoImageView = UIImageView(image: logoImage)
        
        logoImageView.frame.size = CGSize(width: screenSize.width, height: screenSize.height)
        logoImageView.autoresizingMask = [.flexibleLeftMargin, .flexibleTopMargin, .flexibleRightMargin, .flexibleBottomMargin, .flexibleWidth, .flexibleHeight]
        
        view.addSubview(logoImageView)
        
    }
    
    
    func converseDisplay() {
        Timer.scheduledTimer(timeInterval: 2, target: self, selector: (#selector(MainController.updateTimer)), userInfo: nil, repeats: false)
    }
    
    func updateTimer() {
        let SportsClubHomeController = TabContestInfoController()
        
        SportsClubHomeController.modalTransitionStyle = UIModalTransitionStyle.coverVertical
        
        self.present(SportsClubHomeController, animated: true, completion: nil)
        
    }
    
}
```