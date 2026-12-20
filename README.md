# 签章台 · SealDesk

给 PDF 盖**真数字签名**的 Windows 桌面软件 —— 不是「贴一张图」那种假章：
签完之后文件被改动**任何一个字节**都会被验出来，软件内置验签。
全程本机运行：不联网、不需要服务器、不收月费。

![整窗界面](images/shot_带缩略图_全窗.png)

## 能做什么

- **印章库 · 章型预设**：公章 40×40 mm、合同 / 财务专用章 42×42 mm、人名方章 18×18 mm，也支持自定义宽高
- **单页签 / 多页签**：盖 1 页、所有页或指定页（如 `1,3,7-9`）
- **多章签**：一份文件同时盖多个不同的章（多图层），一次保存合并写出
- **关键字定位**：输入「盖章处」之类词，自动找到位置把章摆过去，全文一次盖多处
- **骑缝签**：一枚章按页切条，每页一条独立签名，多页拼起来接缝对得上
- **批量签署**：一次选多份 PDF，同一套参数全部签完，可自动验签并生成处理报告
- **验签**：任意已签名 PDF，点一下就知道有没有被改过、谁签的、什么时候签的

![印章库](images/shot_印章库下拉.png)
![添加印章](images/shot_添加印章窗.png)

## 下载

最新版本：**v0.4.0**（2026-12-15）

三种形态，功能完全一样，任选一种：

| 形态 | 文件 | 大小 | 怎么用 |
|---|---|---|---|
| 安装包 | [SealDesk-Setup-0.4.0.exe](https://github.com/cannonpao/sealdesk/releases/download/v0.4.0/SealDesk-Setup-0.4.0.exe) | 66.88 MB | 装到本机，有开始菜单项，可从「应用」里卸载 |
| 单文件便携版 | [SealDesk-Portable-0.4.0.exe](https://github.com/cannonpao/sealdesk/releases/download/v0.4.0/SealDesk-Portable-0.4.0.exe) | 66.60 MB | 双击即用，不安装；不想要了直接删文件 |
| 免安装 zip | [SealDesk-0.4.0-x64.zip](https://github.com/cannonpao/sealdesk/releases/download/v0.4.0/SealDesk-0.4.0-x64.zip) | 104.03 MB | 解压到任意目录，进目录运行 exe |

- **GitHub Releases**：<https://github.com/cannonpao/sealdesk/releases>
- **百度网盘（备用下载）**：<https://pan.baidu.com/s/5JR3ZFjRdOO1c2FaHI9OBWw> —— 文件夹「SealDesk签章台」，永久有效

> Windows 首次运行可能弹「Windows 已保护你的电脑」：点「更多信息 → 仍要运行」。

## 使用前请先知道

- **签名证书是本机自签的** —— 能证明「签完之后没被改过」，但**不具备对外法律效力**。要在对外场合生效，需换成 CA 签发的证书。
- **exe 未做代码签名**，首次运行 Windows 会弹「未知发布者」提示，属正常现象。
- **没有时间戳（TSA）**：签名时间取本机时间。
- **扫描件没有文字层**：关键字定位找不到东西，需要手动拖章框。
- **自动更新尚未接通**：有新版本请手动下载安装；覆盖安装不影响印章库与设置（数据目录 `%APPDATA%\SealDesk\`）。
- 骑缝章的位置按参数计算（起止页、占比、边距），不能在页面上拖框。

## 最近更新 · v0.4.0

- 章型成为印章自己的属性 —— 四档预设：公章 40×40 mm、合同 / 财务专用章 42×42 mm、人名方章 18×18 mm、自定义（自填名称与宽高）
- 添加印章时一次填完名称、章型、宽高
- 点章只选中不建图层，点 PDF 页面才落层；Esc 或鼠标右键取消选中
- 确认框统一为应用内样式（删印章、删图层、拖图入库、关窗提醒）
- 单份签署「另存为」默认落在源 PDF 所在文件夹；缩略图栏收起按钮更醒目

完整说明见 [v0.4.0 更新说明](https://github.com/cannonpao/sealdesk/releases/tag/v0.4.0)，更早版本见 [CHANGELOG.md](CHANGELOG.md)。

## 更多截图

| 批量签署 | 验签 |
|---|---|
| ![批量签署](images/shot_抽屉_批量.png) | ![验签](images/shot_抽屉_验签.png) |

## 问题反馈

请到 [Issues](https://github.com/cannonpao/sealdesk/issues) 反馈问题，附上复现步骤和截图。

---

本仓库仅用于发布与问题反馈，不包含软件源代码。