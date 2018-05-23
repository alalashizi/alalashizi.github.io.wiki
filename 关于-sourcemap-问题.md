# source map的使用

对项目执行build命令后，在生成js、css静态文件的同时还会生成对应的.map文件，为方便进行线上调试应将.map文件同静态文件一起放在服务器上

.map文件应该与静态文件放在同一文件夹下，如果不在同一文件夹下应该使用绝对路径修改静态资源文件里map文件的路径

------------

如果想在浏览器的调试工具中使用source map需要对浏览器进行额外的配置

这里提供chrome、firefox这两种浏览器的配置

----------

* 在 chrome 中的配置

  1. 按下 F12 打开控制台

  2. 按下 F1 自动打开 Settings 控制面板
  
  3. 将 Sources 中的 `Enable JavaScript source maps` 以及 `Enable CSS source maps` 这两个选项勾选上

  4. 配置结束，如果发现已经勾选上了则什么都不用做

* 在 firefox 中的配置

  1. 在搜索栏输入 `about:config` 后回车

  2. 点击了解此风险

  3. 在搜索处输入 `devtools.source-map` 这个时候会在下面出现对应的选项，确认值是否为 `true` 如果为 `true` 则不进行修改，如果为 `false`  进行双击会自动修改为 `true`

  4. 配置结束