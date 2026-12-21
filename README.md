# 马原期末冲刺 85+

> 把马原，打成一场能赢的期末。

三合一纯静态马原复习站：**互动背诵卡 + 像素 RPG + 明日方舟风战术终端**。纯 HTML / CSS / JavaScript，无构建步骤、无后端、无外部依赖，可离线使用。

**在线入口：** <https://gzg214.github.io/mayuan-85/>

![方舟战术终端预览](mayuan_arknights_preview.png)

## 三种模式

| 模式 | 文件 | 适合什么时候用 |
| --- | --- | --- |
| 互动背诵卡手册 | [`mayuan_6day_review.html`](mayuan_6day_review.html) | 先系统过一遍：6 天计划、5 页核心 + 12 页补充背诵卡、计算题特训、速记技巧与易混对比 |
| 马原勇者闯关记 | [`mayuan_rpg.html`](mayuan_rpg.html) | 想边玩边背时：经典像素 RPG、按 Day 1–Day 6 闯关、商店、错题复仇本、徽章 |
| 马原战术终端 | [`mayuan_arknights.html`](mayuan_arknights.html) | 想冲刺刷题时：35 道题、6 个关卡、阿米娅 / 凯尔希双副官、精英晋升、采购补给、错题复盘、8 枚蚀刻章 |

三个页面顶部都有互相跳转的入口；也可以从仓库首页 [`index.html`](index.html) 三选一进入。

## 本地运行

直接双击打开 `index.html`（或任意一个 HTML）即可，无需安装任何东西。也可以在当前目录启动一个本地静态服务器：

```bash
python -m http.server 8000
# 然后打开 http://localhost:8000/
```

> 请保留 `assets/` 文件夹和 HTML 的相对位置，否则方舟战术终端的背景与官方立绘无法显示。

## 数据与存档

- 全部进度保存在**当前浏览器本地**（`localStorage`；方舟版的自定义立绘使用 `IndexedDB`），不会上传到服务器。
- 三个模式的进度各自独立；通过 GitHub Pages 访问与之前用本地文件打开时属于不同来源，存档通常不会自动迁移。
- 清理浏览器站点数据、换浏览器或换设备后，存档不会跟着走。

## 方舟官方立绘

方舟战术终端内置了明日方舟官方原版美术素材，全部离线读取 `assets/`：

- 看板：阿米娅 E0 / E1 / E2 三套官方立绘；凯尔希 E0 → E2 官方立绘（E1 沿用 E0，和游戏一致）
- 战斗位 / 关卡位：阿米娅、凯尔希官方头像 + 碎骨、梅菲斯特、爱国者、霜星、塔露拉、特雷西斯 6 位 Boss 的官方头像
- 素材抓取自 [PRTS Wiki](https://prts.wiki/) 的官方游戏文件页，文件名、原始链接与 SHA-256 见 [`assets/official_portraits_sources.json`](assets/official_portraits_sources.json)
- 版权归上海鹰角网络科技有限公司所有；本项目仅用于个人学习复习，请勿商用或传播素材

AI 生成的旧人物 / Boss 图已移除，仅保留一张不含人物的通用大厅背景 `assets/bg_command.jpg`。

## 目录结构

```text
.
├── index.html                       # 三合一入口页
├── mayuan_6day_review.html          # 互动背诵卡手册
├── mayuan_rpg.html                  # 马原勇者闯关记（像素 RPG）
├── mayuan_arknights.html            # 马原战术终端（方舟版）
├── mayuan_arknights_preview.png     # 方舟版桌面预览图
├── README.md
├── .nojekyll                        # 让 GitHub Pages 原样发布静态文件
└── assets/
    ├── bg_command.jpg               # 通用大厅背景
    ├── amiya_e0.webp / amiya_e1.webp / amiya_e2.webp
    ├── kaltsit_e0.webp / kaltsit_e2.webp
    ├── amiya_avatar.png / kaltsit_avatar.png
    ├── boss_skullshatterer.png / boss_mephisto.png / boss_patriot.png
    ├── boss_frostnova.png / boss_talulah.png / boss_theresis.png
    └── official_portraits_sources.json
```

## 声明

本项目是个人期末复习用的非商业粉丝项目，与鹰角网络、明日方舟官方无关。除方舟官方美术素材（版权归鹰角网络所有）外，页面代码与复习内容仅供学习交流使用。
