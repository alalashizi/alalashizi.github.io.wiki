当你需要进行跨域访问时，可以使用jsonp，在这里使用jquery中的ajax，写法如下：

$.ajax({

 type:'GET',

 url:url,

 dataType:'jsonp',   //这个是关键，使用了这句代码意味着发起jsonp

 success:function(data){

     // 数据处理

 },

 error:function(data){

     // 进行报错

 }

});

这样做有时能成功，有时不能成功，能成功的情况是接口给你返回的数据类型是jsonp格式的，不能成功的情况是一般接口给你返回的数据类型都是json格式的，这两种格式并不相同，当给你返回json格式时，它虽然确实有数据返回，但是你并不能使用以及操纵它。接口给你返回什么格式的数据是后端开发人员决定的，所以你并没有办法改变

jsonp格式的数据类型：callback函数名({json数据})

json格式的数据类型：{json数据}

遇到这种情况，我们就要使用Jquery的一款插件，ajax-cross-origin

插件的网址是[http://www.ajax-cross-origin.com](http://www.ajax-cross-origin.com)，这里就可以找到，当你把插件下载下来并引入到你的文件后，只需进行如下代码的书写：

$.ajax({

  crossOrigin:true,   //这里是关键，这个时候就不需要写dataType:'jsonp'这句代码了，虽然没有写这句代码，但是它返回的数据类型是jsonp
                        格式的，我原本以为它返回的数据格式是jsonp，数据格式确实是jsonp格式的，但是数据其实是一段js代码
  
  url:url,

  success:function(data){
     // 数据处理
  },

  error:function(data){
     // 进行报错
  }

});

这个插件有的时候可以用，有的时候会报错，不是特别稳定，当它返回数据你在控制台打印出来会是一个你以为是对象形式的json格式的数据，其实它是字符串，你需要将它转换为对象（JSON.parse（）），这样就可以通过.的形式获取到属性值

其实还有一个关键点，这个插件的关键点在于proxy，研究一下再接着写

使用UPUPW_NP7.0这个软件，它是一个可以运行php文件的环境，在这个文件夹下会有一个vhosts的文件夹，vhosts文件夹下会有一个自己域名的文件夹（这个域名是你自己取的，至于这个文件夹是怎么生成的，可能需要配置一下，有点忘记了）你需要把你的html,php文件都放在这个文件夹下

在一个php文件内写入下面的代码：

`<?php

// Set your return content type

header('Content-type: application/xml');

// Website url to open

$url = 'http://testapi.jihes.com/goods/category?os_type=1&os_version=10.2&app_version=1.0.0&api_version=2.0.0 

 &device_name=myphone&client_id=83a14e030ad94096b4cdbfc2a94dc203';

// Get that website's content

$handle = fopen($url, "r");

// If there is something, read and return

if ($handle) {

    while (!feof($handle)) {

        $buffer = fgets($handle, 4096);

        echo $buffer;

    }

    fclose($handle);

}

?>
`

HTML文件中要这样写

$('页面中的元素').load('写入上面那些代码的php文件', function(response){

	alert(response);

});

访问这个Html页面时要在自己的域名下访问，不能本地文件打开

这个方法可以进行跨域，可是也是借助了后台的帮助，需要编写Php脚本

应该还有一种方法，使用node本地起代理服务器，这样只需在cmd中运行node proxy即可，这样就不需要运行php文件了，这个稍后研究一下
