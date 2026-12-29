# microfilm · 菲林视野

把散落在相册里的照片排成一卷胶片。给每一帧写上几句话，画一笔，贴上表情，再把整卷故事分享给朋友。

**[下载 Windows 版 microfilm.exe](https://github.com/if-endless/microfilm-releases/releases/latest/download/microfilm.exe)**　·　[更新记录与历史版本](https://github.com/if-endless/microfilm-releases/releases)　·　[最新版本校验值](https://github.com/if-endless/microfilm-releases/releases/latest/download/SHA256SUMS.txt)

| 平台 | 下载和使用 |
| --- | --- |
| Windows 64 位 | 便携版。把 `microfilm.exe` 保存到自己可写的文件夹，双击运行，无需安装 Python。 |
| Android | 需求设计阶段，尚未发布 APK。正式版将通过本页提供。 |

这里是官方软件下载仓库。源码保持私有。GitHub 自动生成的 **Source code** 压缩包仅包含本仓库的说明文件。请在版本页的 **Assets** 中选择与设备对应的程序。

## 做出第一卷

1. **导入照片**　选择文件夹、多张图片或一张照片。调整每行张数、画幅和正负片模式。
2. **整理胶卷**　拖动换位，滚轮放大，按 F11 全屏。选中后按 Delete 从本卷移除，按 Ctrl + Z 恢复。原照片保留。
3. **写字和涂鸦**　双击照片，为文案和边字分别选择字迹，添加涂鸦和贴纸。
4. **挑选画风**　在「个性化」里选经典胶卷或十种手绘风格，搭配片基颜色、暗盒与卷尾。
5. **导出**　选择 JPG、PNG 或 TIF，确认输出文件名与原图不同，再点击「生成整卷」或「生成胶片」。退出或升级前请先导出，Windows 版不会自动保存编辑草稿。

## 更新 Windows 版

从 1.2.0 起，默认在启动后自动检查 GitHub 上的 Windows 正式版。点左下角齿轮「设置」可以手动检查更新，也可以关闭启动检查。

发现新版后，点击「下载更新」并确认。程序将校验文件大小和 SHA-256。成功后可点击「立即重启」，或继续编辑，在正常退出时替换并重新启动。正在导出时请先等待导出完成。

如果使用 1.1.2 等旧版，首次升级需要从本页下载。网络受限、目录只读或自动更新失败时，可关闭程序，将新版保存到可写目录并重新打开。下载页提供的 SHA256SUMS.txt 可用于核对文件。在文件所在目录运行以下 PowerShell 命令，对照两者的哈希值。

```powershell
Get-FileHash .\microfilm.exe -Algorithm SHA256
```

## 隐私与反馈

照片在本机处理，无需登录。检查和下载更新时会访问 GitHub，不上传照片、路径或标注。断网时仍可编辑和导出。Windows 版「设置」中可通过微信联系作者，也可自愿捐赠。捐赠不影响任何功能。
