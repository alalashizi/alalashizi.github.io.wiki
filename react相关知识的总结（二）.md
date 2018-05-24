### 1.关于react中的事件的问题，可以参考看下文档

如果使用ES5的语法进行React的编写，在使用事件的时候要注意那个this，你可能需要onChange={this.handelEvent.bind(this)},只有这样的话才可以正确的使用this的指向，否则会报错说是this undefined

如果使用ES6的语法进行编写的话，可以使用class来声明一个变量，例如class 组件名 extends Component{}，当你这样写的话就不需要进行this的额外绑定了，它自己就会进行绑定，这样比较省事也方便

### 2.react小知识点汇总

_a_.通过&&来控制组件是否显示

_b_.三木运算符里还可以继续写三木运算符

_c_.this.setState()里面还可以接受上一个state,并进行处理后return出新的state

_d_.关于style里面使用三目运算符控制一个属性的值，实现办法：

可以这样实现：  <div style={{position:'relative',display:IsSingleLine?'block':'inline-block'}}>

这个里面的变量是不需要用{}括起来的，也不需要将整个的三木运算括起来，只需要这样写就可以实现想要的效果

_e_.异步dispatch的时候会console.log出两次state，一次是最初的state（是由你设定的），一次是已经拿到数据的state（就是你真正想要的数据）

_f_.关于父组件调用子组件方法（ref）：



