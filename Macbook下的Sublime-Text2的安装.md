目前MacOS系统中最好的Lua编辑软件还是Sublime Text
下面介绍Sublime的安装过程

## 下载并安装安装Sublime
这里用的是Sublime Text 2.02，下载页面地址为http://www.sublimetext.com/2， 为方便起见，我直接把链接给出来
 * [OS X](https://download.sublimetext.com/Sublime%20Text%202.0.2.dmg)(OS X 10.6 or later is required)
 * [Windows](https://download.sublimetext.com/Sublime%20Text%202.0.2%20Setup.exe) - also available as a [portable version](https://download.sublimetext.com/Sublime%20Text%202.0.2.zip)
 * [Windows 64 bit](https://download.sublimetext.com/Sublime%20Text%202.0.2%20x64%20Setup.exe) - also available as a [portable version](https://download.sublimetext.com/Sublime%20Text%202.0.2%20x64.zip)
 * [Linux 32 bit](https://download.sublimetext.com/Sublime%20Text%202.0.2.tar.bz2)
 * [Linux 64 bit](https://download.sublimetext.com/Sublime%20Text%202.0.2%20x64.tar.bz2)
 然后解压安装，跟其他程序一样。Sublime是收费软件，需要在注册，在初级阶段，我们可以先破解，之后有钱了再买正版。下面给出了一个序列号
    
 `----- BEGIN LICENSE -----`    
 `Andrew Weber`   
 `Single User License`  
 `EA7E-855605`  
 `813A03DD 5E4AD9E6 6C0EEB94 BC99798F`  
 `942194A6 02396E98 E62C9979 4BB979FE`  
 `91424C9D A45400BF F6747D88 2FB88078`  
 `90F5CC94 1CDC92DC 8457107A F151657B`  
 `1D22E383 A997F016 42397640 33F41CFC`  
 `E1D0AE85 A0BBD039 0E9C8D55 E1B89D5D`  
 `5CDB7036 E56DE1C0 EFCC0840 650CD3A6`  
 `B98FC99C 8FAC73EE D2B95564 DF450523`      
 `------ END LICENSE ------` 

打开Sublime的 Help－>Register License,添上以上内容即可

## 配置Sublime的Lua开发环境

首先需要现在并安装Lua,如果没有安装Lua，那么之后的Sublime将会build失败
### 安装Lua
1. Lua最新版为5.3.2,[下载地址](http://www.lua.org/ftp/)，解压     
2. 运行终端，cd  进入该文件夹src目录下，输入make macosx，然后回车
3. 返回上一级目录，在终端输入make test，然后回车。
   正常情况下会出现出现 
    
    scr/lua -v    
    Lua 5.3.2  Copyright (C) 1994-2015 Lua.org, PUC-Rio
4. 输入命令: sudo make install，按要求输入密码，开始安装
5. 安装完成后输入 lua -v检测是否安装成功，如果安装成功则会出现
    
    Lua 5.3.2  Copyright (C) 1994-2015 Lua.org, PUC-Rio 

###配置Sublime Text2的Lua环境

在Sublime Text2菜单栏中选择Tool->Build System -> New Build System
 
在新建的脚本文件中输入以下代码:

 {  
     "cmd": ["/usr/local/bin/lua", "$file"],     
     "file_regex": "^(...*?):([0-9]*):?([0-9]*)",     
     "selector": "source.lua"  
 } 

然后快捷键ctrl + s将文件保存为lua.sublime-build,保存到默认位置即可。
    重启Sublime，这个时候Tool->Build System多了一个lua选项，勾选lua为默认选项即可，此时配置成功。

## 测试

  ctrl + n新建一个lua文件，输入 

  `print("hello world")`
   
注意要保存成.lua文件才可。
  然后ctrl + b运行，这个时候我们就能在控制台看到输出"hello world"，测试成功。 
