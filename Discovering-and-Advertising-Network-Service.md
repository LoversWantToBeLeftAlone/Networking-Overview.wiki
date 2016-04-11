
OS X和IOS提供了4中不同类型的API来提供搜索并且提示网络服务的功能。

NSNetService。这是一个高级Object-C API，适用于大多数的APP开发者们；

CFNetService。这是一个高级的C语言API，使用与基础核心代码；

DNS服务搜索。这是一个低级的C语言API，适用于跨平台的代码。 这个API提供了比高级API更高的灵活性；

Game Kit框架。这是一个高级的Object-C语言的API，不论是在局域网或者全球范围你都能支持游戏玩家的端对端交流
。
除此之外，IOS还提供了多端口连接框架（Multipeer Connectivity Framework），它能通过基础WIFI，端对端WiFi或者蓝牙，使你你搜索到正在使用你的APP或者正在使用与你APP有关的软件的用户，并且与之交流。

有一个定则，就是在和游戏有关的端对端网络中，你只可以使用Game Kit。对于其他和IOS服务（不管你的IOS版本是IOS7或者更近的）有关的端对端网络，你可以尝试使用多端口连接框架。

当然，如果你使用的是老版本的IOS，如果你想要与你的IOS版本适应，你可以用CFNetService或者NSNetService来编写你自己的代码，以达到你想要的效果，比如可以提示网络连接可用，等等。

注意：在那些支持蓝牙，蓝牙交流的服务中我们默认使用Game Kit。详情请看：Bonjour over Bluetooth on IOS 5 and later。

卓悦服务概述

一个卓悦服务广告由下面三个部分组成：

服务名称。对于一个在一台特定的电脑运行的软件的特定实例，这个名称必须是独一无二的。

服务类型。服务类型对于你的软件的所有实例都必须是一样的，并且应该与IANA注册。

域名。如果你的域名是空的，主机会自己选择一个合适的域名

当你的APP在浏览一卓悦服务时，它会向服务器发送请求，要求匹配一个在特定域名的特定的服务类型，然后它能得到一系列的配套服务名称，然后app就会给用户呈现一个还是得UI。当用户告诉命令app去连接一个特定的服务时候，app应该使用一个服务连接API（connect-to-serviceAPI)。（如果某些原因这个无法实现，app可以通过服务器主机名和端口到达一个以名连接API（connect--by-name)，如果以名连接API不可用，app可以请求卓悦的帮助，让卓悦解决主机名的问题，任何就可以通过IP地址和端口号来连接了）。

发布一个网络服务

 	在一个网络下，卓悦零配置网络（Bonjour zero-configuration)可以让你通知网络服务，比如打印机服务和文档同步服务。这里有三种不同的发布网络服务方式：

对于Object-C和核心基础代码，推荐使用的方式是使用CFNetServices API.

对于那些必须在操作系统上运行（不是IOS和OSX）的可移植C代码，推荐使用DNS Service Discovery C API。

你可以通过下面的步骤来发布一个网络服务：

1)创建一个套接字监听与服务器的连接。详情请看Networking Programming Topics里的Writing a TCP-Based Server这篇论文。

2)创建一个服务对象，提供给你的套接字，域名（通常是空串）和服务类型所需要的端口。你可以通过如下方式完成这个步骤：

①　对于基础(foundation)，通过initWithDomain:type:name:port的方式初始化一个NSNetService对象；

②　对于核心基础(Core foundation)，使用CFNetServiceCreate函数创建一个CFNetServiceRef对象；

③　对于DNS服务搜索API(DNS Service Discovery API)，调用DNSServiceRegister去返回一个DNSServiceRef对象。

3)指定一个代表或者回调。

①　对于基础，使用delegate函数指定一个代表给NSNetService；

②　对于核心基础，使用CFNetServiceSetClient函数去指定一个客户端回调给CFNetServiceRef；

③　对于DNS服务搜索API，你需要在你的调用中传递一个客户端回调（通常是你的选择的上下文对象的指针）给DNSServiceRegister。在这里，你要提前完成而不是在他们出现时候再去出来回调。

4)如果必要的话安排或者重新安排服务

①　对于基础，在当前运行环节中，服务已经被默认方式自动安排，如果你需要在其他运行环节中重新安排服务或者你不希望使用默认方式安排服务，你就需要重新安排服务了；

②　对于核心基础，在运行环节中，你必须通过调用CFNetServiceScheduleWithRunLoop重新安排CFNetServiceRef对象。

