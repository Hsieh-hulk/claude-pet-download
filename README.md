<p align="center"><img src="clawd.png" width="160" alt="Clawd"></p>

# Claude Pet

[繁體中文](#繁體中文) · [English](#english)

---

## 繁體中文

Windows 桌面寵物：Clawd 站在工作列上緣走來走去，並跟著 Claude Code 的狀態做反應。

| Claude Code 的狀態 | Clawd |
|---|---|
| 思考中 | 手托下巴，頭上冒出思考泡泡 |
| 找檔案（Read、Grep、Glob） | 拿放大鏡左右看 |
| 查網路（WebSearch、WebFetch） | 捧著轉動的地球儀 |
| 跑指令（Bash、PowerShell） | 臉變成 `>_` 提示字元，旁邊飄出一行行輸出 |
| 工作中（其他工具） | 站上筆電、拿起小棒子敲個不停 |
| 子代理（subagent）執行中 | 拋接三顆球指揮 |
| 壓縮對話 | 拿掃把掃地 |
| 等你核准（權限、提問） | 揮手、驚嘆號、氣泡「等你核准」、提示音 |
| 完成 | 跳一下、閃光、氣泡「完成了」、提示音 |
| 出錯 | X 眼、冒汗、氣泡「出錯了」、提示音 |

兩個以上 session 同時工作時，右上角會顯示數量。「完成」會等所有子代理和其他 session 都結束後才出現。

另外，游標停在 Claude 桌面版的輸入框時，頭上會出現三個點輪流跳動的氣泡。

### 互動與日常

- **摸頭**：游標停在牠身上約 1 秒，會瞇眼、冒愛心。
- **嚇一跳**：游標快速掃過牠旁邊，會跳起來往反方向走開。
- **生氣**：連點 4 下會跺腳冒煙。
- **頭暈**：從很高的地方摔下，或拖著猛甩，落地後會眼冒金星。
- **飛回原處**：用左鍵拖走再放手，牠會自己飛回原本的位置：在上方就開降落傘，在旁邊就張開翅膀滑翔，在下方或很遠就用噴射背包。右鍵可以關掉。
- **站在視窗上**：可以站在視窗上緣走動，視窗移走就掉下去。
- **活動範圍**：右鍵選「整個螢幕」，牠會自己在工作列和各個視窗上緣之間跳躍、飛行。
- **閒著時**：看書、拋接球、掃地、躲貓貓，偶爾頂著紙箱走路。
- **作息**：啟動時打招呼；深夜比較早睡著。
- **電腦狀態**：播放音樂或影片時戴耳機跳舞；筆電電量低於 15% 時舉空電池提醒；你離開 10 分鐘以上回來時向你揮手。
- **帽子**：節日限定帽子到期間自動戴上（元旦、春節、元宵、情人節、兒童節、端午、中秋、萬聖節、聖誕）；常駐帽子有皇冠、畢業帽、鴨舌帽、紳士帽、蝴蝶結，隨時可換，也可以不戴。

### 需要什麼

- Windows 10 或 11
- [Claude Code](https://claude.com/claude-code)（寵物靠它的 hooks 得知狀態）
- 打字提示只支援 Claude 桌面版

不需要另外安裝 .NET 或 Node。

### 安裝

1. 到 [Releases](../../releases/latest) 下載 `ClaudePet-Setup.exe`。
2. 執行安裝檔。因為安裝檔沒有付費的程式碼簽章，Windows 可能會跳出「Windows 已保護您的電腦」。請按 **其他資訊** → **仍要執行**。
3. 選擇安裝資料夾，保持勾選「連動 Claude Code」，按下一步直到完成。

安裝完寵物就會出現，之後每次登入 Windows 也會自動啟動。**已經開著的 Claude Code 需要重開**，才會載入新的 hooks。

### 操作

- **左鍵點一下**：跳一下（頭上有「完成了／出錯了」氣泡時一併收掉）。
- **左鍵拖曳**：搬到別處，放手後飛回原處（關掉「放手後飛回原處」則掉回地面）。
- **右鍵拖曳**：搬到新位置，放手後就留在那裡（一樣有重力，半空中放手會掉到下面的工作列或視窗上緣）。只想挪一點點：按住右鍵約 0.35 秒，等牠被拎起來再移動。
- **右鍵點一下**：暫停／繼續走動、大小、帽子、活動範圍、放手後飛回原處、提示音、打字提示、開機自動啟動、意見回饋、結束。
- 找不到寵物時再執行一次 Claude Pet：不會多開，會把原本那隻叫到滑鼠所在的螢幕。
- 寵物所在的螢幕被全螢幕程式（遊戲、影片）佔滿時會自動隱藏。

### 解除安裝

Windows「設定 → 應用程式 → 已安裝的應用程式」找到 **Claude Pet**，按解除安裝。會一併移除寵物加進 Claude Code 的 hooks、開機自動啟動與設定檔；你原本的其他 Claude Code 設定不會動。

### 安全與隱私

- 連動 Claude Code 時，安裝程式只會在 `~/.claude/settings.json` 新增指向 `ClaudePet.Hook.exe` 的 hooks，其他設定原封不動，並先備份成 `settings.json.bak-<時間>`。
- Hook 程式只把事件名稱、session ID、工具名稱、通知類型和上層行程編號傳給本機的寵物（本機 named pipe），不傳對話或工具內容，不會連到任何網路，不輸出內容。
- 跳舞、低電量提醒、歡迎回來只讀取喇叭目前的音量、電池電量、鍵盤滑鼠閒置多久，不錄音，也不記錄按鍵。
- 打字提示是透過 Windows 無障礙介面（UI Automation）看鍵盤焦點是不是輸入框，不監聽鍵盤，也不讀取你輸入的內容。
- 設定檔在 `%APPDATA%\ClaudePet`，記錄檔在 `%LOCALAPPDATA%\ClaudePet`。
- 意見回饋：只有點它時才會連到網路，開啟匿名回饋表單。送出的內容包含你填的文字、寵物版本、瀏覽器與作業系統、螢幕大小、語言等資訊；回報可能由開發者整理後公開，請勿填寫個人或機密資訊。表單用 Cloudflare Turnstile 防機器人。需要 WebView2（Windows 11 內建），沒有時改用瀏覽器開啟。
- 這是非官方的個人專案，與 Anthropic 無關。

---

## English

A Windows desktop pet: Clawd walks along the top of your taskbar and reacts to what Claude Code is doing.

| Claude Code state | Clawd |
|---|---|
| Thinking | Rests its chin on its hand under a thought bubble |
| Searching files (Read, Grep, Glob) | Looks around with a magnifier |
| Searching the web (WebSearch, WebFetch) | Holds a spinning globe |
| Running commands (Bash, PowerShell) | Its face turns into a `>_` prompt and lines of output drift up |
| Working (other tools) | Stands on a laptop and taps away with a little stick |
| Subagents running | Juggles three balls to direct them |
| Compacting the conversation | Sweeps with a broom |
| Waiting for approval (permission, question) | Waves, shows a "!" and a bubble, plays a sound |
| Done | Jumps, sparkles, shows a bubble, plays a sound |
| Error | X eyes, sweat drop, shows a bubble, plays a sound |

When two or more sessions are working, a count appears at the top right. "Done" waits until all subagents and other sessions have finished.

While the cursor is in the Claude desktop app's input box, three bouncing dots appear above the pet.

### Play and daily life

- **Petting**: rest the cursor on it for about a second and it closes its eyes, with hearts.
- **Startle**: sweep the cursor quickly past it and it jumps and walks the other way.
- **Anger**: click four times in a row and it stomps and fumes.
- **Dizzy**: after a long fall or a hard shake it sees stars.
- **Flying home**: drag it away with the left button and let go, and it flies back: by parachute from above, on wings from the side, by jetpack from below or far away. You can turn this off in the right-click menu.
- **Standing on windows**: it walks along the top edge of a window and falls when the window moves away.
- **Roaming**: choose the whole screen in the right-click menu and it hops and flies between the taskbar and the tops of your windows.
- **Idle**: reads, juggles, sweeps, plays peekaboo, and sometimes carries a box while walking.
- **Routine**: says hello at startup and dozes off sooner late at night.
- **Your computer**: dances with headphones while music or video plays, holds up an empty battery below 15%, and waves when you come back after 10 minutes or more away.
- **Hats**: limited-time festival hats appear on their own (New Year, Lunar New Year, Lantern Festival, Valentine's Day, Children's Day, Dragon Boat, Mid-Autumn, Halloween, Christmas); a crown, mortarboard, baseball cap, top hat and bow are always available, or wear none.

### Requirements

- Windows 10 or 11
- [Claude Code](https://claude.com/claude-code) (the pet learns its state from Claude Code hooks)
- The typing indicator works with the Claude desktop app only

No separate .NET or Node install is needed.

### Install

1. Download `ClaudePet-Setup.exe` from the [latest release](../../releases/latest).
2. Run it. The installer is not code-signed, so Windows SmartScreen may warn you. Choose **More info** → **Run anyway**.
3. Pick an install folder, keep "Connect to Claude Code" ticked, and click through the wizard.

The pet appears right away and starts with Windows from then on. **Restart any Claude Code session that is already open** so it picks up the new hooks.

### Controls

- **Left click**: jump (also dismisses a "done / error" bubble).
- **Left drag**: move it; on release it flies back (with flying home off, it drops to the ground).
- **Right drag**: move it to a new spot, where it stays (gravity still applies: let go in mid-air and it drops to the taskbar or window top below). For a tiny adjustment, hold the right button for about 0.35 s until it is picked up, then move.
- **Right click**: pause / resume walking, size, hats, roaming area, flying home, sounds, typing indicator, start with Windows, feedback, quit.
- Can't find it? Run Claude Pet again: no second pet is started, the existing one is called to the screen under your cursor.
- It hides itself while a full-screen program (game, video) covers its screen.

### Uninstall

Windows "Settings → Apps → Installed apps", find **Claude Pet** and uninstall. This also removes the hooks it added to Claude Code, its start-with-Windows entry and its settings; your other Claude Code settings are left alone.

### Security and privacy

- When connecting to Claude Code, the installer only adds hooks that run `ClaudePet.Hook.exe` to `~/.claude/settings.json`, leaves everything else as is, and backs the file up first as `settings.json.bak-<timestamp>`.
- The hook only passes the event name, session ID, tool name, notification type and parent process IDs to the pet on your own computer (a local named pipe). It sends no conversation or tool content, makes no network connections and prints nothing.
- For dancing, the battery warning and welcoming you back, the pet reads only the current speaker volume level, the battery level and how long the keyboard and mouse have been idle. It records no audio and no keystrokes.
- The typing indicator asks Windows accessibility (UI Automation) whether keyboard focus is in an input box. It does not listen to the keyboard or read what you type.
- Settings live in `%APPDATA%\ClaudePet`, the log in `%LOCALAPPDATA%\ClaudePet`.
- Feedback: only when you click it does the pet go online, to open an anonymous feedback form. A submission carries what you typed plus details such as the pet version, browser and operating system, screen size and language; reports may be edited and published by the developer, so leave out personal or confidential information. The form uses Cloudflare Turnstile against bots. It needs WebView2 (built into Windows 11) and otherwise opens in your browser.
- This is an unofficial personal project, not affiliated with Anthropic.
