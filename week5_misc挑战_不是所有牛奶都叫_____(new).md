# [musc ch4l1eng3][Misc]不是所有牛奶都叫_____(new)

> 什么牛奶？MN？YGNC？YL？特 @$&!$&*!@$^&-------------------.
> （flag 提交时去掉&符号）

这道题的知识点非常的单一，就是 TLS 流量的解密

还是先从题目和题目描述入手

这大概是大家都耳熟能详的广告，横线处是什么也不用说了

然后根据题目描述把一些常见品牌的名字都缩写成大写首字母，我们大概能猜到空白处应该是

TLS

然后我们再对流量进行分析（其实就算没看懂题目也没关系的，这个 hint 完全可有可无，不要因为搞不明白脑洞就直接放弃）

打开流量就能看到我们常见到的 TCP 协议流量，当然还看到一种平时可能不会看到的协议

TLSv1.3，老样子我们先搜索一下，就能够了解到一些信息

![](static/UdabbMvuDoFr7qxANaAcWG1VnIb.png)

除了 ai 自动的回答以外，已经能够看到流量的加解密了。

没错，tls 协议，全名传输 Transport 层 Layer 安全协议 Security，前身 SSL，能够将传输的信息进行加密保护，如果需要解密这些信息，除了传输当事双方使用约定好的密钥以外，第三方还可以通过 sslkey 进行解密

那么这道题的一个目标就很明确了，要先找到 sslkey。

我们先继续审计一下，发现后半段开始出现了 http 协议的流量，我们把他们过滤一下

![](static/Ud8Nb5dUwoZzYexxOmWcaxm4nQe.png)

在过滤器输入 http，我们单独过滤 http 流量，就会发现这似乎是在对某个服务器在进行浏览和文件的下载？

其中还不乏大量我们喜闻乐见的 flag 的变式，但是大部分都是些垃圾信息

![](static/BStYbPK5EoTsZtxWDXBclEiJnhf.png)

（好吧其实出题人用垃圾邮件加密生成的，混淆视听）

我们慢慢查看，或许 sslkey 就隐藏在这些下载的文件当中。

这里其实出题的时候考虑的没那么周到，因为并没有留下一些方便的提示点让大家快速定位 sslkey 的所在，不过好在这个文件的名称显然区别于其他的垃圾文件，稍微找一会也能找到

![](static/G2JgbEhywo61B8xSRfNcJBuhnfe.png)

初现端倪，我们看看哪里下载了他

原来就在下面两行

![](static/OfYjbJ0jRoXumVxWaIoc0Z16nhb.png)

追踪流看内容

![](static/DwdUbMaWUomZA1xvsOVc27AUnhc.png)

这就是我们所需要的 SSLkey 了

至于为什么说就算没看明白题目的暗示也没关系呢，因为做题人在进行审计的时候势必能够看到这一串长的不行的东西，应该会去自己搜索一下，也能够搞明白这是什么东西

毕竟这个"TLS secrets log file"也是相当明显的提醒了

接下来就把引号内的内容全部复制出来，进行一下处理，比如\n 转为正常的换行符，把整个 log 末尾的多出来的一个\n 去掉，然后保存成为一个.log 文件便可

然后我们点击左上角的编辑，打开首选项

![](static/KpBGbNAaAoFMY0xqfVUcbHaMnGg.png)

然后在左侧选择 protocols（协议）

![](static/PqicbX8SVorAgtxwTt0cR6cJnMb.png)

然后找到 TLS

![](static/XtTHbK0uKossQxxohTrciftQnkc.png)

把我们处理后的 log 文件选入(Pre)-Master-Secret log filename 中

点击确认，然后我们就会发现，原先大量只有 tlsv1.3 协议的部分就解密出了许多新的 http 协议流量，让我们重新过滤一次 http

请求方式大量都是 POST，少量 GET 的请求看到回复都是 file server ready，大概只是一些确认连接的无用信息，所以我们的中心转向查看 post 的内容都有什么

可以看到 post 的内容又是一大堆没有用的垃圾信息，既然我们已经经过了一轮这样的筛选信息，不难想到我们又要从中找到需要的内容

![](static/RE5Bba9wpoCYFux9lZYc0eO2nzg.png)

终于在第 50 个流我们找到了不一样的内容，这个就是一个图片的 base64 编码形式，我们拿去 cyberchef 下载文件

![](static/C96bbqZUsoSoC3xDnm1c2D0bnbf.png)

就得到了二维码，扫描之后就是 flag 了

至于为什么去掉&，这是平台的一个 bug、、

总结：

个人认为这题出的实际上不是很好，知识点实际上很单薄，只有一个 tls 协议流量的解密考点，其他的部分基本就是折磨做题人在没啥规律的流量里面找到需要的东西。当时就是想着既然是挑战题，那不能太轻松给考生做出来，但是也想不到往里塞点什么，于是就这样了（
