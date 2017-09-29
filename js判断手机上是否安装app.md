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



