# windos10 部署JamesOps
> 下载
* 下载git
```
https://github.com/git-for-windows/git/releases/download/v2.22.0.windows.1/Git-2.22.0-64-bit.exe
```
* 安装
略
* 下载JamesOps源码
```
git clone git@github.com:liudl240/JamesDjango.git
```
> 浏览器下载安装python3.65
* 下载链接
```
https://www.python.org/ftp/python/3.6.5/python-3.6.5-embed-amd64.zip
```
* 安装
略
> 安装python模块
```
pip install -r requirements.txt
```
> 下载安装docker
```
https://www.docker.com/
```
> 编辑docker-compose.yml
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
* cmd启动
```
docker-compose up -d
```
> 创建数据库
```
create database JamesOps default character set utf8 collate utf8_general_ci;
```
> 同步数据到数据库
```
python manage.py makemigrations
python manage.py migrate
```
> 启动django
```
python manage.py  runserver 0.0.0.0:80
```
> 注册后修改字段登录
```
修改JamesOps数据库中UserInfo表中的active的字段值为1，0为禁止登录，1为允许登录。
```