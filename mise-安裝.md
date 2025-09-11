# 🚀 macOS 安裝 mise

## 1. 前置需求
- macOS (建議最新版本)  
- 已安裝 [Homebrew](https://brew.sh/)  
- 目前環境可能已有：
  - `nvm`（透過 Homebrew 安裝）
  - `bun`（透過 Homebrew 安裝）

> ⚠️ **注意**  
> `mise` 本身可以取代 `nvm`、`bun` 等工具，未來可以選擇是否統一由 `mise` 管理版本。  

---

## 2. 安裝 mise

### 使用 Homebrew 安裝
```bash
brew install mise
```

安裝完成後確認版本：
```bash
mise --version
```

---

## 3. Shell 設定

在 `~/.zshrc` 或 `~/.bashrc` 中加入以下內容：

```bash
eval "$(mise activate zsh)"
```

如果你想有終端機自動補全名命令功能
```bash
if type mise > /dev/null; then
  eval "$(mise activate zsh)"
  eval "$(mise completion zsh)"
fi
```

如果你沒有 zsh 是原生終端機
於終端機中輸入以下，會幫你載 .bashrc 中建立
```bash
echo 'eval "$(mise activate bash)"' >> ~/.bashrc

```


然後重新載入：
```bash
source ~/.zshrc
```

驗證是否生效：
```bash
mise doctor
```

---

## 4. 基本使用

### 查看可安裝的工具
```bash
mise ls-remote node
mise ls-remote bun
```

### 安裝指定版本
```bash
mise install node@20.17.0
mise install bun@1.2.21
```

### 使用工具
```bash
mise use node@20.17.0
mise use bun@1.2.21
```

### 設定專案（建立 `.tool-versions`）
在專案根目錄：
```bash
mise use -g node@20
mise use -g bun@1
```

---

## 5. 與現有工具的關係

- 可以和 `nvm` 並存，不必急著移除。
- **若要完全交給 mise 管理**：
  - 移除 `nvm`：
    ```bash
    brew uninstall nvm
    rm -rf ~/.nvm
    ```
  - 移除 `bun`：
    ```bash
    brew uninstall bun
    ```

> ✅ 建議：先用 `mise` 測試 Node.js，確認穩定後再逐步移除 `nvm`。  

---

## 6. 更新與移除

### 更新 mise
```bash
brew upgrade mise
```

### 移除 mise
```bash
brew uninstall mise
```

---

📌 **結論**  
- `mise` 能夠統一管理 Node.js、Bun 甚至 Python、Ruby 等多種工具。  
- 若環境乾淨，推薦完全改用 `mise`。  
- 若要逐步遷移，可以保留 `brew` 的安裝方式，慢慢過渡。  
