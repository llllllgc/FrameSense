<img src="docs/images/icon.png" width="80" alt="识框应用图标">

# 识框 · FrameSense

把一张风景照放进相机屏幕，把一次旅行排成一卷胶片，或用几百张照片拼出这一年。识框是一款免费的桌面拼贴工具，照片和视频在本机处理。

[识框官网](https://framesense.lumeve.top/)　·　**[下载 macOS 版 · Apple 芯片](https://github.com/llllllgc/FrameSense/releases/download/v0.9.1/FrameSense-0.9.1-macOS-arm64.dmg)**　·　**[下载 Windows 版 · x64](https://github.com/llllllgc/FrameSense/releases/download/v0.9.1/FrameSense-0.9.1-Windows-x64-Setup.exe)**　·　[0.9.1 发行说明](https://github.com/llllllgc/FrameSense/releases/tag/v0.9.1)

![识框工作台与导出提示](docs/images/workspace-061.jpg)

## 选一款适合照片的模板

0.9.1 新增相机旋转与屏幕选区校准，支持胶片手账与九宫格有痕、无痕拆分。照片墙和像素年份可按照片数量自动排版并分批入场。电影三联可以用同一张照片的三个局部，也能分别放入三张照片。

| 上下双联 | 电影三联 | 摄影色卡 |
| :---: | :---: | :---: |
| ![上方是虚化背景中的尼康 Z8，下方是晨雾中的村落](docs/images/diptych.jpg) | ![从同一张照片中截取山脊、村落和田野，排成三幅横画面](docs/images/cinema.jpg) | ![米白相纸下方排列从照片中提取的色块](docs/images/palette.jpg) |
| 在机背屏幕和原片之间呼应构图 | 用不同取景串起远景和细节 | 用画面里的颜色搭配相纸 |

- **动态拼贴**　雨后花束、许愿喷泉、记忆之树、星夜烟火、初雪山巅、盛夏甜筒、冬日雪人、环绕蛋糕和赛车蛋糕支持画布文字编辑、渐变与自定义背景。
- **胶片日记**　从相机库的「胶片」分类选择 31 款胶卷或 3 款一次性相机。其中 28 款胶卷支持切换卷身、盒子和组合。可按卷长自动分卷，也可只用第一卷。7 种胶片版式支持整卷接触印样、一次性相机日记等排法。试试导入 20 张旅行照，每行放 5 张，配米白相纸。
- **像素年份**　批量导入照片，输入年份或数字，选择纯色、渐变或镂空。可调整数字大小和粗细，按色彩排列照片。镂空时，照片填在数字里，背景显示渐变色。
- **摄影参数**　按照片中可读取的 EXIF 信息显示机型、焦距、光圈、快门和 ISO。文字跟随机身方向横排或竖排，色卡可单独开关。

<img src="docs/images/film-061.jpg" width="500" alt="Kodak Ektar 100 胶卷拼贴示例">

## 三步完成拼贴

1. **导入素材**　将照片或视频拖入窗口，或点击「导入素材」。素材在本机处理。
2. **选择模板**　点击缩略图预览，在右侧选择 3:4、1:1、9:16、原图或自定义比例。「虚化悬浮」还可切换为自定义纯色背景。
3. **导出作品**　选择 JPEG、PNG 或动态效果或视频素材可用的 MP4。胶片日记可在版面中编辑署名。其他模板导出时可选文字或透明 PNG 水印，调整位置、大小和不透明度。视频格式及编码支持取决于系统。

相机拼贴、电影画幅、摄影边框和经典拼贴共 15 款模板支持视频。放入视频后会替代照片入场动画，最长 60 秒，多段以最短时长为准，使用首段原声。其余 18 款模板使用照片。

> 可在下次启动时继续上一次的本地草稿。请保留原片和原路径，完成后及时导出作品。

## 把照片放进相机屏幕

选择任意相机拼贴模板，点击右侧的机身名称即可打开相机库。可按品牌、机型或别名搜索，也可以只看微单。

![相机库勾选「仅看微单」并筛选索尼，右侧实时预览 α7C II 的拼贴效果](docs/images/cameras.jpg)

- **找机型**　按品牌筛选，或输入型号和别名，如 `A7M4`、`Z6III`、`GR4`、`遥控器`。如果照片的 EXIF 型号与机身库匹配，打开「全部」时会优先显示拍摄机型。
- **试构图**　单击机身看预览，双击或点击「使用机身」确认。想让屏幕突出远处的建筑，同时保留下方的全景，可以点击「单独调整取景」，放大并移动屏幕内的照片。
- **用自己的机身**　点击「自定义机身」，导入从正后方拍摄的机身透明 PNG，拖框标出屏幕区域。机身 PNG 和屏幕坐标会保存在本机。

支持尼康、索尼、佳能、富士、松下、徕卡、哈苏、奥林巴斯、适马、大疆、理光、影石、宾得、OM SYSTEM 和卡西欧，共 15 个品牌，174 款相机和 4 款带屏遥控器。

## 安装与快捷键

**升级到 0.9.1 可直接下载对应平台的完整安装包。** 后续有匹配的增量包时，在消息中心点击「立即更新」，下载完成后重启识框即可。

| 平台 | 安装方式 | 导入 / 导出 | 撤销 / 重做 |
| --- | --- | --- | --- |
| macOS 14 及以上 · Apple 芯片 | 打开 DMG，将「识框」拖入「应用程序」 | ⌘O / ⌘E | ⌘Z / ⇧⌘Z |
| Windows 10/11 · x64 | 运行 EXE 安装向导，从开始菜单打开「识框」 | Ctrl+O / Ctrl+E | Ctrl+Z / Ctrl+Y |

Mac 版使用本地临时签名，未经公证。Windows 版未签名。安装前可用 [SHA-256 校验文件](https://github.com/llllllgc/FrameSense/releases/download/v0.9.1/SHA256SUMS.txt) 核对下载内容。

## 保存与更新

- 导出成功后，点击提示中的按钮即可在文件夹中定位作品。胶片和照片墙仅使用照片。
- 打开「关于」手动检查更新。消息中心联网获取公告。手动检查更新会核对官网、GitHub 和当前平台的版本公告。
- [反馈问题](https://github.com/llllllgc/FrameSense/issues) 时请附上系统、应用版本和复现步骤。公开截图前请遮挡私人信息。

<details>
<summary>胶卷照片来源与许可</summary>

新增的 28 款胶卷包装使用 Film Packaging Archive 的扫描素材，详细来源及 MIT 许可随安装包提供。

以下六张照片由 El Grafo 拍摄，来源为 Wikimedia Commons。原图及抠图、裁切与缩放后的衍生图片均使用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)。应用的胶片选择器内可展开图片来源与许可。

| 素材及原图 | 透明图像素 |
| --- | ---: |
| [apx400](https://commons.wikimedia.org/wiki/File:Agfaphoto_APX_400_(new_emulsion)_135_film_cartridge_01.jpg) | 1693 × 2846 |
| [delta3200](https://commons.wikimedia.org/wiki/File:Ilford_Delta_3200_Professional_135_film_cartridge_01.jpg) | 1618 × 2826 |
| [ektar100](https://commons.wikimedia.org/wiki/File:Kodak_Ektar_100_135_film_cartridge_(01).jpg) | 1752 × 2283 |
| [panf50](https://commons.wikimedia.org/wiki/File:Ilford_Pan_F_Plus_50_135_film_cartridge_01.jpg) | 1597 × 2842 |
| [portra160](https://commons.wikimedia.org/wiki/File:Kodak_Portra_160_135_film_cartridge_(01).jpg) | 1267 × 2214 |
| [ultra400](https://commons.wikimedia.org/wiki/File:Kodak_Ultramax_400_135_film_cartridge.jpg) | 1263 × 2282 |

</details>

[查看更新日志](CHANGELOG.md)
