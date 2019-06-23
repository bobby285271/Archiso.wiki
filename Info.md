# 镜像详情

普通用户请在下载镜像前仔细阅读前两节内容（「软件包」、「用户」）。

## 软件包
安装镜像提供：
* 官方 [Archiso](https://git.archlinux.org/archiso.git) 搭载的所有软件包。
* 最小化的 KDE Plasma 桌面环境及常见开源驱动程序。
* Firefox 浏览器、NetworkManager 网络管理、Fcitx 输入法框架。
* 基本中文支持。

查阅 [镜像软件包配置文档](https://github.com/bobby285271/Archiso/blob/master/packages.x86_64)（`packages.x86_64`）以了解更多。

## 用户
安装镜像提供 `archiso` 普通用户（TTY 1 自动登录 Plamsa 会话）和 `root` 管理员账户，**均没有设置密码**。

为了方便您安装 Arch Linux，系统启动后建议在 TTY 2-6 使用 `root` 账户登录并用 `passwd` 设置一个密码，随后即可在 TTY 1 下用 `su` 切换到管理员用户。

## 如何构建

### 开始

请确保你在使用 Arch Linux 且安装了 `archiso` 软件包。

> 以下所有命令都请使用管理员账户（`root`）执行。

将本项目仓库克隆到本地：
```plain
# git clone https://github.com/bobby285271/Archiso.git
```

### 个性化定制（可选）
执行 `cd Archiso/` 进入工作目录，随后进行个性化定制，详情请查阅 [ArchWiki](https://wiki.archlinux.org/index.php/Archiso)（建议阅读英文版本）。

三个文件是很关键的，一个是 `packages.x86_64` 可用于修改软件包信息，一个是 `airootfs/root/customize_airootfs.sh` 可用于进行额外的配置，还有一个是 `build.sh` 用于最终的镜像生成。

例如你希望 NetworkManager 开机启动，你就把 `systemctl enable NetworkManager` 加入 `airootfs/root/customize_airootfs.sh`，如果你发现加进去的命令没起作用，看看 `build.sh` 是否执行了覆盖有关配置的命令。

值得一提的是，`airootfs/etc/` 中的内容将会被拷贝到最终镜像启动后的 `/etc/` 目录中（如果由同名文件，就会被覆盖掉）。`airootfs/usr/` 等等同理（当然默认是没这个目录的，你可以自己建一个），可用于放置自己修改过的各类应用程序的配置文件。例如你希望 Live 系统中的 `/etc/sddm.conf` 是怎么样的，你就新建一个 `airootfs/etc/sddm.conf` 文件，填入你的内容，设置正确的文件权限即可。

### 构建
接下来运行构建脚本：
```plain
# ./build.sh -v
```

如果一切顺利，构建完成后可以在 `out/` 目录找到生成的镜像文件。

### 意外排除
如果你没有见到 `out/` 目录，意味着构建失败了，看看网络是否有问题。如果没有，重启系统，将 `work/` 目录删了，再来一次。

确保你的系统所有软件包都是最新的，如果确认是 Arch Linux 的问题，就向 Arch Linux 反馈问题，如果确认是我的配置档出现了问题，可以在贴吧找 @bobby285271，或在这里开 Issue。

祝一切顺利！