# 代码与文字动画制作手册

我把代码和文字动画的制作过程整理成可复用的脚本与手册，保留逐帧渲染、时间控制、字体、音效与编码的协作方式，也收录了十七组不同风格的示例。

## 从这里开始

| 文件或目录 | 内容 |
| --- | --- |
| [docs/playbook.md](docs/playbook.md) | 制作流程 |
| [docs/pitfalls.md](docs/pitfalls.md) | 常见问题 |
| [docs/qa-checklist.md](docs/qa-checklist.md) | 成片检查 |
| [docs/restyling-guide.md](docs/restyling-guide.md) | 风格调整 |
| [docs/sound-guide.md](docs/sound-guide.md) | 音效说明 |
| [examples/](examples/) | 十七组示例 |
| [render_frames.js](render_frames.js) | 逐帧输出入口 |
| [encode.sh](encode.sh) | 编码脚本 |
| [fonts/LICENSES.md](fonts/LICENSES.md) | 字体来源与许可 |

## 使用方法

先阅读制作流程与所选示例的说明。在根目录运行 npm install，再用 npm run render 输出帧序列。npm run encode 会调用 bash encode.sh，因此需要 Bash 环境和 FFmpeg；音效与测量脚本使用 Python，相关依赖和步骤以 docs/ 中的说明为准。

编码前还需要在根目录准备 encode.sh 所需的 sfx.wav 和 sfx_music.wav，并确认帧序列为 frames/frame_%04d.png。渲染帧不会自动补齐这两条音轨；请按 docs/sound-guide.md 准备有使用权限的音频后再编码。

## 当前状态

不同示例可能有各自的渲染和编码脚本，使用时需要整套保留素材、字体和时间线配置。这里同时保留制作方法与实验案例，适合从单个示例开始修改。

## 参考与许可

配套字体的作者和许可见[字体来源清单](fonts/LICENSES.md)。

许可文件：[LICENSE](LICENSE)。
