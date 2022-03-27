# 搭建科学上网工具总共分为如下几步：
1. 购买国外服务器
2. 使用putty工具或者其他工具连接服务器
3. 申请域名以及解析域名
4. 将域名与服务器进行关联，生成证书
5. 安装trojan工具，得到IP，端口以及秘钥信息
6. 使用v2Ray工具进行连接，完成科学上网


## 1. 购买服务器
1）购买服务器
我是在[vultr](https://my.vultr.com/)网站上购买的服务器，因为便宜，建议新手可以拿这练手。
进入网站后先注册账户，然后分为选择如下选项。系统选择CentOS，然后价格你接受哪个选哪个，最后支付成功就行。

![微信截图_20220326115546](https://user-images.githubusercontent.com/72775791/160223812-0c786b0a-61ae-4881-b03c-94911ea3e482.png)
![微信截图_20220326115858](https://user-images.githubusercontent.com/72775791/160223932-682df2bd-2b7b-4148-8099-db2745443d5b.png)
支付成功后，你就能看到如下界面
![微信截图_20220326120143](https://user-images.githubusercontent.com/72775791/160223997-09b93e17-0121-4a70-a7b9-4561486b9c6e.png)
点击查看详细信息后，你就能看服务器对应的IP地址，已经账户名称和密码，这些需要保存下来，后面需要用。
![微信截图_20220326120257](https://user-images.githubusercontent.com/72775791/160224055-1614dc0d-e0cb-4276-97f4-608a5b49805f.png)


## 2. 连接服务器
下载[putty](https://pc.qq.com/detail/14/detail_3354.html)，打开软件，按照如下顺序进行就行

![微信截图_20220326120848](https://user-images.githubusercontent.com/72775791/160225021-93fd8d4f-81e2-4789-9ea3-7fdb7ac9ebd4.png)


账户输入root，密码就是服务器上的Password，输入的时候无法显示文字，所以可以先复制后粘贴上去，记住粘贴不是ctrl+v，而是鼠标右击一下就行，然后回车，看到如下显示表示连接成功。

![微信截图_20220326121042](https://user-images.githubusercontent.com/72775791/160224272-a7316cd8-ff6c-4060-be1d-813fc19a99da.png)

## 3. 购买域名以及解析地址
我是在[namesilo](https://www.namesilo.com/)网站上购买的域名，进入官网后先进行注册，然后输入你想要的域名名称，随便写，然后点击add进行购买

![image](https://user-images.githubusercontent.com/72775791/160224792-d126d3cb-a9c2-4f46-b8b0-d6eff9252cc6.png)

![image](https://user-images.githubusercontent.com/72775791/160224808-12bd09e8-dfe5-43f4-8e4c-44c5560a4070.png)

直接点击checkout进行购买，在支付的时候记得将自动续费选项关掉。支付成功后，你就可以看到如下界面。

![image](https://user-images.githubusercontent.com/72775791/160224868-961e2d50-8824-426d-99ed-b1f6b04022ad.png)

其他什么都不需要改，只需要点击图标进行域名解析。
将默认的地址删掉，然后点击A输入自己想要的二级域名名称。
域名解析后需要等很长时间至少半个小时才能解析成功。半个小时后你可以打开[测试域名网站](http://ping.chinaz.com/)，输入你的二级域名，如果能检测到则说明解析成功，或者在本地cmd命令中输入ping 加你的二级域名，如果有结果则表示解析成功。如果不成功，则需要重新解析域名。

![image](https://user-images.githubusercontent.com/72775791/160224918-14a7f84e-f5c1-45b6-b898-7398cf8e0eff.png)

你输入的名称加上你刚申请的域名就是二级域名，后面需要用。

## 4. 将域名与服务器进行关联，生成证书
   在第2步连接服务器成功后，如果长时间不操作就会卡住，所以可以重新连接，连接成功后依次输入以下命令，下面都是基于centOS系统的命令。

   安装Curl命令
  
   `yum update -y && yum install curl -y`

  `curl https://get.acme.sh | sh`

`alias acme.sh=~/.acme.sh/acme.sh`

安装socat命令

`yum install -y socat`

`acme.sh  --register-account  -m myemail@example.com --server zerossl`

其中，myemail@example.com改成你的邮箱，如邮箱为12345@qq.com，则完整命令为：
acme.sh --register-account -m 12345@qq.com --server zerossl

`acme.sh  --issue  -d example.com  --standalone`

example.com改成你已解析IP的域名

运行结束如果现实time out的话，那就需要关闭防火墙

关闭防火墙命令
`systemctl stop firewalld`

然后在重新运行上个命令。

## ！等所有结束后，意思是你可以科学上网后，记得回来开启防火墙，否则不安全。
开启防火墙命令

`systemctl start firewalld`


测试一下服务器的网速，可以不用

`wget https://raw.githubusercontent.com/sivel/speedtest-cli/master/speedtest.py`

`chmod +rx speedtest.py`

`sudo mv speedtest.py /usr/local/bin/speedtest-cli`

`sudo chown root:root /usr/local/bin/speedtest-cli`

`speedtest-cli`


## 5. 安装trojan工具
接着输入命令

`curl -O https://raw.githubusercontent.com/pitech007/trojan/76dbf66c1e7aed225cffa0916ff464fe218c3e17/trojan_mult.sh && chmod +x trojan_mult.sh && ./trojan_mult.sh`


![微信截图_20220326150334](https://user-images.githubusercontent.com/72775791/160228883-a120ac4e-2cca-4d13-ae10-d8142ba01d4b.png)

输入数字1
等待安装接受后，输入域名，然后得到如下链接，将其复制，然后下载到本地电脑上得到trojan-cli.zip，然后进行解压。
![image](https://user-images.githubusercontent.com/72775791/160229017-5c30b541-d69b-4042-8639-d5ef3fcb5368.png)

在下载的时候可以接着输入命令

`cd /usr/src && wget -N --no-check-certificate "https://raw.githubusercontent.com/chiakge/Linux-NetSpeed/master/tcp.sh" && chmod +x tcp.sh && ./tcp.sh`

然后输入数字4，用于加速。

解压后进入`trojan-cli\usr\src\trojan-cli`文件夹下，用记事本打开config.json文件，可以得到如下信息，需要保存下来

![微信截图_20220326151552](https://user-images.githubusercontent.com/72775791/160229229-bdfc85bc-d0d6-40fb-8242-005469097a50.png)

然后依次下面的序号

![微信截图_20220326151810](https://user-images.githubusercontent.com/72775791/160229275-8074ca7b-b419-4ac6-8e7b-6a2c3ad36f61.png)

其中start.bat用于打开网络端口，当结束上网时需要点击stop.bat，否则会出现端口占用情况。

## 6. 使用v2ray工具
windows下的安装包[v2ray](https://github.com/2dust/v2rayN/releases)
![image](https://user-images.githubusercontent.com/72775791/160229355-f1b99087-191f-453f-83af-5cdf82bd69fb.png)

下载后解压，用管理员权限双击v2rayN.exe，打开后点击服务器，然后点击添加socks服务器，然后输入以下信息


然后右击设置为活动fu服务器，接着点击下图标，设置为如下

![微信截图_20220326152604](https://user-images.githubusercontent.com/72775791/160229510-fb1a6fcd-7be8-4150-b0da-722a9e1392ef.png)

至此所有操作结束，可以科学上网了。
