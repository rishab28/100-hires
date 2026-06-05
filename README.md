# 100 Hires — Cursor IDE Setup

This repository documents the setup of **Cursor IDE** with AI coding extensions for a development workflow assignment.

**Repository:** [https://github.com/rishab28/100-hires](https://github.com/rishab28/100-hires)

---

## Tools Installed

| Tool | Extension ID | Version | Purpose |
|------|--------------|---------|---------|
| **Cursor IDE** | — | Latest (macOS) | AI-native code editor (VS Code fork) |
| **Claude Code** | `anthropic.claude-code` | v2.1.165 | Anthropic's coding agent — inline diffs, @-mentions, plan review |
| **Codex** | `openai.chatgpt` | v26.601.20914 | OpenAI's coding agent — chat, edit, and cloud delegation |

Both extensions were installed from the Cursor Extensions marketplace.

---

## Steps Completed

1. **Installed Cursor IDE** — Downloaded from [cursor.com](https://cursor.com/) and installed on macOS.
2. **Installed Claude Code extension** — Installed via the Cursor CLI:
   ```bash
   "/Applications/Cursor.app/Contents/Resources/app/bin/cursor" --install-extension anthropic.claude-code
   ```
3. **Installed Codex extension** — Verified installation of `openai.chatgpt` (Codex) in Cursor Extensions.
4. **Created a public GitHub repository** — [rishab28/100-hires](https://github.com/rishab28/100-hires) (public).
5. **Opened the repository in Cursor** — Cloned and opened the `100-hires` project locally.
6. **Signed in to extensions** — Log in to Claude Code and Codex from within Cursor (see below).
7. **Created this README** — Documents tools, steps, and troubleshooting.
8. **Committed and pushed to GitHub** — Changes pushed to the `main` branch.

### Signing in to the extensions

After installing, reload Cursor (`Cmd+Shift+P` → **Developer: Reload Window**), then:

- **Claude Code:** Click the Spark icon in the sidebar or editor toolbar → **Sign in** → authorize with your Anthropic account.
- **Codex:** Click the Codex icon in the sidebar → sign in with your ChatGPT (Plus, Pro, Team, or Enterprise) account.

---

## Issues Encountered & Solutions

### 1. `cursor` command not found in terminal

**Problem:** Running `cursor --install-extension` failed because the Cursor CLI was not on the system `PATH`.

**Solution:** Used the full path to the Cursor binary on macOS:
```bash
/Applications/Cursor.app/Contents/Resources/app/bin/cursor --install-extension anthropic.claude-code
```

**Optional fix:** Add Cursor to your shell `PATH`:
```bash
echo 'export PATH="/Applications/Cursor.app/Contents/Resources/app/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

### 2. Claude Code may not auto-detect Cursor

**Problem:** Claude Code sometimes does not recognize Cursor as a compatible IDE when using the CLI's `/ide` command.

**Solution:** Install the extension directly from the marketplace (search **"Claude Code"** in Extensions, or use the `--install-extension` command above). After installation and a full restart of Cursor, the extension works normally.

### 3. Codex icon hidden in Cursor's activity bar

**Problem:** Cursor's activity bar is horizontal by default, which can collapse and hide the Codex icon.

**Solution:** Pin the Codex extension from the overflow menu (`>>`), or drag it into a visible position in the activity bar.

### 4. README initially pushed to the wrong repository

**Problem:** The assignment README was accidentally committed to `journeyos` instead of `100-hires`.

**Solution:** Created the `100-hires` repository, moved the README here, and reverted `journeyos` back to its original project README.

---

## Learn More

- [Claude Code Docs](https://code.claude.com/docs/en/vs-code)
- [Codex IDE Docs](https://developers.openai.com/codex/ide)
- [Cursor IDE](https://cursor.com/)
