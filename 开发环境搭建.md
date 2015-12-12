由于cocos2d-x框架较大，并且可能会遇到框架升级的情况，因此在该github中保存的只是在xcode开发过程中经常需要改动的源代码和资源文件，而不包括cocos2d-x库文件。所以若想搭建完整的cocos2d-x开发环境，需要本地解压库文件来导出工程模板，并从github中导出基本的源代码和资源文件覆盖住本地相关文件即可。

# 下载cocos2d-x
写该wiki时cocos2d-x最新release版本已经到3.9，但是本项目使用的cocos2d-x版本是**3.8.1**，需要先到官网下载http://www.cocos.com/download/cocos2d-x/

# 安装cocos2d-x
解压cocos2d-x后, 打开终端, 进入到对应文件夹。

`cd /Users/XXX/Downloads/cocos2d-x-3.8.1`

执行setup.py 

`./setup.py`

期间会有几次询问,是设置安卓SDK路径的,由于目前我们只是建立基于Xcode的开发环境，因此不需要设置直接Enter跳过即可

` ->Please enter the path of NDK_ROOT (or press Enter to skip):`

` ->Please enter the path of ANDROID_SDK_ROOT (or press Enter to skip):`

` ->Please enter the path of ANT_ROOT (or press Enter to skip):`

setup.py执行完毕后，会显示如下:

`Please execute command: "source /Users/XXX/.bash_profile" to make added system variables take effect`

照着上面显示的内容原封不动输入命令来设置环境变量 

`source /Users/XXX/.bash_profile` 

# 建立项目模板

进入cocos2d-x的/tools/cocos2d-console/bin/目录

`cd /Users/XXX/Downloads/cocos2d-x-3.8.1/tools/cocos2d-console/bin/`

创建模板的命令格式为:`cocos new 工程名 -p 包名 -l 语言 -d 目标文件夹`

比如加入采用c++语言开发我们就采用以下的命令来创建Xcode的cocos2d-x开发模板

`./cocos new MazePalace -p com.mazepalace.game -l cpp -d /Users/XXX/Desktop/MazePalace`

如果没有问题，在桌面上就可以找到MazePalace文件夹，即为我们要开发的工程模板，其中Classes、Resources与cocos2d三个文件夹是cocos2d-x的共用库文件和资源文件，而以proj.开头的则是针对不同开发平台的工程目录。由于我们只是要建立Xcode的模板，只需要保留proj.ios_mac即可，其它的可以删掉。

用xcode打开MazePalace.xcodeproj文件即可。

# Xcode关联github
我知道怎么弄，但是懒得写，有问题你来问我吧，然后心情好了再写。哈哈哈


# 如何添加Lua语法高亮显示

可以使用专门的Lua编辑器 sublime

介绍一种支持Xcode环境Lua高亮的方法，这种方法需要使用Xcode插件
让Xcode支援Lua语法高亮(Syntax Highlighting) 

1. 下载这两个文件(Add-Lua.sh, Lua.xclangspec)，文件地址为 https://github.com/breinhart/Lua-In-Xcode

2. 确认 Xcode 处于关闭状态

3. 进入Lua-In-Xcode-master目录执行命令'sudo ./Add-Lua.sh'，此过程可能需要用户密码

4. 重新打开 Xcode ,并打开你的lua文件 选择功能表上的Editor->Syntax Coloring -> Lua 完成

5. 如果在Syntax Coloring中没有找到Lua，是因为Xcode的插件缓存没有清除掉，请运行以下命令后再重启Xcode重新选择

`rm -f /private/var/folders/*/*/*/com.apple.DeveloperTools/*/Xcode/PlugInCache*.xcplugincache`