1. 用户进行登录操作需要将用户信息进行存储，存储下来的用户信息可以留作以后的信息使用

可以选择存cookie也可以选择存储为localStroge,存储在cookie中可以设置过期时间，localStroge存在本地没办法设置存储的有效期间，而且还有一点很重要的就是cookie是可以自动被带着到请求头的，localstroge是没有这个功能的，你要是存储在localstroge里面你需要手动给它添加到请求头里面

平时存储cookie可以使用jquery.cookie进行存储，在vue里面可以使用vue-cookie进行cookie的存储（[vue-cookie](https://github.com/alfhen/vue-cookie)）

这个是关于cookie的一篇文章，感觉应该还不错

https://www.cnblogs.com/jasonwang2y60/p/6563875.html