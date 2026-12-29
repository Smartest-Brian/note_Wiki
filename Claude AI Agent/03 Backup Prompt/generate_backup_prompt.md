# 產生 AI Agent 重建備份（Prompt A，完整版）

本檔是完整且獨立的規格：包含備份範圍、步驟、檢查方式，以及實際執行的**全部程式碼**（附錄）。
VM 上的程式必須和附錄完全相同才可以執行，不同就停下來告訴使用者。

- 使用方式：把本檔全文貼給這台電腦的 Claude，或請 Claude 讀取本檔。
- 本檔版本：2026-12-30。請以使用者自己保存的這份為準，不要改用 VM 上的 Prompt A。

---

## 給收到這則訊息的 Claude

### 步驟 1：核對程式（不可省略）
執行以下指令，它只使用 macOS 內建的 `shasum`，不依賴 workspace 的任何程式：

```bash
shasum -a 256 -c <<EOF
6842080e11a2fdd831a3d21da3d2884387df33efdb3102ffd4bf6a6196234e40  $HOME/claude-workspace/dev/init-prompt/build_backup.py
7b1d3895111f2adbd7c321937650eddf95919450cd94f081147959209f3d97f6  $HOME/claude-workspace/dev/init-prompt/restore_guide.md
EOF
```

- **全部顯示 OK**：VM 上的程式和附錄一字不差，進行步驟 2。
- **任一項 FAILED 或找不到檔案**：不要執行 VM 上的版本。先把差異整理給使用者看，說明改了什麼，再由使用者選擇：
  1. 使用本檔附錄的版本：把附錄的兩個檔案原樣寫到同一個新的暫存資料夾，用 `shasum -a 256` 確認指紋與上表相同，再從那裡執行。
  2. 接受 VM 上的新版本：先執行 `build_backup.py --write-prompt-a` 產生新的 Prompt A，交給使用者保存，再進行步驟 2。

### 步驟 2：產生備份

```bash
/opt/homebrew/opt/python@3.12/bin/python3.12 ~/claude-workspace/dev/init-prompt/build_backup.py
```

產出 `~/claude-workspace/dev/init-prompt/backups/{YYYY-MM-DD}_backup_prompt.md`，同一天重跑會覆寫當天那份。
程式會重新讀取實際檔案，不使用記憶或舊備份的內容。

### 步驟 3：檢查結果
1. 程式必須顯示「還原比對通過，未偵測到密鑰」；失敗時不會產生檔案，要先找出原因。
2. 讀取備份開頭的「與上一份備份的差異」，把新增、修改、刪除的檔案列給使用者。
   有使用者不知情的修改時，說明該檔案改了什麼。
3. 對照下方「備份範圍」，確認沒有新機制被漏掉，例如新的設定檔位置、hook 或排程。

### 步驟 4：交付
告訴使用者檔案位置與備份檔的 SHA-256，並詢問要不要下載，存到這台電腦以外的地方。
舊備份只在使用者要求時刪除。

---

## 備份範圍

### 包含（逐字完整內容，不是摘要）
| 類別 | 位置 |
|---|---|
| 規則檔 | `~/.claude/CLAUDE.md`、`~/claude-workspace/.claude/CLAUDE.md`、`.claude/security.md` |
| 長記憶（工具與開發專案） | `.claude/memory/dev.md`、`.claude/memory/line-sticker.md` |
| 自動記憶（工作偏好） | `~/.claude/projects/-Users-{帳號}/memory/*.md` |
| 密鑰 wrapper（不含密鑰） | `.claude/wrappers/*.sh` |
| agent 使用的程式 | `dev/` 全部原始碼、README、`requirements.txt`、`requirements.lock.txt`、`package-lock.json`、`setup.sh` |
| 短記憶機制 | `dev/short-memory/`、每日清除排程、`settings.json` 的 hook 設定 |
| 其他主題的架構範本 | `dev/init-prompt/templates/`（travel、stock、general、gadget、規則異動紀錄、空持股檔） |
| 個人 skill | `~/.claude/skills/` 底下使用者建立的全部 skill |
| 排程 | `~/Library/LaunchAgents/com.claudeworkspace.*.plist`（執行 `projects/` 程式的除外） |
| 說明 | `~/claude-workspace/README.md` |

