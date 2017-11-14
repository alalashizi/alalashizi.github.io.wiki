通过js进行判断，判断手机上是否安装某一app，因为js并不能操作手机原生的API，所以它判断的方法只是通过动态生成iframe，用它打开app，看能不能打开，通过这个时间进行判断，下面有两段代码：

对ios有用，可以准确的进行判断是否安装app

var loadDateTime = new Date();
window.setTimeout(function () {
     var timeOutDateTime = new Date();
     if (timeOutDateTime - loadDateTime <6000) {
         // 找不到app时执行的操作
     }
}, 3000);

window.location = "jihesapp://share/goods/?goods_id=" + "{$Think.get.goods_id}";  //找到app时执行的操作，通常是进行app的打开跳转

注：这段代码很神奇，它并没有使用到iframe，只是单纯的通过时间进行判断，可是它却是好使的。。。。

这段代码个人认为写的很有道理

var timeout, t = 1000, hasApp = true;
setTimeout(function () {
    if (hasApp) {
        // 执行有app的操作  window.location="jihesapp://";
    }else {
        // 执行没有app的操作  window.location='http://www.jihes.com..........';
    }
    document.body.removeChild(ifr);
}, 2000)   //  这个2000时间是可以自己进行调整，但是个人觉得它的时间要比下面的t的时间长
var t1 = Date.now();
var ifr = document.createElement("iframe");
ifr.setAttribute('src', url);
ifr.setAttribute('style', 'display:none');
document.body.appendChild(ifr);
timeout = setTimeout(function () {
   var t2 = Date.now();
   if (!t1 || t2 - t1 < t + 100) {
       hasApp = false;
   }
}, t);

这段代码在andriod中是好用的，可是对ios并没有效果

而且这段代码也时而有用时而无用，不清楚是因为和别的代码混合在一起影响了时间的判断，还是因为别的原因，可是使用时间进行判断是否存在app还是存在很大的偶然性，最终在实际的项目中并没有使用这个方式进行是否安装app的判断

其实很多时候判断是否安装app的目的一般都是想如果安装了app就直接打开app，如果没安装就跳下载页，引导用户进行app的下载

不论是andorid还是ios的qq都是可以直接打开app的，可是微信有屏蔽功能，不让你自己启动app，现在项目中采用的方式都是点击的链接是链接到应用宝的一个链接，应用宝是会进行判断，判断是否装有app，如果装有app，它会帮你启动，如果没有会显示应用宝的下载页

应用宝的链接url类似于：http://a.app.qq.com/o/simple.jsp?pkgname=com.jihes.jiheshi

可是现在还是有个问题没有解决，因为android和ios的包名并不一样，可是现在这个链接上面的包名是android的包名，不过它在ios上也是好使的

参考资料： [资料1](http://www.cnblogs.com/vipstone/p/7496008.html?utm_source=tuicool&utm_medium=referral)

[资料2](http://blog.csdn.net/gf771115/article/details/73177153)

现在对上面的那个问题进行解答：上面的那个url是应用宝提供的移动推广链接，因为ios的手机上只有appstore,初步猜测应用宝判断app的流程是这样的，点击进入这个链接的页面后，首先是判断是android还是ios，如果是ios，不管用户有没有安装app，都是即将离开微信，前往appstore，它可以打开appstore，不知道这里面是不是有合作的关系，因为前往appstore后appstore显示出来的下载页是这个app的下载页，之所以这样是因为应用宝没办法读取ios手机系统文件找到app的包，这是ios，至于android，应该是它读取了android手机系统的文件，看是否存在这个包，然后判断是否存在这个app




