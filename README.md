# Clover Studio 工作室介绍页

Clover Studio（可萝工作室）的静态介绍网站，介绍四款信仰生活类应用：祷告簿、每日读经打卡、经文壁纸、圣洁之路。

纯静态单文件 HTML，无构建步骤、无外部依赖（字体使用系统 Songti / PingFang，图标为内联 SVG）。

## 本地预览

```bash
cd clover-studio
python3 -m http.server 3000
# 打开 http://localhost:3000
```

## 部署

已发布到 Vercel，根目录即站点根目录（`index.html`）。重新部署：

```bash
npx vercel --prod
```

## 目录

```
clover-studio/
├── index.html          # 整个站点（样式、内容、编辑/导出运行时都在里面）
├── assets/
│   ├── favicon.svg     # 站点图标
│   └── og-cover.svg    # 社交分享封面
└── README.md
```

## 页面内容

- 结构：品牌导航 → 主张（含三张经文卡片）→ 四款应用 → 关于工作室 → 联系 → 页脚。
- 每款应用包含：一句和合本经文、应用定位、平台与功能标签、真实可用入口。
- 公开入口：祷告簿（蒲公英分发页）、经文壁纸网页版；每日读经打卡与圣洁之路暂无公开下载入口，页面已如实标注“下载入口整理中”。

## 事实来源

页面上的功能描述均来自对应项目本身，未扩写：

| 应用 | 依据 |
| --- | --- |
| 祷告簿 | `../ruxiang`（Flutter / Android，祷告记录、分类、打卡与进展、云同步） |
| 每日读经打卡 | `../bible_reading_calendar`（Flutter / Android，读经日历与打卡） |
| 经文壁纸 | `../verse_wallpaper/README.md`（AI 生成背景 + 经文合成 1080×1920，Android 一键设壁纸，Web PWA） |
| 圣洁之路 | `../shengjie_zhilu`（README：“每日登记，靠着那加给我力量的”） |

联系方式：`clover.wang@qq.com`、GitHub [@clover2024](https://github.com/clover2024)。

## 页内编辑

页面内嵌了 HTML 编辑运行时，但**默认不显示**，公开访问时是一张干净网页。需要改文字时，在地址后面加 `?edit=1`：

```
https://你的域名/?edit=1
```

左上角会出现「编辑 / 导出 HTML」：按 `E` 切换编辑，`Cmd/Ctrl+S` 保存到浏览器本地（只存在你自己的浏览器里），改完点「导出 HTML」下载新文件，用它替换 `index.html` 再提交即可。手机端默认不显示编辑入口。
