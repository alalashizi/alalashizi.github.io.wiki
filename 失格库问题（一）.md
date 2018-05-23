### 1.各种高度问题

获取浏览器当前窗口的宽度和高度（window.innerHeight/window.innerWidth），用来将网页的宽高设置为和它们的一样，避免出现滚动条

当出现滚动条时，应该查看元素上是否有overflow-x:scroll之类的属性

获取浏览器屏幕高度：https://www.cnblogs.com/zzd0916/p/6100956.html

### 2.less问题

对于变量的引用，在url里面或者是对属性应用时（不太习惯在属性中应用），要写成@{变量名}的形式，而不是写成{@变量名}这种形式，less似乎是靠着@这个符号来识别是不是变量

关于less语法的文章，写的还是蛮好的，当你在使用的时候应该多看看加深对语法的熟悉度： https://www.cnblogs.com/52fhy/p/5425801.html

### 3.对于页面布局应该使用flex，flex布局应该是能布局出任何你想要的形式，下次开始布局的时候应该首选flex，并熟练运用其中的属性

http://www.ruanyifeng.com/blog/2015/07/flex-grammar.html?^%$

### 4.React组件内部变量，只属于这个组件的变量

有的时候通过对数据的map来产生很多的子组件，它们都调用同一个组件，这个时候你可能是希望虽然它们调用的都是同一个组件但还是保存有自己的变量，这个时候就可以在开始的construtor中使用 ` this.变量名 `，这样设置的这个变量就是属于自己的，变量之间不会相互影响，注意在下面使用这个变量的时候，也要用` this.变量名 `的形式进行引用

### 5.关于click和doubleclick

在同一个组件（或者也可以是同一个div之类的任何东西）上同时存在click和doubleclick，有的时候会出现冲突，有的时候你会发现也没有冲突，取决于操作者点击鼠标的速度。

似乎不同的浏览器对于doubleclick的解释是不同的，记得的一种是认为先是click，然后如果在一定时间内又触发了click则说明是doubleclick，如果你发现了两者之间存在了冲突，则可以使用定时器setTimeout进行延时的办法来解决这个事情，这个解决方案是网上对于这类事件的普遍回答，自己并没有尝试

### 6.关于react中的classname

如果classname少的情况下，你比较好控制，那么就按照你自己的方式进行控制就好

同时应该注意如果里面是多个classname，那么你需要进行字符串的拼接，不可以直接就那样的放在那，那样它是没办法解析的

如果你需要按需的显示多个classname时，可以考虑引入`classnames`这个库，通过npm下载就好，这个还是蛮实用的，也很简单并且有效果，下面是它的github地址： https://github.com/JedWatson/classnames

### 7.关于react中的数据请求

在React里面发送HTTP数据请求，如果项目本身也需要使用jquery，那么可以使用jquery里面的ajax，如果项目本身并不需要jquery,那么就没有必要引入jquery这个第三方库，这个时候可以考虑引入一个轻量级的发HTTP请求的库，这里使用的是`axios`，亲测使用效果不错，下面的是参考文档：

https://www.jianshu.com/p/df464b26ae58  、 https://github.com/axios/axios

### 8.关于git

如果文件左下角有红色感叹号，表示你有修改过的等待推送的文件，这时候需要推送一下，commit一下

### 9.对于图片转换为base64：

可以在mdn上搜索 ` FileReader `，这个算是个API，使用它可以获取图片的base64代码，有需要可以使用一下