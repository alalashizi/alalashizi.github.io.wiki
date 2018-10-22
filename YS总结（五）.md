1.关于react中的setState

它的state是会更新的，只不过在它自身方法中使用setState，setState是个异步的过程，state会被合并然后一起处理，处理的结果是只执行最后一个setState，如果不是在它自身的方法（比如setTimeout之类的原生方法）时它的state是会立刻更新的

setTimeout里面打印state打印出来的是新更新的state，如果在你执行完setState后就console.log(state)那么打印出来的是以前的state，因为这个时候是在主线程内执行，而setState是被放在异步线程中，当然打印不出来新的state，对于setState自身提供的回调函数是会在state改变已经更新完后会执行这个回调函数中的内容，所以是可以获取到最新的值的，也是最终的值（合并后的结果）

2.react事件相关：

https://fb.me/react-event-pooling

node:  https://www.zhihu.com/question/33578075

3.zoom和transform:scale的区别：

https://www.zhangxinxu.com/wordpress/2015/11/zoom-transform-scale-diff/

4.event.stopImmediatePropagation

阻止相同事件（同一种type）的触发和冒泡（比如这个元素上对于同一个type还有其他的注册函数，只是用stopPropagation不写这个函数,这个元素上的其他注册函数也是会被触发，stopPropagation阻止的是向上不阻止平级）

