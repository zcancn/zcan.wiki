# 源代码构建
## Linux、Unix、macOS install
要求
* PHP: 7.x.x development resources
* OS: Linux || Solaris || FreeBSD || macOS || Windows
* Compiler: g++ >= 4.4 || clang++ >= 3.x || vc++ >= 11
* re2c >= 0.13.6
### 生成二进制扩展
~~~
git clone git@github.com:zcancn/zcan.git
cd zcan
phpize
./configure
make
sudo make install
~~~
### 将扩展添加到php.ini
~~~
[Zcan]
extension=zcan.so
~~~