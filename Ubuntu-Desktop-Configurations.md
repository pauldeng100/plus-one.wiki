**1. vi 上下左右变ABCD问题解决方法
只要依次执行以下两个命令即可完美解决Ubuntu下vi编辑器方向键变字母的问题。
```shell
sudo apt-get remove vim-common
sudo apt-get install vim
```