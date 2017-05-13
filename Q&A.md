# 1. 如何使用文件作为虚拟内存？
上节课我们已经准备了/swap文件，每次重启虚拟机之后都需要使用以下命令启用：  
```
sudo swapon /swap/swap.img
```
如果没有报错，可以用以下命令查看虚拟内存是否已经达到12G.
```
free -m
```
如果你上节课没有创建好虚拟内存文件，请参考以下步骤创建:

```
sudo   su
mkdir /swap
cd /swap
dd if=/dev/zero of=swap.img bs=1M count=10240
mkswap swap.img
exit
```

# 2.