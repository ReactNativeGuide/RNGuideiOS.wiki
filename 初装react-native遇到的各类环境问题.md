####问题一：node及npm版本问题

建议同学们把node版本安装/升级到4.0以上的版本，npm至少要3.3以上的版本，如果你都安装目前最高的版本，应该是没有问题的；

1、如何安装呢？  
答：可以通过homebrew，下载最新版的node；
```
ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/homebrew/go/install)"
```
 
2、我之前装过homebrew，为啥我uninstall卸载了旧版本(如v0.10.1)，重新下载还是这个版本 +_-!!？  
答：homebrew有包缓存机制，执行 
```
$ brew update # 更新 Homebrew 的信息 
$ brew outdated # 看一下哪些软件可以升级 
$ brew upgrade <xxx> # 如果不是所有的都要升级，那就这样升级指定的 
$ brew cleanup # 如果都要升级，直接升级完然后清理干净
```
或者
```
$ brew cleanup # 清理缓存包
$ brew install node #下载node
```

3、node版本控制？  
答：可以通过nvm或者n来管理、更换node版本哦！我用的是n，所以以n为例：
```
$ sudo npm install -g n #安装n
$ n 5.3.0 #指定安装5.3.0的node版本
$ n latest #安装最新版本
$ n stable #安装最新稳定版本
```

4、npm的版本呢？  
答：至少v3.3版本，我用的是v3.6.0，据说低版本下载的依赖文件有问题哦~不要以身试险。  
```
$ npm -v #查看当前版本
$ sudo npm -g install npm #升级npm，还可以$ sudo npm -g install npm@3.6.0指定版本更新
```
