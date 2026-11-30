<h1 align="center">Her OS</h1>

<p align="center"><b>Modern Next.js rebuild of the archived <code>index.html</code> experience, tuned for a Vercel-style React setup.</b></p>

<p align="center">归档版 <code>index.html</code> 体验的现代 Next.js 重构版，适配 Vercel 风格的 React 项目配置。</p>

## Stack / 技术栈

- Next.js App Router
- React 19
- TypeScript
- CSS with no additional UI runtime dependencies<br>纯 CSS，无额外 UI 运行时依赖

## Run / 运行

```bash
npm install
cp .env.example .env.local
npm run dev
```

Set `GEMINI_API_KEY` in `.env.local` with a Google AI Studio API key.

在 `.env.local` 中将 `GEMINI_API_KEY` 配置为 Google AI Studio API Key。

Optional TTS configuration in `.env.local`:

`.env.local` 中的可选 TTS 配置：

```bash
NOIZ_API_KEY=your_noiz_api_key
NOIZ_VOICE_ID=your_existing_cloned_voice_id
NOIZ_OUTPUT_FORMAT=mp3
NOIZ_TARGET_LANG=en
NOIZ_SPEED=1
NOIZ_AUTO_EMOTION=false
```

The app now uses Gemini for Samantha's replies through a server-side Next.js route, keeps the archived `public/audio/hello.ogg` boot sound, falls back to the archived local Q&A clips if the model request fails, and will use Noiz TTS for reply playback when `NOIZ_API_KEY` and `NOIZ_VOICE_ID` are configured. If Noiz is unavailable, the UI falls back to the existing browser `speechSynthesis` voice.

应用现已通过服务端 Next.js 路由调用 Gemini 生成 Samantha 的回复，保留了归档的 `public/audio/hello.ogg` 启动音效；当模型请求失败时会回退到归档的本地问答音频；配置 `NOIZ_API_KEY` 和 `NOIZ_VOICE_ID` 后会使用 Noiz TTS 播放回复；若 Noiz 不可用，界面会回退到浏览器的 `speechSynthesis` 语音。

---

<!-- series-footer:start -->

<p align="center">
<a href="https://github.com/SonghaiFan/her-os"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/her-os.svg" width="32" height="32" alt="her-os" title="her-os" /></a>&nbsp;
  <a href="https://github.com/SonghaiFan/leftopen"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/leftopen.svg" width="32" height="32" alt="LeftOpen" title="LeftOpen" /></a>&nbsp;
  <a href="https://github.com/SonghaiFan/token-flow"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/token-flow.svg" width="32" height="32" alt="Token Flow" title="Token Flow" /></a>&nbsp;
  <a href="https://github.com/SonghaiFan/aboard"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/aboard.svg" width="32" height="32" alt="Aboard" title="Aboard" /></a>&nbsp;
  <a href="https://github.com/SonghaiFan/roc-ui"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/roc.svg" width="32" height="32" alt="ROC" title="ROC" /></a>&nbsp;
  <a href="https://github.com/SonghaiFan/structured-text"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/structured-text.svg" width="32" height="32" alt="Structured Text" title="Structured Text" /></a>&nbsp;
  <a href="https://github.com/SonghaiFan/tasty-text"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/tasty-text.svg" width="32" height="32" alt="Tasty Text" title="Tasty Text" /></a>
</p>

<p align="center"><sub>Franklin series · Made by <a href="https://github.com/SonghaiFan">Songhai Fan</a></sub></p>

<!-- series-footer:end -->
