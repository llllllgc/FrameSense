<img src="docs/images/icon.png" width="80" alt="识框应用图标">

# 识框 · FrameSense

识框是一款适用于 macOS 和 Windows 的免费离线照片拼贴工具。导入一张照片，就能把它放进相机屏幕、排成电影三联，或配上从画面中提取的色卡。

**[下载 Mac 版](https://github.com/llllllgc/FrameSense/releases/download/v0.3.0/FrameSense-0.3-macOS-arm64.dmg)**　·　**[下载 Windows 版](https://github.com/llllllgc/FrameSense/releases/download/v0.3.0/FrameSense-0.3-Windows-x64-Setup.exe)**　·　[查看 0.3 版本说明](https://github.com/llllllgc/FrameSense/releases/tag/v0.3.0)

![识框 0.3 工作台，左侧选择模板，中间预览云南晨雾与尼康 Z8 的上下双联，右侧调整构图](docs/images/workspace.jpg)

## 同一张照片，三种拼贴效果

| 上下双联 | 电影三联 | 摄影色卡 |
| :---: | :---: | :---: |
| ![上方是虚化背景中的尼康 Z8，下方是晨雾中的村落](docs/images/diptych.jpg) | ![从同一张照片中截取山脊、村落和田野，排成三幅横画面](docs/images/cinema.jpg) | ![米白相纸下方排列从照片中提取的色块](docs/images/palette.jpg) |
| 在机背屏幕和原片之间呼应构图 | 用不同取景串起远景和细节 | 用画面里的颜色搭配相纸 |

以上成片均由识框 0.3 导出。左侧还有 **左右双联、虚化悬浮、相机胶片、宽幅胶卷、相纸留白**，共 8 种模板。切换模板时，缩略图和画布都会使用你导入的照片。

## 三步完成一张拼贴

1. **导入照片**　把一张 JPG、PNG 或 HEIC 拖入窗口，或点击「导入照片」。照片在本机处理。
2. **选择模板**　点击左侧缩略图即可预览。需要调整构图时，在右侧选择 3:4、4:5、1:1、9:16 或原图比例。底部缩放只影响预览。
3. **导出照片**　点击右上角「导出」，选择 JPEG 或 PNG，长边可选 2048 或 4096 像素。请另存成片，保留原图。

> 0.3 每次处理一张照片，关闭窗口或换图前请先导出。当前版本不会自动保存草稿。

## 把照片放进相机屏幕

选择任意相机拼贴模板，点击右侧的机身名称即可打开相机库。安装包内置 **11 个品牌、99 款机型，其中 84 款微单**。松下 S9 和 GH7 还可以切换到侧翻屏造型。

![相机库勾选「仅看微单」并筛选索尼，右侧实时预览 α7C II 的拼贴效果](docs/images/cameras.jpg)

- **找机型**　按品牌筛选，或输入型号和别名，如 `A7M4`、`Z6III`。如果照片的 EXIF 型号与机身库匹配，打开「全部」时会优先显示拍摄机型。
- **试构图**　单击机身看预览，双击或点击「使用机身」确认。想让屏幕突出远处的建筑，同时保留下方的全景，可以点击「单独调整取景」，放大并移动屏幕内的照片。
- **用自己的机身**　点击「自定义机身」，导入从正后方拍摄的机身透明 PNG，拖框标出屏幕区域。自定义机身仅在本次运行期间可用。

支持尼康、索尼、佳能、富士、松下、徕卡、哈苏、奥林巴斯、适马、大疆和影石。

## 安装与快捷键

| 平台 | 安装方式 | 导入 / 导出 | 撤销 / 重做 |
| --- | --- | --- | --- |
| macOS 14 及以上 · Apple 芯片 | 打开 DMG，将「识框」拖入「应用程序」 | ⌘O / ⌘E | ⌘Z / ⇧⌘Z |
| Windows 10/11 · x64 | 运行 EXE 安装向导，从开始菜单打开「识框」 | Ctrl+O / Ctrl+E | Ctrl+Z / Ctrl+Y |

当前版本为 0.3 试用版。Mac 版使用本地临时签名，未经公证。Windows 版未签名。安装前可用 [SHA-256 校验文件](https://github.com/llllllgc/FrameSense/releases/download/v0.3.0/SHA256SUMS.txt) 核对下载内容。

## 版本更新与反馈

- [查看全部版本](https://github.com/llllllgc/FrameSense/releases) · [查看更新日志](CHANGELOG.md)
- [提交问题或功能建议](https://github.com/llllllgc/FrameSense/issues/new) · [查看已有反馈](https://github.com/llllllgc/FrameSense/issues)

反馈时请附上系统版本、识框版本、模板名称和复现步骤。这里的讨论公开可见，请先遮挡截图中的私人信息。

## 关于此仓库

识框免费使用，采用闭源开发。这里提供安装包、使用说明和更新记录。请下载 **DMG** 或 **EXE**。GitHub 自动生成的 Source code 压缩包只包含下载页文档和图片，不能安装应用。

摄影作品、机身图片及各品牌商标归各自权利人所有。第三方组件遵循各自的许可协议。如有素材相关问题，请通过 [Issues](https://github.com/llllllgc/FrameSense/issues) 联系维护者。
