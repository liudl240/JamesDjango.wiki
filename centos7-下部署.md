# Centos7 上安装JamesOps
> 获取自动化运维平台代码
```
git clone git@github.com:liudl240/JamesDjango.git
```
> 安装pyenv，安装python3.65
```
# 安装依赖包
yum install zlib-devel bzip2-devel openssl-devel ncurses-devel sqlite-devel readline-devel tk-devel gdbm-devel libpcap-devel xz-devel git gcc
# 配置pyenv
git clone git://github.com/yyuu/pyenv.git ~/.pyenv  
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bashrc  
echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bashrc  
echo 'eval "$(pyenv init -)"' >> ~/.bashrc  
exec $SHELL -l 
# 配置py虚拟环境
git clone git://github.com/yyuu/pyenv-virtualenv.git ~/.pyenv/plugins/pyenv-virtualenv
exec $SHELL
# 查看可以安装版本
pyenv install --list
# 安装python版本
pyenv install -v 3.6.5
#创建版本
pyenv virtualenv 3.6.5 env365
#激活该版本
pyenv activate env365
#离开该版本
pyenv deactivate
```
* 启动环境py3.65
```
pyenv activate env365
```
> 安装python模块
```
pip -r requirements.txt
```
> 安装docker
* 移除旧版本
```
yum remove docker \
           docker-client \
           docker-client-latest \
           docker-common \
           docker-latest \
           docker-latest-logrotate \
           docker-logrotate \
           docker-engine
```
* 安装docker
```
#依赖
yum install -y yum-utils \
  device-mapper-persistent-data \
  lvm2
# 下载epel源
yum-config-manager \
    --add-repo \
    https://download.docker.com/linux/centos/docker-ce.repo
# 启动yum源
yum-config-manager --enable docker-ce-nightly
yum-config-manager --enable docker-ce-test
# 安装docker
yum install docker-ce docker-ce-cli containerd.io
```
* 启动docker并开机自起
```
#启动、开机自起
systemctl start docker 
systemctl enable docker
```
> docker部署数据库
* 创建文件 docker-compose.yml
```
version: '3.3'
services:
  J_mysql:
    environment:
        MYSQL_ROOT_PASSWORD: 123456
    image: mysql:5.6
    restart: always
    volumes:
        - /data/mysql/data/:/var/lib/mysql/
        - /data/mysql/my.cnf:/etc/my.cnf
    ports:
        - 3306:3306
    container_name: mysql5.6

```
* 启动
```
docker-compose -d up .
```
> 创建数据库
```
create database JamesOps default character set utf8 collate utf8_general_ci;
```
> 创建表
```
python manage.py makemigrations
python manage.py migrate
```
> 启动django程序
```
python manage.py  runserver 0.0.0.0:80
```
> 注册后激活用户
* 修改JamesOps数据库中UserInfo表中的active的字段值为1，0为禁止登录，1为允许登录。