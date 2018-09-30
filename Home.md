## 安装说明

该说明针对于服务器环境，如 Ubuntu、CentOS，您只需要有 JDK8 的环境即可。

## 申请有赞云开发者

1. 提前注册好 [有赞](https://www.youzan.com/)，注册好有赞之后，再注册 [有赞云](https://console.youzanyun.com/register) 个人开发者
2. 直接 [扫码](https://h5.youzan.com/v2/index/wxdpc) 安装有赞微小店，然后在手机上用手机注册店铺，支付会走这个店铺的订单系统的，店铺注册后这个微小店基本就不用管了。
3. [点击](https://console.youzanyun.com/application/create) 创建有赞云应用，选择【自用式】，然后选择【有赞微商城】。
4. 应用授权: 创建完店铺后，再登录到有赞云控制台创建自用型应用并授权刚创建的店铺（是微小店哦）
5. 开启有赞推送消息
开启之后，有赞才会在支付成功之后回调信息到你的服务器

- 开启地址: [https://console.youzanyun.com/application/msg_config](https://console.youzanyun.com/application/msg_config)
- `推送网址`格式为：`http://域名/callback/youzan`
- `推送配置`勾选：**交易消息V3-交易支付**

## 安装 JDK

**Ubuntu**

```bash
sudo add-apt-repository ppa:webupd8team/java
sudo apt update
sudo apt install -y oracle-java8-installer
sudo apt install -y oracle-java8-set-default
java -version
```

**CentOS**

```bash
wget -c --header "Cookie: oraclelicense=accept-securebackup-cookie" http://download.oracle.com/otn-pub/java/jdk/8u131-b11/d54c1d3a095b4ff2b6607d096fa80163/jdk-8u131-linux-x64.rpm
sudo yum localinstall -y jdk-8u131-linux-x64.rpm
java -version
```

## 安装打赏系统

在 [Github](wget https://github.com/biezhi/make-money/releases) 下载最新版本发布包。

```bash
unzip make-money.zip
cd make-money
sh tool start
```

然后访问浏览器的 `http://IP:16777` 即可安装。