### 不包含
| 項目 | 原因 |
|---|---|
| 密鑰與 token | 機密，還原時由使用者重新輸入 |
| stock、travel、general、gadget 的 memory 內容 | 行程、查詢結果、研究結論或個資 |
| 持股紀錄、行程表、對外 IP 紀錄 | 個資 |
| 短記憶內容、行程筆記、規則異動紀錄 | 會自動清除，或只供本機查詢 |
| `logs/`、`outbox/`、可重抓的 `data/` | 日誌、一次性檔案、可重新下載 |
| 貼圖圖檔 | 二進位檔，**無法重抓，需要時另外備份** |
| `projects/` 獨立專案與它們的排程 | 不屬於 agent 能力，存在 GitHub 私有 repo |
| `.venv`、`node_modules`、字型檔、快取 | 由 `dev/setup.sh` 重建或下載 |

---

## 附錄：完整程式碼

以下就是步驟 1 核對、步驟 2 執行的檔案全文。

### build_backup.py

SHA-256：`6842080e11a2fdd831a3d21da3d2884387df33efdb3102ffd4bf6a6196234e40`

````python
#!/usr/bin/env python3
"""Build Prompt B: one Markdown file that can rebuild the whole agent.

Every file is embedded verbatim under a `#### `~/path`` heading. The output
starts with a small extractor, so a new machine can restore files without
copying them by hand. Before publishing, the result is restored into a temp
folder and compared byte by byte, and scanned for secrets; on any failure
nothing is written to backups/. Standard library only.

The backup lists a SHA-256 for each file (checked again on restore) and the
changes since the previous backup, so silent edits are visible.

Prompt A embeds this program and restore_guide.md in full, with hashes. A
backup is refused while Prompt A is out of date with them.

Usage: build_backup.py                    build today's backup
       build_backup.py --write-prompt-a   regenerate Prompt A after editing
"""
import filecmp
import hashlib
import json
import os
import re
import subprocess
import sys
import tempfile
from datetime import datetime, timedelta, timezone
from pathlib import Path

HOME = Path.home()
WS = HOME / "claude-workspace"
HERE = Path(__file__).resolve().parent
INIT = WS / "dev/init-prompt"
OUT_DIR = INIT / "backups"
PROMPT_A = INIT / "generate_backup_prompt.md"
PROMPT_A_SOURCES = ["build_backup.py", "restore_guide.md"]
AUTO_MEMORY = HOME / ".claude/projects" / str(HOME).replace("/", "-") / "memory"

SKIP_DIRS = {".venv", "node_modules", "__pycache__", "backups", "fonts", ".tabelog_state"}
SKIP_FILES = {".DS_Store", "state.json"}
TOOL_MEMORY = ["dev.md", "line-sticker.md"]  # other topics hold personal or refetchable notes
SKIP_SKILLS = {"synced", ".trash"}
LANG = {".py": "python", ".sh": "bash", ".js": "javascript", ".json": "json", ".md": "markdown", ".plist": "xml"}

SECRETS = [
    r"\b\d{8,10}:[A-Za-z0-9_-]{33,}",
    r"\bsk-ant-[A-Za-z0-9_-]{20,}",
    r"\b(ghp|gho|ghs|glpat|github_pat)[-_][A-Za-z0-9_]{20,}",
    r"\b(AKIA|AIza|xox[abprs]-)[A-Za-z0-9_-]{16,}",
    r"-----BEGIN [A-Z ]*PRIVATE KEY-----\s+[A-Za-z0-9+/]{20,}",
]

