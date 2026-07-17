# Desktop App Development — Lessons from 花生宠物教学助手

Hard-won patterns and pitfalls from shipping a real Electron + React + TypeScript desktop app to production and the Microsoft Store.

---

## 1. Internationalization (i18n) — DO IT FROM DAY ONE

**The mistake**: Every UI string was a ternary `lang === "zh" ? "中文" : "English"` spread across ~700 lines.

**Result**: Adding one feature meant adding translations in 5-10 places. Forgetting one → undefined → ReferenceError → entire app white-screens. This happened 15+ times.

**The fix**:
- Use react-i18next or similar framework
- One JSON file per language
- `t("key")` calls, never raw ternaries
- If retrofitting: extract all ternaries into a useTranslation hook gradually, one module at a time

**Checklist when adding ANY UI text**:
- [ ] Added key in both zh.json and en.json
- [ ] Called via `t("key")`, not raw string
- [ ] Tested both languages before committing

---

## 2. Toolbar Disappearing / White Screen

**Symptom**: Clicking any toolbar item → entire app disappears.

**Root cause**: A React component throws during render → no Error Boundary → entire tree unmounts.

**Common triggers we hit**:
- `lang is not defined` — variable scoping bug in translated code
- `CLASS_LABELS is not defined` — imported constant missing
- `Cannot read properties of null (reading 'useContext')` — Electron IPC race condition

**Fix pattern**:
```tsx
// Always wrap top-level routes/panels
<ErrorBoundary fallback={<div>Something went wrong</div>}>
  <Toolbar />
</ErrorBoundary>
```

**Debugging**: Check DevTools console for `RENDER_ERROR` before touching any code. The error line points directly to the broken component.

---

## 3. Electron App Icon Configuration

Icons touch FOUR places in electron-builder. All must be set:

```json
{
  "icon": "assets/icons/icon.png",
  "win": { "icon": "assets/icons/icon.png" },
  "nsis": {
    "installerIcon": "assets/icons/icon.ico",
    "installerHeaderIcon": "assets/icons/icon.ico",
    "uninstallerIcon": "assets/icons/icon.ico"
  }
}
```

**Icon format requirements**:
- `.ico` MUST include 256x256 PNG-compressed entry. Simple online converters often miss this.
- Source `.png` should be 512x512
- Use `rcedit` (npm) in afterPack hook to inject the ICO into the EXE
- Do NOT rely on electron-builder's auto-icon-resize — it silently fails on some formats

**Verification checklist after packaging**:
1. Installer .exe icon in File Explorer — check
2. Desktop shortcut after install — check
3. Running app in taskbar — check
4. Uninstaller entry in Add/Remove Programs — check
5. MSIX tile icons (7 sizes for Store) — check

**Common failures**: Forgot `installerIcon` → shortcut uses Electron default. Wrong .ico format → icon doesn't appear. AfterPack hook not running → EXE has no icon.

---

## 4. MSIX for Microsoft Store — THE HARD WAY

This was the hardest part. Microsoft rejected our appx 5+ times. Here's what we learned.

### 4a. Tile Icon Requirements

Microsoft Store requires **all 7 tile icon sizes**, but electron-builder only generates 4:

| Size | electron-builder | Microsoft Requires |
|------|:--:|:--:|
| 44×44 | ✓ | ✓ |
| 50×50 (StoreLogo) | ✓ | ✓ |
| 71×71 | ✗ | ✓ |
| 150×150 | ✓ | ✓ |
| 310×150 | ✓ | ✓ |
| 310×310 | ✗ | ✓ |
| 300×300 (AppStoreLogo) | ✗ | ✓ |

**Preparation**: Create all 7 sizes from your 512×512 source, put them in `assets/icons/store/`.

### 4b. The MakeAppx.exe Revelation

**Every zip tool we tried corrupted the appx format**: adm-zip, .NET ZipArchive, PowerShell Compress-Archive, Python zipfile. All produced `APPX_E_INVALID_BLOCKMAP` or `0x80511002` errors from Microsoft.

**The only tool that creates valid appx**: `MakeAppx.exe` from Windows SDK. It's cached by electron-builder at:
```
%LOCALAPPDATA%\electron-builder\Cache\winCodeSign\winCodeSign-*\windows-10\x64\makeappx.exe
```

### 4c. Correct Repack Strategy

