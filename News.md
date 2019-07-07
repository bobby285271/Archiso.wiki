# 新闻

## 用户信息、软件包配置档调整
> Bobby Rong 发布于 2019.07.07。

2019.07.06 因可用性测试推迟发布，版本号变更为 2019.07.07。从这一版本开始，用户信息调整如下：
* 普通用户 `live`，密码 `live`（TTY 1 自动登录并进入 Plasma 会话）。
* 管理员账户 `root`，密码 `root`。

从这一版本开始，软件包配置档新增以下软件包：`ttf-inconsolata`。

## 项目主页调整
> Bobby Rong 发布于 2019.07.02。

从即日起项目首页调整为 https://archiso.bobby285271.top/ 且不再设置独立的下载页。

## 镜像信息调整
> Bobby Rong 发布于 2019.06.23。

2019.06.22 已经上传，从这一版本开始，镜像信息调整如下：
```plain
iso_name=plasma
iso_label="PLASMA_$(date +%Y%m)"
iso_publisher="Bobby Rong <rjl931189261@126.com>"
iso_application="Arch Linux live/rescue CD, featuring the Plasma desktop."
iso_version=$(date +%Y.%m.%d)
```