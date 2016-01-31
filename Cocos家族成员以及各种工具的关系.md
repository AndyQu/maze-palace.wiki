慢慢填写

之前理解错误，quick-cocos2d-x(简称quick)与cocos2d-lua(简称原生lua)不是一回事。quick 是 cocos2d-x 针对 Lua 的豪华套装威力加强版。quick有一套自己的API，但是，quick还是支持原生lua的api，就好比C和C++的关系，quick是一个超集http://blog.csdn.net/w337198302/article/details/38435183?utm_source=tuicool&utm_medium=referral 。触控科技收购quick后，quick-cocos2d-x 团队于2014年接手了 cocos2d-x Lua 的开发和维护工作http://www.cocoachina.com/bbs/read.php?tid=272354 。最终quick被cocos2d-x并入主线，成为新的引擎版本：cocos2d-lua(Cocos2d-x之lua核心变成 P3)。

大概的思路应该是过程应该是
    作者：曾嵘
    链接：https://www.zhihu.com/question/29604087/answer/44982462
    来源：知乎

cocos2d-x 2.x 是触控开发的，主要使用 C++，但可以使用 lua 或者 js 绑定来开发。由于触控开发的 lua 绑定不太给力，所以 quick 诞生了，对 cocos2d-x 做了一些修改，增强了 lua 的功能，封装了一些 API ，提供了一个 quick player 方便测试。后来 quick 火了，触控就把 quick 团队收购了。但是触控并不重视 lua，他们有专门的团队做 js 绑定，但 lua 开发好像只有1个人。而且貌似触控并没有让 quick 团队来负责 cocos2d-x 的 lua 开发，所以 cocos2d-x lua 和 quick 还是独立发展的。后来貌似通过努力，cocos2d-x 的 lua 开发终于交给了quick 团队。后来触控似乎要取消 quick，将 quick 的功能集成进入了 cocos2d-x 3.3，quick 不再单独发布。但是貌似后来触控高层又改了主意，quick 还是单独发布了。

cocos2d-js与cocos2d-javascript不是一回事。cocos2d-javascript是新西兰人Ryan Williams移植的基于 HTML5 Canvas的webgame引擎

CocosBuilder是一款原生的支持cocos2d和cocos2d-x的UI编辑器，一开始针只是对cocos2d的简单快速进行精灵，层，场景布局的工具http://blog.sina.com.cn/s/blog_6084f58801013voy.html 。现在触控开发的一款编辑器Cocos Studio的功能要更加全面，CocosBuilder已落后，并且也不会再对它进行更新了。但是在做项目中发现，仍然有不少团队在使用CocosBuilder http://www.colabug.com/thread-1101732-1-1.html