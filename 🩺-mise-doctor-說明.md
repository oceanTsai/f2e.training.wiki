# 🩺 mise doctor 說明

以下為 `mise doctor` 命令輸出分析與說明，幫助你理解各欄位的意義與應用場景。

---

## 1. 基本版本資訊

```text
version: 2025.9.7 macos-arm64 (2025-09-09)
activated: yes
shims_on_path: no
self_update_available: no
```
- **version**: 目前安裝的 mise 版本與平台（Apple Silicon macOS）。  
- **activated: yes**: 表示 shell 已正確啟動 mise。  
- **shims_on_path: no**: shim 模式未啟用（PATH 中沒有 `~/.local/share/mise/shims`，詳見下文）。  
- **self_update_available: no**: mise 本身沒有待更新版本。

> 🔹 注意：目前有新版本 2025.9.8 可升級，但這只是警告，使用不受影響。

---

## 2. build_info

```text
Target: aarch64-apple-darwin
Features: DEFAULT, NATIVE_TLS, SELF_UPDATE
Built: Tue, 9 Sep 2025 19:38:25 +0000
Rust Version: rustc 1.89.0 (29483883e 2025-08-04) (Homebrew)
Profile: release
```
- **Target**: 編譯目標平台。  
- **Features**: 編譯時啟用的功能選項。  
- **Built**: 編譯時間。  
- **Rust Version**: 使用的 Rust 編譯器版本。  
- **Profile**: 編譯模式 (release/debug)。

---

## 3. Shell 資訊

```text
shell: /bin/zsh
zsh 5.9 (arm64-apple-darwin24.0)
```
- 表示目前使用的 shell 與版本。mise 的啟動會依照這個 shell 初始化環境變數。

---

## 4. 目錄資訊

```text
dirs:
  cache: ~/Library/Caches/mise
  config: ~/.config/mise
  data: ~/.local/share/mise
  shims: ~/.local/share/mise/shims
  state: ~/.local/state/mise
```
- **cache**: 快取檔案存放位置。  
- **config**: 配置檔位置 (`config.toml`)。  
- **data**: 安裝工具與版本存放路徑。  
- **shims**: shim 代理程式存放路徑（目前 `shims_on_path: no`）。  
- **state**: mise 的狀態檔存放位置。

> 🔹 shim 資料夾主要用於非互動環境或 CI/CD，使指令自動對應到正確版本。

---

## 5. 設定檔資訊

```text
config_files:
  ~/.config/mise/config.toml
ignored_config_files: (none)
```
- **config_files**: 正在使用的配置檔。  
- **ignored_config_files**: 沒被載入的配置檔，這裡沒有。

---

## 6. 支援後端 (backends)

```text
backends:
  aqua
  asdf
  cargo
  core
  dotnet
  gem
  github
  gitlab
  go
  npm
  pipx
  spm
  http
  ubi
  vfox
```
- 列出 mise 支援的各種工具管理後端。  
- 例如：`core` 管理 Node、Bun；`aqua`、`asdf` 可整合外部工具管理器。

---

## 7. 已安裝工具 (toolset)

```text
toolset:
  core:bun@1.2.21
  core:node@16.15.1
```
- 表示目前由 mise 管理的工具版本：  
  - Bun 1.2.21  
  - Node 16.15.1  
- 對應的 binary 都會放在 `~/.local/share/mise/installs/<tool>/<version>/bin` 下。

---

## 8. PATH 環境變數

```text
path:
  ~/.local/share/mise/installs/bun/1.2.21/bin
  ~/.local/share/mise/installs/node/16.15.1/bin
  ~/.pyenv/shims
  /opt/homebrew/bin
  /opt/homebrew/sbin
  /usr/local/bin
  ...
```
- 列出當前 shell 的 PATH 順序。  
- 你可以看到 `mise` 安裝的 Bun/Node binary 已在 PATH 中，能直接執行。  
- `shims_on_path: no` 表示 shim 路徑未在 PATH 裡。

---

## 9. 環境變數

```text
env_vars:
  MISE_SHELL=zsh
```
- 表示 mise 偵測到的 shell 環境。

---

## 10. 設定警告與建議

```text
settings:
mise WARN  mise version 2025.9.8 available
```
- 單純提醒有新版本 2025.9.8 可更新，不影響目前使用。  

> 🔹 建議：可定期執行  
> ```bash
> brew upgrade mise
> ```  
> 以保持最新版本。

---

## 11. 總結

- **mise 已正常啟動** (`activated: yes`)  
- **已管理工具**：Node 16.15.1、Bun 1.2.21  
- **shim 模式未啟用** (`shims_on_path: no`)：非必要，只有在 CI/CD、IDE、非互動式環境才建議啟用。  
- **PATH 設定正確**，本機使用 `mise use` 指定版本即可。  
- **無錯誤**，只有版本更新提醒。  

