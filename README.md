# 弧形文旅短片 · Arc Travel Film

> 用 `$arc-travel-film` 做一条 20 秒大理弧形卡点文旅宣传片。

把一座城市的山、水、屋瓦、手艺和食物，用一条天然弧线接起来。这个 Codex Skill 同时提供 **构图和分镜规则、中央短字卡、局部动态镜头规范**，以及本地可运行的渲染脚本。

## 成片示例｜大理《风过苍洱》

[![大理《风过苍洱》：苍山、洱海与双廊](examples/dali/cover.jpg)](https://github.com/luohuanlh/arc-travel-film/releases/tag/v1.0.0)

**[下载 1080p 成片](https://github.com/luohuanlh/arc-travel-film/releases/download/v1.0.0/dali-arc-travel-film-1080p.mp4)** · [下载 4K 成片](https://github.com/luohuanlh/arc-travel-film/releases/download/v1.0.0/dali-arc-travel-film-4k.mp4) · [看大理制作提示词](examples/dali/prompt.zh-CN.md)

20 秒、25 镜，中央苹方短字卡，洱海浪线、扎染布和落茶三段原创微动画（共 5.5 秒），配原创音轨。**画面不是实拍，4K 是输出尺寸，底图不是原生 4K。** 示例 MP4 放在 Release，不用把视频拉进 Git 历史。

## 1. 安装到 Codex

把整个仓库克隆到 Codex 用户技能目录。在新会话里输入 `$arc-travel-film`，确认技能能被选到。

**macOS / Linux（Bash 或 zsh）：**

```bash
mkdir -p "$HOME/.agents/skills"
git clone --branch v1.0.0 https://github.com/luohuanlh/arc-travel-film.git   "$HOME/.agents/skills/arc-travel-film"
```

**Windows（PowerShell）：**

```powershell
New-Item -ItemType Directory -Force "$HOME/.agents/skills" | Out-Null
git clone --branch v1.0.0 https://github.com/luohuanlh/arc-travel-film.git "$HOME/.agents/skills/arc-travel-film"
```

只在当前项目启用：将目标目录改为该项目下的 `.agents/skills/arc-travel-film`。已有同名目录时先查看现有版本，别重复安装或直接覆盖。若拉取后会话仍找不到它，开启新会话，并参考 [Codex 的技能文档](https://developers.openai.com/codex/skills/)检查发现路径。

## 2. 一句话使用

```text
用 $arc-travel-film 做一条 20 秒大理弧形卡点文旅宣传片。
```

也可以加条件，例如：

```text
用 $arc-travel-film 做一条 20 秒竖屏的泉州文旅片。主色朱红与深蓝，
用屋脊接海浪，每镜请用 2–6 个字点名，最后让一盏灯真正亮起来。
```

默认横屏、20 秒、3840×2160、24 fps。出图工具不足原生 4K 时，按比例放大并标明；可指定 1080p 做低成本试剪。画面默认重新生成，标题独立后期叠加。**Skill 不附带图像或视频模型，也不会自动登录生成平台或消耗付费额度。** 要端到端出片，当前 Agent 需要可用的生图工具，动态部分可用原创素材、图生视频或自制动画；它也能对你提供的本地图片与视频做渲染。只有静图或轻推拉时应如实标为 2.5D 草剪。

## 3. 不用生图工具，跑一个 4 秒试剪

依赖：**Python 3.10–3.13、FFmpeg 和 ffprobe**（在 PATH 中），以及简体中文无衬线字体。macOS 可用系统苹方；Linux 建议 `fonts-noto-cjk`，Windows 可用系统微软雅黑，或在 JSON 的 `font` 字段填字体文件路径。字体文件不在仓库里。

在仓库目录执行（macOS / Linux）：

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r scripts/requirements.txt
.venv/bin/python examples/quickstart/make_demo.py demo-output/inputs
.venv/bin/python scripts/render.py demo-output/inputs/shots.json demo-output/render --encoder libx264
```

Windows 把 `python3` 换成 `py -3`，把 `.venv/bin/python` 换成 `.venv\Scripts\python.exe`。如尚未安装 FFmpeg，请从系统包管理器或其官方站点安装，并用 `ffmpeg -version` 和 `ffprobe -version` 确认命令可用。

- `demo-output/render/film.mp4`：4 秒、四镜头合成示例，验证中央短字卡、弧形硬切、两处画面内动作和音轨。
- `review.jpg`：逐镜预览。只要预览可加 `--sheet-only`。
- `arc-audit.json`：实际帧数、尺寸、动镜类型、底图是否放大等。再次渲染用一个新输出目录。
- 想接自己的素材：读 [制作手册](references/production.md) 和 [字卡与动态镜头规范](references/captions-motion.md)。完整成片建议 2–3 个微视频，合计约 4–6 秒；静图缩放不算。

## 授权

技能指令、代码与文档使用 [MIT](LICENSE)。大理成片、音轨和封面是展示样片，不随代码的 MIT 许可授权。仓库不打包含第三方参考片、照片或字体。你制作新作品时，请使用自己生成或有权使用的素材，并确认所用服务及素材许可。
