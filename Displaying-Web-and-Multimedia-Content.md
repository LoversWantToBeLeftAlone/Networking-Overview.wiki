
OS X和IOS提供了各式各样的用来显示网页内容和流式多媒体（streaming multimeida)内容的API。如果这些为多媒体和网页量身定做的高级API能满足你的需求，你就应该尽可能的使用这些API而不是直接去使用网络API。这个章节会对这些API做出简单的介绍。

在默认APP中打开网页内容或者流式多媒体(Streaming Media)

怎么在用户默认浏览器或者多媒体浏览器中打开一个网页或者流式URL呢？下面给出了办法：

1)在IOS中，使用UIApplication类中的openURL:方法；

这里有一个样例：Launching the APP Store from an IOS application.

2)在OS X中，使用服务发布API(Lacunch Servie)中的LSOpenFromURLSpec函数或者LSOpenCFURLRef函数。

详情请看：Launch Services Programming Guide->Launch Services Tasks。

在你的APP中显示网页内容

OSX和IOS提供了一个简单的用WebKit引擎来下载和显示一个网页的方式，这个引擎和用在Safari上的渲染引擎是一样的。

在OS X中，你可以使用WebView类来下载网页内容。你可以通过调用这个类给你APP上的bin文件夹增加一个网页视图，当然，你也可以通过编程构造一个WebView对象和调用initWithFrame:frameName:groupName:方法的方式。最后在网页视图的主框架(主框架可以用mainFrame方法获得)中通过调用loadRequest:方法来下载网页内容。

在IOS中，你可以使用UIWebView类中的loadRequest:方法下载网页内容。你可以通过调用这个方法的方式为你的APP的nib文件夹增加一个网页视图。当然，你也可以通过编程构造一个UIWebView对象，然后使用initWithFrame:方法初始这个对象这样的方式来实现。

注意：在下载数据的时候，IOS的网页视图不提供底层连接的访问，这就是意味着一个不能被自动处理的连接失败了。

想要了解更多的信息的话，看WebKit Objective-C Programming Guide(OS X)中的Simple Browsing和UIWebView Class Reference(IOS).

在你的APP中显示流式多媒体内容

	在IOS中有很多框架用来显示流式多媒体内容：

1)在OS X中，使用QTKit框架来支持基本的播放。如果你想要有更复杂的功能的话，可以使用AV基础框架(AV Foundation framework)。

2)在IOS中，使用多媒体播放框架(Media Player Framework)来支持基本的播放。如果你想要更复杂的功能，你也可以使用AV基础框架。

如果想了解更多的信息，阅读Getting Started with Audio &Video,Mulitimedia Programming Guide(IOS),QTKit Application Programming Guide(OSX)，还有AVFoundation Programminng Guide。