# 在 Macbook Big Sur系统下安装iraf（使用Ubuntu虚拟机）

由于macOS系统高于Catalina以后不再支持32位文件，故需要安装Ubuntu虚拟机来使用iraf

## 利用multipass安装Ubuntu

-  [multipass](https://multipass.run/)，在此网站下载macOS版本multipass后按步骤安装
- 并确保电脑下载了[VirtualBox](https://www.virtualbox.org/)
- 之后我们就可以在terminal中使用multipass
- ``multipass find``可以看到所有可用的images，我们选择Ubuntu 20.04
- ``multipass launch --name ubuntu2004-25GB --disk 25G --mem 4G lts``此步获取Ubuntu20.04.(这里可以选择内存20 或者25G都可以)
- ``multipass exec ubuntu2004-25GB -- bash --login``接下来登录进ubuntu系统中，此时我们就已经进入了ubuntu虚拟机，而真正的挑战才刚刚开始。

## 可视化设置

在下载我们所需要的软件之前先查看可视化是否可用。

- 首先确保我们的电脑上已安装[XQuartz](https://www.xquartz.org/).
- 然后需要在XQuartz上做一些隐私设置：XQuartz-Preference-Security,将‘Allow connections from network clients'打勾，做完这部分设置之后我们也许需要重启电脑才能生效，如果你后面遇到error，请重启电脑再尝试。
- ``multipass stop ubuntu2004-25GB``,重启电脑之前请关闭ubuntu；重启后，再用``multipass start ubuntu2004-25GB``即可，然后再次进入``multipass exec ubuntu2004-25GB -- bash --login``
- 要连接我们的mac系统和ubuntu需要知道双方的ip，此时我们可以打开两个terminal窗口，一个是ubuntu terminal一个是mac terminal。在mac的终端下输入``export IP_mac=$(ifconfig en0 | grep inet | awk '$1=="inet" {print $2}') ; echo $IP_mac``即可得到mac的ip 【**注意：这里的ip会随着网络的变化而变化，所以每更换一次网络需要重新查看**】
- 继续在mac terminal中输入``multipass list``可以显示目前所有的images，此时IPv4下所显示的就是ubuntu的ip。
  - 此时，我们也许会遇到一个情况，如果使用的是VirtualBox,那么这里的IPv4只显示N/A，解决方案是在mac terminal下利用``sudo VirtualBox``打开VirtualBox的页面，在log中查看
![ip](https://github.com/lycheejk/manuals/blob/main/ipimage.jpg)
这个ip一般不会随网络变化，所以记住就好。
- 记住这两个ip,我们分别叫他们IP_mac和IP_ubuntu。
- 在mac terminal中，``xhost + IP_mac``，``xhost + IP_ubuntu``
- 在ubuntu terminal中，``export DISPLAY=IP_mac:0.0``，例如``export DISPLAY=172.20.10.6:0.0``
- 最后``xgterm -ls -sb``,如果窗口顺利弹出，说明一切正常，然而往往不会这样。
  - 在这里我们也许会遇到error：``xhost + error: unable to open display``,这个问题出现时需要确认是否在每次都输入了``export DISPLAY=IP_mac:0.0``
  - 如果遇到
    ```
      Xlib: connection to ":0.0" refused by server
      Xlib: No protocol specified
    ```

    请在root account 下再次操作：在ubuntu terminal中``sudo su``进入root,再次完成上述export DISPLAY=..的操作。
- 最后``xgterm -ls -sb``应该显示一个小窗口
![xgterm](https://github.com/lycheejk/manuals/blob/main/xgterm.jpg)

## 升级ubuntu并下载所需要的包
以下都在ubuntu terminal或者已经打开的xgterm中进行，**如果你使用的root account就在root里下载，如果是user就在user account里下载**
- 更新ubuntu
```
sudo apt update
sudo apt upgrade
```
- 下载下载IRAF和pyraf所需要的包，在这里基本不会出什么问题。
```
sudo dpkg --add-architecture i386
sudo apt update
sudo apt install lib32gcc-8-dev lib32gcc-7-dev lib32ncurses-dev libxmu6:i386 libxtst6:i386 libncurses5 libncurses5:i386
sudo apt install git libx11-dev tcsh
```
- 在下载ds9的时候可能会遇到问题，使用``sudo apt install saods9``的时候，发现无法建立连接，可能是网络的问题，可能是网址过期的问题，使用所提示的``sudo apt-get update``也无法解决。这时我们使用wget下载
即可。
```
wget ftp://ftp.iiap.res.in/support/data/ds9/ds9.linux.6.2.tar.gz #32位
wget ftp://ftp.iiap.res.in/support/data/ds9/ds9.linux64.6.2.tar.gz #64位
mv ds9 /usr/local/bin
chmod +x /usr/local/bin/ds9
ds9
```
然后ds9就打开了

*或者，直接在[ds9](https://ds9.si.edu)下载，执行mv以后的操作。【这里需要用到如何将mac和ubuntu文件互通，后面介绍】

- ds9下载成功之后，下载python3相关的程序包
```
sudo apt install python3 python3-pip python3-wheel python3-matplotlib python3-numpy python3-scipy python3-astropy python3-tk python3-ipython python3-pygments python3-jedi

python3 -m pip install --user pmw
python3 -m pip install --user d2to1
python3 -m pip install --user stsci.distutils
python3 -m pip install --user pyraf
```

- 然后下载IRAF installer
``wget -cNS ftp://siesoft:siesoft@ftp.iac.es/iraf-2.16.1_Ubu1804.run``,这一条会需要900MB，需要一些时间。

- 最后，执行以下步骤安装iraf并设置一些变量即可
```
sudo sh iraf-2.16.1_Ubu1804.run

echo '# IRAF-related variables' >> ~/.bash_profile
echo 'export iraf="/opt/iraf/iraf-2.16.1/"' >> ~/.bash_profile
echo 'export IRAFARCH="linux64"' >> ~/.bash_profile
```
- 到这里，我们所用到的软件包就安装好了。

## 使用 iraf

- 再打开的xgterm中输入
```
mkdir ~/iraf
cd ~/iraf
mkiraf
```
- 此时提示选择type 选择xgterm即可。
- 接下来试一试pyraf是否可用

```
ds9& #此时ds9会弹出
python3
from pyraf import iraf
iraf.display("dev$pix",1)
```
- 如果你出现了这样的一幅图那么恭喜你，安装成功
![iraftest](https://github.com/lycheejk/manuals/blob/main/iraftest.jpg)

## 最后是macos和ubuntu中间如何分享文件
- 在mac电脑中先自己创建一个文件夹data_share，可以直接建在username目录下面
- 在ubuntu terminal中``mkdir /home/ubuntu/data_share``
- 在mac terminal中``multipass mount /Users/your_username/data_share ubuntu2004-25G:/home/ubuntu/data_share``
- 在ubuntu terminal中``ls -al /home/ubuntu/data_share``就可以看到共享的文件了
  - 那么在前面下载ds9的时候就可以直接在mac电脑中下载一个linux的安装包在data_share的文件夹里，然后就可以在ubuntu里使用了。
- 注意mac的隐私权限问题，需要给multipass 全部的权限 ：System Preferences -> Security & Privacy -> Privacy settings.
- 最后，如果要关闭共享``multipass umount ubuntu2004-25GB``



ref：

1.https://research.iac.es/sieinvens/siepedia/pmwiki.php?n=HOWTOs.IRAFMultipassMacOS 

2. https://github.com/canonical/multipass/issues/1262 

3. https://www.iiap.res.in/files/DS9-Ubuntu_0.pdf 

4.https://www.golinuxhub.com/2013/06/xlib-no-protocol-specified/



以上是iraf在macos catalina以上系统上全部的安装教程，在big sur系统上亲测可用，本人感觉已经遇到了所有可能出现的问题，如果有其它问题欢迎提问交流。



