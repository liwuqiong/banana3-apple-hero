# banana3-apple-hero

**简体中文** · [English](README.en.md)

把一张平面图或一句场景描述，变成可交互的 Apple 风格滚动视差网页首屏。这个 Agent Skill 用 Nano Banana 3 将画面拆成四层，再用 HTML、CSS 和 JavaScript 把它们组合起来。向下滚动时，标题从中景后方升起，近处的树枝和远处的山体以不同幅度移动。

<a name="scroll-parallax-demo"></a>

## 效果演示

![滚动视差演示，标题从山脊后方升起，近景树枝逐渐移开](media/banana3_parallax_demo.gif)

[观看原始 60 fps MP4](media/banana3_parallax_demo.mp4)

## 这个 Skill 能做什么

- **拆分景深图层。** 补全原本被遮挡的远景，并将中景、前景和最靠近镜头的边缘元素分别导出为透明 PNG。四层沿用同一画幅，合成时能对齐原图。
- **生成可部署的网页首屏。** 标题夹在远景与中景之间，滚动时各层以不同幅度位移和缩放。桌面端移动鼠标时也会产生轻微视差。
- **在浏览器里调试效果。** 可以展开四层检查遮挡关系，也可以临时替换图层、标题及副标题，快速预览新素材。
- **录制演示。** 按 `R` 播放约 10 秒的演示，依次展示图层展开和滚动效果。浮动工具栏会自动隐藏，方便录屏。

## 安装

推荐使用具备 Nano Banana 3 图像生成和编辑能力的 Google Antigravity。其他兼容 `SKILL.md` 的 Agent 也可以读取这个 Skill，生成图层时仍需要可用的图像工具。生成后的页面没有外部运行时依赖。

**Antigravity 全局安装（macOS / Linux）**

```bash
git clone https://github.com/liwuqiong/banana3-apple-hero.git ~/.gemini/config/skills/banana3-apple-hero
```

**Antigravity 全局安装（Windows PowerShell）**

```powershell
git clone https://github.com/liwuqiong/banana3-apple-hero.git "$env:USERPROFILE\.gemini\config\skills\banana3-apple-hero"
```

**仅安装到当前项目**

在项目根目录运行以下命令。使用其他 Agent 时，请以该工具的 Skill 目录为准。 [Antigravity 官方安装说明](https://antigravity.google/docs/skills/)

```bash
git clone https://github.com/liwuqiong/banana3-apple-hero.git .agents/skills/banana3-apple-hero
```

## 使用方法

有现成图片时，把图片交给 Agent，或者在提示中写上本地路径。

> 用 `banana3-apple-hero` 把 `concept.jpg` 做成滚动视差首屏。标题写「山野之外」，把网页放到 `./landing/`。

也可以从一句场景描述开始。

> 用 `banana3-apple-hero` 为一个观星应用做网页首屏。画面是极光下的雪山，近处用松枝框住画面。

从文字开始时，Agent 会先生成一张主图。接下来按景深拆层，检查前景 PNG 的透明通道，再填入标题、配色和图层名称，生成并预览网页。默认输出目录为 `./apple-parallax-hero/`。 [查看完整 Skill 工作流](SKILL.md)

## 生成的文件

```text
apple-parallax-hero/
├── index.html             # 可交互首屏，包含 CSS 和 JavaScript
└── layers/
    ├── layer1_bg.jpg       # 补全遮挡后的远景
    ├── layer2_mid.png      # 山脊、建筑或其他中景主体
    ├── layer3_fg.png       # 前景人物、物体或道具
    └── layer4_front.png    # 构成画面边框的树枝、植被等近景元素
```

有 Python 3 时，可在输出目录运行 `python3 -m http.server 8765`，然后打开 [本地预览](http://localhost:8765)。部署时，将 `index.html` 和 `layers/` 一起放到静态托管服务上。仓库内的 [HTML 模板](templates/hero.html) 由 Agent 填入实际文案和素材后生成成品。

## 快捷键

| 按键 | 操作 |
| --- | --- |
| `Space` | 播放或暂停自动滚动 |
| `E` | 展开或收起四层图层 |
| `R` | 播放约 10 秒的录屏演示 |
| `H` | 隐藏或显示浮动工具栏 |

## 作者

Li Wuqiong · [GitHub @liwuqiong](https://github.com/liwuqiong) · [个人博客](https://liwuqiong.com/)

许可证为 [MIT](LICENSE)。
