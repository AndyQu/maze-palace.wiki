慢慢填写

之前理解错误，quick-cocos2d-x(简称quick)与cocos2d-lua(简称原生lua)不是一回事。quick 是 cocos2d-x 针对 Lua 的豪华套装威力加强版。quick有一套自己的API，但是，quick还是支持原生lua的api，就好比C和C++的关系，quick是一个超集http://blog.csdn.net/w337198302/article/details/38435183?utm_source=tuicool&utm_medium=referral 。触控科技收购quick后，quick-cocos2d-x 团队于2014年接手了 cocos2d-x Lua 的开发和维护工作http://www.cocoachina.com/bbs/read.php?tid=272354 。最终quick被cocos2d-x并入主线，成为新的引擎版本：cocos2d-lua(Cocos2d-x之lua核心变成 P3)。

cocos2d-js与cocos2d-javascript不是一回事。cocos2d-javascript是新西兰人Ryan Williams移植的基于 HTML5 Canvas的webgame引擎

CocosBuilder是一款原生的支持cocos2d和cocos2d-x的UI编辑器，一开始针只是对cocos2d的简单快速进行精灵，层，场景布局的工具http://blog.sina.com.cn/s/blog_6084f58801013voy.html 。现在触控开发的一款编辑器Cocos Studio的功能要更加全面，CocosBuilder已落后，并且也不会再对它进行更新了。但是在做项目中发现，仍然有不少团队在使用CocosBuilder http://www.colabug.com/thread-1101732-1-1.html