③　对于DNS服务搜索API，调用DNSServiceSetDispatchQueue来安排在调度队列中的任务。

5)如果必要的话，发布服务。

①　对于基础，通过调用publish方法来发布服务；

②　对于核心基础，通过调用CFNetServiceRegisterWithOptions发布服；

③　对于DNS服务搜索API，不用你多做什么，一般来说当你调用DNSServiceRegister时候服务就已经安排好了。



在你的服务发布完成之后，你就可以在你的套接字中监听你的连接了，当你的连接完成之后，你就可以设置输出流和输出流了。

重点:如果你创建了一个自定义协议，你就必须使用一个自定义服务类型，并且使用IANA注册这个服务类型。详情请看：RFC 6335。


浏览并且连接到一个网络服务

发现并且解决一个网络服务的过程及就和发布一个网络服务的过程一样简单。用Object-C浏览一个网络服务，创建一个NSNetServiceBrowser类的实例，并且为它分配一个委托。然后调用服务浏览器的searchForServicesOfType:inDomain:方法。每一个服务被发现的时候，netServiceBrowser:didFindService:moreComing：委托方法都会被调用一次。

为了连接上服务器，第一步，调用stop函数终止浏览（除非你有不能终止的理由）；第二步，调用代表着服务的NSNetService对象的getInputStream:outputStream：方法。

你也可以通过一个CFNetServiceRef对象来使用CFStreamCreatePairWithSocketToNetService函数来连接到一个卓悦服务中。

重点：如果你正在使用ARC，你需要阅读：NSNetService and AutoMatic Reference Counting(ARC).

处理一个网络服务

你可能需要手动去处理一个网络服务来给服务器的地址提供一个不支持网络服务名称的API。在oBject-C中，为了处理一个网络服务，第一步，调用stop函数终止浏览（除非你有不能终止的理由）；第二步，调用代表着服务的NSNetService对象中的resolveWithTimeout方法。

当服务器的地址被处理了之后，服务器的委托上的netServiceDidResolveAddress方法就会被调用。然后你就可以使用hostName访问服务器主机名，也可以使用address方法得到的地址信息访问。为了避免不必要的网络拥塞，一收到地址集的瞬间你就应该调用NSNetService对象上的stop函数。

重点：处理服务的进程返回数字IP地址和一个主机名，其中IP地址可以和IPV4或IPV6任意搭配。除非你是在做一些不寻常的事，你最好是传递主机名给所有的支持主机名的API，而不要直接使用IP地址。否则为了连接上多个并联或者串联的IP地址，你就必须要写自己的代码。详情可以看： Avoid Resolving DNS Names Before Connecting to a Host

值得注意的是，解析器从主机缓存直接映射到IP地址，因此将来的查找不会导致额外的网络拥塞。

多端口连接概述

多端口连接框架提供了一个在卓悦之上的定则，这个定则允许你与在附近服务器上运行的APP进行交流，而且不用为此专门在你的APP伤写大量的网络代码。

有了多端口连接，你的APP通知它的可用性。然后它就可以搜索到运行在附近服务器上的你的APP的其他实例（或者共享同一服务的其他APP），然后就可以邀请附近的端口进入对话。如果它们接受了邀请，你的APP就可以在只使用单一的方法调用来发送信息欧哲文件给一个或多个连接在一起的端口。

重点：由于使用卓悦，你的APP必须提供一个服务类型，而且你必须用IANA注册这个服务类型。详情请参考：RFC 6335。

如果你需要一个基于流的通信，你可以在你的APP中打开一个单向流给任何连接着的端口（这个端口同样可以打开一个单向流给你作为回应）。

最后，多端口连接提供了共享一份在对话上下文之外的小型数据（比如用户的名字）的能力。如果需要，请允许你提供给用户他（或她）在选择邀请哪个端口进入对话时所需要的信息。

关于更多

多端口连接——阅读Multipeer Connectivity Framework Reference和MulyipeerGroupChat简单项目。

Game Kit——阅读Game Center Programming Guide,GameKit Framework Reference；还有GKRocket和GKTank简单项目。

NSNetService——阅读NsnetServices and CFNetServices Programming Guide,NSNetServiceBrowser Class 

Reference,NSNetServiceBrowserDelegate Protocol Reference，还有NSNetServiceDelegate Procol Reference。还有简单的项目：RemoteCurrency。

CFNetService——阅读NSNetServices and CFNetServices Programming Guide 和CFNetServices Reference。
DNS服务搜索——阅读DNS Service Discovery Programming Guide和DNS Service Discovery C Reference。
