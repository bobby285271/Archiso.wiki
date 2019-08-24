# 新闻
## 镜像信息、软件包配置档、镜像获取方式调整
> Bobby Rong 发布于 2019.08.16。

2019.08.16 已经上传，从这一版本开始，镜像信息调整如下：
```
iso_name=dasyatis
iso_label="DASYATIS_$(date +%Y%m)"
iso_publisher="Bobby Rong <rjl931189261@126.com>"
iso_application="Arch Linux live/rescue CD, featuring the XFCE desktop."
iso_version=$(date +%Y.%m.%d)
```

本镜像搭载 Xfce 4.14 桌面，需要注意的是登录管理器仍为 SDDM，搭载的图形化文本编辑器为 Xed。软件包配置档调整请查看 [这个文件](https://github.com/bobby285271/Archiso/edit/master/packages.x86_64)。早期版本使用的配置档文件已经被移动到 `legacy` 分支。

后期镜像不再主动提供百度网盘下载方式，有需要的用户可以发送邮件到 `linux@bobby285271.top` 或新建 Issue 索要。

## 默认桌面环境调整
> Bobby Rong 发布于 2019.08.10。

[XFCE](https://xfce.org/) 4.14 版本已经进入 [Pre 3 阶段](https://simon.shimmerproject.org/2019/07/31/xfce-4-14pre3-released/)，这个版本中绝大部分组件已经迁移到了 GTK 3。

考虑到本项目成立的目的仅仅是让用户在一个更友好的环境下利用 ArchWiki 提供的方式安装 Arch Linux，而 XFCE 显然比 KDE Plasma 更为轻量。**从下一版本（XFCE 4.14 在 Arch Linux 中可用后择日发布）起，我们将会把 XFCE 作为我们的默认桌面环境。**

2019.08.10 将会是最后一个采用 KDE Plasma 桌面的镜像。具体软件包配置档和镜像信息变更情况另行通知。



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
```
iso_name=plasma
iso_label="PLASMA_$(date +%Y%m)"
iso_publisher="Bobby Rong <rjl931189261@126.com>"
iso_application="Arch Linux live/rescue CD, featuring the Plasma desktop."
iso_version=$(date +%Y.%m.%d)
```