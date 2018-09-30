## 安装说明

该说明针对于服务器环境，如 Ubuntu、CentOS，您只需要有 JDK8 的环境即可。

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
