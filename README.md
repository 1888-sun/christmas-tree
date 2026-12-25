# 一树星光 · A Tree of Starlight

> 把江湖里的每一次亮相，挂成今夜的星光。

在线浏览：**https://1888-sun.github.io/christmas-tree/**

一棵用金线勾勒的圣诞树，树上挂着 29 帧人物影像。暗翡翠绿、香槟金与暖象牙白的配色，配以落雪、灯串、彩球、铃铛、拐杖糖和树下的礼物盒。

## 页面里有什么

- **线稿圣诞树**：整棵树由内联 SVG 手绘线条勾勒，七层轮廓、枝条、松针和顶星光芒，不依赖任何图片素材。
- **树上的 29 张照片**：以金边丝带相框错落挂在树上，每一帧带有细线、蝴蝶结和各自相位的轻微摆动；按画面亮度与衣色交错排布，桌面端不会互相重叠。
- **映像长廊**：树下的瀑布流收纳全部 29 张照片，按屏幕宽度自适应 2–6 列，滚动时逐张浮现。
- **高清查看器**：点击任意一张照片即可打开。
  - 先用已缓存的缩略图秒开，再无缝替换为高清 WebP 原图，放大后衣纹与眉眼依然清晰。
  - 滚轮或 `＋ / －` 以指针为中心缩放，拖动平移，双指捏合；双击 / 双触在「适应屏幕」与「2.2× 放大」之间切换。
  - 支持 `1:1` 原像素、适应屏幕、左右滑动或方向键切图、`0` / `1` / `±` / `Esc` 快捷键。
  - 缩略图与原图分层加载，只有真正打开时才下载高清大图。
- **落雪效果**：独立 Canvas 绘制的多层柔焦雪花，有远近景深、横向摆动和明暗闪烁；右上角可随时关闭或开启，系统开启「减少动态效果」时自动静止。
- **响应式与无障碍**：桌面双栏首屏、手机上下堆叠；支持键盘操作、焦点返回和 `prefers-reduced-motion`。

## 本地预览

页面是纯静态站点，没有构建步骤：

```bash
python -m http.server 8000
# 打开 http://localhost:8000/
```

## 目录结构

```text
.
├── index.html                 # 单文件页面：内联 CSS / JS / SVG
├── .nojekyll                  # 告诉 GitHub Pages 原样发布静态文件
└── assets
    ├── og.jpg                 # 社交分享封面（1200 × 630）
    ├── fonts                  # 自托管字体与 OFL 许可证
    │   ├── serif.woff2        # Noto Serif SC 可变字体（按页面字符集裁剪）
    │   ├── sans.woff2         # Noto Sans SC 可变字体（按页面字符集裁剪）
    │   ├── cormorant.woff2    # Cormorant Garamond
    │   └── cormorant-italic.woff2
    └── photos
        ├── thumb/01.webp … 29.webp   # 缩略图（最长边 560px）
        └── full/01.webp … 29.webp    # 高清原图（保留原分辨率，WebP）
```

## 发布

仓库 `main` 分支根目录即站点根目录，推送到 `main` 后 GitHub Pages 会自动更新。

## 字体与素材许可

- Noto Serif SC、Noto Sans SC：SIL Open Font License 1.1，见 `assets/fonts/OFL-NotoSerifSC.txt`、`OFL-NotoSansSC.txt`。
- Cormorant Garamond：SIL Open Font License 1.1，见 `assets/fonts/OFL-CormorantGaramond.txt`。
- 人物照片来自站点主人的个人收藏，仅供本页展示。