# Embedded into the output. Must stay free of triple backticks.
RESTORE = r'''
import hashlib, re, sys
from pathlib import Path
src, target = Path(sys.argv[1]), Path(sys.argv[2]).expanduser()
old, new = "/Users/vm", str(Path.home())
text = src.read_text(encoding="utf-8")
pattern = r"^#### `~/([^`\n]+)`( \(x\))?( \(no-eol\))?\n\n(`{3,})[a-z]*\n(.*?)\n\4$"
files = [(m[1], m[5] + ("" if m[3] else "\n"), m[2]) for m in re.finditer(pattern, text, re.S | re.M)]
manifest = {}
for digest, name in re.findall(r"^([0-9a-f]{64})  ~/(.+)$", text, re.M):
    manifest.setdefault(name, digest)
actual = {rel: hashlib.sha256(body.encode()).hexdigest() for rel, body, _ in files}
bad = sorted(n for n in manifest.keys() | actual.keys() if manifest.get(n) != actual.get(n))
if bad or not files:
    sys.exit("content does not match the SHA-256 list, nothing written: " + ", ".join(bad))
for rel, body, executable in files:
    if "--keep-home" not in sys.argv:
        rel = rel.replace(old.replace("/", "-"), new.replace("/", "-"))
        body = body.replace(old, new)
    path = target / rel
    if ".." in path.parts or (path.exists() and "--force" not in sys.argv):
        print("skipped", path)
        continue
    path.parent.mkdir(parents=True, exist_ok=True)
    path.write_text(body, encoding="utf-8")
    if executable:
        path.chmod(0o755)
    print("wrote", path)
'''.strip()


def walk(root):
    for base, dirs, files in os.walk(root):
        dirs[:] = sorted(d for d in dirs if d not in SKIP_DIRS)
        for name in sorted(files):
            if name not in SKIP_FILES:
                yield Path(base) / name


def sections():
    """Yield (title, files). Missing required files raise, so gaps are never silent."""
    claude = WS / ".claude"
    yield "規則檔", [HOME / ".claude/CLAUDE.md", claude / "CLAUDE.md", claude / "security.md"]
    yield "memory（只含工具與開發專案）", [claude / "memory" / n for n in TOOL_MEMORY]
    yield "自動記憶", sorted(AUTO_MEMORY.glob("*.md"))
    yield "wrapper", sorted((claude / "wrappers").glob("*.sh"))
    yield "dev 原始碼", list(walk(WS / "dev"))
    skills = HOME / ".claude/skills"
    yield "個人 skill", [f for d in sorted(skills.iterdir())
                       if d.is_dir() and d.name not in SKIP_SKILLS for f in walk(d)]
    # Schedules that run code in projects/ are backed up with those projects, not here.
    yield "launchd 排程", [f for f in sorted((HOME / "Library/LaunchAgents").glob("com.claudeworkspace.*.plist"))
                         if "/claude-workspace/projects/" not in f.read_text(encoding="utf-8")]
    yield "README", [WS / "README.md"]


def sha(data):
    return hashlib.sha256(data).hexdigest()


def fenced(text, lang):
    """Wrap text in a fence longer than any run of backticks inside it."""
    fence = "`" * max(3, max((len(m) for m in re.findall(r"`+", text)), default=0) + 1)
    return f"{fence}{lang}\n{text}\n{fence}\n"


def embed(path):
    text = path.read_bytes().decode("utf-8")  # raises on binary files
    if "\r" in text:
        raise ValueError(f"CRLF not supported: {path}")
    flags = (" (x)" if os.access(path, os.X_OK) else "") + ("" if text.endswith("\n") else " (no-eol)")
    body = text[:-1] if text.endswith("\n") else text
    return f"#### `~/{path.relative_to(HOME)}`{flags}\n\n" + fenced(body, LANG.get(path.suffix, "text"))


