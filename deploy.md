### 提交代码
```bash

git push origin HEAD:refs/for/<branch>

```


### 开发环境部署

```bash
fis3 release -wL -d ../release_path
npm run dev

```

### 测试环境发布
* 登录服务器
* 切换www用户
* 切换web目录
* 拉取分支代码
* 退出
* 切换跟目录
* 切换root用户
* 执行打包脚本

```bash
su www
cd web

git pull
exit
sudo su -

fdl test install



```
### 生产环境部署

```bash
fdl web0 install

```