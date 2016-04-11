
在你选择网路API时，你需要先了解一点OSX和IOS提供的有关网络API族。

OS X和IOS主要提供了三种用户空间的网络API层，前两个（Foundation和CFNeywork）是OS X和IOS专门的框架，最后一个是POSIX，POSIX和任何其他的UNIX和LINUX为基础的操作系统无异。

每一层中，都有函数和类来支持大多数的网络任务，比如连接到远程主机（协议流），下载URLS的数据，还有找出你本地网络中的数据。三层法则在表2-1中进行额展示。

表2-1：OS X和IOS网络API层和API族


你只需要使用最基本的类就可以完成大多数的客户端网络任务。如果你在写服务端代码或者你有特殊要求，你可能会需要等低级的框架。然而，在能满足你的需求的前提下，尽量使用最高水平的API，这是一个常识，或者一个定则。

常见几种网络任务

在你决定要使用哪一个API前，请先确定你的软件需要完成哪些网络任务。

支持端对端联网游戏。在IOS中，Game Kit框架提供了联网交流，不论是在全球内还是只是在一个局域网中。你可以在你的软件中使用Game Kit来完成下面的任务：

为多人对战游戏提供网络交流；
提供语音交流；
任何一个不包括上述功能的点对点交流，都应该使用低级的网络API来实现，这些API会在这章接下来的内容中给出说明。
如果你想了解更多有关Game Kit，请仔细阅读Game Center Programming Guide.

为其他的APP提供点对点网络支持。在IOS中，Multiper Connectivity framework提供了基础设施WIFI，点对点WIFI，还有蓝牙的点对点交流。如果你想要了解跟多内容，请阅读Discovering and Advertising Network Services。

连接到网页服务器。接受或者发送一个数据小的消息，我们首选那些诸如HTTP和HTTPS的标准协议。通过使用这些协议，你可以减少服务器和客户端需要做的工作。使用HTTP还可以使你在尝试连接到一个安全网络时候更轻松-——你只需要在你的服务器上添加一个证书然后发送一个字母到你一个URL中。
如果你想要了解更多关于HTTP/HTTPS的API，阅读Making HTTP and HTTPS Requests

如果你想要了解更多关于怎么在你的APP中显示一个网页，请阅读：Displaying Web and Multimedia Content.

连接到FTP服务器。除非你要使你的服务器可以兼容HTTP和FTP，FTP一般是不鼓励你使用的。FTP是比较旧的协议，而且没有百分百的安全保障。
把这个牢记在心，如果你需要从FTP中下载一个文件，你最好使用NSURLConnecionAPI并且通过一个合适的URL。这个API在Making HTTP and HTTPS Request里给出了描述。你也可以用如下的形式：ftp://URLS。

对于更复杂的请求，CFNetwork框架给出了一个叫CFFTPStream的API来实现与FTP服务器的通信。CFNetwork同样提供了一个叫CFURLAccess的API用来删除FTP服务器上的文件，这些API的详细解释不在本章范围内，如果你感兴趣，请阅读CFNetwork Programming Guide.
搜索并且提示网络服务。OS X和IOS提供了DNS服务搜索支持，这使你可以描述你软件提供何种服务，并且发现其他用户设备上的服务。你可以通过这个技术来与你的在其他用户设备上的软件进行交流，举个例子，OS X使用DNS服务搜索使用户发现附近的打印机，附近电脑上的ITunes播放的音乐等等。
如果想要了解怎么在你的局域网中或者远程服务器中使用DNS服务搜索来搜索服务，阅读Discovering and Advertising Network Services.

处理DNS主机名。OSX和IOS提供了叫做分解器API的核心基础层和POSIX层来获取一台主机的IP地址。如果你想要了解更多这些API，请阅读：Designing for real-World Networks.然而，如果你因为想要连接到主机而正在解析主机，讲道理的话你应该使用名字连接。想知道为什么的话，你可以阅读在Avoiding Common Networking Mistakes中的一篇文章：Avoid Resolving DNS Names Before Connecting to a Host。

使用套接字或者套接字流。如果你需要通过以某些高级API不支持的方式发送网络请求，你可以使用套接字或者套接字流。套接字在POSIX层和核心基础层都有，但是套接字流只存在于核心基础层。想要了解更多信息的话，请阅读：Using Sockets and Socket Streams.

安全交流。OS X和IOS支持TLS协议和SSL协议，SSL协议一般用来通信加密和服务器可信度决策，其中TLS是从SSL发展而来的。想要了解更多内容，请阅读：Using Networking Securely.

下一步

一旦你已经决定了你要做什么，你就可以很轻易在OS X和IOS中完成很多的网络任务，你甚至可以不用做什么配置。在接下来的一章中，将会简要的告诉你们怎么处理那些经常遇到的网络服务。
