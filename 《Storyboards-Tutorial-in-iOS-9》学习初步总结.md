[Storyboards Tutorial in iOS 9](http://www.raywenderlich.com/113388/storyboards-tutorial-in-ios-9-part-1)
# 入口

----------


### 两个关键概念

----------


 1. storyboard
 2. initial view controller
 
### 如何配置

----------


    
        info.plist文件中有一个配置项：
        Main StoryBoard File base name

　　如下图所示
![](http://cdn3.raywenderlich.com/wp-content/uploads/2015/08/InfoPlist.png)
</br>
　　每一个storyboard都有一个initial view controller
![](http://cdn4.raywenderlich.com/wp-content/uploads/2015/08/InitialViewController.png)

### 初始化

----------
 1. UIApplication会加载Main.storyboard文件
 2. 初始化“initial view controller”
 3. 将view加载入UIWindow
 
# controller container

----------


        UITabBarController is a so-called container view controller because it contains one or more other view controllers. 
        Two other common containers are the Navigation Controller and the Split View Controller (you’ll use the Navigation Controller later).

# Table View Cell的Identifier

recycle时用来指定类型

----------


 
# @IBOutlet

----------


　　建立数据与界面之间的映射关系。以tutorial中的table view cell为例，它包括三个需要展示的元素：玩家名字、游戏名字、评分。玩家名字、游戏名字被wrap在一个stack view中，然后又和评分被wrap在一个stack中。但是，无论它们怎么在界面上被组织架构，数据都是不变的。底层的数据对应的是class PlayerCell。通过storyboard，我们将class PlayerCell中的三个field： 
    
    @IBOutlet weak var gameLabel: UILabel!
    @IBOutlet weak var nameLabel: UILabel!
    @IBOutlet weak var ratingImageView: UIImageView!
与table view cell中的三个元素关联起来（与界面完全**解耦**）。

# Segue

----------
Segue是从一个controller到另外一个controller的跳转。
 1. 被触发：source controller的UI元素
 2. 数据准备。
    
    override func prepareForSegue(segue: UIStoryboardSegue, sender: AnyObject?)
    //在segue发生之前，这个函数被调用。用于准备数据

 3. 跳转到target controller
 4. 同一个controller可能存在到多个其他controller的跳转，因此每一个segue都有一个identifier用以区分不同的跳转。
    
        override func prepareForSegue(segue: UIStoryboardSegue, sender: AnyObject?) {
        if segue.identifier == "SavePlayerDetail" {
            player = Player(name: nameTextField.text, game:game, rating: 1)
            }
        }
        if segue.identifier == "PickGame" {
            if let gamePickerViewController =   segue.destinationViewController as? GamePickerViewController {
                gamePickerViewController.selectedGame = game
            }
        }
        }