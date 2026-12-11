# cinematic-scroll-story

一个 AI Skill + 零依赖网页模板：用任何主题做出「滚动即运镜」的电影感叙事网站。
*An agent skill and dependency-free template for cinematic scroll-storytelling sites.*

![大漠主题首屏](docs/desert.jpg)
![森林主题首屏](docs/forest.jpg)

- WebGL 全屏场景，随滚动推进镜头
- 超大错位标题，碎片式从左到右解码出现
- HUD 读数（时间 / 深度 / 海拔 / 年份）随滚动变化
- 蜂巢切割、前景遮挡、暗场三种转场
- 三档立体感：2D 程序场景、2.5D 分层视差（每章最多三层）、Blender 预渲染 3D 飞行镜头
- 键盘与触屏可用，`prefers-reduced-motion` 下自动降级为普通页面

## 快速开始

```bash
git clone https://github.com/lichuanjie31-prog/cinematic-scroll-story.git
cd cinematic-scroll-story/assets/template
python -m http.server 8000
# http://localhost:8000?theme=desert  大漠星河：三段 3D 镜头 + 2.5D 章节
# http://localhost:8000?theme=forest  森林：3D 首屏 + 2.5D 章节
# http://localhost:8000               深海：纯 2D，零素材
# http://localhost:8000?theme=tea     中文茶山：纯 2D
```

改 `theme.js` 就能换主题，字段说明见 [references/design-spec.md](references/design-spec.md)。

## 配合 AI 使用

| 工具 | 做法 |
|---|---|
| Claude Code | 把整个文件夹放到 `~/.claude/skills/cinematic-scroll-story/` |
| Codex、Cursor 等能读文件的 agent | 把文件夹放进项目，告诉它「先读 `cinematic-scroll-story/SKILL.md`，再帮我做 XX 主题的网站」 |
| 只能聊天的模型 | 按 [PROMPT.md](PROMPT.md) 操作，让它只生成 `theme.js` |

## 能做到什么，做不到什么

| 档位 | 需要 | 做法 |
|---|---|---|
| 2D | 无 | 改 `theme.js` |
| 2.5D | 任意生图工具 | [references/asset-prompts.md](references/asset-prompts.md) |
| 3D 首屏 | Blender 和 ffmpeg | [references/blender-3d.md](references/blender-3d.md) |

3D 是预渲染视频，访问者不能自由环视；2.5D 是平面分层移动。

## 致谢与版权

版式与节奏的灵感来自 [ibiCash 官网](https://www.ibi.cash/)
（[CSS Design Awards 页面](https://www.cssdesignawards.com/sites/ibicash/47424/)，
署名：Glenn Catteeuw、darkroom.engineering、Paul Guilhem Repaux、Kurt Drubbel、Romain Rope）。
本项目代码与示例文案均为独立编写，不包含该网站的代码、素材或文字，与原团队无任何关联。
请不要用本模板仿冒他人的品牌。

森林和大漠示例的图片由 OpenAI 图像生成工具制作，飞行视频由 `scripts/valley_flight.py`、`scripts/dune_flight.py` 在 Blender 中生成。示例品牌与文案均为虚构。
分层工作流参考了 [google-gemini/demolab](https://github.com/google-gemini/demolab) 的 nano-banana-parallax（Apache-2.0，未包含其代码）。

字体通过 Google Fonts 加载（Inter Tight、IBM Plex Mono，OFL 许可）。

## License

[MIT](LICENSE)
