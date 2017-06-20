创建centos 系统

`centos 7`

检查python -V 版本

`python 2.7 +`

检查git版本

`git --version`

安装git

`yum -y install git`

克隆文件镜像

`git clone https://github.com/janeczku/calibre-web.git`

安装pip包

`yum -y install python-pip`

创建书籍存放数据库

`mkdir /home/calibrelib/`

`chmod 777 /home/calibrelib/`

上传 /home/calibrelib/metadata.db
metadata.db需要calibre软件生成数据库。并包含图书文件，自动化需要继续研究。

进入：git文件目录
安装依赖插件

`pip install -r requirements.txt`

运行程序

`python cps.py`
或者

`nohup python cps.py`

后台运行：

`python cps.py&`

`http://localhost:8083 `
或者http://localhost:8083/opds


设置metadata.db 目录并保存（游客访问更新需要重启）
填入：/home/calibrelib/
登录用户名：admin
登录密码：admin123

配置nginx服务或根据域名新建

`vi /etc/nginx/conf.d/default.conf`

写入：

`	upstream calibre {`
	    `server  127.0.0.1:8083;`
	`}`
	`server`
	`{`
	    `listen       80;`
	    `server_name  book.xxxxx.com;`
	    `location / {`
	        `proxy_pass http://calibre;`
	        `proxy_redirect off;`
	        `proxy_set_header Host $host;`
	        `proxy_set_header  X-Forwarded-For $proxy_add_x_forwarded_for;`
	        `proxy_set_header  X-Scheme $scheme;`
	    `}`
	`}`

执行命令（解决centos 7 nginx 反向代理502 问题）

`yum -y install policycoreutils-python`
`sudo cat /var/log/audit/audit.log | grep nginx | grep denied | audit2allow -M mynginx`
`sudo semodule -i mynginx.pp`

搞定，502请滚粗……
访问配置域名的80端口测试

重启nginx

`/etc/nginx/sbin/nginx -c /alidata/server/nginx/conf/nginx.conf`

配置自动后台运行python程序

`vi /etc/systemd/system/cps.service`

写入：

`		Description=Calibre-web`

		`[Service]`
		`Type=simple`
		`User=root`
		`ExecStart=/usr/bin/python  /root/calibre-web/cps.py`

		`[Install]`
		`WantedBy=multi-user.target`

开启系统服务:

`sudo systemctl enable cps.service`

启动系统服务：

`systemctl start cps.service`
重启系统服务：

`systemctl restart cps.service`
查看系统服务状态：

`systemctl status cps.service`

强制重启nginx 测试。

`pkill nginx && service nginx restart`

修改ssh密码：

`passwd root`

设置游客默认语言
修改管理员密码




