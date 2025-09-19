
**Tip : openssl@1.1 不支援了改安裝 openssl@3**
````markdown
# 🐍 使用 pyenv 安裝 Python 2.7.18，並交給 Mise 管理

本文示範在 macOS（Intel / Apple Silicon）上，先用 pyenv 安裝 Python 2.7.18，再將其交給 Mise 管理，避免直接編譯官方源碼造成 `arch` 或 OpenSSL 錯誤。

---

## 1️⃣ 安裝 Homebrew 套件
```bash
brew update
brew install pyenv openssl@1.1 readline zlib xz
````

* `openssl@1.1`：提供加密功能
* `readline`：命令列互動支援
* `zlib` / `xz`：壓縮 / 解壓縮支援

---

## 2️⃣ 設定 pyenv 環境

### zsh

```bash
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.zshrc
echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.zshrc
echo 'eval "$(pyenv init --path)"' >> ~/.zshrc
echo 'eval "$(pyenv init -)"' >> ~/.zshrc
source ~/.zshrc
```

### bash

```bash
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bash_profile
echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bash_profile
echo 'eval "$(pyenv init --path)"' >> ~/.bash_profile
echo 'eval "$(pyenv init -)"' >> ~/.bash_profile
source ~/.bash_profile
```

---

## 3️⃣ 設定編譯環境（避免 OpenSSL 找不到）

```bash
export LDFLAGS="-L$(brew --prefix openssl@1.1)/lib"
export CPPFLAGS="-I$(brew --prefix openssl@1.1)/include"
export PKG_CONFIG_PATH="$(brew --prefix openssl@1.1)/lib/pkgconfig"
```

---

## 4️⃣ 安裝 Python 2.7.18

```bash
pyenv install 2.7.18
pyenv global 2.7.18
python --version
# Python 2.7.18
```

> pyenv 會自動套用 patch，解決 Apple Silicon 上官方 configure 的 `arch` 錯誤。

---

## 5️⃣ 將 Python 交給 Mise 管理

1. 建立穩定目錄：

```bash
mkdir -p $HOME/.local
cp -r ~/.pyenv/versions/2.7.18 $HOME/.local/python2.7.18
```

2. 用 Mise 註冊：

```bash
mise use --path $HOME/.local/python2.7.18 python@2.7.18
```

3. 驗證：

```bash
mise run python@2.7.18 --version
# Python 2.7.18
```

---

## 6️⃣ 移除 pyenv（可選）

```bash
brew uninstall pyenv
rm -rf ~/.pyenv
```

> 只要 `$HOME/.local/python2.7.18` 保留，Mise 可以繼續使用 Python。

---

## 7️⃣ 切換 Python 2.7.18 的方式

### 單次指令

```bash
mise run python@2.7.18 python my_script.py
```

### 互動式 shell

```bash
mise shell python@2.7.18
python --version   # Python 2.7.18
pip install requests
exit               # 回到原本 shell
```

---

## ✅ 小結流程

1. 安裝 Homebrew 套件（pyenv、OpenSSL 等）
2. 設定 pyenv 環境
3. 設定 OpenSSL 等編譯環境
4. 用 pyenv 安裝 Python 2.7.18
5. 複製 Python 到 `$HOME/.local/python2.7.18`，交給 Mise 管理
6. （可選）移除 pyenv
7. 使用 `mise run` 或 `mise shell` 切換到 Python 2.7.18