def render_prompt_a(date):
    shasums, sources = [], []
    for name in PROMPT_A_SOURCES:
        data = (HERE / name).read_bytes()
        shasums.append(f"{sha(data)}  $HOME/claude-workspace/dev/init-prompt/{name}")
        sources.append(f"### {name}\n\nSHA-256：`{sha(data)}`\n\n"
                       + fenced(data.decode()[:-1], LANG.get(Path(name).suffix, "text")))
    text = (INIT / "prompt_a_template.md").read_text(encoding="utf-8")
    return (text.replace("{{DATE}}", date).replace("{{SHASUMS}}", "\n".join(shasums))
            .replace("{{SOURCES}}", "\n".join(sources)))


def changes_since_previous(files):
    """Compare with the newest existing backup and describe the differences."""
    backups = sorted(OUT_DIR.glob("*_backup_prompt.md"))
    if not backups:
        return "沒有上一份備份可比較。\n"
    pattern = re.search(r'pattern = r"(.*)"', RESTORE)[1]
    old = {m[1]: m[5] + ("" if m[3] else "\n")
           for m in re.finditer(pattern, backups[-1].read_text(encoding="utf-8"), re.S | re.M)}
    new = {str(f.relative_to(HOME)): f.read_text(encoding="utf-8") for f in files}
    lines = [f"比較對象：{backups[-1].name}（SHA-256 `{sha(backups[-1].read_bytes())}`）\n"]
    for title, names in (("新增", new.keys() - old.keys()), ("刪除", old.keys() - new.keys()),
                         ("修改", {n for n in new.keys() & old.keys() if new[n] != old[n]})):
        lines.append(f"- {title}：" + ("、".join(f"`~/{n}`" for n in sorted(names)) or "無"))
    return "\n".join(lines) + "\n"


