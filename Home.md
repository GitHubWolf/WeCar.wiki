Welcome to the WeCar wiki!

![https://github.com/GitHubWolf/FileExpert/raw/master/pictures/wolf.jpeg](https://github.com/GitHubWolf/FileExpert/raw/master/pictures/wolf.jpeg)

以前的一个同事说帮忙内推一个职位，跟微信小程序相关，不知道有没有下文，算了，也花点时间在微信小程序上。

其实以前微信小程序推出的时候我并不太看好，感觉这个东西比较简单，入门门槛也比较低，做不了太复杂的软件，用户黏性不高。但是，从另外一个角度，这可能也是微信小程序最大的优势。借助于微信这个平台，不需要重度的开发，微信小程序就可以直接跨平台，再配合微信的支付功能，可以形成一个很好的生态，可以看得到越来越多的商家正在使用微信小程序来提供服务给消费者，方便快捷。

腾讯已经提供了挺好的官方开发工具和文档：https://developers.weixin.qq.com/miniprogram/dev/

开发工具只有windows和mac版本，竟然没有linux版本，不合理啊，很多开发人员平时的操作系统都是以linux为主。

用微信web开发者工具新建一个工程，分析一下里面的组成，所用到的编程技术基本上就是：CSS,JavaScript,HTML和JSON。当然，不是直接用这些技术，腾讯对这些技术进行了封装和扩展，形成了WXML（类似于HTML/XML）和WXSS（类似于CSS），再把微信的一些功能封装成JavaScipt的API，底层利用android/ios平台来处理JavaScript和渲染，形成了一个平台，高呀...

微信小程序开发工具提供了一个模拟器，能够即时看到小程序运行在设备上情况，也提供了挺好的调试功能，挺不错。

写了一个小程序的框架，不过没有架设服务器，数据都是本地的，没有什么业务逻辑，主要的时间都是耗在找图片、图片处理和CSS调整上面了。代码在: https://github.com/GitHubWolf
![https://github.com/GitHubWolf/WeCar/blob/master/wecar.png](https://github.com/GitHubWolf/WeCar/blob/master/wecar.png)

关注公众号：
![https://github.com/GitHubWolf/FileExpert/raw/master/pictures/wolf.jpeg](https://github.com/GitHubWolf/FileExpert/raw/master/pictures/wolf.jpeg)