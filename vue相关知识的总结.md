最近正在使用vue这个前端框架，已经阅读过基础的知识，也实现了部分代码，因为新的功能是实现使用路由跳转后，返回原页面后还停留在原先的位置，可是现在如果返回就会触发路由，重新加载组件导致页面显示在开始的部分，正常应该是显示在原先浏览的位置，所以需要研究一下，这块涉及到的知识应该是vue-route已经vuex

vue-route是进行页面的路由跳转

vuex应该是对组件的状态进行管理，可以进行记录，记录原先的位置，这样当它再回去的时候直接让页面显示在原先的位置

下面是与vue有关的知识以及网址

1.vue貌似是不能在style里面使用伪元素，就是::before或者::after，自己在使用的时候感觉好像并没有效果

2.关于vue中的this问题

this指的就是这个组件VueComponent

this.$router指的是VueRouter，这个是关于路由信息方面的修改

this.$route是可以拿到url的参数的，通过它是可以获取到从别的页面进行路由跳转过来的参数，它和上面的那个虽然只差了一个r，作用却是完全不一样的

3.关于watch这个方法，应该写在哪

就应该写在跟methods平级的地方，写法如下：

watch: {
    $route (to, from) {
        if(to.name === "xxx") {
            //...
        }
    }
}

4.在上面涉及到的那个问题，关于回到原先浏览的位置，还跟两个方法有关：

scrollBehavior
this.$nextTick

还没具体的使用过

5.关于数据请求的

在vue中你可以使用jquery,可以使用$.ajax或者其他的进行ajax请求的API，也可以不使用jquery，使用一个vue的插件vue-resource，关于数据请求的，使用它进行数据请求，因为我在其他的方面也需要使用jquery，所以就没有额外的引入这个插件，下面是它的文档

https://github.com/pagekit/vue-resource

6.如果在vue中需要使用滚动，可以使用better-scroll，这个亲测是有效果的，下面的是关于它的参考文章

https://ustbhuangyi.github.io/better-scroll/doc/zh-hans/#better-scroll 是什么

https://zhuanlan.zhihu.com/p/27407024

https://github.com/ustbhuangyi/better-scroll/blob/master/example/pages/examples.vue



### 备注：下面的都是一些比较好的文章

1.vue2.0如何嵌套路由？子路由怎么配置? 

https://jingyan.baidu.com/article/9c69d48f81ce2313c8024e5a.html

2.下面的这些文章都是跟路由方面有关的

https://segmentfault.com/q/1010000007500840?_ea=1364202

https://jingyan.baidu.com/article/9c69d48f81ce2313c8024e5a.html

https://segmentfault.com/q/1010000007443543

http://www.codes51.com/itwd/4280238.html

https://segmentfault.com/q/1010000009228416

http://blog.csdn.net/wy01272454/article/details/77869442?locationNum=7&fps=1

https://segmentfault.com/q/1010000011478736/a-1020000011479420

3.一个代码示例：

https://github.com/andylei18/vue-shopping

4.一个关于webpack的配置：

https://github.com/zerqu/qingcheng/blob/master/webpack.config.js

5.这个不算技术问题，算课外知识：国内有哪些公司在用Vue.js，有什么心得?

https://www.zhihu.com/question/38213423

6.vue官方组件和库（这个比较有用）

https://github.com/vuejs/awesome-vue
