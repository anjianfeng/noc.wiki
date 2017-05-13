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

# 2. 缺少numpy怎么安装？
运行python绘制延迟、吞吐率统计图时可能会报缺少numpy模块：
```
python statPlot.py −c channelUtilOut.csv −l latency.csv −r routerUtilOut.csv
```
请使用如下命令安装缺少的模块：
```
sudo apt-get install python-numpy python-scipy python-matplotlib ipython ipython-notebook python-pandas python-sympy python-nose
```