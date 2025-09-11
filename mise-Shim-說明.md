# 🔹 mise Shim 說明

## 1. 什麼是 Shim？
- Shim 是「代理程式 (proxy binary)」，放在 `~/.local/share/mise/shims`。  
- 它會攔截你輸入的指令，轉交給 mise 管理的正確版本。  
- 例如輸入：
```bash
node
```
實際上會先跑 `~/.local/share/mise/shims/node`，再決定要執行哪個 Node.js 版本。

---

## 2. Shim 的用途
1. **自動切換版本**
   - 在不同專案資料夾有不同 `.tool-versions` 時，自動切換 Node/Bun/其他工具版本。  
   - 不用每次手動 `mise use <tool>@<version>`。
2. **統一指令入口**
   - 不需要記住安裝路徑，所有命令先走 shim，再找到正確 binary。

---

## 3. 你的狀況
- `shims_on_path: no` 表示 **PATH 中沒有 shim 資料夾**。  
- 目前 `node`、`bun` 等指令是直接執行 `mise installs` 底下的 binary。  
- 結果：
  - 正常使用 `mise use` 切版本沒問題。  
  - 如果想要在不同專案自動切版本，shim 功能才有用。

---

## 4. 要不要加 Shim？
- **只用一個版本 / 本機開發者**：不需要 shim，保持簡單即可。  
- **多專案 / CI/CD / IDE / Docker**：建議加 shim，確保命令在所有環境下都能找到正確版本。  

### 啟用方法
在 `~/.zshrc` 加入：
```bash
export PATH="$HOME/.local/share/mise/shims:$PATH"
```
然後重新載入 shell：
```bash
source ~/.zshrc
```
檢查是否啟用：
```bash
echo $PATH | grep mise/shims
```
出現路徑就表示 shim 模式啟用成功。

---

## 5. 總結
| 使用情境 | 是否需要 Shim |
|-----------|----------------|
| 單一版本、本機互動式開發 | ❌ 不需要 |
| 多專案切換版本 | ✅ 建議 |
| CI/CD、Docker、IDE | ✅ 建議 |
| 想統一命令入口 | ✅ 建議 |

> Shim 並非必須，但在自動化環境或多專案管理時非常實用。