def main():
    now = datetime.now(timezone(timedelta(hours=8)))
    if "--write-prompt-a" in sys.argv:
        PROMPT_A.write_text(render_prompt_a(f"{now:%Y-%m-%d}"), encoding="utf-8")
        print(f"已更新 {PROMPT_A}，SHA-256 {sha(PROMPT_A.read_bytes())}")
        return
    current = PROMPT_A.read_text(encoding="utf-8")
    missing = [n for n in PROMPT_A_SOURCES if sha((HERE / n).read_bytes()) not in current]
    if missing:
        sys.exit(f"Prompt A 與程式不一致：{missing}。確認修改無誤後，先執行 --write-prompt-a")

    groups = list(sections())
    files = [f for _, group in groups for f in group]
    empty = [title for title, group in groups if not group]
    if empty:
        sys.exit(f"沒有找到檔案：{empty}")
    data_dirs = sorted(str(p.relative_to(WS)) for pattern in ("*", "*/*") for p in (WS / "data").glob(pattern) if p.is_dir())
    hooks = json.loads((HOME / ".claude/settings.json").read_text()).get("hooks", {})

    guide = (HERE / "restore_guide.md").read_text(encoding="utf-8")
    guide = guide.replace("{{HOOKS}}", json.dumps(hooks, ensure_ascii=False, indent=2))
    guide = guide.replace("{{DATA_DIRS}}", " ".join(data_dirs))

    parts = [
        f"# AI Agent 重建備份（Prompt B）— {now:%Y-%m-%d}\n",
        f"產生時間 {now.isoformat(timespec='minutes')}，共 {len(files)} 個檔案，內容由腳本逐字讀取。",
        "不含密鑰、個人行程、持股與可重抓的資料。\n",
        "**給執行重建的 Claude**：只需要讀到「檔案：規則檔」之前的內容，依「還原步驟」進行。",
        "檔案內容由還原程式寫回，不要讀完整份檔案，也不要手動抄寫。\n",
        guide,
        "## 還原程式\n",
        "由還原步驟 2 取出執行。原帳號路徑 `/Users/vm` 會自動換成新帳號。\n",
        f"```python\n{RESTORE}\n```\n",
        "## 與上一份備份的差異\n",
        changes_since_previous(files),
        "## 檔案清單與 SHA-256\n",
        "還原時會逐檔核對，內容與指紋不符就不會寫入。\n",
        *(f"{title}（{len(group)} 個）\n\n" + fenced("\n".join(
            f"{sha(f.read_bytes())}  ~/{f.relative_to(HOME)}" for f in group), "text") for title, group in groups),
    ]
    for title, group in groups:
        parts.append(f"## 檔案：{title}\n")
        parts.extend(embed(f) for f in group)
    output = "\n".join(parts)

    found = [m[0][:12] + "…" for p in SECRETS for m in re.finditer(p, output)]
    if found:
        sys.exit(f"偵測到疑似密鑰，未產生備份：{found}")

    with tempfile.TemporaryDirectory() as tmp:
        tmp = Path(tmp)
        (tmp / "backup.md").write_text(output, encoding="utf-8")
        (tmp / "restore.py").write_text(RESTORE, encoding="utf-8")
        subprocess.run([sys.executable, tmp / "restore.py", tmp / "backup.md", tmp / "home", "--keep-home"],
                       check=True, stdout=subprocess.DEVNULL)
        restored = sum(1 for p in (tmp / "home").rglob("*") if p.is_file())
        for f in files:
            copy = tmp / "home" / f.relative_to(HOME)
            if not copy.is_file() or not filecmp.cmp(f, copy, shallow=False) \
                    or os.access(f, os.X_OK) != os.access(copy, os.X_OK):
                sys.exit(f"還原比對失敗，未產生備份：{f}")
        if restored != len(files):
            sys.exit(f"還原檔案數不符：{restored} / {len(files)}")

    OUT_DIR.mkdir(exist_ok=True)
    out = OUT_DIR / f"{now:%Y-%m-%d}_backup_prompt.md"
    out.write_text(output, encoding="utf-8")
    print(f"已產生 {out}（{len(files)} 個檔案，{len(output.encode()) // 1024} KB，還原比對通過，未偵測到密鑰）")
    print(f"SHA-256 {sha(out.read_bytes())}")
    print(output.split("## 與上一份備份的差異")[1].split("## 檔案清單")[0].strip())


if __name__ == "__main__":
    main()
````

### restore_guide.md

SHA-256：`7b1d3895111f2adbd7c321937650eddf95919450cd94f081147959209f3d97f6`

````markdown
## 還原後的架構

| 部分 | 內容 |
|---|---|
| 規則 | `~/.claude/CLAUDE.md` 匯入 `~/claude-workspace/.claude/CLAUDE.md`（每次對話載入）；完整資安規則在 `.claude/security.md`，需要時才讀 |
| 短記憶 | `dev/short-memory/stm.py` 自動記錄，存在 `.claude/memory/short/`，30 天後刪除；Stop hook 會提醒漏記 |
| 長記憶 | `.claude/memory/{topic}.md`，預設不記錄，只在回覆結尾提醒；使用者要求時才寫入，步驟在 `memory-record` skill |
| 行程筆記 | `.claude/memory/travel-trips/`，一趟一檔，行程結束隔天刪除 |
| skill | `~/.claude/skills/`：記錄、密鑰設定、備份，以及日本旅遊、餐廳、社群與 YouTube 搜尋 |
| 程式 | `dev/`，索引在 `.claude/memory/dev.md`，用法在各專案 README |
| 獨立專案 | `projects/`，寫出來的專案（股票相關、LINE 貼圖等），各自用 git；不在備份內 |
| 密鑰 | 只在 macOS Keychain，由 `.claude/wrappers/` 取用 |
| 排程 | `~/Library/LaunchAgents/com.claudeworkspace.*.plist`：清理、到期提醒與排程健康檢查（專案的排程不在備份內） |

## 排除項

