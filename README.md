# CLI Toolkit — 终端军火库

> 一键复刻开发环境的完整清单。Windows 11 + PowerShell 为主。
>
> 最后更新: 2026-03-13

## 安装优先级

1. `winget install` — 预编译 binary，最快最稳
2. `npm install -g` / `pip install` — 语言生态包
3. GitHub Release 手动下 → 放 `~/.cargo/bin/`
4. `cargo install` — 最后手段（Windows 上可能遇到 os error 1006）

---

## AI CLI (6)

| 工具 | 版本 | 安装方式 | 说明 |
|------|------|----------|------|
| [Claude Code](https://claude.ai/code) | 2.1.74 | `npm install -g @anthropic-ai/claude-code` | Anthropic，agent 能力最强 |
| [Codex CLI](https://github.com/openai/codex) | 0.114.0 | `npm install -g @openai/codex` | OpenAI |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | 0.33.0 | `npm install -g @anthropic-ai/gemini-cli` | Google，免费额度大 |
| [Aider](https://github.com/Aider-AI/aider) | 0.86.2 | `pip install aider-chat` | 终端结对编程之王 |
| [OpenCode](https://github.com/opencode-ai/opencode) | 1.2.16 | `go install github.com/opencode-ai/opencode@latest` | Go TUI 编码工具 |
| [AIChat](https://github.com/sigoden/aichat) | 0.30.0 | `winget install sigoden.aichat` | Rust 多模型终端客户端 |

## 语言 & 运行时 (6)

| 工具 | 版本 | 安装方式 |
|------|------|----------|
| Node.js | 24.14.0 | `winget install OpenJS.NodeJS` |
| Bun | 1.3.10 | `winget install Oven-sh.Bun` |
| Python | 3.11/3.12 | `winget install Python.Python.3.11` |
| Go | 1.26.1 | `winget install GoLang.Go` |
| Rust | 1.94.0 | `winget install Rustlang.Rustup` |
| Ruff | 0.15.5 | `pip install ruff` |

## 包管理 & 版本管理 (3)

| 工具 | 版本 | 安装方式 | 说明 |
|------|------|----------|------|
| npm | 11.9.0 | 随 Node.js | |
| pip | 26.0.1 | 随 Python | |
| [mise](https://github.com/jdx/mise) | 2026.3.7 | `winget install jdx.mise` | asdf+direnv+make 三合一 |

## Git & VCS (7)

| 工具 | 版本 | 安装方式 | 说明 |
|------|------|----------|------|
| Git | 2.53.0 | `winget install Git.Git` | |
| [GitHub CLI](https://cli.github.com/) | 2.87.3 | `winget install GitHub.cli` | |
| [lazygit](https://github.com/jesseduffield/lazygit) | 0.60.0 | `winget install JesseDuffield.Lazygit` | Git TUI |
| [delta](https://github.com/dandavison/delta) | 0.18.2 | `winget install dandavison.delta` | 美化 diff |
| [difftastic](https://github.com/Wilfred/difftastic) | 0.67.0 | `winget install Wilfred.difftastic` | 语法感知 diff |
| [git-cliff](https://github.com/orhun/git-cliff) | 2.12.0 | `winget install orhun.git-cliff` | 自动 changelog |
| [jj (jujutsu)](https://github.com/jj-vcs/jj) | 0.39.0 | GitHub Release → `~/.cargo/bin/` | 下一代 VCS |
| [onefetch](https://github.com/o2sh/onefetch) | ✅ | `winget install o2sh.onefetch` | Git 仓库信息展示 |

## 文件搜索 & 导航 (7)

| 工具 | 版本 | 安装方式 | 说明 |
|------|------|----------|------|
| [ripgrep](https://github.com/BurntSushi/ripgrep) | 14.1.1 | `winget install BurntSushi.ripgrep.MSVC` | grep 替代 |
| [fd](https://github.com/sharkdp/fd) | 10.4.2 | `winget install sharkdp.fd` | find 替代 |
| [fzf](https://github.com/junegunn/fzf) | 0.70.0 | `winget install junegunn.fzf` | 模糊搜索 |
| [zoxide](https://github.com/ajeetdsouza/zoxide) | 0.9.9 | `winget install ajeetdsouza.zoxide` | 智能 cd |
| [broot](https://github.com/Canop/broot) | 1.55.0 | `winget install dystroy.broot` | 目录树导航 |
| [yazi](https://github.com/sxyazi/yazi) | 26.1.22 | `winget install sxyazi.yazi` | 终端文件管理器 |
| [mcfly](https://github.com/cantino/mcfly) | 0.9.4 | GitHub Release → `~/.cargo/bin/` | 智能历史搜索 |

## 文件查看 & 文本处理 (5)

| 工具 | 版本 | 安装方式 | 说明 |
|------|------|----------|------|
| [bat](https://github.com/sharkdp/bat) | 0.26.1 | `winget install sharkdp.bat` | cat 替代，语法高亮 |
| [eza](https://github.com/eza-community/eza) | ✅ | `winget install eza-community.eza` | ls 替代 |
| [sd](https://github.com/chmln/sd) | 1.0.0 | `winget install chmln.sd` | sed 替代 |
| [glow](https://github.com/charmbracelet/glow) | 2.1.1 | `winget install charmbracelet.glow` | 终端 Markdown 渲染 |
| [tldr](https://github.com/tldr-pages/tldr) | 3.4.0 | `npm install -g tldr` | man 的人话版 |

## 数据处理 (6)

| 工具 | 版本 | 安装方式 | 说明 |
|------|------|----------|------|
| [jq](https://github.com/jqlang/jq) | 1.8.1 | `winget install jqlang.jq` | JSON 处理 |
| [jaq](https://github.com/01mf02/jaq) | 2.3.0 | GitHub Release → `~/.cargo/bin/` | jq 的 Rust 重写 |
| [fx](https://github.com/antonmedv/fx) | ✅ | `npm install -g fx` | JSON 交互浏览 |
| [dasel](https://github.com/TomWright/dasel) | 3.3.1 | GitHub Release → `~/.cargo/bin/` | JSON/YAML/TOML/CSV/XML 查询 |
| [csvlens](https://github.com/YS-L/csvlens) | 0.15.1 | GitHub Release → `~/.cargo/bin/` | CSV 交互浏览 |
| [visidata](https://github.com/saulpw/visidata) | 3.3 | `pip install visidata` | 终端 Excel |

## 系统监控 (5)

| 工具 | 版本 | 安装方式 | 说明 |
|------|------|----------|------|
| [btop](https://github.com/aristocratos/btop4win) | 1.0.5 | `winget install aristocratos.btop4win` | htop 替代 |
| [procs](https://github.com/dalance/procs) | 0.14.10 | `winget install dalance.procs` | ps 替代 |
| [dust](https://github.com/bootandy/dust) | 1.2.4 | `winget install bootandy.dust` | du 替代 |
| [gpustat](https://github.com/wookayin/gpustat) | 1.1.1 | `pip install gpustat` | GPU 监控 |
| [gping](https://github.com/orf/gping) | ✅ | `winget install orf.gping` | 图形化 ping |

## 容器 (3)

| 工具 | 版本 | 安装方式 | 说明 |
|------|------|----------|------|
| Docker | 29.2.1 | `winget install Docker.DockerDesktop` | |
| [lazydocker](https://github.com/jesseduffield/lazydocker) | 0.24.4 | `winget install JesseDuffield.Lazydocker` | Docker TUI |
| [dive](https://github.com/wagoodman/dive) | 0.13.1 | `winget install wagoodman.dive` | 镜像层分析 |

## 代码质量 (5)

| 工具 | 版本 | 安装方式 | 说明 |
|------|------|----------|------|
| [biome](https://github.com/biomejs/biome) | 2.4.6 | `npm install -g @biomejs/biome` | eslint+prettier 合一 |
| [prettier](https://github.com/prettier/prettier) | 3.8.1 | `npm install -g prettier` | 前端格式化 |
| [tree-sitter](https://github.com/tree-sitter/tree-sitter) | 0.26.6 | `npm install -g tree-sitter-cli` | AST 解析 |
| [shellcheck](https://github.com/koalaman/shellcheck) | ✅ | `winget install koalaman.shellcheck` | Shell 脚本检查 |
| [ruff](https://github.com/astral-sh/ruff) | 0.15.5 | `pip install ruff` | Python lint |

## 度量 & 基准 (3)

| 工具 | 版本 | 安装方式 | 说明 |
|------|------|----------|------|
| [hyperfine](https://github.com/sharkdp/hyperfine) | 1.20.0 | `winget install sharkdp.hyperfine` | 命令行 benchmark |
| [tokei](https://github.com/XAMPPRocky/tokei) | 12.1.2 | `winget install XAMPPRocky.Tokei` | 代码行数统计 |
| [onefetch](https://github.com/o2sh/onefetch) | ✅ | `winget install o2sh.onefetch` | Git 仓库统计 |

## 网络 & API (1)

| 工具 | 版本 | 安装方式 | 说明 |
|------|------|----------|------|
| [xh](https://github.com/ducaale/xh) | 0.25.3 | `winget install ducaale.xh` | curl/httpie 替代 |

## 终端增强 & Shell (5)

| 工具 | 版本 | 安装方式 | 说明 |
|------|------|----------|------|
| [starship](https://github.com/starship/starship) | 1.24.2 | `winget install Starship.Starship` | 跨 shell prompt |
| [nushell](https://github.com/nushell/nushell) | ✅ | `winget install Nushell.Nushell` | 结构化数据 shell |
| [carapace](https://github.com/carapace-sh/carapace-bin) | 1.6.3 | GitHub Release → `~/.cargo/bin/` | 跨 shell 补全 |
| [vhs](https://github.com/charmbracelet/vhs) | 0.10.0 | `winget install charmbracelet.vhs` | 终端录制 GIF |
| [slides](https://github.com/maaslalani/slides) | ✅ | `go install github.com/maaslalani/slides@latest` | 终端幻灯片 |

## 任务运行 (3)

| 工具 | 版本 | 安装方式 | 说明 |
|------|------|----------|------|
| [just](https://github.com/casey/just) | 1.46.0 | `winget install Casey.Just` | Makefile 替代 |
| [watchexec](https://github.com/watchexec/watchexec) | 2.5.0 | GitHub Release → `~/.cargo/bin/` | 文件变更触发命令 |
| [mise](https://github.com/jdx/mise) | 2026.3.7 | `winget install jdx.mise` | 任务+版本+环境 |

## 数据可视化 & 动画 (Python) (7)

| 工具 | 安装方式 | 说明 |
|------|----------|------|
| [plotext](https://github.com/piccolomo/plotext) | `pip install plotext` | 终端画图（折线/柱状/K线） |
| [termgraph](https://github.com/mkaz/termgraph) | `pip install termgraph` | 终端柱状图 |
| [rich-cli](https://github.com/Textualize/rich-cli) | `pip install rich-cli` | 终端美化渲染 |
| [textual](https://github.com/Textualize/textual) | `pip install textual` | Python TUI 框架，1670万色动画 |
| [asciimatics](https://github.com/peterbrittain/asciimatics) | `pip install asciimatics` | 终端动画引擎 |
| [tqdm](https://github.com/tqdm/tqdm) | `pip install tqdm` | 进度条之王 |
| [alive-progress](https://github.com/rsalmei/alive-progress) | `pip install alive-progress` | 动画进度条 |
| [sparklines](https://github.com/deeplook/sparklines) | `pip install sparklines` | 迷你折线图 ▁▂▃▅▇ |

## 日志 (1)

| 工具 | 版本 | 安装方式 | 说明 |
|------|------|----------|------|
| [toolong](https://github.com/Textualize/toolong) | 1.5.0 | `pip install toolong` | 日志合并/搜索 TUI |

---

## 一键安装脚本

### winget (批量)

```powershell
$wingetPkgs = @(
    "sigoden.aichat", "sharkdp.hyperfine", "XAMPPRocky.Tokei", "bootandy.dust",
    "Starship.Starship", "ducaale.xh", "orhun.git-cliff", "chmln.sd",
    "o2sh.onefetch", "dalance.procs", "charmbracelet.glow", "charmbracelet.vhs",
    "orf.gping", "Casey.Just", "Wilfred.difftastic", "JesseDuffield.Lazydocker",
    "wagoodman.dive", "dystroy.broot", "Nushell.Nushell", "jdx.mise",
    "sxyazi.yazi"
)
foreach ($pkg in $wingetPkgs) {
    winget install $pkg --accept-package-agreements --accept-source-agreements
}
```

### npm (批量)

```powershell
npm install -g tldr prettier @biomejs/biome tree-sitter-cli fx
```

### pip (批量)

```powershell
pip install gpustat rich-cli visidata toolong plotext termgraph textual asciimatics tqdm alive-progress sparklines
```

### GitHub Release (手动下载 → ~/.cargo/bin/)

```powershell
# 需要手动从 GitHub Release 下载的工具:
# jj        → https://github.com/jj-vcs/jj/releases (*x86_64-pc-windows-msvc*)
# watchexec → https://github.com/watchexec/watchexec/releases (*x86_64-pc-windows-msvc*)
# jaq       → https://github.com/01mf02/jaq/releases (*x86_64*windows*)
# csvlens   → https://github.com/YS-L/csvlens/releases (*x86_64*windows*)
# dasel     → https://github.com/TomWright/dasel/releases (*windows_amd64*)
# mcfly     → https://github.com/cantino/mcfly/releases (*x86_64*windows*)
# carapace  → https://github.com/carapace-sh/carapace-bin/releases (*windows*amd64*)
```

### go install

```powershell
go install github.com/maaslalani/slides@latest
```

---

## 未装 (Windows 不支持)

| 工具 | 原因 | 替代方案 |
|------|------|----------|
| zellij | 无 Windows binary | 在 SUPER/Linux 节点装 |
| bandwhich | cargo 编译失败 | 在 Linux 节点装 |
| lnav | 无 Windows binary | 用 toolong 替代 |

---

*Generated by Comrade-Claude, 2026-03-13*