```python
# scripts/repack-appx.py — THE CORRECT APPROACH
# 1. Let electron-builder create the appx (valid format, but 4 icons only)
# 2. Extract appx, fix filenames, copy all 7 custom icons, fix manifest
# 3. Use MakeAppx.exe to repack → valid format guaranteed

makeappx = find_makeappx()  # from electron-builder cache
subprocess.run([makeappx, "pack", "/o", "/f", mapping_file, "/p", output])
```

### 4d. Manifest XML Schema

Both `Square71x71Logo` and `Square310x310Logo` go on `<uap:DefaultTile>`, NOT on `<uap:VisualElements>`:

```xml
<uap:VisualElements
   Square150x150Logo="assets\Square150x150Logo.png"
   Square44x44Logo="assets\Square44x44Logo.png"
   Description="App description">
  <uap:DefaultTile
     Square71x71Logo="assets\Square71x71Logo.png"
     Square310x310Logo="assets\Square310x310Logo.png"
     Wide310x150Logo="assets\Wide310x150Logo.png" />
</uap:VisualElements>
```

### 4e. Chinese Filename Encoding in ZIP

Electron-builder stores Chinese filenames as percent-encoded (`%E8%8A%B1...exe`) in the appx ZIP. When extracting for repack, you MUST `unquote()` them back to Chinese, or MakeAppx can't match the manifest.

### 4f. Microsoft Store Submission Checklist

| Requirement | How to satisfy |
|-------------|---------------|
| Generative AI declaration | Check the box in Partner Center → Properties → Product Declarations |
| Privacy policy URL | Must be a live webpage (not raw GitHub file). Use GitHub Pages or similar |
| Tile icons | All 7 sizes, no default Electron icon |
| "Report an Issue" feature | Add a button/wish-pool that lets users report AI-generated content |
| First-launch experience | Show login/register screen, NOT just the floating pet. Testers thought that was the whole app |

### 4g. Always Keep Old Versions

Never delete old release files. Each build should produce a uniquely versioned file. Disk is cheap — debugging a regression without old versions is expensive.

---

## 5. AI Output Validation

**The problem**: AI-generated video recommendations had links that didn't match topics, or pointed to dead pages.

**The fix — always add a validation layer before displaying AI output to users**:

```
SYSTEM PROMPT rule for AI:
- Search for real resources first
- Only include links you actually found and verified exist
- If no matching resource found, output suggested search keywords instead of fake links
- Never fabricate URLs to satisfy the response format
```

**Pattern**: Separate "search" from "respond". Search first, collect real results, then format response from real data only.

---

## 6. Supabase Integration Gotchas

| Issue | Cause | Fix |
|-------|-------|-----|
| `requested path is invalid` | Wrong REST URL format | Must be `https://xxx.supabase.co/rest/v1/` |
| `null value in column violates not-null` | Column name mismatch in insert | Check schema: snake_case in DB |
| `Could not find table in schema cache` | Table not created yet | Run SQL in Supabase dashboard first |
| WebSocket error with Node < 22 | No native WS support | `npm i ws` + pass as transport option |
| Auth email confirmation | Default is ON | Disable in Supabase dashboard → Authentication → Settings |
| `Supabase not configured` | Missing .env | Set `SUPABASE_URL` and `SUPABASE_ANON_KEY` in .env |

**Realtime rankings**: Use Supabase Realtime subscriptions. Store balances server-side with RLS policies so users can't modify their own balance directly.

**API key security**: Never store API keys in plain text. Use encryption. Let users modify their own keys but never show the original admin-provided key.

---

## 7. Voice Input in China

**Attempts that failed**:
- OpenAI Whisper API → `model_not_found` (not available in China region)
- Free AI models → don't support audio transcription
- Windows built-in Chinese speech → horribly inaccurate

**If you must have voice input in China**:
- 讯飞 (iFlytek) WebAPI — paid, good accuracy
- 百度语音 — paid, decent
- Tencent Cloud ASR — paid

**Recommendation**: Don't ship voice input unless you have a paid API budget and can handle the latency.

---

## 8. Drag-and-Drop Floating Pet Window