| 不包含 | 原因 |
|---|---|
| Keychain 密鑰 | 機密，由使用者在新電腦重新輸入 |
| 其他主題的 memory（stock、travel、general、gadget） | 行程、查詢結果、研究結論或個資；還原時改放只有架構與流程的範本 |
| 短記憶、行程筆記、`rules-history.md` | 會自動清除，或只供本機查詢 |
| `data/`、`logs/`、`outbox/` | 可重抓、累積日誌或一次性檔案 |
| 持股紀錄 `data/stock/portfolio/` | 個資，由使用者重新提供 |
| `data/line-sticker/` 圖檔 | 二進位檔，**無法重抓，需要時另外備份** |
| `projects/` 獨立專案與它們的排程 | 不屬於 agent 能力，存在 GitHub 私有 repo，還原時用 `run_github.sh clone` 取回；清單見 `.claude/memory/dev.md` |
| `.venv`、`node_modules`、字型檔 | 由 `dev/setup.sh` 重建或下載 |
| `settings.json` 其他設定、`claude_desktop_config.json`、Chrome 登入狀態 | 依新電腦重新設定 |

## 還原步驟

1. 安裝 Homebrew 與 Claude Code，由使用者登入。
2. 取出還原程式並寫回所有檔案（`BACKUP` 換成本檔的實際位置）：
   ```bash
   BACKUP=~/Downloads/backup.md
   awk '/^```python$/{f=1;next} /^```$/{if(f)exit} f' "$BACKUP" > /tmp/restore.py
   python3 /tmp/restore.py "$BACKUP" ~
   ```
   還原程式會先核對每個檔案的 SHA-256，有任何不符就停止且不寫入；這時請停下來告訴使用者。
   顯示 `skipped` 的是新電腦上已存在的檔案，逐一比對後再決定是否覆寫；`--force` 會覆寫全部。
3. 建立資料夾與空日誌：
   ```bash
   cd ~/claude-workspace && mkdir -p logs/archive outbox projects .claude/memory/short .claude/memory/travel-trips {{DATA_DIRS}}
   touch logs/activity_log.jsonl
   ```
4. 放入沒有備份內容的檔案範本（travel、stock 等 memory、規則異動紀錄、空的持股檔），已存在的不覆寫：
   ```bash
   cp -Rn ~/claude-workspace/dev/init-prompt/templates/. ~/claude-workspace/
   ```
5. 執行 `~/claude-workspace/dev/setup.sh` 安裝所有相依套件。
6. 把以下 hooks 合併進 `~/.claude/settings.json`，保留既有設定，帳號路徑不同時一併替換：
   ```json
   {{HOOKS}}
   ```
7. ⚠️ 由**使用者**在自己的 Terminal 輸入密鑰（不要貼給 Claude）：
   ```bash
   for name in telegram-bot-token telegram-chat-id telegram-bot-token-cron telegram-chat-id-cron github-token; do
     echo "$name"; security add-generic-password -a "$USER" -s "$name" -w
   done
   claude setup-token
   security add-generic-password -a "$USER" -s "claude-oauth-token" -w
   ```
8. 載入排程：
   ```bash
   for p in ~/Library/LaunchAgents/com.claudeworkspace.*.plist; do launchctl bootstrap gui/$(id -u) "$p"; done
   ```
9. 測試：兩個 Telegram wrapper 各送一則訊息；每個排程用 `launchctl kickstart` 執行一次，檢查 `logs/*.err.log`。
10. 選用：依 `dev/claude-in-chrome/README.md` 設定 Chrome；依 `secret-setup` skill 設定 Claude Desktop；
    請使用者重新提供持股與行程；用 `.claude/wrappers/run_github.sh list` 查看獨立專案，
    逐一 `run_github.sh clone {專案}` 取回 `projects/`，    執行各自的 `setup.sh`，有 `launchd/` 的依 README 載入排程。
11. 開一個新對話，確認規則、skill 與短記憶都有作用，再向使用者回報完成與未完成的項目。
````

