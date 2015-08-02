
Github is so slowly.

这段时间访问 [github](https://github.com/) 都非常慢，google了一下发现是github某个CDN被伟大的墙屏蔽所致。

出问题的应该是这个CDN: github.global.ssl.fastly.net，有图为证:

![](http://i1.tietuku.com/73112ce41047e8d0.png)

解决方法就是使用万能的host文件，将这个域名映射到它所在的ip。

- 访问 [IPAddress.com](http://ipaddress.com/) 使用 IP Lookup 工具获得这个域名的ip地址（注意，该网站可能需要梯子）；
- 也可以直接点击 [这个地址](http://github.global.ssl.fastly.net.ipaddress.com/#ipinfo) 查看，结果如下:

![](http://i1.tietuku.com/199df25f7f3de643.png)

- 撰写本文时，该ip地址如：185.31.17.185 ；
- 修改host文件
 - hosts文件路径的是```C:\Windows\System32\drivers\etc\hosts```
 - 在最后加一句：
  ```185.31.17.185 github.global.ssl.fastly.net```
- 保存后再打开就OK了。

然后就会发现github基本是秒开了，而且加载都正常。同理可应用在stackoverflow/wikipedia等等。

注意：IP地址可能不一样，需要根据前两步去查找IP，并替换掉。