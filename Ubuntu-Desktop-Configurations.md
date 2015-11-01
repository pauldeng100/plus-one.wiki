##1. vi 上下左右变ABCD问题解决方法
只要依次执行以下两个命令即可完美解决Ubuntu下vi编辑器方向键变字母的问题。
```shell
sudo apt-get remove vim-common
sudo apt-get install vim
```
##2.将滑动条恢复成经典滑动条
首先需要安装unity tweak tool：
```
sudo apt-get install unity-tweak-tool 
```
安装成功之后，打开unity tweak tool，选择系统->滚动->选择滚动条“传统”就可以了