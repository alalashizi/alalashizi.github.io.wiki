### 1.关于cnpm问题

使用cnpm安装后的npm包不可卸载，执行卸载命令会报错 path E:\react-test\test-search-component-one\node_modules\cliu\node_modules\wordwrap

报错后再使用npm下载（报错，报同样的错误信息）、使用cnpm下载（下载成功）、使用npm卸载（报错，报同样的错）

如果一开始就是使用npm安装，与cnpm没有任何接触，那么这些包都是可安装、可卸载

原因方面不太清楚，如果真的是这样的话，在使用cnpm的时候就需要考虑一下，看看是否需要使用，为了以后删除方便可能还是需要使用npm，而不是cnpm

### 2.