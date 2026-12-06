---
title: "Koreader Setup"
date: 2026-10-06T14:47:16+08:00
lastmod: 2026-10-06T14:47:16+08:00 #更新时间
authors: ["zwyyy456"] #作者
categories: [""]
tags: ["kindle", koreader"]
series: []
description: "" #描述
weight: # 输入 1 可以顶置文章，用来给文章展示排序，不填就默认按时间排序
slug: ""
draft: false # 是否为草稿
comments: true #是否展示评论
showToc: true # 显示目录
TocOpen: true # 自动展开目录
hidemeta: false # 是否隐藏文章的元信息，如发布日期、作者等
disableShare: true # 底部不显示分享栏
showbreadcrumbs: false #顶部显示当前路径
---


1. 将根目录设置为 /mnt/us/documents
2. 修改 fontlist.lua，启用 STSongMedium（kindle 自带的宋体），禁用一堆乱七八糟的字体，保留 Noto Sans、Noto Serif、NotoSansCJKsc、DroidSansMono，删除那些奇怪的 Noto 衍生字体。
3. 禁用插件：扳手图标 - 更多工具 - 插件管理，禁用 KOReader HTTP 调试器、OPDS、SSH、Wallabag、书籍快捷方式、云存储 +、从剪贴板生成二维码、保持活动状态、压缩文件查看器、导出高亮（已过期）、文本编辑器、新闻下载器、日语支持、时间同步（关闭后可以用 kindle 官方设置的时间）、电量统计、系统统计、终端模拟器、自动翻页、自动背光（普通版 kindle 没有传感器）、自动色温和夜间模式、自动节电、视觉扩展器、进度同步、阅读计时器
4. 设置通用配置文件：字体设置为 STBShusong，大小设置为 24，扳手图标 - 配置文件，使用当前书籍设置新建，配置文件名称命名为 epub
5. 设置图标 - 屏幕 - 壁纸 - 在休眠屏幕上显示书籍封面
6. 设置图标 - 手势 - 翻页，开启翻页动画
7. 进入文件浏览器，点击 保险箱图标 - 显示模式，设置为图片封面网格，初始界面，设置为最近阅读（这样每次打开 koreader 会直接打开上一次阅读的书籍）