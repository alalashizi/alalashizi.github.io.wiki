<pre>const SearchReturnData = {};
 // 构成搜索组件的单个个体
class SigleComponent extends Component{
    constructor(props){
        super(props);
        this.state = {
            info:props.info
        }; 
    }
    componentDidMount(){
        console.log(this.props.info)
        SearchReturnData[this.props.info.ReturnData] = this.props.info.DefValue;
        console.log(SearchReturnData);
    }
}
</pre>
每次this.props.info都是单独的数据。类似这样的，一个一个传进去的，打印出来也确实是一个一个的：
<pre>CanNULL:false
Data:["日", "月", "年"]
DefValue:"日"
ReturnData:"dateType"
Title:"日期方式"
Type:"Select"
</pre>
可是打印SearchReturnData出来的却是全部的：
<pre>dateType:"日"
idType:undefined
name:"alalshizi"
num:"10"
sex:"男"
</pre>

问题原因：并不是代码的问题，是chrome控制台的问题

造成这个问题的主要原因是：在控制台看到的console.log打印出来的数据全是动态获取到数据再打印出来的，当它打印的时候，它是动态获取的数据，对于对象的话，当它打印的时候这个时候的那个内存地址里已经存满了全部的数据。如果你想看到你想要的那种数据需要使用JSON.stringify进行一下转换，这个时候你看到的对象属性就是一个一个增加出来的，因为JSON.stringify转换出来的是字符串，它的地址是直接存储数据的而不是存储一个指针，就算动态获取到的也是单独的固定的值，而不是全部的

modify on 2020/1/6（其实就是对上面说法的又一遍描述）：

延时计算（这个说的就是一中的那个问题）

定位上述的问题，只需要将鼠标移至行尾的蓝色info标记上，控制台会提示以下内容：Value below was evaluated just now.

这句话意味着，展开当前的object的时候，控制台才会去计算出这个对象的key-value，再反馈到控制台中显示。

原来使用Console打印的时候，若发现当前需要打印的内容是一个对象，会将其保存下来，在控制台中先输出一个简要的快照（Snapshot），待开发者需要查看其中详细内容时，再点击展开，返回内存中的值。

这个是控制台的一个已知的坑点，有可能设计该功能是为了避免控制台对大对象深复制输出，导致调试过慢，也有可能是为了方便查看原型链上的属性，但这无疑是开发者调试代码时需要避开的问题。

要避免这种调试问题，建议使用JSON.stringify()进行输出调试，而不是直接打印当前对象。