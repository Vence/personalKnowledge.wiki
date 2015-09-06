##问题描述：
利用Github客户端add,Clone仓库时，报如下错误，这时请考虑网络问题
![](http://i.imgur.com/6OEMupk.png)

##解决方案：使用代理IP

找到一下文件：
```
C:\Users\用户名\.gitconfig
```
在最下面添加一句：
```
[http]
    proxy = http://218.193.132.35:808/
```
注意`[http]`要顶格写，这里ip和端口就是代理服务器的ip的端口，可以从网上找到免费的使用。