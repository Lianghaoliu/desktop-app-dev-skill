---
name: desktop-app-dev
description: Electron + React desktop app development guide. Hard-won lessons from building a production Electron app (花生宠物教学助手). Use when building, debugging, or packaging Electron desktop apps, especially with React + TypeScript + electron-builder + NSIS on Windows. Covers i18n gotchas, icon configuration, toolbar white-screen bugs, AI output validation, Supabase integration, drag-and-drop floating windows, always-on-top mode, NSIS/MSIX packaging, and China-specific voice/API pitfalls.
---

# Desktop App Development — Lessons from 花生宠物教学助手

Hard-won patterns and pitfalls from shipping a real Electron + React + TypeScript desktop app.

## 1. Internationalization (i18n) — DO IT FROM DAY ONE

**The mistake**: Every UI string was a ternary lang === "zh" ? "中文" : "English" spread across ~700 lines.

**Result**: Adding one feature meant adding translations in 5-10 places. Forgetting one → undefined → ReferenceError → entire app white-screens. This happened 15+ times.

**The fix**:
- Use eact-i18next or similar framework
- One JSON file per language
- 	("key") calls, never raw ternaries
- If retrofitting: extract all ternaries into a useTranslation hook gradually, one module at a time

**Checklist when adding ANY UI text**:
- [ ] Added key in both zh.json and en.json
- [ ] Called via 	("key"), not raw string
- [ ] Tested both languages before committing

## 2. Toolbar Disappearing / White Screen

**Symptom**: Clicking any toolbar item → entire app disappears.

**Root cause**: A React component throws during render → no Error Boundary → entire tree unmounts.

**Common triggers we hit**:
- lang is not defined — variable scoping bug in translated code
- CLASS_LABELS is not defined — imported constant missing
- Cannot read properties of null (reading 'useContext') — Electron IPC race condition

**Fix pattern**:
`	sx
// Always wrap top-level routes/panels
<ErrorBoundary fallback={<div>Something went wrong</div>}>
  <Toolbar />
</ErrorBoundary>
`

**Debugging**: Check DevTools console for RENDER_ERROR before touching any code. The error line points directly to the broken component.

## 3. Electron App Icon Configuration

Icons touch FOUR places in electron-builder. All must be set:

`json
{
  "build": {
    "appId": "com.example.app",
    "icon": "assets/icons/icon.ico",
    "nsis": {
      "installerIcon": "assets/icons/icon.ico",
      "installerHeaderIcon": "assets/icons/icon.ico",
      "uninstallerIcon": "assets/icons/icon.ico"
    }
  }
}
`

**Verification checklist after packaging**:
1. Installer .exe icon in File Explorer — check
2. Desktop shortcut after install — check
3. Running app in taskbar — check  
4. Uninstaller entry in Add/Remove Programs — check

**Common failures**: Forgot installerIcon → shortcut uses Electron default. Forgot uninstallerIcon → uninstaller has wrong icon. Wrong .ico format (must include 256x256 PNG-compressed entry).

## 4. AI Output Validation

**The problem**: AI-generated video recommendations had links that didn't match topics, or pointed to dead pages.

**The fix — always add a validation layer before displaying AI output to users**:

`
SYSTEM PROMPT rule for AI:
- Search for real resources first
- Only include links you actually found and verified exist
- If no matching resource found, output suggested search keywords instead of fake links
- Never fabricate URLs to satisfy the response format
`

**Pattern**: Separate "search" from "respond". Search first, collect real results, then format response from real data only.

## 5. Supabase Integration Gotchas

| Issue | Cause | Fix |
|-------|-------|-----|
| equested path is invalid | Wrong REST URL format | Must be https://xxx.supabase.co/rest/v1/ |
| 
ull value in column violates not-null | Column name mismatch in insert | Check schema: snake_case in DB, camelCase in JS |
| Could not find table in schema cache | Table not created yet | Run SQL in Supabase dashboard first |
| WebSocket error with Node < 22 | No native WS support | 
pm i ws + pass as transport option |
| Auth email confirmation | Default is ON | Disable in Supabase dashboard → Authentication → Settings |

## 6. Voice Input in China

**Attempts that failed**:
- OpenAI Whisper API → model_not_found (not available in China region)
- Free AI models → don't support audio transcription
- Windows built-in Chinese speech → horribly inaccurate ("你好你是谁" → "女女士是 当时是")

**If you must have voice input in China**:
- 讯飞 (iFlytek) WebAPI — paid, good accuracy
- 百度语音 — paid, decent
- Tencent Cloud ASR — paid

**Recommendation**: Don't ship voice input unless you have a paid API budget and can handle the latency.

## 7. Drag-and-Drop Floating Pet Window

**Common bugs**:
- Pet doesn't respond to drag → drag event bound to wrong DOM element or propagation stopped
- Pet disappears after collapse → transparent overlay div covering it (check z-index and pointer-events)
- Pet window is huge after collapse → Electron BrowserWindow size not reset correctly; always set explicit width/height on collapse/expand

**Pattern**:
`	sx
// Floating window drag
onMouseDown → startDrag
onMouseMove → updatePosition (if dragging)
onMouseUp → stopDrag

// Critical: stop event propagation so click ≠ drag-start
onClick → openChat (only if !didDrag)
`

## 8. Always-On-Top for PPT Mode

**Requirement**: App stays visible during fullscreen PPT presentations.

`js
// main process
mainWindow.setAlwaysOnTop(true, "screen-saver");
// "screen-saver" level stays above fullscreen PowerPoint
`

**Gotcha**: When collapsing to floating pet, remember to reset setAlwaysOnTop(false) or user can't interact with other windows.

## 9. NSIS Installer Tips

- Password check: use NSIS custom page, validate before Directory page. Do NOT validate twice (install + pre-install).
- Uninstall prompt: custom message in un.onInit
- Version in filename: ${productName} Setup .exe
- oneClick: false for custom install path + password support
- Build command: 
px electron-builder --win nsis

## 10. MSIX for Microsoft Store

**Microsoft review rejection we got**: "Product only launches a GIF entry, all promised functionalities do not appear."

**Root cause**: First-launch showed floating pet only, not main interface. Testers thought that was the whole app.

**Fix**: Show login/register page as first screen on fresh install, not the floating pet.

MSIX packager command: 
px electron-builder --win nsis appx

## 11. General Patterns That Prevent Pain

- **Error Boundaries**: Wrap every major panel/section. One component crash should not take down the app.
- **Console logging on state transitions**: handleCollapse called, 	oggleExpand result: ... — these saved us hours debugging floating pet issues.
- **Test after every git reset**: Resetting to old commits loses later work. Prefer git revert for surgical rollbacks.
- **One change per commit**: Makes it trivial to identify which change introduced a regression.
- **Build before shipping**: 
px vite build && npx electron-builder --win nsis — never package without a fresh build.
