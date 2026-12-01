# 安装

```
git clone https://github.com/BlockG-ws/wps-office-2019-global-portable-pkgbuild
makepkg -si
```

# 从文件管理器打开文档

首次启动时，请在 Portable 的权限对话框中允许文件转发。

已运行的 WPS 也使用启动时的权限。安装更新后，保存文档并退出 WPS，
然后重新打开。如果之前拒绝过文件转发，可以运行以下命令重置权限，
下次启动时重新授权：

```sh
PORTABLE_CONF=com.wps.Office portable --revoke-permissions
```

#  特别感谢

- [AUR (en) - freetype2-wps](https://aur.archlinux.org/packages/freetype2-wps)

- [portable-arch/x86_64/wps-office-365-portable at master · Kraftland/portable-arch](https://github.com/Kraftland/portable-arch/tree/master/x86_64/wps-office-365-portable)

- 蓝色大肥鱼和鸡皮踢
