<h1 align="center">Her OS</h1>

<p align="center"><b>Next.js voice companion interface powered by Gemini and optional Noiz TTS.</b></p>

<p align="center">基于 Next.js、Gemini 与可选 Noiz TTS 的语音陪伴界面。</p>

<p align="center"><a href="docs/her-os-design-space.md">Design Notes / 设计笔记</a> · <a href="https://github.com/SonghaiFan/her-os/issues">Issues</a></p>

Her OS is a Next.js App Router rebuild of the archived `index.html` *Her*-inspired voice interface. Replies are generated via a server-side Gemini route with archived local Q&A audio fallback, and spoken playback uses optional Noiz TTS or browser `speechSynthesis`.

Her OS 是归档版 `index.html` 语音界面的现代 Next.js App Router 重构版。系统通过服务端 Gemini API 路由生成回复（请求失败时回退至本地归档问答音频），并支持通过可选的 Noiz TTS 或浏览器 `speechSynthesis` 进行语音播报。

## Quick Start / 本地运行

Prerequisites: Node.js 22+ and npm.

前置环境：Node.js 22+ 与 npm。

```bash
git clone https://github.com/SonghaiFan/her-os.git
cd her-os
npm install
cp .env.example .env.local
npm run dev
```

Configure `.env.local` using `.env.example`:

参考 `.env.example` 配置 `.env.local`：

- `GEMINI_API_KEY` (required) and `GEMINI_MODEL` (default `gemini-2.5-flash`) for server-side reply generation.<br>`GEMINI_API_KEY`（必填）与 `GEMINI_MODEL`（默认 `gemini-2.5-flash`），用于服务端回复生成。
- Optional Noiz TTS variables: `NOIZ_API_KEY`, `NOIZ_VOICE_ID`, `NOIZ_OUTPUT_FORMAT` (`mp3`), `NOIZ_TARGET_LANG` (`en`), `NOIZ_SPEED` (`1`), and `NOIZ_AUTO_EMOTION` (`false`).<br>可选 Noiz TTS 环境变量：`NOIZ_API_KEY`、`NOIZ_VOICE_ID`、`NOIZ_OUTPUT_FORMAT`（`mp3`）、`NOIZ_TARGET_LANG`（`en`）、`NOIZ_SPEED`（`1`）、`NOIZ_AUTO_EMOTION`（`false`）。

## Architecture & Structure / 技术栈与目录结构

- **Stack**: Next.js 15 (App Router), React 19, TypeScript 5, Tailwind CSS 4, Three.js, Motion, `@google/genai`, `streamdown`.<br>**技术栈**：Next.js 15（App Router）、React 19、TypeScript 5、Tailwind CSS 4、Three.js、Motion、`@google/genai`、`streamdown`。

```text
app/          Next.js App Router pages, global styles, and /api/chat + /api/tts routes
components/   Voice experience UI (her-os-experience.tsx), Three.js topology-ring.tsx, and ui/
src/data/     Archived local fallback Q&A datasets
public/       Static assets including archived audio/hello.ogg boot sound and favicon
docs/         Design notes (her-os-design-space.md)
```

## Development & Testing / 开发与测试

| Command / 命令 | Description / 说明 |
| --- | --- |
| `npm run dev` | Start the local Next.js dev server (`next dev`)<br>启动本地 Next.js 开发服务器（`next dev`） |
| `npm run lint` | Run ESLint across the repository (`eslint .`)<br>运行仓库级 ESLint 检查（`eslint .`） |
| `npm run build` | Build the production Next.js bundle (`next build`)<br>构建 Next.js 生产产物（`next build`） |
| `npm run start` | Serve the production build locally (`next start`)<br>本地启动生产构建服务（`next start`） |

## Contributing / 参与贡献

1. Fork this repository and create a feature or fix branch from `main`.<br>Fork 本仓库并从 `main` 创建功能或修复分支。
2. Keep secrets out of version control and verify locally with `npm run lint` and `npm run build`.<br>切勿提交本地密钥，并在本地运行 `npm run lint` 与 `npm run build` 校验。
3. Open a pull request with a clear summary of changes.<br>提交包含清晰改动说明的 Pull Request。

## License / 许可证

No `LICENSE` file is currently present in this repository. All rights reserved until a license is explicitly added.

本仓库目前未包含 `LICENSE` 文件；在明确添加开源许可证之前保留所有权利。

---

<!-- series-footer:start -->

<p align="center">
<a href="https://github.com/SonghaiFan/her-os"><picture data-monochrome="her-os"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/her-os-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/her-os.png" width="32" height="32" alt="her-os" title="her-os" /></picture></a>&nbsp;
  <a href="https://github.com/SonghaiFan/leftopen"><picture data-monochrome="leftopen"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/leftopen-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/leftopen.png" width="32" height="32" alt="LeftOpen" title="LeftOpen" /></picture></a>&nbsp;
  <a href="https://github.com/SonghaiFan/token-flow"><picture data-monochrome="token-flow"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/token-flow-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/token-flow.png" width="32" height="32" alt="Token Flow" title="Token Flow" /></picture></a>&nbsp;
  <a href="https://github.com/SonghaiFan/aboard"><picture data-monochrome="aboard"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/aboard-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/aboard.png" width="32" height="32" alt="Aboard" title="Aboard" /></picture></a>&nbsp;
  <a href="https://github.com/SonghaiFan/roc-ui"><picture data-monochrome="roc"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/roc-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/roc.png" width="32" height="32" alt="ROC" title="ROC" /></picture></a>&nbsp;
  <a href="https://github.com/SonghaiFan/structured-text"><picture data-monochrome="structured-text"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/structured-text-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/structured-text.png" width="32" height="32" alt="Structured Text" title="Structured Text" /></picture></a>&nbsp;
  <a href="https://github.com/SonghaiFan/tasty-text"><picture data-monochrome="tasty-text"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/tasty-text-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/tasty-text.png" width="32" height="32" alt="Tasty Text" title="Tasty Text" /></picture></a>
</p>

<p align="center"><sub>Franklin series · Made by <a href="https://github.com/SonghaiFan">Songhai Fan</a></sub></p>

<!-- series-footer:end -->
