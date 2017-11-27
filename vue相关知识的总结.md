最近正在使用vue这个前端框架，已经阅读过基础的知识，也实现了部分代码，因为新的功能是实现使用路由跳转后，再点击返回后又触发路由，重新加载组件，可是这个时候的页面是显示在开始的部分，正常应该是显示在原先浏览的位置，所以需要研究一下，这块涉及到的知识应该是vue-route已经vuex

vue-route是进行页面的路由跳转

vuex应该是对组件的状态进行管理，可以进行记录，记录原先的位置，这样当它再回去的时候直接让页面显示在原先的位置

下面是与vue有关的知识以及网址

1.vue貌似是不能在style里面使用伪元素，就是::before或者::after

2.还有个问题是跟vue无关的，是关于跨域的问题，在前面说的关于跨域的那些里面，是可以借助工具来进行跨域的，例如fiddler，例如charles

这些都算工具，只需要对它们进行配置，不需要自己额外的写脚本运行脚本，关于charles的配置过程只有一条，当你本地使用80端口访问的时候是只需要一条配置就可以了，当你如果是别的端口，例如8080之类的端口访问，还需要再多一条配置

关于配置还需要再学习一下，下面的链接是charles破解版的地址（正版有试用期）

charles破解版： http://charles.iiilab.com/

3.npm查看全局安装过的包

npm list -g --depth 0

4.css超出一行显示省略号

overflow:hidden;white-space:nowrap;text-overflow:ellipsis;

备注：一些与vue无关的网址，只是在做vue的时候用到过

[怎么快速打开电脑上的计算器、记事本、画板](https://jingyan.baidu.com/article/fc07f98919996112ffe519b6.html)

[Sublime Text3 常用快捷键必看](http://blog.csdn.net/md1688/article/details/53043525)

