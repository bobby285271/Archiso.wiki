# 安装指南
建议按照 ArchWiki 上的 [安装指南](https://wiki.archlinux.org/index.php/Installation_guide) 和 [建议阅读](https://wiki.archlinux.org/index.php/General_recommendations) 的指示进行系统安装。下面仅提供一些***补充信息***。

## 安装前的准备

### 连接到因特网
配置网络可直接使用 NetworkManager。

### 建立硬盘分区
我保证我保证... 下一个版本肯定会有 GParted...

## 安装
### 选择镜像
可以使用官方的 [软件源生成器](https://www.archlinux.org/mirrorlist/?country=CN&protocol=https) 生成的 `mirrorlist`。

### 安装基本系统
可以将想装的软件一并写进命令中，例如这样子：
```plain
# pacstrap -i /mnt base base-devel plasma-workspace plasma-desktop xorg-server xorg-xinit \
vlc plasma-nm spectacle konsole dolphin kate gwenview plasma-pa breeze-gtk plasma-browser-integration ark kwalletmanager powerdevil \
sddm-kcm fcitx-im kcm-fcitx neofetch archiso xdg-user-dirs git wget aria2 firefox-i18n-zh-cn code virtualbox grub efibootmgr intel-ucode bind-tools \
adobe-source-sans-pro-fonts adobe-source-serif-pro-fonts adobe-source-han-sans-cn-fonts adobe-source-han-serif-cn-fonts ttf-liberation ttf-dejavu ttf-inconsolata
```

这样子就安装了（第一行内容）最小化的 KDE Plasma 桌面环境、（第二行）常用的 KDE 应用程序、（第三行）登录管理器（别忘了稍后设置 SDDM 开机启动）、引导器、Firefox 和基本的本地化支持，以及（第四行）常见字体。

## 配置系统
### 网络
直接使用 NetworkManager 就好了，如果你按照上面的步骤安装了 `plasma-nm`，NetworkManager 应该已经安装妥当了，直接启用 NetworkManager 即可。

```plain
# systemctl enable NetworkManager
```

在控制台下配置 NetworkManager，使用 `nmtui` 命令。在桌面下配置 NetworkManager，直接点击系统托盘中的「网络」按钮即可。

### 安装引导程序
其实就两条命令的事，BIOS 模式：
```plain
# grub-install --target=i386-pc /dev/sdX
# grub-mkconfig -o /boot/grub/grub.cfg
```

UEFI 模式（**按照实际情况将 `esp` 替换为 `/boot` 或 `/boot/efi`**）：
```plain
# grub-install --target=x86_64-efi --efi-directory=esp --bootloader-id=GRUB
# grub-mkconfig -o /boot/grub/grub.cfg
```

## 系统管理
### 用户和用户组
要新增一个用户（以 `bobby285271` 为例）：
```plain
# useradd -m -g users -G wheel -s /bin/bash bobby285271
# passwd bobby285271
```

要给这个用户提权：
```plain
# EDITOR=nano visudo
```

反注释这一行：
```plain
%wheel ALL=(ALL) ALL
```

## 图形界面
### 显示服务
开机启动 SDDM：
```plain
# systemctl enable sddm
```

若希望将 SDDM 的主题设置为 Breeze，编辑 `/etc/sddm.conf`：
```plain
[Theme]
Current=breeze
CursorTheme=breeze_cursors
```