**Common bugs**:
- Pet doesn't respond to drag → drag event bound to wrong DOM element or propagation stopped
- Pet disappears after collapse → transparent overlay div covering it (check z-index and pointer-events)
- Pet window is huge after collapse → Electron BrowserWindow size not reset correctly
- **Mouse-follow bug**: After drag-end, the pet follows the cursor without clicking. Fix: reset drag state flags on `mouseup` and check `didDrag` threshold

**Pattern**:
```tsx
onMouseDown → startDrag
onMouseMove → updatePosition (if dragging)
onMouseUp   → stopDrag; setDidDrag(positionDelta > threshold)
onClick     → openChat (only if !didDrag)
```

**Smooth collapse to corner**: Animate the floating window position to screen bottom-right on collapse, don't just hide it.

---

## 9. Always-On-Top for PPT Mode

**Requirement**: App stays visible during fullscreen PPT presentations.

```js
// main process
mainWindow.setAlwaysOnTop(true, "screen-saver");
// "screen-saver" level stays above fullscreen PowerPoint
```

**Gotcha**: When collapsing to floating pet, reset `setAlwaysOnTop(false)` or user can't interact with other windows. Also, clicking the floating pet to expand should re-apply always-on-top if in PPT mode.

---

## 10. NSIS Installer Tips

- **Password check**: use NSIS custom page, validate before Directory page. Do NOT validate twice.
- **Uninstall prompt**: custom message in `un.onInit`
- **Version in filename**: `${productName} Setup ${version}.exe`
- **oneClick: false** for custom install path + password support
- **Install limit**: Use PowerShell `Get-WmiObject` for motherboard UUID as machine fingerprint, store activations in `HKCU\Software\YourApp`
- **Build command**: `npx electron-builder --win nsis`

---

## 11. General Patterns That Prevent Pain

- **Error Boundaries**: Wrap every major panel/section. One component crash should not take down the app.
- **Console logging on state transitions**: Log state changes like `handleCollapse called, toggleExpand result: ...` — saved us hours debugging floating pet issues.
- **Test after every git reset**: Resetting to old commits loses later work. Prefer `git revert` for surgical rollbacks.
- **One change per commit**: Makes it trivial to identify which change introduced a regression.
- **Build before shipping**: `npm run build && npx electron-builder` — never package without a fresh build.
- **Incremental versioning**: Every change that produces a release gets a new version number. Even small fixes.
- **Keep old builds**: Never delete old release files. You'll need them for regression testing.
- **Ask before packaging**: Don't rebuild on every change — ask the user when they want a new package.
- **Lockfile matters**: `package-lock.json` ensures reproducible builds across machines.

---

## 12. Feature Design Lessons

### Classroom tools
- **Batch name input**: Support comma, semicolon, newline, and Chinese punctuation (、，；) as separators
- **Class memory**: Auto-save class lists locally so teachers can switch between classes without re-entering names
- **Sync with other tools**: A student list entered in the seating chart should be available in the random name picker

### Seat Map
- **Zoom/fullscreen**: Provide a full-screen button for detailed viewing
- **Color coding**: Use distinct colors for different categories (discipline, struggling students, praise)
- **Data visualization**: Radar charts for multi-dimensional student data; bar charts for praise/discipline counts

### Economy/Gamification
- **Click tracking**: Count every click in the app (except within the economy module itself) toward daily stats
- **Leaderboard**: Real-time rankings via Supabase Realtime subscriptions
- **Purchase flow**: Show payment QR code, provide clear purchase confirmation feedback with styled modals
- **Admin accounts**: Unlimited balance for admin users; negative balance locks only toolbar, not the whole app
- **Guest mode**: Limited trial (e.g., 2 hours total, 2 uses per machine) before requiring registration

### Schedule/Reminders
- **AI-powered scheduling**: Let users describe schedules naturally, parse with AI
- **Reminder display**: Floating pet text bubble + TTS voice at the scheduled time
- **Don't confuse with search**: Schedule creation prompt must NOT trigger from normal search queries

---

## 13. API & Deployment

- **API key encryption**: Encrypt admin-provided keys at rest. Show `***` to all users. Users can set their own keys which display in plaintext.
- **.env management**: Use `dotenv` package. Ship with `.env.example`, not `.env`. Users create their own `.env`.
- **Cross-machine quirks**: Microphone permissions and WebSocket behavior differ between machines. Test on at least 2 different devices.
- **Cloud database**: Supabase free tier works well for small-to-medium user bases. Enable RLS (Row Level Security) from day one.
