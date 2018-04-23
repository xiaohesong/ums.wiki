## 部署React App.

- ### 第一种方法
#### 服务器

1. 配置`nginx`
- 安装

```shell
sudo apt-get update
sudo apt-get install nginx
```
- 配置
```shell
# sudo vim /etc/nginx/sites-available/default
server {
    listen 80 default_server;
    server_name YOUR-SERVER-NAME;
    location / {
        proxy_pass http://localhost:3000; #or any port number here
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}

```

- 重启
```shell
sudo service nginx reload
sudo service nginx restart
```
2. 项目

- 启动
```shell
npm install
npm start
```

这个时候输入你的`ip`,就可以访问你的项目了.不过关闭服务器之后,`3000`端口就停了.这个问题可以使用`pm2`解决.
```shell
sudo npm install pm2 -g
pm2 start npm -- start
```
这样也可以启动,在后台运行.
`pm2`的命令:
```shell
pm2 list all
pm2 stop all
pm2 start all
pm2 delete <name|id>
```

[部署参考](https://stackoverflow.com/questions/44278748/how-to-deploy-create-react-app-on-digital-ocean)

ps: 总感觉这个部署方案有些low,到时改进吧

### `pm2`改进

- [可以设置package.json的scripts](https://react-server.io/docs/guides/production)
- [How to get "create-react-app" to work with your API](https://www.fullstackreact.com)

### 上面的应该是没有压缩的

1. [参考这个试试](https://github.com/tuchk4/awesome-create-react-app#create-react-app-general-resources)


- ### 第二种方法
1. `npm run build`
2. `nginx`配置
```shell
server {
    listen 7878;
    server_name 127.0.0.1;
    root /home/issue/workspace/ums/build;
    location / {
      try_files $uri /index.html;
      add_header   Cache-Control no-cache;
      #expires      1d;
    }
}
```
部署build之后的[参考这里](https://www.peterbe.com/plog/how-to-deploy-a-create-react-app)
很简单,找个服务器(`nginx`或者`apache`)去跑静态资源, 也可以放在cdn上面跑.


#### 移除可读性源码
- `create-react-app`默认会携带源码(可读性的源码)。可以去除。
[gaearon-commented](https://github.com/facebook/create-react-app/issues/4226).安装下工具，删除`map`源码就好。
```shell
npm install rimraf -D
```

```package.json
"scripts": {
...
"postbuild": "rimraf build/**/*.map",
}
```

然后在`build`之后删除这个就好了`npm run postbuild`。

- GENERATE_SOURCEMAP

上面的方法引入了库，其实看脚手架源码，可以发现有一个变量的，[shouldMapSource config GENERATE_SOURCEMAP](https://github.com/facebook/create-react-app/blob/master/packages/react-scripts/template/README.md#advanced-configuration)
直接配置文件里`GENERATE_SOURCEMAP=false`就可以了。