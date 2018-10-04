## 模块

Nginx 通过配置文件将客户端请求映射到一个 **location block**（location 是 Nginx 配置中的一个指令，用于 URL 匹配），而在这个 **location** 中所配置的每个指令将会启动不同的模块去完成相应的工作。

- **核心模块**：HTTP 模块、 EVENT 模块和 MAIL 模块
- **基础模块**： HTTP Access 模块、HTTP FastCGI 模块、HTTP Proxy 模块和 HTTP Rewrite模块，
- **第三方模块**：HTTP Upstream Request Hash 模块、 Notice 模块和 HTTP Access Key模块。

## Ubuntu的安装目录

- 配置文件在`/etc/nginx`下，并且每个虚拟主机已经安排在了`/etc/nginx/sites-available`下
- 程序文件在`/usr/sbin/nginx`
- 日志放在了`/var/log/ngin`x中
- `/etc/init.d/`下创建了启动脚本`nginx`
- 虚拟主机的目录设置在了`/var/www/nginx-default` **(有的版本默认的虚拟主机的目录设置在了`/var/www`, 请参考`/etc/nginx/sites-available`里的配置)**

## 启动

```sh
sudo /etc/init.d/nginx start
```

## 常用命令

|              命令 | 用法                      |
|------------------:|:--------------------------|
|        `nginx -t` | 检查 `nginx.conf`配置文件 |
| `nginx -s reload` | 重启                      |
|   `nginx -s stop` | 停止                      |
