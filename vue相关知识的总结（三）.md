1.用户进行登录操作需要将用户信息进行存储，存储下来的用户信息可以留作以后的信息使用

可以选择存cookie也可以选择存储为localStroge,存储在cookie中可以设置过期时间，localStroge存在本地没办法设置存储的有效期间，而且还有一点很重要的就是cookie是可以自动被带着到请求头的，localstroge是没有这个功能的，你要是存储在localstroge里面你需要手动给它添加到请求头里面

平时存储cookie可以使用jquery.cookie进行存储，在vue里面可以使用vue-cookie进行cookie的存储（[vue-cookie](https://github.com/alfhen/vue-cookie)）

此外还有一些东西：当你请求一个接口的时候，如果在响应头里面有一个字段set-cookie这个字段，浏览器则会自动将该字段的值以cookie的形式存储下来，在请求的时候自己加在请求头上，而且要注意要是想把cookie自动写上的话，请求的域名和你要请求的接口的域名要是一致的，也就是同源的，只有这样才能写上

比如说，我本地使用charles进行跨域，也就是使用它进行配置，设置access-allow的那个字段为*，这样我就可以在本地调用线上的接口，这个时候我的cookie是没法自动写上的，因为我本地是localhost，接口是apiway.jihes.com，这个时候我的cookie是没办法自动写上的，这个时候你还是要借助charles这个工具，将本地的localhost转换成apiway.jihes.com，这样cookie就是可以自动写上的，这个时候你本地访问的地址就是apiway.jihes.com/...

此外还有一个这个方面的文章，有的公司是用这种的，这个还没有实际使用过，不太懂

[ 什么是 JWT -- JSON WEB TOKEN](https://www.jianshu.com/p/576dbf44b2ae)

这个是关于cookie的一篇文章，感觉应该还不错

https://www.cnblogs.com/jasonwang2y60/p/6563875.html

2.杂项

在vue中其实也不需要jquery，有的时候使用jquery还会造成一定的混乱，因为其中对于$(this)的指向会有的时候不是你想的那样

这个是vue提供的发送ajax的一个插件，直接npm安装就可以，也是很方便的，这样就不需要$.ajax这个了，下面是它的github按照上面的使用就可以的

https://github.com/pagekit/vue-resource

这个是关于cookie的操作，对于需要存储cookie的时候，使用这个插件也是很方便的，如果存储了取不出来值，很可能是数据类型不对，在存储的时候可以考虑一下JSON.stringify，这样或许可以取到值，下面的是它的github

https://github.com/alfhen/vue-cookie

