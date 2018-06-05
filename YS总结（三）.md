### 1.关于cnpm问题

使用cnpm安装后的npm包不可卸载，执行卸载命令会报错 path E:\react-test\test-search-component-one\node_modules\cliu\node_modules\wordwrap

报错后再使用npm下载（报错，报同样的错误信息）、使用cnpm下载（下载成功）、使用npm卸载（报错，报同样的错）

如果一开始就是使用npm安装，与cnpm没有任何接触，那么这些包都是可安装、可卸载

原因方面不太清楚，如果真的是这样的话，在使用cnpm的时候就需要考虑一下，看看是否需要使用，为了以后删除方便可能还是需要使用npm，而不是cnpm

### 2.`window.getComputedStyle` 可用来获取一个元素的所有css属性（包括通过 class 以及通过 style 来设置的样式）

### 3.关于package.json问题

根据官网上的建议，`devDependencies`已经可以逐渐的废弃掉了，现在是还可以用，但是以后就选择将npm包都装在`dependencies`里面就好，webpack在进行打包的时候是按照你代码中的依赖进行打包，如果你代码中有依赖它才会将相关的npm包打包进去的

### 4.关于获取元素相对于浏览器视窗位置的获取

有的时候你会需要获取某个元素相对于浏览器视窗的位置，这个时候可以有两种选择，一种是js中的一个方法，还有一种是你自己写方法（进行递归）

js中的方法：DOMElement.getBoundingClientRect() 可以获取到很多位置坐标，你可以选择你要用的

自己写递归方法：开始的时候传入那个元素

`getLeft = (node) => {
        if(node.parentNode.tagName != 'HTML'){
            left +=  node.offsetLeft;
            node = node.parentNode;
            this.getLeft(node);
        }
}`

### 5.