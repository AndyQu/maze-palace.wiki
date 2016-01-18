[TOC]

2016.01.09
# cocos studio不是IDE

----------

## 运行cocos项目
cocos studio支持各种模拟器，以下：
 - win32平台
 - win phone
 - 安卓
 - ios
对于每一种模拟器，cocos studio都依赖于其对应的framework及库。例如，要在win32模拟器中运行App，则需要安装VS 2015及其C++ tool。要在安卓模拟器中运行App，则需要安装Android SDK。

## 制作csb界面文件
csb文件是一种描述cocos界面的资源文件。开发者可以在cocos studio中绘制界面，生成csb文件。csb文件类似于微软WPF中的XML界面描述文件，但可能更紧凑。被加载到App中后，实际上就创建了一个Scene Tree。
## 不支持写代码开发
弱、弱、弱