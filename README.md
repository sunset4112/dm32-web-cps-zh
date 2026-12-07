# DM-32UV 中文网页写频 (CPS) 与刷机工具

在线访问（请使用桌面版 Chrome 或 Edge，支持 Web Serial 串口直连）：

- 首页：https://wyb4112.github.io/dm32-web-cps-zh/zh/
- 中文网页刷机：https://wyb4112.github.io/dm32-web-cps-zh/zh/flash/
- 中文写频编辑器 (CPS)：https://wyb4112.github.io/dm32-web-cps-zh/zh/codeplug/
- Windows 离线便携包：[dm32-web-cps-flasher-zh-offline.zip](https://wyb4112.github.io/dm32-web-cps-zh/downloads/dm32-web-cps-flasher-zh-offline.zip)

## 当前内置中文固件（不含 AMBE 声码器，刷机时本地浏览器合并）

- **中文信道名版（去 NXDN/M17 · 3,869 汉字 · 20×20 抗锯齿）**：`2026.12.07-6a459d9f-zh-chname` (893664 B)
- **全数字模式中文版（全多模 · 20×20 抗锯齿菜单）**：`2026.12.07-6a459d9f-zh-full` (896336 B)

## 特性

- 完整简体中文 Web 刷机与写频界面
- Web CPS 原生支持 UTF-8 中文信道名、区域名与联系人名读写（每项最多 16 字节，即最多 5 个纯汉字）与 CSV 导入导出
- 配套固件优化为 `20×20 2bpp` 抗锯齿中文菜单与垂直居中对齐；中文信道名版额外内置全部 GB2312 一级汉字与高频地名二级字（共 3,869 字）

## 致谢与许可

- 上游固件：[donttellmeimcute/DM32-nxdn-p25](https://github.com/donttellmeimcute/DM32-nxdn-p25) (GPL-3.0-or-later) / [RadioFoundry](https://github.com/radiofoundry/radiofoundry) (MIT)
- 上游网页工具：[donttellmeimcute/dm32-web-cps-flasher](https://github.com/donttellmeimcute/dm32-web-cps-flasher) (MIT)
- 中文字体：Noto Sans CJK SC (OFL-1.1)
