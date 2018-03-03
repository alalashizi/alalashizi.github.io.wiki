1. 关于react中的事件的问题，可以参考看下文档

如果使用ES5的语法进行React的编写，在使用事件的时候要注意那个this，你可能需要onChange={this.handelEvent.bind(this)},只有这样的话才可以正确的使用this的指向，否则会报错说是this undefined

如果使用ES6的语法进行编写的话，可以使用class来声明一个变量，例如class 组件名 extends Component{}，当你这样写的话就不需要进行this的额外绑定了，它自己就会进行绑定，这样比较省事也方便