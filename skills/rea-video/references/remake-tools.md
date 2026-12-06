# 复刻的工具和方式

用户想复刻、二创、做同款或照着做一条自己的时，可按画面类型选择最合适的方式：

| 方式 | 是什么 | 能做什么 | 使用条件 |
|---|---|---|---|
| 写代码重做（HyperFrames） | 用 HTML + CSS + GSAP（如 [HyperFrames](https://github.com/heygen-com/hyperframes) / LNL Frames Studio）直接写可编辑动效工程并渲染 MP4 | 代码渲染、MG 动效、插画与版式动画类镜头：严格按 `video/rhythm.md` 的节奏表、关键帧与安全区重做 | 本地直接渲染，支持随时改文案、配色与比例 |
| [capsule-cinema](https://github.com/JuneYaooo/capsule-cinema) / AI 视频工作流 | 本地或工作流逐镜生成 AI 镜头 | 按拆解提示词与首尾帧逐镜生成 AI 视频并拼回原时间线 | 按所用生成模型计费 |
| 自己动手 | 用户自己拍摄或手动准备真实素材 | 按报告的拍摄方案、布光和分镜表准备素材，用 `rea-video assemble` 或时间线编辑器拼回原节奏 | rea-video 本地免费运行 |

用户选定方式后，分别参考 `code-render.md`、`capsule-cinema.md` 或 `diy.md` 执行。
